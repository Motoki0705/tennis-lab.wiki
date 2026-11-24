# 親子Issue規約・補足・運用レポート・自律着手

| 項目 | 内容 |
|---|---|
| **想定読者** | 課題の起票・提案採用・自律着手の判断を追う人 |
| **検索キーワード** | `issue:parent`, `issue:child`, `parent-evidence`, `wait-supplement`, `ops-report`, `triage`, `startable`, `human_hold`, `research-loop` |
| **正本ファイル** | [親子Issue規約](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/issues/README.md), [親本文の補足](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/issue_supplement/README.md), [ops-report](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/ops-report/README.md), [dispatcher](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/dispatcher/README.md) |

> ← [Pillar IV: AI 運用基盤 全体像・モデル配置・人間関与ポイントへ戻る](AI-Ops-Overview)

---

## 課題から自律着手まで

```mermaid
flowchart TD
  Report["ops-report / 08:00 JSTに3日周期を判定"]
  Adopt["人間が提案の方向性を選ぶ"]
  Triage["triage / 毎日09:00 JST"]
  Direct["手動起票"]
  Issue["作業Issueを起票または再利用"]
  Supplement["対象の親を issue-supplement.yml で補足"]
  Gemini["Gemini Writerと独立したVerifier"]
  Judge["dispatcher.judgement / 08:00と20:00 JST"]
  Evidence["証拠用Issueに保留理由と再開条件を記録"]
  Supervisor["supervisorが有効候補の予約・起動を管理"]

  Report --> Adopt --> Triage --> Issue
  Direct --> Issue
  Issue -->|"補足の対象"| Supplement --> Gemini -->|"状態を確定"| Judge
  Issue -->|"補足の対象外または確定済み"| Judge
  Judge -->|"着手可能な候補"| Supervisor
  Judge -->|"保留判定"| Evidence
```

