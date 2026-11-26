# Tennis-Lab Wiki

同期済みの固定カメラ（3〜5台）のテニス動画から、コート座標系で選手の 3D 動作とボール軌道を再構成する研究リポジトリ **[Motoki0705/tennis-lab](https://github.com/Motoki0705/tennis-lab)** の、人間向け仕様・実験経緯・運用ガイドです。

> [!NOTE]
> - コード・設定 YAML・数値・運用ルールの**正本は本体リポジトリ**（[`README.ja.md`](https://github.com/Motoki0705/tennis-lab/blob/main/README.ja.md)・[`knowledge/`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/summary.md)・[`.agents/`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/README.md)）にあります。
> - 外部利用者向けの 3 言語ドキュメントは [English](https://github.com/Motoki0705/tennis-lab/blob/main/README.md) / [日本語](https://github.com/Motoki0705/tennis-lab/blob/main/README.ja.md) / [简体中文](https://github.com/Motoki0705/tennis-lab/blob/main/README.zh-CN.md) を参照してください。

---

## 1. 現行 `tennis_scene` 標準パイプライン

標準パイプラインは 20 ステージの明示 Component DAG（[`STANDARD_COMPONENTS`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/contracts.py)）で構成され、PLCS・BLCS・SLCS の研究用モデルは含まれません。**各ノードをクリックすると該当コンポーネントの詳細ページへ移動します。**

```mermaid
flowchart TB
    Input(["同期マルチビュー動画 3-5台"])

    subgraph SG_COURT["コート系"]
        S01["1. court_detection\nDINOv3-B+DPT b863 / frame 0 or video_shared"]
        S02["2. court_calibration\nfit_planar_camera ピンホール校正"]
        S01 --> S02
    end

    subgraph SG_PERSON["人物検出・姿勢・追跡・選別系"]
        S03["3. person_detection\nCOCO DINO 4scale Swin 全画面"]
        S04["4. person_pose_features\nViTPose-H 非クリップ2D姿勢"]
        S05["5. person_appearance_features\nCLIP-ReID ViT-B/16 1280d"]
        S06["6. person_tracking\nStrongSORT++ + pose/CLIP + AFLink"]
        S07["7. player_selection\ncourt_linking コート滞在選別"]
        S08["8. pose_estimation\n採用選手pose抽出整列"]
        S03 --> S04 --> S05 --> S06 --> S07 --> S08
    end

    subgraph SG_BALL["ボール2D系"]
        S09["9. ball_detection\nConvNeXt-UNet i935 e9 / opt-in X3D+DPT"]
        S10["10. ball_points\n動きコンセンサス + CPU 2次LOESS"]
        S09 --> S10
    end

    subgraph SG_GEOM["多視点幾何・対応・整合系"]
        S11["11. court_side\n半回転仮説検定 ball既定 / player選択"]
        S12["12. player_association\n足元幾何 + CLIP-ReID + MILP 案A"]
        S13["13. camera_alignment\n体幹4点+ball 絶対幾何検証ゲート"]
        S11 --> S12 --> S13
    end

    subgraph SG_3D["3D三角測量・身体復元・統合系"]
        S14["14. player_triangulation\n重み付きDLT COCO17 3D骨格"]
        S15["15. ball_triangulation\n重み付きDLT + 65m/s速度ゲート"]
        S16["16. body_view_selection\n1選手1視点決定・区間分割"]
        S17["17. hmr2_features\nHMR2.0 1024d特徴抽出"]
        S18["18. gvhmr\nbarrier後単一ロード static_cam SMPL-X"]
        S19["19. body_placement\nmotion_alignment 3D配置・yaw最適化"]
        S20["20. scene_assembly\nSceneResult v2 + 6mask + 3棄却コード"]
        S16 --> S17 --> S18 --> S19
        S14 --> S19
        S14 --> S20
        S15 --> S20
        S19 --> S20
    end

    Input --> S01
    Input --> S03
    Input --> S09

    S02 --> S07
    S02 --> S11
    S02 --> S12
    S02 --> S13
    S07 --> S11
    S07 --> S12
    S08 --> S13
    S10 --> S11
    S10 --> S13

    S13 --> S14
    S13 --> S15
    S13 --> S16
    S08 --> S14
    S12 --> S14
    S10 --> S15
    S12 --> S16

    click S01 "https://github.com/Motoki0705/tennis-lab/wiki/Court-Detection-Overview" "コート検出の概要・実験史へ"
    click S02 "https://github.com/Motoki0705/tennis-lab/wiki/Component-CourtSide-Association-Alignment" "コート校正・向き・対応・整合の詳細へ"
    click S03 "https://github.com/Motoki0705/tennis-lab/wiki/Component-Person-Detection-and-Tracking" "人物検出・追跡の詳細へ"
    click S04 "https://github.com/Motoki0705/tennis-lab/wiki/Component-Person-Detection-and-Tracking" "ViTPose-H・非クリップ契約の詳細へ"
    click S05 "https://github.com/Motoki0705/tennis-lab/wiki/Component-Person-Detection-and-Tracking" "CLIP-ReID 特徴抽出の詳細へ"
    click S06 "https://github.com/Motoki0705/tennis-lab/wiki/Component-Person-Detection-and-Tracking" "StrongSORT++・AFLink 追跡の詳細へ"
    click S07 "https://github.com/Motoki0705/tennis-lab/wiki/Component-Person-Detection-and-Tracking" "court_linking 選手選別の詳細へ"
    click S08 "https://github.com/Motoki0705/tennis-lab/wiki/Component-Person-Detection-and-Tracking" "採用選手pose整列の詳細へ"
    click S09 "https://github.com/Motoki0705/tennis-lab/wiki/Ball-Detection-Overview" "ボール検出の概要・実験史へ"
    click S10 "https://github.com/Motoki0705/tennis-lab/wiki/Ball-Detection-Overview" "ball_points LOESS 平滑化の概要へ"
    click S11 "https://github.com/Motoki0705/tennis-lab/wiki/Component-CourtSide-Association-Alignment" "court_side 半回転判定の詳細へ"
    click S12 "https://github.com/Motoki0705/tennis-lab/wiki/Component-CourtSide-Association-Alignment" "player_association MILP の詳細へ"
    click S13 "https://github.com/Motoki0705/tennis-lab/wiki/Component-CourtSide-Association-Alignment" "camera_alignment 検証ゲートの詳細へ"
    click S14 "https://github.com/Motoki0705/tennis-lab/wiki/Component-3D-Reconstruction-and-Tooling" "人物3D三角測量の詳細へ"
    click S15 "https://github.com/Motoki0705/tennis-lab/wiki/Component-3D-Reconstruction-and-Tooling" "ボール3D三角測量の詳細へ"
    click S16 "https://github.com/Motoki0705/tennis-lab/wiki/Component-3D-Reconstruction-and-Tooling" "body_view_selection の詳細へ"
    click S17 "https://github.com/Motoki0705/tennis-lab/wiki/Component-3D-Reconstruction-and-Tooling" "HMR2 特徴抽出の詳細へ"
    click S18 "https://github.com/Motoki0705/tennis-lab/wiki/Component-3D-Reconstruction-and-Tooling" "GVHMR 身体復元の詳細へ"
    click S19 "https://github.com/Motoki0705/tennis-lab/wiki/Component-3D-Reconstruction-and-Tooling" "body_placement (motion_alignment) の詳細へ"
    click S20 "https://github.com/Motoki0705/tennis-lab/wiki/Tennis-Scene-Pipeline-Overview" "SceneResult v2・全体契約の詳細へ"
```

| 段階 | 現行採用モデル / 手法 | 採用重み（正本: [`deployments.yaml`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/registry/deployments.yaml)） | 詳細ページ |
|---|---|---|---|
| **コート** | DINOv3-B + DPT（`multiscale_depth3`, frame 0 / `video_shared`） | `court_detection/multiscale_depth3/b863df1f01f0.ckpt`（※学習ノード未登録） | [コート検出 概要](Court-Detection-Overview) |
| **人物・姿勢・追跡** | COCO DINO + ViTPose-H + CLIP-ReID + StrongSORT++ + `court_linking` | `dino/checkpoint0029_4scale_swin.pth`, `vitpose-h`, `AFLink_epoch20.pth`（※重み条件未確認） | [人物検出・追跡](Component-Person-Detection-and-Tracking) |
| **ボール 2D・平滑** | ConvNeXt-UNet（2ch MDD, T=8）+ CPU 2次 LOESS（※opt-in: X3D/CSN+DPT T32） | `ball_detection/i935-mixed-ft-s42-epoch09.ckpt`（※根拠は廃止 `ball_refiner` 配下） | [ボール検出 概要](Ball-Detection-Overview) |
| **向き・対応・整合** | 半回転仮説検定（`ball` 既定 / `player` 選択）+ CLIP-ReID + MILP（案A） | `player_association/person_vit_clip_reid.pth` | [向き・対応・整合](Component-CourtSide-Association-Alignment) |
| **3D復元・配置** | 重み付き DLT + HMR2 → GVHMR（`static_cam`）+ `motion_alignment` | `hmr2/epoch=10-step=25000.ckpt`, `gvhmr_siga24_release.ckpt`（非商用制約） | [3D復元・周辺ツール](Component-3D-Reconstruction-and-Tooling) |

> [!WARNING]
> 単発の [`pipeline.yaml`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/configs/pipeline.yaml) は `court_side.evidence=ball`・ボール有効が既定ですが、複数クリップ一括 CLI（`run_video_batch`, `#1752`）の現行本番目標構成では `court_side.evidence=player`・ボール無効・DINO/ViTPose `fp16` を明示指定します。

---

## 2. 6 大カテゴリ地図

各カテゴリの入口ページへ移動すると、配下の詳細ページ一覧とジャンプ導線があります。

| # | カテゴリ（入口ページへ移動） | 主な内容 | 配下ページ数 |
|---|---|---|---|
| **I** | [`tennis_scene` 標準パイプライン仕様とコンポーネント実験](Tennis-Scene-Pipeline-Overview) | 20 ステージ全体仕様、`SceneResult v2`、変遷・FP16/Batch/TensorRT 最適化、人物・幾何・3D 復元コンポーネント詳細、[人物モデルの代替比較](Person-Model-Comparison-Overview) | 10 ページ |
| **II** | [コート検出（Court Detection）＆ 3DGS合成データ 詳細実験史](Court-Detection-Overview) | 9 フェーズ年表、SSL・DINOv3 比較、`#2190` 失敗と `legacy` 復元、`#2191` `video_shared`、3DGS・スケーリング・6 ペア・NHT 合成 | 6 ページ |
| **III** | [ボール検出・平滑化・3D Refiner 詳細実験史](Ball-Detection-Overview) | 6 フェーズ年表、`#618`/`#935` 2D 検出、2D Refiner 廃止と 3D Refiner 転換、LOESS & 6 方式 LOVO 評価、長系列 720p/X3D/mHC/MSDA、`#1476` 独立 Test | 6 ページ |
| **IV** | [`parent-session` ワークフローと AI 運用基盤](AI-Ops-Overview) | 設計原則・モデル配置・人間関与 6 場面、手動/自律親ライフサイクル、親子 Issue・`ops-report`・`dispatcher`、ワーカー委任・レビュー・掲示板・ログ・ホスト復旧 | 7 ページ |
| **V** | [共有 Memory（`memory` skill）の仕組みと現行要約](Shared-Memory-and-AutoDream) | 「観察であり規則でない」原則、4 層 vs `ops-report` 隔離、機械検査・GraphQL 限定公開・AutoDream、現行全 25 エントリのテーマ別要約カタログ | 2 ページ |
| **VI** | [研究用 3D モデル・基盤リファレンス・横断用語集](Research-and-Infra-Overview) | 研究モデル（PLCS / BLCS / SLCS）、環境構築・16 資産・`OUTPUTS.md`・D:/E: ストレージ、`knowledge/` 基盤・注釈運用、横断用語集と検索の落とし穴 | 6 ページ |

---

## 3. 現在の重要未解決課題（横断サマリ）

| 領域 | 不足している証拠・未解決の課題 |
|---|---|
| **Court** | `b863df1f01f0.ckpt` の学習来歴ノード欠落、収録分離した独立実画像テストでの精度と下流 E2E、単フレーム `clip` での部分コート棄却、`video_shared` の動的移動自動分割 |
| **Ball 2D / 3D** | `#1476` 独立テスト断絶（`#1514` 以降は同一 val のみ評価）、camera stress への頑健性、複数方式の別クリップ比較、`ball_refiner_3d` の未統合 |
| **人物・全体 E2E** | 独立した実写 3D 正解（Mocap 等）の不在、ダブルス（`players_per_side=2`）教師付き評価不在、`meiji_4cam` 全 69 clip GPU 本番未実行、TensorRT 5 エンジン統合不合格（`#2362` → `#2363`） |
| **研究モデル** | PLCS の高周波 jitter 抑制、BLCS の 128f 窓境界誤差と独立実 3D 一般化、SLCS の v2 dataset 再生成と固定テスト評価 |
