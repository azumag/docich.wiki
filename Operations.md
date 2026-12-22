# 日常運用

導入や構成は [[クイックスタート|Quickstart]] と [[アーキテクチャ|Architecture]] を先に読む。
ここでは本番（`config/docich.soren-live.toml`）と開発用プロファイル（`config/docich.toml`）の
日常操作をまとめる。コマンド全体は `bin/docich --help`、本番の操作は [[WebUI]] と
[[反映と監視|Deploy-and-Monitoring]] のowner-only operationを使う。

**注意**: 本番VMで `bin/docich up` / `down` / ローカルのスモークテストを実行しない。
本番の配信・ゲーム・workerはsystemdと各正規経路が所有している。

## 状態を見る

| 手段 | 用途 |
|---|---|
| WebUIのDashboard / Status / Corners / Stream / LIVE | 画面から現在のゲーム・worker・コーナー・配信・取引を確認する |
| `bin/docich --config config/docich.soren-live.toml status` | CLIからcomponent・ゲーム・配信・字幕の状態を確認する（開発用プロファイルは `--config` 省略可） |
| `bin/docich snap [-o out.png]` | 現在の画面をPNGで保存する（目視確認用） |
| `bin/docich obs [<game>]` | brainに渡る観測JSONを出力する（`cli` はテキスト、画面系はPNGパス） |
| `bin/docich send <game> '<json>'` | 行動JSONを単発注入する（brainを介さない動作確認） |
| owner-only `diagnostics` | read-onlyの固定collectorでworker・queue・AI・コーナー・取引などを確認する |

迷ったら「状態を見る → 観測する → 必要なら単発で試す」の順にする。
本番の詳しい診断は [[反映と監視|Deploy-and-Monitoring]] の `diagnostics` を使う。

## ゲーム切替

ゲーム切替は共通の GameSwitch coordinator がトランザクションとして行う。
正本は `run-soren-live/game_switch.json`、失敗時は旧ゲームへ戻し（`rolled_back`）、
中断時は `docich recover` で収束させる。`display` / `audio` / `stream` は維持される。
詳細は [[ゲーム切替機構|Game-Switch]] と [[ゲームライフサイクル|Game-Lifecycle]]。

```bash
# 開発用プロファイルでの例
bin/docich switch hanjuku-hero
bin/docich stop        # 現在のゲームだけを止める（配信は続く）
bin/docich start nethack
```

本番のコーナーは `corner-rotation` が同じGameSwitchを通して開始・停止する。
手動でゲームを切り替える必要がある場合は、まずWebUIのCornersタブの手動操作を使う。

## コーナーを操作する

- **通常のローテーション**: `docich-corner-rotation.timer` が毎分判定する。本番は30分間隔、
  終了後ギャップは short 15分 / medium 30分 / long 30分、クールダウンは24時間。
  選び方・予告・失敗時の扱いは [[番組コーナーと自動ローテーション|Corners]]。
- **手動開始・時刻指定**: WebUIのCornersタブでコーナーと分数を選んで「手動開始」、
  または「時刻指定」でnot-before予約を作る。手動予約はクールダウンを無視するが、
  無効・休止・recovery latch・busyは迂回しない。
- **手動停止**: WebUIの「手動停止」または各コーナーの正規CLIで、実行中のコーナーを
  途中終了して元のゲームへ戻す。停止は試合境界の待機を強制終了しない。
- **一時停止**: カタログの `paused = true` または `state_dir/corners/<id>.paused`。
  起動済みコーナーは安全に終了し、未起動の予約は保持して待つ。
- **latchからの復旧**: WebUIの「ローテーション復旧」または固定operation `recover-failed`
  （`ops/vm_actions/recover_corner_rotation.sh`）。ledgerの手編集・pendingの強制clear・
  state削除・seed再生成・時計調整は復旧手順ではない。
- **状態確認**:

```bash
bin/docich --config config/docich.soren-live.toml corner-rotation status
bin/docich --config config/docich.soren-live.toml corner-rotation recover
```

`docich-retro-corner.timer` は `docich-corner-rotation.timer` へのaliasである。
両方を独立にenableしない。

## 配信を操作する

- **停止・再開**: WebUIのStreamタブで「配信停止」/「配信開始」を押す。停止は
  `tmp/state/docich_stream.paused` を作ってランナーを止め、再開はマーカーを消して
  `docich-stream.service` の再起動を待つ。エンコーダを再起動せずゲームだけを切り替える。
