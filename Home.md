# Oracle A1 配信基盤の3つの運用選択肢

最終更新: 2026-08-11

このページは、Oracle Cloud Free Trial終了後のSoren配信基盤について、次の3つの運用方法を比較する。

1. **Free Tier** — 課金アカウントへ移行しない
2. **PayG-Free** — Pay As You Goへ移行するが、確認済みの無料枠内だけで運用する
3. **PayG-Pay** — Pay As You Goへ移行し、配信時だけ少額課金で増強する

> [!IMPORTANT]
> Oracleの現在の公式ページには、A1無料量について **1,500 OCPU時間・9,000 GB時間** と **3,000 OCPU時間・18,000 GB時間** の2種類の記載がある。  
> したがって、OCIのアカウント別請求表示で確認できるまでは、**2 OCPU・12GBを確実な無料上限**として扱う。4 OCPU・24GBを無条件に無料とはみなさない。

## 現在のFree Trial

- $300のプロモーション・クレジットは、登録から30日または使い切った時点の早い方で失効する。
- 未使用残高は翌月へ繰り越されない。
- トライアル中に作った有料リソースは、PayGへ移行しない場合、期限後に回収対象となる。
- 現在のA1が4 OCPU・24GBの場合、Free Tierの2 OCPU・12GBを超えているため、期限前に縮小するかPayGへ移行する。

公式資料:

- [OCI Free Tier](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier.htm)
- [Always Free Resources](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm)
- [Promotion終了時の扱い](https://docs.oracle.com/en-us/iaas/Content/GSG/Tasks/signingup_topic-What_Happens_When_the_Promotion_Expires.htm)

## 比較表

| 選択肢 | 請求契約 | 安全側のA1上限 | 長所 | 主な制約・リスク |
|---|---|---:|---|---|
| Free Tier | 無料アカウントのまま | 2 OCPU・12GB | 意図しない従量課金が発生しない | 4 OCPU・24GBを維持できない。720p30配信にはCPU余力が厳しい |
| PayG-Free | PayGへ移行 | まず2 OCPU・12GB。アカウントで3,000/18,000を確認できた場合のみ4 OCPU・24GB | リソース回収を避けつつ、確認済み無料枠内で運用できる | 無料枠を超えると自動的に課金される。Budgetはハード上限ではない |
| PayG-Pay | PayGへ移行 | 配信時8 OCPU・24GB、通常時は縮小 | 720p30安定化の可能性が最も高い | 再起動と課金管理が必要。A1にGPUはない |

## 1. Free Tier

### 構成

- A1合計: **2 OCPU・12GB以下**
- 配信経路: OBSではなくIssue #96のFFmpeg直接配信を優先
- 出力目標: 1280×720 / 30fps
- 配信しない時間帯もVMは同じサイズで維持する

### 適する条件

- 月額を厳密に$0へ固定したい
- 720p30が不安定でも、課金防止を最優先する
- 現在の4 OCPU・24GBを期限前に縮小できる

### 注意

Free Trial終了時にA1合計が2 OCPU・12GBを超えていると、Oracle公式文書ではA1インスタンスが無効化され、その後30日で削除される可能性がある。期限前にバックアップと構成変更を完了する。

## 2. PayG-Free

### 構成

- Pay As You Goへアップグレードする
- 課金対象を作れる状態にはなるが、実運用は確認済み無料量以内へ制限する
- まず **2 OCPU・12GB** で開始する
- OCIの請求・使用量表示でA1の無料量が **3,000 OCPU時間・18,000 GB時間** と確認できた場合に限り、**4 OCPU・24GB**を無料運用候補にする

4 OCPU・24GBを1か月連続稼働した使用量:

- 30日: 2,880 OCPU時間、17,280 GB時間
- 31日: 2,976 OCPU時間、17,856 GB時間

したがって3,000/18,000の無料量がそのアカウントに実際に適用されるなら枠内だが、1,500/9,000しか適用されない場合は有料になる。

### ガードレール

- 月額$5のBudgetを作り、50%・80%・100%で通知する
- Budgetは24時間周期で評価されるソフト上限なので、課金を即時停止しない
- 形状、OCPU、メモリ、追加ボリュームを変更する前にCost Analysisを確認する
- 「推定請求$0」を確認できない構成はPayG-Freeとして扱わない

公式資料:

- [A1料金と3,000/18,000の記載](https://www.oracle.com/jp/cloud/compute/arm/cost-estimator/)
- [OCI Budgets](https://docs.oracle.com/en-us/iaas/Content/Billing/Concepts/budgetsoverview.htm)

## 3. PayG-Pay

### 構成

- 通常時: 4 OCPU・24GB、または実測に応じた最小構成
- 24時間試験・重要配信時: **8 OCPU・24GB**
- OBSを介さず、Xvfb + FFmpeg + PulseAudio null-sinkからTwitchへ直接配信
- 試験終了時にsystemd timer等で自動的に通常構成へ戻す

### 少額課金の目安

以下は、アカウントに3,000 OCPU時間・18,000 GB時間の無料量が適用され、4 OCPU・24GBを通常運用している場合の条件付き試算。

| 8 OCPU・24GBでの増強時間 | 推定追加料金 |
|---:|---:|
| 24時間 | $0〜$0.72 |
| 約3〜4日 | おおむね$3以内 |
| 約5日 | $3.60〜$4.56 |
| 約5.5〜6.5日 | おおむね$5以内 |

実際の無料量、月の日数、他のA1利用、税、リージョン、クレジット残高で変わる。請求画面で1,500/9,000しか適用されていない場合、この表は使用しない。

### 注意

- Flexible Shape変更ではインスタンスが再起動される。
- A1はGPUを持たないため、OCPUを増やしてもSwiftShaderの単一描画スレッドがボトルネックならfpsは改善しない。
- 配信開始前後にゲームfps、FFmpegエンコードfps、CPU使用率、ドロップフレーム、A/V同期を記録する。
- Budget通知だけに依存せず、24時間後の自動縮退を必須とする。

公式資料:

- [A1 ShapeとOCPU/メモリ変更](https://docs.oracle.com/en-us/iaas/Content/Compute/Tasks/resizinginstances.htm)
- [Ampere A1単価](https://www.oracle.com/latam/cloud/compute/cost-estimator/)

## 推奨判断

1. **絶対に請求を発生させたくない**  
   Free Tierを選び、期限前に2 OCPU・12GBへ縮小する。

2. **VM削除を避け、可能なら無料のまま4 OCPU・24GBを使いたい**  
   PayG-Freeを選ぶ。PayG移行後、請求画面で3,000/18,000の適用を確認するまでは2 OCPU・12GBを維持する。

3. **720p30の24時間配信成功を優先し、月$1〜5を許容する**  
   PayG-Payを選ぶ。先に4 OCPUでFFmpeg直接配信を計測し、不足する場合だけ8 OCPUへ24時間増強する。

現時点の技術的推奨は **PayG-Freeを安全基盤として確立し、必要な試験時間だけPayG-Payへ切り替える** 方式。

## 関連Issue

- [#96 Linux: OBSをFFmpeg直接配信へ置き換え、Oracle A1で720p30を安定化する](https://github.com/azumag/soviet_now/issues/96)

## 関連ページ

- [ラジオ出力ガード、Say安定化、Twitch Closed Captions](Radio-Output-Guard-and-Twitch-Closed-Captions)
- [マルチゲーム基盤とSoren統合](Multi-game-Architecture-and-Soren-Integration)
