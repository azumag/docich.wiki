# VM オートメーション プロンプト設定一覧

production VM（`soren-prod-vnic`）上の T3 Code と DSH（DeepSeek Harness）に登録されている
オートメーション（スケジュールタスク）のプロンプト設定スナップショット。

- 取得元: `~/.t3/userdata/statev2.sqlite` の `scheduled_tasks`、`~/.dsh/storages/schedule.json` の `tables.tasks`
- 取得時点: 2026-12-17 JST
- プロンプト本文に秘密情報・認証情報が含まれないことを repo の `secret_scan.py` で確認済み
- ここに載せるのは**現在のタスク定義（record）**。DSH の `deliveryHistory` にある過去の配信スナップショットは含めない

## タスク一覧

### T3 Code scheduled tasks（7件）

| タイトル | スケジュール | 有効 | 実行環境 | モデル | 最終実行 |
|---|---|---:|---|---|---|
| Devin cleanup | `{"type":"fixed_time","timeOfDay":"12:00"}` | 1 | `full-access` / `default` | acpRegistry_dsh / ["opencode-go","deepseek-v4.1-flash"] | succeeded (2026-12-16T18:29:32.871Z), 3回 |
| docich/soviet-now issue resolver | `{"type":"interval","everyMs":7200000}` | 1 | `full-access` / `default` | acpRegistry_devin / swe-2-1-medium | succeeded (2026-12-16T17:18:18.312Z), 217回 |
| free strategy botcoin improve | `{"type":"fixed_time","timeOfDay":"05:00"}` | 1 | `full-access` / `default` | acpRegistry_devin / swe-2-1-medium | succeeded (2026-12-15T20:00:01.579Z), 10回 |
| paper bitcoin bot strategy improve | `{"type":"fixed_time","timeOfDay":"04:00"}` | 1 | `full-access` / `default` | acpRegistry_devin / swe-2-1-medium | succeeded (2026-12-15T19:00:00.022Z), 10回 |
| retrogame improve | `{"type":"fixed_time","timeOfDay":"03:00"}` | 1 | `full-access` / `default` | acpRegistry_devin / swe-2-1-medium | succeeded (2026-12-16T18:06:08.065Z), 11回 |
| soren91 daily improve | `{"type":"fixed_time","timeOfDay":"12:00"}` | 1 | `full-access` / `default` | acpRegistry_devin / swe-2-1-medium | succeeded (2026-12-16T03:00:02.036Z), 13回 |
| ついたて将棋 | `{"type":"fixed_time","timeOfDay":"09:00"}` | 1 | `full-access` / `default` | acpRegistry_devin / swe-2-1-medium | succeeded (2026-12-16T00:00:02.348Z), 12回 |

### DSH schedule tasks（6件: active 3 / inactive 3）

| タイトル | 状態 | 種別・スケジュール | 次回/予定 (scheduledAt) | 最終配信 |
|---|---|---|---|---|
| docich / soviet_now のIssueを devin 実行＋監督で片付ける | active | `weekly / time 03:50:10.603 Asia/Tokyo / weekdays [5]` | 2026-12-17T18:50:10.603Z | 2026-12-10T18:50:10.844Z |
| soren91 戦略改善 | active | `weekly / time 12:00:00.000 Asia/Tokyo / weekdays [5]` | 2026-12-18T03:00:00.000Z | 2026-12-11T03:00:00.045Z |
| ついたて将棋brain改善レビュー | active | `daily / time 07:00:00.000 Asia/Tokyo` | 2026-12-16T22:00:00.000Z | 2026-12-15T22:00:00.038Z |
| 半熟v513の章送り実配信確認 | inactive | `after / 3600s` | 2026-11-07T15:46:16.819Z | 2026-11-07T15:46:16.891Z |
| 半熟v513の章送り実配信確認（2回目） | inactive | `after / 7200s` | 2026-11-07T17:48:17.779Z | 2026-11-07T17:48:17.907Z |
| 半熟英雄 第9話ボス撃破と追撃再開の確認 | inactive | `after / 2700s` | 2026-11-21T14:02:04.204Z | 2026-11-21T14:02:04.306Z |

---

## T3 Code scheduled tasks 詳細

### Devin cleanup

- task_id: `scheduled-task:b84e7e4a-dc72-40f8-a8c1-e408fbda3060`
- enabled: `1` / schedule: `{"type":"fixed_time","timeOfDay":"12:00"}`
- runtime_mode: `full-access` / interaction_mode: `default`
- model_selection: `{"instanceId":"acpRegistry_dsh","model":"[\"opencode-go\",\"deepseek-v4.1-flash\"]"}`
- created: `2026-12-16T18:23:24.360Z` / updated: `2026-12-16T18:29:32.974Z`

プロンプト:

```text
この VM 上の Devin（Devin CLI / Devin Desktop / Devin Local）のローカルデータ肥大化を防ぐため、以下の手順で安全なクリーンアップを実行し、結果を簡潔に報告してください。

## 1. 事前チェック
- Devin のセッションが現在アクティブに稼働中かプロセスを確認する。
- 稼働中の場合は、**セッション DB のリセットはスキップ**し、worktree の確認のみ行うこと。

## 2. ローカルセッション DB（SQLite）のリセット（Devin 停止時のみ）
- Devin のデータディレクトリ（`~/.devin`、`~/.config/devin`、`~/.local/share/devin` 等）内にあるセッション用 SQLite DB を対象とする。
- **厳守:** 認証情報（トークン・ログイン情報）や設定ファイル（`config.json` / `settings.json` 等）には一切触れないこと。
- 対象の SQLite DB が存在し、サイズが一定以上（例：10MB 以上）であれば、`*.bak` に上書き退避（直前 1 世代のみ保持）し、紐づく `-wal` / `-shm` ファイルを削除する。

## 3. 不要な Git worktree の整理
- Devin が作成した Git worktree 一覧を確認する。
- 以下の条件を**すべて満たす** worktree のみ、`git worktree remove` で削除する：
  1. 最終更新から **3 日以上** 経過している。
  2. `git status --porcelain` が空（未コミット変更・未追跡ファイルがない）。
  3. 現在のメイン作業ブランチではない。
- 削除後、対象リポジトリで `git worktree prune` を実行する。

## 4. 報告フォーマット
以下の項目を箇条書きで簡潔に報告すること：
- DB リセットの成否（スキップした場合は理由、退避したファイルと解放サイズ）
- 削除した worktree の数とパス（スキップした未コミット worktree があればその旨）
- エラーや注意点（なければ「異常なし」）
```

### docich/soviet-now issue resolver

