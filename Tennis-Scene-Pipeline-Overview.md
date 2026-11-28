# 標準パイプライン全体仕様と現行モデル総覧（`tennis_scene`）

標準パイプラインは、同期した固定カメラの映像を20ステージで処理し、選手の身体とボール軌道をコート座標系の `SceneResult v2` に統合します。

## このカテゴリのページ一覧（Pillar I）

1. **標準パイプライン全体仕様と現行モデル総覧**（このページ）
   20 ステージ DAG、現行モデル・重み総覧、`SceneResult v2` 契約・マスク体系
2. [`tennis_scene` 変遷史と推論最適化（FP16 / Batch / TRT）](Tennis-Scene-History-and-Optimizations)
   74 ノードの 8 フェーズ年表、Runtime 分離、`run_video_batch`、TensorRT 検証
3. [人物検出・2D姿勢・追跡・選手選別](Component-Person-Detection-and-Tracking)
   COCO DINO vs `#937` FT、ViTPose-H、StrongSORT++＋AFLink、`court_linking`
4. [コート向き判定・人物対応・カメラ整合](Component-CourtSide-Association-Alignment)
   `court_side`（ball/player/shared）、`player_association`（CLIP-ReID+MILP）、`camera_alignment`
5. [3D三角測量・GVHMR身体配置・周辺ツール群](Component-3D-Reconstruction-and-Tooling)
   三角測量、`body_view_selection`、HMR2/GVHMR、`motion_alignment`、Review/Blender/PlayerView
