# 対応ゲーム

ゲーム定義は `config/games/<name>.toml`（1ゲーム1ファイル）にある。
`bin/docich games` で一覧とアダプタ・agent有効/無効を確認でき、
`bin/docich doctor` で依存コマンドを点検できる。
コーナーでの自動抽選は `config/docich.soren-live.toml` の `[corner_rotation].corners` が決める。

## 一覧

`コーナーでの扱い` は本番カタログ上の扱いである。テキストベースゲームコーナーは
17本のCLIゲームを1つの親枠 `text-game` にまとめ、実行時に1本を抽選する。

| ゲーム | アダプタ | コーナーでの扱い | AI・操作 | 設定・詳細 |
|---|---|---|---|---|
| astra | `cli` | `text-game` の自動抽選 | agent無効。wrapperが `--demo` の自律シティツアーを上映 | `config/games/astra.toml`、`docs/games/astra.md` |
| astroterm | `cli` | `text-game` の自動抽選 | agent無効。wrapperが星空の高速アニメーションを上映 | `config/games/astroterm.toml`、`docs/games/astroterm.md` |
| awkaster | `cli` | `text-game` の自動抽選 | agent無効。wrapperが自動操作でダンジョンを探索 | `config/games/awkaster.toml`、`docs/games/awkaster.md` |
| bastet | `cli` | `text-game` の自動抽選 | agent有効（`command`、`brains/bastet/brain.py`、500ms）。開始・再開はwrapper | `config/games/bastet.toml` |
| chess-tui | `cli` | `text-game` の自動抽選 | agent無効。wrapperが同梱PGNをオートプレイ | `config/games/chess-tui.toml`、`docs/games/chess-tui.md` |
| connect4 | `cli` | `text-game` の自動抽選 | agent無効。selfplay wrapperが先読みして自動対戦 | `config/games/connect4.toml` |
| freedroid | `native` | カタログ外（手動・開発用） | agent無効（brain未接続）。SDL/X11のnativeアダプタ | `config/games/freedroid.toml` |
| gnurobots | `cli` | `text-game` の自動抽選 | agent無効。resolver scriptが自走し、wrapperが試合境界を表示 | `config/games/gnurobots.toml` |
| 半熟英雄（[[Game-Hanjuku-Hero]]） | `retroarch` | 独立コーナー `hanjuku-hero` で自動抽選（ROM/coreが揃うVMのみ） | script bot（`brains/hanjuku/bot.py`、1500ms）。LLMはチャート調整・JEV・実況のみで操作入力に使わない | `config/games/hanjuku-hero.toml`、`docs/games/hanjuku-hero.md` |
| 半熟英雄 スピードラン | `retroarch` | 独立コーナー `hanjuku-speedrun`、`manual_only = true` で手動のみ | script bot（`brains/hanjuku_speedrun/bot.py`）。予想は無効 | `config/games/hanjuku-speedrun.toml`、`docs/features/hanjuku-speedrun-corner.md` |
| minesweeper | `cli` | `text-game` の自動抽選 | agent無効。selfplay wrapperが論理的に安全なマスを開く | `config/games/minesweeper.toml` |
| moon-buggy | `cli` | `text-game` の自動抽選 | agent有効（`command`、`brains/moon-buggy/brain.py`、200ms）。未評価候補があるとABBA4試合で比較 | `config/games/moon-buggy.toml` |
| NetHack（[[Game-NetHack]]） | `cli` | 独立コーナー `nethack` で自動抽選 | agent有効（`brain = "nethack"`、1500ms）。3D盤面・観戦・長期攻略・narration。strategist/shadowは既定無効 | `config/games/nethack.toml`、`docs/games/nethack.md` |
| ninvaders | `cli` | `text-game` の自動抽選 | agent無効。wrapper内の検証済みpolicy runnerが実プレイ | `config/games/ninvaders.toml` |
| nsnake | `cli` | `text-game` の自動抽選（`target_matches_by_game = { nsnake = 1 }`） | agent有効（`command`、`brains/nsnake/brain.py`、500ms）。開始・再開はwrapper | `config/games/nsnake.toml` |
| pacman4console | `cli` | `text-game` の自動抽選 | agent有効（`command`、`brains/pacman4console/brain.py`、150ms）。29x32、`cell_aspect = "1:2"` の水平補正のみ例外 | `config/games/pacman4console.toml` |
| pokete | `cli` | `text-game` の自動抽選 | agent無効。外部オートプレイヤーがPTY経由で操作 | `config/games/pokete.toml`、`docs/games/pokete.md` |
| robots | `cli` | `text-game` の自動抽選 | agent有効（`brain = "resolver"`、800ms）。試合境界の待ち上限は7200秒 | `config/games/robots.toml`、`docs/games/robots.md` |
| sokoban | `cli` | `text-game` の自動抽選 | agent無効。selfplay wrapperが解法を探索 | `config/games/sokoban.toml` |
| soren91（メリケン） | `soren91` | 独立コーナー `meriken` で自動抽選（接続情報ファイルが必要） | agent有効（`soren91/main.mjs`、コーナー終了時に停止）。Mac/Windowsのリモートレンダラー | `config/games/soren91.toml`、`docs/operations/soren91-macos-agent.md` |
| soren game（[[Game-Sorengame]]） | `soren` | カタログ外。コーナーの無い時間の本編で、一部コーナー中は裏で進行し小窓に映る | agent無効。操作AIはsoviet_nowのgame-only lifecycleが所有 | `config/games/sorengame.toml`、`docs/games/sorengame.md` |
| twenty48 | `cli` | `text-game` の自動抽選 | agent無効。selfplay wrapperが盤面を評価して自動プレイ | `config/games/twenty48.toml` |
| wumpus | `cli` | `text-game` の自動抽選 | agent無効。wrapperの内蔵オートプレイヤーが操作 | `config/games/wumpus.toml`、`docs/games/wumpus.md` |

