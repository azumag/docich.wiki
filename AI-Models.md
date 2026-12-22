# AIモデルの使い分け

AIの呼び出しは「シェル系」と「docich TOML系」の2系統がある。
どちらも「先頭が最優先で、失敗したら次の候補へフォールバックする」順序付きチェーンだが、
定義場所・編集方法・使えるproviderが異なる。個々のモデル名や現在の本番順序はすぐ変わるため、
ここには列挙せず正本を案内する。

正本は `docs/operations/model-chain-inventory.md`、
`src/docich/llm/chain_defaults.py`、`config/docich.soren-live.toml`、
`games/soviet_now/core/config.sh`、WebUIのChains/Backoff/Peakタブである。

## 2系統のチェーン

| 系統 | 定義 | 主な利用者 | 備考 |
|---|---|---|---|
| シェル系 | `games/soviet_now/core/config.sh` の `AI_COMMON_AGENTS` など。`.env` が上書きする | Soren本体のラジオ・コメント・改善ループ | `opencode:` / `opencode-go:` などのCLI系が中心。直接HTTPの `*-api` は使わない |
| docich TOML系 | `config/*.toml` の各コーナー節と `[llm.chains]` のプリセット | docichのコーナー（PAPER・時事・ついたて・半熟など） | CLI系と直接HTTPの `*-api` を1つのチェーンに混在させると `invalid_config` |

- シェル系は `.env` → `config.sh` の順で解決し、未設定キーだけ既定値で埋める。
  `RADIO_AGENTS` / `COMMENT_AGENTS` / `RADIO_PREPASS_AGENTS` / `COMMENT_TRANSLATION_AGENTS` は
  空なら `AI_COMMON_AGENTS` を継承する。`MODEL_IMPROVE_LIST` は別系統である。
- docich TOML系の既定チェーン `[llm.chains].direct_default` は
  `src/docich/llm/chain_defaults.py` の3キー（`AI_COMMON_AGENTS` / `MODEL_IMPROVE_LIST` /
  `PEAK_HOURS_AGENT_PREFERENCE`）を正本とし、`src/docich/webui_resources/defaults.json` と
  `manifest.json` は `python3 ops/build_webui_resources.py` で同期する。編集後は
  `--check` で正本との一致を確認する。
- 直接HTTP（`*-api:`）を許すラベルは COMMENT / RADIO / CORNER / IMPROVE だけで、
  RESEARCH と（RADIO以外の）PREPASS はCLI専用である。許可判定は
  `src/docich/llm/policy.py` の `direct_label_allowed()` に集約されている。
- docichネイティブのdispatcherでは、退役済みMiniMax providerと `local` providerを
  受け付けない。旧設定に残っていても起動時に拒否される。
- コーナーやラジオの実AI実行は、設定されたチェーンに加えて `DOCICH_ALLOW_REAL_AI=1` などの
  明示的な許可が必要な経路がある。設定ファイルにチェーンがあるだけで課金実行が始まるとは限らない。

## フォールバックとバックオフ

- チェーンは先頭から順に試し、失敗したら次の候補へ進む。フォールバックの理由・結果は
  `tmp/state/ai_stats/<YYYYMMDD>.jsonl` に attempt / ok / fail / winner / all_failed として残る。
- **レート制限（429など）**: モデル別の長いバックオフを使う。`AI_BACKOFF_SEC_ITEMS`
  に `"model:秒"` を空白区切りで書く。既定は COMMENT / RADIO / CORNER / IMPROVE 系で
  18000秒、その他は600秒。状態は `tmp/state/ai_backoff/<sanitized>`。
- **一過性のプロバイダ/CLI失敗（rc≠0・timeoutなど）**: `AI_BACKOFF_FAILURE_SEC`（既定300秒）を
  基準に、連続失敗で2倍ずつ（最大8倍）延ばし、上限は
  `AI_FAILURE_STREAK_MAX_BACKOFF_SEC`（既定3600秒）。汎用失敗のバックオフは
  `radio_main` / `radio_prepass` / `default` のラベルスコープに分かれ、RADIOのtimeoutが
  COMMENTやCORNERまで止めない。429の明示バックオフは従来どおりモデル単位で共通である。
- WebUIのBackoffタブでモデル別設定と `AI_AGENT_BACKOFF_SEC` / `AI_BACKOFF_FAILURE_SEC` を編集でき、
  稼働中のバックオフの残り時間確認・個別クリア・全クリアができる。

## ピーク時間帯と並べ替え

