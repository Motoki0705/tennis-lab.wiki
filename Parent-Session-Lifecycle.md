# `parent-session` ライフサイクル（手動親 vs 自律親）

| 項目 | 内容 |
|---|---|
| **想定読者** | 親Issueの引受・引継ぎ・全体受入を確認する人 |
| **検索キーワード** | `register`, `dispatcher accept`, `wait-supplement`, `agree`, `autonomous_decision`, `basis-revoke`, `handoff`, `workflow-report` |
| **正本ファイル** | [parent-session スキル](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/skills/parent-session/SKILL.md), [parent CLI](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/parent/README.md), [自律親の手順](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/skills/parent-session/references/dispatch.md) |

> ← [Pillar IV: AI 運用基盤 全体像・モデル配置・人間関与ポイントへ戻る](AI-Ops-Overview)

---

## 手動親と自律親の7フェーズ

親の担当世代は、実行・判断・配送の主体を特定する。継続時には `status` の担当、`phase`、停止理由、既存PRとワーカーを読み合わせ、最後に確認できた地点から進める。[担当と合意](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/skills/parent-session/references/ownership.md)

| フェーズ | 手動親（Claude / Codex / `agy`） | 自律親（`dispatcher`） |
|---|---|---|
| 入口・担当登録 | 指示を受けた本人が `register --summary` を実行する | 起動候補を予約し、起動した親が `dispatcher accept --input` で予約を受理する |
| 補足待ち・実行根拠 | 補足が `pending` なら `wait-supplement`。確定後、人間の発言を `agree` で保存する | 判定段階で補足待ちを保留する。着手可能な候補に固定した自律根拠を予約とともに受理する |
| 分割・委任 | 成果と依存を定め、直接作業するか `run-worker` で任せる | 正式な子と `launch_plan` を照合し、`start-worker` で予約する。実起動は supervisor が管理する |
| 調査・外部待機 | `wait-worker` の結果を読み、CLIが行った自動再開も含めて成果を確認する | 終了イベントを受けて `inspect-worker` と成果を読み、継続できる仕事を進める。待ちが残れば `workflow-report` に再開条件を書く |
| 親間連絡・進捗同期 | 掲示板で調整し、`sync` で親本文を更新する。人間へ判断が要る事項は `notify` で届ける | 現担当として同じ手段を用いる。終端や保留を supervisor へ返すときは `workflow-report` の返却JSONを使う |
| レビュー・マージ | 現HEADの証拠で `review-request` を出し、majorを確認して同じrunを続行する | 成果・受入を確認して同じレビュー経路を使う。CIや先行PR待ちでは残る作業を整理する |
| 完了受入・ログ公開 | `release --ended --spec completion.json` で全体受入を記録し、公開結果を確認する | `workflow-report --spec completion.json` で全体受入を記録し、supervisor が終了を照合する。公開ログの結果も確認する |

委任と待機は[ワーカー委任・外部待機](Worker-Delegation-and-Waits)、PRの照合は[正式レビューとMerge Gate](Review-and-Merge-Gate)、通知と公開ログは[親間掲示板・可視化・監査ログ](Communication-Visibility-and-Audit-Logs)に対応する。

## 担当と実行根拠の遷移