補足:

- `cli` ゲームの生死は専用tmuxセッション `docich-game` の生死で判定し、xtermは読み取り専用で
  映すだけである。入力を送るには `bin/docich send` を使う。
- 半熟英雄・NetHack・PAPER・メリケン・ついたて将棋・天気などは、`text-game` とは別の
  独立したコーナー行を持つ。詳しくは [[番組コーナーと自動ローテーション|Corners]]。
- `soren91` はコーナー専用の `soren91` アダプタで、Mac/Windowsのエージェントへ接続する。
  `soren game` は `soren` アダプタで、Sorenのgame_lifecycle brokerと境界・停止をやり取りする。
  `start_all.sh` をゲームの起動コマンドにしてはならない。

## 新しいゲームを追加する

1. `config/games/<name>.toml` を書く。`[game]`（名前・タイトル・`adapter`）、
   アダプタ固有セクション（`[cli]` / `[retroarch]` / `[browser]` / `[native]` / `[soren]`）、
   `[agent]`、`[lifecycle]`、`[twitch]`（カテゴリID・カテゴリ名・タイトル接頭辞）を設定する。
   `[twitch]` の無いゲームはテストで検出される。
2. 自動コーナーに載せる場合は `config/docich.soren-live.toml` の `[corner_rotation].corners` に
   行を追加する。CLIゲームなら `text-game` の `games` 配列へ足すのが基本。
   実行ファイルが無い環境では抽選されないよう `[retro_corner].requires` を設定する。
3. `bin/docich doctor` で依存コマンドを、`bin/docich games` で定義の読み込みを確認する。
4. ローカルで `bin/docich start <name>` を試す。コーナーから起動する場合は
   GameSwitchの境界・復帰と、配信・音声のPIDが維持されることを確認する。

アダプタ契約・観測/行動JSON・表示ルールは [[アーキテクチャ|Architecture]] と
[[ゲーム映像の表示ルール|Game-Presentation]] を参照する。
