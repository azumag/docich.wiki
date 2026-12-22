# 視聴者コメントと応答

視聴者コメントは、受信 → 分類 → 文脈構築（視聴者記憶・ゲーム状態・必要なら画面）→
返答生成 → 出力ガード → 必要なら英訳 → 配信（音声キューとチャット送信キュー）→ ack の順に
処理される。分類器・視聴者記憶・プロンプト・翻訳・出力ガードは docich 側の共通部品で、
soviet_now 側のワーカーがそれらを呼び出す。

正本は `scripts/comment/comment.sh`、`scripts/comment/chat_worker.sh`、
`src/docich/comment_classifier/`、`src/docich/comment/`。
詳細は `docs/reply-routing.md`、`docs/comment-screen-runtime.md`、
`docs/operations/comment-bug-issues.md`、`docs/discord-chat.md` を参照する。

## 受信と送信

| プラットフォーム | 受信 | 送信 | 既定・備考 |
|---|---|---|---|
| Twitch | `chat_worker` が `twitch_chat_daemon.sh` でIRCを購読し、`twitch_chat.sh fetch/ack` で取り込む | 共通の送信キューから `twitch_chat.sh send` | 通常の配信チャット経路 |
| YouTube | `youtube_worker`（`YOUTUBE_CHAT_ENABLED=1`）が `youtube_chat.sh fetch` で取り込む | `YOUTUBE_CHAT_SEND_ENABLED=1` または `OUTBOUND_CHAT_YOUTUBE_MIRROR_ENABLED=1` のとき、Twitch送信後に200バイト以下の意味単位へ分割してミラー | 受信・送信ともコード既定は無効。本番は受信のみ有効（2026-12-22 実測） |
| Kick | `kick_worker`（`KICK_CHAT_ENABLED=1`）が `kick_chat_daemon.mjs` と `kick_chat.sh fetch` で取り込む | 送信経路なし（受信専用。返答は共有音声・Twitch送信側で行う） | コード既定は無効。本番は有効（2026-12-22 実測） |
| Discord | メンションされた投稿だけを受ける。Bot/Webhook/システム投稿、DM、120秒超の古いイベントは除外 | 同じスレッドへBotが返答 | 配信とは別系統。既定停止。`DOCICH_DISCORD_ENABLED=1` と `DOCICH_ALLOW_REAL_AI=1` の両方が必要 |

- `chat_worker` は Twitch IRC の死活監視、コメント生成、送信キュー消化、クリップキュー消化を行う。
  `tmp/state/chat_worker.paused` がある間はIRC購読・生成・送信キュー消費を止めて待機する。
- YouTube は `youtube_worker`、Kick は `kick_worker` がそれぞれ受信と生成を担当する。
  どちらも `tmp/.twitch_chat/comment_gen.pid` を共有し、生成中は未読を溜める。
- Discord は `src/docich/discord_chat.py`（Python版）と `workers/discord-chat/`（Cloudflare版）がある。
  会話記憶はサーバー・チャンネル・ユーザーID単位でSQLiteに保存し、`@Bot 記憶を削除` で本人分を消せる。
  配信への転載や自発発言はしない。Cloudflare版・Docker版の本番受入は別途必要である。

## 分類と返信経路

### 分類

- `bin/docich-comment-classify` が `docich.comment_classifier` を呼ぶ。ローカルの heuristic が
  常に先に動き、`COMMENT_CLASSIFIER_BACKEND=jev` のときだけ Jev が個別の分類を置き換える。
  Jev が失敗しても heuristic の結果で処理を続ける。
- 分類は `general_question` / `strategy_advice` / `comment_advice` / `stream_bug_report` /
  `chitchat` と、通知系（bits / subscription / raid / announcement など）、`is_english` を返す。
- `COMMENT_ACTIVE_GAME_ENABLED=1` のときだけ、allowlist の固定語彙で「現在のゲーム」を
  分類器へ渡す（既定0）。生のgame stateや画面は渡さない。
