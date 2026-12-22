# ラジオと音声

ラジオの生成・音声合成・再生キュー・字幕・BGMをまとめる。
正本は `scripts/radio/`、`scripts/audio/`、`src/docich/speech.py`、`src/docich/captions.py`、
`src/docich/bgm_owner.py`、`games/soviet_now/broadcast/scheduler.sh` である。
soviet_now 側の同名スクリプトは docich の実装へ委譲するラッパーになっている。

## ラジオのコーナー

`radio_worker` がゲーム数（`game_count.txt`）の変化と5分ごとの定期tickを監視し、
`schedule_nonessential_audio_jobs` を呼ぶ。

- **時刻ベース**: 毎時 `:00` / `:30` にニュース、`:05` にランダム教養コーナー、
  `:15` / `:45` に時事ニュース速報（jiji）。
- **ランダム教養コーナー**: 27本のプールから1本を無作為に選ぶ。金融・マーケット・
  危険地帯・音楽知識・健康・落語・朝食・天気・Wikipedia・観光・昼食・占い・悪魔辞典・
  AI知識・ソビエトクイズ・ブルーグラス・夕食・再定義・ソビエトライフハック・世界の夕食・
  今日は何の日・財テク・お得情報・不動産・サバイバル・夜食・地元日本。
- **その他の専用コーナー**: テーマ、ニュース、戦略解説、ロールバック、時事ニュース速報、
  祝祭など。ゲーム終了後の新試合検知や `pending_strategy_radio.json` でも生成する。
- **手動トリガー**: `process_external_audio_triggers` が操作者の明示指示を処理する。
  自動生成の停止フラグとは独立して動く。
- **自動生成の停止・抑制**: `RADIO_GENERATION_ENABLED=0` で自動生成を完全に止める。
  ほかに、deferredキューが `RADIO_DEFERRED_QUEUE_MAX`（既定5）を超えたとき、
  ピーク時間帯でキューが1件以上残るとき（`PEAK_HOURS_QUEUE_GATE_ENABLED=1`）、
  CPU使用率が95%以上（90%未満で再開）のとき、番組枠コーナー中
  （`tmp/.program_corner_active`）は新規生成を止める。既に生成済みの音声は止めない。
- **品質・事実確認**: `RADIO_QUALITY_CHECK_ENABLED=1`、`RADIO_FACT_CHECK_ENABLED=1`、
  `RADIO_WEB_GROUNDING_ENABLED=1` が既定で有効。出力は既存のon-air guardを通る。
- 生成された本文は `tmp/.radio_deferred_queue` に積まれ、`audio_worker` がコメント再生の
  後ろに再生する。

### 時事ニュース速報（jiji）

- ラジオの `start_radio_corner_jiji` は Google News の見出しを取得し、未読の見出しを1件選ぶ。
  見出しが無い・既読ならAIが政治・外交・国際情勢・経済・社会制度から自主探索する。
- 調査は `RADIO_MAIN_PREPASS_AGENT` / `RADIO_MAIN_FALLBACK` の順に試し、失敗時は
  `scripts/radio/fetch_radio_grounding.py` にフォールバックする。既読は見出し・URLハッシュ・
  実際に扱った話題で重複を避ける。
- 生成成功時は `tmp/history/jiji_breaking_archive.jsonl` に速報アーカイブを追記する。
  このアーカイブを材料にするのがコーナー `jiji-news`（上限9分、スライド解説）である。
  スライド原稿は `[jiji_news_corner].script_agents`（本番 `@direct_default`）で生成し、
  失敗時は決定論的な速報アーカイブのスライドへ fail-closed で落ちる。
- コーナーの詳細は `config/docich.soren-live.toml` と `src/docich/jiji_news_corner.py`、
  `src/docich/jiji_news_briefing.py` を参照する。
- 別系統の `news-paper` worker は `config/news-paper.toml` の `enabled = false` が既定で、
  本番に常駐していない（`docs/operations/news-paper-worker.md`）。

## VOICEVOX の接続先の切替

- `VOICEVOX_URLS` に優先順のURLをカンマ区切りで並べる。旧キー
  （`VOICEVOX_URL_PRIMARY` / `VOICEVOX_URL_FALLBACK` / `VOICEVOX_URL_LOCAL` / `VOICEVOX_URL`）も
  読み、`VOICEVOX_URLS` があればそちらを優先する。
- 合成は `docich voicevox synth`（`src/docich/speech.py`）が担当し、各URLを上から試す。
  失敗したエンドポイントは指数バックオフ（既定 30秒 ×2、上限900秒）で休ませ、状態を
  `voicevox_endpoints.json` に保存する。バックオフ中でも他のエンドポイントを先に試し、
  全部が休止中でも順に再試行して合成を拒否しない。
- 状態は `ready` / `backoff` / `disabled`。WebUIのAudioタブで全エンドポイントの疎通確認
  （`GET /version`）、backoff全リセット、個別のdisable/enableができる。
  CLIは `bin/docich voicevox endpoints` でも確認・操作できる。
- 本番の `.env` に `VOICEVOX_URLS` があればそれが使われ、無ければ旧キーの連鎖を使う。
  接続先の変更は worker が `.env` を読み直す経路と、合成ごとの参照で反映される。

## 読み補正

- 読み替え辞書は `config/voicevox_word_replace.txt`（TAB区切り、行頭 `#` コメント）が正本。
  サブモジュール側の同名辞書を `VOICEVOX_WORD_REPLACE_FILE` で指した場合はfallbackとして
  マージし、重複する置換前はdocich側を優先する。
