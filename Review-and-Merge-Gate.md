# 正式レビュー・自動進行・Merge Gate・記録専用PR

| 項目 | 内容 |
|---|---|
| **想定読者** | PRの受入、major対応、CI待ち、マージ後確認を担う親 |
| **検索キーワード** | `review-request`, `approve`, `major`, `progression`, `merge-continue`, `AGENT_AUTO_MERGE`, `merge-knowledge`, `#1863` |
| **正本ファイル** | [レビューとマージ](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/skills/parent-session/references/review.md), [正式レビューの自動進行](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/review/README.md), [モデル設定](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/lib/agents.conf), [#1863の比較記録](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/review_evaluation/000015-group-i1863-review-model-comparison-20261111.md) |

> ← [Pillar IV: AI 運用基盤 全体像・モデル配置・人間関与ポイントへ戻る](AI-Ops-Overview)

---

## 正式レビューは有効な結果を1回確定する

親はワーカーの終了と回収を確かめ、対象PRのclosing対象・branch・HEADを原要件と照合する。`review-request --prs` に元の指示と現HEADの検証証拠を渡す。複数PRを一組にできるが、各PRの正式レビューは有効な `approve` または `major` の1回で確定し、同じ依頼の再送は保存済みrunを返す。[依頼前の確認](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/skills/parent-session/references/review.md#依頼する前に)

`major` では親が各指摘の扱いを判断し、修正commitと回帰テストまたは再現結果を照合する。対象外の指摘には理由を残し、受入の変更が必要なら人間の判断を得る。全件の扱いを記した指示を `merge-continue --run-id RUN --instruction-file fixes.md --wait` に渡し、既存のレビュー結果で先へ進む。旧資料で `--rereview` と書かれた場面は、現行では親が対応を受け入れて続行する。正式結果の取得前に起きたランタイム障害には、同じrunの明示再試行を使う。[通知後の操作](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/skills/parent-session/references/review.md#通知を受けたら)、[正式レビューの障害復旧](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/review/README.md#正式レビューの障害復旧)

### #1863で比較した方針と現行設定

2026-11-11の比較では、AstraとSolを各7回起動し、どちらも正解major 9件中6件を検出した。PRごとにモデルを選ぶ `select` の投影は当時のAstra固定に比べ、入出力の使用量が4.305%、モデル時間が1.621%増えた。時間または使用量を20%以上改善する採否条件に届かず、当時の `fixed`（Astra・`xhigh`）を維持した。各モデル1反復の比較であり、現行モデルの採否はこの比較とは別の設定変更で確定している。[比較の結果と制約](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/reports/review-model-comparison-20261111/README.md)

現行の新規レビューは `agents.conf` の `fixed` で **`gpt-6.2-sol:xhigh`**。旧Astraの実装担当に修正が残る場合は、終了・回収を確認し、`--handoff-from-astra` で元のPR・branch・worktreeと残る指摘を継承する。[現在のモデル設定](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/lib/agents.conf)、[版移行とワーカーの引継ぎ](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/skills/parent-session/references/recovery.md#ワーカーの引継ぎと版移行)

## 自動進行の状態

全体のレビュー段階とPRごとの進行を続けて示す。図中の `running_review` は保存上の `review.stage = running` を表し、CI以降の状態は各PRの `stage` に記録される。親待ちを解いた後は保存した対象と段階から再開する。[進行状態の実装](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/review/progression.py)

```mermaid
stateDiagram-v2
  [*] --> requested
  requested --> running_review
  running_review --> accepted: approve
  running_review --> parent_wait: major またはレビュー障害
  parent_wait --> accepted: 親がmajorへの対応を受入
  parent_wait --> running_review: 未確定のレビューを復旧
  accepted --> ci_wait
  ci_wait --> repair_pending: CIまたはgateの修正対象
  repair_pending --> ci_wait: push後のHEADを照合
  ci_wait --> dependency_wait: CI成功後に先行作業を待機
  ci_wait --> merge_pending: 依存とgateを照合
  dependency_wait --> merge_pending: 先行作業と現HEADの照合完了
  merge_pending --> post_merge_wait: マージ結果を確認
  post_merge_wait --> completed: main CIとIssueの完了を確認
  ci_wait --> parent_wait: タイムアウトまたは停止
  repair_pending --> parent_wait: 上限または判断が必要
  post_merge_wait --> parent_wait: 後確認が保留
  state "記録専用PRの親待ち" as KnowledgeHeld
  KnowledgeHeld --> transferred: 実装混在が判明し正式レビューへ移す
```

## 自動修正・軽いMerge Gate・マージ後確認

| 設定 | 現行値と単位 |
|---|---|
| `POLL_SECONDS` | 60秒。自動進行でCI・依存などを再照会する間隔 |
| `CI_TIMEOUT` | 6時間。現HEADのCI待機およびマージ後の確認期限に使う |
| `REPAIR_LIMIT` | PR単位でCI・gate修正を合計3回。PRを作ったワーカーの同じセッションを `high` で起動する |
| `MAX_REVIEW_ATTEMPTS` | run単位で初回を含め3ラウンド。障害の条件を満たす場合、`merge-continue --retry-review ROUND` で明示再試行できるのは2回まで |

[自動進行の定数](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/review/progression.py)、[レビュー試行の定数](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/review/parent_review_impl.py)、[ワーカーの待機](Worker-Delegation-and-Waits)

1. **対象の形状とCI**。PRの現HEADで `Python` が成功し、PRがopen・非draft・merge可能で、repo・branch・baseとclosing対象が登録時の条件に合うことを確認する。HEADが動けばその版のCIを確認する。
2. **担当・人間の制御・依存**。現担当と実行根拠が有効で、`AGENT_AUTO_MERGE=1` が有効化され、対象の親・Issue・PRに `needs-human` がなく、停止指定がないことを照合する。先行Issueの完了と関連PRのマージ・残るopen PRの有無を確認する。
3. **マージと後確認**。照合したHEADを指定してマージし、merge commitのmain pushの `Python` 成功とclosing対象の `closed/completed` を確認する。ここでの完了はPR単位で保存し、親全体の受入は親が別途記録する。

[Merge Gateの実装](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/review/progression_backend.py)、[親の完了受入](Parent-Session-Lifecycle)、[ランタイム障害時の復旧](Host-Ops-and-Recovery)

## ナレッジ記録専用PR

| PR経路 | 適用する差分 |
|---|---|
| 正式レビュー | 実装と混在する変更、Web UI・検査器・スキーマ・保存規則・レジストリ（`deployments.yaml` など）・CI設定の変更、本番チェックポイントと一体の採用根拠 |
| 記録専用 | 独立した実験・文献の記録と、run同梱の再現専用スクリプト。記録でIssueの受入を満たす場合は `Closes`、実装に付随する記録は `Refs` を使う |

`review-inspect --prs` は差分を照合し、適格な記録専用PRを `review_candidates` から外す。比較が確定できない場合は `scope.reason` を返して正式レビュー候補に残す。親は専用PRの現HEAD・受入条件・実行証拠を照合し、確認結果のJSONを `merge-knowledge --prs … --evidence-file verified.json --wait` に渡す。この入力では `acceptance` を `verified`、`execution` を `verified` または `not_required` とする。[記録専用PRの作成](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/skills/parent-session/references/workers.md#ナレッジ記録prの作成)、[専用マージの手順](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/skills/parent-session/references/review.md#記録専用prをマージする)

PR本文の `## 実行証拠` の直下には `json` ブロックを一つ置く。`head_sha` に実際に確認した完全HEADを入れる。実行を伴う受入は `status: passed`、実コマンド、終了値、結果を記録し、実行不要なら `head_sha` と `status: not_required` を使う。

```json
{
  "head_sha": "<40桁のPR_HEAD_SHA>",
  "status": "passed",
  "command": "<実行した再現コマンド>",
  "exit_code": 0,
  "result": "<現HEADで確認した測定結果と出力の参照>"
}
```

専用経路は `Knowledge library` のPR runにある検査artifactを、PR番号・現HEAD・最新の比較元・テスト用マージcommit・runとattemptまで照合してマージする。mainが動いたときは新しい比較元で検査を待つ。実装が混在した場合は、専用controllerの停止と未送信を確かめて予約を `transferred` とし、正式レビューへ引き継ぐ。マージ後は通常経路と同様にmain CIとIssue状態を確かめる。[記録専用CI](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/lib/README.md#ナレッジ記録専用prのci)、[記録専用の進行実装](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/review/knowledge_progression.py)、[監査ログの限定merge](Communication-Visibility-and-Audit-Logs)
