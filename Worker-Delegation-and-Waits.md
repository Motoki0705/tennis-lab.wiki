# ワーカー委任・外部待機・特殊実行経路（dsh / agy）

| 項目 | 内容 |
|---|---|
| **想定読者** | 委任の単位を決める親と、CI・ジョブの結果を受け渡すワーカー |
| **検索キーワード** | `run-worker`, `start-worker`, `--planning`, `agent_exec.sh`, `PARENT_RESULT`, `worker_monitor`, `training-queue`, `parent.local_jobs`, `dsh`, `agy` |
| **正本ファイル** | [ワーカーの委任と統合](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/skills/parent-session/references/workers.md), [標準ワーカー指示](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/parent/worker_prompt.md), [共通ランナー](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/lib/README.md), [モデル設定](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/lib/agents.conf) |

> ← [Pillar IV: AI 運用基盤 全体像・モデル配置・人間関与ポイントへ戻る](AI-Ops-Overview)

---

## Issueと担当の切り方

| 成果と依存関係 | 委任の単位 |
|---|---|
| 受入が一つで、正式な親も直属子もないIssue | Issue自身の番号で委任できる（`--child` に `--parent` と同じ番号を指定する） |
| 前段の結果で次に達成する目標が決まる | 判断の境界で `create-child`。具体的な受入条件・先行依存・正式なsub-issue関係を記録する |
| 一つの成果を複数領域で並行して作る | 同じIssueで統合担当を `primary`、補助を `--worker <name>` で割り当てる。同じ `--from <base>` から、メインcheckoutの `.claude/worktrees/` に担当ごとのbranch・worktree・共有入力・venv・出力を準備する |

手動親の入口は `run-worker`、自律親は `start-worker`。親は事前に `launch_plan` の `action=ready` と既存予約、依存・枠を照合する。補助担当も枠を一つ使い、統合担当が差分を統合して受入条件を確認する。[ワーカーの委任と統合](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/skills/parent-session/references/workers.md)、[親子Issueと自律着手](Issues-Adoption-and-Dispatcher)