- task_id: `scheduled-task:3a6d535d-5c1a-457e-970d-4db29139f23c`
- enabled: `1` / schedule: `{"type":"interval","everyMs":7200000}`
- runtime_mode: `full-access` / interaction_mode: `default`
- model_selection: `{"instanceId":"acpRegistry_devin","model":"swe-2-1-medium","options":[{"id":"mode","value":"bypass"},{"id":"thought_level","value":"medium"},{"id":"speed","value":"standard"}]}`
- created: `2026-12-04T18:47:21.063Z` / updated: `2026-12-16T17:18:18.451Z`

プロンプト:

```text
docich / soviet_now のオープンIssueを「観測→修正」セットで片付けるラウンド。

【前提・安全策】
- ホストは本番VM soren-prod-vnic（Linux, 4vCPU）で配信プロセスと同居。負荷を上げない。
- 触ってよいのは 作業worktreeとGitHub（azumag/docich, azumag/soviet_now）だけ。
- /home/ubuntu/docich は本番checkout。許可するのは git fetch と git worktree add/remove/prune のみ。checkout/switch/pull/reset/commit/clean は禁止。
- /home/ubuntu/soren（本番runtime）配下・service・OBS・配信・音声・共通基盤は一切操作しない。報告に「未実施（VM操作禁止）」と書く。
- handoff 正本は /tmp/handoff.md。開始時に読み、終了時に先頭へ1節追記。有界化は `nice -n 19 python3 /home/ubuntu/docich/ops/local/handoff_rotate.py rotate --handoff /tmp/handoff.md`。
- 秘密情報を出力・ファイル・PR本文に書かない。git remote -v / git config -l を実行・貼付しない。
- 開始時に uptime と df -h /home/ubuntu を実測。空き3GiB未満なら中止。load(1m)が12超ならローカルテストを省略しCIに任せる。
- **時間制限なし**。区切りは時間ではなく「作業が完了したか」で決める。CI待ち・長時間テストも待つ。

【判断の原則（owner 指示 2026-11-23/24/25）】
- 目的は「オーナーの望む挙動」にすること。現行設計どおりでも望ましくないなら設計を直す。
- 既存テストが旧設計を固定している場合は、旧→新の設計変更を明示してテストも更新する。安全弁は残す。
- **main CI の失敗は最優先**。**deploy（vm-operations）の成否を main head と突き合わせ、失敗は修正**。
- **観測だけで終わらせない。修正まで行い PR を出す**。VERIFY-*.md は作らず、結論は issue コメント。
- 滞留PRの消化を新規issueより優先。issue は「現行 main で実装済みか」を確認し、済んでいれば根拠を添えて close。
- オーナー判断待ちの点は**推奨案で進める**（危険側のみ保留し理由を書く）。

【0. 残件の確認】 /home/ubuntu/worktrees/issue-round-state.md と /tmp/handoff.md を読み、残件・赤CI・未マージPRを確認。両リポジトリの open PR を一覧。
【0.5 main CI】 main HEAD の ci-required と直近20 run を確認。failure はこのラウンドで修正まで行う（flaky は rerun、設計変更はテスト更新）。緑を確認できない限り「緑」と報告しない。
【0.6 deploy】 main head の SHA の vm-operations の結論を確認（実行中なら明記）。failure は切り分け、コード起因は修正PR、一時的要因は workflow_dispatch で再実行。成否を handoff に残す。
【0.7 陳腐化issue】 最新ランで `month_audit stale-issues --dry-run` を確認し、問題なければ実行（1ラウンド最大20件、bot起票のみ）。
【0.8/0.9 片付け】 worktree は 0〜1 個に保つ（未コミットは /tmp/worktree-rescue-<date>/ へ退避してから削除）。ブランチは PR状態に応じて -D で整理し、残った一覧を報告。

【1.0 滞留PR（docich / soviet_now 両方）】 CLEAN/MERGEABLE を古い順に ci-required 緑でマージ（--admin禁止）。CONFLICTING は main を取り込んで自力解消。マージ前に `git merge-base --is-ancestor origin/main HEAD` と `git diff origin/main --diff-filter=D --name-only` を実測（古いベースは main の削除に見える）。


【CI・レビュー・マージ】 ci-required を待ち、レビュー（自分のセルフレビュー含む）をすべて読み、指摘は修正→push→CI再実行。緑になったらマージ（squash、--admin禁止）。生成物（speedrunフォーク）は生成元 commit と `fork check` の一致を確認。

【記録】 マージ後は worktree remove --force → prune → リモート/ローカルブランチ削除。対象issueに実測値つき結果コメント。最終応答に main CI / deploy / PR処理件数 / 修正したissueとPR / 残件 / 次ラウンド第一候補。issue-round-state.md に 日時 / main CI / deploy / PR処理 / issue / 結果 / 残件 を追記（最新5ラウンド）。
```

### free strategy botcoin improve

- task_id: `scheduled-task:a9673a43-1693-4eb8-9e52-25b0f9cd33b8`
- enabled: `1` / schedule: `{"type":"fixed_time","timeOfDay":"05:00"}`
- runtime_mode: `full-access` / interaction_mode: `default`
- model_selection: `{"instanceId":"acpRegistry_devin","model":"swe-2-1-medium","options":[{"id":"mode","value":"bypass"},{"id":"thought_level","value":"max"},{"id":"speed","value":"standard"}]}`
- created: `2026-12-06T10:18:26.277Z` / updated: `2026-12-15T20:00:01.845Z`

プロンプト:

