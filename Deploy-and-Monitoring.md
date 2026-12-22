# 反映と監視

本番への反映は、branch → PR → CI → protected main → `VM operations` workflow →
owner-only VM gateway → 本番VM の順で行う。production VM 上の tracked file を直接編集したり、
ad-hoc な `git pull` / `reset` / 手動コピーで更新したりしない。
正本は `AGENTS.md` §9〜§11、`ops/vm_actions/README.md`、`.github/workflows/`、
`docs/operations/runtime-diagnostics.md` である。

## PRからmainまでの流れ

1. 作業ブランチで変更し、PRを作る。PRには `origin/main` を取り込んでからCIを回す。
2. `CI` workflow の必須チェック `ci-required` が通るまでマージしない。
   `ci-required` は `test-scope` / `python-syntax` / `full-suite` / `workflow-lint` の結果を見る。
   `test-scope` は変更範囲に応じてテスト対象を決め、ドキュメントだけの変更ではテストを走らせない。
   `full-suite` はテストを12シャードに分けて実行する。
3. mainへマージすると、`VM operations` workflow の push deploy が動く。
   owner（`azumag`）の push と、ownerのDevin GitHub Appがマージしたcommitが自動deployの対象で、
   手動 `workflow_dispatch` はowner-onlyである。owner以外・protected main以外は拒否される。
4. deployはGit bundleでproduction checkout（`/home/ubuntu/docich`）を検証済みSHAへ進め、
   gatewayが投影先へ反映する。production checkout上ではGit操作をしない。VM上の開発・検証は
   `/home/ubuntu/worktrees/` 配下のworktreeで行う。
5. mainのCIはPRごとの実行に加え、毎晩のfull-suite、`post-merge-ci-monitor`、
   `merged-pr-daily-audit`、`ci-nightly-watchdog` で補完される。

## submoduleの投影

- docichの `games/soviet_now` と `games/hanjuku-sfc-speedrun` はgit submoduleで、
  本番で使う版はdocichのgitlinkが固定する。soviet_nowのmainを更新しただけでは本番は変わらない。
- deploy時、gatewayはallowlist済みsubmoduleを親gitlinkのcommitへ同期し、
  旧gitlink→新gitlinkで差分になったtracked fileだけを `/home/ubuntu/soren` へ原子的に投影する。
  無関係なruntime fileや、source側で変更されていないファイルには触れない。
- live側のファイルが既知の旧内容と一致しない場合は `projection drift` として fail-closed で拒否し、
  第三状態を上書きしない。reviewed commitがsquash mergeで履歴から落ちた場合だけ、
  `ops/vm_actions/reviewed_lineage_attestations.json` に登録済みのold/new pairとblobの
  bytes+mode一致を条件に採用する。
- **A/B中の部分投影は撤廃済み**（2026-12-20 オーナー決定）。以前はA/B実験中にゲーム本体・戦略・
  評価系の投影を保留して非依存パスだけを部分投影していたが、現在はA/Bの有無にかかわらず
  gitlink差分の全範囲を投影する。実験世代の分離はsoviet_now側の `strategy/ab_integrity.sh` が行う。
  部分投影時代の `projection_base` / `projection_deferred` / `projection_advanced` が残るVMも、
  最初の成功deployでキーが消えて収束する。stateは手で編集しない。
- gatewayの契約版は2に上がっており、旧version-1 gatewayはdeployをserveしない。
  gateway本体の更新はmainへのmergeだけでは反映されず、管理者経路の
  `ops/vm_actions/install_vm_gateway.sh` による再導入が必要である。
- `ops/runtime_context/ops_brief_source.md` から `ops_brief.json` を生成する経路は親側にあり、
  gatewayが同一deploy transaction内でruntimeの `prompts/ops_brief.md` を生成・検証する。
  gitlink更新とは独立している（`docs/operations/ops-brief.md`）。

## 手動operationの代表例

`gh workflow run "VM operations" --repo azumag/docich --ref main -f operation=<op> ...` で実行する。
production向けの変更操作は `-f target=production -f confirm=production` が必要で、
stdout/stderrはVMのprivate logに留まり、Actionsには終了コードや固定fieldだけが返る。

