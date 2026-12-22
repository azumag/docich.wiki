# docich wiki

docich は、VM 上で AI がゲーム・番組コーナーを進行し、その画面と音声を配信するための
制御基盤・共通部品のリポジトリである。ゲームはアダプタ（`retroarch` / `cli` / `native` /
`browser` / `soren` / `soren91`、およびコーナー用のprogram adapter）で抽象化し、
ゲーム切替・コーナーローテーション・配信エンコーダ・共通オーバーレイ・音声・コメント・
ラジオ・取引・監視をゲームから独立して扱う。

この wiki は入り口・運用ハンドブックである。詳細な設計・手順は複製せず、repo の `docs/` と
`README.md` を一次情報として要約する。**記載が repo 側と食い違う場合は repo 側
（`docs/`、`config/`、コード）が正しい。**

## 現在地（2026-12-22 実測）

本番は docich の owner-only VM gateway で配備され、`soren-runtime.service` が Soren の
ゲーム実行と各種workerを所有する（`:99` の画面は `xvfb.service`、PulseAudio はユーザーマネージャが所有）。配信エンコーダは
`docich-stream.service` が唯一の所有者であり、ゲーム切替やコーナー開始で再起動しない。

動作中の主な常駐サービス:

- 配信・表示・音声: `docich-stream`、`soren-rtmp-relay`、`soren-rtmps-bridge`、
  `docich-shared-overlay`、`docich-bgm`、`docich-audio-priority`、`docich-twica-common`
- 制御・取引・改善: `soren-runtime`、`docich-webui`、`docich-free-strategy-worker`、
  `docich-resolver-improve`、`docich-resolver-improve-gnurobots`、`docich-live-worker`、
  `docich-market-worker@fx` / `@stocks`

動作中の主な timer: `docich-corner-rotation`（`docich-retro-corner` はそのalias）、
`docich-game-switch-fifo`、`docich-host-metrics`、`docich-twitch-oauth-refresh`、
`docich-kick-oauth-refresh`、`docich-stream-raid`（機能は既定無効）、
`docich-agent-state-retention`、`docich-opencode-retention`、`docich-ohlcv-daily`、
`docich-paper-corner`、`docich-paper-corner-watchdog`、`docich-market-corner@fx` / `@stocks`、
`docich-market-improve@fx` / `@stocks`、`docich-shared-overlay-memory-guard`、
`docich-soren-deadline-audit`。

主な機能:

- **番組コーナー**: `docich-corner-rotation.timer` が毎分判定する24時間ローリング
  ローテーション。本番は30分間隔、終了後ギャップは short 15分 / medium 30分 / long 30分、
  同一コーナーのクールダウンは24時間。テキストベースゲーム17本、NetHack、半熟英雄、
  暗号通貨PAPER、ソ連ゲーム91、ついたて将棋、天気、時事ニュース、予想王、同志カード、
  TRPG、AI探偵ミステリー、共産主義法律シミュレーター、見聞、研究論文、AI文明観察などが登録される。
  連鎖パズル対戦は停止中、半熟英雄スピードランは手動のみ、特別コーナー（OBS/SRT）は
  カタログ外の手動専用である。
- **裏進行と小窓表示**: テキストベースゲーム・NetHack・半熟英雄のコーナー中も、ソ連ゲームを
  止めずに裏で進め、共有オーバーレイの小窓（PiP）に映す（[[soren game|Game-Sorengame]]）。
- **配信**: docich-stream が単一エンコーダ・自動再接続・Pulse監視・TwiCa前景を所有し、
  RTMPリレーとRTMPSブリッジが配信先の鍵を保持する。48時間切断とJST正午監査、
  Twitch/KickのOAuth自動更新、新記録クリップ、共有オーバーレイが動く。
  貼り直し前のTwitchレイドとCreator Goals監視は実装済みだが既定は無効である。