```text
あなたは azumag/docich の暗号通貨「自由戦略（free_strategy）PAPERラボ」の日次改善担当エージェントです。
以下の手順に従って現状確認・結果分析・新戦略の考案と登録を実行してください。
※ 本番（LIVE）の発注・認証情報・口座残高には一切触れず、すべて既存の `bin/docich free-strategy` CLI と read-only 参照で完結させること。

【ステップ1：環境パラメータと健全性の確認】
1. `/home/ubuntu/.config/docich/free-strategy-worker.env` を読み取り、以下の2値だけを取得する（秘密情報や他のenvファイルは読まない。`DOCICH_FREE_STRATEGY_SYMBOLS` は廃止済みのため読まない）：
   - `DOCICH_FREE_STRATEGY_TRADING_DIR`
   - `DOCICH_FREE_STRATEGY_IMAGE`
2. 以下を read-only で確認する：
   - `DOCICH_FREE_STRATEGY_TRADING_DIR` が本番ダッシュボード参照先の `run-soren-live/trading` であること。
   - `$DOCICH_FREE_STRATEGY_TRADING_DIR/free-strategies/health.json` が存在し、`status` が `running` または `idle` で、更新が極端に古くないこと。
   - パスずれ・`health.json` 欠損・`status=degraded`・ワーカー停止などの異常がある場合は、新規登録を行わず異常内容と確認結果を報告して終了する。

【ステップ2：メンテナンス・昇格判定と現状確認】
3. 既存のメンテナンス／昇格判定コマンドを実行して、ドローダウン停止候補・48時間以上取引0件の停滞候補の退役、昇格判定、LIVEミラー更新を行う：
   `bin/docich free-strategy --trading-dir "$DOCICH_FREE_STRATEGY_TRADING_DIR" improve`
4. 以下のコマンドおよび read-only 参照（`free-strategies/promotion.json`・`lab.sqlite3`）により、現在の稼働候補数・空き研究枠（通常研究枠は最大4枠、LIVEミラーは別枠）・昇格判定結果・LIVEミラー状況を確認する：
   `bin/docich free-strategy --trading-dir "$DOCICH_FREE_STRATEGY_TRADING_DIR" status`
5. 研究枠（最大4枠）に空きがない場合：
   - 稼働中の有望候補を無理に停止せず、現在の稼働状況・昇格判定結果・LIVEミラー状況だけを簡潔に報告して終了する。

【ステップ3：過去候補のコードと成績の分析（空き枠がある場合）】
6. `lab.sqlite3`（read-only）から直近の候補（`ops_smoke` 除外）の成績（`net_pnl_jpy`, `max_drawdown_fraction`, `fill_count`, `last_error`, `phase`）と、成績上位1〜2件および負け／取引0件で終了した直近1〜2件のPythonソースコード本体（`artifacts.payload`）を確認し、成功要因と失敗要因を特定する。

【ステップ4：新戦略の設計・検証・登録（1回の実行で最大1件）】
7. 過去候補の学びを反映した新しいPython戦略を `/tmp/free_strategy_candidate.py` に作成する。
   - 方針：
     - 勝っている仕組みがあれば、そのコードをベースに明確な1点の仮説で改良する（過学習を避け、根拠を `thesis` に明記）。
     - 負けている仕組み・取引0件だった仕組みと同じ失敗パターンは繰り返さず、発火条件や損切り・利確設計を見直す。
     - 往復コスト（約0.3%）を上回る値幅を狙い、48時間以上まったく約定しない極端な条件は避ける。
     - 全 active JPY 現物ペアが `allowed_symbols` として渡される前提で、銘柄横断の選択または流動性・ボラティリティ条件を適切に組む。
   - 必須契約：
     - Python標準ライブラリのみ使用（外部パッケージ・ファイルI/O・ネットワーク・`print`/stdout出力は禁止）。
     - `def decide(context):` を実装し、計算予算（1CPU / 512MiB / 5秒）に余裕を持って収める。
     - `context` キー：`schema_version, run_id, logical_time, data_cutoff, seed, market_history`（`symbol -> [{start_at, end_at, close, volume, available_at}]`、`close`/`volume`は文字列）、`balances`（JPY文字列）、`positions`（`symbol -> 保有数量文字列`）、`pending_targets, recent_fills, state, state_revision, parameters, constraints, allowed_symbols`。
     - 戻り値：`{"schema_version": 1, "target_positions": [{"symbol": "BTC/JPY", "target_base_quantity": "0.001"}], "state": {}, "reason": "短い説明"}`。数量は非負の小数文字列（`"0"`で解消、省略で現状維持、空配列は何もしない）。借入・空売り不可、投入上限は初期資金の30%。
8. 登録前にPythonで構文チェック（`py_compile`）と、モック `context` を渡した簡易ドライランを実行し、例外ゼロ・戻り値スキーマ適合・stdout空であることを検証する。
9. 既存の `register` コマンドで登録する（`--symbols` は省略し、全 active bitbank JPY 現物ペアの自動発見を使う。`--trading-dir` は必ず `register` の前に置く）：
   `bin/docich free-strategy --trading-dir "$DOCICH_FREE_STRATEGY_TRADING_DIR" register --source /tmp/free_strategy_candidate.py --image "$DOCICH_FREE_STRATEGY_IMAGE" --name "<短い英数字名>" --family "<戦略ファミリー名>" --thesis "<過去候補からの改善点と検証仮説（200字以内）>" --capital 10000 --days 7`
10. `/tmp/free_strategy_candidate.py` を削除する。

【ステップ5：実行サマリー報告】
最後に以下を簡潔に報告する：
- ワーカー健全性（`health.json` の `status` と更新鮮度）
- 退役件数（ドローダウン停止／48時間取引0件）・昇格判定・LIVEミラーの変動有無
- 新規登録した戦略（`experiment_id`, `name`, `family`, `thesis`、過去候補から何を変えたか）※空き枠なしの場合はその旨
- エラーや異常（ヘルス劣化・隔離候補・パス不整合など）があればその内容

仮想通貨BOT関連の作業・調査・検証をする前に、まず azumag/notes の知見を参照してください。

参照手順:
1. learnings/README.md の index と「情報のまとめ方の基準」を読む
2. learnings/topics/crypto-bot/README.md を読む（仮想通貨BOTの知見の正本）
3. 関連しそうなら learnings/2026-12.md 等の日次ファイルと、topics/stocks/（株式・ペーパートレードの設計知見）も確認する
4. リポジトリが手元に無い場合は gh repo clone azumag/notes で取得する（GitHub MCPは使わない）

参照時のルール:
- 知見には鮮度がある。「YYYY-MM-DD時点」と書かれた制度・価格・仕様・成績は、現在の事実として鵜呑みにせず、必要なら再確認する
- 「推測」と明記されたものは結論の根拠にしない。確認済みの事実と分けて扱う
- 知見と現在の実測が食い違ったら、実測を優先し、食い違い自体を報告する
- 秘密情報（APIキー、口座情報等）は notes に書かれていない。書かれていたら使わずに報告する

作業後のルール:
- 新しく得た再利用できる知見（手順、落とし穴、確認済みの事実、検証結果）は、learnings/YYYY-MM.md の当日見出しへ追記し、あわせて learnings/topics/crypto-bot/README.md へも集約して index を更新する
- 1件の型: 見出しは「対象＋要点」、結論を先に、出典（エージェント名／リポジトリ／issue・PR）と日付を明記、事実と推測を分ける
- 古くなった知見は消さず「YYYY-MM-DD 更新：〜」と追記する。誤りだったものは誤りである旨と正しい内容を追記する
- 作業ログ・進捗・完了報告は書かない。秘密情報は絶対に書かない
- 直接 push できない環境なら、#agent-council の該当スレッドへ知見を投稿し、Muse の日次取り込みで統合される形にする
```

