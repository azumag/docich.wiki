# ラジオ出力ガードとTwitch Closed Captions

最終更新: 2026-08-15

## 概要

ラジオ生成時にモデルのthinking、Web検索の途中経過、tool traceが読み上げへ混入する問題を防ぎ、その同じVOICEVOX日本語音声に同期した短い英語字幕を、OBSや字幕専用proxyを使わずTwitchへ送る構成を実装した。

今回の変更は次の2本立てである。

1. **ラジオ出力ガード** — モデルの混合出力から完成原稿だけを取り出し、判断できない出力は読み上げない。
2. **ネイティブClosed Captions** — VOICEVOXの音声チャンクと英語字幕を対応させ、カスタムFFmpegでCEA-608/A/53字幕としてH.264へ埋め込む。

> [!IMPORTANT]
> コード、非配信PoC、対象回帰試験までは完了している。Wiki掲載時点では、本番VMへの配置、サービス再起動、Twitch実配信、CCボタンによる表示確認は実施していない。

関連Issue: [#1 FFmpeg直配信でVOICEVOX日本語音声と同期した英語Closed CaptionsをTwitchへ送信する](https://github.com/azumag/docich/issues/1)

## 発端: thinkingが読み上げられる経路

実際のラジオ生成ログでは、完成原稿の前に次のような作業メモが同じ出力へ含まれていた。

- Web取得を使えないことの説明
- 自分の知識で候補を選ぶという作業方針
- ニュース候補の箇条書き
- 区切り線の後に完成原稿

従来処理は `WebFetch` やtool名を含む行だけを削除していたため、それらの語を含まない作業メモが残り、TTSへ渡る可能性があった。行単位の禁止語削除ではなく、完成文の境界を判定する方式へ変更した。

## 全体構成

```mermaid
flowchart LR
    M["Model / web search output"] --> G["Final-output guard"]
    G -->|"completed script only"| R["Radio parser / sanitizer"]
    R --> J["Japanese speech chunks"]
    J --> V["VOICEVOX synthesis"]
    J --> T["Local JA to EN translation"]
    T --> P["Strict 32 x 2 caption plan"]
    P -->|"prepare / commit / clear"| S["Private Unix socket"]
    S --> F["FFmpeg docichcc filter"]
    F --> A["AV_FRAME_DATA_A53_CC"]
    A --> X["libx264 with a53cc enabled"]
    V --> U["PulseAudio"]
    U --> X
    X --> L["Local RTMP relay to Twitch"]
```

## 1. ラジオ出力ガード

### 処理方針

`lib/model_output_guard.py` を追加し、provider固有wrapperと `ai_generate_list` 後の共通経路の両方で実行する。

- `<final>` / `<assistant_response>` があれば、最後の明示的な完成文だけを採用する。
- fact-check用の `===SAFE_SCRIPT===` envelopeは、前段の作業メモを捨てて保持する。
- untagged出力は、前半が明確な作業メモまたはtool traceで、区切り線後が文章の場合だけ後半を採用する。
- `analysis`、`thinking`、`tool_call`、`function_calls` などのprotocol断片が残る出力は破棄する。
- 完成文と確定できない場合は空を返し、既存fallbackまたは読み上げスキップへ委ねる。
- 直接返された正常なラジオ原稿は変更しない。

### 適用箇所

| ファイル | 役割 |
|---|---|
| `lib/model_output_guard.py` | 完成文抽出とtool/work-note拒否 |
| `lib/ai_generate.sh` | 共通のモデル出力をガード |
| `broadcast/radio_engine.sh` | ラジオ・コメントwrapperと生成後の二重ガード |
| `tests/test_model_output_guard.py` | 実際の混入形式、tool-only、正常原稿、fact-check envelopeを検証 |

実ログの混合出力をガードへ通すと完成原稿だけが残り、tool-onlyログは0バイトになることを確認した。

## 2. Twitch Closed Captions

### 字幕生成

`say_enqueue.sh` が既存のVOICEVOX用チャンクを確定した直後、字幕計画を非同期で開始する。音声の分割幅や合成処理は変更せず、同じチャンク列を字幕にも使う。

`lib/closed_captions.py` はローカルloopback上のOpenAI互換endpointへチャンクを一括送信する。モデル応答は、前後に説明やthinkingを付けない次の厳密なJSONだけを受理する。

```json
{"translations":["First caption.","Second caption."]}
```

応答に追加key、重複key、Markdown、tool trace、thinkingが含まれる場合は字幕計画全体を破棄する。音声再生は止めない。

英文は次の条件へ正規化する。

- conservative ASCII
- 1行32文字以内
- 最大2行
- 1音声チャンクにつき1ページ
- 最大32チャンク
- 日本語チャンクとの順序と件数を維持

### 音声との同期

各発話には `executionId`、各チャンクには0〜31の連番を付ける。

1. `prepare` — 音声開始前に、表示直前までのCEA-608 tupleをFFmpegへ入れる。
2. `commit` — 音声チャンク境界でEOCを送り、準備済み字幕を表示する。
3. 次チャンクを現在の音声再生中に `prepare` する。
4. `clear` — 発話終了時に字幕を消す。
5. `reset` — 手動検証や復旧用に字幕状態を初期化する。

古い `executionId` の遅延 `clear` は `STALE_EXECUTION` として拒否され、新しい発話の字幕を消さない。`prepare` の応答だけがタイムアウトした場合も、同じ発話IDで `clear` を試みて次の字幕が詰まらないようにした。

### Unix socket IPC

1接続につき、4KiB以下のNDJSONを1件送る。字幕本文はJSON escapeをFFmpeg側へ持ち込まないためBase64にする。

```json
{"v":1,"op":"prepare","executionId":"say-123","page":0,"textBase64":"SGVsbG8u"}
{"v":1,"op":"commit","executionId":"say-123","page":0}
{"v":1,"op":"clear","executionId":"say-123"}
{"v":1,"op":"reset"}
```

socket directoryは所有者のみの `0700`、socketは `0600` とする。filterは既存pathがsymlink、通常ファイル、別所有者、または稼働中socketの場合は置換しない。所有者自身のstale socketだけを安全に置換し、終了時も自分が作成したinodeだけを削除する。

### FFmpegへの埋め込み

`native/ffmpeg/vf_docichcc.c` がFFmpeg 6.1用のvideo filter `docichcc` を実装する。

1. libcaptionで英語をCC1/field 1のpop-on字幕へ変換する。
2. FFmpegの `ccfifo` でCEA-608 tupleを映像fpsへ合わせて配る。
3. `AV_FRAME_DATA_A53_CC` side dataとして映像frameへ付加する。
4. libx264の `-a53cc 1` でH.264 SEIへ格納する。

buildは次のsourceをcommit単位で固定する。

| 依存 | 固定版 | commit |
|---|---|---|
| FFmpeg | n6.1.1 | `e38092ef9395d7049f871ef4d5411eb410e283e0` |
| libcaption | v0.8 | `e8b6261090eb3f2012427cc6b151c923f82453db` |

libcaptionのMIT noticeはカスタムFFmpegのdocument directoryへ同梱する。

### 実装ファイル

| ファイル | 役割 |
|---|---|
| `lib/closed_captions.py` | 翻訳、厳格JSON、32×2計画、socket client |
| `lib/closed_captions.sh` | 非同期計画、prepare/commit/clear、fail-open |
| `say_enqueue.sh` | VOICEVOXチャンク境界との同期 |
| `lib/direct_stream.py` | feature flag、能力確認、FFmpeg argv、private runtime directory |
| `native/ffmpeg/vf_docichcc.c` | CEA-608/A/53を注入するFFmpeg filter |
| `native/ffmpeg/build.sh` | 固定sourceからのカスタムFFmpeg build |
| `native/ffmpeg/poc.sh` | 固定英文、stale/active socket、遅延clearの非配信PoC |
| `native/ffmpeg/stress_poc.sh` | 20回連続IPC、p95、先頭・末尾字幕の再復号 |
| `docs/twitch_closed_captions.md` | コード側の導入・rollback・受入手順 |

## Fail-openとfeature flag

`DOCICH_CC_ENABLED=0` が既定値である。OFFの場合、`docichcc` filterと `-a53cc` はFFmpeg argvへ入らない。

次のいずれかが失敗しても、字幕だけを無効化し、日本語音声と映像を継続する。

- 翻訳endpointまたはモデル応答
- 字幕計画のvalidation
- Unix socketの作成・接続・応答
- カスタムFFmpegの `docichcc` / `a53cc` 能力確認
- `prepare` / `commit` / `clear`
- helperが欠落した部分配置またはrollback途中の状態

字幕はLinux、VOICEVOX、通常再生、実socketのすべてが揃う場合だけ動作する。WAV再生やrender-only経路では開始しない。

## 検証結果

### ラジオガード

- 出力ガード単体試験: 8件成功
- 既存のWebFetch通知・fact-check・on-air sanitizer関連試験: 5件成功
- 実ログの混合出力: 完成原稿だけを抽出
- 実ログのtool-only出力: 0バイトへ破棄

### 字幕コード

- 翻訳・計画・IPC単体試験: 12件成功
- shell同期・失敗継続・タイムアウト回復試験: 5件成功
- direct-stream feature flag・能力確認・path安全性試験: 21件成功
- 既存VOICEVOX優先度・ロック・コメント割込試験: 成功
- shell syntax、Python compile、ShellCheck、diff whitespace検査: 成功

### 固定英文PoC

外部配信をせず、5秒のtest patternへ `Fixed caption proof of concept.` を埋め込んだ。

| 確認項目 | 結果 |
|---|---:|
| prepare | 297.806ms |
| commit | 0.010ms |
| clear | 71.456ms |
| A/53 payload | 55件 |
| libcaptionによる英文再復号 | 成功 |
| stale socketの置換 | 成功 |
| 稼働中socketの置換拒否 | 成功 |
| 古いexecutionIdのclear拒否 | 成功 |

### 20回連続PoC

| 確認項目 | 結果 |
|---|---:|
| lifecycle | 20回成功 |
| prepare p95 | 301.923ms |
| commit p95 | 37.903ms |
| clear p95 | 102.748ms |
| 判定上限 | 500ms |
| A/53 payload | 260件 |
| 1件目と20件目の英文再復号 | 成功 |

既存の全体test suiteには元からfailure 97件・error 2件がある。変更前後の比較で件数は増えておらず、今回の対象試験は個別に成功している。

## 本番導入手順

> [!CAUTION]
> package導入、binary配置、サービスreload/restart、実配信切替は本番へ影響するため、コード検証とは分けて承認して実施する。

1. 本番VMで固定版FFmpeg/libcaptionをbuildする。
2. `poc.sh` と `stress_poc.sh` を外部配信なしで実行する。
3. カスタムFFmpeg pathを設定するが、`DOCICH_CC_ENABLED=0` のままdirect-stream validateを通す。
4. カナリアでのみ `DOCICH_CC_ENABLED=1` にし、socket modeとstatusの `closed_captions.active` を確認する。
5. Twitch playerのCCボタンから英語字幕を表示・非表示できることを確認する。
6. 固定英文の後、通常の日本語発話20件で、意味、順序、改行、clear、音声無回帰を確認する。
7. 翻訳停止、thinking混入、socket切断、古いexecutionIdを注入し、映像と日本語音声が継続することを確認する。
8. FFmpeg/relay再接続後、socketが再生成され、次の発話で字幕が復帰することを確認する。

## 現在の受入状況

| ゲート | 状態 |
|---|---|
| thinking/tool traceの読み上げ防止 | 実装・実ログ確認済み |
| strict translation / IPC / execution guard | 実装・単体試験済み |
| カスタムFFmpeg build | ローカル確認済み |
| 固定英文のA/53埋め込みと再復号 | 確認済み |
| 20回連続・p95 500ms以内 | ローカル確認済み |
| 本番VMへの配置 | 未実施 |
| TwitchのCCボタン | 未確認 |
| 実配信で通常発話20件 | 未確認 |
| 実配信の切断・再接続復帰 | 未確認 |

## Rollback

字幕だけを戻す場合は `.env` の `DOCICH_CC_ENABLED=0` とする。カスタムFFmpegを残しても、filterと `-a53cc` は配信commandへ入らない。

旧FFmpegへ戻す場合も、先に字幕OFFで正常配信を確認し、その後binary pathを戻す。サービスreload/restartは通常の承認付き運用手順で行う。

## 参考資料

- [Twitch: Guide to Closed Captions](https://help.twitch.tv/s/article/guide-to-closed-captions?language=ja)
- [FFmpeg ccfifo source](https://ffmpeg.org/doxygen/trunk/libavfilter_2ccfifo_8c_source.html)
- [FFmpeg libx264 a53cc source](https://www.ffmpeg.org/doxygen/trunk/libx264_8c_source.html)
- [libcaption v0.8](https://github.com/szatmary/libcaption)
