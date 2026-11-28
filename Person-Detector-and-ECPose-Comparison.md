# 人物検出・統合モデル（ECPose）の比較

人物検出の画像 B1 では RF-DETR-L TRT16 が現行の DINO Swin-L TRT16 より短い時間で同程度の R50 を得ました。検出と姿勢を一度に返す ECPose は小人物の取りこぼしが多く、下流で試す候補から外れました。

## 比較の対象

検出器単体の置換と、DINO＋ViTPose-H を全画面から検出・pose を推定する ECPose に置換する場合を調べました。両方とも、同じ6,844画像・26,276選手 BBox の疑似GTで採点しています。統合モデルの pose は検出できなかった選手も含めて集計します。 [比較方法](Person-Model-Comparison-Methods)・[実験記録 #2487](https://github.com/Motoki0705/tennis-lab/issues/2487)

<details>
<summary>系列別の重み・利用条件・実行状況</summary>

- **DINO 4-scale Swin-L**
  - 重み・学習条件。`checkpoint0029_4scale_swin.pth`、COCO。
  - 利用条件。IDEA Research。コード Apache-2.0。重み単体の条件は確認できていない。
  - 実行状況。両方を計測。
- **DINO＋ViTPose-H**
  - 重み・学習条件。上記 DINO と `vitpose-h-multi-coco.pth`、flipあり。
  - 利用条件。ViTPose 公式、GVHMR 配布の重み。重み・元学習データの条件はコードのライセンスと別途確認。
  - 実行状況。両方を計測。
- **RF-DETR-L**
  - 重み・学習条件。`rf-detr-large-2026.pth`。Objects365 の事前学習、SAM2 疑似マスク、COCO 検出。
  - 利用条件。Roboflow。評価した L は Apache-2.0。
  - 実行状況。両方を計測。
- **RF-DETR-2XL**
  - 重み・学習条件。`rf-detr-xxlarge.pth`、COCO 検出。
  - 利用条件。Roboflow PML 1.0。契約、オフラインの利用量報告、商用自前運用に関する条件を理由に除外。
  - 実行状況。両方とも対象外。PT32 も除外。
- **ECDet-L/X COCO**
  - 重み・学習条件。`ecdet_l.pth` / `ecdet_x.pth`、COCO 検出。
  - 利用条件。EdgeCrafter 公式。固定コードの条件は非商用ベンチマーク。商用運用には別ライセンス。
  - 実行状況。PT16 計測。TRT16 は変換不具合を調査。
- **ECDet-L/X O365**
  - 重み・学習条件。`ecdet_l_o3652coco.pth` / `ecdet_x_o3652coco.pth`、Objects365 事前学習から COCO 検出へ適応。
  - 利用条件。EdgeCrafter 公式。固定コードは非商用ベンチマーク。商用運用には別ライセンス。
  - 実行状況。PT16 計測。TRT16 は変換不具合を調査。
- **RT-DETRv4-L/X**
  - 重み・学習条件。`RTv4-L-hgnet.pth` / `RTv4-X-hgnet.pth`、COCO2017、DINOv3 ViT-B/16 から学習時に蒸留。
  - 利用条件。AIMIA-PKU 公式。コード Apache-2.0。重みの本番利用・再配布は未確認。
  - 実行状況。PT16 計測。TRT16 の候補は精度低下、FP32 attention 版は実行不能。
- **ECPose-L/X O365**
  - 重み・学習条件。`ecpose_l_o3652coco.pth` / `ecpose_x_o3652coco.pth`、Objects365 検出から COCO 関節へ転移。
  - 利用条件。EdgeCrafter 公式。固定コードは非商用ベンチマーク。商用運用には別ライセンス。
  - 実行状況。PT16 計測。TRT16 は変換不具合、ECDet 用の修正は適用不可。

EdgeCrafter の配布ホストには別の Apache-2.0 表記があります。この評価では固定した上流コードの非商用条件を適用しています。配布物ごとの条件は個別に確認する必要があります。DETRPose・RTMO は公表された COCO 指標を見て対象外にし、この実験では ECPose L/X O365 を測りました。 [利用条件と配布元](https://github.com/Motoki0705/tennis-lab/blob/main/LICENSES.md)・[RF-DETR](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/rfdetr.md)・[EdgeCrafter](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/EDGECRAFTER.md)・[RT-DETRv4](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/rtdetrv4.md)・[統合モデルを絞った理由](https://github.com/Motoki0705/tennis-lab/issues/2487)

</details>

### 入力と出力

<details>
<summary>画像の前処理と候補の取り出し方</summary>

- **DINO**。750 × 1,333、person score ≥ 0.30、重複 BBox の統合を無効化
- **DINO＋ViTPose-H**。DINO が残した全人物を枠の長辺の1.2倍の正方形 crop にし、256 × 192、最大8人ずつ flipありで推論
- **RF-DETR-L**。704 × 704 に直接リサイズし、公式 top-300 の person score ≥ 0.25
- **ECDet・RT-DETRv4**。640 × 640。公式 top-300 から person を取り出して元画像へ戻す。採点は指定の範囲の score を保持
- **ECPose**。640 × 640。公式 top-60 の同じ query から人物 score と COCO17 を取り出す。画像内関節の外接枠を各辺10%広げ、クリップした BBox を検出として採点

ECPose の BBox には、元画像内の有限な関節が2点以上あり正の幅・高さが必要です。人物 score はモデルの値を保存し、関節ごとの第3成分には座標の有効性を入れます。モデル間の速度は記録された入力解像度・前後処理を含む測定です。 [対照経路の設定](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/README.md)・[ECPose の画像と出力](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/EDGECRAFTER.md#image-and-output-contracts)

</details>

## 精度・速度・VRAM の全44条件

- **R50 / R75** は IoU 0.50 / 0.75 の選手 Recall。単位は % です。主列は各モデルが保存した候補を使い、スコア下限0.50の R50 は共通の下限で採点した補助列です。小人物は疑似 BBox 高さ80 px未満です。
- **wall** は画像 batch 1 の P50 / P95（ms/画像）、VRAM はロード直前を基準とした NVML サンプル最大増分（MiB）です。精度は画像 batch 1 の全コホート、速度は96画像の固定順で、主要計時は PyTorch 4・OpenCV 1スレッドです。
- **PT32 出力差**の成立・不成立は、保存済み比較の共通基準による判定です。同期境界をそろえた新規計時は「PT32未計測」です。ダッシュはこの比較条件で値が未取得または対象外です。

[全条件 CSV](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/conditions.csv)・[計測と出力差の意味](Person-Model-Comparison-Methods)

狭い画面では、原寸 SVG を拡大するか、折りたたみのテキスト表を横にスクロールして数値を確認できます。

RT-DETRv4 と ECPose の L/X は、2026-11-25 の方針により新規 PT32 の対象外です。

<!-- wiki-assets:begin person-detector-and-ecpose-comparison/detection-b1-quality -->

### 人物検出の精度

![人物検出の精度。画像 B1・6クリップ・6,844 画像・26,276 人物枠の部分疑似GT（SMPL 由来）。未ラベル人物の precision / AP は未定義。 通常の Recall は各方式の推論閾値。共通閾値は score ≥ 0.50。 数値と状態は直下のテキスト表を参照。](assets/person-detector-and-ecpose-comparison/detection-b1-quality.svg)

[SVG 原寸](assets/person-detector-and-ecpose-comparison/detection-b1-quality.svg) · [互換 PNG](assets/person-detector-and-ecpose-comparison/detection-b1-quality.png)

画像 B1・6クリップ・6,844 画像・26,276 人物枠の部分疑似GT（SMPL 由来）。未ラベル人物の precision / AP は未定義。 通常の Recall は各方式の推論閾値。共通閾値は score ≥ 0.50。

<details>
<summary>人物検出の精度のテキスト表</summary>

| モデル / Backend | R50 (%) | R75 (%) | 小 R50 (%) | 共通 R50 (%) | 状態 |
| --- | ---: | ---: | ---: | ---: | --- |
| **DINO** | | | | | |
| DINO Swin-L / PT32 | — | — | — | — | 範囲外・旧計時 |
| DINO Swin-L / PT16 | 96.69 | 46.99 | 95.17 | 95.62 | 同条件で計測 |
| DINO Swin-L / TRT16 | 96.67 | **47.07** | 95.19 | 95.59 | 同条件で計測 |
| **RF-DETR** | | | | | |
| RF-DETR-L / PT32 | 96.81 | 42.06 | 95.27 | 95.94 | 精度のみ・速度対象外 |
| RF-DETR-L / PT16 | 96.82 | 42.03 | 95.29 | 95.94 | 同条件で計測 |
| RF-DETR-L / TRT16 | 96.81 | 42.09 | 95.31 | 95.92 | 同条件で計測 |
| RF-DETR-2XL / PT32 | — | — | — | — | ライセンス除外 |
| RF-DETR-2XL / PT16 | — | — | — | — | ライセンス除外 |
| RF-DETR-2XL / TRT16 | — | — | — | — | ライセンス除外 |
| **ECDet · COCO** | | | | | |
| ECDet-L COCO / PT32 | 97.61 | 41.60 | 96.37 | 94.95 | 精度のみ・速度対象外 |
| ECDet-L COCO / PT16 | 97.61 | 41.60 | 96.37 | 94.97 | 同条件で計測 |
| ECDet-L COCO / TRT16 | 64.88 | 17.85 | 86.95 | 32.25 | 変換異常・旧2スレッド |
| ECDet-L COCO / TRT16+FP32 attn | 83.05 | 33.47 | 95.04 | 62.97 | 変換異常・診断 |
| ECDet-X COCO / PT32 | 97.58 | 39.83 | 96.42 | 95.00 | 精度のみ・速度対象外 |
| ECDet-X COCO / PT16 | 97.58 | 39.79 | 96.41 | 95.00 | 同条件で計測 |
| ECDet-X COCO / TRT16 | 70.29 | 21.22 | 86.33 | 35.89 | 変換異常・旧2スレッド |
| ECDet-X COCO / TRT16+FP32 attn | 78.25 | 27.16 | 87.78 | 40.83 | 変換異常・診断 |
| **ECDet · O365** | | | | | |
| ECDet-L O365 / PT32 | 98.19 | 44.87 | 97.37 | 95.79 | 精度のみ・速度対象外 |
| ECDet-L O365 / PT16 | **98.19** | 44.88 | **97.38** | 95.79 | 同条件で計測 |
| ECDet-L O365 / TRT16 | 63.02 | 21.53 | 77.64 | 34.23 | 変換異常・旧2スレッド |
| ECDet-L O365 / TRT16+FP32 attn | 81.04 | 32.56 | 94.25 | 59.52 | 変換異常・診断 |
| ECDet-X O365 / PT32 | 97.97 | 46.63 | 97.07 | 96.05 | 精度のみ・速度対象外 |
| ECDet-X O365 / PT16 | 97.97 | 46.62 | 97.06 | 96.04 | 同条件で計測 |
| ECDet-X O365 / TRT16 | 65.88 | 23.87 | 89.17 | 36.84 | 変換異常・旧2スレッド |
| ECDet-X O365 / TRT16+FP32 attn | 45.46 | 16.01 | 67.30 | 27.55 | 変換異常・診断 |
| **RT-DETRv4** | | | | | |
| RT-DETRv4-L / PT32 | — | — | — | — | 範囲外 |
| RT-DETRv4-L / PT16 | 98.12 | 45.57 | 97.31 | 95.31 | 同条件で計測 |
| RT-DETRv4-L / TRT16 | 0.00 | 0.00 | 0.00 | 0.00 | 変換異常・旧2スレッド |
| RT-DETRv4-L / TRT16+FP32 attn | — | — | — | — | 変換異常・実行不能 |
| RT-DETRv4-X / PT32 | — | — | — | — | 範囲外 |
| RT-DETRv4-X / PT16 | 97.97 | 44.66 | 97.05 | 95.47 | 同条件で計測 |
| RT-DETRv4-X / TRT16 | 0.03 | 0.00 | 0.00 | 0.00 | 変換異常・旧2スレッド |
| RT-DETRv4-X / TRT16+FP32 attn | — | — | — | — | 変換異常・実行不能 |

</details>

<!-- wiki-assets:end person-detector-and-ecpose-comparison/detection-b1-quality -->

<!-- wiki-assets:begin person-detector-and-ecpose-comparison/detection-b1-speed -->

### 人物検出の速度と VRAM

![人物検出の速度と VRAM。画像 B1・固定 96 画像・RTX 5060 Ti・CPU 4 / OpenCV 1 thread。同期 wall。 NVML はロード前からの増分。旧計時と変換診断は順位対象外。 数値と状態は直下のテキスト表を参照。](assets/person-detector-and-ecpose-comparison/detection-b1-speed.svg)

[SVG 原寸](assets/person-detector-and-ecpose-comparison/detection-b1-speed.svg) · [互換 PNG](assets/person-detector-and-ecpose-comparison/detection-b1-speed.png)

画像 B1・固定 96 画像・RTX 5060 Ti・CPU 4 / OpenCV 1 thread。同期 wall。 NVML はロード前からの増分。旧計時と変換診断は順位対象外。

<details>
<summary>人物検出の速度と VRAMのテキスト表</summary>

| モデル / Backend | P50 (ms/画像) | P95 (ms/画像) | 速度 (画像/s) | NVML Δ (MiB) | 状態 |
| --- | ---: | ---: | ---: | ---: | --- |
| **DINO** | | | | | |
| DINO Swin-L / PT32 | — | — | — | — | 範囲外・旧計時 |
| DINO Swin-L / PT16 | 165.69 | 170.71 | 6.02 | 2406 | 同条件で計測 |
| DINO Swin-L / TRT16 | 94.79 | 101.53 | 10.47 | 984 | 同条件で計測 |
| **RF-DETR** | | | | | |
| RF-DETR-L / PT32 | — | — | — | — | 精度のみ・速度対象外 |
| RF-DETR-L / PT16 | 39.77 | 48.48 | 24.25 | 368 | 同条件で計測 |
| RF-DETR-L / TRT16 | **26.43** | **33.46** | 36.80 | 142 | 同条件で計測 |
| RF-DETR-2XL / PT32 | — | — | — | — | ライセンス除外 |
| RF-DETR-2XL / PT16 | — | — | — | — | ライセンス除外 |
| RF-DETR-2XL / TRT16 | — | — | — | — | ライセンス除外 |
| **ECDet · COCO** | | | | | |
| ECDet-L COCO / PT32 | — | — | — | — | 精度のみ・速度対象外 |
| ECDet-L COCO / PT16 | 53.61 | 62.97 | 18.28 | 324 | 同条件で計測 |
| ECDet-L COCO / TRT16 | — | — | — | — | 変換異常・旧2スレッド |
| ECDet-L COCO / TRT16+FP32 attn | 45.78 | 97.98 | 19.85 | 172 | 変換異常・診断 |
| ECDet-X COCO / PT32 | — | — | — | — | 精度のみ・速度対象外 |
| ECDet-X COCO / PT16 | 52.45 | 59.56 | 18.83 | 432 | 同条件で計測 |
| ECDet-X COCO / TRT16 | — | — | — | — | 変換異常・旧2スレッド |
| ECDet-X COCO / TRT16+FP32 attn | 32.97 | 36.94 | 29.96 | 210 | 変換異常・診断 |
| **ECDet · O365** | | | | | |
| ECDet-L O365 / PT32 | — | — | — | — | 精度のみ・速度対象外 |
| ECDet-L O365 / PT16 | 52.91 | 63.14 | 18.37 | 324 | 同条件で計測 |
| ECDet-L O365 / TRT16 | — | — | — | — | 変換異常・旧2スレッド |
| ECDet-L O365 / TRT16+FP32 attn | 31.48 | 34.10 | 31.38 | 172 | 変換異常・診断 |
| ECDet-X O365 / PT32 | — | — | — | — | 精度のみ・速度対象外 |
| ECDet-X O365 / PT16 | 50.75 | 55.68 | 19.46 | 432 | 同条件で計測 |
| ECDet-X O365 / TRT16 | — | — | — | — | 変換異常・旧2スレッド |
| ECDet-X O365 / TRT16+FP32 attn | 32.11 | 34.74 | 30.77 | 210 | 変換異常・診断 |
| **RT-DETRv4** | | | | | |
| RT-DETRv4-L / PT32 | — | — | — | — | 範囲外 |
| RT-DETRv4-L / PT16 | 53.67 | 60.03 | 18.32 | 338 | 同条件で計測 |
| RT-DETRv4-L / TRT16 | — | — | — | — | 変換異常・旧2スレッド |
| RT-DETRv4-L / TRT16+FP32 attn | — | — | — | — | 変換異常・実行不能 |
| RT-DETRv4-X / PT32 | — | — | — | — | 範囲外 |
| RT-DETRv4-X / PT16 | 58.16 | 73.34 | 16.45 | 570 | 同条件で計測 |
| RT-DETRv4-X / TRT16 | — | — | — | — | 変換異常・旧2スレッド |
| RT-DETRv4-X / TRT16+FP32 attn | — | — | — | — | 変換異常・実行不能 |

</details>

<!-- wiki-assets:end person-detector-and-ecpose-comparison/detection-b1-speed -->

### DINO と RF-DETR

DINO PT32 の既存 P50 は 289.97 ms/画像、検出＋pose の PT32 は 590.33 ms/画像でした。両方とも同期境界の修正前の暫定値です。RF-DETR-L の PT32 は保存済みの精度を掲載しています。 [旧ハーネスの速度記録](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-person-model-speed-baseline/cases.csv)・[RF-DETR-L の精度ノード](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/player_detection/000009-run-meiji-rfdetr-large-accuracy.md)

<details>
<summary>DINO 系の旧 PT32 計時（参考）</summary>

<!-- wiki-assets:begin person-detector-and-ecpose-comparison/detection-pt32-historical -->

### 人物検出と検出＋pose の旧 PT32 計時

![人物検出と検出＋pose の旧 PT32 計時。固定 96 画像。バッチ wall を画像数で割った参考値。同期境界の修正後の値とは比較対象を分ける。 数値と状態は直下のテキスト表を参照。](assets/person-detector-and-ecpose-comparison/detection-pt32-historical.svg)

[SVG 原寸](assets/person-detector-and-ecpose-comparison/detection-pt32-historical.svg) · [互換 PNG](assets/person-detector-and-ecpose-comparison/detection-pt32-historical.png)

固定 96 画像。バッチ wall を画像数で割った参考値。同期境界の修正後の値とは比較対象を分ける。

<details>
<summary>人物検出と検出＋pose の旧 PT32 計時のテキスト表</summary>

| Batch | P50 (ms/画像) | P95 (ms/画像) | 状態 |
| --- | ---: | ---: | --- |
| **DINO Swin-L** | | | |
| 画像 B1 | 289.97 | 308.11 | 同期境界の修正前 |
| 画像 B2 | 286.23 | 303.84 | 同期境界の修正前 |
| **DINO + ViTPose-H** | | | |
| 画像 B1 | 590.33 | 890.03 | 同期境界の修正前 |
| 画像 B2 | 610.44 | 864.25 | 同期境界の修正前 |

</details>

<!-- wiki-assets:end person-detector-and-ecpose-comparison/detection-pt32-historical -->

</details>

### ECDet COCO / O365

FP32 attention 版の4条件は同じホスト設定で計時しました。変換不具合を示す診断条件なので Pareto の候補としては扱いません。元の TRT16 の速度と VRAM は PyTorch 2スレッド時の記録にあります。 [FP32 attention の精度・速度](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/edgecrafter-trt16-fp32attn-results.json)・[旧設定の計時](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/edgecrafter-speed.json)

### RT-DETRv4

元の TRT16 では推論と採点を完了し、R50 が Lで0.00%、Xで0.03%でした。FP32 attention 版では検証画像の後処理前出力がすべて NaN となり、全コホートの採点と同条件の計時を実施できませんでした。 [RT-DETRv4 の計時・診断](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/rtdetrv4.md)

### 検出＋pose の合計と ECPose

<!-- wiki-assets:begin person-detector-and-ecpose-comparison/joint-b1-quality -->

### 人物検出＋poseの精度

![人物検出＋poseの精度。画像 B1・6クリップ・6,844 画像・26,276 人物枠の部分疑似GT（SMPL 由来）。未ラベル人物の precision / AP は未定義。 OKS / PCK は欠測込み。 数値と状態は直下のテキスト表を参照。](assets/person-detector-and-ecpose-comparison/joint-b1-quality.svg)

[SVG 原寸](assets/person-detector-and-ecpose-comparison/joint-b1-quality.svg) · [互換 PNG](assets/person-detector-and-ecpose-comparison/joint-b1-quality.png)

画像 B1・6クリップ・6,844 画像・26,276 人物枠の部分疑似GT（SMPL 由来）。未ラベル人物の precision / AP は未定義。 OKS / PCK は欠測込み。

<details>
<summary>人物検出＋poseの精度のテキスト表</summary>

| モデル / Backend | 平均 OKS | PCK .10 (%) | 関節有効 (%) | 小 R50 (%) | 状態 |
| --- | ---: | ---: | ---: | ---: | --- |
| **DINO + ViTPose-H** | | | | | |
| DINO + ViTPose-H / PT32 | — | — | — | — | 範囲外・旧計時 |
| DINO + ViTPose-H / PT16 | **0.76313** | **77.99** | 98.24 | 95.17 | 同条件で計測 |
| DINO + ViTPose-H / TRT16 | 0.76312 | 77.95 | 98.24 | **95.19** | 同条件で計測 |
| **ECPose · O365** | | | | | |
| ECPose-L O365 / PT32 | — | — | — | — | 範囲外 |
| ECPose-L O365 / PT16 | 0.29081 | 25.81 | 52.89 | 10.99 | 同条件で計測 |
| ECPose-L O365 / TRT16 | 0.27511 | 24.19 | 50.98 | 9.89 | 変換異常・旧2スレッド |
| ECPose-L O365 / TRT16+FP32 attn | — | — | — | — | 変換方式を適用不可 |
| ECPose-X O365 / PT32 | — | — | — | — | 範囲外 |
| ECPose-X O365 / PT16 | 0.25880 | 24.42 | 40.68 | 1.43 | 同条件で計測 |
| ECPose-X O365 / TRT16 | 0.05337 | 4.51 | 9.95 | 0.05 | 変換異常・旧2スレッド |
| ECPose-X O365 / TRT16+FP32 attn | — | — | — | — | 変換方式を適用不可 |

</details>

<!-- wiki-assets:end person-detector-and-ecpose-comparison/joint-b1-quality -->

<!-- wiki-assets:begin person-detector-and-ecpose-comparison/joint-b1-speed -->

### 人物検出＋poseの速度と VRAM

![人物検出＋poseの速度と VRAM。画像 B1・固定 96 画像・RTX 5060 Ti・CPU 4 / OpenCV 1 thread。同期 wall。 NVML はロード前からの増分。旧計時と変換診断は順位対象外。 数値と状態は直下のテキスト表を参照。](assets/person-detector-and-ecpose-comparison/joint-b1-speed.svg)

[SVG 原寸](assets/person-detector-and-ecpose-comparison/joint-b1-speed.svg) · [互換 PNG](assets/person-detector-and-ecpose-comparison/joint-b1-speed.png)

画像 B1・固定 96 画像・RTX 5060 Ti・CPU 4 / OpenCV 1 thread。同期 wall。 NVML はロード前からの増分。旧計時と変換診断は順位対象外。

<details>
<summary>人物検出＋poseの速度と VRAMのテキスト表</summary>

| モデル / Backend | P50 (ms/画像) | P95 (ms/画像) | 速度 (画像/s) | NVML Δ (MiB) | 状態 |
| --- | ---: | ---: | ---: | ---: | --- |
| **DINO + ViTPose-H** | | | | | |
| DINO + ViTPose-H / PT32 | — | — | — | — | 範囲外・旧計時 |
| DINO + ViTPose-H / PT16 | 266.30 | 359.32 | 3.51 | 6484 | 同条件で計測 |
| DINO + ViTPose-H / TRT16 | 148.58 | 194.14 | 6.41 | 2292 | 同条件で計測 |
| **ECPose · O365** | | | | | |
| ECPose-L O365 / PT32 | — | — | — | — | 範囲外 |
| ECPose-L O365 / PT16 | 56.89 | 66.94 | 17.29 | 362 | 同条件で計測 |
| ECPose-L O365 / TRT16 | — | — | — | — | 変換異常・旧2スレッド |
| ECPose-L O365 / TRT16+FP32 attn | — | — | — | — | 変換方式を適用不可 |
| ECPose-X O365 / PT32 | — | — | — | — | 範囲外 |
| ECPose-X O365 / PT16 | **56.06** | **65.74** | 17.44 | 472 | 同条件で計測 |
| ECPose-X O365 / TRT16 | — | — | — | — | 変換異常・旧2スレッド |
| ECPose-X O365 / TRT16+FP32 attn | — | — | — | — | 変換方式を適用不可 |

</details>

<!-- wiki-assets:end person-detector-and-ecpose-comparison/joint-b1-speed -->

<details>
<summary>検出＋pose の R50・R75・共通スコア下限での R50</summary>

各行は、保存済み候補での R50 / R75、スコア下限 0.50 の R50 の順です。母数は 6,844 画像の採点 BBox 26,276 件です。未計測・適用外の条件は精度図表の状態欄に記載しています。

- **DINO＋ViTPose-H・PT16**。96.69% / 46.99% / 95.62%。
- **DINO＋ViTPose-H・TRT16**。96.67% / 47.07% / 95.59%。
- **ECPose-L O365・PT16**。52.19% / 40.31% / 23.09%。
- **ECPose-L O365・TRT16**。50.32% / 37.52% / 18.30%。
- **ECPose-X O365・PT16**。40.09% / 33.44% / 22.69%。
- **ECPose-X O365・TRT16**。9.99% / 5.09% / 0.64%。

</details>

OKS、PCK 0.10、関節 coverage は、検出できなかった選手を含む集計です。ECPose-L PT16 の対応済みだけの平均 OKS は0.55002、欠測込みは0.29081です。検出時に選手を取りこぼすと、同じ枠内の関節精度が出ても経路全体の品質は下がります。 [EdgeCrafter の欠測込み・対応済み集計](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/edgecrafter-accuracy.json)・[現行 TRT16 の採点](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/baseline-trt16.json)

### 画像 batch 2 の補助計時

各候補の速度を同じスレッド数で測れた18条件です。batch 2 の精度は未計測です。RF-DETR-L TRT16 は batch 2 で P50 が下がり、P95 は33.46 → 52.00 ms/画像になりました。画像/秒もメモリと遅延の分布と合わせて読みます。 [RF-DETR-L 速度ノード](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/player_detection/000010-run-meiji-rfdetr-large-speed.md)

<!-- wiki-assets:begin person-detector-and-ecpose-comparison/joint-b2-speed -->

### DINO + ViTPose-H の画像 B2 参考計時

![DINO + ViTPose-H の画像 B2 参考計時。固定 96 画像・同期 wall をバッチ内の 2 画像で割る。NVML は増分。画像 B2 の精度は未計測。 数値と状態は直下のテキスト表を参照。](assets/person-detector-and-ecpose-comparison/joint-b2-speed.svg)

[SVG 原寸](assets/person-detector-and-ecpose-comparison/joint-b2-speed.svg) · [互換 PNG](assets/person-detector-and-ecpose-comparison/joint-b2-speed.png)

固定 96 画像・同期 wall をバッチ内の 2 画像で割る。NVML は増分。画像 B2 の精度は未計測。

<details>
<summary>DINO + ViTPose-H の画像 B2 参考計時のテキスト表</summary>

| Backend | P50 (ms/画像) | P95 (ms/画像) | NVML Δ (MiB) | 状態 |
| --- | ---: | ---: | ---: | --- |
| PT16 | 270.61 | 352.13 | 7618 | 速度のみ・精度未計測 |
| TRT16 | 145.65 | 182.93 | 2284 | 速度のみ・精度未計測 |

</details>

<!-- wiki-assets:end person-detector-and-ecpose-comparison/joint-b2-speed -->

<details>
<summary>画像 B2 の全18条件とスループット</summary>

各行は wall P50 / P95（ms/画像）、スループット（画像/秒）、NVML 増分（MiB）の順です。ECDet の TRT16・FP32 attention は変換不具合の診断条件です。

- **DINO Swin-L**
  - PT16。162.36 / 167.80、6.13、3,290。
  - TRT16。85.91 / 94.22、11.56、996。
- **DINO＋ViTPose-H**
  - PT16。270.61 / 352.13、3.52、7,618。
  - TRT16。145.65 / 182.93、6.62、2,284。
- **RF-DETR-L**
  - PT16。27.40 / 41.15、33.66、442。
  - TRT16。24.14 / 52.00、35.64、158。
- **ECDet-L COCO**
  - PT16。39.23 / 42.59、25.18、372。
  - TRT16・FP32 attention。30.19 / 43.97、30.20、172。
- **ECDet-X COCO**
  - PT16。39.89 / 43.47、24.70、532。
  - TRT16・FP32 attention。29.84 / 33.11、32.99、210。
- **ECDet-L O365**
  - PT16。39.19 / 42.22、25.28、372。
  - TRT16・FP32 attention。29.34 / 35.74、32.86、172。
- **ECDet-X O365**
  - PT16。41.19 / 46.33、23.87、532。
  - TRT16・FP32 attention。30.07 / 31.77、33.01、210。
- **RT-DETRv4-L**
  - PT16。38.55 / 42.08、25.67、468。
- **RT-DETRv4-X**
  - PT16。44.80 / 62.33、21.15、696。
- **ECPose-L O365**
  - PT16。41.86 / 45.13、23.69、458。
- **ECPose-X O365**
  - PT16。42.86 / 50.79、22.76、592。

</details>

[RF-DETR-L・DINO](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-rfdetr-large-speed/comparison.csv)・[検出＋pose の合計](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/joint-speed/cases.csv)・[EdgeCrafter PT16](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/edgecrafter-pt16-speed-matched.json)・[ECDet FP32 attention](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/edgecrafter-trt16-fp32attn-results.json)・[RT-DETRv4](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/rtdetrv4-results.json)

### 保存済み PT32 との差

<details>
<summary>保存済み10条件の出力差と判定</summary>

- **DINO Swin-L・PT16**（96画像・score ≥ 0.30）。当時は通過、共通基準は成立。
  - IoU P05 0.9954、score 差 P95 0.0064、欠落率 0.0029、過剰率 0.0029。
- **DINO Swin-L・TRT16**（96画像・score ≥ 0.30）。当時は不成立、共通基準は不成立。
  - IoU P05 0.9298、score 差 P95 0.0133、欠落率 0.0072、過剰率 0.0015。
- **DINO＋ViTPose-H・PT16**（96画像・score ≥ 0.30）。当時は不成立、共通基準は不成立。
  - IoU P05 0.9954、score 差 P95 0.0064、欠落率 0.0029、過剰率 0.0029。
  - 関節座標差 P95 / 最大 0.1246 / 30.6377 px、関節スコア差 P95 0.0095。
- **DINO＋ViTPose-H・TRT16**（96画像・score ≥ 0.30）。当時は不成立、共通基準は不成立。
  - IoU P05 0.9298、score 差 P95 0.0133、欠落率 0.0072、過剰率 0.0015。
  - 関節座標差 P95 / 最大 0.6473 / 57.8738 px、関節スコア差 P95 0.0455。
- **RF-DETR-L・PT16**（6,844画像・score ≥ 0.25）。当時は通過、共通基準は成立。
  - IoU P05 0.9963、score 差 P95 0.0020、欠落率 0.0017、過剰率 0.0015。
- **RF-DETR-L・TRT16**（6,844画像・score ≥ 0.25）。当時は通過、共通基準は不成立。
  - IoU P05 0.9620、score 差 P95 0.0050、欠落率 0.0036、過剰率 0.0038。
- **ECDet-L COCO・PT16**（6,844画像・保存済み全score）。当時は通過、共通基準は成立。
  - IoU P05 0.9911、score 差 P95 0.0012、欠落率 0.0045、過剰率 0.0054。
- **ECDet-X COCO・PT16**（6,844画像・保存済み全score）。当時は通過、共通基準は成立。
  - IoU P05 0.9897、score 差 P95 0.0010、欠落率 0.0061、過剰率 0.0055。
- **ECDet-L O365・PT16**（6,844画像・保存済み全score）。当時は通過、共通基準は不成立。
  - IoU P05 0.9874、score 差 P95 0.0027、欠落率 0.0139、過剰率 0.0114。
- **ECDet-X O365・PT16**（6,844画像・保存済み全score）。当時は通過、共通基準は不成立。
  - IoU P05 0.9767、score 差 P95 0.0056、欠落率 0.0213、過剰率 0.0271。

</details>

DINO と DINO＋ViTPose-H は初回速度入力の96画像、RF-DETR-L と ECDet は評価コホートの6,844画像です。RF-DETR-L TRT16 は保存済み精度と今回の batch 1 計時で同じ plan を確認済みです。旧基準では通過しましたが、共通基準の IoU P05 0.98 に届きません。ECDet O365 の判定も保存した生出力を使った判定範囲を確認できます。 [保存済みの出力差の正本](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/conditions.csv)・[EdgeCrafter の照合](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/edgecrafter-shared-parity.json)・[RF-DETR-L の旧判定](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-rfdetr-large-accuracy/results.json)

## 比較図と結果の読み方

<!-- wiki-assets:begin person-detector-and-ecpose-comparison/detection-b1-pareto -->

### 人物検出の精度と遅延

![人物検出の精度と遅延。画像 B1・疑似GT（SMPL）・6クリップ・6,844 画像・26,276 人物枠 RTX 5060 Ti・固定 96 画像の同期 wall（CPU 4 / OpenCV 1）。× は診断。 対応する速度がない条件はテキスト表に記載。 数値と状態は直下のテキスト表を参照。](assets/person-detector-and-ecpose-comparison/detection-b1-pareto.svg)

[SVG 原寸](assets/person-detector-and-ecpose-comparison/detection-b1-pareto.svg) · [互換 PNG](assets/person-detector-and-ecpose-comparison/detection-b1-pareto.png)

画像 B1・疑似GT（SMPL）・6クリップ・6,844 画像・26,276 人物枠 RTX 5060 Ti・固定 96 画像の同期 wall（CPU 4 / OpenCV 1）。× は診断。 対応する速度がない条件はテキスト表に記載。

<details>
<summary>人物検出の精度と遅延のテキスト表</summary>

| モデル | Backend | P50 (ms/画像) | Recall (IoU 0.50) (%) | 状態 |
| --- | --- | ---: | ---: | --- |
| DINO Swin-L | PT32 | — | — | 範囲外・旧計時 |
| DINO Swin-L | PT16 | 165.69 | 96.69 | 同条件で計測 |
| DINO Swin-L | TRT16 | 94.79 | 96.67 | 同条件で計測 |
| RF-DETR-L | PT32 | — | 96.81 | 精度のみ・速度対象外 |
| RF-DETR-L | PT16 | 39.77 | 96.82 | 同条件で計測 |
| RF-DETR-L | TRT16 | **26.43** | 96.81 | 同条件で計測 |
| RF-DETR-2XL | PT32 | — | — | ライセンス除外 |
| RF-DETR-2XL | PT16 | — | — | ライセンス除外 |
| RF-DETR-2XL | TRT16 | — | — | ライセンス除外 |
| ECDet-L COCO | PT32 | — | 97.61 | 精度のみ・速度対象外 |
| ECDet-L COCO | PT16 | 53.61 | 97.61 | 同条件で計測 |
| ECDet-L COCO | TRT16 | — | 64.88 | 変換異常・旧2スレッド |
| ECDet-L COCO | TRT16+FP32 attn | 45.78 | 83.05 | 変換異常・診断 |
| ECDet-X COCO | PT32 | — | 97.58 | 精度のみ・速度対象外 |
| ECDet-X COCO | PT16 | 52.45 | 97.58 | 同条件で計測 |
| ECDet-X COCO | TRT16 | — | 70.29 | 変換異常・旧2スレッド |
| ECDet-X COCO | TRT16+FP32 attn | 32.97 | 78.25 | 変換異常・診断 |
| ECDet-L O365 | PT32 | — | 98.19 | 精度のみ・速度対象外 |
| ECDet-L O365 | PT16 | 52.91 | 98.19 | 同条件で計測 |
| ECDet-L O365 | TRT16 | — | 63.02 | 変換異常・旧2スレッド |
| ECDet-L O365 | TRT16+FP32 attn | 31.48 | 81.04 | 変換異常・診断 |
| ECDet-X O365 | PT32 | — | 97.97 | 精度のみ・速度対象外 |
| ECDet-X O365 | PT16 | 50.75 | 97.97 | 同条件で計測 |
| ECDet-X O365 | TRT16 | — | 65.88 | 変換異常・旧2スレッド |
| ECDet-X O365 | TRT16+FP32 attn | 32.11 | 45.46 | 変換異常・診断 |
| RT-DETRv4-L | PT32 | — | — | 範囲外 |
| RT-DETRv4-L | PT16 | 53.67 | 98.12 | 同条件で計測 |
| RT-DETRv4-L | TRT16 | — | 0.00 | 変換異常・旧2スレッド |
| RT-DETRv4-L | TRT16+FP32 attn | — | — | 変換異常・実行不能 |
| RT-DETRv4-X | PT32 | — | — | 範囲外 |
| RT-DETRv4-X | PT16 | 58.16 | 97.97 | 同条件で計測 |
| RT-DETRv4-X | TRT16 | — | 0.03 | 変換異常・旧2スレッド |
| RT-DETRv4-X | TRT16+FP32 attn | — | — | 変換異常・実行不能 |

</details>

<!-- wiki-assets:end person-detector-and-ecpose-comparison/detection-b1-pareto -->

非支配点は RF-DETR-L PT16/TRT16 と ECDet-L/X O365 PT16 です。×は原因未特定の TensorRT 変換不具合を示します。同じ設定の速度を持つ × は図中の診断点です。旧 CPU 設定でしか計時していない条件や実行不能の条件は、直下のテキスト表とリンク先の旧図で確認できます。旧図はこれらを右欄、保存済み PT32 差を下欄に表示しています。 [図と判定の記録](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/README.md#accuracy-and-speed-comparison)

RF-DETR-L TRT16 の batch 1 は前処理等込みの wall P50 26.43 ms/画像に対し、forward の GPU P50 は約4.4 ms/画像です。モデル外の処理も経路速度に効きます。固定した疑似 BBox での R75 は現行より低く、さらに RF-DETR-L PT32 の余白感度では各辺5% / 10% / 15%で R75 が13.94 / 42.06 / 56.87%と変化しました。BBox 規約をそろえた順位として解釈し、実際の crop への影響は下流で確認が必要です。 [速度の段別記録](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/player_detection/000010-run-meiji-rfdetr-large-speed.md)・[疑似 BBox 余白の感度](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/player_detection/000009-run-meiji-rfdetr-large-accuracy.md)

<!-- wiki-assets:begin person-detector-and-ecpose-comparison/joint-b1-pareto -->

### 人物検出＋poseの精度と遅延

![人物検出＋poseの精度と遅延。画像 B1・疑似GT（SMPL）・6クリップ・6,844 画像・26,276 人物枠 RTX 5060 Ti・固定 96 画像の同期 wall（CPU 4 / OpenCV 1）。× は診断。 対応する速度がない条件はテキスト表に記載。 数値と状態は直下のテキスト表を参照。](assets/person-detector-and-ecpose-comparison/joint-b1-pareto.svg)

[SVG 原寸](assets/person-detector-and-ecpose-comparison/joint-b1-pareto.svg) · [互換 PNG](assets/person-detector-and-ecpose-comparison/joint-b1-pareto.png)

画像 B1・疑似GT（SMPL）・6クリップ・6,844 画像・26,276 人物枠 RTX 5060 Ti・固定 96 画像の同期 wall（CPU 4 / OpenCV 1）。× は診断。 対応する速度がない条件はテキスト表に記載。

<details>
<summary>人物検出＋poseの精度と遅延のテキスト表</summary>

| モデル | Backend | P50 (ms/画像) | 平均 OKS | 状態 |
| --- | --- | ---: | ---: | --- |
| DINO + ViTPose-H | PT32 | — | — | 範囲外・旧計時 |
| DINO + ViTPose-H | PT16 | 266.30 | **0.76313** | 同条件で計測 |
| DINO + ViTPose-H | TRT16 | 148.58 | 0.76312 | 同条件で計測 |
| ECPose-L O365 | PT32 | — | — | 範囲外 |
| ECPose-L O365 | PT16 | 56.89 | 0.29081 | 同条件で計測 |
| ECPose-L O365 | TRT16 | — | 0.27511 | 変換異常・旧2スレッド |
| ECPose-L O365 | TRT16+FP32 attn | — | — | 変換方式を適用不可 |
| ECPose-X O365 | PT32 | — | — | 範囲外 |
| ECPose-X O365 | PT16 | **56.06** | 0.25880 | 同条件で計測 |
| ECPose-X O365 | TRT16 | — | 0.05337 | 変換異常・旧2スレッド |
| ECPose-X O365 | TRT16+FP32 attn | — | — | 変換方式を適用不可 |

</details>

<!-- wiki-assets:end person-detector-and-ecpose-comparison/joint-b1-pareto -->

ECPose-L/X PT16 は全画面から検出と姿勢を約56 ms/画像で返しました。現行 TRT16 の148.58 ms/画像より短く、欠測込み OKS は0.29081 / 0.25880です。ECPose-L PT16 の R50 は全体52.19%、小人物10.99%でした。現行の検出＋pose PT16 の小人物 R50 は95.17%で、この取りこぼしを理由に ECPose を親の推奨から外しています。 [比較ノード](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/player_detection/000011-run-meiji-player-model-comparison.md)・[親の採用候補](Person-Model-Comparison-Overview)

## TensorRT 変換の切り分け

1. 最初の ECDet-L COCO plan は全コホートで R50 74.68%でした。score 0.25以上で PT32 と双方向に対応した人物行は66.4%、IoU P05 は0.884、score 差 P95 は0.313でした。同じ ONNX の CPU 推論は2画像で PT32 の24/24行と対応し、TensorRT は17/24行でした。 [初回と再計測の経緯](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/EDGECRAFTER.md#first-tensorrt-precision-check)
2. 画像 batch 2 でトレースした plan を用い、同じ入力テンソル、binding の stride と生出力の有限性、画像スロットの交換を検査しました。PT16 は画像IDへ対応を戻すと一致しましたが、TRT16 は検出集合が変化しました。ECDet-L COCO の中間出力を増やした plan では調べた Gather まで一致し、その先の最終出力で差が出ました。出力を増やした plan は元の plan とも差があり、元 plan の原因は特定していません。 [batch 順の切り分け](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/EDGECRAFTER.md#diagnosis-of-the-batch-2-traced-plans)
3. ECDet の decoder self-attention の score MatMul / Softmax だけを FP32 にし、I/O と重みを固定して plan を作り直しました。ECDet-L COCO の診断では B1 の対応が30/68から56/68行に増えました。全コホートで3重みは元の TRT16 より改善しましたが、X O365 は悪化し、PT16 に対する R50 の差は14.56〜52.51ポイント残りました。plan 再構築時の tactic 変更もあり、attention を根本原因とする結論には至っていません。 [FP32 attention の全コホート試行](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/EDGECRAFTER.md#full-cohort-evaluation-of-fp32-decoder-attention)
4. ECPose の decoder は `within_attn` と `across_attn` に分かれ、同じ書き換えは適用できません。RT-DETRv4 は同一入力で ONNX Runtime CPU と PT16 が選手16/16に対応し、元の TRT16 は0/16でした。FP32 attention 版は試した全条件で logits と BBox が NaN になりました。どちらも原因未特定として調査を終了しました。 [ECPose の構造差](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/EDGECRAFTER.md#full-cohort-evaluation-of-fp32-decoder-attention)・[RT-DETRv4 の生出力診断](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/rtdetrv4.md#fp32-decoder-attention-probe)

## 小人物・遮蔽と保存した確認

- 小人物は表の分母と閾値で比較しています。ECPose-L PT16 の代表6画像の確認では、表示閾値0.30で5画像が1 BBox、残り1画像が2 BBoxでした。参照は各画像で4選手です。可視化はローカルに保管しており、Wiki には載せていません。 [代表例の確認](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/README.md#representative-frames)
- 元画像上の未ラベル人物を含むため、余分な検出の正誤は判定できません。遮蔽は疑似GTの品質マスクにも影響します。遮蔽ごとの検出器の優劣を確定できる集計は未確認です。 [品質マスクと採点対象](Person-Model-Comparison-Methods)
- RF-DETR-L など有望な検出候補を実際の追跡・3D 経路へ接続した品質は未確認です。 [#2487 の下流確認](Person-Model-Comparison-Overview)

## 明示選択の ECPose 経路

```mermaid
flowchart TD
    Frame["各カメラの元画像"]
    Joint["ECPose で一度だけ推論"]
    Det["person_detection の既存 v2"]
    Pose["person_pose_features の既存 v2"]
    Use["外観特徴・追跡・選別・身体復元"]
    Frame --> Joint
    Joint --> Det
    Joint --> Pose
    Det --> Pose
    Det --> Use
    Pose --> Use
```

パイプラインの起動時に `recipe=ecpose` を指定し、`ecpose` 設定に固定 EdgeCrafter checkout、公式重み、L/X、backend、batch、confidence、box margin を渡します。次の構成は L・PT16 の例です。人物観測を有効にし、重複 BBox の統合を無効にします。 `pt32` は CPU / CUDA、`pt16` は CUDA autocast、`trt16` は CUDA と明示した同一 release の engine が必要です。 [設定とコマンド例](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/ECPOSE.md)

- `recipe=ecpose`
- `+ecpose={repository:EdgeCrafter,checkpoint:ecpose/ecpose_l_o3652coco.pth,model:ecpose-l-o365,backend:pt16,batch_size:1,confidence:0.30,box_margin:0.10}`

- 公式ヘッドは関節別 confidence を出しません。v2 出力は `xyxy` と人物 score、同じ文脈の元画像座標 COCO17 です。関節の第3成分は座標あり1・欠測0で、欠測は `[0,0,0]` とします。設定された閾値を超える人物だけを残し、最後の端数 batch と空の検出結果を扱います。 [成分・出力の実装](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/components/ecpose.py)
- 選んだ recipe の保存先は `recipes/ecpose` です。計画時とデータセット公開・完了マーカー再利用時に、同じカメラの BBox と COCO17 が同一の ECPose 成果由来で、宣言した backend・重み・前処理・decode 設定に一致することを照合します。標準経路の保存済みキャッシュと互換性を回帰確認しました。 [成果の照合コード](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/ecpose_artifacts.py)・[公開の実装](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/dataset_publication.py)
- #2499 のレビューで、ロードごとに独立した YAML 作業辞書を使うよう修正しました。L→X→L、X→L→X の両順で公式重みの厳密ロードを確認しています。同じレビューで公開時の出自照合と RF-DETR-L TRT16 の保存済み PT32 差の表示を修正しました。 [#2499 のレビューと実行証拠](https://github.com/Motoki0705/tennis-lab/pull/2499)

## 出典・関連ページ

本文の比較・判断記録の参照時点は 2026-11-26 です。

- [全44条件の表](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/conditions.csv)
- [検出・統合モデルの記録](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/README.md)
- [ECPose の実装契約](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/ECPOSE.md)
- [人物モデル比較の概要](Person-Model-Comparison-Overview)
- [Pillar I: 標準パイプライン全体仕様](Tennis-Scene-Pipeline-Overview)
- [人物検出・2D姿勢・追跡の標準経路](Component-Person-Detection-and-Tracking)
- [Top-down 2D pose の比較](Top-Down-Pose-Model-Comparison)
- [旧検出図（同条件の計時がない点と保存済み PT32 差を含む）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/pareto-detection.png)
- [旧検出＋pose 図（計時対象外の状態と保存済み PT32 差を含む）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/pareto-detection_and_pose.png)

### 図表の正本

- [`run-meiji-player-model-comparison/comparison-evidence.json`](https://github.com/Motoki0705/tennis-lab/blob/8d629a35289f475e514291167435c333876afdd2/knowledge/runs/run-meiji-player-model-comparison/comparison-evidence.json)
- [`run-meiji-player-model-comparison/conditions.csv`](https://github.com/Motoki0705/tennis-lab/blob/8d629a35289f475e514291167435c333876afdd2/knowledge/runs/run-meiji-player-model-comparison/conditions.csv)
- [`run-meiji-player-model-comparison/joint-speed/cases.csv`](https://github.com/Motoki0705/tennis-lab/blob/8d629a35289f475e514291167435c333876afdd2/knowledge/runs/run-meiji-player-model-comparison/joint-speed/cases.csv)
- [`run-person-model-speed-baseline/cases.csv`](https://github.com/Motoki0705/tennis-lab/blob/8d629a35289f475e514291167435c333876afdd2/knowledge/runs/run-person-model-speed-baseline/cases.csv)
