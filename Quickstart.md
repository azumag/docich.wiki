# クイックスタート

対象は Ubuntu 24.04（arm64/amd64）、Python 3.12以上である。
本番VMへの反映は手動ではなく、PR → CI → main → `VM operations` の正規経路で行う。
ここではローカル・開発用プロファイルで動かす手順と、本番構成との違いをまとめる。

## 1. 導入（開発・検証環境）

```bash
# リポジトリを clone する（ゲーム実装はサブモジュールなので --recurse-submodules を付ける）
git clone --recurse-submodules git@github.com:azumag/docich.git
cd docich
# 既に clone 済みでサブモジュールが未取得の場合は代わりに:
#   git submodule update --init

# VM の依存パッケージを導入する（apt install と mkdir のみ。既存サービス・設定は変更しない）
scripts/setup_ubuntu_arm.sh

# 依存コマンド・ゲーム定義・字幕能力を点検する
bin/docich doctor
```

本番VMには docich の production checkout と、owner-only VM gateway が配備されている。
本番の状態確認は [[反映と監視|Deploy-and-Monitoring]] の `diagnostics` と [[WebUI]] を使い、
開発用の `bin/docich down` などを本番で実行しない。

## 2. ローカルで起動する

既定の `config/docich.toml` は `display = :98`、`audio = docich_sink`、
`stream.mode = "null"`（配信しない）で、Sorenの `:99` / `soren_null` と分離されている。

```bash
bin/docich up               # display(:98)/audio/stream の基盤を起動
bin/docich start nethack    # ゲームを起動
bin/docich status           # 各コンポーネントの生死・現在のゲームを確認
bin/docich snap             # スクリーンショットを撮る（run/screenshots/）
bin/docich switch hanjuku-hero
bin/docich down             # 開発用プロファイルの全停止
```

より詳しい日常操作は [[日常運用|Operations]]、ゲーム一覧は [[対応ゲーム|Games]] を参照する。

## 3. 本番の構成（参考）

本番の `config/docich.soren-live.toml` は `display.number = 99`、`managed = false`、
`audio.enabled = false`、`stream.mode = "null"` で、SorenのXvfb・PulseAudio・エンコーダを
所有しない。配信エンコーダは `docich-stream.service` が唯一の所有者で、
Sorenのゲームは `soren-runtime.service` が動かす。コーナーは `docich-corner-rotation.timer` が
毎分判定する。詳細は [[配信基盤|Streaming]] と [[アーキテクチャ|Architecture]]。

## 4. 配信を有効にする（開発用）

既定では配信しない。ローカル確認は `stream.mode = "file"`、実配信は `stream.mode = "rtmp"` を
明示し、ストリームキーは環境変数だけで渡す（設定ファイル・Git・Issue・Wiki・ログへ書かない）。

```bash
export DOCICH_STREAM_KEY="<配信キー>"
bin/docich up
```

本番の配信開始・停止・再接続・OAuth・タイトル更新は [[配信基盤|Streaming]] と
[[WebUI|WebUI]] のStreamタブ、[[配信の明示終了|Stream-Ending]] を参照する。

## 5. 半熟英雄を動かす

1. 自己吸い出ししたROMを `games/roms/` に `hanjuku-hero.sfc` を置く（docichはROMの入手方法に関与しない。
   ポリシーは `games/roms/README.md`）。
2. 開発用プロファイルで `bin/docich start hanjuku-hero` を実行する。
   本番のコーナーは自動ローテーションまたはWebUIの手動予約から起動する。

操作はLLMではなくscript bot（`brains/hanjuku/bot.py`）が行う。
詳細は [[半熟英雄 (SFC)|Game-Hanjuku-Hero]] を参照する。

## 6. 字幕・音声・コメント・取引

- ネイティブTwitch字幕はコード既定では無効のopt-in（本番は有効化済み）。`docs/twitch_closed_captions.md` と
  [[ラジオと音声|Radio-and-Speech]] を参照する。
- コメント応答・ラジオ・BGM・再生キューは [[視聴者コメントと応答|Comments]] と
  [[ラジオと音声|Radio-and-Speech]]。
- PAPER/LIVE/株式FXは [[模擬売買と実売買|Trading]]、モデル設定は
  [[AIモデルの使い分け|AI-Models]]。

## 7. 次に読む

1. [[日常運用|Operations]] — 状態確認・ゲーム切替・コーナー・停止・ログ
2. [[対応ゲーム|Games]] — 対応ゲーム一覧と追加方法
3. [[番組コーナーと自動ローテーション|Corners]] — コーナーの仕組み
4. [[反映と監視|Deploy-and-Monitoring]] — 本番反映と診断