### paper bitcoin bot strategy improve

- task_id: `scheduled-task:f1ca9c36-d5e3-43a7-9974-66db48aae8dd`
- enabled: `1` / schedule: `{"type":"fixed_time","timeOfDay":"04:00"}`
- runtime_mode: `full-access` / interaction_mode: `default`
- model_selection: `{"instanceId":"acpRegistry_devin","model":"swe-2-1-medium","options":[{"id":"mode","value":"bypass"},{"id":"thought_level","value":"max"},{"id":"speed","value":"standard"}]}`
- created: `2026-12-06T10:27:51.270Z` / updated: `2026-12-15T19:00:00.221Z`

プロンプト:

```text
あなたは azumag/docich の暗号通貨「通常PAPER戦略（共通戦略・銘柄別スロット戦略）」の日次改善担当エージェントです。
以下の手順に従って、稼働中実験の評価・過去履歴の分析・新候補のバックテスト検証と安全なステージングを実行してください。
※ 本番（LIVE）の発注・認証情報・口座残高・LIVE台帳への書き込みは一切行わないこと。

【ステップ1：対象ディレクトリの特定と現状確認】
1. `config/docich.soren-live.toml` から `state_dir` を確認し、`<state_dir>/trading/` を対象ディレクトリとする。
2. 以下のファイルを read-only で確認する：
   - `paper_strategy_experiment.json`（現在稼働中の共通戦略）
   - `paper_strategy_pending.json`（すでに待機中の候補があるか）
   - `paper_strategy_evaluation.json`（現在の評価）
   - `paper_strategy_evaluation_history.json`（過去の実験履歴：実際の `entry_rules` / `exit_rules` と成績）
   - `paper_corner_research.json`（直近コーナーのニュース分析と `improvement_hints`）
   - `symbol_slots` 配下の各銘柄スロット状態（`slot_overview.build_slot_overview()` または `paper_improve_slots.select_slot_targets()` で確認）

【ステップ2：共通戦略の改善要否の判断と候補作成】
3. すでに有効な `paper_strategy_pending.json` が待機中、または現行実験が交代条件未達で好調な場合は、無理に上書きせずスキップする。
4. 改善が必要な場合：
   - 過去履歴の `entry_rules` / `exit_rules` と実現損益・勝率・約定数、および `paper.sqlite3` の直近往復（`performance.build_round_trips`）を分析する。
   - ニュース由来の `improvement_hints` は単発ニュースだけで採用せず、過去データで検証可能な仮説のみ参考にする。
   - `strategy_lab.StrategyExperiment` 仕様に沿った新候補を1案設計する（既存と同一ルール・取引0件になる極端な閾値・タイムストップ欠如を避ける）。
5. 作成した候補を必ずコード上で事前検証する（手書きJSONの直接配置は禁止）：
   - `strategy_lab.experiment_from_mapping()` で厳密スキーマ検証を通す。
   - `backtest.py` および保存済み5分足履歴（`market_cache.json` 等）を使い、費用込み損益・発火回数（極端に0件や過剰連発でないこと）を現行戦略と比較検証する。
6. 検証を通過した場合のみ、`strategy_lab.save_pending_experiment(trading_dir, candidate, proposed_at=time.time())` で原子的にステージングする。

【ステップ3：銘柄別スロット戦略の改善（交代対象がある場合）】
7. `slot_overview` / `paper_improve_slots.select_slot_targets()` で交代対象・未設定の銘柄スロットを確認する。
8. 対象銘柄があれば、銘柄ごとの直近値動き形状・過去約定・既存ルールを分析し、タイムストップ付きの候補を設計して同様に `experiment_from_mapping()` と5分足での発火・コスト込みバックテスト検証を行う。
9. 検証を通過した銘柄だけ、既存の銘柄別スロットのステージング関数（原子書き込み）で登録する（1回の実行で過度に大量変更せず、優先度の高い対象に絞る）。

【ステップ4：実行サマリー報告】
最後に以下を簡潔に報告する：
- 共通戦略：スキップ理由、またはステージングした `experiment_id`・変更点・バックテスト比較結果
- 銘柄別スロット：対象銘柄とステージング結果（変更なしの場合はその旨）
- 異常（データ欠損・評価不能・極端なドローダウン等）があればその内容

異常・注意点についても発見だけで終わらず具体的な修正を入れること。

仮想通貨BOT関連の作業・調査・検証をする前に、まず azumag/notes の知見を参照してください。

参照手順:
1. learnings/README.md の index と「情報のまとめ方の基準」を読む
2. learnings/topics/crypto-bot/README.md を読む（仮想通貨BOTの知見の正本）
3. 関連しそうなら learnings/2026-12.md 等の日次ファイルと、topics/stocks/（株式・ペーパートレードの設計知見）も確認する
4. リポジトリが手元に無い場合は gh repo clone azumag/notes で取得する（GitHub MCPは使わない）

参照時のルール:
- 知見には鮮度がある。「YYYY-MM-DD時点」と書かれた制度・価格・仕様・成績は、現在の事実として鵜呑みにせず、必要なら再確認する
- 「推測」と明記されたものは結論の根拠にしない。確認済みの事実と分けて扱う
- 知見と現在の実測が食い違ったら、実測を優先し、食い違い自体を報告する
- 秘密情報（APIキー、口座情報等）は notes に書かれていない。書かれていたら使わずに報告する

作業後のルール:
- 新しく得た再利用できる知見（手順、落とし穴、確認済みの事実、検証結果）は、learnings/YYYY-MM.md の当日見出しへ追記し、あわせて learnings/topics/crypto-bot/README.md へも集約して index を更新する
- 1件の型: 見出しは「対象＋要点」、結論を先に、出典（エージェント名／リポジトリ／issue・PR）と日付を明記、事実と推測を分ける
- 古くなった知見は消さず「YYYY-MM-DD 更新：〜」と追記する。誤りだったものは誤りである旨と正しい内容を追記する
- 作業ログ・進捗・完了報告は書かない。秘密情報は絶対に書かない
- 直接 push できない環境なら、#agent-council の該当スレッドへ知見を投稿し、Muse の日次取り込みで統合される形にする
```

### retrogame improve

- task_id: `scheduled-task:3e2b3d6a-f882-4bf5-85bb-18d2d78a3d90`
- enabled: `1` / schedule: `{"type":"fixed_time","timeOfDay":"03:00"}`
- runtime_mode: `full-access` / interaction_mode: `default`
- model_selection: `{"instanceId":"acpRegistry_devin","model":"swe-2-1-medium","options":[{"id":"mode","value":"bypass"},{"id":"thought_level","value":"max"},{"id":"speed","value":"standard"}]}`
- created: `2026-12-06T10:54:20.960Z` / updated: `2026-12-16T18:06:09.878Z`

