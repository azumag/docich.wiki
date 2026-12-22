# Web UI（モデルチェーン / コーナー / 配信 / LIVE 管理）

Sorenのモデルチェーン・バックオフ・ピーク時間帯、コーナー、LIVE取引、配信、オーバーレイ、
音声、予想、プロンプト、統計、健全性をブラウザから操作する管理UI。
実装は `src/docich/webui.py`（Python標準ライブラリのみ）と
`src/docich/webui_resources/index.html` / `defaults.json` / `manifest.json` で、
フロントエンドはvanilla JSの単一ページである。

本番は `docich-webui.service` が動作中（2026-12-22 実測）。
本番で使うときは `--config config/docich.soren-live.toml --soren-root /home/ubuntu/soren` を
明示する。`--config` が無いと既定の `config/docich.toml`（`state_dir = run`）を読み、
本番の状態ではなく空の状態を表示する。

## 画面

| タブ | 内容 |
|---|---|
| Dashboard | 現在のゲーム・改善・worker・ピークの要約、7日トレンド、backoff残り、Top 3 agents、worker一覧 |
| Status | コメント/ラジオ/改善/wildcardの生成状態、game状態、worker詳細、改善ログ末尾 |
| Corners | コーナーローテーションの状態、コーナー一覧（自動選択・最終実行・cooldown・状態）、手動開始・時刻指定予約・予約取消・手動停止・ローテーション復旧、半熟英雄の再開/新規開始、ついたて将棋BOT、特別コーナー（OBS/SRT）、メリケンAI描画ホスト、コーナー状態ファイル |
| LIVE | LIVE取引の状態・ON/OFF・shadow/trade切替、初期方針のセットアップ（export/preview/activate）、実現損益、約定による純収支、オープンポジション、直近fill、期首残高 |
| Stream | 配信状態、配信開始/停止、チャット停止/再開、予想・改善ワーカーの停止/開始、配信設定（解像度・FPS・ビットレート・音声遅延・CC） |
| Overlay | 通知キュー、作業中バナー、上部サマリの上書き、プレビュー |
| Audio | Twitch自動広告スヌーズ、Audioキュー（確認・全クリア）、VOICEVOXエンドポイント連鎖（疎通確認・backoffリセット・disable/enable）、手動enqueue |
| Predictions | Twitch予想の状態、リモート予想一覧、同期・作成・解決・キャンセル。予想worker停止中はタブ自体を隠す |
| Chains | 6種のモデルチェーンの表示・編集・モデル一時停止 |
| Backoff | モデル別バックオフ設定、稼働中バックオフの残り時間・個別/全クリア |
| Peak | ピーク時間帯・タイムゾーン・優先候補・スワップ・キューゲート・改善ピークチェーン |
| Prompts | `prompts/` と `soren91/prompts/` のMarkdownプロンプトの参照・編集（mtime楽観ロック） |
| Stats | `tmp/state/ai_stats/<YYYYMMDD>.jsonl` の直近N日の統計、失敗理由、チェーン別・モデル別の成績 |
| Health | 稼働状態と、radio/chat workerへのreload（SIGUSR1） |

## 起動方法

```bash
bin/docich webui                          # 127.0.0.1:8787 で起動（soren_rootは自動検出）
bin/docich webui --dry-run                # 起動せず設定解決結果だけ表示
bin/docich webui --soren-root /path/to/soren
bin/docich webui --read-only              # 閲覧専用
bin/docich webui --port 9000
```

本番のsystemd unitは `docich-webui.service`（`ExecStart` は
`bin/docich --config config/docich.soren-live.toml webui`。`soren_root` はlive profileの
`[webui] soren_root` または `--soren-root` で指定する）。
コード更新後はowner-onlyの `restart_webui` operationで固定unitだけを再起動する。

```bash
gh workflow run "VM operations" --repo azumag/docich --ref main \
  -f operation=restart_webui -f target=production -f ref=main -f confirm=production
```

