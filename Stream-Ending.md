# 配信の明示終了

FFmpegからTwitchへRTMP配信している環境で、配信を止める際にFFmpegや通信を単純に強制切断すると、
Twitch側が「意図的な終了」ではなく「回線断」と判断し、配信がすぐOFF LINEにならない問題がある。
ここではFFmpegをkillせず正常終了させ、RTMPの終了処理（`FCUnpublish` / `deleteStream`）を
確実に走らせる方法をまとめる。

本番の配信エンコーダは `docich-stream.service` が所有する。
詳細は [[配信基盤|Streaming]] と `docs/adr/0007-direct-stream-single-owner-supervisor.md` を参照する。

## なぜFFmpegに `q` を送るのか

FFmpegは通常コンソール入力を監視しており、stdinに `q` を送ると正常終了する。
この正常終了処理の中でRTMP出力が `rtmp_close()` され、送信側ストリームに対して
`FCUnpublish`（サーバー側にストリームの破棄を通知）と `deleteStream`（RTMPストリームを削除）が
生成・送信される。これがTwitch側に「配信終了」として伝わり、即座にOFF LINEになる。

`kill -9` / SIGKILL / ソケットだけ閉じる等で強制終了するとこの正常終了処理が飛ばされ、
Twitchは「回線断」とみなす。Disconnect Protection等の待ち時間が発生し、LIVE状態が
長く残る原因になる。

## 停止シーケンス

`docich.stream_supervisor` の停止処理は次の順で行う。

1. **stdinに `q` を送る**。`q` の猶予は15秒。
2. 終了しなければ **SIGINT** を送る。猶予は15秒。
3. それでも終了しなければ **SIGKILL** を送る（最終フォールバックのみ）。

`docich-stream.service` は `KillSignal=SIGTERM`、`TimeoutStopSec=45`、`KillMode=mixed` で、
停止予算（`q` 15秒 + SIGINT 15秒）に余裕を残してSIGKILLへ進む。
`KillMode=mixed` により、スーパーバイザーが落ちてもcgroup内の孤児FFmpegを残さない。

### stdinを利用できる条件

`q` を使うには、FFmpegを `-nostdin` なしで起動し、stdin pipeを保持している必要がある。
docichのエンコーダはその構成で起動する。停止対象は
`docich.stream_supervisor ... run` のコマンドラインを持つランナーだけであり、
別実装のランナーを誤って止めない。

## 本番での停止・再開（docich所有）

本番では `DOCICH_STREAM_OWNER=docich` で `docich-stream.service` がエンコーダを所有する。
意図的な停止・再開は次のいずれかを使う。

- **WebUIのStreamタブ**: 「配信停止」は `tmp/state/docich_stream.paused` を作ってランナーを
  止め、「配信開始」はマーカーを消して `Restart=always` の再起動を待つ。
- **正規CLI**: `python3 -m docich.stream_supervisor stop`（または `docich.stream_supervisor`
  の停止入口）は、自分のランナーだけに停止を要求する。手動でFFmpegをkillしない。

`docich-stream.service` は `Restart=always` だが、`tmp/state/docich_stream.paused` がある間は
スーパーバイザーがロックもエンコーダも持たずに待機する。マーカーを消すと再起動して配信を再開する。
停止・再開でゲーム・音声・共通オーバーレイのPIDを変えない。

- 旧Sorenランナー用の `tmp/state/direct_stream.paused` は、docich所有時の停止・再開には使わない。
  旧ランナーが残っていないことを確認したうえで扱う。
- `docich stop` / `docich down` は開発用プロファイルのゲーム・tmux停止用であり、本番の
  配信だけを止める操作には使わない。
- Sorenの正午監査（`games/soviet_now/workers/stream_noon_audit.sh`）は `.env` から所有者を読み直し、
  docich所有時は `docich.stream_supervisor stop` とdocich用の停止・再開経路を使う。
  詳細は [[配信基盤|Streaming]] の「48時間切断と正午監査」。

## 強制終了しか使えない場合

stdin pipeを保持できない構成や、FFmpegが応答しない場合はSIGINT/SIGTERMを使い、
一定時間後にSIGKILLを最終手段とする。強制終了後にLIVEが残る場合は、FFmpeg以外の
リレー（`soren-rtmp-relay`）・RTMPSブリッジ・自動再接続・Twitch状態反映を追加調査する。
自動再接続が動いていると停止直後に配信が復活するため、先に一時停止マーカーで
再起動を抑止する。

## 受け入れ条件

1. 「配信終了」操作でFFmpegを直接killしない。
2. stdinが利用可能なら `q\n` で終了する。
3. stdinが利用できない場合はSIGINT/SIGTERMを利用する。
4. 一定時間終了しなかった場合のみ強制終了をフォールバックとして使用する。
5. 正常終了時にFFmpegプロセスが完全終了する。
6. RTMPの正常close処理が呼ばれることをログ等で確認する。
7. Twitch上で配信が速やかにOFF LINEになるか実測する。
8. `q` 終了でもLIVEが残る場合は、リレー・再接続・Twitch状態反映部分を追加調査する。

## 関連ページ

- [[配信基盤|Streaming]] — 単一所有・再接続・リレー・正午監査
- [[WebUI]] — Streamタブの配信停止・開始
- [[日常運用|Operations]] — 開発用プロファイルの停止・再起動との違い
- [[トラブルシューティング|Troubleshooting]] — 配信が切れる・再接続を繰り返す
