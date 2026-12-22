# 番組コーナーと自動ローテーション

番組のコーナーは `config/docich.soren-live.toml` の `[corner_rotation]` を正本とする。
登録内容の検証は `src/docich/corner_catalog.py`、選択・予告・履歴・予約は
`src/docich/corner_rotation.py`、次コーナーの公開投影は `src/docich/corner_notice.py` が扱う。
詳細な契約と障害時の手順は `docs/corner-rotation.md` を参照する。

本番では `docich-corner-rotation.timer` が毎分 `corner-rotation tick` を実行する。
実際の開始・境界待ち・停止・復帰は共通の GameSwitch と program slot を通る。
テキストベースゲーム・NetHack・半熟英雄（スピードランを含む）の実行中は、ソ連ゲームを止めずに裏で進め、
小窓（PiP）で表示する。詳細は [[soren game|Game-Sorengame]]。

## コーナー一覧

`長さ区分` は終了後の待ち時間を決める `duration_class`（short / medium / long）。
`読み上げ` はカタログの `audio_enabled` と、コーナー固有の読み上げ設定を合わせた実際の有無である。

| 表示名 | 内容 | 長さ区分 | 自動/手動/停止 | 読み上げ | 詳細 |
|---|---|---|---|---|---|
| テキストベースゲーム | CLIゲーム17本を1枠で1本ずつ実行 | short | 自動（実行可能なゲームのみ） | なし | `docs/corner-rotation.md`、`docs/games/*.md` |
| NetHack | 長期攻略。保存と再開、1試合境界、10分停滞で終了 | long | 自動 | あり（`[nethack.narration]`） | `docs/games/nethack.md` |
| 半熟英雄 | SFC版をscript botで自動プレイ。ゲームオーバーまたは300秒停滞で終了 | long | 自動（ROM/coreが揃うVMのみ） | あり（場面実況・30分ごとの進行実況） | `docs/games/hanjuku-hero.md`、`docs/hanjuku_script_bot.md` |
| 半熟英雄 スピードラン | 半熟英雄のRTA版。`manual_only = true` | long | 手動のみ | あり（同コピー設定） | `docs/features/hanjuku-speedrun-corner.md` |
| 暗号通貨 | PAPERの模擬売買ダッシュボードと9枠の読み上げ | medium | 自動 | あり（台本＋決定論フォールバック） | `docs/operations/paper-corner-comments.md` |
| ソ連ゲーム91 | Mac/Windowsのリモートレンダラーで91人対戦を表示 | medium | 自動（接続情報が必要） | あり（開始・終了告知） | `docs/operations/soren91-macos-agent.md` |
| ついたて将棋 | リモートWorkerと1局だけ対局 | medium | 自動（Workerが次局可能なときだけ） | あり（`audio_enabled = true`） | `docs/tsuitate-protocol.md` |
| 天気予報 | 気象庁予報を全国→11地点→全国の順で表示。音声完了で早期終了 | short | 自動（上限4分） | あり（`audio_enabled = true`） | `docs/features/weather-corner.md` |
| 時事ニュース | 時事ニュース速報アーカイブをスライドで解説。上限9分 | short | 自動 | あり（`audio_enabled = true`） | `config/docich.soren-live.toml`、`src/docich/jiji_news_corner.py` |
| 予想王 | チャネルポイント予想の的中率ランキングを表示。上限4分 | short | 自動 | あり（部門ごとに読み上げ） | `docs/features/yosou-oh-corner.md` |
| 同志カード大賞 | TwiCaのopt-inランキング4部門を15秒×4ページで表示 | short | 自動（既定2分） | あり（`audio_enabled = true`） | `docs/features/doushi-card-corner.md` |
| 連鎖パズル対戦 | チャット参加つき連鎖パズル対戦 | medium | 停止中（`enabled = false`、`manual_only = true`） | あり（設定上） | `docs/superpowers/specs/2026-10-18-rensa-puzzle-match-corner-design.md` |
| TRPG | 短編TRPG。Twitchアンケート、使えないときはチャット投票（本番はアンケート無効のためチャット投票。2026-12-22 実測） | short | 自動（上限8分） | あり（`audio_enabled = true`） | `docs/corner-rotation.md` |
| AI探偵ミステリー | 決定論事件エンジンによる参加型推理。上限30分 | medium | 自動 | あり（`audio_enabled = true`） | `docs/features/mystery-corner.md` |
| 共産主義法律シミュレーター | 決定論セッションを1回転。上限4分 | short | 自動 | あり（`audio_enabled = true`） | `docs/features/communist-law-simulator.md` |
| 見聞コーナー | 10分野の話題から1つを決定論抽選して表示。上限6分 | short | 自動（`production_enabled = true`） | あり（`audio_enabled = true`） | `docs/corner-rotation.md`、`src/docich/new_corner_runtime.py` |
| 研究論文紹介 | 論文候補の探索・一次確認・原稿生成を行う。上限6分 | short | 自動（現行カタログでは`manual_only`未指定） | なし（`audio_enabled = false`、未配線） | `docs/superpowers/specs/2026-10-14-research-paper-corner-design.md` |
| AI文明観察日記 | MoYoGardenをpassive取得し、前回差分から観察日記。上限5分 | short | 自動（現行カタログでは`manual_only`未指定） | なし（`audio_enabled = false`、未配線） | `docs/features/ai-civ-observer-corner.md` |
| 特別コーナー（external video） | OBSからSRTで受けたゲーム映像を表示 | 任意（WebUI予約は上限24時間・CLI既定15分） | 手動のみ（自動ローテーション外） | あり（終了後の感想） | `docs/operations/external-video-corner.md` |

