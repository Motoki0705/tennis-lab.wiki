# meiji_4cam マルチビュー ベンチマーク（multiview-v1/v2・人物評価v1）

## 概要と系譜

同期した固定4カメラで撮ったダブルス収録 `meiji_4cam/video_000` を、[3D人物追跡の新経路 #1739](https://github.com/Motoki0705/tennis-lab/issues/1739)で再構成した固定ベンチマークです。同じ69クリップの元映像と再構成を2版で保持し、うち6クリップから人物比較用の疑似GTと固定入力を作りました。

```text
meiji_4cam/
├─ ローカル benchmarks/
│ ├─ multiview-v1
│ │  69クリップ、初版の再現
│ │  約49.5 GB
│ ├─ multiview-v2
│ │  69クリップ、ボール更新3件
│ │  約49.5 GB、共有時は約3.1 GB増
│ └─ multiview-player-evaluation-v1
│    代表6クリップの人物評価
│    固定入力、約212 MB、元映像は v1
└─ Hugging Face 配布版
   v2由来、69クリップの同期映像
   骨格・ボール、約3.25 GB、要閲覧権限
```

> [!NOTE]
> ローカル3版の共通の起点は、リポジトリ相対の `data/tennis_multiview/processed/meiji_4cam/benchmarks/` です。各版は読み取り専用で使い、修正時は新しい版を作ります。採用する版と出典は各版の `README.md` と `manifest.json` で確認してください。

```mermaid
flowchart TD
    Source["#2363<br/>同期映像・観測"] --> Ball["#2458<br/>ボール3D"]
    Ball --> V1["multiview-v1<br/>#2446"]
    Tracks["#2445<br/>追跡・選別"] --> V1
    V1 --> V2["multiview-v2<br/>ボール再注釈"]
    V1 --> Eval["人物評価v1<br/>#2495"]
    V2 --> HF["Hugging Face<br/>配布版"]
```

[同期映像と既存観測 #2363](https://github.com/Motoki0705/tennis-lab/issues/2363)を起点に、[外部2D座標からのボール3D #2458](https://github.com/Motoki0705/tennis-lab/issues/2458)と [3D追跡・選手選別 #2445](https://github.com/Motoki0705/tennis-lab/issues/2445)を反映した保存版が [multiview-v1 #2446](https://github.com/Motoki0705/tennis-lab/issues/2446) です。v1 からボール3クリップを更新した v2 と、[代表6クリップの人物評価v1 #2495](https://github.com/Motoki0705/tennis-lab/issues/2495)を作成しました。[Hugging Face 配布版](#hugging-face-配布版)は v2 由来です。

<a name="hugging-face"></a>

## Hugging Face 配布版

### 収録物

`multiview-v2` から作成した非公開データセットです。[データセットカード（要閲覧権限）](https://huggingface.co/datasets/Motoki098/meiji-4cam-benchmark)

- **映像**　全69クリップの同期MP4 276本。
- **再構成**　選手の2D/3D骨格と位置・向き、ボールの2D/3D座標と有効性マスク、カメラ校正。

### 取得と検算

閲覧権限のある Hugging Face アカウントで `hf auth login` を実行してから、固定 revision `e919bcba733543a83d92b8fbb379fa41a6d36978` を取得し、チェックサムを照合します。

```bash
revision=e919bcba733543a83d92\
b8fbb379fa41a6d36978

hf download \
  Motoki098/meiji-4cam-benchmark \
  --repo-type dataset \
  --revision "$revision" \
  --local-dir ./meiji-4cam-benchmark

(
  cd ./meiji-4cam-benchmark &&
    sha256sum -c SHA256SUMS
)
```

### 利用方法

- **索引**　`index.jsonl` は1クリップ1行です。
- **映像**　`clips/clip_XXX/media/camN.mp4` にあります。
- **再構成**　`clips/clip_XXX/scene.npz` と同じ階層の `scene.metadata.json` を組にします。Tennis-Lab の `load_scene_result()` に `scene.npz` のパスを渡します。[SceneResultの仕様](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/README.md#sceneresult-v2)
- **SMPL**　メッシュや身体パラメータを使う比較には、ローカルの `multiview-v2` を使います。

## ディレクトリ構成

以下のパスは共通の起点からの相対パスです。`<artifact>` は成果物IDです。採用中のIDは各クリップの `scene.json` で引きます。

### multiview-v1

初版の再現と人物評価v1の入力に使います。#2492 の人物モデル比較はこの版に固定しています。

<details>
<summary>ファイルの役割とコピー用ツリー</summary>

- 版のルート
  - `README.md` と `manifest.json` で版を確認します。`manifest.json` は入力・生成・クリップ別の成績・既知の問題を記録し、`SHA256SUMS` は版のファイル一覧とチェックサムを保持します。
- `completion/`
  - `multiview-completion.csv` は新経路の完了表です。選別ID、GVHMR・身体配置・ボール3Dの有効数、未使用視点への関節再投影誤差を記録します。
  - `legacy-completion.csv` は同じ列で集計した旧2D追跡経路の比較結果です。
  - `run.json`・`prepare.json`・`pilot-verification.json` は実行・準備・パイロット検証の記録です。
- `videos/video_000/clips/clip_XXX/`（`clip_000`〜`clip_068` の69件）
  - `clip.json` は同期範囲、フレーム数・FPS・解像度・カメラIDを記録します。
  - `media/camN.mp4` は切り出した元映像です。cam0〜cam3 の4本を保持します。
  - `scene/`
    - `scene.json` は採用したcomponentとexport、入力映像ID・SHA-256の索引です。`source.videos[].path` は生成時の出典なので、再利用時は同じSHA-256の `media/camN.mp4` をカメラIDで結び付けます。
    - `.scene.lock`
    - `components/` の `components/<component>/<artifact>/` には、記述子 `<component>.json` と `array_*.npy` が入ります。同じ部品に複数の成果物がある場合は索引で選びます。
      - `multiview_scene_inputs` は固定カメラ幾何、人物の観測・追跡・選別と三角測量骨格、引き継いだボール入力です。
      - `body_view_selection` は身体復元で使った視点・区間・crop・2D姿勢、`hmr2_features` はcropから得たHMR2画像特徴です。
      - `gvhmr` はGVHMRの復元区間とカメラ相対の身体パラメータ、`body_placement` はコート上の配置・有効性・身体メッシュです。
      - `scene_assembly` は統合に採用した結果です。
    - `exports/<artifact>/`
      - `scene.npz` は元フレーム軸のSceneResult v2配列、`scene.metadata.json` はカメラ校正・座標契約・有効数などの付帯情報です。

[シーンの保存契約](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/README.md#成果物)

**コピー用ツリー**

```text
multiview-v1/
├─ README.md
├─ manifest.json
├─ SHA256SUMS
├─ completion/
│  ├─ multiview-completion.csv
│  ├─ legacy-completion.csv
│  ├─ run.json
│  ├─ prepare.json
│  └─ pilot-verification.json
└─ videos/video_000/clips/clip_XXX/

clip_XXX/
├─ clip.json
├─ media/
│  └─ camN.mp4
└─ scene/
   ├─ scene.json
   ├─ .scene.lock
   ├─ components/
   └─ exports/<artifact>/
      ├─ scene.npz
      └─ scene.metadata.json

components/
├─ multiview_scene_inputs/
│  └─ <artifact>/
├─ body_view_selection/<artifact>/
├─ hmr2_features/<artifact>/
├─ gvhmr/<artifact>/
├─ body_placement/<artifact>/
└─ scene_assembly/<artifact>/
```

</details>

### multiview-v2

69クリップを新たに使う際の推奨版です。`clip_012`・`clip_015`・`clip_026` のボールを更新しました。同一ボリュームで v1 と hard link を共有した配置では約3.1 GB増です。

<details>
<summary>ファイルの役割とコピー用ツリー</summary>

- 版のルート
  - `README.md`・`manifest.json`・`SHA256SUMS`。`manifest.json` の `base` が v1 の manifest を固定し、`provenance.ball_revision` が差し替えの出典を記録します。
- `completion/`
  - v1 と同じ名前の完了表・実行記録です。新経路の完了表では再実行した3行の `seconds` が変わりました。
  - `ballrev1/` の `run.json` と `recording-*.json` に3クリップの再実行を記録します。
- `ball_revision/rev1/`
  - `clip_XXX_ball_positions.json` に `clip_012`・`clip_015`・`clip_026` の4カメラ分の2D位置を保存します。
  - `_review/` の3件の `clip_XXX/` に `report.md`・`undetermined.json`・確認資料があり、共通の `PROMPT.template.md` と `tools/` もあります。
- `videos/video_000/clips/clip_XXX/`（69件、クリップ内は v1 と同じ配置）
  - 再生成した3クリップの `scene.npz` は `ball_3d` と `ball_uv` が変わり、`ball_vis` も `clip_012` と `clip_026` で変わりました。人物配列は v1 と同一です。
  - 残り66クリップのファイルと全69クリップの元映像は、ローカル配置で v1 と hard link を共有します。

**コピー用ツリー**

```text
multiview-v2/
├─ README.md
├─ manifest.json
├─ SHA256SUMS
├─ completion/
│  └─ ballrev1/
│     ├─ run.json
│     └─ recording-*.json
├─ ball_revision/rev1/
│  ├─ clip_XXX_ball_positions.json
│  └─ _review/
│     ├─ clip_XXX/
│     │  ├─ report.md
│     │  └─ undetermined.json
│     ├─ PROMPT.template.md
│     └─ tools/
└─ videos/video_000/clips/clip_XXX/
```

</details>

### multiview-player-evaluation-v1

v1 の代表6クリップで人物検出・2D姿勢を採点し、身体復元の固定入力をそろえる版です。採点・推論には v1 の `media/camN.mp4` の元フレームを使います。このベンチマークで行った比較は [人物モデル比較（#2492）](Person-Model-Comparison-Overview)、固定条件は [疑似GT・採点・速度計測](Person-Model-Comparison-Methods) を参照してください。

<details>
<summary>ファイルの役割とコピー用ツリー</summary>

- 版の固定
  - `README.md`・`manifest.json`・`SHA256SUMS`。`manifest.json` は v1 の manifest SHA-256、6クリップの人物・カメラ・フレーム順、評価方針、疑似GTと監査成果物のハッシュを保持します。
  - `body_recovery_manifest.json` は各固定入力NPZ、元映像、採用component・配列、既存GVHMR結果への固定参照です。
- 品質と監査
  - `quality_counts.csv` はクリップ・視点・選手ごとの採点対象と除外理由を集計します。
  - `projection_audit.json` は投影・左右・顔の検査、ViTPoseと三角測量との残差、BBox余白を変えた場合の投影メッシュとの一致度を記録します。
  - `vitpose_smoke.json` は保存済みViTPoseによる対応付け・採点器の動作確認です。
- `clips/clip_XXX/`（6件）
  - `pseudo_gt.npz` は投影した疑似GTと品質マスク、`body_recovery_inputs.npz` は身体復元の固定入力です。
  - `camN.mp4` と `camN.png` は、cam0〜cam3 の疑似GT・観測・疑似BBoxを示す監査用オーバーレイと代表フレームです。

**コピー用ツリー**

```text
multiview-player-evaluation-v1/
├─ README.md
├─ manifest.json
├─ SHA256SUMS
├─ body_recovery_manifest.json
├─ quality_counts.csv
├─ projection_audit.json
├─ vitpose_smoke.json
└─ clips/clip_XXX/
   ├─ pseudo_gt.npz
   ├─ body_recovery_inputs.npz
   ├─ camN.mp4
   └─ camN.png
```

</details>

## データ仕様

### 収録と座標

- v1・v2 は cam0〜cam3 の固定4台、1920×1080、60000/1001 fps（約59.94）。同期時刻を数えると69クリップで計46,228フレーム、各クリップは235〜2,108フレームです。
- 人物評価v1は `clip_003`・`clip_057`・`clip_004`・`clip_013`・`clip_040`・`clip_028` の計3,414元フレームから、少なくとも1人のGVHMR実推論がある1,711時刻を選びます。4視点で **6,844画像**。選手ごとの採点対象は次の品質マスクで決めます。
- コート座標は右手系・メートル。Xが幅方向、Yが長さ方向、+Zが上で、原点はネット中央直下の床です。保存された `court_reference` の基準カメラとコート向きを使います。[コート座標と身体配置](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/visualization/player_view/README.ja.md)
- `scene.metadata.json` の `court_reference.camera_fits` はカメラ順に内部行列 `K`、コートからカメラへの回転 `R`、並進 `t` を保持します。カメラ座標は `R X_court + t`。校正は単一平面から得た無歪みpinhole近似です。
- 画像の x/y は左上原点で右／下が正方向です。人物評価の `keypoints_px` と rev1注釈は元解像度の画素座標。SceneResultの2D配列は `x / width`・`y / height` で、検出器の `(width−1, height−1)` による格子正規化とは変換が必要です。[観測と正規化の契約](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/README.md#座標対応)

### SceneResult v2の配列

配列の軸は `P` がクリップ内選手（本データでは4人）、`C` がカメラ、`T` が元フレーム、`J` がCOCO17です。`player_track_ids` と `camera_ids` で対応を取ります。

- **選手と身体**
  - `player_position` `(P,T,3)` と `player_yaw` `(P,T)` は、配置したSMPL joint 0のコート座標とyawです。
  - `smpl_body_pose`・`smpl_global_orient`・`smpl_betas`・`smpl_vertices_local` は、身体姿勢・描画用の向き・体形・ルート相対のメッシュです。
  - `player_observed`・`player_valid`・`player_heading_valid`・`player_smpl_valid` は `(P,T)`。ルートの棄却理由は `player_rejection_code` です。
  - **関節**
    - `player_kp_3d` `(P,T,J,3)` は三角測量COCO17です。有効性は `player_kp_3d_vis`、棄却理由は `player_kp_3d_rejection_code` を使います。
    - `human_kp_2d` `(P,C,T,J,2)` は2D観測、`human_kp_vis` `(P,C,T,J)` は可視性・スコアです。
- **コート**
  - `court_kp` `(C,T,14,2)` と `court_vis` `(C,T,14)` は、カメラローカル順のコート14点と可視性です。
- **ボール**
  - `ball_uv` `(C,T,2)` は採用した2D入力、`ball_vis` `(C,T)` は視点ごとの利用可否です。
  - `ball_3d` `(T,3)` は三角測量したコート上の位置です。有効性は `ball_3d_valid`、棄却理由は `ball_rejection_code` を使います。

棄却コードは0が有効です。無効座標は0で格納されるため、必ずマスクで有効性を判定します。`ball_vis` は採用した2D入力のマスクとして扱います。[SceneResult v2の検証コード](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/schema.py)

### 人物評価v1の疑似GTと固定入力

実推論フレームで有効な配置済みSMPLからCOCO17を回帰し、保存した `K, R, t` で各カメラに射影します。正の奥行きで画面内にある関節が12点以上なら、外接矩形の各辺を対応する幅・高さの10%ずつ広げ、`[0,width] × [0,height]` に収めて疑似BBoxを作ります。採点には複数視点の観測支持と遮蔽判定も使います。[疑似GTの生成と採点条件](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-multiview-player-evaluation/README.md)

- **`pseudo_gt.npz`**
  - **関節とBBox**
    - `joints_court_m` `(P,T,J,3)` と `keypoints_px` `(P,C,T,J,2)` はSMPL由来の3D疑似関節と投影画素です。欠測座標はNaNです。
    - `boxes_xyxy` と `mesh_boxes_xyxy` は `(P,C,T,4)` の疑似BBoxと投影メッシュ外接矩形です。生成できない枠はNaNです。
  - **採点対象と理由**
    - `gvhmr_inferred`・`scene_smpl_valid`・`root_rejection_code` は `(P,T)` の実推論フレーム、保存済みメッシュの有効性、ルート配置の棄却理由です。
    - `box_reasons` `(P,C,T)` と `joint_reasons` `(P,C,T,J)` は0が採点対象です。未推論、無効メッシュ、画面外・奥行き、支持不足、遮蔽などの最初の除外理由を格納します。コード表は manifest にあります。
  - **投影と観測の診断**
    - `cheirality`・`in_image`・`depth_m`・`same_view_observed`・`likely_inter_player_occlusion` は `(P,C,T,J)`。ViTPoseの観測 `vitpose_keypoints_xyc` は `(P,C,T,J,3)` です。人物／関節の支持数と残差も保存します。
- **`body_recovery_inputs.npz`**
  - **推論要求**
    - 選手ごとの採用視点は `selected_view_index (P,)`、選択視点の内部行列は `selected_intrinsic (P,3,3)`、区間は `segment_index (P,T)` です。
    - 実際に渡した正方形cropは `boxes_xys (P,T,3)`、姿勢は `keypoints_xyc (P,T,J,3)` です。実観測の有無を `selected_view_observed (P,T)` で示します。
  - **共通幾何と診断**
    - `K, R, t` は `(C,3,3)`・`(C,3,3)`・`(C,3)`。元フレームと時刻は `(T,)` です。
    - 三角測量骨格 `triangulated_joints_m (P,T,J,3)` と支持・棄却・追跡の曖昧さを保持します。

- **両NPZの時刻と順序**　`T` はクリップ全長で、COCO17の順序は manifest の `joint_order` で固定します。採点時刻はおおむね1フレームおきで、一部に連続する時刻があります。画像の採点には `evaluation_frames` にある0始まりの元フレーム番号を使います。
- **推論要求外**　身体復元の `segment_index=-1` は推論要求外で、そのcrop・姿勢はNaNです。

> [!IMPORTANT]
> 人物検出と2D姿勢の疑似GTは、GVHMR由来の配置済みSMPLに対する一致度を測る参照です。三角測量COCO17とViTPoseは観測支持・監査に使い、GT採点から外します。身体復元モデルの比較では固定入力をそろえて定性比較を行います。ボール3Dも2D座標からの三角測量です。v2 の3クリップでは、エージェントが2D座標を再注釈し、人が目視で確認して採用しました。位置が確定しない推定点も残ります。[人物比較の合意 #2492](https://github.com/Motoki0705/tennis-lab/issues/2492)・[ボール再注釈の受入記録](https://github.com/Motoki0705/tennis-lab/issues/1739#issuecomment-7131999600)

### 整合性と既知の問題

各版のディレクトリで `sha256sum -c SHA256SUMS` を実行します。v1・v2はルートの `README.md`・`manifest.json`・`SHA256SUMS` がこの一覧の対象外です。比較開始時に `sha256sum manifest.json` の値を固定し、再実行ではその期待値を `load_reference_frames(..., expected_sha256=...)` と `load_body_input_manifest(..., expected_sha256=...)` に渡します。人物評価v1の出典と照合する際は v1 の manifest の期待値にも従います。[manifest読込とチェックサム検証](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/evaluation/player_pose/bundle.py)

- **v1・v2共通**
  - ボール3Dは `clip_064` の270フレームで欠測します。再構成に使う2D座標の `observed`・`interpolated`・`candidate_supported`・`estimated` は等重みです。
  - 4人同時の身体配置は41,949/46,228フレームで、割合が最も低いのは `clip_016` の198/1,214です。GVHMRの出力はクリップ中央値で元フレームの約50%です。
  - 支持に使わなかった視点への関節投影誤差はクリップ中央値で median 24.8 px、p95 41.9 px。3D追跡のIDF1 80.42%（旧経路92.07%）は別収録の Meiji 3cam 未見3本での値です。
- **v1のボール**　`clip_012`・`clip_015`・`clip_026` は目視で品質に疑義があります。
- **v2のボール**
  - 差し替え後も3クリップで位置未確定の推定値を使用します。該当するのは `clip_012` の202、`clip_015` の78、`clip_026` の233フレームです。
  - `clip_012` のフレーム776〜823付近で再投影誤差が大きく、`clip_026` のフレーム1161で94 m/sの速度が残ります。
- **人物評価v1**　manifestの `reference_policy` と理由コード表、`quality_counts.csv`・`projection_audit.json` が品質情報の正本です。採点は対象選手の部分ラベルに対する recall・IoU・OKS・PCKなど。余分な検出の正誤は未確定で、precision・APは算出できません。[採点指標の定義](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/evaluation/player_pose/README.md#metric-definitions)

v1・v2の既知の問題の正本は、各 `manifest.json` の `known_issues` です。

## 各モデルでの利用可否

### 元映像・既存の固定入力から使える経路

人物検出・2D姿勢は既存の採点器で疑似GTを読めます。標準パイプラインと単眼PLCSは元映像を入力にできます。

- **人物検出**
  - **入口・変換**　元映像で推論し、人物評価v1を既存の採点器で読みます。予測を元画素の `xyxy` とスコアにそろえて `score_players` に渡します。
  - **評価・学習**　疑似GT評価で保存boxとの比較や候補モデルの検出recallに使えます。
  - **注意点・出典**　選手の部分ラベルです。既定DINOはCOCO事前学習で、各候補の追加学習データの重複は未確認です。[採点器](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/evaluation/player_pose/README.md)・[人物検出](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/player_detection/README.md)
- **2D姿勢**
  - **入口・変換**　同じ採点器に元画素に戻したCOCO17 `(x,y,confidence)` を渡します。Top-down比較では入力BBoxも固定します。
  - **評価・学習**　疑似GTで評価し、OKS・PCKと欠測率を併記します。
  - **注意点・出典**　ViTPoseは参照の観測支持にも関わります。候補の重みごとの学習データの重複は未確認です。[採点器](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/evaluation/player_pose/README.md)
- **`tennis_scene` 標準パイプライン**
  - **入口・変換**　`scripts.run_pipeline` に元動画とカメラIDを渡せます。統合出力は `load_scene_result` で読みます。一括入口 `run_video_batch` には別途 `dataset.json` で登録したデータセットが必要です。
  - **評価・学習**　新経路の保存結果を参照し、回帰を確認します。
  - **注意点・出典**　ダブルスは各側2人です。既定経路との違いを考慮します。[標準パイプライン](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/README.md)
- **単眼PLCS（#2475）**
  - **入口・変換**　元動画から `monocular_plcs_overrides` を明示選択できます。保存配列を使う場合は校正・crop・実観測マスク・画素COCO17を1人・1視点の `predict_monocular_sequence` 入力に組み立てます。版を直接渡す変換コードはありません。
  - **評価・学習**　単眼3D骨格と再投影の比較候補です。
  - **注意点・出典**　HTD-Refineは選択制で、骨格経路はSMPLメッシュの復元対象外です。使用checkpointの学習データは個別に確認します。[統合componentの契約](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/README.md#単眼-plcshtd-refine骨格推定の明示選択)
- **ボール2D検出**
  - **入口・変換**　元映像からフレーム窓を作れば推論できます。評価・学習用の `BallFrameStore` へは座標・フレーム同一性と教師種別を合わせる変換が必要です。rev1専用の変換コードはありません。
  - **評価・学習**　rev1の確認済み2D点との比較候補です。
  - **注意点・出典**　統合sceneの `ball_uv` は三角測量に採用した2D入力です。採点に使う注釈はrev1の元画素座標から選び、未確定点と区別します。[ボール検出の入力](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/ball_detection/data/README.md)

### 配列・幾何をモデルの契約へ変換する経路

多視点PLCS・BLCS・SLCS・`ball_refiner_3d` は入力の組み立てが必要です。保存ベンチマークを直接取り込む専用の変換コードは main にありません。

- **身体復元（HMR系）**
  - **入口・変換**　`load_body_input_manifest` で固定入力を読み、各モデルのcrop・カメラ・出力契約へ変換します。汎用HMR変換コードはありません。
  - **評価・学習**　同じ入力で定性・速度を比較します。GVHMRの保存結果も比較対象です。
  - **注意点・出典**　独立した人体メッシュGTと候補の学習データの重複は未確認です。[固定入力の仕様](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-multiview-player-evaluation/README.md)
- **PLCS（多視点）**
  - **入口・変換**　1選手ずつ多視点2D COCO17・コート点・マスク・基準をそろえ、`PLCSPredictor.predict_multiview_observations` へ渡します。版から学習用 `single_object / physical_v1` への変換コードはありません。
  - **評価・学習**　位置・向き・骨格の比較候補です。
  - **注意点・出典**　コート点順序・座標基準とcheckpoint互換性を確認します。絶対3D精度は独立ラベルが必要です。[PLCSの契約](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/plcs/README.md)・[多視点推論API](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/plcs/inference/predictor.py)
- **BLCS**
  - **入口・変換**　ボールとコートの多視点UV・マスクを `BLCSPredictor.predict_multiview_arrays` の窓入力に組み立てます。学習用の物理記録付き `single_object / physical_v1` への変換コードはありません。
  - **評価・学習**　ボール軌道の比較候補です。v2の保存3Dを幾何参照に使えます。
  - **注意点・出典**　合成データにある力・速度・イベント等の教師は別途必要です。[BLCSの契約](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/blcs/README.md)・[多視点推論API](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/blcs/inference/predictor.py)
- **SLCS**
  - **入口・変換**　構造化clip・採用済みsceneの完成マーカーと `dino_v3` トークン、収録単位のsplitを用意します。標準の疑似ラベル生成と `src.tasks.slcs.scripts.generate_dataset` は main にあります。保存ベンチマークを直接渡す変換コードはありません。
  - **評価・学習**　単眼の選手・ボール3Dの比較候補です。学習用にする場合は別版へ生成します。
  - **注意点・出典**　単眼ごとの窓・near/far順・座標契約を合わせます。既存実RGB設定は2人で、4人のsceneには対象選手と軸の定義が必要です。[SLCS入力](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/slcs/README.md)・[データ準備](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/slcs/generate_dataset/README.md)
- **`ball_refiner_3d`**
  - **入口・変換**　`ball_3d` と `ball_3d_valid` からメートル座標 `coordinates`、`missing = ~ball_3d_valid`、`fps` を組み立て、`scripts.predict` または `RefinerPredictor` に渡します。版からの変換コードはありません。
  - **評価・学習**　実映像上の欠測補完や再投影の比較候補です。
  - **注意点・出典**　FPSは重みに合わせます。約59.94 fpsを60 fpsの重みに入れる場合は明示的な再標本化が必要です。精度・イベントの採点には独立参照が必要です。[3D Refinerの推論契約](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/ball_refiner_3d/README.md)

### 学習データとの重複

> [!WARNING]
> `video_000` はデータセット内のIDです。`meiji_3cam` と `meiji_4cam` の `video_000` は別収録です。各 `projects.json` が指す元動画の作成日時は約4か月離れ、長さも異なります。

照合した学習データには、この4cam収録の映像は含まれません。派生重み・事前学習データやボール2D検出のChat由来映像との重複は未確認です。

- **SLCSの実RGB**
  - `train_real_rgb_temporal_domain_balanced.yaml` は `real_rgb_v1` の設定を継承し、同データの `video_000` はtrainです。生成元は別収録の `meiji_3cam` で、この学習データに `meiji_4cam` ベンチマークの映像は含まれません。
  - 保存済みassemblyのtrain映像39本のSHA-256（うちMeiji 36本）を、4camベンチマークの元映像276本と照合し、一致は0本でした。同じ `video_000/clip_000/cam0` でも3camは1,010フレーム、4camは356フレームで、実ファイルのSHA-256も異なります。[実RGB報告](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/reports/slcs-real-rgb.md)・[学習設定](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/slcs/configs/train_real_rgb_temporal_domain_balanced.yaml)・[教師生成設定](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-slcs-meiji-v9-full-build-v1/config.yaml)・[assembly記録](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-slcs-real-rgb-full-assembly-v1/assembly.json)
- **PLCS**
  - 現行の生成・学習契約はACCAD/AMASSを投影した合成データです。実RGB SLCSの教師生成で使った旧 `real-rgb-meiji-foot-e60-v1.ckpt` も、記録上は元モーション分離の合成データで適応しています。
  - 調べた学習経路に4cam映像の使用記録はありません。[現行生成設定](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/plcs/configs/generate_dataset.yaml)・[旧PLCS学習記録](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/slcs/000039-run-slcs-plcs-meiji-foot-e60-v1.md)
- **BLCS**
  - 記録のある物理v3のepoch 189重みは合成軌道で初期から学習しました。
  - 旧Meiji向け60epochの重みは、別収録の `meiji_3cam/video_000` から作った幾何教師と合成replayを使用しており、この4cam収録の映像は含まれません。[物理v3学習](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/blcs/000043-run-i1032-blcs-physics-v3-e200-s42.md)・[旧BLCS適応](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/slcs/000014-run-slcs-blcs-meiji-e60-v1.md)
- **`ball_refiner_3d`**
  - 確認したイベントヘッド付き回帰と #1032 物理headの学習はBLCSの合成ラリー `ball_refiner/single_object` を使用しました。これらの学習データに4cam映像は含まれません。[回帰の学習記録](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_refiner_3d/000011-run-i1014-3d-eventhead-regression-eventonly-s42-20261006-v1.md)・[物理headの学習記録](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_refiner_3d/000012-run-i1032-a-coords-s42-v1.md)
- **ボール2D検出**
  - 既定 `i935-mixed-ft-s42-epoch09.ckpt` のMeijiは別収録の `meiji_3cam` で、`video_002` がtrain、`video_000` が重み選定用valです。このMeiji分に4cam収録の映像は含まれません。学習にはTrackNet・Chat注釈も含み、Chat側の映像と4camの重複は未確認です。[採用重み](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/registry/deployments.yaml)・[動画分割設定](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/ball_detection/configs/generate_dataset.yaml)・[選定記録](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_refiner/000014-run-i935-mixed-ft-val-recall-s42-r16-20260929.md)
  - 実動画診断では、i935 と選択式の X3D/CSN＋DPT T32 の比較に `meiji_4cam/video_000` の `clip_000`・`clip_018` が使われています。X3D/CSN＋DPT T32 の学習データとの重複は未確認です。[実動画診断の記録](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000043-run-scene-x3d-dpt-20261116.md)

ここで照合したのは上記の学習経路です。その他の派生重み、事前学習コーパス、別エンコード等を含む全件の重複は未確認です。独立評価の前に使用checkpointの学習・調整・選定に使った元収録を照合し、重複した収録はその重みの独立評価から外します。ローカル3版は同じ4cam収録に由来し、Hugging Face 配布版もその派生です。

## 考えられる用途

- **人物検出・姿勢・身体復元の比較**
  - #2492 と同じ v1 ＋人物評価v1を使います。検出・姿勢は同じ画像・品質マスクで疑似GT採点し、身体復元は同じcrop・姿勢・校正で定性比較します。
- **既定モデル更新時の回帰確認**
  - v2、過去の再現には v1 を使います。元映像・設定・時間軸をそろえ、身体とボールの有効率、IDの連続性、欠測、未使用視点への投影誤差を比較します。
- **単眼・多視点3Dモデルの実映像評価**
  - v2、人物の固定入力には人物評価v1を使います。学習・選定に使った収録を除き、入力で使わなかった視点への再投影や参照との一致を測ります。実測3D精度には独立GTを要します。
- **ボール三角測量・補完の比較**
  - v2の再注釈3クリップでは、確定2Dと位置未確定区間を分けて集計します。`clip_064` は欠測補完の定性確認に使えます。
  - 参照視点を留保する比較では残りの視点だけで三角測量し、留保した視点で2D残差を測ります。
- **速度計測**
  - v1 ＋人物評価v1でフレーム・crop・バッチ・前後処理を固定します。共通の計測入口と条件は #2496 / PR #2497 を参照してください。
- **学習用の疑似ラベルへの転用**
  - v2を読み、別の出力先で対象タスクの契約と品質に合わせて生成します。この収録を学習に使った重みの独立評価には別収録を使います。

## 出典と関連 Issue・PR

ローカル3版の記述は 2026-11-25 を参照時点としています。各版の出典と採用条件は `README.md` と `manifest.json`、採点器と固定入力の契約は [人物評価コードの仕様](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/evaluation/player_pose/README.md) を参照してください。

- 関連するモデル・実験の索引は [研究モデル・基盤リファレンス](Research-and-Infra-Overview) にあります。
- 入力と系譜。[#1739 新経路](https://github.com/Motoki0705/tennis-lab/issues/1739)・[#2363 元映像と既存観測](https://github.com/Motoki0705/tennis-lab/issues/2363)・[#2458 ボール座標取り込み](https://github.com/Motoki0705/tennis-lab/issues/2458)・[#2445 3D追跡と選別](https://github.com/Motoki0705/tennis-lab/issues/2445)。
- v1の生成とv2の差し替え。[#2446 下流接続](https://github.com/Motoki0705/tennis-lab/issues/2446)・[PR #2470 新経路実装](https://github.com/Motoki0705/tennis-lab/pull/2470)・[#1739 ボール再注釈の反映記録](https://github.com/Motoki0705/tennis-lab/issues/1739#issuecomment-7133601727)。
- 人物評価v1の生成と利用。[#2495 人物評価基盤](https://github.com/Motoki0705/tennis-lab/issues/2495)・[PR #2498 固定入力と採点](https://github.com/Motoki0705/tennis-lab/pull/2498)・[#2492 人物モデル比較](https://github.com/Motoki0705/tennis-lab/issues/2492)・[#2496 速度計測](https://github.com/Motoki0705/tennis-lab/issues/2496)・[PR #2497 計測実装](https://github.com/Motoki0705/tennis-lab/pull/2497)。
- mainの実装。[SceneResult読込](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/archive.py)・[人物評価バンドルの読込](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/evaluation/player_pose/bundle.py)・[固定入力と疑似GTの生成](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-multiview-player-evaluation/build.py)・[単眼PLCS #2475](https://github.com/Motoki0705/tennis-lab/issues/2475)・[統合 PR #2536](https://github.com/Motoki0705/tennis-lab/pull/2536)。
