# ホスト自動運用（spin ops）と症状別復旧ガイド

| 項目 | 内容 |
|---|---|
| **想定読者** | systemd user unitを管理する人と、中断した親・ワーカーの状態を照合する人 |
| **検索キーワード** | `spin ops`, `systemd --user`, `checkout_job.py`, `ops-code.blocked`, `worktree-cleanup`, `d_capacity`, `runtime_unconfirmed`, `publication-exits`, `ci_watch` |
| **正本ファイル** | [運用ジョブの制御](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/ops_control/README.md), [メインcheckoutの定期更新](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/git_sync/README.md), [共通checkout lock](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/lib/README.md#メインcheckoutと運用jobの排他), [停止と復旧](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/skills/parent-session/references/recovery.md) |

> ← [Pillar IV: AI 運用基盤 全体像・モデル配置・人間関与ポイントへ戻る](AI-Ops-Overview)

---

## systemd user unitを操作する

運用unitはマージ後にメインcheckoutから導入する。`spin ops install [target]` はunitのリンク更新とdaemon-reload、`spin ops on <target>` は永続有効化と起動、`spin ops off <target>` は次回起動の無効化と実行中serviceの停止を行う。dispatcherの停止では管理中の判定・予約・子の状態まで照合する。[操作と導入](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/ops_control/README.md)

`spin ops status [target]` では有効化、稼働、最終結果、timerの次回予定を個別に確認できる。timer付きoneshotは `spin ops run <target>` で単発実行でき、ログは `spin ops logs <target>` で読む。user managerの接続エラーは `unavailable` として扱う。[状態出力](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/ops_control/README.md#状態出力)

| 管理対象 | 周期・形態 | 役割 |
|---|---|---|
| `agents` | 下の3対象の集合 | `dispatcher`・`report`・`triage` をまとめて操作する |
| `dispatcher` | JST 08:00・20:00の判定と常駐supervisor | 着手候補の判定、予約、起動、実行中の管理 |
| `report` | 毎日08:00 JSTに予定判定 | 固定した予定から3日周期のレポートを発行する |
| `triage` | 毎日09:00 JST | 採用された完了レポートの提案を作業Issueに結び付ける |
| `proposal-expiry` | 日次 | 作成から7日を過ぎた未取り出しの改善提案を閉じる |
| `memory-autodream` | 毎日05:00 JST | 共有memoryの定期保守の発火条件を点検する |
| `cleanup` | 毎日04:30（ホストのローカル時刻） | worktreeを持たないマージ済みローカルbranchのrefを整理する |
| `worktree-cleanup` | 毎日04:30 JST | 作成から336時間以上の登録worktreeを `.claude/worktrees/` 配下で期限削除する |
| `git-sync` | 毎時00分・30分 JST | メインcheckoutの `main` をfetchで取得した `origin/main` の版へfast-forwardする |
| `storage-tier` | 毎日05:30 JST | 対象単位のE:ミラーを整え、照合した未使用のD:実体を退避する |
| `d-capacity` | 常駐、30秒ごと | 物理D:の空きを監視する。既定閾値は20 GiBで、不足と回復の遷移をWindows toastで知らせる |

[対象の定義](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/ops_control/targets.py)、[レポートと着手の周期](Issues-Adoption-and-Dispatcher)、[改善提案の期限](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/parent/README.md#改善提案の期限)、[AutoDream](Shared-Memory-and-AutoDream)

> [!CAUTION]
> `worktree-cleanup` は作成から336時間（14日）経過後の最初の対象回で強制削除する。dirty・未追跡・ignored・未pushも期限内に保存を済ませる。対象の管理ジョブを停止・照合してからworktreeを削除し、branchは保持する。`cleanup` の日次自動処理はworktreeを持たないマージ済みbranch refが対象。[worktreeの期限削除](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/worktree_cleanup/README.md)、[branchの整理](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/cleanup/README.md)

## メインcheckoutの排他と容量保護

有限の運用ジョブは `.agents/ops/checkout_job.py --repo <main> -- <command>` を入口とする。対象コードをimportする前にGit共通ディレクトリの `ops-code.lock` を共有で取得し、終了まで保持する。対象の有限CLIを直接呼ぶとexit 75で拒否される。対話CLIは入口で自動保護し、常駐supervisorと掲示板Webは専用launcherと処理周期ごとのlockを使う。[共通checkout lockの境界](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/lib/README.md#メインcheckoutと運用jobの排他)、[checkout_job.py](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/checkout_job.py)

`git-sync` は排他lockの下で、更新先を固定して作業状態と常駐serviceを照合する。稼働中の運用ジョブ、追跡差分、未追跡ファイルとの衝突などがあれば更新を延期する。exit 75の `deferred` は `spin ops status git-sync` の理由を調べ、lock競合なら `lock_holders` を確認する。[更新の契約](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/git_sync/README.md#更新の契約)

> [!WARNING]
> `ops-code.blocked` は更新前に作る中断保護。強制終了などで残ると、新規ジョブはlockが空いていても起動を拒否する。マーカーは手動で削除せず、記録した更新前または更新先の版にmain checkoutの追跡ファイルとGit操作を整え、`spin ops run git-sync` で整合性の確認と解除を行う。[中断時の状態と復旧](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/git_sync/README.md#状態中断ログ)

| 容量を守る仕組み | 判定・動作 |
|---|---|
| `d_capacity` | 物理D:の空きが既定の20 GiB未満、または測定を確定できない場合、新規ランナーやdispatcher管理ジョブの起動、queueの待機ジョブ実行を保留する。共通ランナーの起動拒否はexit 75。実行中の処理は継続する |
| `storage_tier` | 作業実体のD:と照合済みミラーのE:を管理する。全regular fileの `atime` が14日以上古く、E:の内容や使用中の参照などの条件を照合した単位をD:から退避する |

[物理D:の容量監視](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/d_capacity/README.md)、[ミラーと退避の条件](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/storage_tier/README.ja.md#照合と除外条件)、[インストール・ストレージ・出力](Installation-Storage-and-Outputs)

## 症状別の復旧

元のrepo・親番号・状態ディレクトリを使い、適用済みの処理を保存状態から識別する。終了値・GitHub上の状態・ローカルの実行証拠を照合し、最後に確定した地点から再開する。[停止と応答喪失からの復旧](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/skills/parent-session/references/recovery.md)

| 症状 | 最初に読むものと再開の入口 |
|---|---|
| `parent` CLIが非ゼロ終了 | `status` と応答の保存結果を読む。`parent_action_applied: true` で `display_sync` だけが失敗した場合は `display_sync.repair`。担当証拠の失敗は `assignment_evidence.retry` を使い、元セッションとjournalを照合する |
| `wait-worker` が124 | 読み取り側の待機期限に到達した。対象担当と `--after-run` を揃えて再待機できる |
| `wait-worker` が2 | `inspect-worker` と終了理由を読む。`liveness_unknown` や `cleanup_unconfirmed` ではrunner・CLI・子孫の終了と回収を照合する。WSL再起動の疑いがあればPID 1の開始時刻とrunの起動記録も照合する |
| 手動起動が `runtime_unconfirmed` | `run_dir` と最新の予約を調べる。ランナー消滅とrun dir不在を確認した場合は `cancel-worker-launch --child CHILD --run-dir RUN_DIR` で予約を取消し、同じ委任で起動する。複数担当では `--worker` も指定する |
| 手動委任の元セッションを失った | 元の終了・再開不能を証拠で確定できた場合だけ、`run-worker --replace-session --prompt-file next.md --restart-evidence-file reason.md` を使う。現在の委任・branch・worktreeを確認する |
| dispatcherのregistryが欠落・破損 | 新規の要求を止め、既存stateと実プロセス・予約・世代を照合する。v2は `registry.json` と `parents/` の同じ時点の組、および対応するschedule・run記録を保全して検証済みバックアップから復元する。復元後の `status` と `supervise --once` で結合を確かめる |
| 正式レビューのruntime障害 | `merge-status` のラウンドと終了理由を読む。前回と同じHEAD、終了・回収と再試行条件を確かめ、`merge-continue --run-id RUN --retry-review ROUND --instruction-file recovery.md --wait` で明示再試行する |
| 担当終了時にログ公開が中断 | `publication-exits/` のcheckpointと `worker-log-status`・`decision-log-status` で残件を調べる。同じ保存記録から、応答にある再開コマンド（`publish-worker-log` または `publish-decision-log`）を使う |

[Herdrの表示修復](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/skills/herdr-session-label/SKILL.md)、[runnerの回収](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/lib/README.md#状態確認停止中断からの復旧)、[registry欠落の復旧](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/dispatcher/README.md#registry欠落からの復旧)、[レビューの試行条件](Review-and-Merge-Gate)、[監査ログ](Communication-Visibility-and-Audit-Logs)

複数のmainコミットにまたがるCIの追跡には、読み取り専用の `ci_watch collect` がある。初回は観測開始のmain SHAを指定し、以後は新しいfirst-parentのコミットと既存run・attempt・jobを収集する。出力の `complete` は収集の完了を表す。個別PRをマージした後の受入確認はレビューの `post_merge_wait` で行う。[ci_watchの入力と保存](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/ci_watch/README.md)、[マージ後の確認](Review-and-Merge-Gate)