6. [人物モデル比較（#2492）概要・結論](Person-Model-Comparison-Overview)
   検出・姿勢・人体メッシュの候補と採否、下流確認の残件
7. [人物モデル比較の方法](Person-Model-Comparison-Methods)
   代表6クリップ、疑似GT、Recall・OKS・PCK、速度・PT32出力差
8. [人物検出・統合モデル（ECPose）の比較](Person-Detector-and-ECPose-Comparison)
   DINO・RF-DETR・ECDet・RT-DETRv4・ECPose の全44条件
9. [Top-down 2D pose の比較](Top-Down-Pose-Model-Comparison)
   ViTPose-H・RTMPose・PMPose、Sapiens2 の対象外条件
10. [人体メッシュ再構成（FastHMR と GVHMR）の比較](Body-Recovery-FastHMR-vs-GVHMR)
   固定系列の速度・変換試行・明示選択 recipe・採否

> コート検出・ボール検出の詳細な実験過程は、それぞれ [コート検出 概要](Court-Detection-Overview)（Pillar II）・[ボール検出 概要](Ball-Detection-Overview)（Pillar III）を参照してください。

---

## 1. 設計思想と旧構成（`v1` / PLCS・BLCS 時代）との決別

初期の `tennis_scene/000001`–`000013`（2026-09-13〜23）では、学習モデル PLCS/BLCS を中心とした統合構成を試みていましたが、実動画での `side acc = 0.50` や `ID acc = 0.0079–0.0246` といった破綻および静かなフォールバックが問題になりました。

これを受けて以下の 2 段階で全面刷新を行いました。
1. **`#915`（`tennis_scene/000014`–`000021`）**: 各段階の入出力を immutable な component store として分離・保存し、段単位の `execute` / `load` 再利用と検証を可能にしました。
2. **`#931`（`tennis_scene/000022`–`000023`, 2026-09-27）**: PLCS/BLCS を標準経路から外し、独立幾何モジュール（`court_side` / `player_association` / `camera_alignment` / 三角測量）＋ `GVHMR` ＋ `motion_alignment` へ置換するとともに、欠測と理由コードを明示する **`SceneResult v2`** 契約を確立しました。

> [!IMPORTANT]
> **静かなフォールバックの禁止**: 根拠不足（校正可能カメラ 3 台未満、side 判定 margin 不足、人物対応曖昧、有効 3D ゼロ等）は補間や推測で埋めず、欠測 mask または理由付き停止として明示的に保存します。また、`PLCS`・`BLCS`・`SLCS`・`ball_refiner_3d` は標準パイプラインに入っていません。

### 入力前提と座標規約

- **対応範囲**: 同期済み・同 FPS・同解像度の固定カメラ **3〜5 view**、シングルスまたはダブルス（`player_association.players_per_side: 1 | 2`）、各 camera 選別後最大 `6` group（`max_tracks_per_camera`）、球は各 camera/frame 高々 1 検出。
- **長さ上限**: camera alignment と body view selection は約 30 fps 格子で clip 全長を一括処理し、`frame_sampling.max_frames = 2048` を超える clip は切り詰めず拒否します（`#1748`）。
- **座標の境界変換**: 観測の正本は pixel 座標、`SceneResult` の 2D 座標は `pixel / (width, height)` です。Court / Ball 検出器の `(W-1, H-1)` 格子正規化は `src.utils.geometry.keypoints` で明示変換します。`CourtKP14` の camera-local 順は変えず、半回転 `Rz(π)` は推論後の幾何だけへ適用します。

---

## 2. Feature Flags 依存関係とプロファイル分岐

[`feature_flags.py`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/feature_flags.py) により、下流機能は上流の有効化を厳格に要求します（省いた段への個別 `execution.<段>=load` は設定検証で拒否）。

```mermaid
---
config:
  flowchart:
    nodeSpacing: 18
    padding: 8
---
flowchart TD
    PO["person_observations"] --> PR["player_reconstruction"]
    PR --> GV["gvhmr"]
    BD["ball_detection"] --> BR["ball_reconstruction"]
```

- **単発標準既定**
  - 設定は [`pipeline.yaml`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/configs/pipeline.yaml)。`court_side.evidence=ball`、`ball_detection=true`、`ball_reconstruction=true`。
  - `i935 e9`（2ch MDD、`fp32`）と LOESS、DINO/ViTPose `fp32`、`court_kp.mode=clip` を使います。
- **ボール強化 opt-in**
  - 設定は [`pipeline_x3d_dpt.yaml`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/configs/pipeline_x3d_dpt.yaml)。`court_side.evidence=ball`（または `player`）、`ball_detection=true`、`ball_reconstruction=true`。
  - `X3D/CSN+DPT T32`（5ch RGB+MDD、720×1280、`bf16`、`#2151`）を使います。
- **動画一括の本番目標**
  - [`run_video_batch.yaml`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/configs/run_video_batch.yaml) に overrides を追加。`court_side.evidence=player`、`ball_detection=false`、`ball_reconstruction=false`。
  - 共有コート `video_shared`、ダブルス `2`、DINO/ViTPose `fp16` を使います（`#1752`、`tennis_scene/000072`）。

---

## 3. 全 20 コンポーネント・現行モデル・採用根拠 総覧

[`contracts.py`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/contracts.py) の `STANDARD_COMPONENTS` 順に全 20 ステージを整理します。

<details>
<summary>1〜2. コート検出・校正</summary>

- **1. `court_detection` → `court_observations` (`v2`/`v3`)**
  - DINOv3-B+DPT（KP+LINE 共同）。`clip` は frame 0 のみ画像探索、`video_shared` は凍結候補の多 frame 白線残差最小 H
  - 重み・実行方式は `court_detection/multiscale_depth3/b863df1f01f0.ckpt`（DINOv3 License; 補助重み要）。
  - 採用根拠は `court_detection/000032`, `000078`, `tennis_scene/000016`–`000017`, `000030`。
  - **学習 run ノード未登録**。`video_shared` は 10/25px 変位で停止、検査不能は `warn` 既定。
- **2. `court_calibration` → `local_court_calibration`**
  - frame 0 KP14 と H から `fit_planar_camera` でピンホール `P=K[R|t]` 推定（無歪み）
  - 重み・実行方式は CPU 幾何。
  - 採用根拠は `tennis_scene/000007`–`000008`, `000017`, `000022`。
  - 校正済 camera **<3 台**で `calibration_insufficient_views`。平面単一 H 近似。

</details>

<details>
<summary>3〜8. 各カメラの人物観測・追跡・選別</summary>

- **3. `person_detection` → `person_detections` (`v2`)**
  - DINO 4scale Swin（全画面 ROI なし、`conf=0.3`, `800/1333`, `fp32` / 本番上書き `fp16`, `merge_duplicate=false`）
  - 重み・実行方式は `dino/checkpoint0029_4scale_swin.pth`（Apache-2.0¹; CUDA 拡張要）。
  - 採用根拠は `player_detection/000004`–`000006`, `person_tracking/000005`, `tennis_scene/000048`–`000050`。
  - `#937` FT 版は遠方欠損で不採用。TRT FP16（`000081`）は IoU P05 未達。
- **4. `person_pose_features` → `person_pose_features` (`v2`)**
  - ViTPose-H（`bbox_enlarge=1.25`, `flip_test=true`, `fp32` / 本番上書き `fp16`）。出力は**非クリップ有限実数**
  - 重み・実行方式は `vitpose/vitpose-h-multi-coco.pth`（Apache-2.0¹; `#1295` GPL 排除済）。
  - 採用根拠は `person_tracking/000001`–`000002`, `tennis_scene/000058`, `000048`–`000050`。
  - `detection_rows` に 1 対 1 束縛。selection 後限定抽出は ID 変化のため不採用。
- **5. `person_appearance_features` → `person_appearance_features` (`v4`)**
  - CLIP-ReID ViT-B/16（256×128 crop, 1280d L2 正規化, `reuse_clip_embeddings=false`）
  - 重み・実行方式は `player_association/person_vit_clip_reid.pth`（MIT¹）。
  - 採用根拠は `player_association/000001`, `tennis_scene/000030`, `000058`–`000059`。
  - 再利用 `true` は `frame_sha256` 15.82s 増のため既定 `false`（`000059`）。
- **6. `person_tracking` → `person_tracks` (`v7`)**
  - CPU `strongsort_pp_pose`（CC BY 4.0 論文再実装: NSA Eq.9, `pose_weight=0.15`, **AFLink**, **GSI 別 mask 保持**）
  - 重み・実行方式は `person_tracking/AFLink_epoch20.pth`（**重み利用条件未確認・暫定研究使用・再配布禁止**）。
  - 採用根拠は `person_tracking/000006`–`000013`（`#964` r7–r11）。
  - バッチ計測で `AFLink` の CPU load 4 / unload 0 を観察（`000069`）。
- **7. `player_selection` → `selected_player_tracks` (`v3`)**
  - `court_linking.py`: 飛躍/gap 分割 → コア帯滞在＋距離/CLIP 連結 → 滞在 `>=25%` → 最大 6 候補
  - 重み・実行方式は CPU 幾何＋CLIP。
  - 採用根拠は `person_tracking/000003`–`000005`（隣コート漏洩 395→0）。
  - 4 件シングルス dev 由来規則。
- **8. `pose_estimation` → `person_poses` (`v2`)**
  - 既定は GPU ViTPose を再実行せず `selected_player_tracks.evidence` から pose を抽出整列
  - 重み・実行方式は CPU 変換。
  - 採用根拠は `tennis_scene/000058`（`#1753`）。
  - `evidence` と不整合な観測を拒否。

</details>

<details>
<summary>9〜10. 各カメラのボール観測</summary>

- **9. `ball_detection` → `ball_detections` (`v2`)**
  - 既定: `ConvNeXt-UNet`（2ch MDD, T=8, 288×512, `fp32`, `thr=0.5`）。opt-in: `X3D/CSN+DPT`（5ch, T=32, 720×1280, `bf16`）
  - 重み・実行方式は 既定: `i935-mixed-ft-s42-epoch09.ckpt`（CC BY-NC 4.0）。X3D: `x3d-csn-dpt-T32-common-u10000-scene.pt`。
  - 採用根拠は 既定: `ball_refiner/000014`–`000015`, `000028`（`#935`）。X3D: `tennis_scene/000043`。
  - 既定根拠は**廃止 `ball_refiner`** 配下。X3D は独立 Test 未評価・BF16 決定性許容特例。
- **10. `ball_points` → `ball_points` (`v4`)**
  - 2D 動きコンセンサス（`0.7s, 80 trials`）＋ロバスト 2 次 LOESS（`0.35s`）。補間点は診断専用
  - 重み・実行方式は CPU 平滑化。
  - 採用根拠は `tennis_scene/000031`–`000041`（`#1360`, `#1554`）。
  - 生 2D 再投影中央値は 3.55→4.81 px 増。バウンス近傍の速度ゲート欠損あり。

</details>

<details>
<summary>11〜13. 向き・人物対応・カメラ整合</summary>

- **11. `court_side` → `court_side` (`v3`)**
  - `2^(V-1)` 半回転仮説検定。既定 `evidence=ball`（`min_margin=0.15`）、切替 `evidence=player`（`#2269`, `3.0m`）、`video_shared` 可
  - 重み・実行方式は CPU 幾何。
  - 採用根拠は `court_side/000001`–`000008`, `tennis_scene/000024`, `000072`。
  - 4 種の `CourtSideUndecided` で停止（フォールバック禁止）。
- **12. `player_association` → `person_identities` (`v3`)**
  - Switch 分割 → 足元幾何＋CLIP-ReID → `cluster_multiview` MILP（案 A）→ 各 side `players_per_side` 選出
  - 重み・実行方式は CLIP-ReID（#5 同重み）＋ CPU MILP。
  - 採用根拠は `player_association/000001`–`000006`（`#933`, `#964` r14）。
  - **ダブルス教師付き評価なし**。`clip_000` 一条件で `ambiguous_players` 停止（`000069`）。
- **13. `camera_alignment` → `aligned_cameras`**
  - 半回転 `Rz(π)` 適用後、体幹 4 点 `[5,6,11,12]`＋ball で絶対幾何検証（`max_cost=0.5, min_support=0.5`）
  - 重み・実行方式は CPU 幾何。
  - 採用根拠は `tennis_scene/000022`, `000024`–`000025`。
  - 不成立時は理由付き停止（二重防波堤）。

</details>

<details>
<summary>14〜15. 人物とボールの三角測量</summary>

- **14. `player_triangulation` → `player_skeletons` (`v1`)**
  - ペアコンセンサス＋重み付き DLT＋ロバスト最適化（`reproj=40px`, `joint_conf=0.3`, `z∈[-0.5,4.0]m`）
  - 重み・実行方式は CPU 幾何。
  - 採用根拠は `tennis_scene/000022`（`#931`）。
  - 2 view 未満は 0 埋め＋`PointRejection` 1–7、補間なし。
- **15. `ball_triangulation` → `ball_trajectory` (`v1`)**
  - 同上＋最高速度ゲート（`reproj=20px`, `z∈[-0.2,20.0]m`, `max_speed=65 m/s`, `min_frames=5`）
  - 重み・実行方式は CPU 幾何。
  - 採用根拠は `tennis_scene/000022`, `000031`–`000041`。
  - `ball_refiner_3d` は標準パイプライン未統合。

</details>

<details>
<summary>16〜19. 身体復元と配置</summary>

- **16. `body_view_selection` → `body_view_selection` (`v1`)**
  - 各選手 1 カメラ決定、`>0.1s` gap / 遮蔽で区間分割、区間内 box 線形補間・欠測 kp 0 埋め
  - 重み・実行方式は CPU 論理。
  - 採用根拠は `tennis_scene/000056`–`000057`（`#1754`）。
  - 視点固定のため遮蔽境界で区間分断（`PlacementRejection` code 1）。
- **17. `hmr2_features` → `hmr2_features` (`v1`)**
  - HMR2.0 エンコーダ（256×256 crop, `batch_size=16`）で `(L, 1024)` 特徴抽出
  - 重み・実行方式は `hmr2/epoch=10-step=25000.ckpt`（MIT¹ ＋ SMPL 利用規約）。
  - 採用根拠は `tennis_scene/000056`–`000057`（分離後 43 配列差 0.0）。
  - バリア分離のため全抽出・アンロード後に GVHMR へ渡す。
- **18. `gvhmr` → `body_parameters` (`v2`)**
  - `after_all_inputs=("features",)` バリア後に単一ロード。`static_cam=true`, `batch_size=1` で SMPL-X 復元
  - 重み・実行方式は `gvhmr/gvhmr_siga24_release.ckpt`（**非商用研究/教育限定**）＋ SMPL-X/SMPL+H 資産。
  - 採用根拠は `tennis_scene/000028`, `000056`–`000057`, `000082`。
  - 固定視点前提。TRT FP16（`000081`）は gravity-world 閾値未達で未採用。
- **19. `body_placement` → `placed_bodies` (`v1`)**
  - `motion_alignment`: SMPL メッシュ→COCO17 局所関節→3D 関節へスケール/並進/yaw のスパース時間最適化＋速度ゲート `12 m/s`
  - 重み・実行方式は CPU SciPy ＋ SMPL 補助資産。
  - 採用根拠は `tennis_scene/000022`, `000057`。
  - `PlacementRejection` 1, 6, 101–105 を保存。

</details>

<details>
<summary>20. シーンの組み立て</summary>

- **20. `scene_assembly` → `scene_result` (`v2`)**
  - 全 3D/2D 座標・6 bool mask・3 uint8 reason を統合し `validate_scene_result_arrays` で厳密検証
  - 重み・実行方式は CPU 組立。
  - 採用根拠は `tennis_scene/000023`, `000028`。
  - `gvhmr_aligned_*` 禁止、無効要素 0 埋め強制、3D 全滅時 `no_valid_reconstruction`。

</details>

¹ コードライセンス。パイプライン全体の配布・商用可否は GVHMR（非商用）・SMPL/SMPL-X（登録必須・非商用/再配布不可）・Ball（CC BY-NC 4.0）・DINOv3 License・AFLink（重み条件未確認・再配布禁止）の制約を受けます（正本: [`LICENSES.ja.md`](https://github.com/Motoki0705/tennis-lab/blob/main/LICENSES.ja.md)）。

---

## 4. `SceneResult v2` 契約とマスク・棄却コード体系

[`schema.py`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/schema.py) がスキーマ検証（`validate_scene_result_arrays`）を所有します。`metadata.scene_schema_version = 2` では以下が必須不変条件です。

- **無効要素は必ず 0 で保存**し、座標値 0 から有効性を推測しません。
- **`mask == True ⇔ rejection_code == 0`** が厳密に成り立つ必要があります（矛盾する archive は保存・読込とも拒否）。
- **包含関係**: `player_smpl_valid ⇒ player_heading_valid & player_valid ⇒ player_observed`、`ball_3d_valid ⇒ 実観測 2 view 以上`。
- 有効な 3D を持つ scene は `metadata.court_reference` が必須です。`v1` の `gvhmr_aligned_*` は使用禁止です。

| mask（bool） | shape |
|---|---|
| `player_observed` | `(P, T)` |
| `player_valid` | `(P, T)` |
| `player_heading_valid` | `(P, T)` |
| `player_kp_3d_vis` | `(P, T, 17)` |
| `player_smpl_valid` | `(P, T)` |
| `ball_3d_valid` | `(T,)` |

**マスクの意味と対応する棄却コード配列（`uint8`）**

専用の棄却コード配列を持つマスクは `player_valid`、`player_kp_3d_vis`、`ball_3d_valid` の3つです。

- `player_observed` は確定 ID の実 2D 観測有無を表します。
- `player_valid` は SMPL joint 0 のコート配置有効性を表し、`player_rejection_code`（`PlacementRejection`）に対応します。
- `player_heading_valid` は選手の向き（yaw）の有効性を表します。
- `player_kp_3d_vis` は三角測量した COCO17 関節の有効性を表し、`player_kp_3d_rejection_code`（`PointRejection`）に対応します。
- `player_smpl_valid` は配置済み身体 mesh の有効性を表します。
- `ball_3d_valid` はボール 3D 三角測量の有効性を表し、`ball_rejection_code`（`PointRejection`）に対応します。

### 棄却コードの体系

- **`PointRejection`（0–7）**: `0` = 有効、`1`–`7` = 2 view 未満・再投影誤差超過・視線交差角 `< 1°`・空間範囲外・最高速度ゲート超過（ball `65 m/s` → code `6`）等による棄却。
- **`PlacementRejection`（0, 1, 6, 101–105）**: `0` = 有効、`1` = 未復元区間（`body_view_selection` 分断等）、`6` = 速度ゲート超過（`12 m/s`）、`101`–`105` = 関節不足・スケール範囲 `[0.7, 1.4]` 外・躯幹再投影 RMS 超過等の配置失敗。

> [!WARNING]
> 独立した実写 3D 正解データ（モーションキャプチャ等）による cm 単位の 3D 誤差評価は未実施です。現行の実写 E2E 検証は「完走・スキーマ整合・多視点再投影整合・目視確認」に基づく点に留意してください。

## 出典・関連ページ

- 標準パイプラインの入出力。 [`src/tennis_scene/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/README.md)
- ステージの実行と保存。 [`src/tennis_scene/pipeline/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/README.md)
- コンポーネント契約。 [`contracts.py`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/contracts.py)
- シーンの配列契約。 [`schema.py`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/schema.py)
- 単発標準設定。 [`pipeline.yaml`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/configs/pipeline.yaml)
- 採用済み checkpoint の台帳。 [`deployments.yaml`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/registry/deployments.yaml)
