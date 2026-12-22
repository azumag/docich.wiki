# ゲーム切替機構

`display` / `audio` / `stream` を止めずに `game` (と `agent`) window だけを安全に入れ替えるための
トランザクション機構。issue [#47](https://github.com/azumag/docich/issues/47) の Design v2 を
実装したもので、全フェーズが main に統合済みである (PR #48–#61)。一次情報は
`src/docich/game_switch.py` と issue #47。本ページは要約であり、食い違いがあればコード側が正しい。

使い方の日常的な部分は [[日常運用|Operations]] も参照。

## 設計の骨子

- **配信を止めない**: 切替対象は `game` / `agent` window のみ。`display` / `audio` / `stream`
  は常駐したまま ([[アーキテクチャ|Architecture]] の基本方針どおり)。
- **状態の正本は 1 つ**: canonical (`run/game_switch.json`) に phase・generation・receipt を持ち、
  残りの 3 層 (互換 mirror / 実プロセス / agent fence) と食い違っていないかを `status` で
  個別に見られる。canonical が無ければ legacy 扱いの gate が働く (後述)。
- **失敗したら戻す**: 切替は prepare → quiesce → start → probe の順に進め、どこかで失敗したら
  旧ゲームを復元して `rolled_back` で終わる。commit 後の失敗は `recovery_required` になり、
  `docich recover` で収束させる。
- **冪等**: 同一 `request_id` の再送は同じ結果 (receipt) を返す。異なる payload での再利用は
  `request_conflict` で拒否する。
- **競合は排除**: 排他ロック (`run/locks/game-switch.lock`) 下で canonical を transaction 的に
  更新する。並行要求は `busy` になる。

## コマンド

| コマンド | 動作 |
|---|---|
| `docich up` / `down` | 基盤 (display/audio/stream) の起動 / 全停止 |
| `docich start <game>` | 起動。同名が稼働中なら no-op 成功、別ゲーム稼働中は switch へ誘導 |
| `docich switch <game>` | 切替 (旧停止 → 新起動、失敗時は旧ゲームを自動復元) |
| `docich stop` | 現在のゲームを停止 (canonical は idle へ) |
| `docich restart` | 現在のゲームを再起動 (watchdog 復旧用) |
| `docich rotate [--dry-run]` | `[rotation] games` を順に切り替える (時間割ローテーション) |
| `docich recover [--timeout SEC]` | 中断した切替を復旧する (crash/failed 後の再開) |
| `docich migrate-legacy` | 旧 runtime (固定 window/session) を停止して移行する |
| `docich status [--json]` | 4 層の状態を表示する (下記) |

**終了コード契約**: `succeeded`=0 / `busy`・`in_progress`・`rolled_back`=1 / `failed` 等=2。
ユーザー向けエラー (`CliError`) も 2 で終わる。

## canonical と 4 層の状態モデル

| 層 | 実体 | 役割 |
|---|---|---|
| canonical | `run/game_switch.json` (schema v2) | phase・generation・receipt・履歴の正本。全更新はロック下の transaction |
| mirror | `run/current_game` | 旧 CLI との互換用 mirror。canonical から復元される |
| actual | tmux window / プロセス | 実物。`status` が突合して不一致を警告する |
| agent fence | agent window の identity | agent が「今どの generation の何に向いているか」の契約 (下記) |

phase は次の 12 値:
`idle` / `validating` / `preparing` / `quiescing` / `starting` / `probing` / `committing` /
`ready` / `stopping` / `rolling_back` / `failed` / `recovery_required`。
通常の起動・切替は `idle` → `validating` → `preparing` → `quiescing` → `starting` → `probing` →
`committing` → `ready` と進む。停止処理では `stopping` を経由する。失敗時は `rolling_back`
(receipt は `rolled_back`) または `failed`、commit 後に安全な収束が必要な場合は
`recovery_required` になる。

receipt は終端状態 3 値 (`succeeded` / `failed` / `rolled_back`) を持ち、request 単位で
`run/game-switch/requests/` に残る。各成功起動は generation を進め、receipt に記録する。

`docich status --json` の例 (アイドル時):

```json
{"schema_version": 1, "session_alive": false,
 "windows": {"display": false, "audio": false, "stream": false, "game": false, "agent": false},
 "canonical": {"present": false, "phase": "idle", "next_generation": 1, "active": null, ...},
 "mirror": {"game": null, "matches_canonical": null},
 "actual": {"active": null, ...}, "agent_fence": {"tuple": null, "agent_window_present": null}}
```

## 冪等性と request 契約

- `start` / `stop` / `switch` / `restart` / `rotate` / `down` は `--request-id UUID` を取り、
  同一 request の再送は同じ receipt を返す (at-least-once で安全)。`recover` は既存状態を
  reconcile する復旧操作で、CLI の `--request-id` は取らない。
- 同一 `request_id` の別 operation は原則 `request_conflict`。ただし
  `caller=start` / `recorded=switch` で同一 target・同一 payload の場合は sanctioned alias として
  許容する (start の誘導経路のため)。
- 排他ロックを取れない場合は `busy` (終了コード 1)。エラーコードは
  `invalid_game` / `already_active` / `no_active_game` / `prepare_failed` / `quiesce_failed` /
  `start_failed` / `probe_failed` / `readiness_timeout` / `rollback_failed` / `state_corrupt` /
  `timeout` / `internal` 等を receipt に持つ。

## agent fence

agent window には稼働中ランタイムの identity (game・generation 等の tuple) を渡す。brain 側
worker は行動注入前に fence を検証し、identity が active と一致しない (切替が起きた等) 場合は
`FenceLost` (exit 75) で即終了する。古い世代の agent が新しいゲームへ誤入力するのを防ぐ。
fence の実装は `src/docich/agent/fence.py`。

## イベントログ

state_dir 下 `logs/game_switch.log` に JSON 行で追記する (phase 遷移・receipt・エラー)。
`detail` は書き込み時にマスクされ (URL 全体・argv/command・Authorization 等の認証情報・
`key=value` 形式・長いトークン)、機密がログへ流れない。receipt の canonical 表現は生のまま。

### 片付けた証拠 (teardown evidence)

`cleanup_started` / `cleaned` / `cleanup_failed` は「何をどう片付けたか」を `detail` に
記録する (#1936)。背景: #1105 は `cleaned` が `detail=null` のため「前世代の
moon-buggy が tmux server 配下に残った理由」を特定できず未解明のまま閉じた。

- `cleanup_started` — 対象 runtime が主張する tmux オブジェクト。teardown 後に消える
  ため、**事前にしか取れない**記録。
- `cleaned` — 消した window id / session id (`@N` / `$N`)、証明した ownership の role、
  pane の PID/PGID/cgroup scope、実際に送ったシグナル (`term` → `term,kill`)、
  孤立プロセスの回収結果、消滅確認 (`confirmed=yes; probe=adapter.alive=false`)。
- `cleanup_failed` — `confirmed=no` と残った PID と理由。成功に見えない失敗を
  残さない。
- `cleanup_pending` — 未回収 runtime の一覧 (recovery が再試行できるようにする)。

証拠部分は210字、runtime識別子を含む `detail` は240字以内に収める。
完全入力に共通の機密除去を適用してからfield単位で予算化する。
argv/command等のmarker以降は、引用符や括弧で終端を推測せず、その入力の末尾まで伏せる。
`confirmed`・残PID・理由・probe・error_code・signalsを優先し、長い値は `…`、
pane/PIDリストの省略件数は `+N` で示す。signalsにはpane停止と孤立process回収の
両方で実際に送ったTERM/KILLを集約する。実装は `src/docich/teardown_evidence.py`。

## ラウンド境界のタイムアウト契約

- request 全体の deadline (`switch --timeout` / 既定 600s) が全ステップの上限。
  境界待ちの既定上限 (`ROUND_BOUNDARY_TIMEOUT_S`) もその内側でしか効かない。
- 試合が既定 deadline を超えるゲームは `[lifecycle] boundary_timeout_s` (秒) で
  宣言する。coordinator は**境界待ちだけ**を延長し (canonical `deadline_at` も
  同値へ延長・`round_boundary_extended` を記録)、他ステップは request deadline
  のまま。宣言なしの長時間試合は request deadline で fail-closed になる。
- draining 中の試合終了プロンプトは境界 waiter が所有する。resolver brain は
  draining 中の自動再開 (`Another game?` への `y`) を抑止し、プロンプトを waiter
  に残す。試合中のプレイ継続は止めない (止めると境界自体が来なくなる)。

## legacy からの移行

coordinator 導入前の旧 runtime は「固定名の `game` / `agent` window + `docich-game` session +
`run/current_game`」で管理していた。移行は:

1. `docich migrate-legacy` — 旧 runtime を停止し、互換 mirror を消去する。
2. 以降は start / switch 等が canonical を作って coordinator 世界で動く。

canonical が未作成の状態で legacy 痕跡 (mirror や確認不能な tmux 状態) があると、
`down` / `start` / `stop` / `switch` / `restart` / `recover` / `rotate` (非 dry-run) は
`migrate-legacy` を指示して fail-closed する
(`recover` が idle canonical を勝手に作って legacy を移行済みに見せかける経路を塞ぐため)。
canonical 作成後は legacy footprint は operator 管理扱いで許可される。

## recover (crash / 中断後の復旧)

`docich recover [--timeout SEC]` は coordinator の recovery フローを実行する:

- 中断 canonical の rollback 収束 (`recovery_required` / `rolling_back` 等の後始末)
- dangling receipt の reconcile
- retiring window の再試行・実物との突合、mirror 修復

idle なら「復旧は不要でした」で成功 (終了コード 0)。canonical が破損している等で安全に復旧
できない場合は traceback ではなくユーザー向けエラー (終了コード 2) で fail-closed する。
watchdog からの自動復旧は `docich restart` (こちらはゲームの再起動) の役割分担。

## 既知の制限

- **replace モードのみ実装** (旧を止めてから新を起動)。parallel 切替 (新を先に起動してから
  旧を止める) は issue #47 の設計にはあるが未実装。
- アダプタごとの実機検証範囲は環境に依存する。`cli` は実機検証済みで、`retroarch`・
  `native`・`browser`・`soren`・`soren91` は各ゲームの受入状況に従う。CIのmock成功を
  実機・実配信の成功と同一視しない。
- 本番への反映はPR → CI → protected main → owner-only VM gatewayの経路で行う
  ([[反映と監視|Deploy-and-Monitoring]])。VM上のstateを手で編集して復旧したことにしない。

## 配信カテゴリー・タイトルの連動

切替先ゲームに応じて Twitch の配信カテゴリー (`game_id`) と配信タイトルを切り替える。
TwitchのカテゴリーはIGDBが正本のため、ゲーム追加のたびにIGDB照合を初期設定として行う。

- ゲーム定義側: `config/games/<id>.toml` の `[twitch]` テーブル
  (`category_id` / `category_name` / `title_prefix`)。`[twitch]` 無しのゲーム追加は不可
  (`tests/test_twitch_game_config.py` が検出する)。
- 更新は `games/soviet_now/update_stream_game.sh --game <id>` が行う。ゲーム切替の
  commit後（`switch` 成功 / broker finish確定）に既存のstream-category hookが呼び、
  カテゴリとタイトルを同じ呼び出しで更新する。更新の失敗でゲームを巻き戻さない。
- タイトルは現在のゲーム公開名と、検証済みの進行・記録・挑戦内容を組み合わせる。
  半熟英雄はready runtimeの世代一致と60秒以内のplaying観測があるときだけ突破話数を使い、
  突破話数が増えたときは `--title-only` でタイトルだけを更新する。停止・終局候補・
  曖昧な観測では過去記録や固定の挑戦文面へfallbackする。
- commitを伴わない復帰（rollback失敗後の手動復旧、背景sorengame、previousなしのidle復帰）は、
  `corner_rotation.tick()` 先頭の `stream_category.reconcile_stream_metadata()` が
  best-effortで再整合する。失敗は300秒バックオフし、ローテーションを止めない。
- IGDB照合: `--resolve "<問合せ>"` で候補列挙 → tomlへ記録 → `--verify` で一致確認。
  対応表と手順の正本は `games/soviet_now/docs/twitch_game_sync.md`、詳細は
  `docs/operations/stream-viewer-title.md`。

# 表示の共通規則

ゲーム切替では[ゲーム映像の表示ルール](Game-Presentation)を必ず適用します。元のゲーム描画サイズを維持し、配信映像だけを縦横比維持・黒帯付きで960×540へ収めます。ステータス枠・通知枠の位置と大きさは変更しません。