- テキストベースゲームの内訳は `config/games/` のCLIゲーム17本
  （ninvaders / nsnake / bastet / moon-buggy / pacman4console / robots / gnurobots /
  twenty48 / minesweeper / sokoban / connect4 / astroterm / chess-tui / pokete /
  wumpus / awkaster / astra）。`nsnake` は1試合、Moon Buggyに未評価候補がある場合は
  ABBAの4試合で比較する。
- `research-paper` と `ai-civilization-observer` は、`config/docich.soren-live.toml` の
  カタログ行に `manual_only` がなく、`enabled = true` の設定節もあるため現行設定では
  自動抽選対象になる。`docs/operations/model-chain-inventory.md` の「manual-only」は
  設定と食い違っている。
- `puyo-corner` は 2026-12-19 のオーナー指示で停止中である。`enabled = false` のため
  自動抽選にも手動予約にも載らない。
- `external-video-corner` はカタログ外で、WebUIの「特別コーナー」からだけ開始する。

## カタログ外の設定節

`[corner_rotation].corners` が選択対象の正本であり、それ以外の節は選択には使わない。

- `[nethack_corner] enabled = false` は固定時刻入口の旧設定で、本番のNetHackは
  共通ローテーションのカタログ行から起動する（`daily_improvement = true` は日次改善の設定）。
- `[retro_corner]` の `duration_minutes` / `target_matches` / `rotation_wait_minutes` などは
  レトロ系アダプタの実行設定として使われる。`mode = "rotation"` は共通ローテーションとの
  互換値で、選択規則は `[corner_rotation]` が所有する。
- `[paper_corner]`、`[soren91_corner]`、`[tsuitate_corner]`、`[jiji_news_corner]`、
  `[research_paper_corner]`、`[ai_civ_observer_corner]`、`[mystery_corner]`、`[new_corner]`、
  `[llm.chains]` は、各アダプタの実行・生成・読み上げ設定である。`enabled` を持っていても
  カタログ行の `enabled` / `manual_only` とは別物なので、有効性は両方を確認する。
- `[external_video_corner]` は手動の特別コーナー用の受信bind設定で、カタログ行を持たない。
  自動ローテーションには追加しない。
