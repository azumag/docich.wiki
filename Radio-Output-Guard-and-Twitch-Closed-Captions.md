# ラジオ出力ガード、Say安定化、Twitch Closed Captions

最終更新: 2026-08-15

## 完了状態

Soren本番では、次の3経路を一体で改善した。

1. モデルのthinking、Web検索途中、tool traceをラジオやコメントの完成原稿として読ませない。
2. VOICEVOX/Sayの競合を抑え、前景音声を優先しながら背景ラジオを延期・再試行する。
3. 日本語音声チャンクと英語字幕を同期させ、TwitchネイティブCCとしてH.264へ埋め込む。

2026-08-15時点で、コード、GitHub main、本番VM、system serviceは同期済みである。
本番配信はcustom FFmpegを使用し、Twitchプレイヤーでは字幕を明示的に有効化した後、
英語字幕の表示、切替、clearを確認した。長いラジオ字幕も32文字×2行の上限内で表示され、
字幕失敗によって日本語音声が中断しないことを確認した。

- docich Issue: [#1](https://github.com/azumag/docich/issues/1)
- reusable implementation: [docich PR #3](https://github.com/azumag/docich/pull/3)
- production integration: [soviet_now PR #98](https://github.com/azumag/soviet_now/pull/98)

## 全体構成

```mermaid
flowchart LR
    M["Model / Web search output"] --> G["Final-output guard"]
    G -->|"completed script only"| J["Japanese speech chunks"]
    J --> Q["Foreground-priority TTS queue"]
    Q --> V["VOICEVOX / Say"]
    J --> T["Loopback JA to EN translation"]
    T --> P["Exact JSON + 32 x 2 plan"]
    P -->|"prepare / commit / clear"| S["Private Unix socket"]
    S --> F["FFmpeg docichcc filter"]
    F --> A["AV_FRAME_DATA_A53_CC"]
    A --> X["libx264 -a53cc 1"]
    V --> U["PulseAudio"]
    U --> X
    X --> R["RTMP relay -> Twitch"]
```

音声が主経路で、字幕は補助経路である。翻訳、plan検証、socket、FFmpeg字幕機能の
どこかが失敗しても、字幕だけを落として音声と映像を継続する。

## 1. thinking・検索途中を読ませない

従来は `WebFetch` やtool名を含む行だけを削除していたため、禁止語を含まない作業メモが
完成原稿の前に残る可能性があった。修正後は行単位の禁止語削除ではなく、完成出力の
境界を判定する。

- `<final>` / `<assistant_response>` がある場合は、最後の明示的な完成文だけを採用する。
- fact-check用のsafe-script envelopeでは、前段の作業メモを捨てる。
- untagged出力は、作業メモと完成文の境界を安全に証明できる場合だけ完成側を採用する。
- `analysis`、`thinking`、tool/function call、Web検索進捗、protocol断片が残れば破棄する。
- 正常な完成原稿は変更しない。
- 完成文と断定できない場合は空にし、既存fallbackまたは読み上げskipへ渡す。

guardはprovider wrapperだけでなく、共通生成経路とon-air sanitizerにも適用している。
実際の混合出力fixtureでは完成原稿だけが残り、tool-only出力は0バイトになる。

## 2. Say / VOICEVOXの安定化

### 原因

背景ラジオの事前合成と、コメント・改善進捗などの前景音声が同じVOICEVOX lockを
競合していた。長いラジオがlockを続けて取り直すと、生成済み原稿があっても前景側が
待ち時間を超え、Say失敗として残ることがあった。

### 修正

| 対象 | 動作 |
|---|---|
| 前景音声 | PID・heartbeat付きpriority waiterを公開し、lockを長めに待つ |
| 背景ラジオ | waiterを検出したら終了code 75で譲り、後で再試行 |
| 長いラジオ | チャンク境界でlockを解放し、前景が割り込めるようにする |
| deferred radio | 30秒から最大300秒のbackoffで再試行し、原稿を捨てない |
| stale state | PID生存とheartbeatで、所有者不在の状態だけを回収 |
| failure warning | `played.log` の連続した最終失敗だけを数え、成功・skipでreset |

字幕カナリア中には、内部生成playlistの相対WAV pathをもう一度playlist基準で解決し、
pathが二重になる問題も見つかった。内部生成WAVは絶対path、外部deferred bundleは
従来どおり相対pathという2契約を分離し、回帰テスト後に本番へ反映した。

## 3. 字幕planのtrust boundary

音声チャンクはloopback HTTPのOpenAI互換endpointへまとめて送り、応答は次の完全一致
schemaだけを受理する。

```json
{"translations":["First caption.","Second caption."]}
```

次の出力はJSONらしい部分を抽出せず、その試行全体を破棄する。

- 前後の説明、thinking、Web検索やtoolの進捗
- Markdown code fence
- 余分なkey、重複key
- チャンク数と異なる配列
- 非文字列、空文字、長すぎる英文

MiniMax M3にはJSON modeと `reasoning_effort=none` を明示する。形式不正は同一モデルへ
最大3回再依頼できるが、接続失敗やtimeoutでは同じ長時間待ちを繰り返さず次モデルへ移る。

生成後とplan読込時の両方で、protocol v1、完全schema、連番、英語本文とpageの一致、
conservative ASCII、1行32文字、最大2行を検証する。socket clientも送信直前に32×2を
再検証するため、改ざんされたplanを表示経路へ通さない。

## 4. 音声同期とUnix IPC

各発話は安定した `executionId`、各pageは0〜31の番号を持つ。

1. `prepare`: 音声開始前に字幕pageを準備する。
2. `commit`: 対応する音声チャンクの再生開始境界で表示する。
3. 再生中に次pageをprepareする。
4. `clear`: 発話終了時に字幕を消す。
5. `reset`: 手動検証・復旧時に状態を初期化する。

古いexecutionの遅延clearは `STALE_EXECUTION` として拒否され、新しい発話の字幕を消さない。
1接続1件のversion付きNDJSONで、requestは4 KiB以下、本文はBase64 ASCIIで運ぶ。
clientは応答のprotocol versionと期待eventを検証する。

socket親directoryはowner専用 `0700`、socketは `0600` である。filterはsymlink、通常ファイル、
別所有者、稼働中socketを置換せず、owner自身のstale socketだけを安全に回収する。

## 5. FFmpeg native transport

`docichcc` video filterはlibcaptionでpop-on CEA-608を作り、FFmpeg `ccfifo`で映像fpsへ
合わせ、`AV_FRAME_DATA_A53_CC` side dataとしてframeへ付加する。`libx264 -a53cc 1`が
H.264 SEIへ格納し、TwitchがネイティブClosed Captionsとして認識する。

| Dependency | Version | Commit |
|---|---|---|
| FFmpeg | n6.1.1 | `e38092ef9395d7049f871ef4d5411eb410e283e0` |
| libcaption | v0.8 | `e8b6261090eb3f2012427cc6b151c923f82453db` |

canonical sourceはdocichの `native/ffmpeg/` にある。Soren本番は現在、同じfilter/buildの
compatibility copyを使用する。version付きartifact依存へ移行するまでは両repoを同じ
変更windowで同期する。

## 6. 検証結果

### Native PoC

| Gate | Result |
|---|---:|
| prepare | 297.269 ms |
| commit | 0.009 ms |
| clear | 66.598 ms |
| A/53 payload | 51 |
| decoded English | pass |
| stale socket replacement | pass |
| live socket collision refusal | pass |
| stale execution clear refusal | pass |

### 20-cycle stress

| Gate | Result |
|---|---:|
| lifecycle | 20 / 20 passed |
| prepare p95 | 303.980 ms |
| commit p95 | 37.991 ms |
| clear p95 | 103.885 ms |
| acceptance bound | <= 500 ms |
| first and twentieth caption decode | pass |

### 本番ライブ経路

- custom FFmpeg、`docichcc`、libx264 `a53cc`、private socketをactiveとして確認した。
- 約29.94 fpsとA/V sync probeを確認した。
- ローカルrelay出力からA/53 payloadと固定英文を再復号した。
- encoderだけの再起動ではTwitch側が利用不可のままだったため、RTMP relayも再接続した。
- Twitchプレイヤーで字幕が利用可能になり、明示的に表示を有効化した。
- 直後はplayer reloadが必要な場合があり、reload後に本文表示を確認した。
- その後、通常の自動字幕と長いラジオで表示、page切替、clear、音声継続を確認した。

視聴者側では字幕が利用可能でも自動表示されない場合がある。Twitch player menuで
Closed Captionsを明示的に有効化する。

## 7. 実装・運用履歴

| PR | 内容 |
|---|---|
| [soviet_now #98](https://github.com/azumag/soviet_now/pull/98) | output guard、Say/VOICEVOX安定化、native CC本体 |
| [soviet_now #99](https://github.com/azumag/soviet_now/pull/99) | GitHub/local/VM統合、playlist pathとretry修正 |
| [soviet_now #102](https://github.com/azumag/soviet_now/pull/102) | socket応答protocol v1検証 |
| [soviet_now #103](https://github.com/azumag/soviet_now/pull/103) | 完全plan schemaと32×2境界の厳格化 |
| [docich #3](https://github.com/azumag/docich/pull/3) | reusable source、generic config/CLI/fail-open、docs、244 tests |

現在のmain:

- `soviet_now`: `b647179983bca7520ad3a53a83d218fa7a8aa36e`
- `docich`: `4b7d10e97cb36e7c78714c85c71f34a9ed5109ad`

## 8. Rollback

字幕障害では、まず `DOCICH_CC_ENABLED=0` にしてcaptionless direct streamへ戻す。映像・音声
の通常経路を保ち、custom FFmpeg binary、runtime code、relay、service全体を一度に変更しない。
本番source変更は必ず、VM targetと直前repository baselineのhash一致を確認し、named filesだけを
stageし、exact backupと自動rollback trapを用意してから反映する。

## 関連ページ

- [Multi-game Architecture and Soren Integration](Multi-game-Architecture-and-Soren-Integration)
- [Oracle VPS 無料枠調査](Oracle‐VPS‐無料枠調査)