このoperationはunitがactiveであることに加え、ローカルポートに配信されているHTMLが
デプロイ済みの `index.html`（manifestハッシュ照合済み）とバイト一致するまで成功にしない。

WebUIのHTML・JS/CSS・候補既定値は `src/docich/webui_resources/` にあり、
`python3 ops/build_webui_resources.py` で `manifest.json` を生成する。
チェーン既定の正本は `src/docich/llm/chain_defaults.py` で、編集後は同じスクリプトで
`defaults.json` / `manifest.json` を同期し、CIの `--check` を通す。
resourceの更新は同じプロセスの次のGETで読み込まれるが、backend Pythonの変更は
WebUIの再起動が必要である。

## 設定 (`config/docich.toml` の `[webui]` / live profile)

```toml
[webui]
bind = "127.0.0.1"
port = 8787
soren_root = ""
token = ""
token_env = "DOCICH_WEBUI_TOKEN"
read_only = false
read_only_token = ""            # 設定時、このtokenは全mutationを拒否するviewerになる
read_only_token_env = "DOCICH_WEBUI_READONLY_TOKEN"
allow_cors = false
allowed_origins = []            # 実値は DOCICH_WEBUI_ALLOWED_ORIGINS でも指定できる
allowed_origins_env = "DOCICH_WEBUI_ALLOWED_ORIGINS"
```

## 認証・セキュリティ

- 主防御はTailscale ACL（tailnet外からは到達不能）。`tailscale serve --bg --https=443 http://127.0.0.1:8787`
  でHTTPS公開する。serveの初回承認やroot権限の扱いは既存手順に従う。
- 任意の二層目としてBearer token（`token` または `token_env`）。SPAはログインフォームで
  入力したtokenをsessionStorageへ保存し、`Authorization: Bearer` または `X-WebUI-Token`
  ヘッダで付与する。URL query（`?token=`）は受理・生成しない。比較は `hmac.compare_digest`。
- **fail closed**: bindがloopback以外、かつ `read_only=false`（writable）、かつtoken未設定の
  組み合わせは起動時にerrorで拒否する。`--bind` / `--read-only` の上書き後も検証する。
- **mutation防御**: PUT/POST/DELETEにはHost/Origin allowlist、CSRF token
  （`GET /api/csrf` で取得し `X-CSRF-Token` で送る）、`Content-Type: application/json` を課す。
  `read_only_token` で認証したcallerはviewerとして全mutationを拒否する。
  `read_only` モードでも書き込み系は403になる。
- `/api/workers`、`/api/stream`、`/api/config` の更新など危険な操作は追加で
  `confirm: true`（または `X-Docich-Confirm`）を要求する。LIVEの `trade` ONは
  `confirm="TRADE"` を要求する。
- ログはクエリを除いたパスのみ記録し、`?token=` 等の値は `REDACTED` にする。
- `.env` の書き込みはホワイトリスト（`WEBUI_ALLOWLIST`）のみ。シークレットキー
  （API_KEY / TOKEN / SECRET / STREAM_KEY / PASSWORD）は書けない。値の検証、空白を含む値の
  引用符付け、ブール値の `0`/`1`、`PEAK_HOURS_TZ` のIANA名、`<CHAIN>_PAUSED` の形式を
  厳格に検査し、バックアップ→一時ファイル→`os.replace`→`chmod 600` の原子書き込みと
  mtimeによる409競合検出を行う。

## モデルチェーン・バックオフ・ピーク

- **Chains**: `AI_COMMON_AGENTS`（共通原典）/ `MODEL_IMPROVE_LIST` /
  `RADIO_AGENTS` / `RADIO_PREPASS_AGENTS` / `COMMENT_AGENTS` / `COMMENT_TRANSLATION_AGENTS` を
  表示・編集する。先頭が最優先で、失敗時に次へフォールバックする。空欄は共通原典の継承。
  各行の⏸でモデルを一時停止でき、停止中は順序と位置を保ったまま保存時に本体チェーンから除外される
  （▶で同じ位置へ復帰）。最後の1件は停止できない。停止位置は `<CHAIN>_PAUSED`
  （`index:agent` のカンマ区切り）として `.env` に保存され、ランタイムは参照しない。