- `PEAK_HOURS_WINDOWS`（既定 `10-13,15-19`）、`PEAK_HOURS_TZ`（既定 `Asia/Tokyo`）、
  `PEAK_HOURS_AGENT_SWAP_ENABLED=1` のとき、ピーク中は
  `PEAK_HOURS_AGENT_PREFERENCE` に一致する候補を優先順に先頭へ並べ替える。
  並べ替えだけで、候補の追加・削除はしない。チェーンに無いモデルは無視される。
- `PEAK_HOURS_QUEUE_GATE_ENABLED=1` はピーク中に生成キューを抑制する既存のゲート。
  改善用のピークチェーンは `IMPROVE_PEAK_CHAIN_ENABLED` と
  `IMPROVE_PEAK_HOUR_DEFER_ENABLED`（旧defer、既定0）で別に制御する。
- WebUIのPeakタブで時間帯・TZ・優先候補・スワップ・キューゲート・改善ピークチェーンを編集できる。

## タイムアウトと共有レーン

- レーンは COMMENT / RADIO / CORNER / IMPROVE / RESEARCH に分かれ、それぞれのキューで直列化する。
- タイムアウト既定は COMMENTが `COMMENT_CODEX_TIMEOUT`（90秒）、
  RADIO / CORNER / IMPROVEが `RADIO_CODEX_TIMEOUT`（240秒）、
  RESEARCHなどが `CODEX_TIMEOUT`（300秒）。RADIO系のキュー待ち上限は
  `AI_RADIO_QUEUE_MAX_WAIT_SEC`（300秒）、RESEARCHは待機なしが既定。
- 直接HTTPを含む生成チェーンの共有予算は240秒で、`src/docich/llm/dispatch.py` が
  全候補の合計に適用する。1候補のtimeoutが残り予算を超えないようclampする。
- コーナー・ラジオ・コメントは共有の `docich.llm` dispatcher を使い、provider失敗時は
  チェーン内の次候補へフォールバックする。discordの会話Botは別系統で、
  `DOCICH_DISCORD_LLM_PROVIDER`（既定 `compatible`）と専用のモデルallowlistを使う。

## 確認・変更する場所

| 目的 | 場所 |
|---|---|
| チェーンの現在値・実効値・編集 | WebUIのChainsタブ（`AI_COMMON_AGENTS` など6キー）。保存は `.env` へ原子的書き込み＋workerへのreload |
| モデルの一時停止 | WebUIの各行の⏸。`<CHAIN>_PAUSED` に位置を保存し、保存時に本体チェーンから除外する。最後の1件は停止できない |
| バックオフ設定・稼働中バックオフ | WebUIのBackoffタブ。`AI_BACKOFF_SEC_ITEMS` / `AI_AGENT_BACKOFF_SEC` / `AI_BACKOFF_FAILURE_SEC` |
| ピーク時間帯 | WebUIのPeakタブ。`PEAK_HOURS_*` と `IMPROVE_PEAK_*` |
| コーナー用TOMLチェーン | `config/docich.soren-live.toml` の各コーナー節と `[llm.chains]`。`@direct_default` などのプリセット参照は `src/docich/llm/policy.py` が解決する |
| チェーン既定の正本 | `src/docich/llm/chain_defaults.py`。編集後は `python3 ops/build_webui_resources.py` で `defaults.json` / `manifest.json` を同期 |
| 統計・失敗理由 | WebUIのStatsタブ、`tmp/state/ai_stats/<YYYYMMDD>.jsonl`、`tmp/state/ai_backoff/` |
| 健全性・reload | WebUIのHealthタブ。radio/chat workerへSIGUSR1を送る |

- WebUIのチェーン変更は `.env` を書き換え、10秒以内のhot-reloadを狙うが、
  `config.sh` の既定値を変えた場合はworkerの完全再起動が必要である。
- `AI_COMMON_AGENTS` などの既定は本番 `.env` で上書きされていることがある。
  画面の「実効値」と実際のworker環境が一致するかは、read-only diagnosticsや
  workerの再起動時刻と合わせて確認する。
- モデル名の追加・削除・順序の変更は、コスト・レート制限・フォールバック先の能力に
  影響する。変更はPR・レビュー・CIを通し、WebUIから行う場合もオーナー操作として扱う。

## 関連ページ

- [[WebUI]] — Chains / Backoff / Peak / Stats / Health の画面
- [[視聴者コメントと応答|Comments]] — COMMENTチェーンと返信生成
- [[ラジオと音声|Radio-and-Speech]] — RADIOチェーンと読み上げ
- [[模擬売買と実売買|Trading]] — PAPER/LIVEの改善・台本チェーン
- [[反映と監視|Deploy-and-Monitoring]] — 設定変更の反映と診断