レポート採用、作業Issueの成立、実行根拠の確定はそれぞれ別の記録を持つ。手動で受ける場合は [親セッションの実行根拠](Parent-Session-Lifecycle)を確認する。[採用提案の自動Issue化](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/ops-report/README.md#採用提案の自動issue化)、[半日周期とsupervisor](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/dispatcher/README.md#半日周期とsupervisor)

## 階層ラベルと親子関係

| ラベル | 役割と本文で確認する項目 |
|---|---|
| `issue:parent` | 目的・背景、全体のスコープ、全体方針・合意事項、全体の完了条件、子タスクのチェックリスト、進捗概要、依存関係・進め方。人間の判断が必要な未決事項があれば記す |
| `issue:child` | 冒頭の親issue参照、このタスクの目的、具体的な変更内容・対象範囲、対象外、依存関係、作業状況・停止事項、Acceptance checklist。各条件に文脈、下流への影響、検証方法・証拠を添える |
| `issue:standalone` | 正式な親・子を持たない単独作業。手動起票にはバグ・機能・調査の各テンプレートを使える。triageで生成する本文は子と同じ具体的な必須節とAcceptanceを持ち、親参照を省く |
| `issue:proposal` | 終了時の改善候補を載せる容器。専用の候補・判断・取り出しの書式を使い、承認分を別の親Issueへ移す |

親と子を兼ねるIssueは両方の役割と必須節を持つ。正式なsub-issue関係を作り、子のタイトル・冒頭の親参照・親のチェックリストを揃える。未分割の親は「未分割（子issue未作成）」を使う。draft生成は `PYTHONPATH=.agents/ops .venv/bin/python -m issues render --spec`、既存Issueの関係・ラベル・本文の点検は `python -m issues check --issue` が入口。[本文とチェックリストの正本](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/issues/README.md#本文)、[整合検査のCLI](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/issues/README.md#cliと整合検査)

取消の子は理由と残作業の行き先を記して `closed/not_planned` にし、親の一覧には未チェックの `（取消）` を残す。重複は `duplicate` も使える。自律親はワーカーの終了も照合し、`record-cancellation` で根拠を残す。達成済みとしてチェックするのは `closed/completed` を確認した子。[子の進捗規約](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/issues/README.md#子タスク一覧と進捗の更新)、[自律親の完了報告](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/skills/parent-session/references/dispatch.md)

> [!IMPORTANT]
> `parent-evidence` は合意・判定・検証などの機械記録を保存する専用Issue。ラベルまたは本文先頭のマーカーで識別し、open/closedや役割ラベルの誤付与にかかわらず、`issues` の作業取得、dispatcherの候補、ops-report・triageの作業集計、`project_progress` の登録対象から除外する。証拠はコメントのpermalinkから読める。

[証拠用Issueの除外境界](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/issues/README.md#証拠用issueの除外)、[記録先の使い分け](Communication-Visibility-and-Audit-Logs)

## Geminiによる親本文の補足

`ISSUE_SUPPLEMENT_ENABLED_SINCE` を有効化の基準にし、現在 `issue:parent` が付いていて作成日時が基準以降のIssueを選ぶ。終了時改善の承認snapshotから取り出した親と改善提案は対象外。対象判定と確定ラベルの読み取りは `issues.supplement_state` に集約する。[親issueの補足追加状態](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/issues/README.md#親issueの補足追加状態)

| 対象親の状態 | GitHub上の手掛かりと進め方 |
|---|---|
| `pending` | 確定ラベルが無い状態。手動親は `wait-supplement`、dispatcherは `human_hold` で確定を待つ |
| `done` | `supplement:done`。補足検証済みの本文を用いる。補足不要で検証を通った場合は原文のまま確定する |
| `failed` | `supplement:failed`。原文で確定する |
| `skipped` | `supplement:skipped`。待たずに進めると人間が決めた場合に手動で付けられる。既存の実行根拠を検出したworkflowもこのラベルで確定する |

Writerは本文への挿入指示を生成する。コードが原文を保った状態で補足を組み立て、別会話のVerifierが出典と意味を確かめる。書き込み側は最新の本文・編集履歴・合意状態を再取得し、一致した版へ反映する。元の要件と補足の出所を見分けられるようにし、編集や合意と競合した場合は確定状態とrunを照合する。[補足workflowの処理と責務](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/issue_supplement/README.md#処理と責務)、[issue-supplement.yml](https://github.com/Motoki0705/tennis-lab/blob/main/.github/workflows/issue-supplement.yml)

## レポート・triage・着手判定の周期

| 経路 | 予定と判断 |
|---|---|
| `ops-report` | 毎日08:00 JSTに `report --if-due` を起動し、固定した初回時刻から72時間ごとの予定回を判定する。未完了なら確認済みの範囲を `incomplete` として部分公開できる。同じ回・同じIssueから再開し、専用memoryの保存は完了公開後に進む |
| `triage` | 毎日09:00 JST。openの完了レポートの採用チェックを読み、既存作業の再利用・新規Issue化・親への引渡し・理由付き保留を選ぶ |
| `dispatcher.judgement` | 毎日08:00・20:00 JST。作業Issueと出典を読み、形と可否を確認して候補を生成する。supervisorが担当条件と空き枠を照合して起動する |

人間のチェックが確定するのは**提案の方向性の採用**。具体的な要件合意は担当親の手順で記録する。放置PRの提案は「継続」「rebaseして仕上げ」「close」から一つを選ぶ。見送りは人間が理由を記したときに記録し、未チェックで理由未記入なら未判断として扱う。[提案ID・チェック・triage](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/ops-report/README.md#提案idチェックtriage)、[予定と状態](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/ops-report/README.md#予定と状態)

## 自律着手の判定と研究テーマ

1. 機械検査が正式な既存子、親関係の欠落、`needs-human`・停止・補足待ち・`checking`・既存の人間合意、既存担当・assignee・委任・PR、未充足の先行依存を確認する。
2. 読み取り専用の判定agentは目的・範囲・期待動作・受入条件を確定できるか検討し、`startable` や `human_hold` などを理由とともに返す。機械的な阻害条件がある対象を `startable` にした場合は、書き込み前にその判定runを止める。
3. 着手候補は現在の入力を照合して自律根拠を記録する。保留判定の理由・確認事実・不足情報・再開条件は対象の証拠用Issueに残る。候補が有効でも枠が埋まっていればsupervisorが待機させ、予約・起動前に鮮度を確認する。

[判断結果と保留コメント](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/dispatcher/README.md#判断結果と保留コメント)、[担当・実行枠・中断復旧](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/dispatcher/README.md#担当実行枠中断復旧)

`research-loop` では研究テーマが親、調査・選定・実験・考察（survey / select / experiment / discuss）の1サイクルが子になる。開始前に人間と目標指標・splitやseed数を含む評価条件・停止条件を合意し、本文へ固定する。AIはその条件でサイクルを進め、評価条件の変更は再合意する。実測はknowledgeに保存し、停止条件を満たしたら報告して人間がテーマをcloseする。[research-loop スキル](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/skills/research-loop/SKILL.md)、[知見と注釈の基盤](Knowledge-Library-and-Annotation)
