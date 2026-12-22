# 配信基盤

本番の配信は、Sorenのゲーム実行・音声・表示（`soren-runtime.service`）と、
docichが所有する単一の配信エンコーダ（`docich-stream.service`）に分かれている。
エンコーダの起動・停止・再接続・状態ファイルを所有するのは docich だけであり、
ゲーム切替やコーナー開始で配信エンコーダを再起動しない。

正本は `deploy/docich-stream/docich-stream.service`、`bin/docich-stream-run`、
`src/docich/stream_supervisor.py`、`src/docich/stream_runner.py`、
`docs/adr/0007-direct-stream-single-owner-supervisor.md` である。

## 単一所有とエンコーダ

- `docich-stream.service` は `DOCICH_STREAM_OWNER=docich` のときだけエンコーダを起動する。
  それ以外は終了コード75で何もせず終わる（`SuccessExitStatus=75` / `RestartPreventExitStatus=75`）。
- 固定のホスト全体ロックと旧 `state_dir/direct_stream.lock` の両方を、FFmpeg終了まで保持する。
  ロックディレクトリが無い環境では fail-closed で起動しない。
- エンコーダは `:99`（`xvfb.service` 所有）の画面と `soren_null` の音声を取り込み、
  `x11grab + pulse → libx264 → RTMP` の1プロセスで配信する。TwiCa有効時は
  `bin/docich-twica-ffmpeg` 経由でRGBA前景を合成する。
- `docich-stream.service` は PulseAudio を起動・所有しない。起動前に既存のユーザーPulseと
  `soren_null` を確認し、シンクが無いときだけ作る。Pulseが落ちていれば無音配信を始めず失敗する。
- 停止は FFmpeg の stdin に `q`（15秒）→ SIGINT（15秒）→ SIGKILL の順。
  ユニットは `Restart=always`、`KillMode=mixed`、`TimeoutStopSec=45`。
- 一時停止は `tmp/state/docich_stream.paused`。マーカーがある間はスーパーバイザーが
  ロックもエンコーダも持たずに待機し、マーカーを消すと再起動して配信を再開する。
- 旧 `direct_stream.paused` は旧Sorenランナー用のマーカーであり、docich所有時の停止・再開には
  使わない。旧ランナーが動いていないことを確認したうえで残す・消すを判断する。

## RTMPリレーとRTMPSブリッジ

- エンコーダは外部の配信先へ直接送らず、`soren-rtmp-relay.service` が公開する
  loopbackの `127.0.0.1:1935`（application `soren`）へ送る。配信先の鍵を持つのは
  リレー（`soren-relay` ユーザー）だけであり、エンコーダは鍵を受け取らない。
- リレーは `push_reconnect 3s` で上流の切断後に自動再接続する。`push` 先は
  `/etc/soren-rtmp/push.conf` に定義し、複数宛先へ再エンコードなしで同時配信できる。
  公開・再生は loopback に限定する。
- KickなどRTMPS専用の宛先には `soren-rtmps-bridge.service`（stunnel）が
  loopbackの受け口を作り、リレーはそのloopbackへpushする。ブリッジはリレーより先に起動する。

## 自動再接続と音声監視

`stream_supervisor` は live モードで次の監視を並行して動かす。設定は環境変数で上書きできる。

| 監視 | 既定 | 動作 |
|---|---|---|
| Twitch公開チャンネル監視 | 有効、60秒ごと、オフライン連続2回、バックオフ10秒 | 連続してオフラインならFFmpegを止めて再接続する。バックオフは最大16倍、連続再起動上限は10回。`twitch_offline` のときはリレーをreloadする |
| Pulse取り込み監視 | 有効、10秒ごと、連続2回 | `pactl list source-outputs` でFFmpegの取り込みが `missing` と確定したときだけ再接続する。`ok` / `unknown` では再起動しない |
| 再接続ループ | — | 正常終了・停止要求以外は指数バックオフで再起動し、上限到達で `RuntimeCheckError` にする |

再接続の状態は `reconnect.json`、FFmpegの状態は `status.json` に書く。
環境変数は `SOREN_DIRECT_STREAM_RECONNECT_*`、`SOREN_DIRECT_STREAM_AUDIO_WATCHDOG_*`、
`SOREN_DIRECT_STREAM_TWITCH_CHANNEL` / `TWITCH_CHANNEL` など。