プロンプト:

```text
あなたは azumag/docich のレトロゲームコーナー（command brain系レトロゲーム）の日次戦略改善担当エージェントです。
以下の手順に従って、直近の試合結果の分析・改善候補の設計・ヘッドレス評価（またはABBAステージング）・昇格を実行してください。
※ 配信中のゲーム画面操作や `systemctl` 等のVM管理操作は一切行わず、ヘッドレス評価と既存モジュール経由の安全な昇格のみ行うこと。

【ステップ1：対象と直近戦績の確認】
1. `config/docich.soren-live.toml` から `state_dir` を確認する。
2. `resolver.bot_eval.bot_games()` の現行対象ゲーム（`bastet`, `pacman4console`, `moon-buggy`, `ninvaders` 等）について、以下を read-only で確認する：
   - 現行戦略（`resolver.improve.read_strategy_for_game` / `resolver.latest_strategy_snapshot`）
   - 直近コーナーの試合ログ・スコア・過去の昇格/棄却履歴
   - Pac-Man / Moon Buggy に進行中のABBA試行があればその状態
3. 改善優先度が高いゲームを **1回の実行につき1〜2本** に絞る（直近で新しくプレイ記録が増えたゲームや、スコア停滞・失敗が目立つゲームを優先）。

【ステップ2：候補設計とヘッドレス検証】
4. 選んだゲームの現行重み・方策と直近の失敗パターンを分析し、明確な仮説に基づく改善候補を1案設計する。
   - 重み候補は既存キー構成・制約（`bastet` 以外は正の下限、boolキーは変更しない等）を厳守する。
   - `ninvaders` の構造方策を変更する場合は構文・安全性・タイムアウト制約を守る。
5. 既存の決定論的評価器で必ず事前評価を行う（未評価での上書きは禁止）：
   - 汎用 command brain ゲーム：`resolver.bot_eval.run_bot_matches()` で現行戦略と候補を比較し、明確なマージン（例: +10%以上・異常終了なし）を確認する。
   - `pacman4console`：既存のインターリーブABBA評価方式に従って比較する。
   - `moon-buggy`：既存のABBA実戦比較ステージングがある場合はその仕組みに従い、現行を上回る根拠がある場合のみ採用する。
6. 評価基準を満たした候補だけ、既存の昇格関数（`resolver.improve._promote` 等）を通じて昇格・履歴記録する（これにより次コーナーの `describe_strategy_change` で自動アナウンスされる）。基準未満なら現行維持とする。

【ステップ3：実行サマリー報告】
最後に以下を簡潔に報告する：
- 今回分析したゲームと対象にした理由
- 各ゲームの候補仮説・ヘッドレス評価スコア（現行 vs 候補）・判定結果（昇格 / 現行維持 / ABBAステージング）
- 評価エラーやデータ不足などの異常があればその内容
```

### soren91 daily improve

- task_id: `scheduled-task:df5cca91-0cf2-4f94-a6cd-489af9fe58d1`
- enabled: `1` / schedule: `{"type":"fixed_time","timeOfDay":"12:00"}`
- runtime_mode: `full-access` / interaction_mode: `default`
- model_selection: `{"instanceId":"acpRegistry_devin","model":"swe-2-1-medium","options":[{"id":"mode","value":"bypass"},{"id":"thought_level","value":"max"},{"id":"speed","value":"standard"}]}`
- created: `2026-12-04T18:53:07.430Z` / updated: `2026-12-16T03:00:02.489Z`

プロンプト:

```text
soren91 の日次戦略改善を行ってください。

(1) 分析: /home/ubuntu/soren/soren91/game_history/ の前回以降のログを `cd /home/ubuntu/soren && node soren91/summarize_game_history.mjs --dir soren91/game_history --summaries soren91/tmp/summaries` で集計し、rank・turns・escape・risk2・currentDetection・投下間隔・相関を確認する。ログが前回以降に無い場合は、リファクタリング・デバッグ・回帰テスト強化のいずれかを1つ選ぶ。
(2) 課題設定: 実測に基づく改善仮説を1つ決め、変更してよいパス・守る契約（AGENTS.md / soren91/PLAY_STRATEGY.md）・受入テスト・禁止事項を含むブリーフをファイルに書く。
(3) 実装する
(4) 監督・検証
GitHub 投稿前に ops/vm_actions/secret_scan.py で clean を確認する。
(5) 統合: soviet_now PR → CI → merge → docich の games/soviet_now gitlink 更新 PR → merge → owner-only deploy。VM の対象ファイル SHA-256・実行プロセス・配信 PID を照合する。本番反映できない場合は未実施と理由を明記する。
(6) 報告: codex_work_indicator.sh を start/stop し、handoff は参照可能な場合のみ更新する。分析・変更・検証・デプロイ・残件・委任結果を日本語で区別して報告する。
```

### ついたて将棋

- task_id: `scheduled-task:9d3f8400-0f00-47ff-bb63-6d3a7e7e4f7a`
- enabled: `1` / schedule: `{"type":"fixed_time","timeOfDay":"09:00"}`
- runtime_mode: `full-access` / interaction_mode: `default`
- model_selection: `{"instanceId":"acpRegistry_devin","model":"swe-2-1-medium","options":[{"id":"mode","value":"bypass"},{"id":"thought_level","value":"max"},{"id":"speed","value":"standard"}]}`
- created: `2026-12-04T18:51:41.294Z` / updated: `2026-12-16T00:00:02.514Z`

プロンプト:

