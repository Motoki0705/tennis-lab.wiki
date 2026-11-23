# AI 運用基盤 全体像・モデル配置・人間関与ポイント

| 項目 | 内容 |
|---|---|
| **想定読者** | 全員（`parent-session` と周辺 AI 自動運用の全体像・人間が介入すべき場面を把握する入口） |
| **検索キーワード** | `AGENTS.md`, `agents.conf`, `parent-session`, `dispatcher`, `ops-report`, `research-loop`, `XDG_STATE_HOME`, `needs-human`, `Sol`, `Astra`, `dsh` |
| **正本ファイル** | [`AGENTS.md`](https://github.com/Motoki0705/tennis-lab/blob/main/AGENTS.md), [`.agents/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/README.md), [`.agents/ops/lib/agents.conf`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/lib/agents.conf), [`.agents/skills/parent-session/SKILL.md`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/skills/parent-session/SKILL.md) |

## このカテゴリの詳細ページ一覧（Pillar IV）

| # | ページ | カバー範囲 | 状態 |
|---|---|---|---|
| 1 | **AI運用基盤 全体像・モデル配置・人間関与ポイント**（このページ） | 設計原則、`agents.conf` 固定値、`research-loop` 接続、XDG 状態地図、人間関与 6 場面 | ✅ 公開済 |
| 2 | [`parent-session` ライフサイクル（手動親 vs 自律親）](Parent-Session-Lifecycle) | `register` vs `agree`/`autonomous_decision`、補足待ち、`stop`/`handoff`、v2 完了受入、次回改善 | 📝 執筆予定 |
| 3 | [親子Issue規約・補足・運用レポート・自律着手](Issues-Adoption-and-Dispatcher) | 4 階層ラベル・`parent-evidence` 隔離、`issue-supplement`、`ops-report` & `triage`、`dispatcher.judgement` | 📝 執筆予定 |
| 4 | [ワーカー委任・外部待機・特殊実行経路（dsh / agy）](Worker-Delegation-and-Waits) | 単独/分割/複数担当、`agent_exec.sh`、`PARENT_RESULT`、`worker_monitor`（上限 3 回）、queue/Colab、`dsh` | 📝 執筆予定 |
| 5 | [正式レビュー・自動進行・Merge Gate・記録専用PR](Review-and-Merge-Gate) | 1 回原則と `#1863` 経緯、`progression` 状態遷移、自動修正（上限 3 回）、`AGENT_AUTO_MERGE`/`needs-human`、`merge-knowledge` | 📝 執筆予定 |
| 6 | [親間掲示板・可視化・監査ログと限定merge例外](Communication-Visibility-and-Audit-Logs) | `parent-board`（CLI/Web UI 8790/呼び鈴）、Herdr/`worker_status`/`progress-brief`、限定例外 4 系統、`worker_logs`/`decision_logs` | 📝 執筆予定 |
| 7 | [ホスト自動運用（`spin ops`）と症状別復旧ガイド](Host-Ops-and-Recovery) | systemd unit 一覧、`checkout_lock`/`git-sync`、`d_capacity` vs `storage_tier`、`worktree-cleanup` vs `cleanup`、復旧手順 | 📝 執筆予定 |

---

## 1. 設計原則と全体エコシステム

[`.agents/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/README.md) は 5 つの設計原則（**固めすぎない / 正本は 1 つ / memory は消去可能 / 既定コンテキストは小さく / 破壊的変更は積極的に**）を掲げ、Claude・Codex・`agy` すべてが同じ正本規約のもとで動作します。

```mermaid
flowchart LR
  Human["人間\n合意 / 提案採用 / needs-human解除 / host管理"]
  Report["ops-report (3日毎) & triage (毎日09:00)"]
  Disp["dispatcher (08:00/20:00判定 + 常駐supervisor)"]
  Parent["親セッション\nClaude / Codex / agy"]
  Worker["実装・調査ワーカー\nCodex Sol / 任意dsh"]
  Review["正式レビュー & Merge Gate\nSol固定 + 軽CI"]
  Logs["追記専用ログ & 共有Memory\n限定merge例外 4系統"]

  Human -->|"方向性採用"| Report
  Report -->|"作業Issue生成"| Disp
  Human -->|"直接指示・要件合意"| Parent
  Disp -->|"自律予約・起動"| Parent
  Parent -->|"run-worker / start-worker"| Worker
  Worker -->|"PR & PARENT_RESULT"| Parent
  Parent -->|"review-request / merge-knowledge"| Review
  Review -->|"merge & close"| Logs
  Parent -->|"worker_logs / decision_logs"| Logs
```

---

## 2. ロールと固定モデル設定（`agents.conf`）

呼び出し環境のローカル設定でモデルが黙って変わらないよう、自動運用と共通ランナー `agent_exec.sh` は [`.agents/ops/lib/agents.conf`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/lib/agents.conf) を正本として参照します。

| ロール / 用途 | モデル pin | effort / 備考 |
|---|---|---|
| **親セッション（既定）** | `claude-opus-5-5` | `xhigh`（手動親は Claude / Codex / `agy` を利用可） |
| **実装・調査ワーカー（既定）** | `gpt-6.2-sol` | 通常 `max`、自動 CI/gate 修正は `high`（明示選択 `gpt-5.6-sol`、継続許容 `gpt-6.1-sol`） |
| **正式レビュー（`fixed`）** | `gpt-6.2-sol` | `xhigh`（`#1863` で `select` 不採用・`fixed` 維持を決定後、Astra から現行 Sol へ移行） |
| **運用レポート（`ops-report`）** | `claude-opus-5-5`（親）＋ `gpt-6.1-sol`（`ops_scout`） | 親 `xhigh` / 調査子 `max` |
| **自律着手判定（`dispatcher.judgement`）** | `gpt-6.1-sol` | `xhigh`（毎日 08:00 / 20:00 JST） |
| **共有 Memory 定期統合（AutoDream）** | `gpt-6.2-sol` | `high`（毎日 05:00 JST、read-only 隔離） |
| **`agy` 補助ワークフロー** | `gemini-3.8-flash-high`（補足）/ `gemini-4-hydrogen-high`（引用探索） | `issue_supplement` / `citation_map` |
| **DeepSeek Harness（`dsh`）** | ユーザー明示指定時のみ | 別 wrapper `tools/dsh/run.sh`（最大 3 回試行） |

---

## 3. 人間が関与する 6 つのポイント一覧

自律運用と手動親の双方で、**人間が判断・操作する場面**は次の 6 分類に整理されます。

| 分類 | 具体的な場面・トリガー | 人間に求められる判断・操作 |
|---|---|---|
| **A. インフラ導入・権限設定** | 新規運用 unit の merge 後反映、Claude の他セッション受信許可、Web UI 常駐化、外部認証 | main checkout から `spin ops install` / `spin ops on <target>`・`loginctl enable-linger`。`~/.claude/settings.json` の `crossSessionInbound: "accept"` 明示了承。 |
| **B. 要件定義・合意・仕様変更** | 手動親の着手、親からの質問（`notify kind=question`）、受入条件の実質変更、`issue-supplement` 待機省略 | 人間の確定発言を提示（`agree --spec` の元発言）。待機省略は GitHub UI で `supplement:skipped` を手動付与。**Web 掲示板（`human`）の返信・スタンプは要件合意にならない。** |
| **C. `needs-human` による明示停止** | 親/子 Issue または PR に `needs-human` が付与された、`improvement-propose` が起票された | 自律着手・自動マージ・自動 CI 修正がすべて停止。論点を判断・回答し、条件を満たしたらラベル解除して再開。 |
| **D. レビュー・マージ制御** | `AGENT_AUTO_MERGE=1` の有効化判断、`parent_wait` 到達（`repair_limit` 3 回超過 / `ci_timeout` 6 時間超過 / `main_ci_failed` / `major` による仕様変更） | 自動マージ有効化の要否判断、未設定時の直接確認マージ、`repair_limit` 超過時の介入。 |
| **E. レポート・次回改善・研究ループ** | 3 日周期 `ops-report`、親終了時の `improvement-propose`、`research-loop` テーマ開始・終了 | **運用レポート**: 提案チェック（方向性採用のみ）や見送り理由・放置 PR 方針の記入。**研究ループ**: テーマの指標・評価条件・停止条件の合意と、収束後の close。 |
| **F. リソース・状態破損からの復旧** | D: 空き 20 GiB 未満（`d_capacity` exit 75）、`git-sync` `ops-code.blocked`、registry 欠落、ログ公開 `blocked` | D: 空き確保・VHDX 圧縮、main 修復後の `git-sync` 再実行（`ops-code.blocked` 手動削除禁止）、バックアップからの整合復元。 |

---

## 4. ローカル状態ディレクトリ地図（`XDG_STATE_HOME`）

実行状態の正本は `${XDG_STATE_HOME:-~/.local/state}/tennis-lab-agents/` 配下に役割別ディレクトリとして分離保存されます。

- `parent-sessions/`（`registry.json`, `parents/<repo_parent>.json`, `progressions/`, `evidence-issues/`, `publication-exits/`）
- `dispatcher/`（自律予約・候補・supervisor 状態）
- `board/board.sqlite3`（親間掲示板 schema v6）
- `herdr-labels/`（Herdr サイドバー同期）
- `logs/` / `ops-report/` / `git-sync/` / `cleanup/` / `worktree-cleanup/` / `shared-memory/` / `d-capacity/` / `ci-watch/`