- `[trading]` の `paper_worker_enabled` はPAPERの常駐worker用で、コーナー抽選とは独立である。

## 親コーナーの中身

### テキストベースゲーム（`text-game`）

1つの親コーナーが、実行可能で休止されていないCLIゲームから1本を選ぶ。
`request_id` とゲーム名のSHA-256で順位を決め、直前と同じゲームは候補が複数ある間は避ける。
手動予約でゲーム名を指定すると、そのゲームにpinできる。
ゲームごとの設定は `config/games/<name>.toml` の `[corner]` と `[retro_corner]` にある。
試合数は `target_matches`（既定は `[retro_corner].target_matches = 3`）を継承し、
`nsnake` だけ `target_matches_by_game = { nsnake = 1 }` で1試合にする。

### 見聞コーナー（`kenbun`）

親コーナー `kenbun` が10のview名（geography-world / international-politics / english /
engineering / physics / architecture / electronics / information_engineering /
mega-infrastructure / world-history）から1つを `request_id` から決定論的に選ぶ。
個別のview名を手動予約するとその話題にpinできる。
実材料の取得と `CORNER:*` の生成は program adapter の preflight が fail-closed で行い、
音声は runtime-fenced な frame narration で同期する。6分は上限で、読み上げ完了時は即座に復帰する。

## 次を選ぶ規則

- **通常終了後**: 終えたコーナーの `duration_class` に応じた待ち時間を置く。
  本番は `short_gap_minutes = 15` / `medium_gap_minutes = 30` / `long_gap_minutes = 30`。
  未指定なら medium/long は `interval_minutes`、short はその半分。
- **候補**: 予約・実開始・終了・手動使用のいずれかが直近 `cooldown_hours = 24` 時間に
  ない、実行可能・非休止のコーナー。終了時刻も使用に数える。
- **全候補がクールダウン中**: 待たずに、最後の使用が最も古い（残りクールダウンが最短の）
  コーナーを次の枠で開始する。これが24時間クールダウンの唯一の例外で、予約済みの手動コーナー、
  休止・無効・`manual_only` のコーナーは対象外。
- **順位**: 永続seed、slot、corner IDのSHA-256順位で決める。登録順に依存せず、再起動で
  再抽選しない。乱数やseedは公開投影に含めない。
- **異常終了・開始失敗・中断後**: 終了後ギャップを待たず、直近の失敗コーナーを避けて
  次の候補を即時開始する。
- **queue mode**: `schedule_mode = "queue"` では間隔アンカーを使わず、共有スロットが空き次第、
  クールダウン外の候補から一様ランダムに1本を連続発火する。本番は `interval` である。
- **時計逆行**: 以前の観測時刻へ戻るまで待つ。観測間隔が24時間を超えた場合は長期停止と
  時計変更を区別できないため24時間隔離する。長時間コーナーの実行中に再起動した場合は、
  30秒ごとのheartbeatが180秒以内なら隔離せず継続する。

### コーナー入りの境界

実行枠を取る前に、共有境界を最大 `rotation_wait_minutes`（既定10分）待つ。

1. Sorenの予想が実行中のときだけ、予想が終わるまで待つ。予想workerが停止・休止中なら待たない。
2. 共有オーディオキュー（`comment_*.txt` と `comment_*.playing`）が空になるまで待つ。

NetHackとソ連ゲーム91（Meriken）はこの境界を待たない。期限切れの回は実行せず
`queued` / `expired` で飛ばし、latchは残さない。
予想実行中の自動コーナーは `prediction_hold_wait_minutes`（本番90分）まで待ち、
超過すると `prediction-hold-timeout` を記録して通常の境界待ちへ戻す。
本番の `prediction_handoff_seconds` は0（無効）である。

## 予告と一巡予定

- `state_dir/next_corner.json` に次の1枠（コーナーID、表示名、予定時刻、自動/手動、
  `hold`、予想の残り試合数）を有界に投影する。seed・slot・request UUIDは含めない。