| operation | 用途 |
|---|---|
| `status` / `diagnostics` | 読み取り専用の状態確認・sanitized診断（diagnosticsはconfirm不要） |
| `deploy` | branch/commitをpreviewまたはproductionへ反映（productionはmain限定） |
| `bootstrap` / `rebaseline` | 初回baseline登録 / tracked-clean時のbaseline再採用 |
| `restart_webui` | `docich-webui.service`だけを再起動し、配信HTMLが配備版と一致するまで確認 |
| `restart_chat_kick_workers` | `chat_worker` / `kick_worker`だけを入れ替え（pause中は触らない） |
| `configure_jev` / `disable_jev` | Jevコメント分類器の有効化・無効化（chat workerのみ再起動） |
| `probe_image_model` / `configure_comment_screen` / `disable_comment_screen` | コメント画面参照の画像モデル確認・有効化・停止 |
| `market_paper` | stocks/fxペーパーworkerのinstall/enable/disable/restart（configは変更しない） |
| `paper_ai_canary` / `paper_ai_enable` / `paper_ai_disable` | PAPER AI capabilityのcanary・有効化・停止 |
| `reclaim` | 固定allowlistのstorage回収（既定dry-run、`apply=true`で適用） |
| `recover_soren_game` / `recover_soren_round` / `recover_bgm_mute` / `recover_hanjuku_projection` / `release_soren_loop_pause` / `recover_soren_yield` | 各対象の限定復旧 |
| `restart_hanjuku_agent` / `restart_soren_bridge` / `browser_profile_reclaim` | 対象プロセス・profileの限定操作 |

- `exec` はproductionでは任意コマンドのstdoutをActionsへ返さない。通常の診断は
  `diagnostics` を使う。復旧は原因調査より復旧を優先し、正規のstop/recover/operator経路を使う。
- 詳細な一覧と各operationの固定終了コードは `ops/vm_actions/README.md` を参照する。

## タイマー一覧

本番VMで動作中のtimerと、その役割・周期である（2026-12-22 実測）。
正本は `scripts/systemd/*.timer`、`scripts/systemd/README.md`、各 `ops/vm_actions/ensure_*.sh`。

| timer | 役割 | 周期 |
|---|---|---|
| `docich-corner-rotation.timer` | 全コーナーの自動ローテーション判定（`corner-rotation tick`） | 起動30秒後、以後60秒ごと |
| `docich-retro-corner.timer` | 上記canonical timerの互換alias | 同上（別timerとしてenableしない） |
| `docich-game-switch-fifo.timer` | 期限切れdrainingの安全な復旧とFIFO先頭の再駆動 | 30秒ごと |
| `docich-host-metrics.timer` | ホスト指標（load/CPU/mem/PSI/disk/固定unit状態）をringへ追記 | 毎分00秒 |
| `docich-twitch-oauth-refresh.timer` | Twitch配信者トークンのrefreshと `.env` 更新 | 起動1分後、以後15分ごと |
| `docich-kick-oauth-refresh.timer` | Kick配信者トークンのrefreshと `.env` 更新 | 起動1分後、以後15分ごと |
| `docich-stream-raid.timer` | 貼り直し10〜2分前のTwitchレイド判定（機能自体は既定無効） | 毎分 |
| `docich-agent-state-retention.timer` | T3/Devin agent stateと `/tmp` artifactのbounded回収 | 1時間ごと |
| `docich-opencode-retention.timer` | OpenCode履歴DBのbounded retention | 1時間ごと |
| `docich-ohlcv-daily.timer` | 暗号資産バックテスト用の公開5分足OHLCV取得 | 毎日09:15 JST |
| `docich-paper-corner.timer` | PAPER専用の互換入口（`paper-corner tick`） | 毎分 |
| `docich-paper-corner-watchdog.timer` | PAPERコーナーの期限監視 | 起動30秒後、以後30秒ごと |
| `docich-market-corner@fx.timer` / `@stocks.timer` | 株式・FXペーパー番組の時間窓判定 | 毎分 |
| `docich-market-improve@fx.timer` / `@stocks.timer` | 保留中の株式・FXペーパー改善ジョブ処理 | 5分ごと |
| `docich-shared-overlay-memory-guard.timer` | 共有オーバーレイのcgroupメモリが4GiB以上ならreload（cooldown6時間） | 有効化15分後、以後10分ごと |
| `docich-soren-deadline-audit.timer` | Soren deadline monitor JSONLの誤配置を監査filerへ渡す | 5分ごと |

