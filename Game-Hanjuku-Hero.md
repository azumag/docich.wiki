# 半熟英雄 (SFC)

半熟英雄 (SFC) は `retroarch` アダプタ（RetroArch + snes9xコア）で動かす。
現行の操作はLLMではなく、決定的な画面判定と入力scriptを持つ **script bot** が担当する。
本ページは要約。詳細は
[docs/games/hanjuku-hero.md](https://github.com/azumag/docich/blob/main/docs/games/hanjuku-hero.md)、
[docs/hanjuku_script_bot.md](https://github.com/azumag/docich/blob/main/docs/hanjuku_script_bot.md)
を参照する。

## ROM配置と起動

自己吸い出ししたROMを `games/roms/` に `hanjuku-hero.sfc` を置く（docichはROMの入手方法に関与しない。
ポリシーは `games/roms/README.md`）。ファイル名は `config/games/hanjuku-hero.toml` の
`[retroarch] rom` と一致させる。ROM本体はGit追跡外で、VMにのみ配置する。

```bash
bin/docich up
bin/docich start hanjuku-hero
bin/docich status
```

本番は共通ローテーションのコーナー `hanjuku-hero`、またはWebUIの手動予約から起動する。
ROM・core・実行環境が揃ったVMだけがコーナー抽選の適格になる。
`start hanjuku-hero` は配信と同じviewport設定（`viewport_x=0` / `y=90` /
`width=960` / `height=540`）をpreflightで確認する。

## コアの自動探索と音声

- `core = "auto"` は `/usr/lib/*/libretro/` を `snes9x` → `bsnes_mercury_performance` →
  `bsnes_mercury_balanced` の順に探す。固定する場合は `.so` の絶対パスを指定する。
- 音声は `audio_sink = "soren_null"`、`audio_volume_percent = 75`、`audio_latency_ms = 289`。
  ゲーム音声だけを既存の配信busへ出し、共通bus・読み上げ・他ゲームは変えない。
- 画面はコア既定の4:3を維持し、配信側のcontain投影で `(0, 90, 960, 540)` に収める。
  左余白の拡張観測カードは半熟英雄だけの例外である（[[ゲーム映像の表示ルール|Game-Presentation]]）。

## script botと操作

- `config/games/hanjuku-hero.toml` の `[agent]` は `brain = "command"` で
  `brains/hanjuku/bot.py` を1500ms間隔で起動する。画像取得・判断・入力送出までを
  決定的なルールで行い、操作経路にLLMを入れない。
- チャート版は `[hanjuku].chart_edition = "ab"`（speedrun / steady / ab）。
  新しいゲームの名前入力完了時に固定し、進行中のゲームでは切り替えない。
- `approx_map = true` は第3〜12話の公開資料から作った近似セルを使う。ボスは含まず、
  実測座標がある章は `CASTLES` 側を優先する。
- コーナーの終了条件はゲームオーバー、または実ゲーム画面が300秒変化しないこと。
  20分の時間制限はない（`ends_at = None`、`end_condition = "game_over_or_stalled"`）。
  15分ごとにエミュレータのセーブステートを取る（`periodic_savestate_s = 900`）。
- 旧LLM brain（`brains/hanjuku/brain.py`）は設計記録・互換テスト用に残るが、
  現行設定からは実行されない。

## チャート外の調整と実況

- `[hanjuku.chart_adjust]` は有効。チャートの指示が尽きたときだけ、操作経路の外で
  LLMが独自のorder列を非同期生成する。出力は城名・切り札名・unlock条件を実測済みの
  チャート事実で検証してから採用し、キー送信は決定的botだけが行う。
  `interim_jev = true` は調整待ちの間、JEVが決定的候補から次の攻撃先を1つ選ぶ。
- `[hanjuku.scene_commentary]` は有効（cooldown 25秒、max_age 20秒、timeout 15秒）。
  別consumerが確認したHP・兵数・結果・方針変更から短文を生成し、話す事実が無い・
  同じ場面・失敗・期限切れなら無音にする。
- `[hanjuku.periodic_commentary]` は有効（1800秒ごと、retry 300秒、timeout 300秒）。
  BOTではなくコーナーが起動し、直近の進行・決定・出来事からLLMが複数候補を書き、
  直近の実況と似ていない候補だけを共有音声queueで読み上げる。
  チャットやSorenコメントは投稿しない。
- どちらの実況も材料が不足・生成失敗・重複なら無音で、ゲーム入力は待たない。

## チャネルポイント予想

- `[hanjuku.predictions] enabled = true`。突破した話数を尺度に、新記録目標 `T = 過去最高 + 1`、
  中間 `M = floor(T/2)`（最低1）で4択の予想を作る。4択目は
  「画面停滞で一時終了（同じ状態から再開予定）」。
- 受付時間は `エンディング到達の受付時間 × T ÷ 12`（最短30秒）。
  新記録目標を突破した時点で受付を締めて精算し、同じ挑戦の続きで次の目標 `T+1` の
  3択予想（`next-chapter`）へ引き継ぐ。目標到達の証拠が無い停滞終了は4択目または返金で精算し、
  次目標は作らない。
- 記録は `hanjuku_progress.json` と runtime の `hanjuku_prediction_result.json` に、
  runtime/generation/leaseとフレームハッシュ付きで保存する。通信はゲーム入力lockの外で行い、
  応答を失ったPOSTは同じ内容のremoteを照合してIDを回復し、盲目的に再送しない。
- 半熟スピードランは `[hanjuku.predictions] enabled = false` で予想を行わない。
- 詳細は `docs/operations/hanjuku-predictions.md`。

## コーナーと改善

- 半熟英雄は共通ローテーションの独立コーナー（`duration_class = "long"`、自動）。
  コーナー終了後の自動改善はなく、`[hanjuku.chart_adjust]` のチャート調整と
  実況・予想が現行の改善・運用機能である。`hanjuku_improve.py` は運用者専用で、
  自動実行の経路には接続されていない。
- 半熟英雄スピードランは別コーナー（`manual_only = true`）で、同じ `hanjuku_corner` に
  `--game hanjuku-speedrun` を渡す専用operatorとWebUIから手動予約する。
  最新セーブからの再開・第1話からの新規開始は元コーナー専用で、スピードランでは拒否される。
  詳細は `docs/features/hanjuku-speedrun-corner.md`。

## 操作確認とトラブル

```bash
bin/docich send hanjuku-hero '{"type":"pad","buttons":["start"]}'
bin/docich snap
bin/docich ra-cmd SAVE_STATE
```

- `pad` の意味ボタン（`a`/`b`/`x`/`y`/`l`/`r`/`start`/`select`/方向）→物理キーの対応は
  `docs/architecture.md` §3.3。
- **起動直後に落ちる（Aborted）**: セッションD-Busが無い環境ではRetroArch 1.18のGameMode統合が
  abortする。docichは `dbus-run-session -- retroarch ...` で包んで起動する（`dbus` が必要）。
- **入力が効かない**: `input_driver = "sdl2"`、押下時間（`hold_ms` を100ms未満に下げない）、
  `windowfocus --sync` の3点を確認する。
- **画面が更新されない**: 実画面が300秒不変ならコーナーは画面停滞として終了する。
  `docs/hanjuku_script_bot.md` と [[トラブルシューティング|Troubleshooting]] を参照する。

## 詳細

- [[半熟英雄 暗黙の状態マシン一覧|Hanjuku-Implicit-State-Machines]] — botの暗黙状態マシン監査
- [[半熟英雄 ローカル ドライバ/ビューア運用|Hanjuku-Local-Driver-Viewer]] — ローカル検証
- `docs/games/hanjuku-hero.md` — ROM配置・コア選択・保存境界・トラブルシュート
- `docs/hanjuku_script_bot.md` — script botの現行仕様
- `docs/operations/hanjuku-predictions.md` — 予想の仕様
- `docs/operations/hanjuku-periodic-commentary.md` / `hanjuku-scene-commentary.md` — 実況
