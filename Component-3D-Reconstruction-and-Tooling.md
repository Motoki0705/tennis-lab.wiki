# 3D三角測量・GVHMR身体配置・周辺ツール群（コンポーネント詳細）

| 項目 | 内容 |
|---|---|
| **想定読者** | 利用者・3D 復元・描画・可視化・注釈 import 開発者 |
| **検索キーワード** | `player_triangulation`, `ball_triangulation`, `body_view_selection`, `hmr2`, `gvhmr`, `motion_alignment`, `PlacementRejection`, `PointRejection`, `review`, `Blender`, `player_view`, `direct_annotation`, `clip_studio` |
| **正本ファイル** | [`src/submodules/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/submodules/README.md), [`motion_alignment/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/motion_alignment/README.md), [`visualization/review/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/visualization/review/README.md), [`visualization/blender/export/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/visualization/blender/export/README.md), [`visualization/player_view/README.ja.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/visualization/player_view/README.ja.md), [`pipeline/direct_annotation/README.ja.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/direct_annotation/README.ja.md) |

> ← [Pillar I: 標準パイプライン全体仕様へ戻る](Tennis-Scene-Pipeline-Overview)

速度比較・採否・別 recipe は [人体メッシュ再構成（FastHMR と GVHMR）の比較](Body-Recovery-FastHMR-vs-GVHMR) を参照してください。

---

## 1. 3D 三角測量（ステージ 14・15）

人物関節とボールは、いずれも**ペアコンセンサス ＋ 重み付き DLT ＋ 有界ロバスト最適化**で 3D 座標を求め、2 view 未満や幾何違反フレームは補間せず 0 埋め＋`PointRejection` コード（1–7）を保存します（`tennis_scene/000022`）。

| ステージ | 入力観測 | 再投影許容 | 空間範囲・角度条件 | 速度ゲート / 最低支持 |
|---|---|---|---|---|
| **`14. player_triangulation`** | 同一 ID 選手の 2D COCO17（`joint_conf >= 0.3`, 実観測のみ） | `40.0 px` | `z ∈ [-0.5, 4.0] m`, `\|xy\| <= 40 m`, `ray >= 1°` | 下流 `body_placement` で `12 m/s` 制限 |
| **`15. ball_triangulation`** | `ball_points` v4 の実観測（LOESS 診断補間点は除外） | `20.0 px` | `z ∈ [-0.2, 20.0] m`, `\|xy\| <= 40 m`, `ray >= 1°` | 最高速度 `65 m/s`（超過は code `6`）、有効 `< 5` frame で `ball_insufficient_support` |

---

## 2. 身体復元とコート座標配置（ステージ 16〜19）

```mermaid
flowchart LR
    S16["16. body_view_selection\n1選手1視点決定・区間分割"] --> S17["17. hmr2_features\nHMR2.0 (L, 1024) 特徴抽出"]
    S17 -->|"after_all_inputs バリア (HMR2解放)"| S18["18. gvhmr\nstatic_cam SMPL-X 姿勢復元"]
    S18 --> S19["19. body_placement\nmotion_alignment スパース時間最適化"]
    S14["14. player_triangulation\nCOCO17 3D骨格"] --> S19
```

### 2.1 `body_view_selection`（ステージ 16）
- **視点選択則**: 各選手について `max(coverage, score, -camera_id)` で **1 台の代表カメラ**を決定します。
- **区間分割**: 当該カメラで非観測かつ他カメラで観測（`observed_any`）または `gap > 0.1 s` で区間を分割し、2 サンプル未満の短区間は棄却します。区間内の欠測 box は線形補間、欠測 pose は 0 埋めします。視点固定のため、遮蔽境界では区間分断（`PlacementRejection` code `1`）が発生します。

### 2.2 `hmr2_features` ＋ `gvhmr` のバリア分離（ステージ 17・18）
- **`#1754`（`tennis_scene/000056`–`000057`）**: HMR2.0（`batch_size=16`, 256×256 crop → 1024 次元特徴）と GVHMR（`static_cam=true`, `batch_size=1`）を独立ステージへ分離し、`after_all_inputs=("features",)` バリアにより **全 clip/player の HMR2 抽出完了後に HMR2 をアンロードしてから GVHMR を単一ロード**する構造を確立しました。分離前後の全 43 出力配列の数値差は **`0.0`** です。
- **ライセンス制約**: `gvhmr_siga24_release.ckpt`（`LicenseRef-GVHMR` 非商用研究/教育限定）・`SMPLX_NEUTRAL.npz` / `smplh`（登録必須・非商用/再配布不可）・`vendor/gvhmr` 内包の QuaterNet（CC BY-NC 4.0）がパイプライン全体の商用利用を制約します（GPL ViTPose は `#1295` で分離済み）。

