# 人体メッシュ再構成（FastHMR と GVHMR）の比較

## 結果と採否

**2026-11-26、ユーザーは速度の優位が得られなかったため FastHMR への置き換えを見送りました。** CameraHMR 構成の PT16 は実行できましたが、比較した全系列 batch で HMR2特徴＋GVHMR の PT16 より遅く、TRT16 は書き出しで停止しました。既定 `recipe=standard` は GVHMR です。CameraHMR 構成は `recipe=fasthmr` で明示選択できます。 [ユーザー判断の記録](https://github.com/Motoki0705/tennis-lab/issues/2494#issuecomment-7178978237)・[別経路の実装 #2501](https://github.com/Motoki0705/tennis-lab/pull/2501)

6クリップの固定入力で速度・メモリと描画可否を調べました。身体復元の品質は定性評価のみが可能で、同期動画を用いた目視評価は未実施です。

## 構成と入出力

- **現行 HMR2特徴＋GVHMR**
  - HMR2 `epoch=10-step=25000.ckpt`、4D-Humans の参照版 `efe18deff163b29dff87ddbd575fa29b716a356c`。GVHMR `gvhmr_siga24_release.ckpt`、上流参照版 `ee960bb6e2ea2d381aa97f08e9b71ef320b624b1`。
  - 選択視点の crop から HMR2画像特徴を計算し、2D関節などを用いて時系列の GVHMR 推論を行う。身体パラメータ v2 を配置に使う。
- **FastHMR CameraHMR**
  - 公式コード `dc5c8daf0beea56a419c631f494ef7bd7ce35d3c`、公開重み revision `898332e1059fc0579f986e03cab11471d4e27b65`。 `camerahmr.pth.tr`、専用 diffusion decoder、共通 VAE、CameraHMR と SMPL の登録制資産。
  - 固定 crop で YOLO11x セグメンテーション、HumanFoV、両向き Mask-ToMe 特徴、diffusion/VAE、HybrIK、native SMPL への変換を実行。身体パラメータ v3 を配置に使う。
- **FastHMR HMR 2.0 ベース**
  - layer-merged 重みと専用 diffusion decoder が公開されている構成。
  - 公開デモの Mask-ToMe が CameraHMR 側のみ対応し、この比較の構成では実行不能。

[現行重みと利用条件](https://github.com/Motoki0705/tennis-lab/blob/main/LICENSES.md#third-party-weights-and-body-model-assets)・[FastHMR 公式構成と固定版](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/FASTHMR.md)

FastHMR は同じ `body_view_selection` を使い、選手ID、選択カメラ、元フレーム時刻、正方形 crop を引き継ぎます。選手・視点別の連続したリクエスト区間を最大243サンプルの窓に分け、末尾は実長で処理します。HumanFoV の入力と配置前の焦点距離換算は公式デモに従い、固定の校正はコートへの配置で使います。 [共通の身体入力](Person-Model-Comparison-Methods)・[FastHMR の固定入力と出力](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/FASTHMR.md#固定入力と出力)

v3 はカメラ座標（右・下・前方）の root と23局所関節の axis-angle、人物内で平均した betas、メートル単位の並進を保存します。FastHMR の native SMPL は6,890頂点で、COCO17 と骨盤を回帰して既存の `body_placement` に渡します。配置は共通のコート座標系へ変換し、`SceneResult` は共通21関節・配置済み頂点・有効性を出力します。現行の GVHMR と SMPL-X 系の実装の入出力は標準経路を参照してください。 [FastHMR component](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/components/fasthmr.py)・[標準の身体配置と出力](Component-3D-Reconstruction-and-Tooling)

### 重みと利用条件

- CameraHMR の `cam_model_cleaned.ckpt`、`smpl_mean_params.npz`、`SMPL_NEUTRAL.pkl` は公式サイトで登録・同意して取得する資産です。記録の条件は非商用研究・再配布禁止です。 [登録制配布と利用条件](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/FASTHMR.md#資産と設定)
- FastHMR の公開モデルカードには Apache-2.0 の記載があります。固定版コードのリポジトリ全体に適用される LICENSE は未確認で、コードは固定した外部 checkout を使います。YOLO11x-seg は AGPL-3.0 の配布版を評価に使用し、`J_regressor_h36m.npy` のファイル単体の条件は未確認です。 [FastHMR の資産一覧と条件](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/FASTHMR.md#資産と設定)
- 現行の HMR2.0 のコードは MIT、GVHMR と SMPL / SMPL-X には非商用の条件があります。重みや変換物を採用・配布する条件は使用資産ごとに確認します。 [第三者資産の記録](https://github.com/Motoki0705/tennis-lab/blob/main/LICENSES.md)

## PT16・TRT16 の速度と VRAM

固定24系列、16フレーム/系列、各条件300反復の同期込みの速度です。系列 batch は一反復に投入した系列数で、**ms/系列は ms/batch ÷ 系列 batch**、**ms/人・フレームは ms/batch ÷（系列 batch × 16）**です。NVML はデバイス全体のサンプル最大値、torch はプロセス内 allocator の最大値です。 [FastHMR の計時と基準](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000095-run-fasthmr-camerahmr-pt16-speed.md)・[表示単位と計時](Person-Model-Comparison-Methods)

狭い画面では、原寸 SVG を拡大するか、折りたたみのテキスト表を横にスクロールして数値を確認できます。

<!-- wiki-assets:begin body-recovery-fasthmr-vs-gvhmr/hmr-b1-speed -->

### 身体復元の速度と VRAM · 系列 B1

![身体復元の速度と VRAM · 系列 B1。固定 24 系列（各 16 フレーム）・RTX 5060 Ti・同期 wall。NVML はデバイス全体。 FastHMR は CPU 2・特徴 B4、現行は CPU 4・特徴 B16。計時経路が異なるため参考比較。 身体復元は定性評価のみ。目視評価は未実施。 数値と状態は直下のテキスト表を参照。](assets/body-recovery-fasthmr-vs-gvhmr/hmr-b1-speed.svg)

[SVG 原寸](assets/body-recovery-fasthmr-vs-gvhmr/hmr-b1-speed.svg) · [互換 PNG](assets/body-recovery-fasthmr-vs-gvhmr/hmr-b1-speed.png)

固定 24 系列（各 16 フレーム）・RTX 5060 Ti・同期 wall。NVML はデバイス全体。 FastHMR は CPU 2・特徴 B4、現行は CPU 4・特徴 B16。計時経路が異なるため参考比較。 身体復元は定性評価のみ。目視評価は未実施。

<details>
<summary>身体復元の速度と VRAM · 系列 B1のテキスト表</summary>

| 経路 / Backend | P50 (ms/系列) | P95 (ms/系列) | NVML (MiB) | 状態 |
| --- | ---: | ---: | ---: | --- |
| HMR2 + GVHMR PT16 | 492.28 | 558.10 | 4926.1 | PT32 差未判定 |
| HMR2 + GVHMR TRT16 | 408.72 | 436.20 | 1994.1 | PT32 差未判定 |
| FastHMR CameraHMR PT16 | 1090.92 | 1291.98 | 4934.1 | 参考・経路差 |

</details>

<!-- wiki-assets:end body-recovery-fasthmr-vs-gvhmr/hmr-b1-speed -->

<!-- wiki-assets:begin body-recovery-fasthmr-vs-gvhmr/hmr-b1-wall-vram -->

### 身体復元の遅延と VRAM · 系列 B1

![身体復元の遅延と VRAM · 系列 B1。固定 24 系列（各 16 フレーム）・RTX 5060 Ti・同期 wall。NVML はデバイス全体。 FastHMR は CPU 2・特徴 B4、現行は CPU 4・特徴 B16。計時経路が異なるため参考比較。 身体復元は定性評価のみ。目視評価は未実施。 数値と状態は直下のテキスト表を参照。](assets/body-recovery-fasthmr-vs-gvhmr/hmr-b1-wall-vram.svg)

[SVG 原寸](assets/body-recovery-fasthmr-vs-gvhmr/hmr-b1-wall-vram.svg) · [互換 PNG](assets/body-recovery-fasthmr-vs-gvhmr/hmr-b1-wall-vram.png)

固定 24 系列（各 16 フレーム）・RTX 5060 Ti・同期 wall。NVML はデバイス全体。 FastHMR は CPU 2・特徴 B4、現行は CPU 4・特徴 B16。計時経路が異なるため参考比較。 身体復元は定性評価のみ。目視評価は未実施。

<details>
<summary>身体復元の遅延と VRAM · 系列 B1のテキスト表</summary>

| 経路 / Backend | P50 (ms/人・フレーム) | NVML (MiB) | 状態 |
| --- | ---: | ---: | --- |
| HMR2 + GVHMR PT16 | 30.77 | 4926.1 | PT32 差未判定 |
| HMR2 + GVHMR TRT16 | 25.54 | 1994.1 | PT32 差未判定 |
| FastHMR CameraHMR PT16 | 68.18 | 4934.1 | 参考・経路差 |

</details>

<!-- wiki-assets:end body-recovery-fasthmr-vs-gvhmr/hmr-b1-wall-vram -->

<details>
<summary>系列 B2 の速度表と遅延・VRAM グラフ</summary>

<!-- wiki-assets:begin body-recovery-fasthmr-vs-gvhmr/hmr-b2-speed -->

### 身体復元の速度と VRAM · 系列 B2

![身体復元の速度と VRAM · 系列 B2。固定 24 系列（各 16 フレーム）・RTX 5060 Ti・同期 wall。NVML はデバイス全体。 FastHMR は CPU 2・特徴 B4、現行は CPU 4・特徴 B16。計時経路が異なるため参考比較。 身体復元は定性評価のみ。目視評価は未実施。 数値と状態は直下のテキスト表を参照。](assets/body-recovery-fasthmr-vs-gvhmr/hmr-b2-speed.svg)

[SVG 原寸](assets/body-recovery-fasthmr-vs-gvhmr/hmr-b2-speed.svg) · [互換 PNG](assets/body-recovery-fasthmr-vs-gvhmr/hmr-b2-speed.png)

固定 24 系列（各 16 フレーム）・RTX 5060 Ti・同期 wall。NVML はデバイス全体。 FastHMR は CPU 2・特徴 B4、現行は CPU 4・特徴 B16。計時経路が異なるため参考比較。 身体復元は定性評価のみ。目視評価は未実施。

<details>
<summary>身体復元の速度と VRAM · 系列 B2のテキスト表</summary>

| 経路 / Backend | P50 (ms/系列) | P95 (ms/系列) | NVML (MiB) | 状態 |
| --- | ---: | ---: | ---: | --- |
| HMR2 + GVHMR PT16 | 490.77 | 548.49 | 4910.1 | PT32 差未判定 |
| HMR2 + GVHMR TRT16 | 404.24 | 422.80 | 1994.1 | PT32 差未判定 |
| FastHMR CameraHMR PT16 | 1259.53 | 1690.69 | 4934.1 | 参考・経路差 |

</details>

<!-- wiki-assets:end body-recovery-fasthmr-vs-gvhmr/hmr-b2-speed -->

<!-- wiki-assets:begin body-recovery-fasthmr-vs-gvhmr/hmr-b2-wall-vram -->

### 身体復元の遅延と VRAM · 系列 B2

![身体復元の遅延と VRAM · 系列 B2。固定 24 系列（各 16 フレーム）・RTX 5060 Ti・同期 wall。NVML はデバイス全体。 FastHMR は CPU 2・特徴 B4、現行は CPU 4・特徴 B16。計時経路が異なるため参考比較。 身体復元は定性評価のみ。目視評価は未実施。 数値と状態は直下のテキスト表を参照。](assets/body-recovery-fasthmr-vs-gvhmr/hmr-b2-wall-vram.svg)

[SVG 原寸](assets/body-recovery-fasthmr-vs-gvhmr/hmr-b2-wall-vram.svg) · [互換 PNG](assets/body-recovery-fasthmr-vs-gvhmr/hmr-b2-wall-vram.png)

固定 24 系列（各 16 フレーム）・RTX 5060 Ti・同期 wall。NVML はデバイス全体。 FastHMR は CPU 2・特徴 B4、現行は CPU 4・特徴 B16。計時経路が異なるため参考比較。 身体復元は定性評価のみ。目視評価は未実施。

<details>
<summary>身体復元の遅延と VRAM · 系列 B2のテキスト表</summary>

| 経路 / Backend | P50 (ms/人・フレーム) | NVML (MiB) | 状態 |
| --- | ---: | ---: | --- |
| HMR2 + GVHMR PT16 | 30.67 | 4910.1 | PT32 差未判定 |
| HMR2 + GVHMR TRT16 | 25.27 | 1994.1 | PT32 差未判定 |
| FastHMR CameraHMR PT16 | 78.72 | 4934.1 | 参考・経路差 |

</details>

<!-- wiki-assets:end body-recovery-fasthmr-vs-gvhmr/hmr-b2-wall-vram -->

</details>

<details>
<summary>系列 B4 の速度表と遅延・VRAM グラフ</summary>

<!-- wiki-assets:begin body-recovery-fasthmr-vs-gvhmr/hmr-b4-speed -->

### 身体復元の速度と VRAM · 系列 B4

![身体復元の速度と VRAM · 系列 B4。固定 24 系列（各 16 フレーム）・RTX 5060 Ti・同期 wall。NVML はデバイス全体。 FastHMR は CPU 2・特徴 B4、現行は CPU 4・特徴 B16。計時経路が異なるため参考比較。 身体復元は定性評価のみ。目視評価は未実施。 数値と状態は直下のテキスト表を参照。](assets/body-recovery-fasthmr-vs-gvhmr/hmr-b4-speed.svg)

[SVG 原寸](assets/body-recovery-fasthmr-vs-gvhmr/hmr-b4-speed.svg) · [互換 PNG](assets/body-recovery-fasthmr-vs-gvhmr/hmr-b4-speed.png)

固定 24 系列（各 16 フレーム）・RTX 5060 Ti・同期 wall。NVML はデバイス全体。 FastHMR は CPU 2・特徴 B4、現行は CPU 4・特徴 B16。計時経路が異なるため参考比較。 身体復元は定性評価のみ。目視評価は未実施。

<details>
<summary>身体復元の速度と VRAM · 系列 B4のテキスト表</summary>

| 経路 / Backend | P50 (ms/系列) | P95 (ms/系列) | NVML (MiB) | 状態 |
| --- | ---: | ---: | ---: | --- |
| HMR2 + GVHMR PT16 | 481.23 | 495.87 | 4910.1 | PT32 差未判定 |
| HMR2 + GVHMR TRT16 | 410.24 | 427.26 | 1994.1 | PT32 差未判定 |
| FastHMR CameraHMR PT16 | 807.67 | 998.37 | 4934.1 | 参考・経路差 |

</details>

<!-- wiki-assets:end body-recovery-fasthmr-vs-gvhmr/hmr-b4-speed -->

<!-- wiki-assets:begin body-recovery-fasthmr-vs-gvhmr/hmr-b4-wall-vram -->

### 身体復元の遅延と VRAM · 系列 B4

![身体復元の遅延と VRAM · 系列 B4。固定 24 系列（各 16 フレーム）・RTX 5060 Ti・同期 wall。NVML はデバイス全体。 FastHMR は CPU 2・特徴 B4、現行は CPU 4・特徴 B16。計時経路が異なるため参考比較。 身体復元は定性評価のみ。目視評価は未実施。 数値と状態は直下のテキスト表を参照。](assets/body-recovery-fasthmr-vs-gvhmr/hmr-b4-wall-vram.svg)

[SVG 原寸](assets/body-recovery-fasthmr-vs-gvhmr/hmr-b4-wall-vram.svg) · [互換 PNG](assets/body-recovery-fasthmr-vs-gvhmr/hmr-b4-wall-vram.png)

固定 24 系列（各 16 フレーム）・RTX 5060 Ti・同期 wall。NVML はデバイス全体。 FastHMR は CPU 2・特徴 B4、現行は CPU 4・特徴 B16。計時経路が異なるため参考比較。 身体復元は定性評価のみ。目視評価は未実施。

<details>
<summary>身体復元の遅延と VRAM · 系列 B4のテキスト表</summary>

| 経路 / Backend | P50 (ms/人・フレーム) | NVML (MiB) | 状態 |
| --- | ---: | ---: | --- |
| HMR2 + GVHMR PT16 | 30.08 | 4910.1 | PT32 差未判定 |
| HMR2 + GVHMR TRT16 | 25.64 | 1994.1 | PT32 差未判定 |
| FastHMR CameraHMR PT16 | 50.48 | 4934.1 | 参考・経路差 |

</details>

<!-- wiki-assets:end body-recovery-fasthmr-vs-gvhmr/hmr-b4-wall-vram -->

</details>

<details>
<summary>現行経路と FastHMR の追加計時・スループット・allocator</summary>

GPU と wall は P50 / P95 です。GPU と batch あたりの wall は ms/batch、人・フレームあたりの wall は ms/人・フレーム、スループットは人・フレーム/秒です。torch は allocated / reserved（MiB）です。

- **系列 B1**
  - **HMR2＋GVHMR PT16**。GPU 140.60 / 144.34、wall / batch 492.28 / 558.10、wall / 人・フレーム 30.77 / 34.88、スループット 31.82、torch 4,337.5 / 4,484.0。
  - **HMR2＋GVHMR TRT16**。GPU 57.73 / 58.64、wall / batch 408.72 / 436.20、wall / 人・フレーム 25.54 / 27.26、スループット 38.85、torch 49.6 / 54.0。
  - **FastHMR CameraHMR PT16**。GPU 665.54 / 836.33、wall / batch 1,090.92 / 1,291.98、wall / 人・フレーム 68.18 / 80.75、スループット 14.42、torch 4,299.8 / 4,466.0。
- **系列 B2**
  - **HMR2＋GVHMR PT16**。GPU 266.69 / 273.86、wall / batch 981.53 / 1,096.98、wall / 人・フレーム 30.67 / 34.28、スループット 31.92、torch 4,337.6 / 4,468.0。
  - **HMR2＋GVHMR TRT16**。GPU 112.90 / 114.06、wall / batch 808.49 / 845.60、wall / 人・フレーム 25.27 / 26.43、スループット 39.43、torch 49.6 / 54.0。
  - **FastHMR CameraHMR PT16**。GPU 1,590.75 / 2,184.39、wall / batch 2,519.06 / 3,381.37、wall / 人・フレーム 78.72 / 105.67、スループット 12.21、torch 4,299.8 / 4,466.0。
- **系列 B4**
  - **HMR2＋GVHMR PT16**。GPU 514.03 / 519.55、wall / batch 1,924.92 / 1,983.49、wall / 人・フレーム 30.08 / 30.99、スループット 33.16、torch 4,337.6 / 4,468.0。
  - **HMR2＋GVHMR TRT16**。GPU 222.54 / 224.11、wall / batch 1,640.96 / 1,709.06、wall / 人・フレーム 25.64 / 26.70、スループット 38.83、torch 49.6 / 54.0。
  - **FastHMR CameraHMR PT16**。GPU 1,947.84 / 2,459.11、wall / batch 3,230.67 / 3,993.48、wall / 人・フレーム 50.48 / 62.40、スループット 19.20、torch 4,299.8 / 4,466.0。

</details>

- FastHMR PT16 の wall P50 は同じ batch の現行 PT16 比で2.22 / 2.57 / 1.68倍でした。batch 1 では FastHMR 68.18 ms/人・フレーム、現行 PT16 30.77、現行 TRT16 25.54でした。
- カメラ・crop は共通で、実装の CPU スレッド数と内部 batch は異なります。FastHMR は PyTorch 2スレッド、系列は逐次、特徴を4 cropずつ抽出しました。現行は4スレッドで HMR2特徴を16 cropずつ抽出し、GVHMR は指定系列 batch をまとめて推論しました。
- wall はデコード済み BGR と固定 BBox から身体パラメータまでです。crop、転送、補助モデル、カメラ変換、HybrIK、native SMPL への変換と末尾同期を含みます。動画デコード、配置以降、全経路の計時は範囲外です。
- FastHMR の batch 1 の model GPU P50 は665.54 ms。段別 P50 は CameraHMR 両向き特徴339.66 ms、HumanFoV 182.13 ms、YOLO11x-seg 89.32 ms、diffusion/VAE 両向き40.85 msです。各段の中央値と反復全体の中央値は別々に集計しています。

[段別速度・VRAM の JSON](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-fasthmr-camerahmr-pt16-speed/speed-summary.json)・[現行経路の再計時 JSON](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-person-model-speed-low-precision/cases.json)

### PT32 の旧計時と比較できなかった条件

現行 HMR2特徴＋GVHMR の PT32 は、バッチ終端の同期を修正する前に測った暫定値です。 [初回の全条件](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-person-model-speed-baseline/cases.csv)

<!-- wiki-assets:begin body-recovery-fasthmr-vs-gvhmr/hmr-historical -->

### 身体復元の旧計時と未計測条件

![身体復元の旧計時と未計測条件。初回の壁時計はバッチ終端同期の修正前。NVML は全体。初回の出力差基準と再計時の判定は別。 FastHMR HMR 2.0 ベースは公開 Mask-ToMe の適用外。 数値と状態は直下のテキスト表を参照。](assets/body-recovery-fasthmr-vs-gvhmr/hmr-historical.svg)

[SVG 原寸](assets/body-recovery-fasthmr-vs-gvhmr/hmr-historical.svg) · [互換 PNG](assets/body-recovery-fasthmr-vs-gvhmr/hmr-historical.png)

初回の壁時計はバッチ終端同期の修正前。NVML は全体。初回の出力差基準と再計時の判定は別。 FastHMR HMR 2.0 ベースは公開 Mask-ToMe の適用外。

<details>
<summary>身体復元の旧計時と未計測条件のテキスト表</summary>

| 経路 / Backend | P50 (ms/系列) | P95 (ms/系列) | NVML (MiB) | 状態 |
| --- | ---: | ---: | ---: | --- |
| **初回 · 系列 B1** | | | | |
| HMR2 + GVHMR PT32 | 767.84 | 814.05 | 3670.1 | 旧計時 |
| HMR2 + GVHMR PT16 | 509.66 | 555.17 | 4926.1 | 旧計時 |
| HMR2 + GVHMR TRT16 | — | — | 1994.1 | 初回の出力差基準不成立 |
| **初回 · 系列 B2** | | | | |
| HMR2 + GVHMR PT32 | 761.50 | 822.77 | 3670.1 | 旧計時 |
| HMR2 + GVHMR PT16 | 501.36 | 529.81 | 4910.1 | 旧計時 |
| HMR2 + GVHMR TRT16 | — | — | 1994.1 | 初回の出力差基準不成立 |
| **初回 · 系列 B4** | | | | |
| HMR2 + GVHMR PT32 | 761.21 | 809.33 | 3672.1 | 旧計時 |
| HMR2 + GVHMR PT16 | 483.77 | 513.46 | 4910.1 | 旧計時 |
| HMR2 + GVHMR TRT16 | — | — | 1994.1 | 初回の出力差基準不成立 |
| **FastHMR の補助試行** | | | | |
| FastHMR CameraHMR PT32 | — | — | — | 8 フレームの動作確認のみ |
| FastHMR CameraHMR TRT16 | — | — | — | 書き出し失敗・実行不能 |

</details>

<!-- wiki-assets:end body-recovery-fasthmr-vs-gvhmr/hmr-historical -->

<details>
<summary>現行 PT32 の旧計時の補足</summary>

GPU と wall は P50 / P95 です。GPU と batch あたりの wall は ms/batch、人・フレームあたりの wall は ms/人・フレーム、スループットは人・フレーム/秒です。torch は allocated / reserved（MiB）です。

- **系列 B1**
  - **HMR2＋GVHMR PT32**。GPU 403.92 / 407.99、wall / batch 767.84 / 814.05、wall / 人・フレーム 47.99 / 50.88、スループット 20.77、torch 3,012.9 / 3,230.0。
- **系列 B2**
  - **HMR2＋GVHMR PT32**。GPU 794.44 / 800.38、wall / batch 1,523.00 / 1,645.53、wall / 人・フレーム 47.59 / 51.42、スループット 20.82、torch 3,013.0 / 3,230.0。
- **系列 B4**
  - **HMR2＋GVHMR PT32**。GPU 1,578.67 / 1,588.05、wall / batch 3,044.84 / 3,237.33、wall / 人・フレーム 47.58 / 50.58、スループット 20.88、torch 3,013.0 / 3,232.0。

</details>

- **FastHMR CameraHMR**
  - PT32。保存済み8フレームの動作確認のみ。全系列の速度・VRAM は未計測。
  - PT16。系列 batch 1/2/4 の速度と VRAM を参考値として計測。新規計時の出力差は PT32未計測。
  - TRT16。書き出しで停止。全 batch の計時・VRAM・出力差は実行不能。
- **FastHMR HMR 2.0**
  - PT32。実行不能。
  - PT16。実行不能。
  - TRT16。実行不能。

FastHMR HMR 2.0 の全条件は、公開の Mask-ToMe パッチがその backbone へ適用されないため、比較に必要な構成を実行できません。公開デモには layer merging と diffusion を使う構成があります。 [対象3構成の実行可否](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/FASTHMR.md#公式構成と実行条件)

CameraHMR の TRT16 は実 crop・batch 1・256 × 256 で2経路を試しました。`torch.export` は cuDNN の TF32 問い合わせで、TorchScript は Lightning の Trainer 参照で停止しました。どちらも ONNX と engine の生成前です。マスクをゼロにすると特徴や betas が変わることも確認し、入力依存の Mask-ToMe を保つ必要がありました。書き出し方法を変えた再試行は未実施です。 [書き出し試行の記録](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000093-run-fasthmr-camerahmr-trt-export-probe.md)

## 保存済み PT32 との出力差

FastHMR CameraHMR の初回試行は、1選手・選択カメラ1台の8フレーム、特徴 batch 4、seed 0、TF32 無効です。PT32 と PT16 の両方で有限な69次元の局所 SMPL 姿勢、6,890頂点と COCO17 を得ました。次はカメラ座標での同じモデルの出力間距離です。 [8フレーム試行](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000092-run-fasthmr-camerahmr-smoke.md)・[測定 JSON](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-fasthmr-camerahmr-smoke/observations.json)

- **COCO17 関節**（136 件）。中央値 15.76 mm、P95 45.12 mm、最大 46.02 mm。
- **SMPL 頂点**（55,120 件）。中央値 15.78 mm、P95 45.19 mm、最大 46.86 mm。
- **カメラ並進**（8 件）。中央値 15.39 mm、P95 42.99 mm、最大 43.26 mm。

このサンプルの関節差 P95 は共通基準の10 mmを超えました。新規の速度計測では全系列での PT32 推論・出力差判定を行っていません。身体の精度比較に独立した参照がなく、FastHMR の結果は速度の参考値として記録しました。 [共通基準と計測方針](Person-Model-Comparison-Methods)

現行経路の初回速度入力では、HMR2特徴＋GVHMR PT16 は保存済みの判定を通過し、TRT16 はカメラ座標の関節差で不成立でした。新規の同期込み計時の出力差は「PT32未計測」です。 [初回の判定の数値](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-person-model-speed-baseline/cases.json)

<details>
<summary>現行経路の初回 PT32 出力差の判定</summary>

- **系列 B1**
  - PT16。関節差 P95 6.16 mm、回転差 P95 0.068 度、当時は通過。
  - TRT16。関節差 P95 21.79 mm、回転差 P95 0.179 度、当時は不成立。
- **系列 B2**
  - PT16。関節差 P95 5.46 mm、回転差 P95 0.070 度、当時は通過。
  - TRT16。関節差 P95 21.79 mm、回転差 P95 0.179 度、当時は不成立。
- **系列 B4**
  - PT16。関節差 P95 5.34 mm、回転差 P95 0.069 度、当時は通過。
  - TRT16。関節差 P95 21.79 mm、回転差 P95 0.179 度、当時は不成立。

</details>

## 同期比較用の成果と目視の状態

代表6クリップの1,711サンプル時刻・6,617人フレームで FastHMR PT16 を推論し、同じ選手・選択視点・crop・タイムラインで保存済みの GVHMR 成果と並べました。配置後に描画可能な人フレームは GVHMR 6,597、FastHMR 6,604でした。この件数は表示の可否を表します。 [比較用メッシュの入力と出力](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000094-run-fasthmr-camerahmr-pt16-review.md)

4カメラ × 6クリップの同期比較動画24本を作り、配置前の選択ビューと配置後の再投影・3Dを見られるようにしました。動画はローカルに保管しており、Wiki には載せていません。速度で見送りが決まったため、人による定性評価は未実施です。 [目視用成果を生成した記録](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000094-run-fasthmr-camerahmr-pt16-review.md)・[見送りと目視の扱い](https://github.com/Motoki0705/tennis-lab/issues/2494#issuecomment-7178978237)

## 明示選択する方法

固定版の公式コードと、利用条件に同意して取得した資産を用意します。パイプラインの起動引数またはデータセット用 overrides に、次のように指定します。 `gvhmr.enabled=true` は身体復元段を有効にするフラグです。 [設定・依存・必要な資産](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/FASTHMR.md#資産と設定)

- `recipe=fasthmr`
- `+fasthmr={repository:FastHMR,assets:fasthmr,backend:pt16,feature_batch_size:16,seed:0}`

この例の特徴 batch 16 は設定例で、比較計時は4です。PT16 は CUDA autocast と YOLO の half を使い、カメラ変換・HybrIK・SMPL 幾何は FP32 です。計画と公開時に資産8点を固定 SHA-256 と照合し、`+execution.fasthmr=load` は同じ実行設定・入力系譜のコンポーネント生成成果を要求します。標準の保存済み成果との互換性、別 recipe の保存と再利用、異なる精度での公開拒否を回帰確認しました。 [recipe の動作と回帰 #2501](https://github.com/Motoki0705/tennis-lab/pull/2501)・[固定資産のコード](https://github.com/Motoki0705/tennis-lab/blob/main/src/submodules/models/fasthmr/assets.py)

## 出典・関連ページ

本文の比較・判断記録の参照時点は 2026-11-26 です。

- [FastHMR の実行契約](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/FASTHMR.md)
- [FastHMR PT16 速度](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-fasthmr-camerahmr-pt16-speed/speed-summary.json)
- [現行 PT16/TRT16](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-person-model-speed-low-precision/cases.csv)
- [人物モデル比較の概要](Person-Model-Comparison-Overview)
- [Pillar I: 標準パイプライン全体仕様](Tennis-Scene-Pipeline-Overview)
- [身体復元・配置の標準経路](Component-3D-Reconstruction-and-Tooling)
- [推論最適化の経緯](Tennis-Scene-History-and-Optimizations)

### 図表の正本

- [`run-fasthmr-camerahmr-pt16-speed/speed-summary.json`](https://github.com/Motoki0705/tennis-lab/blob/8d629a35289f475e514291167435c333876afdd2/knowledge/runs/run-fasthmr-camerahmr-pt16-speed/speed-summary.json)
- [`run-fasthmr-camerahmr-smoke/observations.json`](https://github.com/Motoki0705/tennis-lab/blob/8d629a35289f475e514291167435c333876afdd2/knowledge/runs/run-fasthmr-camerahmr-smoke/observations.json)
- [`run-fasthmr-camerahmr-trt-export-probe/trt-export.json`](https://github.com/Motoki0705/tennis-lab/blob/8d629a35289f475e514291167435c333876afdd2/knowledge/runs/run-fasthmr-camerahmr-trt-export-probe/trt-export.json)
- [`run-person-model-speed-baseline/cases.csv`](https://github.com/Motoki0705/tennis-lab/blob/8d629a35289f475e514291167435c333876afdd2/knowledge/runs/run-person-model-speed-baseline/cases.csv)
- [`run-person-model-speed-low-precision/cases.csv`](https://github.com/Motoki0705/tennis-lab/blob/8d629a35289f475e514291167435c333876afdd2/knowledge/runs/run-person-model-speed-low-precision/cases.csv)
