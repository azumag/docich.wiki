# マルチゲーム基盤とSoren統合

最終更新: 2026-08-15

## 目的

docichは、表示・音声・配信を常駐させたまま、ゲームとAI操作系だけを交換するための
ヘッドレスLinux基盤である。ブラウザ、RetroArch、CLI/TUIを同じlifecycleへ載せる。

現在のSoren本番は既に `azumag/soviet_now` が運転している。docichへの統合は、コードと
契約を整理するものであり、mainへmergeしただけではproduction所有権を移さない。

## generic docich構成

```mermaid
flowchart TB
    C["docich CLI"] --> T["tmux session: docich"]
    T --> D["display: Xvfb :98"]
    T --> A["audio: docich_sink"]
    T --> S["stream: FFmpeg"]
    T --> G["game adapter"]
    T --> I["optional AI agent"]
    G --> B["browser"]
    G --> R["RetroArch"]
    G --> N["CLI / TUI"]
    D --> S
    A --> S
```

`display`、`audio`、`stream`はgameから独立している。`docich switch`はgame/agentだけを
交換するため、設計上はstream processを維持したままゲームを切り替えられる。

安全な既定値:

| Resource | docich default |
|---|---|
| display | `:98` |
| audio sink | `docich_sink`, default sinkは変更しない |
| stream | `mode=null` |
| captions | disabled |
| supervisor | tmux内のcomponent別backoff loop |

各supervised commandは、呼出時に解決した絶対config pathを引き継ぐ。caption用FFmpeg、
feature flag、socket pathもtmux windowへ固定して渡すため、古いtmux server環境へ
暗黙に戻らない。

## Soren本番との所有権分離

| Resource | Soren production | generic docich |
|---|---|---|
| repository | `azumag/soviet_now` | `azumag/docich` |
| runtime | `/home/ubuntu/soren` | docich checkout/state |
| service | system `soren-runtime.service` | tmux `docich` |
| display | `:99` | `:98` |
| audio | `soren_null.monitor` | `docich_sink.monitor` |
| game automation | Playwright/CDP + strategy/improvement | per-game optional agent |
| stream | live custom FFmpeg | disabled by default |
| captions | live compatibility copy | canonical reusable source |

`config/games/sorengame.toml` は `http://127.0.0.1:8080` を開くviewer専用定義で、
`agent.enabled=false` である。local WebGL serverは別途起動している必要がある。

### `start_all.sh`をadapterから呼ばない

Sorenの `start_all.sh` はgameだけでなくdisplay、audio、stream、worker、supervisorを所有する。
docichのbrowser adapterから呼ぶと二重所有になる。

将来Sorenをdocichのgameとして移す場合は、次のgame-only entry pointが先に必要である。

1. callerの `DISPLAY`、`PULSE_SERVER`、`PULSE_SINK`、state directoryを使用する。
2. WebGL server、browser、game bridgeだけを起動する。
3. Xvfb、PulseAudio、FFmpeg/OBS、radio/audio worker、別supervisorを起動しない。
4. SIGTERMでgame-only resourceだけを停止する。
5. `docich switch` 中もstream接続が継続するE2Eを持つ。

## GAME OVER停止とsupervisor修正

改善作業中に画面がGAME OVERのまま止まった問題は、ゲーム継続経路と改善daemonの所有権を
分けて確認した。

- GAME OVER/STOPを検出したmain loopはretryを送り、次のMOVEを待つ。
- 改善中もmain gameを継続する設定では、改善lockを理由にgame loopを止めない。
- 手動でdetachされていた古い改善daemonを終了し、重複を除いた。
- `start_all.sh` のsupervised worker一覧へimprove daemonを追加した。
- system serviceのMainPID直下にsingleton daemonがいることをPID parent/cgroupで確認した。
- status scriptのBSD/GNU `stat`差を修正した。

