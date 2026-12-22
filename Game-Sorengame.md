# soren game (Unity WebGL)

`soren game` は docich の `soren` アダプタで扱う。本番のゲーム実行・戦略AI・改善・
音声・workerの起動は `soviet_now` が所有し、docich は game-only lifecycle の broker を
通して境界・停止・復帰を要求する。docich は `start_all.sh` をゲームの起動コマンドにしない。

本ページは要約。詳細は
[docs/games/sorengame.md](https://github.com/azumag/docich/blob/main/docs/games/sorengame.md)、
`docs/adr/0006-soviet-game-only-repository-boundary.md`、
`docs/adr/0007-direct-stream-single-owner-supervisor.md`、
`docs/operations/common-migration-ledger.md` を参照する。

## 設定と責務

`config/games/sorengame.toml` の要点:

```toml
[game]
name = "sorengame"
title = "soren game (Unity WebGL)"
adapter = "soren"
submodule = "games/soviet_now"

[soren]
root = "/home/ubuntu/soren"

[lifecycle]
require_round_boundary = true
boundary_timeout_s = 3600

[agent]
enabled = false

[jev_corner]
enabled = false
one_game = true
```

- `soren` アダプタは、Sorenの `games/soviet_now/lib/game_lifecycle.py` broker と
  `game_lifecycle_control.sh` を呼び、試合終了の境界・明示stop・資源解放・復帰の
  identityを照合する。`agent.enabled = false` は、ゲーム内の操作AIをdocichのagent
  windowで二重に動かさないためである。
- 本番のSorenは `soren-runtime.service` が所有し、ゲーム（Chrome/Unity/Playwright/CDP）と
  戦略・改善・音声・コメントなどのworkerを動かす。`:99` のXvfbは `xvfb.service`、
  `soren_null` のPulseAudioはユーザーマネージャが所有する。配信エンコーダは `docich-stream.service`、共有オーバーレイは
  `docich-shared-overlay.service` が所有する。
- `start_all.sh` はdisplay・audio・stream・supervisorまで含むSoren全体の起動経路であり、
  docichのゲーム起動コマンドにしてはならない。docichから起動するのはgame-onlyの
  lifecycle経路だけである。
- `[jev_corner]` はJEV本編プレイヤー用の手動コーナー設定で、既定は無効。
  有効化しても実API・本番配信への接続をこの設定だけで行わない。
- `config/games/soren91.toml` の `soren91` は別ゲーム・別アダプタ（リモートレンダラー）で、
  コーナー `meriken` から使う。soren game とは混同しない。

## コーナーと背景実行

- soren game は共通ローテーションのコーナーカタログには載せず、コーナーの無い時間の本編として動く。
- **裏進行（yield）**: `SOREN_YIELD_MODE_ENABLED=1` のとき、対象コーナーの開始時にソ連ゲームを
  停止せず、試合終了も待たずに配信面だけを明け渡す。ゲームは裏で進み、共有オーバーレイの
  小窓（PiP）に映る。コード既定は無効で、本番は有効である。2026-12-22 に半熟英雄のコーナーで
  yield状態（小窓表示）になっていることを確認した。
  - 対象の既定は `text-game` / `nethack` / `hanjuku-hero` / `hanjuku-speedrun`。コーナー単位で
    `SOREN_YIELD_CORNER_ALLOWLIST` により上書きできる。
  - 小窓の矩形は `overlays/broadcast_pip_presets.json` を正本とする。対応しない矩形は小窓を出さない。
  - 天気・時事ニュースなどの情報画面は既定の対象外で、従来どおりソ連ゲームを停止する。
    ソ連ゲーム91（`meriken`）は設定に書いても対象にならない。
  - 裏進行中のゲーム音声は配信に出さない。状態は `tmp/state/broadcast_yield.json` に期限付きで残る。
  - 判定は `src/docich/yield_mode.py`、実行は `src/docich/yield_driver.py`、復旧は固定operation
    `recover_soren_yield`。設計は `docs/adr/0009-sorengame-background-play.md`
    （文書の状態欄は「提案」のままだが、実装は先に進んでいる）。
- **停止と復帰**: 対象外のコーナーでは、`soren` アダプタがSorenへ境界待ちと停止を要求し、
  コーナー終了後に復帰する。ゲームの停止・再起動を配信基盤の停止へ伝播させない。
- ゲーム切替・コーナー復帰のタイトル/カテゴリは、Soren側の `update_stream_game.sh` が
  `[twitch]` 定義（Soren Game）を使って更新する。詳細は [[配信基盤|Streaming]]。

## マルチリポジトリと共通部品

- `games/soviet_now` はgit submodule（`azumag/soviet_now`）で、本番で使う版はdocichの
  gitlinkが固定する。soviet_nowのmainを更新しただけでは本番は変わらず、docichの
  gitlink更新PRとowner-only VM gatewayの投影を通す（[[反映と監視|Deploy-and-Monitoring]]）。
- docich側は配信エンコーダ、共有オーバーレイ、BGM、TwiCa共通前景、コーナーローテーション、
  コメント分類器・視聴者記憶・プロンプト・翻訳・出力ガード・VOICEVOX合成・字幕・
  LLMディスパッチなどの共通部品を正本として持つ。soviet_now側はゲーム固有処理と、
  音声・ラジオ・コメント・改善workerの起動管理を担う。
- 未移行の互換経路と削除条件は `docs/operations/common-migration-ledger.md` に記録されている。
  モデルチェーンの現在値は [[AIモデルの使い分け|AI-Models]] と
  `docs/operations/model-chain-inventory.md` を参照する（本ページでは個別モデルを列挙しない）。

## 関連ページ

- [[アーキテクチャ|Architecture]] — 責務境界とプロセスモデル
- [[ゲームライフサイクル|Game-Lifecycle]] — Soren側の二相ハンドオーバー
- [[ゲーム切替機構|Game-Switch]] — docich側の切替トランザクション
- [[配信基盤|Streaming]] — 配信エンコーダとタイトル更新
- [[対応ゲーム|Games]] — ゲーム一覧