- **Backoff**: `AI_BACKOFF_SEC_ITEMS`（`model:秒` の空白区切り）、`AI_AGENT_BACKOFF_SEC`、
  `AI_BACKOFF_FAILURE_SEC` を編集する。レート制限はモデル別の長いバックオフ、
  一過性のプロバイダ/CLI失敗は `AI_BACKOFF_FAILURE_SEC`（既定300秒）の短いバックオフを使う。
  稼働中のバックオフ（`tmp/state/ai_backoff/<sanitized>`）の残り時間確認・個別/全クリアもできる。
- **Peak**: `PEAK_HOURS_WINDOWS` / `PEAK_HOURS_TZ` / `PEAK_HOURS_PRIORITY_AGENT` /
  `PEAK_HOURS_AGENT_PREFERENCE` / `PEAK_HOURS_AGENT_SWAP_ENABLED` /
  `PEAK_HOURS_QUEUE_GATE_ENABLED` / `IMPROVE_PEAK_CHAIN_ENABLED` /
  `IMPROVE_PEAK_HOUR_DEFER_ENABLED` を編集する。ピーク中は優先候補を先頭へ並べ替えるだけで、
  候補の追加・削除はしない。
- **Stats**: `tmp/state/ai_stats/<YYYYMMDD>.jsonl` の attempt / winner / fail / all_failed を
  直近N日分表示し、失敗理由・チェーン別成功率・チェーン×モデル詳細を見る。
- **Health**: 稼働状態を表示し、radio/chat workerへSIGUSR1を送る。
  保存後に自動reloadを試行するが、`config.sh` の既定値変更はworkerの完全再起動が必要である。

## コーナー・配信・音声・予想

- **Corners**: コーナーローテーションの状態（`corner_rotation.json` の固定投影）、
  コーナー一覧と自動選択の可否・理由、手動開始（分数指定、PAPERと半熟英雄は無視）、
  時刻指定予約、予約取消、手動停止、ローテーション復旧を提供する。
  半熟英雄は「開始予約」「最新セーブから再開」「第1話から新規開始」を選べる。
  ついたて将棋BOT、特別コーナー（OBS/SRT受信の準備・予約・終了）、メリケンAI描画ホスト
  （auto/windows/mac）もこのタブにある。詳細は [[番組コーナーと自動ローテーション|Corners]]。
- **Stream**: 配信のオン/オフ（所有者に応じて `docich_stream.paused` または旧マーカー）、
  チャット停止/再開（`chat_worker.paused`）、予想・改善ワーカーの停止/開始
  （`<name>.paused`）、配信設定（`SOREN_DIRECT_STREAM_*` と `DOCICH_CC_ENABLED`、`.env` 保存、
  反映は配信の再起動後）を扱う。詳細は [[配信基盤|Streaming]]。
- **Overlay**: 通知キュー（`overlay_events.jsonl`）、作業中バナー（`codex_work_indicator.json`）、
  上部サマリ上書き（`broadcast_top_override.json`）、プレビューを編集する。
- **Audio**: Twitch自動広告スヌーズ、`tmp/.comment_queue` の再生キュー、
  VOICEVOXエンドポイント連鎖の状態・疎通確認・backoffリセット・disable/enable、
  手動enqueue（120秒dedup、話者上書き）を扱う。詳細は [[ラジオと音声|Radio-and-Speech]]。
- **Predictions**: Twitch予想の状態、リモート予想一覧、同期・作成・解決・キャンセルを行う。
  トークンは画面やAPIレスポンスへ返さない。予想worker停止中はタブを隠す。

## LIVE タブ

WebUIと同じホスト・同じ `state_dir` で動くLIVE botの状態を見て、ON/OFFとshadow/tradeを
切り替える。workerの `live_status.json`、ownerの制御ファイル、LIVE台帳を読み取り専用で
突き合わせ、10秒ごとに更新する。