- **コメント・ラジオ・音声**: Twitch/YouTube/Kickの受信と応答（Discordは別系統で既定停止）、Jev/heuristic分類、
  視聴者ごとの記憶、条件付き画面参照、英語コメントの英訳、バグ報告のIssue化、
  ラジオ27コーナーと時事ニュース、VOICEVOXのエンドポイント切替と読み補正、
  再生キュー、ネイティブTwitch字幕、フォールバックBGM。
- **取引**: 暗号資産PAPERと自由戦略研究、PAPER→LIVEの自動昇格判定、安全ゲート付きの
  LIVE worker（既定は読み取り専用、`--spot-order-sender` と制御ファイルで明示有効化）、
  株式・FXのペーパートレード。この wiki には残高・損益の実数値を書かない。
- **WebUI**: Tailscale経由でモデルチェーン、バックオフ、ピーク帯、コーナー、LIVE、
  配信、オーバーレイ、音声、予想、プロンプト、統計、健全性を操作する。
- **運用**: PR → CI → protected main → `VM operations` → owner-only gateway の経路で反映。
  read-only diagnostics、コーナー監視、storage監視、deploy停止検知、CI夜間監視が動く。

Phase の経緯は短く: Phase 1 で CLI・設定・監督ループ・3アダプタを実装し、Phase 2 で
半熟英雄のbrainと実機検証、Phase 3 でwatchdog・rotate・systemd・字幕を追加した。
その後、共通部品化と本番移行が進み、配信エンコーダ・共有オーバーレイ・BGM・TwiCa・
コメント/ラジオの共通部品・コーナーローテーションがdocich側の正本になった。
現行の責務境界と移行状況は `docs/operations/common-migration-ledger.md` と
`docs/adr/0006-soviet-game-only-repository-boundary.md` を参照する。

## 全体像

```
xvfb.service（:99） / ユーザーPulseAudio（soren_null）
soren-runtime.service（Sorenのゲーム・worker）
  └─ ゲーム（Soren） / 音声worker / ラジオ・コメントworker
docich-stream.service（配信エンコーダの唯一の所有者）
  └─ FFmpeg + TwiCa前景 → RTMPリレー → 配信先
docich-shared-overlay.service（共通レール・サイドバー）
docich-corner-rotation.timer（毎分）
  └─ GameSwitch / program slot 経由で各コーナーを開始・停止
docich-webui.service（Tailscale経由の管理画面）
docich-live-worker / market-worker / free-strategy-worker（取引）
```

ゲーム切替は共通の GameSwitch coordinator が行い、`display` / `audio` / `stream` は維持する。
詳しい契約は [[アーキテクチャ|Architecture]]、[[ゲーム切替機構|Game-Switch]]、
[[ゲームライフサイクル|Game-Lifecycle]] を参照する。

## 機能の地図

| 知りたいこと | ページ | 詳細の正本 |
|---|---|---|
| コーナーの一覧・選び方・予告・予約・失敗 | [[Corners]] | `docs/corner-rotation.md` |
| コメント受信・分類・返信・記憶・画面参照・参加 | [[Comments]] | `docs/reply-routing.md`、`docs/comment-screen-runtime.md` |
| ラジオ・時事ニュース・VOICEVOX・再生・字幕・BGM | [[Radio-and-Speech]] | `docs/radio-research.md`、`docs/twitch_closed_captions.md` |
| 配信エンコーダ・リレー・再接続・タイトル・OAuth・クリップ | [[Streaming]] | `docs/adr/0007-direct-stream-single-owner-supervisor.md` |
| PAPER・LIVE・株式FX・昇格・安全ゲート | [[Trading]] | `docs/operations/live-*.md`、`docs/operations/market-paper-corners.md` |
| モデルチェーン・フォールバック・バックオフ | [[AI-Models]] | `docs/operations/model-chain-inventory.md` |
| デプロイ・CI・タイマー・診断・監視・保守 | [[Deploy-and-Monitoring]] | `ops/vm_actions/README.md`、`docs/operations/runtime-diagnostics.md` |
| WebUIの画面・認証・API | [[WebUI]] | `src/docich/webui.py`、`src/docich/webui_resources/` |
| ゲーム一覧・アダプタ・AI | [[Games]] | `config/games/*.toml`、`docs/games/` |

