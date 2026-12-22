# NetHack

NetHackは `cli` アダプタの標準例であり、長期攻略コーナーとしても独立したコーナーを持つ。
ゲーム画面がそのままテキストで観測できるため、brain開発・動作確認の題材として扱いやすい。
本ページは要約。詳細は
[docs/games/nethack.md](https://github.com/azumag/docich/blob/main/docs/games/nethack.md)、
[docs/games/nethack-spectator.md](https://github.com/azumag/docich/blob/main/docs/games/nethack-spectator.md)、
[docs/games/nethack-retrospective.md](https://github.com/azumag/docich/blob/main/docs/games/nethack-retrospective.md)
を参照する。

## 起動と観測

```bash
bin/docich up
bin/docich start nethack
bin/docich obs nethack
bin/docich send nethack '{"type":"text","text":"h"}'
bin/docich send nethack '{"type":"special","key":"Escape"}'
```

`scripts/setup_ubuntu_arm.sh` で `nethack-console` が導入済みであることが前提。
`cli` アダプタは `tmux capture-pane -p` の結果を `kind: "text"` の観測として返す。
`text` は `tmux send-keys -l`、`special` はキー名（`Escape` / `Enter` / `C-c` 等）を送る。
`docich-game` セッションは読み取り専用でxtermに映るだけなので、Xvfbへの直接入力は届かない。
入力は必ず `send`（内部で `tmux send-keys`）経由で行う。

## コーナーでの扱い

- `config/docich.soren-live.toml` のカタログに独立コーナー `nethack`
  （`adapter = "nethack"`、`duration_class = "long"`、`game = "nethack"`）が登録され、
  自動ローテーションの対象になる。固定時刻の `docich-nethack-corner.timer` は本番に無い。
  `[nethack_corner] enabled = false` は固定時刻入口の設定であり、共通ローテーションは
  カタログ側の有効状態を使う。
- `config/games/nethack.toml` の `[nethack] persistent_run = true` により、通常の
  NetHackのsave/restoreを使う。プレイヤー名は `docich`、save/xlogfile/dumpの場所は
  `/var/games/nethack/` 配下。1試合（死亡・昇天）を境界にし、画面が
  `stall_timeout_minutes = 10` 分変化しない場合も終了する。上限は設定の
  `duration_minutes` で決まる。
- 試合の終了・保存の境界は既存のNetHack save boundaryを使い、次のコーナーへ切り替える前に
  結果を保存して資源を解放する。観戦用sidecarはゲームを操作しない。

## 3D盤面と観戦

- 配信の既定は `[nethack.presentation] mode = "tiles"`、`board = "3d"`。
  盤面は `src/docich/nethack_board3d.py` の傾けた見下ろし型3Dで、Canvas2Dと自前の
  透視投影だけで描く（WebGL・外部ライブラリ・外部素材なし）。文字は札として残し、
  モンスターは種族を断定しない汎用モデル、主人公は職業別モデルを使う。
- 2Dタイル表示へ戻すには `board = "2d"` にする。切り替えは次のコーナー開始から効き、
  実行中のコーナーは開始時の設定のまま。3D描画に失敗した画面は素のTTY表示へ切り替え、
  画面を固定しない。
- 持ち物一覧・メニュー・プロンプトなどの非マップ画面は、TTY全文を流さず読みやすい
  パネルとして表示する。表示用の文字・アイコン分類をAIのsemantic observationへ
  再利用してはならない。
- 観戦用の read-only sidecar `nethack-spectator-live` は、canonicalの
  `phase = ready` / `active.game = nethack` とtmux generation ownershipを照合し、
  `capture-pane` の結果から `<state_dir>/nethack/spectator/index.html` を原子的に生成する。
  `send-keys` を呼ばず、ゲームやGameSwitchを操作しない。常駐templateは
  `scripts/systemd/docich-nethack-spectator.service` だが、本番へのinstall/enableは
  別作業であり、自動起動は前提にしない。ASCIIへの即時切替は
  `nethack-spectator-live --visual-mode ascii`。

## AI・narration・改善

- `[agent]` は `brain = "nethack"`、`interval_ms = 1500`。tactical（定型入力・戦闘・退避・
  `--More--`）、mid-level（探索・階段・HP/hunger・inventory）、strategic（未鑑定品・長期build・
  危険な判断）の層に分かれる。
- `[nethack.strategist]` は明示opt-inで既定 `enabled = false`。有効にしても提案は
  advisory-onlyで、consume/equip/prompt/階段等のキーには変換しない。
  `[nethack.shadow]` / `[nethack.shadow_source]` / `[nethack.candidate_shadow]` も既定無効で、
  比較・評価用のshadowであり本番Actionへは接続しない。
- `[nethack.narration]` は有効（cooldown 20秒）。判断説明を既存audio workerのqueueへ投入する。
  `[nethack.strategist].narration_enabled` は別設定で既定無効。
- 終了した遠征は `nethack-retrospective` が事実ベースのpostmortemを作り、
  `state_dir/nethack/runs/` のrun historyとxlogfileを正本にする。死因を推測せず、
  `ended_unknown` ではterminal evidence不足のcandidateだけを作る。生TTY・run ID・
  死因の生文字列は日次providerへ送らない。
- 日次改善 `bin/docich nethack-daily-improve` は、完了済みの未処理runから最大8件を処理し、
  candidateを `state_dir/nethack/daily-improvements/candidates/` に
  `pending_canary_evaluation` で保存する。production policyへは自動適用しない。
  かつての日次timerは廃止され、外部エージェントのオートメーションから実行する。
- `nethack_corner.daily_improvement = true` は設定上残るが、常駐timerは無い。
  `[nethack_corner].enabled = false` の固定入口は使わず、共通ローテーションから起動する。

## 表示の調整

game windowではxtermが `docich-game` セッションを読み取り専用attachしてXvfb上に表示する。
既定のmonospace 18ptで80桁が1280px幅に収まる。別解像度・フォントは
`config/games/nethack.toml` の `[cli] font_size` / `font` を変更する。
`docich-game` のtmuxステータスバーは既定でoff。配信ではcontain投影で
`(0, 90, 960, 540)` に収め、余白は黒で埋める。

## 関連ドキュメント

- `docs/games/nethack.md` — インストール・長期攻略コーナー・save/restore・結果契約
- `docs/games/nethack-spectator.md` — 3D/タイル/ASCII表示と観戦sidecar
- `docs/games/nethack-retrospective.md` — 遠征の振り返りと日次候補
- `docs/games/nethack-strategist.md` / `nethack-shadow-observation.md` — opt-inの提案・shadow
- [[番組コーナーと自動ローテーション|Corners]] — コーナーの選択と失敗時
