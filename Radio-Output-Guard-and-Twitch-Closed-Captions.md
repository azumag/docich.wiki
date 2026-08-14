# ラジオ出力ガード、Say安定化、Twitch Closed Captions

最終更新: 2026-08-15

## 概要

ラジオ生成時にモデルのthinking、Web検索の途中経過、tool traceが読み上げへ混入する問題を防ぎ、VOICEVOX合成の競合でSayが失敗する問題を抑え、その同じ日本語音声に同期した短い英語字幕をOBSや字幕専用proxyなしでTwitchへ送る構成を実装した。

今回の変更は次の3本立てである。

1. **ラジオ出力ガード** — モデルの混合出力から完成原稿だけを取り出し、判断できない出力は読み上げない。
2. **Say/VOICEVOX安定化** — 前景音声を背景ラジオ生成より優先し、競合時はラジオを安全に延期して再試行する。
3. **ネイティブClosed Captions** — VOICEVOXの音声チャンクと英語字幕を対応させ、カスタムFFmpegでCEA-608/A/53字幕としてH.264へ埋め込む。

> [!IMPORTANT]
> Say優先制御は本番runtimeへ無停止反映済みで、新しく起動される読み上げから有効である。字幕コードとUbuntu 24.04/ARM64 binaryは実装・検証済みで、binaryだけを本番VMの隔離directoryへ配置した。ライブ配信はstock FFmpegのままで、字幕flag、有効化、サービス再起動、TwitchのCCボタン確認は実施していない。

