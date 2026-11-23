# 共有 Memory（`memory` skill）と AutoDream の仕組み

| 項目 | 内容 |
|---|---|
| **想定読者** | 開発者・運用者（「なぜ AI が記憶を自動 PR マージできるのか」「規則と観察の違い」を知りたい人間） |
| **検索キーワード** | `memory`, `shared_memory`, `AutoDream`, `ops-report memory`, `expected_sha256`, `STALE_DAYS`, `updateRefs`, `ci_scope`, `SUMMARY.md` |
| **正本ファイル** | [`.agents/skills/memory/SKILL.md`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/skills/memory/SKILL.md), [`.agents/ops/shared_memory/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/shared_memory/README.md), [`.agents/ops/shared_memory/schema.py`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/shared_memory/schema.py), [`.agents/ops/ops-report/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/ops-report/README.md) |

## このカテゴリの詳細ページ一覧（Pillar V）

| # | ページ | カバー範囲 | 状態 |
|---|---|---|---|
| 1 | **共有 Memory（`memory` skill）と AutoDream の仕組み**（このページ） | 設計思想、4 層 vs `ops-report` 隔離、機械検査、GraphQL 限定公開、AutoDream 定期保守 | ✅ 公開済 |
| 2 | [現行共有 Memory 要約カタログ（全25件・テーマ別）](Shared-Memory-Catalog) | 4 層 25 件＋`ops-report` 0 件をテーマ別 4 群（開発規律 / AI 協調 / WSL2・GPU・venv / 資産・Colab）で完全要約 | 📝 執筆予定 |

---

## 1. 設計思想：「memory は規則ではない」

共有 memory（`.agents/memory/`）は Claude・Codex・Gemini など全エージェントが共有する git 管理の経験知であり、目的は **「同じ落とし穴を踏まないこと」** と **「人間（ユーザー本人）に同じ指示を繰り返させないこと」** です。

```mermaid
stateDiagram-v2
    [*] --> Observed: "作業中に再利用可能な観察・人間判断を獲得"
    Observed --> Published: "shared_memory add (4条件+出典照合+機械検査)"
    Published --> Verified: "利用前JIT確認 (evidence照合 / last_verified更新)"
    Verified --> Published: "引き続き有効 (90日以内)"
    Published --> AutoDream: "定期保守 (05:00 JST / 168h+条件 or 即時条件)"
    AutoDream --> Consolidated: "重複統合・参照修復"
    Consolidated --> Published
    Published --> Promoted: "繰り返し効いた観察 -> AGENTS.md / skill / README へ昇格"
    Published --> Deleted: "反証・陳腐化・コードから自明化"
    Promoted --> Deleted: "昇格後はmemoryから削除 (git履歴が保険)"
    Deleted --> [*]
```

### 書込 4 条件と `decision/` の厳格な出典確認

1. **書込 4 条件**: ①再利用可能、②コード・README・skill・knowledge から自明でない、③作業進捗や状態ではない（進捗は Issue/PR）、④個人情報・トークン・メール・私的 URL/ID・マシン固有パスを含まない。
2. **「memory は規則ではない」**: 共有 memory は**検証待ちの観察**です。コードや README と食い違ったらコード・README が正本であり、矛盾・反証・固定観念化したエントリはためらわず削除します。
3. **人間本人の発言照合（`decision/`）**: 記録対象は**人間本人の指示・判断のみ**です。親エージェントの委任文や reviewer の指摘を人間の判断に読み替えません（人間と agent が同じ GitHub login を共有する制約があるため、login ではなく会話本文・合意コメントの引用・元 URL を照合します）。

---

## 2. 共有 4 層 vs `ops-report` 専用領域の完全隔離