- `src/docich/speech_reading.py` が合成直前の文字列だけを正規化する。字幕テキストは変えない。
  固定・複合語辞書、文脈正規表現、単独「札」の文脈解決、数字・助数詞・記号・英字1字の
  読み自然化を行う。URL・メール・パス・バージョン・時刻・日付・ハッシュは保護する。
- `VOICEVOX_READING_RULES=0` で大小文字無視の辞書適用と読み自然化を止める。
  `VOICEVOX_INTONATION_VARY=0` で文ごとの抑揚変化を止める。文分割・抑揚は `。！？!?` を
  残して行い、`？！` 終わりは1.12倍、40字以上の文は0.92倍にする（`VOICEVOX_INTONATION` の
  ±15%以内）。
- `src/docich/speech_sudachi.py` は SudachiPy の読みと `audio_query` の `kana` を突き合わせ、
  明確に食い違う漢字トークンだけをひらがなへ置き換えて最大1回再クエリする。任意依存で
  fail-open（未導入・失敗時は元のクエリを使用）。`VOICEVOX_SUDACHI_FIX=0` で無効化できる。
- 表示文と読み上げ文を分ける台本は `speech_text.py` が扱う。`tts_text` が表示文と
  対応しない（文数・文末・長さが極端）場合は表示文を読み、`voicevox_text.log` に記録する。
- 読みの確認は `bin/docich voicevox kana "…"`、`--offline`、`--json-script`、
  `bin/docich voicevox synth --show-normalized` を使う。kanaの確認は実際の音声・アクセントの
  受入確認ではない。

## 再生キュー

- `scripts/audio/audio_worker.sh` が5秒周期で再生キューを消化する。主な入力は
  `tmp/.comment_queue/` の `comment_*.txt`（コメント・ラジオ・コーナー告知など）で、
  再生中は `.playing` にrenameする。`say_enqueue.sh` がFIFO・合成ロック・再生を担当する。
- 音声enqueueは120秒の同一テキストdedupを持つ。コメント再生はラジオのdeferredキューより
  優先され、ラジオはコメントの後ろに回る。外部音声トリガーも `audio_worker` が処理する。
- `say_enqueue.sh` はVOICEVOXを主経路とし、失敗時に Google TTS / COEIROINK などの既存経路を
  使う。英語コメント向けのバイリンガルTTSと英語TTSもある。
- 再生失敗・ハングは `played.log` と連続失敗監視で検出し、リトライ・フォールバックする。
  音声合成の失敗で配信全体を止めない。
- `docich-audio-priority.service` は RetroArch・PulseAudio・配信FFmpeg・TwiCa feeder を
  nice -10 に保ち、関連するtmux-spawn scopeの `cpu.weight` を1000に保つ。CPU飽和時の音切れを
  抑えるための補助で、音声が正しく鳴っていることの証明ではない（`ops/audio_priority/README.md`）。

## 字幕（ネイティブTwitch CC）

- 字幕はコード既定では無効のopt-inで、本番は `DOCICH_CC_ENABLED=1`（2026-12-22 実測）。`DOCICH_FFMPEG_BIN` に `docichcc` filter入りのcustom FFmpegを指定し、
  `DOCICH_CC_ENABLED=1`、必要なら `DOCICH_CC_SOCKET` を設定する。`docich doctor` が
  binary・`docichcc`・`libx264 a53cc` の能力を事前確認する。
- 日本語音声のchunkと英訳からprivateなplanを作り、FFmpegのUnix socketへ
  `prepare → commit → clear` を送る。`executionId` で古い音声のlate clearが新しい字幕を
  消さないようにする。
- 翻訳は完全一致のJSON schema（`{"translations":[...]}`）だけを受理し、thinking・tool trace・
  Markdown・余分なkeyを抽出しない。CEA-608向けASCII正規化と32桁×2行の上限を守る。
- 字幕は補助経路であり、custom binary不在・能力不足・翻訳失敗・socket失敗のいずれでも
  通常の映像・音声コマンドへ fail-open する。`bin/docich status` は
  `captions.requested` / `captions.active` / `captions.detail` を分けて表示する。
- 詳細は `docs/twitch_closed_captions.md` と `native/ffmpeg/README.md`。

## BGM

- `docich-bgm.service` は天気・論文・CLIゲームなどのコーナーに共通のフォールバックBGMを流す。
  半熟英雄・Soren91・sorengame・external-video-view では重ねない。
- 所有権は `DOCICH_BGM_OWNER` で選ぶ（既定 `soren`、`docich` で docich 側が所有）。
  PulseAudio を自分のcgroupで起動・所有せず、既存の `soren_null` へ流す。再生状態は
  `tmp/state/bgm_worker.json` に残る。
- 本番は `docich-bgm.service` が動作中である（2026-12-22 実測）。導入・切替・戻し方は
  `deploy/docich-bgm/README.md`、状態確認は `bin/docich-bgm-install --status` を使う。

## 関連ページ

- [[視聴者コメントと応答|Comments]] — コメント生成・送信キュー・画面参照
- [[番組コーナーと自動ローテーション|Corners]] — ラジオと別系統の番組コーナー
- [[配信基盤|Streaming]] — エンコーダ・字幕・共通オーバーレイ
- [[WebUI]] — Audioタブ・エンドポイント操作・手動enqueue
