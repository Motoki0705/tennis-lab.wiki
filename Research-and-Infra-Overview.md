# 研究用 3D モデル・基盤リファレンス・横断用語集（入口）

| 項目 | 内容 |
|---|---|
| **想定読者** | 研究用モデル（PLCS/BLCS/SLCS）の現在地・環境構築・ストレージ階層・`knowledge/` 運用・用語集を参照したい全員 |
| **検索キーワード** | `PLCS`, `BLCS`, `SLCS`, `installation`, `OUTPUTS.md`, `storage_tier`, `knowledge`, `kg_query`, `annotation`, 用語集, 落とし穴 |
| **正本ファイル** | [`knowledge/summary.md`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/summary.md), [`knowledge/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/README.md), [`docs/installation/README.ja.md`](https://github.com/Motoki0705/tennis-lab/blob/main/docs/installation/README.ja.md), [`src/tasks/OUTPUTS.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/OUTPUTS.md), [`.agents/ops/storage_tier/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/storage_tier/README.md) |

## このカテゴリの詳細ページ一覧（Pillar VI）

| # | ページ | カバー範囲 | 状態 |
|---|---|---|---|
| 1 | **研究用 3D モデル・基盤リファレンス・横断用語集**（このページ） | 本カテゴリの俯瞰と各ページへのジャンプ | ✅ 公開済 |
| 2 | [研究用3D推定モデル（PLCS・BLCS・SLCS）の現在地](Research-Models-PLCS-BLCS-SLCS) | 標準 pipeline 外の 3 モデル（計 330 ノード）の到達点・廃止系統・Pareto/物理損失/実 RGB 評価・次課題 | ✅ 公開済 |
| 3 | [環境構築・16資産ライセンス・出力規約・D:/E:階層](Installation-Storage-and-Outputs) | CUDA 13.0/DINO 拡張/16 資産/Drive 復旧、`OUTPUTS.md` 4 root、D:/E: `storage_tier`・worktree 初期化 | ✅ 公開済 |
| 4 | [`knowledge/` 実験知識ベースと注釈運用基盤](Knowledge-Library-and-Annotation) | 725 ノード管理・`registry/` 3 正本・`kg_query`/Web UI・Papers vs `citation_map`・`src.tasks.annotation` 2 系統 | ✅ 公開済 |
| 5 | [横断用語集・表記揺れ索引・検索の落とし穴ガイド](Glossary-and-Search-Traps) | 全領域の用語対比、バージョン差、KG タグ分裂対策、初見者が踏む罠トップ 15 | ✅ 公開済 |
| 6 | [meiji_4cam マルチビュー ベンチマーク](Meiji-4cam-Benchmarks) | 69クリップの v1/v2 と代表6クリップの人物評価v1、データ仕様・モデル適用・学習データの照合 | ✅ 公開済 |

---

## 各領域のひとこと要約

- **研究用 3D モデル（PLCS / BLCS / SLCS）**: いずれも現行 `tennis_scene` 標準パイプラインには非搭載です。PLCS（123 ノード）・BLCS（68 ノード）は単一対象 `single_object` / `physical_v1` のみを維持し旧多人数・残差補正・`camera_view_v2` 系統を廃止済み。SLCS（139 ノード）は実 RGB 寄与を確認しつつも頑健性未達で固定 test 温存中です。
- **環境構築・出力・ストレージ**: Linux x86-64 / WSL2 + CUDA 13.0.88 + `uv sync --locked` + DINO CUDA 拡張ビルド＋16 資産配置が前提。論理パスは `OUTPUTS.md` の 4 root、物理配置は D:（作業実体）と E:（`/mnt/wsl/tennis-data` 正本ミラー）を `storage_tier` で管理します。
- **`knowledge/` と注釈基盤**: 16 トピック 725 ノードを `1 run = 1 ノード` で管理し、`kg_query.py` と Web UI で横断検索できます。`src.tasks.annotation` は Web 取得キャンペーン（現在 ball/frames のみ production 対応）とローカル動画白紙注釈自動継続（`LocalAnnotationController`）の 2 系統を提供します。
- **横断用語集・検索の落とし穴**: 過去の実験ノードや AI 運用ログを読む際の罠トップ 15 と用語対比表を [横断用語集・表記揺れ索引・検索の落とし穴ガイド](Glossary-and-Search-Traps) に集約しています。
