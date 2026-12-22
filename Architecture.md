# アーキテクチャ

設計の一次情報は [docs/architecture.md](https://github.com/azumag/docich/blob/main/docs/architecture.md)、
本番の責務境界は `docs/adr/0006-soviet-game-only-repository-boundary.md` と
`docs/adr/0007-direct-stream-single-owner-supervisor.md`、移行の現状は
`docs/operations/common-migration-ledger.md` を参照する。本ページはそのダイジェストである。

## 基本方針

1. **ディスプレイを生かし、ゲームとコーナーだけを入れ替える**。ゲーム切替は共通の
   GameSwitch coordinator が行い、`display` / `audio` / `stream` は維持する。
   本番の配信エンコーダは `docich-stream.service` が唯一の所有者であり、
   ゲーム切替やコーナー開始で再起動しない。
2. **OBS は使わず FFmpeg 直結**。本番は `docich-stream.service` が `:99` の画面と
   `soren_null` の音声を取り込み、必要なら `docichcc` と `libx264 a53cc` でネイティブ字幕を付ける。
   配信先の鍵は `soren-rtmp-relay.service`（とRTMPSブリッジ）が保持し、エンコーダは
   loopbackのリレーへ送る。
3. **ゲームは「アダプタ」で抽象化する**。lifecycle（start/stop/alive）と AI I/O
   （observe/act）の契約を実装する。現在の主なアダプタは `retroarch` / `cli` / `native` /
   `browser` / `soren` / `soren91` で、コーナー用には view や program を扱う adapter がある。
   配信・切替・エージェントループはアダプタの中身を知らない。
4. **brain（AIの頭脳）は差し替え可能にする**。標準は「観測JSONをstdin、行動JSONをstdout」の
   command brain。半熟英雄はscript bot、Robotsはresolver brain、NetHackは専用brainを使う。
   Sorenのようにゲーム側に既存の自動化がある場合はagentを無効にする。
5. **依存は最小に**。オーケストレータは Python 3.12+ の標準ライブラリを基本とする。
   取引・TTS・字幕など、必要な機能だけ専用の仮想環境や外部コマンドを使う。
6. **ROM・ストリームキーはリポジトリに置かない**。ROMは自己吸い出し品を `games/roms/` に置き、
   ストリームキーや資格情報は環境変数・owner-onlyファイルだけに置く。

## 本番の全体構成

```
xvfb.service（:99） / user@1001 の PulseAudio（soren_null）

soren-runtime.service
  ├─ Sorenのゲーム（Unity WebGL、:99のゲーム窓、Playwright/CDP）
  └─ 音声・ラジオ・コメント・改善などのworker（soviet_now側の起動管理）

docich-stream.service
  └─ FFmpeg（TwiCa有効時は bin/docich-twica-ffmpeg）
       └─ RTMP loopback → soren-rtmp-relay.service → 配信先
                            ↑ soren-rtmps-bridge.service（RTMPS宛先）

docich-shared-overlay.service（:99に重ねる共通レール・サイドバー）
docich-bgm.service / docich-audio-priority.service / docich-twica-common.service
docich-webui.service（Tailscale経由）
docich-corner-rotation.timer → GameSwitch / program slot → 各コーナー
docich-live-worker / docich-market-worker / docich-free-strategy-worker（取引）
```

開発・汎用プロファイル（`config/docich.toml`）では、`docich up` が tmux セッション
`docich` の中に `display`（Xvfb `:98`）/ `audio`（`docich_sink`）/ `stream`（`mode="null"` が既定）/
`game` / `agent` を作り、各windowを `docich run <component>` の監督ループで動かす。
本番の `config/docich.soren-live.toml` は `display.number = 99`、`managed = false`、
`audio.enabled = false`、`stream.mode = "null"` で、SorenのXvfb・Pulse・エンコーダを
所有しない。

## アダプタ契約

```python
class Adapter:
    def command(self) -> list[str]:          # ゲーム本体の起動コマンド
    def prepare(self) -> None:                # 起動前フック（cfg生成・ROM確認など）
    def cleanup(self) -> None:                # 停止後フック
    def observe(self) -> Observation:         # 現在の画面/状態を取得
    def act(self, action: Action) -> None:    # 行動を注入
```

- `cli` アダプタは専用tmuxセッション `docich-game` でゲームを動かし、xtermが読み取り専用で
  映す。生死はtmuxセッションで判定し、観測は `tmux capture-pane -p` のテキスト
  （`kind: "text"`）、入力は `send-keys`。
- `retroarch` は `dbus-run-session -- retroarch --config <生成cfg> -L <core> <rom>` で起動し、
  観測はスクリーンショット（`kind: "screenshot"`）、入力は XTEST（`windowfocus --sync` 後に
  keydown/keyup、押下時間を保持）。
- `native` は SDL/X11 のネイティブウィンドウを扱う。
- `soren` は `game_lifecycle` broker と境界・停止・復帰をやり取りする。`soren91` は
  Mac/Windowsのリモートレンダラーへ接続する。
- コーナー用の `view` / `program` adapter は、960×540または全画面の情報画面を
  GameSwitchの共通lifecycleで表示する。

### 観測・行動JSON

観測の例（`cli`）:

```json
{"game": "nethack", "title": "NetHack", "adapter": "cli",
 "kind": "text", "text": "80x24 の端末画面ダンプ...", "meta": {}}
```

行動は `{"actions": [...]}` または単発オブジェクトで、`pad`（意味ボタン、retroarch）/
`key` / `text` / `special` / `mouse` / `wait` がある。
`pad` の意味ボタンから物理キーへの解決はアダプタの責務である。
コーナーの画面は `docs/broadcast-html-view-standard.md` の標準（翻訳UIを出さないChromium引数、
`<html lang="ja" translate="no">`、view sessionへ渡すcapabilityの制限）に従う。

## マルチリポジトリ構成

| リポジトリ | 役割 |
|---|---|
| **docich**（親、本リポジトリ） | 制御プレーン、配信エンコーダ、共通オーバーレイ、コーナーローテーション、音声・コメント・ラジオの共通部品、取引、監視、ゲーム非依存の実装 |
| `games/soviet_now`（submodule） | Soren（ソ連ゲーム）のゲーム実装・戦略・改善と、Sorenの起動管理・ゲーム専用worker。本番のゲーム実行とworkerを所有する |
| `games/hanjuku-sfc-speedrun`（submodule） | 半熟英雄のRTAチャート・ゲーム機構データ。script botの知識ベース |

soviet_nowの配信共通部分は段階的にdocichへ移っている。2026-12-22時点では、エンコーダ
（`docich-stream.service`）、共有オーバーレイ（`docich-shared-overlay.service`）、BGM
（`docich-bgm.service`）、TwiCa共通前景（`docich-twica-common.service`）がdocich所有である。
コメント分類器・視聴者記憶・プロンプト・翻訳・出力ガード・VOICEVOX合成・字幕・LLMディスパッチ
などもdocich側の正本を使う。音声・ラジオ・コメントのworker起動やゲーム固有処理は
soviet_now側に残る。詳細と未移行項目は `docs/operations/common-migration-ledger.md`。

## Soren共存の原則

本番VMではSorenが同じ`:99`と`soren_null`を使う。docichは名前空間と所有権を分離する。

| リソース | 本番の所有 | docich側の扱い |
|---|---|---|
| Xディスプレイ | `xvfb.service` / `:99` | `display.managed = false` で接続するだけ。起動・停止しない |
| PulseAudio | `user@1001` のユーザーマネージャ | `soren_null` を再利用し、デーモンを起動・所有しない。`docich_sink` は開発用 |
| 配信エンコーダ | `docich-stream.service` | 唯一の所有者。ゲーム切替・コーナー開始で再起動しない |
| 共通オーバーレイ | `docich-shared-overlay.service` | `:99` に重ねる。ゲームとは独立 |
| ゲーム実行 | `soren-runtime.service`（Soren） | ゲーム切替は broker 経由。`start_all.sh` を起動コマンドにしない |
| 配信先の鍵 | `soren-rtmp-relay.service` | エンコーダはloopbackのリレーだけを使う |

docichのdeployやゲーム切替は、Sorenの所有権を奪わない。ゲームの停止・再起動を共通基盤の
停止へ伝播させず、ゲーム切替のために配信全体のserviceを再起動しない。

## コーナーと共通部品

- コーナーの登録・選択・予告・失敗時は [[番組コーナーと自動ローテーション|Corners]]。
- コメント応答は [[視聴者コメントと応答|Comments]]、ラジオ・音声・字幕は
  [[ラジオと音声|Radio-and-Speech]]。
- 配信エンコーダ・リレー・タイトル・OAuthは [[配信基盤|Streaming]]。
- モデルチェーンは [[AIモデルの使い分け|AI-Models]]、取引は [[模擬売買と実売買|Trading]]。
- 反映・監視・タイマーは [[反映と監視|Deploy-and-Monitoring]]。

## 詳細はこちら

- [docs/architecture.md](https://github.com/azumag/docich/blob/main/docs/architecture.md) — 設計の一次情報（アダプタ契約・配信コマンド・設定スキーマ・リスク）
- [docs/adr/0006-soviet-game-only-repository-boundary.md](https://github.com/azumag/docich/blob/main/docs/adr/0006-soviet-game-only-repository-boundary.md) — docich/soviet_nowの責務境界
- [docs/adr/0007-direct-stream-single-owner-supervisor.md](https://github.com/azumag/docich/blob/main/docs/adr/0007-direct-stream-single-owner-supervisor.md) — 配信エンコーダの単一所有
- [docs/operations/common-migration-ledger.md](https://github.com/azumag/docich/blob/main/docs/operations/common-migration-ledger.md) — 移行台帳
- [[トラブルシューティング|Troubleshooting]] — 症状からの逆引き
- [[対応ゲーム|Games]] — 各アダプタの実例