- 分類器は本文だけを見る。announcement などの取り込み時フラグは後段で分類結果へ反映する。

### 軽い応答と調べ物

- 通常の返答は `COMMENT_AGENTS`（未設定なら共通チェーン）で生成し、出力ガードを通す。
  必要に応じて Direct HTTP の `COMMENT` レーンを使う。
- 会話に外部の根拠が必要かは `src/docich/reply_routing.py` の evidence routing（v2）で
  `api_only / web / code / web_and_code / runtime / unknown` に分類する。有効化は
  `DOCICH_REPLY_ROUTING_ENABLED=1` と `DOCICH_ALLOW_REAL_AI=1` が両方必要で、既定は無効。
  web/code の調査は隔離環境で行い、取得本文のhashと完全一致引用を確認できたものだけを使う。
  confidence 0.80 未満、timeout、unknown、runtime は API-only に変換せず、固定の不足説明や
  確認質問で終端する。
- 配信バッチ用の入口として `bin/docich-comment-reply-route` と
  `docich.comment_classifier.web_batch`（`DOCICH_REPLY_WEB_DIRECT_BATCH_ENABLED=1` 等）がある。
  ただし現時点の配信コメント本番経路（`scripts/comment/comment.sh`）はこのルーターを呼んでおらず、
  通常の COMMENT 生成経路を使う。Discord では `DOCICH_DISCORD_LLM_PROVIDER` と
  `DOCICH_REPLY_ROUTING_ENABLED` に応じてルーターが使われる。
- 配信バッチの調査が必要なコメントは最大4件で、5件以上はネットワーク0で fail-closed。
  検索結果のsnippetは根拠にせず、WebBrokerのreceiptとhashを確認した本文だけを使う。

## 視聴者ごとの記憶

- `src/docich/comment/viewer_memory.py` が視聴者ごとの過去会話を bounded に保持する。
  再生成功まで到達した返答だけを記録し、同じバッチにいる視聴者の記憶だけをプロンプトへ渡す。
  他人の記憶を混ぜない。
- 既定は有効（`COMMENT_VIEWER_MEMORY_ENABLED=1`）。上限はユーザー500人、1人24往復、
  保持365日、プロンプトに出すのは最大4件・2200字、本文240字・返答320字に丸める。
  `dociai` と `dociaich` は除外する。
- 記憶のキーはプラットフォームと安定ID（無ければ正規化した表示名）で作る。

## 画面を見た応答

- `COMMENT_SCREEN_CONTEXT_ENABLED=1`（既定0）で、Jev がコメントごとに
  `screen_need = required / not_required / uncertain` を判定する。判定は本文だけで行い、
  画像の取得や送信はまだ行わない。
- `required` かつ画像対応モデルが `DOCICH_LLM_IMAGE_AGENTS` に完全一致で明示され、
  運用者がキャプチャを承認しているときだけ、1バッチ最大1枚のJPEGを取得して返答に添付する。
  取得元は `direct_x11`、長辺1280px以下・1MiB以下、取得上限2秒、送信前の最大age 5秒、
  生成後も60秒以内かつcanonical scene一致を要求する。期限切れ・scene変化・取得失敗時は
  画像なしのテキスト返答へ縮退する。画像はメモリ内だけで扱い、ローカルファイルや記憶へ保存しない。
- 本番有効化は owner-only の `probe_image_model` → `configure_comment_screen`、停止は
  `disable_comment_screen`。コード既定は無効で、本番は `COMMENT_SCREEN_CONTEXT_ENABLED=1` と
  Jev分類器が設定されている（2026-12-22 実測。画像が実際に添付されたかは未確認）。

## 英語コメント

- 分類器が `is_english` を付けたコメントがあると、まず日本語で返答を生成し、その後に
  対象の段落だけ英訳して順序を保ってバイリンガル音声として再生する。