- **明示終了**: FFmpegをkillせず `q` で正常終了させる手順は [[配信の明示終了|Stream-Ending]]。
  リレー・再接続・48時間切断・正午監査は [[配信基盤|Streaming]]。
- **チャット停止**: WebUIのStreamタブの「チャット停止」は `tmp/state/chat_worker.paused` を作る。
  停止中はTwitch IRC受信・コメント生成・送信キュー消費・新規enqueueが止まり、
  マーカー削除で自動復帰する。
- **予想・改善ワーカー**: WebUIのStreamタブで `prediction_worker` / `improve_daemon` を
  `tmp/state/<name>.paused` で停止・開始できる。改善を止めると実行中の改善ジョブと
  AI子プロセスもツリーごと止まる。
- **設定変更**: WebUIのStreamタブの配信設定は `.env` に保存され、配信の再起動（stop→start）で
  反映される。字幕のopt-inは [[ラジオと音声|Radio-and-Speech]] を参照する。

## ログと調査

- **本番のログ**: 各systemd serviceは `journalctl --user -u <unit>`（system unitは
  `journalctl -u <unit>`）で見る。workerのログは `/home/ubuntu/soren/logs/` と
  `run-soren-live/logs/` にある。診断はowner-only `diagnostics` の固定fieldを使う。
- **開発用プロファイル**: `run/logs/<component>.log` と `tmux attach -t docich`。
  `display` / `audio` / `stream` / `game` / `agent` のwindowは設定に応じて存在する。
- **CLIゲーム**: `docich-game` tmuxセッションで動く。内容だけ見るときは
  `tmux attach -r -t docich-game` を使う（書き込みattachは打鍵がゲームに届く）。
- **再起動の前後**: 対象unitのPID・起動時刻・実効設定を確認し、配信エンコーダ・ゲーム・
  共通基盤のPIDが変わっていないことを確認する。文書だけの変更では再起動しない。

## 停止・再起動の違い（開発用プロファイル）

- `docich stop`: 現在のゲーム（`game`/`agent` window）だけを止める。`display` / `audio` /
  `stream` は残る。
- `docich down`: `stop` に加えて tmux セッション `docich` ごと落とす。
- `docich up`: `display` / `audio` / `stream` のwindowを（無ければ）作る。冪等。
- 監督ループ `docich run <component>` は子プロセスが異常終了すると指数バックオフ
  （1s → 2s → 4s → … 上限30s）で再起動する。直前のプロセスが60秒以上生きていた場合は
  バックオフを1sに戻す。
- 本番の `docich-stream.service` は `Restart=always`、停止は `q` 15秒 → SIGINT 15秒 →
  SIGKILL、`TimeoutStopSec=45`。ゲーム切替で再起動しない。

## 字幕・RetroArch・スモークテスト

- **字幕**: ネイティブTwitch字幕はopt-in。`DOCICH_FFMPEG_BIN` に `docichcc` 入りFFmpeg、
  `DOCICH_CC_ENABLED=1` を設定する。`bin/docich doctor` と `bin/docich status` で能力・
  `captions.requested` / `captions.active` / `captions.detail` を確認する。失敗時は
  fail-openで通常の映像・音声を継続する。詳細は `docs/twitch_closed_captions.md`。
- **RetroArchのステート**: 実行中はNetwork Command（UDP、世代別ポート）で
  `bin/docich ra-cmd SAVE_STATE` / `LOAD_STATE` / `PAUSE_TOGGLE` が使える。
- **スモークテスト**: `scripts/smoke_cli.sh` / `scripts/smoke_brain.sh` はXvfbとxdotoolを使い、
  display番号 `:96` で動くが、開始・終了時に `docich down` を呼ぶ。
  **本番稼働中の環境では実行しない。**

## systemdユニットとタイマー

本番の常駐unit・timerの一覧、周期、正本は [[反映と監視|Deploy-and-Monitoring]] を参照する。
`scripts/systemd/` のユニットは雛形で、正規deploy hookが配置・enableする。
手動で導入する場合は `scripts/systemd/README.md` の手順に従い、canonical timerと
legacy timerを二重enableしない。

## 関連ページ

- [[WebUI]] — ブラウザからの操作と認証
- [[配信基盤|Streaming]] — 配信エンコーダ・リレー・再接続
- [[番組コーナーと自動ローテーション|Corners]] — コーナーの規則と失敗時
- [[反映と監視|Deploy-and-Monitoring]] — デプロイ・診断・監視
- [[トラブルシューティング|Troubleshooting]] — 症状からの逆引き