- `news-paper-worker`、`docich-soren91-corner.timer`、`docich-nethack-corner.timer` は本番に無い。
  Meriken（ソ連ゲーム91）とNetHackは共通ローテーションから起動される。
- timerの有効化・配置は正規deploy hook（`ensure_*_timer.sh` など）が行う。
  手動でunitを追加・enableする場合は `scripts/systemd/README.md` の手順に従い、
  canonical timerとlegacy timerを二重enableしない。

## 診断・健全性監視・保守

- **read-only diagnostics**: `VM operations` の `operation=diagnostics -f target=production -f ref=main`。
  owner-onlyのgatewayがproduction HEADとtracked-cleanを検証し、固定collectorを60秒timeoutで実行する。
  出力はgatewayが型・サイズ・secret-like keyを再検証し、stdout 64KiB・JSON 64KiB（collector側の上限は56KiB）・文字列500字・
  list 100件・深さ8に収める。worker、queue、AI、改善、コーナー、stream、comment_screen、
  market_paper、audio_priority、host_metrics、storage breakdownなどを固定fieldで返す。
  任意コマンドの実行結果を返す経路ではない。
- **diagnosticsの取得**: `python3 ops/vm_actions/resolve_canonical_diagnostics_run.py` が
  成功した最新のread-only diagnostics runを解決する。run IDを文書に固定しない。
- **コーナー監視**: `VM corner health monitor`（`.github/workflows/vm-corner-monitor.yml`）が
  10分ごとにdiagnosticsを読み、コーナー不正終了・ローテーション異常・latch・timer停止などを
  固定タイトルのIssueにする。解消時は自動closeする。判定は `ops/vm_actions/corner_health.py`、
  詳細は `docs/operations/corner-health-monitor.md`。これは復旧経路ではない。
- **storage・runtime監視**: `VM storage monitor` が1時間に2回（:17 / :47）稼働し、
  容量・tracked drift・baseline・runtime healthのIssueを管理する。監視自体の沈黙は
  `VM monitor silence alert`（毎時:29）が、main push deployの停止は
  `VM deploy blocker alert`（:09 / :39）が検知する。CIの夜間監視は
  `ci-nightly-watchdog`、merge後のCI確認は `post-merge-ci-monitor`、
  日次のmerge監査は `merged-pr-daily-audit`（05:16 JST）が担う。
- **ゲストOS無応答**: SSH gatewayもWebUIも応答しない場合はdiagnosticsも使えない。
  `docs/operations/vm-guest-unresponsive-recovery.md` の帯域外通常再起動（オーナー承認必須）を使う。
- **ストレージ回収**: `reclaim` は既定dry-runで、`apply=true` のときだけ固定allowlistを削除する。
  `voicevox_archive` と `aivis_engine` はopt-in。実行手順と安全条件は
  `docs/operations/vm-storage-reclaim-runbook.md`。
- **ログと状態**: 正規の観測はdiagnosticsとjournald（`journalctl --user -u <unit>`）を使う。
  ログに秘密情報・本文・生の例外を貼らない。VMの状態ファイルを手で編集して復旧したことにしない。
- **障害対応の順序**: 配信停止・画面凍結・コーナー異常では原因究明より先に正規手順で復旧する。
  恒久対応はfollow-up Issueに分離する。

## 関連ページ

- [[日常運用|Operations]] — コーナー・配信・WebUIの日常操作
- [[配信基盤|Streaming]] — エンコーダ・RTMPリレー・OAuth更新
- [[番組コーナーと自動ローテーション|Corners]] — ローテーションと失敗時のlatch
- [[WebUI]] — 画面操作と再起動
- [[AIモデルの使い分け|AI-Models]] — モデルチェーン設定の反映