| 項目 | 共有 memory（4 層） | `ops-report` 専用 memory |
|---|---|---|
| **配置** | `.agents/memory/{workflow,decision,environment,gotcha}/` ＋ `SUMMARY.md` | `.agents/memory/ops-report/`（`SUMMARY.md`, `index.md`, 観察ファイル） |
| **読み手** | 全エージェント（作業開始前に `SUMMARY.md` → 関係層 `index.md` → 該当件のみ JIT 読込） | 3 日周期の運用レポート全体調査のみ |
| **件数（2026-11-23）** | **25 件**（`workflow` 1 / `decision` 7 / `environment` 4 / `gotcha` 13） | **0 件**（「継続観察はまだない」） |
| **隔離契約** | `validate.py` が `ops-report` への参照・言及を拒否。AutoDream 対象 | AutoDream 対象外。`ops_memory.decisions` と連携し、完了レポート公開成功時のみ専用 PR 作成 |

---

## 3. スキーマ上限・検証期限・機械検査（`schema.py` / `validate.py`）

`2026-11-23` 時点の `shared_memory audit` では **`stale = 0`, `broken_citations = 0`, `problems = 0`** と健全です。

| 項目 | 上限・規則（`schema.py`） | 2026-11-23 実測 |
|---|---|---|
| `SUMMARY.md` 行数 / バイト | `80` 行 / `8,192` B | **40 行（50.0%） / 4,323 B（52.8%）** |
| 各層 `index.md` 件数 | `30` 件 / 層 | `1` / `7` / `4` / `13`（計 25 件） |
| 各エントリ行数 / `summary` 文字数 | `40` 行 / `160` 文字 | 全件 **16〜23 行（40〜57.5%）** |
| 検証期限（`STALE_DAYS`） | **90 日**超で要再検証 | 超過 **0 件** |
| 必須 frontmatter（8 項目） | `title`, `summary`, `applies_to`, `source`, `created`, `last_verified`, `evidence`, `citations`（`type` キー禁止） | 全件適合 |

- **機械検査（`validate.py`）**: YAML 重複キー禁止、秘匿・ローカル情報検出（email・トークン・秘密鍵・マシン固有のホームパス・`localhost` 等）、`citations` と本文相対リンクの実在・アンカー・コード内 `symbol` 照合、生成文書（`SUMMARY.md` / `index.md`）バイト一致。

---

## 4. 限定公開例外と CI 除外・AutoDream 定期保守

### 4.1 専用 CLI による限定公開例外（`publish.py` / `ci_scope.py`）
- `update` / `delete` は読込時の生バイト SHA-256 を `expected_sha256` に渡す楽観ロックを強制。
- 一時 worktree を作らず Git オブジェクトから `origin/main` を唯一の親とする 1 commit を構築し、PR 作成後に GitHub GraphQL `updateRefs` で `beforeOid` を単一トランザクション検証して即時 fast-forward（競合時は最大 3 回リトライ）。
- `.github/workflows/ci.yml` の `scope` ジョブが `shared_memory.ci_scope` で差分を照合し、4 層＋`SUMMARY.md` のみならフル CI をスキップ（実装ファイルや `ops-report` を含む差分は通常 CI 実行）。

### 4.2 AutoDream（毎日 05:00 JST systemd user timer）
- **発火条件**: ①即時条件（引用破損・90 日超・上限超・生成文書ずれ・`--force`）、または ②前回完了から **168 時間以上** かつ（`main` 10 commit 以上 または 共有 memory 3 commit 以上）。
- **4 フェーズ**: `Orient`（`origin/main` 固定）→ `Gather Signal`（audit・使用率 80% 超・重複候補・引用先変更・昇格候補検出）→ `Consolidate`（`ops-report` を除いた snapshot を隔離 read-only Codex `--profile memory_autodream` で統合計画化）→ `Prune & Index`（`expected_sha256` 付き一括公開・即時マージ）。
- **異常時**: 状態 JSON 破損時は原本退避のうえ停止（人間復旧待ち）。中断時は `pending_publication` で復帰照合します。