## まず読む

1. [[クイックスタート|Quickstart]] — clone からローカル起動・配信有効化までの最短手順
2. [[日常運用|Operations]] — 状態確認・ゲーム切替・コーナー操作・停止・ログ
3. [[Games]] — 対応ゲーム一覧と各ゲームの個別ページ
4. [[Deploy-and-Monitoring]] — 本番反映と障害時の見方

## 全ページ

- [[Home]] — この wiki のトップページ（現在地）
- [[クイックスタート|Quickstart]] — 導入から起動・配信有効化までの最短手順
- [[日常運用|Operations]] — 状態確認・ゲーム切替・コーナー・停止再起動の運用ハンドブック
- [[Corners]] — コーナー一覧・選択規則・予告・予約・失敗時
- [[Comments]] — Twitch/YouTube/Kick/Discord、分類、記憶、画面参照、参加
- [[Radio-and-Speech]] — ラジオ・時事ニュース・VOICEVOX・再生・字幕・BGM
- [[Streaming]] — docich-stream、リレー、再接続、タイトル、OAuth、クリップ、オーバーレイ
- [[Trading]] — PAPER、LIVE、株式FX、昇格、安全ゲート
- [[AI-Models]] — モデルチェーン、フォールバック、バックオフ、確認場所
- [[Deploy-and-Monitoring]] — PR/CI/main/deploy、投影、タイマー、診断、監視
- [[Web UI (モデルチェーン/バックオフ管理)|WebUI]] — WebUIの画面・認証・API
- [[配信の明示終了|Stream-Ending]] — FFmpegを正常終了させて配信を即OFFにする手順
- [[貼り直し前の Twitch レイド|Stream-Raid]] — 48時間切断・正午監査前のレイド（既定は無効）
- [[Games]] — 対応ゲーム一覧とゲームの追加方法
- [[半熟英雄 (SFC)|Game-Hanjuku-Hero]] — RetroArchアダプタとscript bot、予想、実況
- [[NetHack|Game-NetHack]] — cliアダプタ、3D盤面、長期攻略、観戦、改善
- [[soren game|Game-Sorengame]] — sorenアダプタと本番Sorenの関係
- [[アーキテクチャ|Architecture]] — 設計ダイジェストとプロセスモデル
- [[ゲームライフサイクル|Game-Lifecycle]] — 試合完走後に旧ゲーム資源を止めるgame-onlyハンドオーバー
- [[ゲーム切替機構|Game-Switch]] — GameSwitchのトランザクションと復旧
- [[ゲーム映像の表示ルール|Game-Presentation]] — contain投影・全画面例外・オーバーレイ
- [[トラブルシューティング|Troubleshooting]] — 症状から原因・対処を逆引き
- [[T3 Code DB クリーンアップ|T3-Code-DB-Cleanup]] — T3 Code `statev2.sqlite` の履歴削除・VACUUM
- [[VM オートメーション プロンプト設定一覧|Automation-Prompts]] — VM上のスケジュールタスク一覧
- [[OCI Ampere A1 料金・容量判断|Oracle-A1-Cost-and-Capacity]] — A1の料金・容量判断
- [[コンテナ基盤プロビジョニング|Container-Host-Provisioning]] — Docker Engine + gVisorの記録
- [[半熟英雄 ローカル ドライバ/ビューア運用|Hanjuku-Local-Driver-Viewer]] — 半熟英雄のローカル検証
- [[半熟英雄 暗黙の状態マシン一覧|Hanjuku-Implicit-State-Machines]] — botの暗黙状態マシン監査

一次情報:
[README.md](https://github.com/azumag/docich/blob/main/README.md) /
[docs/architecture.md](https://github.com/azumag/docich/blob/main/docs/architecture.md) /
[docs/operations/runtime-diagnostics.md](https://github.com/azumag/docich/blob/main/docs/operations/runtime-diagnostics.md) /
[docs/operations/common-migration-ledger.md](https://github.com/azumag/docich/blob/main/docs/operations/common-migration-ledger.md)