### 2.3 `body_placement` / `motion_alignment`（ステージ 19）
- **アルゴリズム**: GVHMR が復元した局所関節姿勢を保ったまま、SMPL メッシュから求めた COCO17 局所関節 `u_t` を多視点三角測量 COCO17 へ合わせる **スケール（`[0.7, 1.4]`）・骨盤位置（`hip_position`）・向き（`yaw`）のスパース時間最適化**を行います。
- **主要パラメータ**: `data_sigma_m = 0.1`, `temporal_weight = 0.05`, `min_joints = 5`, `min_scale_pairs = 6`, `max_reprojection_rms_px = 10.0`, 躯幹再投影検査 `40 px`, 速度ゲート `12 m/s`。
- **有効性分離**: 最適化と品質検査の結果に基づき `player_valid`・`player_heading_valid`・`player_smpl_valid` を厳密に分離し、失敗フレームには `PlacementRejection`（`1`, `6`, `101`–`105`）を記録します。

---

## 3. 周辺ツール・可視化・注釈エコシステム一覧

`SceneResult v2` や immutable component store の周囲には、以下の確認・描画・評価・データ整備ツールが接続されています。

| モジュール / スクリプト | 役割と主な契約 | 正本・根拠 |
|---|---|---|
| **Component Store レビューギャラリー**<br>`visualization/review/` (`visualize_component_store.py`) | 推論や書き込みを一切行わずに、採用済み artifact・schema 版・依存 DAG・欠損区間・同 frame の RGB/2D/3D を HTML ギャラリーで確認（`--serve --port 8903`）。旧 schema や未対応段は読み替えず警告表示。 | [`visualization/review/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/visualization/review/README.md) |
| **同期並列レンダリング**<br>`MultiviewSceneRenderer` | 3〜5 台の同期元動画（左）と 3D シーン（右）を同フレーム番号で並列描画。FPS・解像度・frame 数不一致は拒否し、v2 mask をそのまま適用（README GIF 検証: `tennis_scene/000031`）。 | [`src/tennis_scene/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/README.md) |
| **Blender アニメーション書き出し**<br>`visualization/blender/` (`export_blender*.py`) | 元動画から 3D コート・選手・ボールへ切り替わる Reveal 動画（`000027` 検証: mesh/ball 差 `0.0 m`, cam 投影差 `0.000131 px`）、placement / rays / diffusion 説明素材を生成。描画専用補間は v2 mask を上書きしない。 | [`blender/export/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/visualization/blender/export/README.md) |
| **一人称視点カメラ生成**<br>`visualization/player_view/` | 元動画なしで保存済み v2 から Blender / 3DGS 用の選手頭部カメラ束（`head_cameras_v1`）を生成。mesh 無効・非有限・回転異常を `CameraRejectionCode` で個別 mask。 | [`player_view/README.ja.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/visualization/player_view/README.ja.md) |
| **直接注釈 ＆ 厳格 import**<br>`pipeline/direct_annotation/` & `imports/` | `ball_detection.method=gpt_annotation` による白紙注釈・自動継続・保存済み v3 再読込・固定幾何三角測量。履歴検証用の厳格 import 契約を持ち、`video_shared` 来歴との混在など未対応条件は暗黙フォールバックせず明示拒否。 | [`direct_annotation/README.ja.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/direct_annotation/README.ja.md), [`imports/README.ja.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/imports/README.ja.md) |
| **Ball 3D 凍結評価 ＆ 正解 reader**<br>`evaluation/ball3d/` & `ground_truth/` | 固定入力上の CPU replay・2-view LOVO 採点・比較可視化、および人間提供 2D 参照の厳格 reader（再構成入力への接続なし）。詳細: [Ball 3D 平滑化・評価](Ball-3D-Smoothing-and-Scene-Evaluation)。 | [`evaluation/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/evaluation/README.md), [`ground_truth/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/ground_truth/README.md) |
| **切り出し・疑似データセット公開**<br>`clip_studio/` & `generate_dataset/` | 同期・ラリー clip 切り出し GUI（`clip_studio`）と、構造化 clip への増分疑似アノテーション `annotation.json` 公開（v2 のみ許可）。 | [`clip_studio/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/clip_studio/README.md), [`generate_dataset/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/generate_dataset/README.md) |