- 予告は `game_switch.json` の `active.game` が `sorengame` の間だけ配信サイドバーへ出る。
  コーナー開始（pending確定）で消し、sorengameへ戻った次のtickで次の予告を出す。
- 予想実行中は `hold = "prediction"` と `remaining_games` を出し、予想終了まで時刻を
  約束しない。コーナー終了直後は猶予内だけ `hold = "prediction-pending"` を出す。
- 終了後30分以内に1回だけ、共有audio queueへ次のコーナーの告知を積む。
  復元未確認（`unverified`）では読み上げない。
- interval modeでは、次の自動コーナーを決めた時点で1巡分の順序（`timetable.json`）を
  固定する。開始時刻は載せず、順序だけを投影する。`!timetable` でチャットに残りの予定を返す。

## 手動予約と一時停止

- **即時予約**: WebUIの「手動開始」から、`corner_manual_queue.json` に1件だけ予約する。
  現在の枠や試合は中断せず、program slotとGameSwitchの境界契約を通る。
- **時刻指定予約**: WebUIの「時刻指定」で、`trigger_at` より前には開始しないnot-before予約を
  作る。時刻到達後に最初の安全な空き枠で開始する。予約対象のコーナーは自動候補から外れるが、
  他のコーナーの自動ローテーションは継続する。取消はdispatch前（独立inboxにある間）だけ可能。
- **クールダウンの扱い**: 手動予約はクールダウンを無視するが、無効・休止・recovery latch・
  busy ownershipは迂回しない。予約済みコーナーのpause中は保持して待機する。
- **一時停止**: カタログの `paused = true` または `state_dir/corners/<id>.paused` で、
  自動抽選から外す。起動済みコーナーは安全な終了・復帰を続け、未起動の予約は保持して待つ。
- **半熟英雄の起動方法**: WebUIから「開始予約」「最新セーブから再開」「第1話から新規開始」を
  選べる。スピードランは専用の固定operatorと共通キューで手動予約する。

## 失敗時の扱い

1つのコーナーの失敗で他のローテーションを止めない。

1. adapter state、terminalなrollback receipt、復帰先のcanonical owner、残存資源を照合し、
   安全に元へ戻ったと証明できれば `interrupted` として予約を確定する。
2. 共有program slotとgame-switch planeがそのrequestを保持していないと証明できれば、
   `failed_corners` に固定形の記録（最大16件）を残して予約を解放し、次のコーナーを起動する。
3. どちらも証明できない場合だけ `status = recovery_required` でlatchし、自動開始と手動startを
   拒否する。tickは毎分同じ判定を再試行し、証明が成立した時点で自動解除する。

- 終了後の復帰失敗は、timerがadapterの `recover_failed_restore` を最大3回（5分・15分・45分）試す。
  planeがterminal failedに残った場合は `GameSwitchCoordinator.recover()` を最大3回
  （5分・15分・30分）試す。いずれも上限後はlatchを維持する。
- 固定operator `recover-failed`（`ops/vm_actions/recover_corner_rotation.sh`）だけがlatchを解決する。
  ledgerの手編集、pendingの強制clear、seed再生成、state削除、時計調整は復旧手順ではない。
- 例外本文・payload・request identityはledgerや診断に保存しない。診断は固定分類と件数だけを出す。
- コーナー異常とローテーション停止は `vm-corner-monitor.yml` が10分ごとに検出し、
  固定タイトルのIssueを作成・更新・解消時にcloseする。判定は `ops/vm_actions/corner_health.py`、
  詳細は `docs/operations/corner-health-monitor.md`。

## 関連ページ

- [[日常運用|Operations]] — WebUI・CLIからの操作とログ
- [[配信基盤|Streaming]] — 配信エンコーダとタイトル・カテゴリ更新
- [[対応ゲーム|Games]] — ゲームごとのアダプタとAI
- [[模擬売買と実売買|Trading]] — PAPERコーナーとLIVE
