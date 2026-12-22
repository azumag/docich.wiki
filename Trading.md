# 模擬売買と実売買

docichの取引機能は、暗号資産のPAPER（模擬売買）とLIVE（実売買）、および株式・FXの
ペーパートレードに分かれる。ここでは仕組みと安全ゲートだけを扱い、残高・損益・成績の
実数値は書かない。投資助言でもない。

正本は `src/docich/trading/`、`config/docich.soren-live.toml` の `[trading]`、
`config/market-paper.toml`、`docs/operations/live-*.md`、
`docs/operations/market-paper-corners.md`、`docs/operations/free-strategy-paper-worker.md`。

## PAPER（暗号通貨の模擬売買）

- コーナー `paper`（表示名「暗号通貨」）は自動ローテーションに載る。画面は
  read-onlyのHTML/canvasダッシュボード（`paper-view`、loopback 8799）で、9枠の読み上げ
  （AI台本または決定論フォールバック）を行い、音声完了後に元のゲームへ戻る。
  `live_eligible = false` はカタログ検証で固定され、コーナー自体は注文を出さない。
  読み上げの9枠にはLIVE（本番の資金）の結果の枠もあり、総資金・投入額・総資産・
  損益・決済件数・直近の昇格などをLIVE台帳から読み取り専用で作って、PAPERと区別して伝える。
  注文・約定のIDは出さない。
- 常駐workerは `[trading].paper_worker_enabled = true` のとき `docich up` の `trading` window
  （または同等の起動）で動く。本番live profileは有効で、周期60秒、仮想資金は設定値
  `paper_capital_jpy`、通知・通知読み上げも有効。既定の `config/docich.toml` では無効である。
- 売買は宣言型の戦略実験として行い、台帳・評価・交代を `src/docich/trading/experiment_control.py`
  が同じlockで直列化する。共通スロットは20決済または48時間で交代条件を満たし、
  銘柄別の専用スロット（`trading/slots/<BASE>_<QUOTE>/`）は10決済または7日で判定する。
  専用スロットには、10決済以上・7日以上・実現損益がマイナスなら次の候補が無くても
  新規を止める `loss-stop` がある（2026-12-22 オーナー決定）。
- 戦略候補の生成・検証・ステージングは外部エージェントのオートメーションが行う。
  以前の定期改善timer・コーナー終了時トリガー・内蔵LLM自動実行CLIは廃止された。
  `paper_intake`（`docs/operations/paper-intake.md`）で外部候補を登録できる。
- **自由戦略**: `docich free-strategy-worker` はgVisor（runsc）コンテナ内で候補のPythonを
  実行する研究用worker。別プロセス・別DB（`free-strategies/lab.sqlite3`）・別healthで、
  `--enabled` が無ければ完全no-op、最短周期300秒、観測は最大2実験。候補生成は外部
  オートメーションが行い、`docich free-strategy register` で登録する。実注文・取引所private
  API・live昇格の設定は持たない（LIVEミラーはLIVE側の判定で採用する）。
  本番は `docich-free-strategy-worker.service` が動作中（2026-12-22 実測）。
- **PAPER→LIVEの昇格判定**: ルールv4（e-process E≥5、日ブロック5以上、`paper-cost-v3`以降の
  約定のみ）に、ルールv5（決済30件以上、ホールドアウト5ブロック以上で平均0.2%超、
  デフレート・シャープ比0.95以上）を重ねる。LIVEを同じ日で上回ること、1銘柄7日に1回まで、
  `trading-live/owner/promotion.disabled` が無いこと、安全停止中でないことが条件。
  適用はLIVEワーカーが起動直後と1時間ごとに行い、再起動なしで新方針へ切り替える。
  詳細は `docs/operations/live-promotion.md`。

## LIVE（実売買）

