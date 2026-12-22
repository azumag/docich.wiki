# トラブルシューティング

症状から逆引きする。本番の診断は [[反映と監視|Deploy-and-Monitoring]] のread-only
`diagnostics` と各ページの正本ドキュメントを参照する。

## RetroArch が起動直後に落ちる（Aborted）

- **症状**: `bin/docich start hanjuku-hero` の直後、RetroArchがabortして落ちる。
- **原因**: セッションD-Busが無い環境では、RetroArch 1.18のGameMode統合のdbus呼び出しが
  assert → abortする（`gamemode_enable=false` でも回避不可）。
- **対処**: docichは `dbus-run-session -- retroarch ...` で包んで起動する。発生する場合は
  `dbus` パッケージ（`dbus-daemon`）の導入を確認する。
  詳細: `docs/architecture.md` §4.1・§9-1b、[[半熟英雄 (SFC)|Game-Hanjuku-Hero]]。

## SFC に入力が届かない

- **症状**: `send`/agentからの `pad`/`key` アクションがゲームに反映されない。
- **原因**: 既定の `udev` 入力ドライバはXvfb + xdotoolのXTESTを受け付けない。
  瞬間的なpress/releaseもRetroArchのフレーム単位ポーリングで取りこぼされる。
- **対処**: 生成される `run/retroarch/retroarch.cfg` の `input_driver = "sdl2"`、
  `hold_ms` を既定の100ms未満に下げないこと、`windowfocus --sync` によるフォーカス取得の
  3点を確認する。詳細: `docs/architecture.md` §9-1・§9-2。

## 映像が真っ黒

- **症状**: `snap`/`obs` のスクリーンショットや配信映像が真っ黒になる。
- **原因**: XvfbにはGLXが無い/不安定なことがあり、`video_driver = "gl"` だと失敗し得る。
- **対処**: 生成cfgの `video_driver = "sdl2"` を確認する。それでも出ない場合は
  mesa（llvmpipe）経由の `"gl"` が代替候補になる【要検証】。

## 配信にマウスカーソルや緑のバーが映る

- **症状**: 配信画面にマウスポインタやtmuxの緑色ステータスバーが映り込む。
- **原因**: ffmpegのx11grabは既定でマウスカーソルを描画する。`docich-game` セッションは
  tmuxの既定でステータスバーを表示する。
- **対処**: docichは配信・スクリーンショットに `-draw_mouse 0` を付け、`docich-game` 作成時に
  `status off` を設定している。再発する場合は導入バージョンと設定を確認する。

## スクリーンショットが失敗する

- **症状**: `bin/docich snap`/`obs` が失敗する。
- **原因**: ディスプレイが起動していない、または `docich up` が未実行。
- **対処**: 開発用プロファイルなら `bin/docich up` を実行してから再試行する。
  `status` の `display_ready` を確認し、必要なら使用中のディスプレイ番号（開発用は `:98`、本番は `:99`）で `xdpyinfo` 等を実行して生死を確認する。

## `docich stop`/`down` が遅い・プロセスが残る

- **症状**: 停止コマンドの応答が遅い、または `down` 後にXvfb/ffmpeg等が孤児化して残る。
- **原因**: tmuxのpane kill時にstdoutへの書き込みが `OSError [Errno 5]` になることがあり、
  シグナルハンドラ内で例外が漏れると後始末が実行されない。子の生死確認を
  `Popen.wait()`/`poll()` で行うと、シグナルハンドラからの再入でロック待ちになる。
- **対処**: 現行の `src/docich/supervise.py` は子プロセスのterminate/killを最優先し、
  ログ書き込みの例外を握りつぶし、生死確認を `os.waitpid(WNOHANG)` で行う。
  再発する場合は回帰の可能性があるため報告する。

## 字幕が表示されない

- **症状**: Twitch配信に英語字幕（CC）が出ない。
- **原因**: (1) `DOCICH_CC_ENABLED` 等のopt-inが未設定、(2) custom FFmpeg・`docichcc` filter・
  `libx264 a53cc` のいずれかが揃わずfail-openしている、(3) Twitch側でbroadcaster/視聴者が
  字幕を有効化していない。
- **対処**: `bin/docich status` の `captions.requested` / `captions.active` / `captions.detail`
  と `bin/docich doctor` を確認する。Twitch側の字幕設定と配信の再起動も確認する。
  詳細: `docs/twitch_closed_captions.md`、[[ラジオと音声|Radio-and-Speech]]。

## 配信が切れる・再接続を繰り返す

- **症状**: TwitchのLIVEが落ちる、またはエンコーダが再接続を繰り返す。
- **確認**: `docich-stream.service` がactiveか、`tmp/state/docich_stream.paused` が無いか、
  `status.json` の `state` / `reconnect_reason`、`reconnect.json` の連続回数を見る。
  リレー（`soren-rtmp-relay`）とRTMPSブリッジ（`soren-rtmps-bridge`）の状態も確認する。