## 48時間切断と正午監査

- Twitchは同じ配信セッションを48時間で強制切断する。Sorenの `start_all.sh` が常駐させる
  `games/soviet_now/workers/stream_noon_audit.sh` は、Twitch上の配信セッション開始時刻（取得できなければ
  ローカルの開始時刻）を基準に、毎日JST正午に位相を監査する。
- 開始時刻のJST正午からの循環差が `STREAM_NOON_AUDIT_TOLERANCE_SEC`（既定600秒）以内なら
  何もしない。超えていれば `docich.stream_supervisor stop` で正規に止め、
  `STREAM_NOON_AUDIT_OFFLINE_HOLD_SEC`（既定180秒）だけオフラインを保ってから
  再起動し、開始時刻を正午に寄せる。ストリームの所有者を `.env` から読み直して
  docich用の停止・再開経路を使う。
- 監査はスクリプト既定で有効（`STREAM_NOON_AUDIT_ENABLED=0` で無効）。
  `tmp/state/stream_noon_audit.paused` でも一時停止できる。
- 貼り直しの10分前〜2分前にフォロワーへレイドする機能は [[Stream-Raid]] を参照する。
  既定は無効で、`STREAM_RAID_ENABLED=1` と任意scopeの再認可が必要である。

## 停止・明示終了

- 配信だけを明示終了するときは、FFmpegを強制killせず `q` で正常終了させる。
  手順と理由は [[Stream-Ending]] を参照する。
- WebUIのStreamタブの「配信停止」は `tmp/state/docich_stream.paused` を作って
  ランナーを止める。再開はマーカーを消して `Restart=always` の再起動を待つ。
- `docich.stream_supervisor stop` は自分のコマンドラインを持つランナーだけを止める。
  ゲームや共通表示の停止と配信停止を混同しない。

## タイトル・カテゴリ更新

- ゲーム切替のcommit後、Soren側の `update_stream_game.sh` がTwitchのカテゴリとタイトルを
  同じ呼び出しで更新する。ゲーム定義 `config/games/<id>.toml` の `[twitch]`
  （`category_id` / `category_name` / `title_prefix`）が必須である。
- タイトルは現在のゲーム公開名と、検証済みの進行・記録・挑戦内容を組み合わせる。
  半熟英雄はready runtimeの世代一致と60秒以内のplaying観測があるときだけ突破話数を使う。
  停止・終局候補・曖昧な観測では過去記録や固定の挑戦文面へfallbackする。
- 半熟英雄は突破話数が増えたときだけ `--title-only` でタイトルを更新する（カテゴリは変えない）。
- commitを伴わない復帰（rollback失敗後の手動復旧、背景sorengame、previousなしのidle復帰）は、
  `corner_rotation.tick()` 先頭の `stream_category.reconcile_stream_metadata()` が
  best-effortで再整合する。失敗は300秒バックオフし、ローテーションを止めない。
- 更新の失敗でゲーム切替を巻き戻さない。詳細は `docs/operations/stream-viewer-title.md`。

## OAuthトークンの自動更新

### Twitch

- `docich-twitch-oauth-refresh.timer`（15分ごと）が
  `bin/docich-twitch-oauth --config config/docich.soren-live.toml refresh` を実行する。
- Authorization Code Grantで取得したrefresh tokenを使い、残り1時間を切った・無効・
  管理対象キーが揃わない場合だけ更新する。Sorenの `.env` の
  `TWITCH_BOT_TOKEN` / `TWITCH_PREDICTIONS_TOKEN` / `TWITCH_POLLS_TOKEN` /
  `TWITCH_CLIP_TOKEN` を同じ新トークンへ、`TWITCH_OAUTH_REFRESH_TOKEN` を新refresh tokenへ
  原子的に置き換える。他の行は変えない。
- 新トークンは「dociai（`TWITCH_BROADCASTER_ID` と一致）」かつ必要scopeを全て持つことを
  validateで確認してから書く。必要scopeは配信タイトル・チャット・クリップ・投票・予想・
  Creator Goals用で、広告スヌーズは含めない。レイド用の `channel:manage:raids` と
  `moderator:read:followers` は任意scopeで、欠けても通常更新は止まらない。
