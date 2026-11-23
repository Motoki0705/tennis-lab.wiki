# コート向き判定・人物対応・カメラ整合（コンポーネント詳細）

| 項目 | 内容 |
|---|---|
| **想定読者** | 開発者・多視点幾何・対応付けアルゴリズム担当者 |
| **検索キーワード** | `court_calibration`, `court_side`, `player_association`, `camera_alignment`, `CLIP-ReID`, `MILP`, `cluster_multiview`, `video_court_side`, `LOVO`, `#932`, `#933`, `#964`, `#2241`, `#2269` |
| **正本ファイル** | [`src/tasks/court_side/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/court_side/README.md), [`src/tennis_scene/pipeline/video_court_side/README.ja.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/video_court_side/README.ja.md), [`src/tasks/player_association/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/player_association/README.md) |

> ← [Pillar I: 標準パイプライン全体仕様へ戻る](Tennis-Scene-Pipeline-Overview)

---

## 1. 担当ステージと役割

テニスコートは点対称（180° 回転対称）であるため、各カメラ単独のコート検出だけでは「どちらが +Y 側か（半回転 `Rz(π)` の有無）」が一意に決まりません。本ページが扱うステージ 2 および 11〜13 は、この多視点幾何の曖昧さを段階的に解決・検証する独立モジュール群です。

```mermaid
flowchart LR
    C2["2. court_calibration\n単一平面ピンホール推定"] --> C11["11. court_side\n2^(V-1) 半回転仮説検定"]
    C11 --> C12["12. player_association\n足元幾何 + CLIP-ReID + MILP"]
    C12 --> C13["13. camera_alignment\n体幹4点 + ball 絶対幾何ゲート"]
```

---

## 2. `court_calibration`（ステージ 2）

- **仕様**: 各カメラの frame 0 の `CourtKP14` と 3×3 ホモグラフィ `H` から `fit_planar_camera` でピンホール行列 `P = K[R|t]` を推定します（レンズ歪みなし、`camera.center[1] <= 0`、`rmse_px <= 0.005 × diag`）。
- **固定カメラ前提**: 推定結果を全 frame へ展開（`static_*_broadcast`）し、診断用 ROI（`sideline_margin_m = 1.0`, `baseline_margin_m = 10.0`、`tennis_scene/000007`–`000008`）を付帯します。
- **停止契約**: 校正成功カメラが **3 台未満**の場合は `calibration_insufficient_views` で停止します。

---

## 3. `court_side`：半回転 `Rz(π)` 仮説検定（ステージ 11）

reference カメラ（未指定時は校正可能 ID の辞書順先頭）を基準に、残り `V - 1` 台のカメラが「そのまま / 半回転 `Rz(π)`」のどちらかを **`2^(V-1)` 仮説検定**で決定します。

### 3.1 4 つの停止契約（`CourtSideUndecided`）
静かなフォールバックは一切行わず、以下を満たさない clip は理由付きで停止します。
1. `insufficient_frames`（共通有効フレーム `< min_frames`）
2. `disconnected_views`（ペア幾何グラフが reference カメラと非連結）
3. `no_consistent_hypothesis`（最良仮説コスト `> max_cost` または支持率 `< min_support`）
4. `ambiguous_margin`（最良と次点仮説の差 `< min_margin`）

### 3.2 2 つの証拠モードと動画共有モードの実験史（`court_side/000001`–`000008`）

| モード / 時期 | 設定・アルゴリズム | 実験結果と採用経緯 |
|---|---|---|
| **`evidence=ball`（単発既定）**<br>`#932`, `#935` | `reproj=20px`, `min_motion=5px`, `min_frames=8`, `max_cost=0.8`, `min_support=0.2`, `min_margin=0.15` | BLCS 合成 1,260 点グリッド探索（`000001`）で holdout **誤判定 0 / 11,200**・停止率 `59.5% → 14.5%` を達成。一方 Meiji 51 clip 実測（`000002`）では注釈 ball `50/51` に対し旧 `ft-e13` は `7/51` 決定（誤判定 0）。2D Refiner の confidence filter 追加は安全ベンチで誤判定 `0→3` / `0→2` を引き起こし廃止（`000004`–`000006`）。 |
| **`mode=video_shared`（動画共有）**<br>`#2241` (`000007`) | 固定カメラ動画の全 clip 観測を統合して 1 回判定（`prepare_video_court_side`） | `meiji_4cam/video_000` 全 69 clip で X3D/CSN+DPT 観測を統合し、`[F, F, T, T]`・**margin `0.267`**（13,869 多視点 frame）で全解決。単独判定と **一致 51 / margin 不足 18 / 矛盾 0** で全 69 clip 利用可能。 |
| **`evidence=player`（バッチ本番推奨）**<br>`#2269` (`000008`) | 選手の足元（bbox 下端中心）を `z=0` 平面へ投影し Hungarian 照合（`match_distance_m=3.0`, 対称除外 `0.5m`, `min_motion_m=0.15`, `min_margin=0.05`） | `meiji_4cam` の `clip_000 / 027 / 037` で `[F, F, T, T]` が単独・共有とも完全一致（共有 margin **`0.237`**）。ボール検出を省く `run_video_batch` 本番構成（`tennis_scene/000072`）で採用。 |

> [!WARNING]
> **未検証ギャップ**: ① `evidence=player` の全 69 clip における正解ラベル比の誤判定率と別収録への一般化は未検証です。② `court_side/000006` で confidence filter を廃止した後の 11,200 件安全ベンチ全再実行は、元 v2 データセット削除のため未完です。

---

## 4. `player_association`：カメラ間の同一人物対応（ステージ 12）

各カメラの選手候補 tracklet を、足元コート座標の幾何距離と外観類似度の両面から **`cluster_multiview` MILP** で統合し、各コートサイド上位 `players_per_side`（シングルス `1` / ダブルス `2`）人を選出します。

### 4.1 外観エンコーダ比較（`player_association/000001`, `#933`）

| エンコーダ | AUC | Top-1 | 判定 |
|---|---|---|---|
| **CLIP-ReID ViT-B/16** | **`0.926`** | **`0.930`** | **採用** |
| OSNet-AIN | `0.870` | `0.814` | 不採用 |
| DINOv3 CLS | `0.413–0.418` | — | 不採用（背景特徴による誤認） |

### 4.2 幾何設計と StrongSORT++ 接続後の再較正（`000002`–`000006`, `#933`, `#964`）

- **足元投影の工夫**: 足首 2D 関節ではなく **bbox 下端中心** を `z=0` 平面へ投影することで足首姿勢誤差の影響を回避しました（旧追跡での Meiji 4 clip 評価は `pair F1 0.997` / `group acc 0.983`、`000002`）。
- **案 A の再較正と採用（`000003`–`000005`, `#964` r12–r14）**: StrongSORT++＋pose/CLIP へ切り替えた後、無ラベル 6 clip の LOVO 較正で **候補 A**（`association_i964_r14_lovo_a.yaml`: `sigma_m = 0.738 m`, `area = 539.3 m²`, CLIP `slope = 36.703`, `center = 0.830`）を既定採用しました。
  - 無ラベル 6 clip LOVO: `lovo_positive_recall = 0.8593`, false join `0`（ただし `video_001` では `0.5497` へ低下）。
  - dev 4 clip: `pair F1 = 0.9571`, `group acc = 0.7633`。
- **一回限り未見 3-clip 評価（`000006`, r16）**: **`pair F1 = 0.7197`**（3 clip 中 2 clip で決定；上流 `court`/`side` 欠測の 1 clip も母数 `-1` に含めた厳格採点。raw / group / assoc IDF1 = `0.9178 / 0.9207 / 0.7214`）。

> [!WARNING]
> **ダブルス評価の空白と既知停止**: 上記開発・未見評価（4 + 3 clip）はすべて**シングルスのみ**であり、ダブルス（`players_per_side: 2`）での正解ラベル付き精度（IDF1 / pair F1）は未検証です。また `meiji_4cam/clip_000` の一条件（`tennis_scene/000069`）では `player_association_ambiguous_players` 停止が報告されています。

---

## 5. `camera_alignment`：独立幾何検証ゲート（ステージ 13）

- **役割**: `local_court_calibration` に `court_side` で決まった半回転 `Rz(π)` を適用した上で、人物の**体幹 4 関節 `[5, 6, 11, 12]`**（`reproj=40px`, `joint_conf>=0.3`）と **ボール 2D 観測**（`reproj=20px`）を統合して絶対的な多視点幾何整合を再検証する「二重防波堤」です。
- **検証閾値**: `side_min_frames = 8`, `side_max_cost = 0.5`, `side_min_support = 0.5`。
- **停止コード**: `no_reliable_association`, `side_evidence_insufficient`, `side_evidence_disconnected`, `side_geometry_rejected`。合格した校正だけが `SceneResult v2` の `metadata["court_reference"]` へ記録されます。