LIVEは暗号資産の現物をbitbankで売買する仕組みで、PAPERとは別の台帳・ディレクトリ
（`<state_dir>/trading-live/`）を使う。この wiki には残高・損益の実数値を書かない。
本番は `docich-live-worker.service` が動作中である（2026-12-22 実測）。発注可能かどうかは
起動時の `--spot-order-sender` と制御ファイルで決まり、既定の起動は読み取り専用である。

### 起動と制御

- 既定の常駐worker `python -m docich.trading.live_worker run --state-dir <abs>` は
  `sender=None` の**読み取り専用**であり、発注経路を持たない。実注文を出せるのは
  `--spot-order-sender` を明示した起動だけで、owner-onlyの鍵ファイル（0600、symlink不可、
  環境変数からは読まない）を使う。キーには出金権限を付けない。オプション付き起動の失敗は
  reader専用へフォールバックせず fail-closed になる。
- 売買の実行時スイッチは `trading-live/owner/live_control.json` の `state` と `mode`。
  `off` は買いも売りも止める（TTLの取消は止めない）。`on` + `shadow` は模擬執行だけで
  注文を送らない。`on` + `trade` だけが注文を許す。ファイルが無い・壊れている・
  権限が不正なら OFF として読む。OFFからONへの復帰に人の安全停止解除や再起動は要らない。
- WebUIのLIVEタブ、または `python -m docich.trading.live_owner --state-dir <state> control ...`
  で操作する。WebUIで `trade` に切り替えるときは `confirm="TRADE"` が必要で、
  サーバ側でも確認する。owner CLIの `--mode trade` は `--yes-trade` が無ければ拒否する。
- 台帳の書き込みは単一の writer lease が必要で、失うと `LEASE_LOST` で止まる。
  意図（intent）は送信前に保存し、送信結果が不明な注文は再送しない。

### 安全ゲート

- **安全停止（safety stop）**: コードが自動で止めるのは、未知の注文（`unknown_order`）、
  データ異常（`data_anomaly`）、手数料の欠落・矛盾（`fee_missing`）、書き込み権の喪失
  （`lease_lost`）。`balance_mismatch` と `enable_missing` は旧行の互換のために残る。
  止まっている間、新規の買いの送信だけを拒否し、売り（手じまい）は通す。照合と監視は続ける。
  解除は人だけが `trip clear`（二段確認・writer lease）で行う。
- **損失上限**: tradeモードのサイクルごとに口座全体の損益を判定し、上限到達で新規の買いを止める。
  日次上限はその日最初の判定時の資金の3%、ドローダウン上限は基準時点の資金の10%。
  売りは止めず、強制売却もしない。日次は翌日（JST）に自動解除、ドローダウンは状態ファイル
  `trading-live/loss_limit_state.json` を消して基準を取り直す。設定は
  `trading-live/owner/loss_limit.json`（各値 `(0, 0.5]`、不正なら買い停止）。
- **実行方式と費用チェック**: `trading-live/owner/execution.json` が無ければテイカー買い
  （指値45秒）＋費用チェック。`{"buy":"maker"}` でメイカー買い（指値600秒）、
  `{"buy":"taker","edge_filter":false}` で費用チェックなしの従来動作。費用チェックは
  往復費用が利確閾値の半分を超える買いを `edge_below_cost` で止め、利確条件が無い方針は
  費用40bps超を `cost_too_high` で止める。自由戦略のLIVEミラーには掛けない。
- **自由戦略のミラー**: 自由戦略ワーカーが書く `trading/free-strategies/live_weights.json`
  が新しく正しいときだけ、LIVEワーカーが1時間ごとの判定で自由戦略の方針を採用する。
  AIのコードはLIVEワーカーでは動かず、比率ファイルが無い・壊れている・古いときは
  買いもミラーの売りもせず、前の方針の建玉の売りだけを続ける。基準資金から−10%で
  新規の買いを止める（次の昇格で解除）。
- **昇格の停止**: `trading-live/owner/promotion.disabled` がある間はPAPERからの自動昇格を
  判定も適用もせず、新規の買いを止める安全装置が作動中も昇格しない。

