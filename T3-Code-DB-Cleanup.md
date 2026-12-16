# T3 Code DB クリーンアップ (`statev2.sqlite`)

VM 上の T3 Code (`systemd --user` の `t3code.service`) が使う SQLite DB
`~/.t3/userdata/statev2.sqlite` の肥大化対策。**スケジュールタスク・プロジェクト・認証・設定を
残したまま、48時間より古い履歴データだけを毎日削除し、`VACUUM` で容量を回収する**。

## 前提・対象

- 対象 VM: docich production VM（ubuntu ユーザー）
- サービス: `t3code.service`（`systemctl --user`）
- DB: `/home/ubuntu/.t3/userdata/statev2.sqlite`
  - WAL モード。`-wal` / `-shm` が同居する
  - 設定ファイル群（`settings.json` など）は削除・変更しない
- タイムゾーン: `Asia/Tokyo`
- 保持期間: **48時間**。毎日 **04:00 JST** に実行
- スクリプト実行ユーザー: `ubuntu`

## 構成ファイル

| パス | 役割 |
|---|---|
| `/home/ubuntu/.local/bin/vacuum-t3-db.sh` | cron から呼ばれるメイン処理（停止・起動・ログ・排他） |
| `/home/ubuntu/.local/bin/vacuum-t3-db.py` | バックアップ・履歴 DELETE・検証・checkpoint・VACUUM・自動ロールバック |
| `/home/ubuntu/.t3/userdata/statev2.sqlite.bak` | クリーンアップ直前の1世代バックアップ（毎回上書き） |
| `/tmp/t3-db-vacuum.log` | 実行ログ（日時・件数・結果） |

旧 `~/.local/bin/reset-t3-db.sh`（DB を作り直す方式）とその cron は廃止・削除済み。
履歴を消さずに DB 全体を初期化したい場合だけ過去の reset 手順を使うが、通常運用では
この vacuum スクリプトを使う。

## cron 設定

```cron
0 4 * * * /home/ubuntu/.local/bin/vacuum-t3-db.sh >> /tmp/t3-db-vacuum.log 2>&1
```

VM のタイムゾーンが `Asia/Tokyo` のため、cron の `0 4 * * *` が JST 04:00 になる。
UTC の環境へ移す場合は `19:00`（前日 UTC）または `CRON_TZ=Asia/Tokyo` に読み替える。

## 処理フロー

1. `systemctl --user stop t3code.service` で T3 Code を停止し、最大30秒待機
2. `statev2.sqlite` を開いている T3/Devin プロセスが残っていれば TERM（必要なら KILL）し、
   DB 解放を待機
3. SQLite backup API で WAL の内容も含めた一貫したスナップショットを
   `statev2.sqlite.bak` に作成（直前1世代のみ保持、成功後に atomic replace）
4. `BEGIN IMMEDIATE` のトランザクション内で、48時間前より古い履歴レコードを削除
5. `scheduled_tasks` のタスクID集合が実行前後で変わっていないことを検証
6. `PRAGMA wal_checkpoint(TRUNCATE); VACUUM;` と `PRAGMA integrity_check` を実行
7. 検証・VACUUM・整合性チェックのいずれかが失敗したら `.bak` から `statev2.sqlite` を
   自動復元し、`-wal` / `-shm` を削除して T3 を再起動（終了コードは非0）
8. 正常時は `systemctl --user start t3code.service` で起動し、最大30秒で `active` を確認

各処理は `[vacuum-t3-db]` プレフィックス付きで標準出力へ日時付きログを出す。
cron では `/tmp/t3-db-vacuum.log` に追記される。

## 削除対象と保護対象

### 48時間より古い行を削除するテーブル

| テーブル | 削除条件 |
|---|---|
| `orchestration_v2_turn_item_positions` | 削除対象の `turn_item_id` に紐づく位置情報を先に削除 |
| `orchestration_v2_projection_turn_items` | `updated_at < cutoff` |
| `orchestration_v2_projection_nodes` | `COALESCE(completed_at, started_at) < cutoff`。実行中・待機中ステータス（`pending` / `starting` / `running` / `waiting`）と、残存する `turn_items` から参照される node は保護 |
| `orchestration_v2_projection_messages` | `updated_at < cutoff`。`scheduled_tasks` が参照する `pending_outcome_message_id` とスレッド（`thread_id` / `pending_outcome_thread_id`）配下は保護 |
| `orchestration_events` | `occurred_at < cutoff` |