- 翻訳は補助処理であり、失敗・段落数不一致・検証失敗時は日本語返答だけを採用して継続する。
  翻訳も日本語本文と同じ出力ガードを通す。

## バグ報告のIssue化

- `COMMENT_CLASSIFIER_BACKEND=jev` の環境では既定で有効（`COMMENT_BUG_ISSUE_ENABLED=1`、
  停止は `0`）。`stream_bug_report` に分類されたコメントを `azumag/docich` へIssue化する。
- 正規化本文のSHA-256先頭32桁で重複排除し、新規起票は1時間4件・1日12件まで。
  `gh` 失敗時は5分間再試行を抑止する。起票は fail-open で、コメント返答を止めない。
- 本文には視聴者名を書かない。既定（`COMMENT_BUG_ISSUE_TEXT_MODE=none`）では症状候補・
  時刻・診断event id・取得できた配信サムネイル・固定形式の動作要約だけを載せる。
  `redacted` を明示したときだけ伏字済み本文を引用し、投稿前に秘密情報を走査する。

## チャットコマンドと視聴者参加

- `!timetable`: 自動コーナーの一巡予定（`timetable.json`）だけを読んで返す。120秒の全体
  cooldown と同一メッセージIDの重複抑止があり、GameSwitchやpuyo slotの有無に依存しない。
- `!civ focus <query>` / `!civ watch <query>` / `!文明注目 <query>` / `!civ clear` /
  `!文明解除`: AI文明観察日記の注目対象を最新優先で更新する。通常のコーナー実行中でも使える。
- TRPGコーナーはTwitchアンケートを優先し、使えないとき（本番は `TWITCH_POLLS_ENABLED=0`。2026-12-22 実測）はチャットの `!1`〜`!4`（`1` や
  `!vote 1` も可）と `!accuse <容疑者> [トリック]` を読む。
- `!rensa` は連鎖パズル対戦用だが、同コーナーは `enabled = false` で停止中である。
- 特権操作を要求するコマンドは `games/soviet_now/lib/twitch_command_registry.sh` で
  deny-by-default。viewer role 以外は認証済みtransportが有効になるまで許可されない。
- 視聴者参加は主にTwitchの公式アンケート・チャンネルポイント予想を使う。
  AI探偵ミステリーはアンケートと予想だけで参加し、チャットの自由文は読まない。
  アンケートが無効のときは、調査の行動をAI探偵が選んで進める。
  予想王・半熟英雄・TRPGも予想・アンケート基盤を使う。参加者が0人でもコーナーは完走する。

## 送信キューと音声キュー

- チャット送信は `tmp/.outbound_chat_queue/` の単一キューで直列化する。状態は
  `pending / processing / sent / failed / unknown / dlq / expired / meta / dedup`。
  同一メッセージのenqueue dedupは既定30秒、`chat_worker` は1tick最大5件を2秒間隔で送る。
  Twitch送信失敗は最大5回再試行し、認証失敗時は指数バックオフ（60秒〜最大900秒）を置く。
  `chat_worker.paused` 中は新規enqueueも拒否する。
- 読み上げは `tmp/.comment_queue/` に `comment_*.txt` を積み、`audio_worker` が
  `say_enqueue.sh` で再生する。同一テキストの音声enqueueは120秒間抑止する。
  ラジオのdeferredキューはコメント再生の後ろに回り、番組枠コーナー中は新規ラジオ生成を止める。
- 詳細は [[ラジオと音声|Radio-and-Speech]] と [[配信基盤|Streaming]] を参照する。

## 関連ページ

- [[ラジオと音声|Radio-and-Speech]] — TTS・再生キュー・字幕・BGM
- [[番組コーナーと自動ローテーション|Corners]] — 参加型コーナーと予想
- [[AIモデルの使い分け|AI-Models]] — 返答生成のモデルチェーンとバックオフ
- [[WebUI]] — コメント画面参照の有効化・設定の確認