[soviet_now PR #100](https://github.com/azumag/soviet_now/pull/100) 後、workerは7/7、
game countは複数のGAME OVERを越えて進み続けた。

## 改善失敗時のbatch回復

実際の100-game改善cycleが `failed_no_apply` になった際、strategyは変わらず、通常lockと
backoffが消え、入力batchだけが消費されていた。この状態では次の100 gamesまで再試行されない。

[soviet_now PR #101](https://github.com/azumag/soviet_now/pull/101) では、job開始時に対象batchを
原子的に別snapshotへ保存する。

```mermaid
flowchart LR
    A["eligible accumulated batch"] --> B["atomic retry snapshot"]
    B --> C["improvement job"]
    C -->|"strategy applied"| D["clear snapshot"]
    C -->|"failed_no_apply"| E{"same current strategy hash?"}
    E -->|"yes + full threshold"| F["restore retry lock"]
    E -->|"stale / partial"| G["reject and clear snapshot"]
    F --> H["backoff-controlled retry"]
```

通常batchはfull thresholdを満たす場合だけ復元する。early-escapeとして明示されたbatchは
その契約で扱う。現在strategyと異なるhash、部分batch、壊れたsnapshotは復元しない。
gameplayはjob成功/失敗のどちらでも継続する。

本番thresholdは意図的に100 gamesのままである。検証のために下げず、次の自然なcycleを
構造化状態で確認する。実装と48件のfocused tests、本番配置は完了しているが、次回自然cycleの
成功/失敗後にlock/backoffが保持される証拠は継続観測項目である。

## 安全な本番監視

routine monitoringでは次だけを使う。

- system service active、MainPID
- improve daemon PID、parent PID、cgroup
- `game_count.txt` と `game_state.json.state`
- accumulated countとcurrent strategy hash
- `improve_state.json` のstatus、PID、phase、progress、timestamp
- improve lock、retry snapshot、rate-limit backoffの有無とage
- worker count、FFmpeg fps、A/V probe、caption socket、audio queueの集計状態

`.env`、stream keyを含むprocess argument、raw model/improve log、prompt、private radio本文は
IssueやWikiへ出力しない。

## Repository / VM同期手順

本番VMの `/home/ubuntu/soren` は通常のGit worktreeではない。変更完了条件はrepositoryと
VMの両方が同じ意味状態になることである。

1. latest mainからisolated worktreeを作る。
2. local testとsyntax checkを行う。
3. PRをreview・mergeし、local mainもfast-forwardする。
4. VM target fileを直前mainのSHA-256と比較する。
5. VMが新しい、または説明不能に異なる場合は停止する。
6. named fileだけを一時領域へstageし、hashとsyntaxを確認する。
7. exact backupとautomatic rollback trapを作って配置する。
8. restartが必要な場合だけ、明示承認後に実施する。
9. service、worker、game、audio、stream、captionを別々に確認する。

local testだけでも、VMへ手動配置しただけでも完了ではない。

## Merge history

| PR | Result |
|---|---|
| [soviet_now #98](https://github.com/azumag/soviet_now/pull/98) | output guard、Say、native CC |
| [soviet_now #99](https://github.com/azumag/soviet_now/pull/99) | GitHub/local/VM統合 |
| [soviet_now #100](https://github.com/azumag/soviet_now/pull/100) | improve daemon supervisor ownership |
| [soviet_now #101](https://github.com/azumag/soviet_now/pull/101) | failed improvement batch recovery |
| [soviet_now #102](https://github.com/azumag/soviet_now/pull/102) | caption response protocol validation |
| [soviet_now #103](https://github.com/azumag/soviet_now/pull/103) | caption plan schema / 32×2 hard bound |
| [docich #2](https://github.com/azumag/docich/pull/2) | generic multi-game foundation |
| [docich #3](https://github.com/azumag/docich/pull/3) | current handoff + reusable native captions |

Current main:

- `soviet_now`: `b647179983bca7520ad3a53a83d218fa7a8aa36e`
- `docich`: `4b7d10e97cb36e7c78714c85c71f34a9ed5109ad`

## Verification and known debt

- docich stdlib tests: 244 passed.
- Soren caption/stream focused tests: 75 passed after the final schema guard.
- improve retry/runtime focused tests: 48 passed.
- custom FFmpeg/filter/build sources in docich are byte-identical to the production-built Soren copy.
- target-Linux `smoke_cli.sh` remains an environment-specific gate for generic docich game bring-up.
- legacy soviet_now `tests.test_escape_mechanisms` is stale: the last full run had 383 tests,
  105 failures, and 3 errors, mainly old static fixtures and a missing `sorengame/build/index.html`.
  Focused current suites pass; legacy fixture alignment is separate debt.

## 関連ページ

- [Radio Output Guard and Twitch Closed Captions](Radio-Output-Guard-and-Twitch-Closed-Captions)
- [Oracle VPS 無料枠調査](Oracle‐VPS‐無料枠調査)