`cutoff` は実行時刻の UTC 48時間前を `YYYY-MM-DDTHH:MM:SS.000Z` 形式で渡す。

### 削除しないテーブル（設定・タスク・構造メタデータ）

- `scheduled_tasks`（スケジュールタスク定義）
- `projection_projects` / `task_folders`
- `auth_sessions` / `auth_pairing_links` / `auth_connect_devices`
- `effect_sql_migrations`
- `orchestration_v2_projection_threads`（スレッドのメタデータ。259件程度で小さい）
- `orchestration_v2_projection_runs` / `provider_turns` / `run_attempts` /
  `checkpoints` / `plans` / `metadata` などの実行メタデータ
- `workflow_*` テーブル群、`scheduled_task_webhook_*` テーブル群

### FK・CASCADE・トリガーの注意点

- 履歴系巨大テーブル（`turn_items` / `nodes` / `events` / `messages`）には
  foreign key も `ON DELETE CASCADE` も無い。子テーブルは明示的に削除する。
- `ON DELETE CASCADE` があるのは以下3件だけ:
  - `scheduled_task_webhook_pending.task_id -> scheduled_tasks.task_id`
  - `scheduled_task_webhook_replay_keys.task_id -> scheduled_tasks.task_id`
  - `workflow_run_result_previews.run_id -> workflow_runs.run_id`
- トリガーが以下を自動維持する:
  - `orchestration_v2_projection_messages` の INSERT/UPDATE/DELETE による FTS
    (`orchestration_v2_message_search*`) の同期
  - `orchestration_v2_projection_turn_items` の INSERT/UPDATE/DELETE による
    件数カウント（`turn_item_counts` / `thread_item_counts`）の更新
  - `orchestration_v2_projection_threads` 更新による FTS 対象/除外の同期

## 運用確認

```bash
# 直近の実行ログ
tail -n 30 /tmp/t3-db-vacuum.log

# cron 登録
crontab -l

# T3 サービス状態
export XDG_RUNTIME_DIR=/run/user/$(id -u)
systemctl --user status t3code.service --no-pager

# T3 自体のヘルスチェック
/home/ubuntu/.t3/runtime/versions/0.1.16/t3 doctor

# DB サイズ
ls -lh ~/.t3/userdata/statev2.sqlite*
```

### 手動実行

cron を待たずに同じ処理を1回実行する場合（実行中は T3 が数十秒〜数分停止する）:

```bash
export HOME=/home/ubuntu
export XDG_RUNTIME_DIR=/run/user/$(id -u)
/home/ubuntu/.local/bin/vacuum-t3-db.sh >> /tmp/t3-db-vacuum.log 2>&1
```

## バックアップ・手動ロールバック

スクリプトは削除・VACUUM・整合性チェックの異常時に `.bak` から自動ロールバックする。
手動で戻す場合は以下:

```bash
export XDG_RUNTIME_DIR=/run/user/$(id -u)
systemctl --user stop t3code.service
rm -f ~/.t3/userdata/statev2.sqlite-wal ~/.t3/userdata/statev2.sqlite-shm
cp -p ~/.t3/userdata/statev2.sqlite.bak ~/.t3/userdata/statev2.sqlite
systemctl --user start t3code.service
```

注意点:

- `.bak` は直前1世代のみ。次回実行時に上書きされる。
- 古いバックアップから復元すると、バックアップ時点のスケジュールタスク定義に戻る。
  T3 側は期限切れの once タスクを起動後に自動整理することがあるため、復元直後の件数と
  実行後の件数が一致しない場合は、まずタスク一覧を確認する。
- `VACUUM` は一時的に DB と同程度の空き容量を使う。実行前に `df -h /` で空き容量を確認する。
- 実行中は T3 Code が停止するため、04:00 JST の定期実行時間帯には T3 の操作を避ける。

## 初回適用時の実測例（2026-12-17）

- DB サイズ: 1.875 GB → 0.857 GB（`t3 doctor`: 818.0 MiB）
- 削除: `turn_items` 83,414 / `nodes` 82,384 / `messages` 2,002 / `events` 1,096 /
  `turn_item_positions` 83,414
- スケジュールタスク: 6件（定期実行タスク）を実行前後で保持
- `integrity_check`: ok
- 所要時間: 約3分15秒（バックアップ約73秒、DELETE 約23秒、VACUUM 約95秒）