図の状態名は担当・補足・実行根拠を重ねた概念表示。ローカルの担当 `status` と、証拠から算出する `phase` は個別に確認する。自律経路では着手判定が実行根拠を先に記録し、親は受理時に現行の根拠を照合する。[担当CLIの実装](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/parent/session.py)、[dispatcherの予約契約](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/dispatcher/README.md#担当実行枠中断復旧)

```mermaid
stateDiagram-v2
  [*] --> Unassigned
  Unassigned --> Active_Manual: register
  Active_Manual --> Wait_Supplement: wait-supplement
  Wait_Supplement --> Active_Manual: 補足状態を再取得
  Active_Manual --> Basis_Ready: agree
  Unassigned --> Reserved_Auto: 着手判定で根拠を記録し予約
  Reserved_Auto --> Active_Auto: dispatcher accept
  Active_Auto --> Basis_Ready: 自律根拠を照合
  Basis_Ready --> Basis_Revoked: basis-revoke
  Basis_Revoked --> Basis_Ready: 新しい実行根拠を確認
  Basis_Ready --> Handoff_Pending: handoff
  Handoff_Pending --> Active_Manual: handoff --accept
  Basis_Ready --> Ended: release --ended または workflow-report 完了
  Basis_Ready --> Released_Forced: 担当の強制解除
  Reserved_Auto --> Released_Forced: 未受理予約の取消
```

## 担当登録と実行根拠

- `register --summary` は現セッションと担当世代を記録する。Herdrに表示する要約は幅24桁以内で現在の作業を示し、焦点が移ったら `summary --text` で更新する。[担当と合意](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/skills/parent-session/references/ownership.md)
- `agy` の担当登録と引継ぎ受領は `.agents/ops/herdr_labels/agy-parent.sh` で開いた対話ルートから行う。ホストの `run_command` を使い、前景TUIの祖先、会話ロック、ルート会話と実行trajectoryが一致することをCLIが確かめる。dispatcher の開発親の自律起動は Claude の経路を使う。[agyの手動親](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/parent/README.md#agyの手動親)、[手動親ランチャー](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/herdr_labels/README.md#agyの手動起動と表示)
- 手動の `agree --spec` は目的・範囲・期待動作・受入条件と、人間の確定発言原文 `human_confirmation` を記録する。レポート採用案は `receive-proposal` で出典を結び、その案について確定した要件を合意する。終了時改善から取り出した親は `agree --improvement-approval` で人間の専用判断IDを参照する。[担当と合意](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/skills/parent-session/references/ownership.md)
- 自律の `autonomous_decision` は判定で確認した目的・範囲・期待動作・受入条件と根拠、判定時の入力を持つ。CLIの `basis-record` と着手判定は同じ記録処理を使う。候補の鮮度と担当世代を照合して実行し、記録上も自律判断のまま扱う。[実行根拠の実装](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/parent/execution.py)、[採用・自律着手の流れ](Issues-Adoption-and-Dispatcher)

> [!IMPORTANT]
> 担当登録で確定するのは作業の責任主体。分割・委任を進めるには、現在のIssueに対して有効な要件合意または自律の実行根拠を確認する。

## 要件変更・停止・引継ぎ

| 観測・判断 | 操作と照合 |
|---|---|
| 本文や追加コメントが変わった | `input_changes` を手掛かりに原文を読む。目的・範囲・受入・権限が実質的に変わる場合は合意を更新し、影響範囲を再検証する |
| 要件を確認している | `checking` を記録する。既存の有効な合意は維持される |
| 人間が親全体の実行根拠を取り消した | `basis-revoke --reason-file` で根拠の取消しを記録する |
| 特定Issue全体を保留する | `stop` で理由・影響・再開条件を保存する。解除は `resume`。複数担当のうち一人の停止は `stop-worker` を使う |
| 担当を交代する | 前任が `handoff --note-file` に受入の達成・未達、PRと確認版、停止・回収状況、次の作業を書く。後任が同じIssueで `handoff --accept --note-file` を実行し、新しい世代の `status` を読む |
| 前任が異常終了した | 担当指定と停止の証拠を確認し、`handoff --accept --recover --note-file` で受領する |

引継ぎの公開メモには、Issue・PRの参照と次の操作に必要な事実を載せる。セッションIDや私的なrunパスはローカルの記録で照合する。[引継ぎの正本](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/skills/parent-session/references/ownership.md#引継ぎ)、[症状別復旧](Host-Ops-and-Recovery)

## 全体受入と次回改善

1. マージ済みPR・対象Issue・マージ後確認・未終了ワーカーを照合する。取消の理由と引継ぎ先、ログの `saved_to_main` も確認する。
2. `status.completion.requirements` の `available` と `basis_ref` を読み、`criteria` の全IDを `acceptance` に一度ずつ入れる。未確認は `unverified`、未達は `unmet` と記録し、全件が `met` かつ `remaining_required` が空になったら完了入力を作る。
3. `schema_version: 2` の入力に、条件ごとの証拠、検証済みの機械記録コメントURLの配列 `evidence`、追加成果物の `artifacts`、改善確認の `improvements` を入れる。マージ済みPRはCLIが成果物に加える。解決済みの質問は `resolves` で指す。
4. 入力をJSONファイルに保存し、手動親は `release --ended --spec completion.json`、自律親は `workflow-report --spec completion.json` へファイルパスを渡す。完了通知の公開を照合し、手動ではCLIが担当を終了する。自律では受入の記録と返却された4キーのJSONを supervisor が照合して終了を確定する。受入前の自律親は `waiting` または `failed` を理由・再開条件とともに報告する。

[記録と終了](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/skills/parent-session/references/finish.md)、[入力ファイルの読み取り](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/parent/cli_impl.py)、[完了入力の検査](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/parent/completion.py)

次回の独立した改善は `improvement` で候補を記録し、完了入力の `improvements` で全候補を参照する。候補が空の場合も `reviewed: true, candidates: []` として確認を記録する。当初の未達は今回の `remaining_required` に残す。

提案を具体化して `improvement-propose` を実行すると、`issue:proposal` と `needs-human` を付けた提案Issueを作る。元発言・出典・対象revisionを `improvement-decide` に保存し、人間の取り出し指示後に `improvement-extract` で承認分を新しい親へ移す。作成から7日経過した未取り出しのopen提案は、日次の `improvement-expire` が `not_planned` で閉じる。元親は今回の受入で終了し、次回改善の判断は提案側で待つ。[次回改善](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/skills/parent-session/references/finish.md#次回改善)、[提案の期限](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/parent/README.md#改善提案の期限)

## 状態と証拠の所在

| 確認する事実 | 保存先 |
|---|---|
| 要件・正式な親子関係・PRのマージ | GitHubの作業IssueとPR |
| 現担当・世代・委任 | ローカルの `parent-sessions/registry.json` と `parents/<親キーのダイジェスト>.json`。担当変更と掲示板配送は共通の `ownership` fenceで直列化する |
| 合意・実行根拠・受入に使う機械イベント | 親ごとの証拠用Issue |
| 終了・引継ぎに伴うログ公開の残件 | 親状態の `publication-exits/` にあるcheckpoint。公開結果と再開先を照合できる |

[親状態の正本](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/parent/README.md#責務と状態の正本)、[終了時のログ公開](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/worker_logs/README.md#続行一括回収終了checkpoint)
