### ナビゲーション
- **[Home（Wiki トップ）](Home)**
- **[横断用語集・検索の落とし穴](Glossary-and-Search-Traps)**

---

### I. `tennis_scene` 標準パイプライン
- [全体仕様・現行モデル総覧](Tennis-Scene-Pipeline-Overview)
- [変遷史・推論最適化 (FP16/Batch/TRT)](Tennis-Scene-History-and-Optimizations)
- [人物検出・2D姿勢・追跡・選別](Component-Person-Detection-and-Tracking)
- [人物モデル比較の概要（#2492）](Person-Model-Comparison-Overview)
  - [比較方法・疑似GT・計時](Person-Model-Comparison-Methods)
  - [人物検出・統合モデル ECPose](Person-Detector-and-ECPose-Comparison)
  - [Top-down 2D pose](Top-Down-Pose-Model-Comparison)
  - [人体メッシュ FastHMR / GVHMR](Body-Recovery-FastHMR-vs-GVHMR)
- [コート向き・人物対応・カメラ整合](Component-CourtSide-Association-Alignment)
- [3D三角測量・GVHMR・周辺ツール](Component-3D-Reconstruction-and-Tooling)

### II. コート検出 ＆ 3DGS合成データ
- [コート検出 概要・9フェーズ年表](Court-Detection-Overview)
- [モデル進化・SSL・DINOv3比較](Court-Model-Evolution-and-Backbones)
- [幾何後処理・#2190失敗・#2191動画共有](Court-Geometry-Postprocessing-and-Video-Shared)
- [3DGSアライメント・視点生成・SfM誤差](Synthetic-3DGS-Alignment-and-Generation)
- [スケーリング・多様性・全6ペア比較](Synthetic-Scaling-Diversity-and-Pair-Studies)
- [NHT描画契約・前景合成の限界](NHT-Rendering-and-Foreground-Compositing)

### III. ボール検出・平滑化・3D Refiner
- [ボール検出 概要・評価契約マップ](Ball-Detection-Overview)
- [2Dベースライン・明治適応 (#618/#935)](Ball-2D-Detector-Baseline-and-Domain-Adaptation)
- [2D Refiner廃止・3D Refiner転換](Ball-Refiner-2D-Failure-and-3D-Transition)
- [3D平滑化(LOESS)・LOVO 6方式評価](Ball-3D-Smoothing-and-Scene-Evaluation)
- [長系列 720p 5ch・X3D/mHC/MSDA探索](Ball-Long-Sequence-and-Architecture-Exploration)
- [データセット・注釈・#1476独立Test](Ball-Datasets-Annotation-and-Test-Contracts)

### IV. `parent-session` と AI 運用基盤
- [AI運用 全体像・モデル・人間関与](AI-Ops-Overview)
- [`parent-session` ライフサイクル](Parent-Session-Lifecycle)
- [親子Issue・補足・ops-report・着手判定](Issues-Adoption-and-Dispatcher)
- [ワーカー委任・外部待機・dsh/agy](Worker-Delegation-and-Waits)
- [正式レビュー・自動進行・Merge Gate](Review-and-Merge-Gate)
- [掲示板・可視化・監査ログ・限定例外](Communication-Visibility-and-Audit-Logs)
- [ホスト運用(`spin ops`)・復旧ガイド](Host-Ops-and-Recovery)

### V. 共有 Memory（`memory` skill）
- [共有MemoryとAutoDreamの仕組み](Shared-Memory-and-AutoDream)
- [現行共有Memoryカタログ (全25件)](Shared-Memory-Catalog)

### VI. 研究モデル・基盤リファレンス
- [研究モデル・基盤 入口](Research-and-Infra-Overview)
- [研究用3Dモデル (PLCS/BLCS/SLCS)](Research-Models-PLCS-BLCS-SLCS)
- [meiji_4cam マルチビュー ベンチマーク](Meiji-4cam-Benchmarks)
- [環境構築・16資産・OUTPUTS・D:/E:](Installation-Storage-and-Outputs)
- [`knowledge/` 実験基盤・注釈運用](Knowledge-Library-and-Annotation)
- [横断用語集・検索の落とし穴](Glossary-and-Search-Traps)

---

### 本体リポジトリ正本リンク
- [README.ja.md](https://github.com/Motoki0705/tennis-lab/blob/main/README.ja.md)
- [AGENTS.md](https://github.com/Motoki0705/tennis-lab/blob/main/AGENTS.md)
- [knowledge/summary.md](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/summary.md)
- [deployments.yaml](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/registry/deployments.yaml)
- [.agents/memory/SUMMARY.md](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/memory/SUMMARY.md)