- **対処**: 意図的な停止は [[配信の明示終了|Stream-Ending]] の手順で行う。自動再接続は
  Twitch公開チャンネルの連続オフライン、Pulse取り込みの消失、FFmpeg異常終了で動く。
  連続再起動上限（既定10回）に達した場合は `RuntimeCheckError` になり、原因を直してから
  正規に再開する。詳細は [[配信基盤|Streaming]]。

## コーナーが始まらない・ローテーションが止まった

- **症状**: 次コーナーの予告は出るが開始しない、または「要復旧」のまま動かない。
- **確認**: 共有境界（Sorenの予想実行中、共有audio queueの滞留）、コーナーのpauseマーカー、
  `corner_rotation.json` の `status` / `pending` / `failed_corners`、`docich-corner-rotation.timer`
  のactive/enabled、`docich-retro-corner.timer` との二重enableを確認する。
- **対処**: 予想・音声キューは解消を待つ。latchはWebUIの「ローテーション復旧」または
  固定operation `recover-failed` を使う。ledgerやstateの手編集、pendingの強制clear、
  seed再生成はしない。詳細は [[番組コーナーと自動ローテーション|Corners]]。

## コメント返答が止まった・チャットが読まれない

- **症状**: Twitchコメントに反応しない、キューが溜まる。
- **確認**: `tmp/state/chat_worker.paused` の有無、WebUI Streamタブのチャット状態、
  `chat_worker` のログ、`tmp/.outbound_chat_queue/` の状態（pending/processing/failed/unknown）、
  Jev分類器の設定と認証を確認する。
- **対処**: pause中はマーカー削除で自動復帰する。送信失敗はバックオフと再試行上限があり、
  `failed` / `unknown` を手でpendingへ戻さない。Jev失敗時はheuristicで継続する設計である。
  詳細は [[視聴者コメントと応答|Comments]]。

## WebUI で 403 / 409 になる

- **症状**: 保存や操作が `403`、または同時編集で `409` になる。
- **原因**: CSRF token不足・期限切れ、Host/Originがallowlist外、`Content-Type` がJSONでない、
  `confirm: true` 不足、viewer/read-only tokenでのmutation、`.env` のmtime競合のいずれか。
- **対処**: ページを再読み込みしてCSRF tokenを取り直す。Tailscale serve経由で操作する場合は
  `DOCICH_WEBUI_ALLOWED_ORIGINS` を設定する。read-onlyで起動していないか確認する。
  詳細は [[WebUI]]。

## デプロイが失敗する・VMの状態が古い

- **症状**: `VM operations` のdeployが失敗する、またはproductionのHEADがmainとずれている。
- **原因**: production checkoutのtracked drift、submoduleのHEAD不一致、投影先の
  `projection drift`、baseline不一致、gateway契約の不一致など。いずれもfail-closedで
  本番を上書きしない。
- **対処**: 失敗したrunの固定理由コードを確認し、`status` と `diagnostics` でdriftを特定する。
  正規の `rebaseline` / `deploy` / 管理者経路のgateway再導入を使い、production checkoutで
  `git reset` や手動コピーをしない。deploy停止が続く場合は `VM deploy blocker alert` が
  Issueを開く。詳細は [[反映と監視|Deploy-and-Monitoring]] と
  `docs/operations/vm-deploy-blocker-alert.md`。

## diagnostics が使えない・VMが応答しない

- **症状**: owner-onlyの診断やWebUIが応答しない。
- **原因**: ゲストOS自体の無応答、SSH gatewayの不通など。
- **対処**: SSH banner exchangeのタイムアウトとWebUI無応答を確認し、オーナーの明示承認のもと
  `docs/operations/vm-guest-unresponsive-recovery.md` の帯域外通常再起動を使う。
  復旧後はdiagnosticsの固定fieldと時刻をIssueへ転記する。

## ゲームが切り替わらない・旧ゲームが残る

- **症状**: `docich switch` が失敗する、旧ゲームのプロセスが残る、配信画面が戻らない。
- **原因**: 試合終了境界の待ち、保存・資源解放の未確認、canonicalのphaseが安定していない、
  agent fenceの不一致など。
- **対処**: `docich status --json` でcanonical/mirror/actual/agent fenceを確認し、
  `docich recover` を使う。試合の強制終了やledgerの手編集はしない。
  詳細は [[ゲーム切替機構|Game-Switch]] と [[ゲームライフサイクル|Game-Lifecycle]]。

## 関連ページ

- [[日常運用|Operations]] — 状態確認と停止・再起動
- [[番組コーナーと自動ローテーション|Corners]] — コーナーの復旧
- [[配信基盤|Streaming]] — エンコーダと再接続
- [[反映と監視|Deploy-and-Monitoring]] — 診断と監視