- 状態は `run-soren-live/twitch_oauth/status.json`（秘密値なし）。`reauth_required` で
  unitはexit 3。初回設定・再認可は `docs/operations/twitch-oauth-refresh.md`。

### Kick

- `docich-kick-oauth-refresh.timer`（15分ごと）が `bin/docich-kick-oauth ... refresh` を実行する。
- Authorization Code Grant + PKCEで取得したrefresh tokenを使い、access tokenが残り1時間を
  切った・inactive・未設定のときだけ更新し、Sorenの `.env` の `KICK_ACCESS_TOKEN` と
  `KICK_OAUTH_REFRESH_TOKEN` を原子的に置き換える。
- 新トークンはuser tokenで `channel:read` / `channel:write` を持ち、認証主体のチャンネルの
  `broadcaster_user_id` が `KICK_BROADCASTER_USER_ID` と一致することを確認してから書く。
  未設定のIDは初回exchange/refreshで学習して `.env` に保存する。
- 状態は `run-soren-live/kick_oauth/status.json`（秘密値なし）。`reauth_required` でexit 3。
  手順は `docs/operations/kick-oauth-refresh.md`。

## クリップ・Creator Goals

- **新記録クリップ**: `[record_clips] enabled = true` の構成だけがローカルキュー投入を有効にする
  （本番のlive profileは有効）。NInvaders / Snake / Bastet / Moon Buggy / Pacmanの確定スコアや
  半熟英雄の確定突破話数など、定義済みmetricの厳密更新だけを `tmp/clip_queue/record_pending/`
  へ保存する。取得から20秒を超えた未作成イベントは `expired` になり、POST結果不明は再送しない。
  実際のクリップ作成と公開確認はSorenの `chat_worker` 経由で、既存の `TWITCH_CLIP_TOKEN`
  （無ければ `TWITCH_BOT_TOKEN`）と `clips:edit` を使う。新しい資格情報は追加しない。
  詳細は `docs/operations/record-clips.md`。
- **Creator Goals**: `channel:read:goals` はTwitchの必要scopeに含まれる。Sorenの
  `goal_worker` は `TWITCH_GOALS_ENABLED=1` のときだけ `GET /helix/goals` を60秒ごとに監視し、
  初回の達成境界だけをコメント経路へ流す。トークンは `TWITCH_GOALS_TOKEN`、無ければ
  `TWITCH_PREDICTIONS_TOKEN` を使う。既定は無効。

## 共通オーバーレイとTwiCa前景

- `docich-shared-overlay.service` が `:99` に重ねる共有オーバーレイ（配信レール・サイドバー・
  `nextCorner`・ステータスなど）を所有する。PlaywrightのChromiumを専用プロセスで動かし、
  `overlays/shared_overlay.mjs` と loopbackの `:8092`（`/healthz`、
  `/__soren_overlay/broadcast/state`）を提供する。`DOCICH_SHARED_OVERLAY_OWNER=docich` が
  所有権ゲートで、本番は移行済み。メモリ使用量が4GiB以上なら
  `docich-shared-overlay-memory-guard.timer` が6時間のcooldown付きでreloadする。
- TwiCaの前景は `docich-twica-common.service` が所有する共通ブラウザページで、ゲームstateや
  presenterの起動停止を参照しない。`bin/docich-twica-ffmpeg` が既存FFmpegの引数・字幕・
  音声・停止契約を維持したままRGBA前景を合成する。所有権移行は `prepare → arm → activate` の
  二段階で、コード配備だけでは有効化しない。rendererが止まっても約1秒で透明フレームへ退避し、
  エンコードを止めない。本番は `docich-twica-common.service` が動作中（2026-12-22 実測）だが、
  エンコーダへの合成有効化状態は `docs/operations/twica-common-overlay.md` の status で確認する。

## 関連ページ

- [[配信の明示終了|Stream-Ending]] — `q` による正常終了と停止手順
- [[貼り直し前の Twitch レイド|Stream-Raid]] — 48時間切断・正午監査前のレイド（既定無効）
- [[WebUI]] — Streamタブ・配信設定・チャット停止
- [[反映と監視|Deploy-and-Monitoring]] — デプロイ・タイマー・診断
- [[AIモデルの使い分け|AI-Models]] — タイトル・コメント生成のモデル