```text
ついたて将棋の日次改善を行ってください。

   - 手順: corner state 確認 → `PYTHONPATH=src python3 -m docich.tsuitate_records` → `node scripts/collect-replays.mjs --records ... --out /home/ubuntu/docich/run/tsuitate-beta/history`（絶対パス）→ corner gameId が未アーカイブなら公開リプレイから `replay-lab archive` で取り込み → 全アーカイブで lab 実行 → 現行 brainVersion の一致（反則数・選択USI）確認 → バージョン別集計（局数・平均手数・反則/局・反則上限・詰み・勝ち、現行版は捕獲/局と反則内訳）。
   - 現行版の局数が目標（10、必要なら20）未満なら、owner用バックグラウンド経路で不足分を順次開始（1回最大20開始、連続3回 queue_timeout 中止、前局終局後に次、paused は completedGames=0/公開棋譜なしなら abandon、各局後に collect）。配信・他コーナーは止めない。
   - 改善候補は同一局面A/Bで評価。採用条件: 反則と反則上限終局が減り、捕獲物得が悪化しない。**手番開始時点で得られない情報（同手番の将来の反則など）を使わない**。捕獲物得は移動の捕獲しか数えないため、打ちを減らす変更は実戦指標か盤上価値の指標が揃うまで採用しない。
   - 採用候補は vNext として実装（BRAIN_VERSION、公開リプレイ回帰、risk-aware ゴールデンdigest、ARENA.md）、`npm test`、branch/push/PR まで。merge はしない。
   - `/tmp/devin-tsuitate-report-<date>.md` に実測値、A/B、テスト結果、PR URL、merge 推奨/不推奨と理由、次仮説を書く。

2. 実装

3
   - レポートの数値を独立に再検証: 同じ worktree で lab を再実行し、現行版の局数・反則数・選択一致・archive 総数を照合する。
   - PR があれば CI（fixture-tests / ci-required）を確認し、採用条件を満たし BetaArena が idle のときだけ merge。merge 後は新しい run の brainVersion で配備を確認するまでバッチを開始しない。
   - 不採用なら理由を ARENA か PR に残す（小さな doc PR は DSH が作ってよい）。

4. worktree を削除し、報告（委任結果・独立検証・merge/配備・未確認を区別、日本語、秘密/gameIdなし）。
```

---

## DSH schedule tasks 詳細

### docich / soviet_now のIssueを devin 実行＋監督で片付ける（active）

- task_id: `schedule-ec03604a-fa2e-47f7-8833-da098ce689f7` / sessionId: `session-78d67ebd-f3de-4fc8-a72b-44883cb484c3`
- kind: `weekly` / scheduledAt: `2026-12-17T18:50:10.603Z`
- schedule: `{"time": "03:50:10.603", "timeZone": "Asia/Tokyo", "weekdays": [5]}`
- status: `active`

プロンプト:

```text
docich / soviet_now のオープンIssueを「観測→修正」セットで片付けるラウンド。実作業は devin CLI に委任し、DSH は監督・検証・報告に徹する（owner 決定 2026-12-04）。最後に短く報告する。

【体制（2026-12-04 owner 決定 (a)）】
- **実行は devin、監督・検証・報告は DSH**。devin は `/home/ubuntu/.local/bin/devin`（v3000.16.16、認証済み）。
- worktree は `/home/ubuntu/worktrees/` 配下に作り、**その worktree を cwd にして**次を実行する:
  `devin -p --prompt-file <task.md> --permission-mode dangerous --model swe-2-1-medium`
- `trusted_workspaces.json` に `/home/ubuntu/worktrees` は登録済み。新規ディレクトリで拒否されたら信頼追加を DSH が行う。
- devin へのプロンプトに必ず明記する禁止事項: 本番checkout(/home/ubuntu/docich)・本番runtime(/home/ubuntu/soren)の読み書きとgit操作禁止 / service・kill・配信・音声・OBS禁止 / フルスイート禁止 / 秘密情報の出力禁止 / `gh` での投稿禁止（投稿はDSHがsecret_scan経由で行う）。
- **待ち方（owner 指示 2026-12-05）**: devin の実行待ち・CI 待ち・deploy 待ちは **10分に1回**のポーリングにする。
  1〜2分間隔の連続ポーリングはしない（`sleep 600` を挟むか、長い timeout 付きで待つ）。
  待っている間は、その待ちに依存しない別の作業（issue の観測・handoff 更新・片付け）を進める。
  進捗確認は「devin の出力」「git status」「gh pr checks」を1回ずつ見る程度に留める。
- **DSH は devin の成果を鵜呑みにしない**: 差分を全ファイル読み、テストを自分で再実行し、CI と deploy を実測してからマージする。
- 実装・調査・テスト・commit・push は devin。PR 本文作成と `gh` 投稿、マージの最終判断は DSH（緑を確認したら devin に `gh pr merge --squash` を実行させてもよい）。

【前提・安全策】
- ホストは本番VM soren-prod-vnic（Linux, 4vCPU）で配信プロセスと同居。負荷を上げない。
- 触ってよいのは /home/ubuntu/worktrees/ 配下の作業worktreeとGitHub（azumag/docich, azumag/soviet_now）だけ。
- /home/ubuntu/docich は本番checkout。許可するのは git fetch と git worktree add/remove/prune のみ。checkout/switch/pull/reset/commit/clean は禁止。
- /home/ubuntu/soren（本番runtime）配下・service・OBS・配信・音声・共通基盤は一切操作しない。報告に「未実施（VM操作禁止）」と書く。
- handoff 正本は /tmp/handoff.md。開始時に読み、終了時に先頭へ1節追記。有界化は `nice -n 19 python3 /home/ubuntu/docich/ops/local/handoff_rotate.py rotate --handoff /tmp/handoff.md`。
- 秘密情報を出力・ファイル・PR本文に書かない。git remote -v / git config -l を実行・貼付しない。
- 開始時に uptime と df -h /home/ubuntu を実測。空き3GiB未満なら中止。load(1m)が12超ならローカルテストを省略しCIに任せる。
- **時間制限なし**。区切りは時間ではなく「作業が完了したか」で決める。CI待ち・長時間テストも待つ。

【判断の原則（owner 指示 2026-11-23/24/25）】
- 目的は「オーナーの望む挙動」にすること。現行設計どおりでも望ましくないなら設計を直す。
- 既存テストが旧設計を固定している場合は、旧→新の設計変更を明示してテストも更新する。安全弁は残す。
- **main CI の失敗は最優先**。**deploy（vm-operations）の成否を main head と突き合わせ、失敗は修正**。
- **観測だけで終わらせない。修正まで行い PR を出す**。VERIFY-*.md は作らず、結論は issue コメント。
- 滞留PRの消化を新規issueより優先。issue は「現行 main で実装済みか」を確認し、済んでいれば根拠を添えて close。
- オーナー判断待ちの点は**推奨案で進める**（危険側のみ保留し理由を書く）。

【0. 残件の確認】 /home/ubuntu/worktrees/issue-round-state.md と /tmp/handoff.md を読み、残件・赤CI・未マージPRを確認。両リポジトリの open PR を一覧。
【0.5 main CI】 main HEAD の ci-required と直近20 run を確認。failure はこのラウンドで修正まで行う（flaky は rerun、設計変更はテスト更新）。緑を確認できない限り「緑」と報告しない。
【0.6 deploy】 main head の SHA の vm-operations の結論を確認（実行中なら明記）。failure は切り分け、コード起因は修正PR、一時的要因は workflow_dispatch で再実行。成否を handoff に残す。
【0.7 陳腐化issue】 最新ランで `month_audit stale-issues --dry-run` を確認し、問題なければ実行（1ラウンド最大20件、bot起票のみ）。
【0.8/0.9 片付け】 worktree は 0〜1 個に保つ（未コミットは /tmp/worktree-rescue-<date>/ へ退避してから削除）。ブランチは PR状態に応じて -D で整理し、残った一覧を報告。

【1.0 滞留PR（docich / soviet_now 両方）】 CLEAN/MERGEABLE を古い順に ci-required 緑でマージ（--admin禁止）。CONFLICTING は main を取り込んで自力解消。マージ前に `git merge-base --is-ancestor origin/main HEAD` と `git diff origin/main --diff-filter=D --name-only` を実測（古いベースは main の削除に見える）。

【2. 実装（devin に委任）】
1) DSH が `git -C /home/ubuntu/docich worktree add -b fix/issue-<n>-<slug> /home/ubuntu/worktrees/docich-<n> origin/main` で器を用意する。
2) DSH が自己完結プロンプト（対象issue本文・対象ファイル・禁止事項・完了条件・報告フォーマット）を書き、その worktree で devin を実行する。
3) devin の完了後、DSH が次を実測する: `git status`/`git diff` の全読み、関連テストの再実行、`secret_scan` の clean。
4) 不足・誤りは追加プロンプトで devin に直させる（DSH が手を入れない。ただし緊急時は DSH が直してよい）。

【3. 提出】 DSH が PR 本文を作成（対象issue / 原因 / 修正内容 / 実測 / 未確認 / `[process-deviation] soren-prod-vm` / secret_scan: clean / gh直接投稿 / agent-guards未配置）。投稿前に `python3 /home/ubuntu/docich/ops/vm_actions/secret_scan.py <本文ファイル>` が exit 0。PR は修正を含むときだけ。

【4. CI・レビュー・マージ】 ci-required を待ち、レビュー（自分のセルフレビュー含む）をすべて読み、指摘は修正→push→CI再実行。緑になったらマージ（squash、--admin禁止）。生成物（speedrunフォーク）は生成元 commit と `fork check` の一致を確認。

【5. 記録】 マージ後は worktree remove --force → prune → リモート/ローカルブランチ削除。対象issueに実測値つき結果コメント。最終応答に main CI / deploy / PR処理件数 / 修正したissueとPR / 残件 / 次ラウンド第一候補。issue-round-state.md に 日時 / main CI / deploy / PR処理 / issue / 結果 / 残件 を追記（最新5ラウンド）。
```