- 表示: ON/OFF、mode（shadow/trade）、workerの稼働/停止、最終更新、安全停止の理由、
  active policy、実現損益、約定による純収支、ラウンドトリップ数、勝率、オープンポジション、
  直近20件のfill、期首残高。注文ID・APIキー・制御ファイルの中身は返さない。
- **OFF**: 買いも売りも止める。解除に安全クリアや手動の状態編集は不要で、そのままONに戻せる。
- **ON (shadow)**: 監視だけ。注文は送らない。確認入力は要らない。
- **ON (trade)**: 実際に注文を送る。切替の確認として欄に `TRADE` と入力する。
  サーバ側でも `confirm="TRADE"` が無ければ400で拒否する。
- viewer / read-onlyはGETのみ可能で、`POST /api/live/control` は403になる。
- 「初期方針のセットアップ」はPAPERの評価履歴からオーナー承認済みの初期方針を
  `owner_initial` として台帳へ記録する。プレビューは書き込みを行わず、activateは
  preview tokenとwriter leaseを要求する。LIVEのON/OFF・mode・workerは変更しない。
- 詳細な安全ゲートと運用は [[模擬売買と実売買|Trading]] と `docs/operations/live-trading-state.md`。

## 主なAPIエンドポイント

| メソッド | パス | 説明 |
|---|---|---|
| GET | `/` | SPA（HTML） |
| GET | `/api/health` | 稼働状態・soren_root・uptime・最終reload結果・resource状態 |
| GET | `/api/csrf` | mutation用CSRF tokenの発行 |
| GET/PUT | `/api/config` | allowlistキーの値/実効値/既定値の取得・更新（PUTは確認とmtime必須） |
| GET/DELETE/POST | `/api/backoffs` / `/api/backoffs/<sanitized>` / `/api/backoffs/clear` | 稼働中backoffの確認・クリア |
| GET | `/api/stats?days=N` | 直近N日（1..30）のAI統計 |
| GET | `/api/game_state` / `/api/improve_state` | ゲーム・改善状態 |
| GET/POST | `/api/workers` | worker状態・停止/再開 |
| GET/POST | `/api/stream` | 配信状態・開始/停止 |
| GET/POST | `/api/voice/endpoints` | VOICEVOXエンドポイント状態・操作 |
| GET | `/api/peak_status` | ピーク判定・改善ピークチェーン |
| GET/POST/PUT/DELETE | `/api/overlay/*` | 通知・作業中バナー・上部サマリ・プレビュー |
| GET/POST/PUT/DELETE | `/api/audio/queue*` / `/api/audio/enqueue` | 再生キュー・手動enqueue |
| GET/POST | `/api/corners` | コーナー状態・手動操作 |
| GET/POST | `/api/predictions` / `/api/predictions/action` | Twitch予想の確認・操作 |
| GET/POST | `/api/tsuitate-beta` | ついたて将棋BOTの状態・操作 |
| GET/POST/PUT | `/api/special-corner*` | 特別コーナーの状態・設定・受信・開始・終了 |
| GET/POST | `/api/soren91/renderer` | メリケンAI描画ホストの設定 |
| GET/PUT | `/api/prompts` / `/api/prompts/<id>` | プロンプトの参照・編集 |
| GET | `/api/live` | LIVEの制御状態・worker status・台帳overview（読み取り専用） |
| GET/POST | `/api/live/initial-policy/*` | 初期方針のexport・preview・activate |
| POST | `/api/live/control` | LIVEのON/OFFとmode切替（`confirm="TRADE"`） |
| POST | `/api/reload` | radio/chat workerへSIGUSR1 |

## 関連ページ

- [[AIモデルの使い分け|AI-Models]] — チェーン・バックオフ・ピークの正本
- [[番組コーナーと自動ローテーション|Corners]] — Cornersタブの操作対象
- [[配信基盤|Streaming]] — Streamタブ・配信設定
- [[模擬売買と実売買|Trading]] — LIVEタブの安全ゲート
- [[ラジオと音声|Radio-and-Speech]] — AudioタブとVOICEVOX