関連Issue: [#1 FFmpeg直配信でVOICEVOX日本語音声と同期した英語Closed CaptionsをTwitchへ送信する](https://github.com/azumag/docich/issues/1)

実装PR: [soviet_now #98](https://github.com/azumag/soviet_now/pull/98)（Twitch実配信ゲート前のDraft）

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
    J --> Q["Foreground-priority synth lock"]
    D["Deferred radio render"] --> Q
    Q -->|"foreground"| V["VOICEVOX synthesis"]
    Q -->|"radio yields / retries"| D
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

## 2. Say/VOICEVOX安定化

### 原因

ラジオ原稿の事前音声生成と、コメント・改善進捗などの前景音声が、同じVOICEVOX合成lockを使っていた。長いラジオが連続してlockを再取得すると、前景側は従来の短い待ち時間を超えて合成を断念し、生成成功済みの原稿でもSayの最終失敗として残ることがあった。

警告側にも、現在の連続失敗ではなくdebug log内の過去の文字列を累計する問題があり、回復後も「失敗中」という警告を繰り返すことがあった。

### 優先制御と再試行

| 対象 | 動作 |
|---|---|
| コメント・改善進捗などの前景音声 | PIDと時刻を持つpriority waiterを公開し、VOICEVOX lockを最大180秒待つ |
| 背景ラジオrender | priority waiterを検出したら新規合成を開始せず、終了code 75で順番を譲る |
| 長いラジオ | チャンク境界ごとに合成lockを解放し、前景音声が割り込めるようにする |
| 延期されたラジオ | 30秒から最大300秒の指数backoffで再試行し、原稿を破棄しない |
| stale waiter / lock | PID生存とheartbeatを確認し、所有者不在の古い状態だけを回収する |
| 失敗警告 | `played.log` の連続した最終失敗だけを数え、成功またはskipで0へ戻す |

変更の中心は `say_enqueue.sh`、`broadcast/radio_state.sh`、`workers/audio_worker.sh` で、回帰試験はpriority、fairness、render retry、deferred queue、最終失敗警告を分けている。

### 本番反映状況

Say優先制御の3ファイルはcommit `9a0cf1916` の内容を本番runtimeへ配置し、backup `backups/codex-radio-say-reliability-20260815_0042` を保存した。配信とゲームは再起動していない。

`say_enqueue.sh` は発話ごとに新しく起動されるため、優先waiterと長い待ち時間は配置後の発話から有効になる。常駐中の `audio_worker.sh` が読み込んだ警告集計関数だけは、次回の承認付きreloadまで旧processのままである。配置後のdebug logには新しい合成失敗・起動失敗・再試行上限がなく、00:43と01:10のラジオも `played` で完了し、旧警告は00:44以降増えていないことを確認した。

## 3. Twitch Closed Captions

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

字幕はLinux、VOICEVOX、実socket、実再生のすべてが揃う場合だけ動作する。単一の `--wav` 再生とrender-only生成中は開始しない。Deferred radioはrender-onlyで作った個別WAVと日本語チャンクのbundleを実際にplaylist再生する時だけ、同じチャンク境界で字幕を開始する。

## 検証結果

### ラジオガード

- 出力ガード単体試験: 8件成功
- 既存のWebFetch通知・fact-check・on-air sanitizer関連試験: 5件成功
- 実ログの混合出力: 完成原稿だけを抽出
- 実ログのtool-only出力: 0バイトへ破棄

### Say/ラジオ安定化

- foreground priority / stale waiter / timeoutの試験: 成功
- background radioのyieldと再取得のfairness試験: 成功
- render-onlyの終了code 75とbackoff試験: 成功
- deferred queueを破棄せず再生する試験: 成功
- 成功後に過去の失敗警告をリセットする試験: 成功
- 字幕用WAV bundleの音声・チャンク件数と順序試験: 成功
- 本番配置後の新規failure signal: 0件（2026-08-15 01:32 JST確認時点）

### 字幕コード

- 翻訳・計画・IPC、shell同期、direct-stream、出力ガード: Python 46件成功
- direct overlay、外部音声、TwiCa proxy: Node 33件成功
- Say/ラジオ: shell 6 suite成功
- shell syntax、Python compile、ShellCheck、diff whitespace検査: 成功

### Ubuntu 24.04 / ARM64固定英文PoC

本番と同じUbuntu 24.04 / ARM64でbuildし、外部配信をせず5秒のtest patternへ `Fixed caption proof of concept.` を埋め込んだ。`build.sh` は `docichcc` だけでなく、既存配信に必要な`x11grab`、PulseAudio、libx264 `a53cc`、RTMPも終了前に検査する。

| 確認項目 | 結果 |
|---|---:|
| CPU architecture | ARM aarch64 |
| prepare | 297.269ms |
| commit | 0.009ms |
| clear | 66.598ms |
| A/53 payload | 51件 |
| libcaptionによる英文再復号 | 成功 |
| stale socketの置換 | 成功 |
| 稼働中socketの置換拒否 | 成功 |
| 古いexecutionIdのclear拒否 | 成功 |

### 20回連続PoC

| 確認項目 | 結果 |
|---|---:|
| lifecycle | 20回成功 |
| prepare p95 | 303.980ms |
| commit p95 | 37.991ms |
| clear p95 | 103.885ms |
| 判定上限 | 500ms |
| A/53 payload | 260件 |
| 1件目と20件目の英文再復号 | 成功 |

### 本番VM上の隔離PoC

同じARM64 binaryを `/home/ubuntu/build/docich-cc-c13837ddf` へversion付きで配置した。live設定やruntime codeへは接続せず、本番VM内のtest patternだけで次を確認した。

| 確認項目 | 結果 |
|---|---:|
| SHA-256 | `524da1b8766dc7804090612ee9492a586df8438a3155d3918c8bde10013d42e1` |
| 動的library不足 | なし |
| `docichcc` / `x11grab` / PulseAudio / libx264 / RTMP | すべて確認 |
| prepare | 299.988ms |
| commit | 0.011ms |
| clear | 66.474ms |
| A/53 payload | 56件 |
| 固定英文再復号 | 成功 |
| PoC後の既存配信 | 同じPID、30fps、speed 1.0で継続 |

## 本番字幕有効化手順

> [!CAUTION]
> package導入、binary配置、サービスreload/restart、実配信切替は本番へ影響するため、コード検証とは分けて承認して実施する。

本番一致のbuild、隔離配置、非配信固定英文PoCまでは完了している。次の操作からlive processへ影響するため、別の明示承認を得て実施する。

1. runtime codeをcommit `c13837ddf` と一致させる。現在の `/home/ubuntu/soren` には字幕codeをまだ配置しない。
2. `SOREN_DIRECT_STREAM_FFMPEG_BIN` だけをversion付きbinaryへ向け、`DOCICH_CC_ENABLED=0` のままdirect-stream validateを通す。
3. 計画したカナリア時間にdirect streamを再起動し、字幕OFFで映像・音声・30fps・speedを確認する。
4. カナリアで `DOCICH_CC_ENABLED=1` にし、socket modeとstatusの `closed_captions.active` を確認する。
5. Twitch playerのCCボタンから英語字幕を表示・非表示できることを確認する。
6. 固定英文の後、通常の日本語発話20件で、意味、順序、改行、clear、音声無回帰を確認する。
7. 翻訳停止、thinking混入、socket切断、古いexecutionIdを注入し、映像と日本語音声が継続することを確認する。
8. FFmpeg/relay再接続後、socketが再生成され、次の発話で字幕が復帰することを確認する。

## 現在の受入状況

| ゲート | 状態 |
|---|---|
| thinking/tool traceの読み上げ防止 | 実装・実ログfixture確認済み。本番runtime未配置 |
| Say foreground priority | 本番runtimeへ無停止配置済み |
| audio_workerの新しい連続失敗集計 | code配置済み。常駐processは次回reloadから有効 |
| strict translation / IPC / execution guard | 実装・単体試験済み |
| カスタムFFmpeg build | Ubuntu 24.04 / ARM64で確認済み |
| 固定英文のA/53埋め込みと再復号 | build環境・本番VMの両方で確認済み |
| 20回連続・p95 500ms以内 | 隔離環境で確認済み |
| 本番VMへのbinary隔離配置 | 完了。live path未選択 |
| `/home/ubuntu/soren`への字幕code配置 | 未実施 |
| 字幕flagとlive process | OFF・stock FFmpegのまま |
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