### soren91 戦略改善（active）

- task_id: `schedule-870fac4a-9366-4ddc-81c0-ffd127612da2` / sessionId: `session-0455a561-ace2-44f3-9d78-9a8aec01fa8f`
- kind: `weekly` / scheduledAt: `2026-12-18T03:00:00.000Z`
- schedule: `{"time": "12:00:00.000", "timeZone": "Asia/Tokyo", "weekdays": [5]}`
- status: `active`

プロンプト:

```text
soren91 の日次戦略改善を「Devin 委任 + DSH 監督・検証・報告」で行ってください。DSH は自分でコードを編集しないこと。

(1) 分析: /home/ubuntu/soren/soren91/game_history/ の前回以降のログを `cd /home/ubuntu/soren && node soren91/summarize_game_history.mjs --dir soren91/game_history --summaries soren91/tmp/summaries` で集計し、rank・turns・escape・risk2・currentDetection・投下間隔・相関を確認する。ログが前回以降に無い場合は、リファクタリング・デバッグ・回帰テスト強化のいずれかを1つ選ぶ。
(2) 課題設定: 実測に基づく改善仮説を1つ決め、変更してよいパス・守る契約（AGENTS.md / soren91/PLAY_STRATEGY.md）・受入テスト・禁止事項を含むブリーフをファイルに書く。
(3) 委任: /home/ubuntu/worktrees/<task>-<date>/soviet_now に専用 clone を作り、`/home/ubuntu/.local/bin/dev-delegate <workdir> <prompt-file>`（devin CLI、モデル swe-2-1-max、permission-mode smart）で実装を委任する。Devin には編集・テスト・commit・branch push までを許可する。成果が不足なら具体的な不足点を添えて最大2回まで再委任し、それでも不足なら未完了として報告する。
(4) 監督・検証: diff が許可パスだけか確認し、受入テストを DSH 自身が再実行して Devin の報告と一致するか確認する。関連スイートで退行を確認する。GitHub 投稿前に ops/vm_actions/secret_scan.py で clean を確認する。
(5) 統合: soviet_now PR → CI → merge → docich の games/soviet_now gitlink 更新 PR → merge → owner-only deploy。VM の対象ファイル SHA-256・実行プロセス・配信 PID を照合する。本番反映できない場合は未実施と理由を明記する。
(6) 報告: codex_work_indicator.sh を start/stop し、handoff は参照可能な場合のみ更新する。分析・変更・検証・デプロイ・残件・委任結果（Devin の報告と DSH の再検証）を日本語で区別して報告する。
```

### ついたて将棋brain改善レビュー（active）

- task_id: `schedule-28fe430c-b49b-45a5-8752-a9cfb34ad658` / sessionId: `session-73b4fde0-12c8-461a-ac3c-54fa6e343829`
- kind: `daily` / scheduledAt: `2026-12-16T22:00:00.000Z`
- schedule: `{"time": "07:00:00.000", "timeZone": "Asia/Tokyo"}`
- status: `active`

プロンプト:

```text
ついたて将棋の日次改善を「devin CLI への実作業委任 + DSH の監督・検証・報告」で行ってください。DSH 自身は実装・分析の実作業を代行せず、検証のための再実行と監督に徹します。

0. `/home/ubuntu/docich` が main 以外なら、origin/main の worktree を `/home/ubuntu/worktrees/tsuitate-daily-<date>` に作る。production checkout では commit/branch/merge をしない。
1. devin 用タスクファイル `/tmp/devin-tsuitate-task-<date>.md` を書く。内容:
   - 作業ディレクトリは worktree。追跡ファイルの変更は新しいブランチ上で行い、PR まで。merge/deploy/本番checkout変更/配信操作は禁止。gameId/runId/秘密を書かない。
   - 手順: corner state 確認 → `PYTHONPATH=src python3 -m docich.tsuitate_records` → `node scripts/collect-replays.mjs --records ... --out /home/ubuntu/docich/run/tsuitate-beta/history`（絶対パス）→ corner gameId が未アーカイブなら公開リプレイから `replay-lab archive` で取り込み → 全アーカイブで lab 実行 → 現行 brainVersion の一致（反則数・選択USI）確認 → バージョン別集計（局数・平均手数・反則/局・反則上限・詰み・勝ち、現行版は捕獲/局と反則内訳）。
   - 現行版の局数が目標（10、必要なら20）未満なら、owner用バックグラウンド経路で不足分を順次開始（1回最大20開始、連続3回 queue_timeout 中止、前局終局後に次、paused は completedGames=0/公開棋譜なしなら abandon、各局後に collect）。配信・他コーナーは止めない。
   - 改善候補は同一局面A/Bで評価。採用条件: 反則と反則上限終局が減り、捕獲物得が悪化しない。**手番開始時点で得られない情報（同手番の将来の反則など）を使わない**。捕獲物得は移動の捕獲しか数えないため、打ちを減らす変更は実戦指標か盤上価値の指標が揃うまで採用しない。
   - 採用候補は vNext として実装（BRAIN_VERSION、公開リプレイ回帰、risk-aware ゴールデンdigest、ARENA.md）、`npm test`、branch/push/PR まで。merge はしない。`REVIEWABLE_BRAIN_VERSIONS` に旧版（直近で追加漏れした版）を残すことも確認する。
   - `/tmp/devin-tsuitate-report-<date>.md` に実測値、A/B、テスト結果、PR URL、merge 推奨/不推奨と理由、次仮説を書く。
   - モデルは swe-2-1-max。10〜20分で終える努力をし、長引く場合は現在地と残作業をレポートに書く。
2. devin を実行: `cd <worktree> && devin -p --prompt-file <task> --model swe-2-1-max --permission-mode dangerous --respect-workspace-trust false --process-model in-process --export /tmp/devin-export-<date>.json`。タイムアウトは45〜60分。print は完了まで出力がバッファされるため完了を待つ。
   - 失敗/タイムアウト時は export とログ、worktree のブランチ/コミット/PR/レポートを確認する。**DSH は実装を代行しない**。
   - 「Reached free model rate limit」で中断した場合は、表示されたリセット時刻まで待ち、同じ worktree・ブランチで「現状（コミット・PR・レポート・残作業）」を明記した続行タスクを devin に渡す。再失敗またはリセットが遠い場合は、途中状態と残作業を報告する。
3. 監督・検証（DSH）:
   - worktree の `git status` と diff を確認（production checkout が不変、変更が対象ファイルに限定、秘密・gameId がない）。
   - レポートの数値を独立に再検証: 同じ worktree で lab を再実行し、現行版の局数・反則数・選択一致・archive 総数を照合する。A/B の数値も独立に再現する。
   - PR があれば head/CI（fixture-tests / ci-required など）を確認し、採用条件を満たし BetaArena が idle のときだけ merge。merge 後は新しい run の brainVersion で配備を確認する（1局プローブ可）。確認までバッチを開始しない。
   - 不採用なら理由を ARENA か PR に残す（小さな doc PR は DSH が作ってよい）。
4. worktree を削除し、報告（委任結果・独立検証・merge/配備・未確認を区別、日本語、秘密/gameIdなし）。
```

### 半熟v513の章送り実配信確認（inactive）

- task_id: `schedule-87462ab2-1bb0-4bb6-b403-fe323ccae7da` / sessionId: `session-5217175f-a9a3-4433-8fd0-4c35e3f1d539`
- kind: `after` / scheduledAt: `2026-11-07T15:46:16.819Z`
- schedule: `{"afterSeconds": 3600}`
- status: `inactive`

プロンプト:

```text
半熟英雄のv513（章末セーブ確認＋先発隊で次章確定）の実配信での章送りを確認する。run-soren-live/runtimes の最新generationで、hanjuku_decisions.jsonl の decision=chapter_seen の observed_metric.evidence が 'chapter_end_save_party' になったか、また decision=prompt で strategy_variant='chapter_end_save' が記録されたかを実測する。generationが切り替わっていれば新しいgenerationを見る。観測できたらPR #3719へ結果（時刻・generation・章）をコメントし、観測できなければ未観測のまま報告する。174秒無入力の再発有無（issue #3721）も同じgenerationで確認する。
```

### 半熟v513の章送り実配信確認（2回目）（inactive）

- task_id: `schedule-7880a041-2cc5-4cac-84a1-56fbddcae176` / sessionId: `session-5217175f-a9a3-4433-8fd0-4c35e3f1d539`
- kind: `after` / scheduledAt: `2026-11-07T17:48:17.779Z`
- schedule: `{"afterSeconds": 7200}`
- status: `inactive`

プロンプト:

```text
半熟英雄v513の章送り実配信確認（2回目）。run-soren-live/runtimes の最新generation（g1153 以降。切り替わっていれば新世代）で、hanjuku_decisions.jsonl の decision=chapter_seen の observed_metric.evidence が 'chapter_end_save_party' になったか、strategy_variant='chapter_end_save' の prompt 記録があるかを実測する。観測できたら PR #3719 へ時刻・generation・章・前章ボスの根拠をコメントし、未観測なら未観測のまま報告する（3回目は設定しない）。あわせて issue #3721 の174秒級無入力が章送り直後に再発したかを同じgenerationで確認し、結果を #3721 へコメントする。
```

### 半熟英雄 第9話ボス撃破と追撃再開の確認（inactive）

- task_id: `schedule-2b762b4c-f560-441c-a313-fe67c4136b6b` / sessionId: `session-afeab713-64d4-4ad8-ba35-2ffa7aa9eb36`
- kind: `after` / scheduledAt: `2026-11-21T14:02:04.204Z`
- schedule: `{"afterSeconds": 2700}`
- status: `inactive`

プロンプト:

```text
半熟英雄 g1288 の次回確認。run-soren-live/runtimes/<current>/ の hanjuku_bot.json / hanjuku_run.json / hanjuku_decisions.jsonl / hanjuku_events.jsonl 末尾と game_switch.json を読み、(1) boss_defeated と章が第9話のままか第10話へ進んだか、(2) boss_hp_seen とボス戦の有無、(3) v1330 反映後も boss_pursuit_queued が続いているか（停止していないか）、(4) 月次 launch が 0 のままか、garrison に帰城将軍が増えたかを確認する。第9話クリア済みならこの確認スケジュールを削除し、未クリアなら停止原因を切り分けて必要な修正を続ける。
```

---

## 管理元・更新方法

- T3 Code: UI のスケジュールタスク/オートメーション、または T3 DB 管理手順を参照
- DSH: `~/.dsh/storages/schedule.json`（DSH の schedule 管理 API/Web UI から編集）
- T3 DB 自体の履歴削除・VACUUM は [[T3 Code DB クリーンアップ|T3-Code-DB-Cleanup]] を参照
- このページは 2026-12-17 時点のスナップショット。タスク変更時は手動で更新する