調査で止めるターンは `--planning`。親は観測を読んで必要に応じて `decide-worker-plan` に次の方針を結び、手動の `run-worker --resume` または自律の `continue-worker` で同じ担当を続ける。個別の成果の受入は `record-result` で記録できる。[待つ、追加する、受け入れる](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/skills/parent-session/references/workers.md#待つ追加する受け入れる)

## ランナーから親へ結果を返す

`agent_exec.sh` の実装・調査ワーカーは通常 `gpt-6.2-sol:max`。新規起動で `--model gpt-5.6-sol` を明示でき、保存済みの `gpt-6.1-sol` は同じセッションの継続で使える。自動CI・gate修正のeffortは `high`。ランナーの `task_success` は常に `null` で、親が `final_file`、実差分、テスト、PRを受入条件と照合する。[共通ランナーの結果JSON](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/lib/README.md#記録と結果jsonschema_version-1)、[現行モデルの設定](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/lib/agents.conf)

```mermaid
sequenceDiagram
  participant Parent as 手動親
  participant Runner as 共通ランナー
  participant Worker as Codexワーカー
  participant Monitor as worker_monitor
  participant Job as CIと外部ジョブ

  Parent->>Runner: run-worker で起動
  Runner->>Worker: 担当範囲と受入条件を渡す
  Worker->>Job: push またはジョブを投入
  Worker-->>Runner: PARENT_RESULT で待機対象を宣言
  Runner-->>Parent: ターン終了を返す
  Parent->>Monitor: 親CLIが独立サービスで監視を起動
  Monitor->>Job: 宣言された対象を照会
  Job-->>Monitor: 対象の結果
  opt 結果を受けた続行が必要
    Monitor->>Runner: 同じセッションを再開
    Runner->>Worker: 観測結果と続行指示を渡す
  end
  Parent->>Monitor: wait-worker で終了系列を確認
  Monitor-->>Parent: followup と最終runの結果
```

通常のワーカーは自由文の成果に続け、空白やコードフェンスなしで最終行に `PARENT_RESULT` とJSONを一つ書く。次の例から該当する一行を選び、山括弧の値を実際の識別子に置き換える。

```text
PARENT_RESULT {"schema_version":1,"state":"done","wait":null}
PARENT_RESULT {"schema_version":1,"state":"needs_parent","wait":null}
PARENT_RESULT {"schema_version":1,"state":"waiting","wait":{"kind":"ci","pr":123,"head":"<40桁の完全SHA>","resume_on_success":false}}
PARENT_RESULT {"schema_version":1,"state":"waiting","wait":{"kind":"queue","job_ids":["<training-queueが返した.job付きID>"]}}
PARENT_RESULT {"schema_version":1,"state":"waiting","wait":{"kind":"local","job_ids":["<parent.local_jobsが返したID>"]}}
```

親の判断が要る場合は `needs_parent` と理由を返す。CI成功後にも作業がある場合は `resume_on_success: true` と `next_step` を指定する。queueとlocalは、待つ全ジョブのIDを一つの配列に入れる。自動CI・gate修正ターンではそのターン専用のJSONを返す。[標準ワーカー指示](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/parent/worker_prompt.md)、[宣言の検査](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/parent/worker_result.py)

手動委任の `worker_monitor` は systemd user の一時serviceで動く。通常10秒ごとに照会し、宣言したPRとHEADのCIを上限6時間で照合する。CI失敗・競合や成功後の続行、queue・localの結果で同じセッションを再開できる。自動再開は**担当ごとに10回まで**で、同じイベントを二度消費しない。上限や人間の判断を要する場合は親へ戻す。[worker_monitor](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/parent/worker_monitor.py)、[再開の状態と上限](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/parent/worker_followup.py)

親の `wait-worker --after-run none` は初回起動、`--after-run RUN_DIR` は指定したrunの後に始まる系列を待つ。終了時の `runner_summary`、`final_file`、`followup` を確認する。自律親は子の終了イベントから `inspect-worker` で同じ宣言と成果を読み、外部結果を得て `continue-worker` へ渡す。[待機の正本](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/skills/parent-session/references/workers.md#ciローカルqueueの待機)、[症状別復旧](Host-Ops-and-Recovery)

> [!IMPORTANT]
> 子は投入・push・起動までの検証を済ませて宣言し、ターンを終える。CIやジョブの待機は監視側に引き渡す。子ターンの `sleep`、状態の照会ループ、`gh run watch`、`gh pr checks --watch` は禁止されている。

## GPU・長時間ローカルコマンド・Colab

| 実行先 | 起動と受け渡し |
|---|---|
| ローカルGPU | メインrepoの共有 `.training_queue/` を使う。`half` は論理2枠のうち1枠、`all` は全枠を予約する。親が委任前に `worker: RUNNING` を確認し、子は `add` と `waiting: queue` を使う |
| 長時間のCPUコマンド | `PYTHONPATH=.agents/ops .venv/bin/python -m parent.local_jobs start --name <label> -- <command>` で独立した一時serviceを起動し、`waiting: local` で返す。GPU queue枠を消費せず、監視は終了値とログをまとめて渡す |
| Colab | ユーザー指定時に、起動・再開をCodex子へ委任する。親は初回周期checkpointの Drive 保存などの安定条件を指定する。子が条件を確認したら親が完了・異常終了・VM終了のイベントを監視する |

共有queueのworkerは親側の独立したサービスで維持する。子側の `start`・`serve` は禁止されており、子の終了時にランナーが子孫を回収してqueueと実行中ジョブも止まるためである。Colabの定期監視を依頼された場合は、開いている対象セッションへ配送する `codex-scheduled-followup` を使える。[training-queue](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/skills/training-queue/SKILL.md)、[ローカルジョブ](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/parent/local_jobs.py)、[tennis-colab](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/skills/tennis-colab/SKILL.md)、[codex-scheduled-followup](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/skills/codex-scheduled-followup/SKILL.md)

## agyとDeepSeek Harnessの実行経路

- **`agy` 手動親**は、`run-worker` と `wait-worker` をホスト側 `run_command` の非同期タスクとして直接起動する。`setsid ... &` や末尾の `&` を付けるとシェル終了時に背景プロセスが回収される。残っても親プロセスの付替えで `agy_session.py` の前景TUI祖先照合に失敗する。[agy手動親での起動と監視](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/skills/parent-session/references/workers.md#agy手動親での起動と監視)、[agyのセッション照合](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/lib/agy_session.py)
- **DeepSeek Harness（`dsh`）**は、ユーザーがその案件で明示指定した場合に親が `tools/dsh/run.sh` を使う。起動試行は初回を含め1タスク最大3回。修正は同じworktree・mode・sessionで行い、親が最終報告、実差分、指定テスト、使用量からの推定費用と欠測を照合して取り込みを判断する。[deepseek-harness](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/skills/deepseek-harness/SKILL.md)、[共通wrapper](https://github.com/Motoki0705/tennis-lab/blob/main/tools/dsh/README.md)