### オーナー操作

- `python -m docich.trading.live_owner --state-dir <state> status`（読み取り専用）、
  `cashflow list|add`（入出金・調整。期首残高はワーカーが自動記録する）、
  `activate`（方針セットの記録）、`control`、`unknown list|show|resolve`（結果不明注文の
  証拠付き解決）、`trip list|clear`、`shadow summary` を使う。
- 隔離CLI `python -m docich.trading.live_probe` は、グローバル制御がOFFのまま1回だけ
  小さな現物買いを明示承認するための道具で、常駐workerや自動売買からimportされない。
  実行には事前previewの確認tokenとwriter leaseが必要で、送信結果が不明なら再送しない。
- WebUIのLIVEタブ「初期方針のセットアップ」は、PAPERの評価履歴からオーナー承認済みの
  初期方針を `owner_initial` として台帳へ記録する。LIVEのON/OFF・mode・workerは変更しない。
  詳細は `docs/operations/live-trading-state.md`、`docs/operations/live-execution.md`、
  `docs/operations/live-loss-limit.md`、`docs/operations/live-worker-systemd.md`。

## 株式・FXのペーパートレード

- `bin/docich-market-paper --config <profile> --market stocks|fx <command>` が入口。
  commandは `status / tick / worker / corner / improve / dashboard`。`config/market-paper.toml` の
  `[stocks]` と `[fx]` は既定 `enabled = false`、`mode` は `paper` 以外を拒否する。
- 日本株は09:00–10:00 JST「中華AIのデイトレ」、FXは03:00–03:30 JST「FXで大儲け結果発表」。
  仮想資金は各1,000万円、同時投入上限30%、1ポジション10%、日次損失停止2%、最大3ポジション。
  株は現物ロングのみ、FXはJPY建てペアのロング/ショートのみ。手数料・スリッページ・
  FX保有コストは推定モデルであり、実ブローカー条件の再現を保証しない。
- 市場データは `feed = "file"`（承認済み収集器がatomic配置）または `feed = "market-bridge"`
  （Windows側kabu/MT5 bridgeの単一publisherが書くenvelopeを読む）を使う。株はkabuステーションAPIの
  GET board、FXはOANDA practiceのGET pricingを入力にしたローカル台帳だけで約定し、
  OANDA側にpaper注文も送らない。株カレンダー未設定・範囲外・休場日は売買しない。
- 常駐workerは5秒周期、コーナー判定timerは毎分、改善timerは5分周期。ダッシュボードは
  loopback 8801（株）/8802（FX）で read-only。改善はニュースとAI設定があるときだけ動き、
  候補は同じ未観測価格で独立paper口座に流して条件を満たしたときだけ採用する。
  実口座・実発注・承認によるlive化は未実装で、`live_enabled = false` と
  `broker_costs_and_execution_verified = false` / `owner_approved = false` を維持する。
- 2026-12-22 実測では `docich-market-worker@fx/@stocks` と `market-corner@fx/@stocks`、
  `market-improve@fx/@stocks` のtimerが動作中である。ただしrepoの既定設定は両市場とも
  無効で、有効化・フィード設定は別管理である。有効化は owner-only の `market_paper`
  operation（`ops/vm_actions/manage_market_paper_units.sh`）で行い、`config/market-paper.toml`
  自体は変更しない。
- 別系統の `news-paper` worker は `config/news-paper.toml` の `enabled = false` が既定で、
  本番に常駐していない。

## 関連ページ

- [[番組コーナーと自動ローテーション|Corners]] — PAPERコーナーと読み上げ
- [[AIモデルの使い分け|AI-Models]] — 戦略改善・台本生成のモデル
- [[WebUI]] — LIVEタブ・初期方針セットアップ
- [[反映と監視|Deploy-and-Monitoring]] — market系timerと手動operation
