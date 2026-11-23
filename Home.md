# Tennis-Lab Wiki

同期済みの固定カメラ（3〜5台）のテニス動画から、コート座標系で選手の 3D 動作とボール軌道を再構成する研究リポジトリ **[Motoki0705/tennis-lab](https://github.com/Motoki0705/tennis-lab)** の、人間向け仕様・実験経緯・運用ガイドです。

> [!NOTE]
> **正本との関係（二重管理を避ける方針）**
> - コード・設定 YAML・数値データ・運用ルールの**正本は本体リポジトリ**（[`README.ja.md`](https://github.com/Motoki0705/tennis-lab/blob/main/README.ja.md)・[`knowledge/`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/summary.md)・[`.agents/`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/README.md)）にあります。
> - 本 Wiki は、正本の複製ではなく **「全体地図・なぜ現行構成に至ったかの実験史・意思決定の文脈・横断比較のハブ」** として日本語で体系化しています。
> - 外部利用者向けの 3 言語ドキュメントは本体リポジトリの [English](https://github.com/Motoki0705/tennis-lab/blob/main/README.md) / [日本語](https://github.com/Motoki0705/tennis-lab/blob/main/README.ja.md) / [简体中文](https://github.com/Motoki0705/tennis-lab/blob/main/README.zh-CN.md) を参照してください。

---

## 1. 目的別クイックナビ

| 知りたいこと | 最初に開くページ |
|---|---|
| パイプライン全体像と現行使用モデルを把握したい | [標準パイプライン全体仕様と現行モデル総覧](Tennis-Scene-Pipeline-Overview) |
| 環境構築・16 資産の入手・D:/E: ストレージ規約を知りたい | [環境構築・16資産ライセンス・出力規約・D:/E:階層](Installation-Storage-and-Outputs) |
| コート検出と 3DGS 合成データの詳細な実験過程を追いたい | [コート検出 概要・9フェーズ年表・現行構成](Court-Detection-Overview) |
| ボール検出・2D/3D Refiner・LOESS・長系列研究の詳細を追いたい | [ボール検出・再構成 概要と評価契約マップ](Ball-Detection-Overview) |
| `parent-session` のワークフローと人間が介入すべき場面を知りたい | [AI運用基盤 全体像・モデル配置・人間関与ポイント](AI-Ops-Overview) / [`parent-session` ライフサイクル](Parent-Session-Lifecycle) |
| 共有 memory に現在書かれている判断・落とし穴を一覧したい | [現行共有 Memory 要約カタログ（全25件・テーマ別）](Shared-Memory-Catalog) |
| 過去ノードや専門用語・評価指標の違いで混乱した | [横断用語集・表記揺れ索引・検索の落とし穴ガイド](Glossary-and-Search-Traps) |

---

## 2. 現行 `tennis_scene` 標準パイプライン 早見表

標準パイプラインは 20 ステージの明示 Component DAG（[`STANDARD_COMPONENTS`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/contracts.py)）で構成され、PLCS・BLCS・SLCS の研究用モデルは含まれません。

```mermaid
flowchart LR
    In["同期マルチビュー動画 (3-5台)"] --> Court["1. コート検出・校正\nb863df1f01f0 (frame 0 / video_shared)"]
    In --> Person["2. 人物検出・姿勢・追跡・選別\nCOCO DINO + ViTPose-H + StrongSORT++ + court_linking"]
    In --> Ball["3. ボール2D検出・LOESS平滑化\ni935 e9 (既定) / X3D+DPT (opt-in)"]
    Court --> Geom["4. 向き判定・人物対応・カメラ整合\ncourt_side + CLIP-ReID/MILP + camera_alignment"]
    Person --> Geom
    Ball --> Geom
    Geom --> Tri["5. 三角測量 + HMR2 -> GVHMR + 身体配置\nmotion_alignment"]
    Tri --> Out["6. SceneResult v2\n6種bool mask + 3種棄却コード"]
```

| 段階 | 主なコンポーネント | 現行採用モデル / 手法 | 採用重み / 根拠（正本: [`deployments.yaml`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/registry/deployments.yaml)） | 詳細ページ |
|---|---|---|---|---|
| **コート** | `court_detection` / `court_calibration` | DINOv3-B + DPT（`multiscale_depth3`、frame 0 固定 / opt-in `video_shared`） | `court_detection/multiscale_depth3/b863df1f01f0.ckpt`（※学習 run ノード未登録） | [Court 概要](Court-Detection-Overview) |
| **人物検出・姿勢** | `person_detection` / `person_pose_features` | COCO 事前学習 DINO 4scale Swin（全画面）+ ViTPose-H（非クリップ契約） | `dino/checkpoint0029_4scale_swin.pth` / `vitpose/vitpose-h-multi-coco.pth`（#964） | [人物検出・追跡](Component-Person-Detection-and-Tracking) |
| **追跡・選手選別** | `person_tracking` / `player_selection` | StrongSORT++ + pose/CLIP + AFLink + `court_linking`（コート滞在選別） | `person_tracking/AFLink_epoch20.pth`（※重み利用条件未確認・暫定使用） | [人物検出・追跡](Component-Person-Detection-and-Tracking) |
| **ボール検出・平滑** | `ball_detection` / `ball_points` | ConvNeXt-UNet（2ch MDD, T=8, 288×512）+ CPU 2次 LOESS（※opt-in: X3D/CSN+DPT T32） | `ball_detection/i935-mixed-ft-s42-epoch09.ckpt`（※根拠は廃止 `ball_refiner` 配下） | [Ball 概要](Ball-Detection-Overview) |
| **向き・対応・整合** | `court_side` / `player_association` / `camera_alignment` | 半回転仮説検定（`ball` 既定 / `player` 選択）+ CLIP-ReID + MILP（候補A） | `player_association/person_vit_clip_reid.pth`（#932, #933, #964, #2241, #2269） | [向き・対応・整合](Component-CourtSide-Association-Alignment) |
| **3D復元・配置** | `triangulation` / `hmr2_features` / `gvhmr` / `body_placement` | 重み付き DLT + HMR2 → GVHMR（`static_cam`）+ `motion_alignment` | `hmr2/epoch=10-step=25000.ckpt` / `gvhmr/gvhmr_siga24_release.ckpt`（非商用制約） | [3D復元・周辺ツール](Component-3D-Reconstruction-and-Tooling) |

> [!WARNING]
> **単発既定と一括本番構成の分岐に注意**: 単発の [`pipeline.yaml`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/configs/pipeline.yaml) は `court_side.evidence=ball`・ボール有効が既定ですが、複数クリップ一括 CLI（`run_video_batch`, #1752）の現行本番目標構成では `court_side.evidence=player`・ボール無効・DINO/ViTPose `fp16` を明示指定します。

---

## 3. 6大カテゴリ ページ地図（全30ページ）

> ステータス凡例: `✅ 公開済` / `📝 執筆予定`

### I. `tennis_scene` 標準パイプライン仕様とコンポーネント実験（5ページ）

| # | ページ | カバー範囲 | 状態 |
|---|---|---|---|
| 1 | [標準パイプライン全体仕様と現行モデル総覧](Tennis-Scene-Pipeline-Overview) | 20 ステージ DAG、現行 7 チェックポイント＋補助資産、`SceneResult v2` 契約・マスク体系 | 📝 執筆予定 |
| 2 | [`tennis_scene` 変遷史と推論最適化（FP16 / Batch / TRT）](Tennis-Scene-History-and-Optimizations) | 74 ノードの 8 フェーズ年表、Runtime 分離、`run_video_batch`、TensorRT 検証 | 📝 執筆予定 |
| 3 | [人物検出・2D姿勢・追跡・選手選別](Component-Person-Detection-and-Tracking) | COCO DINO vs #937 FT、ViTPose-H、StrongSORT++＋AFLink、`court_linking` | 📝 執筆予定 |
| 4 | [コート向き判定・人物対応・カメラ整合](Component-CourtSide-Association-Alignment) | `court_side`（ball/player/shared）、`player_association`（CLIP-ReID+MILP）、`camera_alignment` | 📝 執筆予定 |
| 5 | [3D三角測量・GVHMR身体配置・周辺ツール群](Component-3D-Reconstruction-and-Tooling) | 三角測量、`body_view_selection`、HMR2/GVHMR、`motion_alignment`、Review/Blender/PlayerView | 📝 執筆予定 |

### II. コート検出（Court Detection）＆ 3DGS合成データ 詳細実験史（6ページ）

| # | ページ | カバー範囲 | 状態 |
|---|---|---|---|
| 6 | [コート検出 概要・9フェーズ年表・現行構成](Court-Detection-Overview) | `b863` + `legacy` + `video_shared` 早見表、9 フェーズ変遷、主要判断ログ、未解決ギャップ 5 点 | 📝 執筆予定 |
| 7 | [コートモデル進化・SSL・DINOv3 バックボーン比較](Court-Model-Evolution-and-Backbones) | #524 SSL、#621 KP512、#867 `dd3a`→`b863` 逆転と来歴欠落、#983 S/S+/B/L・L4 スループット | 📝 執筆予定 |
| 8 | [コート幾何後処理・#2190失敗分析・#2191動画共有](Court-Geometry-Postprocessing-and-Video-Shared) | Hybrid PROSAC+LM、frame 0 固定、#2190 失敗と `legacy` 復元、#2191 共通 H・4-DoF drift、UI/設定 | 📝 執筆予定 |
| 9 | [3DGS アライメント・合成視点生成・外観・SfM誤差](Synthetic-3DGS-Alignment-and-Generation) | B00–B03 PR #836、#878 NHT RGB、`sfm_bounded` & canonical v3、SfM 1–3cm ドリフト、クレー変換 | 📝 執筆予定 |
| 10 | [合成データスケーリング・多様性・全6ペア比較](Synthetic-Scaling-Diversity-and-Pair-Studies) | #1350 D1–D6 契約、L4 一致＆耐久生成、#1343 非単調と A1/A2 中止、#1581 同群 vs 異群 6 ペア | 📝 執筆予定 |
| 11 | [NHT レンダリング契約と動的前景合成の限界](NHT-Rendering-and-Foreground-Compositing) | 非線形シェーダ・半透明ネット問題、3 種 prefix 近似（#1728）、主系からの分離状況 | 📝 執筆予定 |

### III. ボール検出・平滑化・3D Refiner 詳細実験史（6ページ）

| # | ページ | カバー範囲 | 状態 |
|---|---|---|---|
| 12 | [ボール検出・再構成 概要と評価契約マップ](Ball-Detection-Overview) | 6 フェーズ系統図、既定 `i935 e9` vs `pipeline_x3d_dpt` vs `video_batch`、6 系統評価比較禁止表 | 📝 執筆予定 |
| 13 | [2Dボール検出ベースラインと明治ドメイン適応](Ball-2D-Detector-Baseline-and-Domain-Adaptation) | #551/#579、#618 ConvNeXt+subpixel（scratch 却下）、正規化修正、#934→#935 e9 指標逆転 | 📝 執筆予定 |
| 14 | [2D Ball Refiner 廃止の経緯と 3D Refiner 転換](Ball-Refiner-2D-Failure-and-3D-Transition) | 2D MDN 過信・Source B (+46.3px)・安全 Bench 崩壊、2026-10-06 廃止、`ball_refiner_3d`（#1014/#1032） | 📝 執筆予定 |
| 15 | [ボール3D平滑化（LOESS）と凍結LOVO 6方式評価](Ball-3D-Smoothing-and-Scene-Evaluation) | `ball_points` v4 LOESS、凍結 `clip_000` 基盤、誤差分解、6 方式全敗と 2026-11-05 baseline 維持 | 📝 執筆予定 |
| 16 | [長系列 720p 5ch・X3D/CSN・mHC・MSDA 探索](Ball-Long-Sequence-and-Architecture-Exploration) | #986 I/O 工学、#1049 2 段 Query/Stress 脆弱性、#1514 T64、#1675 X3D/mHC、#1899 統制、#1859 効率化 | 📝 執筆予定 |
| 17 | [ボールデータセット・注釈・独立Test契約の現状](Ball-Datasets-Annotation-and-Test-Contracts) | v1→v4 / v3 移行、128f 共通パック＆Colab 再開、#1476 独立 Test 断絶、Chat バイアス、#1088/#988 注釈 | 📝 執筆予定 |

### IV. `parent-session` ワークフローと AI 運用基盤（7ページ）

| # | ページ | カバー範囲 | 状態 |
|---|---|---|---|
| 18 | [AI運用基盤 全体像・モデル配置・人間関与ポイント](AI-Ops-Overview) | 設計原則、`agents.conf` 固定値、`research-loop` 接続、XDG 状態地図、人間関与 6 場面一覧 | 📝 執筆予定 |
| 19 | [`parent-session` ライフサイクル（手動親 vs 自律親）](Parent-Session-Lifecycle) | `register` vs `agree`/`autonomous_decision`、補足待ち、`stop`/`handoff`、v2 完了受入、次回改善 | 📝 執筆予定 |
| 20 | [親子Issue規約・補足・運用レポート・自律着手](Issues-Adoption-and-Dispatcher) | 4 階層ラベル・`parent-evidence` 隔離、`issue-supplement`、`ops-report` & `triage`、`dispatcher.judgement` | 📝 執筆予定 |
| 21 | [ワーカー委任・外部待機・特殊実行経路（dsh / agy）](Worker-Delegation-and-Waits) | 単独/分割/複数担当、`agent_exec.sh`、`PARENT_RESULT`、`worker_monitor`（上限 3 回）、queue/Colab、`dsh` | 📝 執筆予定 |
| 22 | [正式レビュー・自動進行・Merge Gate・記録専用PR](Review-and-Merge-Gate) | 1 回原則と #1863 経緯、`progression` 状態遷移、自動修正（上限 3 回）、`AGENT_AUTO_MERGE`/`needs-human`、`merge-knowledge` | 📝 執筆予定 |
| 23 | [親間掲示板・可視化・監査ログと限定merge例外](Communication-Visibility-and-Audit-Logs) | `parent-board`（CLI/Web UI 8790/呼び鈴）、Herdr/`worker_status`/`progress-brief`、限定例外 4 系統、`worker_logs`/`decision_logs` | 📝 執筆予定 |
| 24 | [ホスト自動運用（`spin ops`）と症状別復旧ガイド](Host-Ops-and-Recovery) | systemd unit 一覧、`checkout_lock`/`git-sync`、`d_capacity` vs `storage_tier`、`worktree-cleanup` vs `cleanup`、復旧手順 | 📝 執筆予定 |

### V. 共有 Memory（`memory` skill）の仕組みと現行要約（2ページ）

| # | ページ | カバー範囲 | 状態 |
|---|---|---|---|
| 25 | [共有 Memory（`memory` skill）と AutoDream の仕組み](Shared-Memory-and-AutoDream) | 「観察であり規則でない」原則、4 層 vs `ops-report` 隔離、`schema.py` 上限/90 日/秘匿検査、GraphQL 公開、AutoDream | 📝 執筆予定 |
| 26 | [現行共有 Memory 要約カタログ（全25件・テーマ別）](Shared-Memory-Catalog) | 4 層 25 件＋`ops-report` 0 件をテーマ別 4 群（開発規律/AI 協調/WSL2・GPU・venv/資産・Colab）で要約 | 📝 執筆予定 |

### VI. 研究用 3D モデル・基盤リファレンス・横断用語集（4ページ）

| # | ページ | カバー範囲 | 状態 |
|---|---|---|---|
| 27 | [研究用3D推定モデル（PLCS・BLCS・SLCS）の現在地](Research-Models-PLCS-BLCS-SLCS) | 標準 pipeline 外の 3 モデル（330 ノード）の到達点・廃止系統・Pareto/物理損失/実 RGB 評価・次課題 | 📝 執筆予定 |
| 28 | [環境構築・16資産ライセンス・出力規約・D:/E:階層](Installation-Storage-and-Outputs) | CUDA 13.0/DINO 拡張/16 資産/Drive 復旧、`OUTPUTS.md` 4 root、D:/E: `storage_tier`・worktree 初期化 | 📝 執筆予定 |
| 29 | [`knowledge/` 実験知識ベースと注釈運用基盤](Knowledge-Library-and-Annotation) | 724 ノード管理・`registry/` 3 正本・`kg_query`/Web UI・Papers vs citation_map・`src.tasks.annotation` 2 系統 | 📝 執筆予定 |
| 30 | [横断用語集・表記揺れ索引・検索の落とし穴ガイド](Glossary-and-Search-Traps) | 全領域の用語対比、バージョン差、KG タグ分裂対策、初見者が踏む罠トップ 15 | ✅ 公開済 |

---

## 4. 現在の重要未解決課題（横断サマリ）

| 領域 | 不足している証拠・未解決の課題 |
|---|---|
| **Court** | `b863df1f01f0.ckpt` の学習来歴ノード欠落、収録分離した独立実画像テストでの精度と下流 E2E、単フレーム `clip` での部分コート棄却、`video_shared` の動的移動自動分割 |
| **Ball 2D / 3D** | `#1476` 独立テスト断絶（`#1514` 以降は同一 val のみ評価）、camera stress への頑健性、複数方式の別クリップ比較、`ball_refiner_3d` の未統合 |
| **人物・全体 E2E** | 独立した実写 3D 正解（Mocap 等）の不在、ダブルス（`players_per_side=2`）教師付き評価不在、`meiji_4cam` 全 69 clip GPU 本番未実行、TensorRT 5 エンジン統合不合格（`#2362` → `#2363`） |
| **研究モデル** | PLCS の高周波 jitter 抑制、BLCS の 128f 窓境界誤差と独立実 3D 一般化、SLCS の v2 dataset 再生成と固定テスト評価 |

---

## 5. 初見者がよく踏む「検索の落とし穴」トップ5（抜粋）

1. **現行ボール既定（`i935 e9`）の根拠は廃止トピック `ball_refiner/` にある** — `ball_detection/` だけ追うと採用根拠が見つかりません。
2. **現行コート既定（`b863df1f01f0.ckpt`）の学習 run ノードは `knowledge/nodes/court_detection/` に存在しない** — 来歴は `deployments.yaml` の注記と `paper/court_robustness/evidence/` にのみ残っています。
3. **`status: done` は「実験目標の達成」ではない** — 仮説棄却や負の知見も検証完了として `status: done` で記録されます。
4. **`parent register`（担当登録）だけでは作業開始できない** — 実行には人間の `agree` または自律の `autonomous_decision` が別に必須です（掲示板投稿や `ops-report` チェックは合意になりません）。
5. **共有 memory は「規則」ではなく「検証待ちの観察」である** — コード・README と食い違えばコードが正本です。

全 15 項目と用語対比表は **[横断用語集・表記揺れ索引・検索の落とし穴ガイド](Glossary-and-Search-Traps)** を参照してください。

---

## 6. Wiki の更新トリガー（ドリフト防止）

GitHub Wiki は本体リポジトリの CI 自動検証外にあるため、以下の正本更新をトリガーに該当ページを同期します。

| 本体リポジトリの変更イベント | 更新対象の Wiki ページ |
|---|---|
| `knowledge/registry/deployments.yaml` / `knowledge/summary.md` の変更 | `Home`、該当コンポーネント / 実験史ページ |
| `knowledge/registry/tasks.yaml` のトピック追加・`retired` 化 | `Home`、`Knowledge-Library-and-Annotation`、該当領域ページ |
| `docs/installation/*` / `OUTPUTS.md` / `storage_tier/config.toml` の変更 | `Installation-Storage-and-Outputs` |
| `.agents/skills/parent-session/` / `.agents/ops/` の契約変更 | Pillar IV 該当ページ、`Glossary-and-Search-Traps` |
| `shared_memory` / AutoDream の大規模整理や `ops-report` 観察の定着 | `Shared-Memory-and-AutoDream`、`Shared-Memory-Catalog` |
