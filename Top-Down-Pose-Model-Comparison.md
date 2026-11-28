# Top-down 2D pose の比較

固定 BBox の比較では、RTMPose-X TRT16 の B1 wall P50 は 9.01 ms/人、ViTPose-H flipあり TRT16 は 12.64 ms/人でした。精度用 B8 の平均 OKS はそれぞれ 0.76826 と 0.77777 です。実検出器の枠での精度と下流への影響は未確認です。

## 比較したモデルと入力

どのモデルにも同じ疑似 BBox を渡し、COCO17 を元画像の画素座標に戻して比較しました。評価は6,844画像・26,276人物枠・437,714採点関節です。関節が1点以上採点可能な25,811人物行が平均 OKS の分母です。候補の BBox が後段をどう変えるかは、実検出器の枠を使った下流確認に残っています。 [共通の採点方法](Person-Model-Comparison-Methods)・[結果ノード](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000091-run-meiji-topdown-pose-comparison.md)

<details>
<summary>モデル系列別の重み・入出力・利用条件</summary>

- **ViTPose-H flipあり／なし**
  - 重み・学習条件。GVHMR 配布の `vitpose-h-multi-coco.pth`。COCO17 用の現行重み。
  - 入出力。256 × 192、長辺1.2倍の正方形 crop、UDP。flipありでは正順と反転を同じ forward にまとめる。なしは正順だけ。
  - 利用条件。ViTPose 公式コード Apache-2.0。配布重み・元学習データの条件は別途確認。
- **RTMPose-M / X**
  - 重み・学習条件。MMPose 公式 Body7 学習、Halpe26、700 epoch の重み。設定名の Body8 は OCHuman を足した評価用の組み合わせ。
  - 入出力。384 × 288、余白1.25。水平 flip の2回の forward を融合し、SimCC を復号。先頭17点は COCO17。
  - 利用条件。MMPose コード Apache-2.0。公開重みや engine の商用利用・再配布は未確認。
- **PMPose-L / H**
  - 重み・学習条件。BBoxMaskPose の公式 `PMPose-l-1.0.0.pth` / `PMPose-h-1.0.0.pth`、COCO / AIC / MPII に対応する23点定義。
  - 入出力。BBox から作る矩形マスク、余白1.25、256 × 192、flip の2 forward、DARK UDP。先頭17点を採点し、expected OKS を関節 score として保存。
  - 利用条件。コード・PMPose 重みは GPL-3.0。配布形態と変換物への条件の適用は採用時に確認。
- **Sapiens2-1B / 5B**
  - 重み・学習条件。Meta 公式 `sapiens2_1b_pose.safetensors` / `sapiens2_5b_pose.safetensors`。
  - 入出力。1,024 × 768、flip の2 forward。名前で照合した COCO17 の熱マップから復号。
  - 利用条件。Meta Sapiens2 License の固定版に2026-11-24に評価目的で同意。両サイズとも比較から除外。

[ViTPose 重みの由来](https://github.com/Motoki0705/tennis-lab/blob/main/LICENSES.md#third-party-weights-and-body-model-assets)・[RTMPose の重みと入出力](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/rtmpose.md)・[PMPose の重みと入出力](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/PMPose.md)・[Sapiens2 の試行条件](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/sapiens2.md)

</details>

採点対象の BBox と品質マスクは候補間で共通です。枠の照合は全条件で26,276/26,276件でした。各モデルの confidence は意味が異なるため、固定枠の精度集計では有限な生 score をすべて有効としています。推定関節が非有限なら欠測として扱います。 [精度計測の入口](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/README.md#accuracy-command)

## 同期済みの速度・VRAMと固定枠精度

- 主比較表はモデル5種 × backend 2種 × 速度 batch（B）1・4・8の全30条件です。全条件で計時を完了し、新規計時の出力差判定は **PT32未計測** です。
- B1/B4/B8 の P50 / P95 は同期済み wall の **ms/人**、MiB は **NVML のデバイス全体のサンプル最大値**です。
- OKS と保存済み座標差は精度用全コホートの batch 8 です。batch 1・4 の精度は未計測です。保存済み座標差は同じモデルの PT32 出力との差で、疑似GTへの画素誤差と区別します。

狭い画面では、原寸 SVG を拡大するか、折りたたみのテキスト表を横にスクロールして数値を確認できます。

<!-- wiki-assets:begin top-down-pose-model-comparison/pose-b1-speed -->

### Top-down pose の速度と VRAM · B1

![Top-down pose の速度と VRAM · B1。固定 300 crop・RTX 5060 Ti・同期 wall、速度 B1。精度は別表の B8。 NVML はデバイス全体のサンプル最大値。速度計測の PT32 差は未計測。 数値と状態は直下のテキスト表を参照。](assets/top-down-pose-model-comparison/pose-b1-speed.svg)

[SVG 原寸](assets/top-down-pose-model-comparison/pose-b1-speed.svg) · [互換 PNG](assets/top-down-pose-model-comparison/pose-b1-speed.png)

固定 300 crop・RTX 5060 Ti・同期 wall、速度 B1。精度は別表の B8。 NVML はデバイス全体のサンプル最大値。速度計測の PT32 差は未計測。

<details>
<summary>Top-down pose の速度と VRAM · B1のテキスト表</summary>

| モデル / Backend | P50 (ms/人) | P95 (ms/人) | 速度 (人/s) | NVML (MiB) |
| --- | ---: | ---: | ---: | ---: |
| PMPose-H / PT16 | 60.98 | 93.20 | 15.48 | 2206 |
| PMPose-H / TRT16 | 41.25 | 49.84 | 22.85 | 2044 |
| PMPose-L / PT16 | 65.68 | 115.16 | 13.93 | 1334 |
| PMPose-L / TRT16 | 30.98 | 50.31 | 28.15 | 1292 |
| RTMPose-M / PT16 | 31.04 | 42.98 | 30.90 | **528** |
| RTMPose-M / TRT16 | **7.28** | 14.22 | 121.52 | 548 |
| RTMPose-X / PT16 | 35.76 | 83.82 | 24.52 | 610 |
| RTMPose-X / TRT16 | 9.01 | **12.11** | 105.77 | 698 |
| ViTPose-H（flip あり） / PT16 | 22.17 | 28.72 | 43.13 | 4388 |
| ViTPose-H（flip あり） / TRT16 | 12.64 | 13.47 | 78.12 | 1752 |

</details>

<!-- wiki-assets:end top-down-pose-model-comparison/pose-b1-speed -->

<details>
<summary>速度 B4 の比較表</summary>

<!-- wiki-assets:begin top-down-pose-model-comparison/pose-b4-speed -->

### Top-down pose の速度と VRAM · B4

![Top-down pose の速度と VRAM · B4。固定 384 crop・RTX 5060 Ti・同期 wall、速度 B4。精度は別表の B8。 NVML はデバイス全体のサンプル最大値。速度計測の PT32 差は未計測。 数値と状態は直下のテキスト表を参照。](assets/top-down-pose-model-comparison/pose-b4-speed.svg)

[SVG 原寸](assets/top-down-pose-model-comparison/pose-b4-speed.svg) · [互換 PNG](assets/top-down-pose-model-comparison/pose-b4-speed.png)

固定 384 crop・RTX 5060 Ti・同期 wall、速度 B4。精度は別表の B8。 NVML はデバイス全体のサンプル最大値。速度計測の PT32 差は未計測。

<details>
<summary>Top-down pose の速度と VRAM · B4のテキスト表</summary>

| モデル / Backend | P50 (ms/人) | P95 (ms/人) | 速度 (人/s) | NVML (MiB) |
| --- | ---: | ---: | ---: | ---: |
| PMPose-H / PT16 | 36.36 | 45.16 | 26.54 | 2212 |
| PMPose-H / TRT16 | 26.66 | 31.48 | 36.70 | 2064 |
| PMPose-L / PT16 | 26.80 | 28.62 | 37.03 | 1332 |
| PMPose-L / TRT16 | 22.28 | 25.13 | 44.27 | 1312 |
| RTMPose-M / PT16 | 8.68 | 15.26 | 106.83 | 572 |
| RTMPose-M / TRT16 | **2.71** | **3.60** | 359.39 | **570** |
| RTMPose-X / PT16 | 7.31 | 8.86 | 132.84 | 680 |
| RTMPose-X / TRT16 | 3.70 | 4.00 | 266.98 | 720 |
| ViTPose-H（flip あり） / PT16 | 15.86 | 16.17 | 62.92 | 4638 |
| ViTPose-H（flip あり） / TRT16 | 8.77 | 9.11 | 113.49 | 1772 |

</details>

<!-- wiki-assets:end top-down-pose-model-comparison/pose-b4-speed -->

</details>

<details>
<summary>速度 B8 の比較表</summary>

<!-- wiki-assets:begin top-down-pose-model-comparison/pose-b8-speed -->

### Top-down pose の速度と VRAM · B8

![Top-down pose の速度と VRAM · B8。固定 384 crop・RTX 5060 Ti・同期 wall、速度 B8。精度は別表の B8。 NVML はデバイス全体のサンプル最大値。速度計測の PT32 差は未計測。 数値と状態は直下のテキスト表を参照。](assets/top-down-pose-model-comparison/pose-b8-speed.svg)

[SVG 原寸](assets/top-down-pose-model-comparison/pose-b8-speed.svg) · [互換 PNG](assets/top-down-pose-model-comparison/pose-b8-speed.png)

固定 384 crop・RTX 5060 Ti・同期 wall、速度 B8。精度は別表の B8。 NVML はデバイス全体のサンプル最大値。速度計測の PT32 差は未計測。

<details>
<summary>Top-down pose の速度と VRAM · B8のテキスト表</summary>

| モデル / Backend | P50 (ms/人) | P95 (ms/人) | 速度 (人/s) | NVML (MiB) |
| --- | ---: | ---: | ---: | ---: |
| PMPose-H / PT16 | 32.14 | 34.68 | 30.81 | 2274 |
| PMPose-H / TRT16 | 25.04 | 28.69 | 39.05 | 2064 |
| PMPose-L / PT16 | 24.96 | 27.47 | 39.56 | 1344 |
| PMPose-L / TRT16 | 21.78 | 24.71 | 45.37 | 1312 |
| RTMPose-M / PT16 | 4.73 | 8.30 | 192.89 | 660 |
| RTMPose-M / TRT16 | **1.98** | **2.82** | 475.90 | **572** |
| RTMPose-X / PT16 | 5.70 | 5.86 | 174.80 | 770 |
| RTMPose-X / TRT16 | 3.05 | 3.16 | 326.88 | 722 |
| ViTPose-H（flip あり） / PT16 | 16.34 | 16.58 | 61.08 | 4498 |
| ViTPose-H（flip あり） / TRT16 | 8.16 | 8.36 | 122.16 | 1772 |

</details>

<!-- wiki-assets:end top-down-pose-model-comparison/pose-b8-speed -->

</details>

<details>
<summary>現行 ViTPose-H の backend 別速度</summary>

<!-- wiki-assets:begin top-down-pose-model-comparison/vitpose-flip-backend -->

### ViTPose-H（flip あり）の backend 別速度

![ViTPose-H（flip あり）の backend 別速度。RTX 5060 Ti・同期バッチ wall を crop 数で割る。 B1 は先頭 300 crop、B4 / B8 は固定 384 crop。 数値と状態は直下のテキスト表を参照。](assets/top-down-pose-model-comparison/vitpose-flip-backend.svg)

[SVG 原寸](assets/top-down-pose-model-comparison/vitpose-flip-backend.svg) · [互換 PNG](assets/top-down-pose-model-comparison/vitpose-flip-backend.png)

RTX 5060 Ti・同期バッチ wall を crop 数で割る。 B1 は先頭 300 crop、B4 / B8 は固定 384 crop。

<details>
<summary>ViTPose-H（flip あり）の backend 別速度のテキスト表</summary>

| Batch | Backend | P50 (ms/人) |
| --- | --- | ---: |
| B1 | PT16 | 22.17 |
| B1 | TRT16 | 12.64 |
| B4 | PT16 | 15.86 |
| B4 | TRT16 | 8.77 |
| B8 | PT16 | 16.34 |
| B8 | TRT16 | 8.16 |

</details>

<!-- wiki-assets:end top-down-pose-model-comparison/vitpose-flip-backend -->

</details>

[主比較の30条件](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/comparison.csv)・[RTMPose の計時記録](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/rtmpose_speed.json)・[PMPose の計時記録](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/pmpose_speed.json)

### ViTPose-H flipなしの補助比較

<!-- wiki-assets:begin top-down-pose-model-comparison/vitpose-no-flip -->

### ViTPose-H（flip なし）の補助条件

![ViTPose-H（flip なし）の補助条件。RTX 5060 Ti・同期バッチ wall を crop 数で割る。B1 は先頭 300 crop、B4 / B8 は固定 384 crop。 精度 B8 は固定 BBox（疑似GT）。flip なしは主比較の順位対象外。 数値と状態は直下のテキスト表を参照。](assets/top-down-pose-model-comparison/vitpose-no-flip.svg)

[SVG 原寸](assets/top-down-pose-model-comparison/vitpose-no-flip.svg) · [互換 PNG](assets/top-down-pose-model-comparison/vitpose-no-flip.png)

RTX 5060 Ti・同期バッチ wall を crop 数で割る。B1 は先頭 300 crop、B4 / B8 は固定 384 crop。 精度 B8 は固定 BBox（疑似GT）。flip なしは主比較の順位対象外。

<details>
<summary>ViTPose-H（flip なし）の補助条件のテキスト表</summary>

| Batch | Backend | P50 (ms/人) | P95 (ms/人) | NVML (MiB) | 平均 OKS |
| --- | --- | ---: | ---: | ---: | ---: |
| B1 | PT16 | 19.43 | 25.97 | 4382 | 0.77594 |
| B1 | TRT16 | 8.89 | 10.18 | 1694 | 0.77592 |
| B4 | PT16 | 9.19 | 10.13 | 4392 | 0.77594 |
| B4 | TRT16 | 5.48 | 5.61 | 1772 | 0.77592 |
| B8 | PT16 | 8.49 | 8.77 | 4538 | 0.77594 |
| B8 | TRT16 | 4.92 | 5.14 | 1772 | 0.77592 |

</details>

<!-- wiki-assets:end top-down-pose-model-comparison/vitpose-no-flip -->

flipなし TRT16 の各 batch の計時用 plan と、batch 8 の精度用 plan は異なります。flip を外す採用判断には、同じ plan での精度と下流確認が残ります。 [現行モデルの12計時条件](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-person-model-speed-low-precision/cases.csv)・[補助精度の plan](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/vitpose_accuracy.json)

### 保存済みの精度と PT32 差

主比較15条件と flipなし補助3条件を、候補の順序を固定した採点器で再採点しました。18条件すべてで精度の数値が保存済みの結果と一致しています。PT32 行は方針変更前の精度です。 `PT32差` の P95 と最大は、モデルごとに保存した全コホートの出力差です。 [精度の全条件](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/accuracy.csv)・[再採点と条件別の記録](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000091-run-meiji-topdown-pose-comparison.md)

<!-- wiki-assets:begin top-down-pose-model-comparison/pose-b8-quality -->

### Top-down pose の精度

![Top-down pose の精度。精度 B8・6 クリップ・26,276 人物枠・437,714 関節。固定 BBox・SMPL 由来の疑似GT。参照生成に ViTPose / GVHMR を使用。 OKS / PCK は欠測込み。 数値と状態は直下のテキスト表を参照。](assets/top-down-pose-model-comparison/pose-b8-quality.svg)

[SVG 原寸](assets/top-down-pose-model-comparison/pose-b8-quality.svg) · [互換 PNG](assets/top-down-pose-model-comparison/pose-b8-quality.png)

精度 B8・6 クリップ・26,276 人物枠・437,714 関節。固定 BBox・SMPL 由来の疑似GT。参照生成に ViTPose / GVHMR を使用。 OKS / PCK は欠測込み。

<details>
<summary>Top-down pose の精度のテキスト表</summary>

| モデル / Backend | OKS | PCK .10 (%) | PCK .20 (%) | 誤差 P95 (px) | 欠測関節 |
| --- | ---: | ---: | ---: | ---: | ---: |
| ViTPose-H（flip あり） / PT16 | 0.77778 | 79.48 | 96.36 | 11.94 | 0 |
| ViTPose-H（flip あり） / TRT16 | 0.77777 | **79.48** | 96.36 | 11.94 | 0 |
| RTMPose-M / PT16 | 0.75193 | 76.12 | 94.51 | 13.69 | 0 |
| RTMPose-M / TRT16 | 0.75181 | 76.12 | 94.49 | 13.71 | 1 |
| RTMPose-X / PT16 | 0.76831 | 77.81 | 95.66 | 12.78 | 0 |
| RTMPose-X / TRT16 | 0.76826 | 77.80 | 95.65 | 12.79 | 0 |
| PMPose-L / PT16 | 0.77662 | 78.76 | 96.68 | 11.81 | 0 |
| PMPose-L / TRT16 | 0.77662 | 78.75 | 96.68 | 11.80 | 0 |
| PMPose-H / PT16 | 0.78084 | 79.48 | 97.04 | 11.55 | 0 |
| PMPose-H / TRT16 | **0.78085** | 79.48 | **97.04** | **11.55** | 0 |

</details>

<!-- wiki-assets:end top-down-pose-model-comparison/pose-b8-quality -->

<details>
<summary>参照精度と保存済み PT32 差の比較表</summary>

<!-- wiki-assets:begin top-down-pose-model-comparison/pose-b8-reference -->

### Top-down pose の参考精度

![Top-down pose の参考精度。精度 B8・6 クリップ・26,276 人物枠・437,714 関節。固定 BBox・SMPL 由来の疑似GT。参照生成に ViTPose / GVHMR を使用。 OKS / PCK は欠測込み。 主比較の順位対象外。 数値と状態は直下のテキスト表を参照。](assets/top-down-pose-model-comparison/pose-b8-reference.svg)

[SVG 原寸](assets/top-down-pose-model-comparison/pose-b8-reference.svg) · [互換 PNG](assets/top-down-pose-model-comparison/pose-b8-reference.png)

精度 B8・6 クリップ・26,276 人物枠・437,714 関節。固定 BBox・SMPL 由来の疑似GT。参照生成に ViTPose / GVHMR を使用。 OKS / PCK は欠測込み。 主比較の順位対象外。

<details>
<summary>Top-down pose の参考精度のテキスト表</summary>

| モデル / Backend | OKS | PCK .10 (%) | PCK .20 (%) | 誤差 P95 (px) | 欠測関節 |
| --- | ---: | ---: | ---: | ---: | ---: |
| **保存済み PT32** | | | | | |
| ViTPose-H（flip あり） / PT32 | 0.77777 | 79.48 | 96.36 | 11.94 | 0 |
| RTMPose-M / PT32 | 0.75205 | 76.12 | 94.52 | 13.69 | 0 |
| RTMPose-X / PT32 | 0.76835 | 77.80 | 95.66 | 12.78 | 0 |
| PMPose-L / PT32 | 0.77663 | 78.76 | 96.68 | 11.80 | 0 |
| PMPose-H / PT32 | 0.78084 | 79.47 | 97.04 | 11.55 | 0 |
| **flip なし（補助条件）** | | | | | |
| ViTPose-H（flip なし） / PT32 | 0.77594 | 79.22 | 96.22 | 12.05 | 0 |
| ViTPose-H（flip なし） / PT16 | 0.77594 | 79.22 | 96.22 | 12.05 | 0 |
| ViTPose-H（flip なし） / TRT16 | 0.77592 | 79.21 | 96.22 | 12.05 | 0 |

</details>

<!-- wiki-assets:end top-down-pose-model-comparison/pose-b8-reference -->

<!-- wiki-assets:begin top-down-pose-model-comparison/pose-pt32-difference -->

### 保存済み PT32 との座標差

![保存済み PT32 との座標差。精度 B8・6 クリップ・26,276 人物枠・437,714 関節。同じモデルの PT32 との保存出力差。同期速度計測とは別の記録。 数値と状態は直下のテキスト表を参照。](assets/top-down-pose-model-comparison/pose-pt32-difference.svg)

[SVG 原寸](assets/top-down-pose-model-comparison/pose-pt32-difference.svg) · [互換 PNG](assets/top-down-pose-model-comparison/pose-pt32-difference.png)

精度 B8・6 クリップ・26,276 人物枠・437,714 関節。同じモデルの PT32 との保存出力差。同期速度計測とは別の記録。

<details>
<summary>保存済み PT32 との座標差のテキスト表</summary>

| モデル / Backend | 座標差 P95 (px) | 座標差 最大 (px) |
| --- | ---: | ---: |
| **主比較** | | |
| ViTPose-H（flip あり） / PT16 | 0.01 | 61.50 |
| ViTPose-H（flip あり） / TRT16 | 0.02 | 90.80 |
| RTMPose-M / PT16 | 0.27 | 157.36 |
| RTMPose-M / TRT16 | 0.34 | 119.33 |
| RTMPose-X / PT16 | 0.21 | 72.17 |
| RTMPose-X / TRT16 | 0.29 | 93.56 |
| PMPose-L / PT16 | 0.01 | 1926.60 |
| PMPose-L / TRT16 | 0.03 | 1325.30 |
| PMPose-H / PT16 | 0.01 | 88.34 |
| PMPose-H / TRT16 | 0.03 | 98.74 |
| **flip なし（補助条件）** | | |
| ViTPose-H（flip なし） / PT16 | 0.01 | 144.65 |
| ViTPose-H（flip なし） / TRT16 | 0.03 | 144.65 |

</details>

<!-- wiki-assets:end top-down-pose-model-comparison/pose-pt32-difference -->

</details>

<details>
<summary>疑似GTへの平均・中央値と、丸め桁の細かい保存済み座標差</summary>

- **ViTPose-H flipあり**
  - PT32。疑似GTとの差の平均 / 中央値 4.52 / 3.39 px。
  - PT16。疑似GTとの差の平均 / 中央値 4.52 / 3.39 px、保存済み PT32 差 P95 / 最大 0.0088 / 61.50 px。
  - TRT16。疑似GTとの差の平均 / 中央値 4.52 / 3.39 px、保存済み PT32 差 P95 / 最大 0.0239 / 90.80 px。
- **ViTPose-H flipなし**
  - PT32。疑似GTとの差の平均 / 中央値 4.55 / 3.40 px。
  - PT16。疑似GTとの差の平均 / 中央値 4.55 / 3.40 px、保存済み PT32 差 P95 / 最大 0.0106 / 144.65 px。
  - TRT16。疑似GTとの差の平均 / 中央値 4.55 / 3.40 px、保存済み PT32 差 P95 / 最大 0.0313 / 144.65 px。
- **RTMPose-M**
  - PT32。疑似GTとの差の平均 / 中央値 4.99 / 3.63 px。
  - PT16。疑似GTとの差の平均 / 中央値 4.99 / 3.63 px、保存済み PT32 差 P95 / 最大 0.2719 / 157.36 px。
  - TRT16。疑似GTとの差の平均 / 中央値 5.00 / 3.63 px、保存済み PT32 差 P95 / 最大 0.3359 / 119.33 px。
- **RTMPose-X**
  - PT32。疑似GTとの差の平均 / 中央値 4.72 / 3.47 px。
  - PT16。疑似GTとの差の平均 / 中央値 4.72 / 3.47 px、保存済み PT32 差 P95 / 最大 0.2120 / 72.17 px。
  - TRT16。疑似GTとの差の平均 / 中央値 4.72 / 3.47 px、保存済み PT32 差 P95 / 最大 0.2915 / 93.56 px。
- **PMPose-L**
  - PT32。疑似GTとの差の平均 / 中央値 4.53 / 3.43 px。
  - PT16。疑似GTとの差の平均 / 中央値 4.53 / 3.43 px、保存済み PT32 差 P95 / 最大 0.0121 / 1,926.60 px。
  - TRT16。疑似GTとの差の平均 / 中央値 4.53 / 3.43 px、保存済み PT32 差 P95 / 最大 0.0312 / 1,325.30 px。
- **PMPose-H**
  - PT32。疑似GTとの差の平均 / 中央値 4.45 / 3.40 px。
  - PT16。疑似GTとの差の平均 / 中央値 4.45 / 3.40 px、保存済み PT32 差 P95 / 最大 0.0128 / 88.34 px。
  - TRT16。疑似GTとの差の平均 / 中央値 4.45 / 3.40 px、保存済み PT32 差 P95 / 最大 0.0296 / 98.74 px。

</details>

小さい P95 と大きい最大差が同時に観測されました。ViTPose-H flipあり TRT16 は446,692出力関節のうち97点で差が5 pxを超え、最大は90.80 pxでした。共通基準には最大5 pxも含まれます。精度全コホートの座標差は図表と上の補足に保持し、新規の計時条件の判定は「PT32未計測」です。 [ViTPose の PT32 差と母数](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/vitpose_accuracy.json)・[共通基準](Person-Model-Comparison-Methods)

384固定 crop を使った初回の保存済み速度比較では、ViTPose-H flipありの PT16/TRT16 は当時の各 batch の判定を通過し、flipなしの PT16/TRT16 は不成立でした。例として batch 1 の最大関節差は flipあり TRT16 が1.93 px、flipなし TRT16 が20.55 pxです。精度用の全コホートと初回速度用 crop では母集団が異なります。 [初回の結果と出力差](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-person-model-speed-baseline/cases.json)

### 現行 PT32 の旧計時

バッチ終端の同期修正前の暫定値です。上の同期済み比較や Pareto に使っていません。 [初回ハーネスの条件別結果](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-person-model-speed-baseline/cases.csv)

<details>
<summary>ViTPose-H PT32 の旧計時（同期修正前）</summary>

各行は wall P50 / P95（ms/人）、NVML 全体値（MiB）の順です。

- **ViTPose-H flipあり**
  - B1。57.48 / 58.61、3,060。
  - B4。50.99 / 51.61、3,182。
  - B8。50.76 / 51.00、3,376。
- **ViTPose-H flipなし**
  - B1。35.45 / 37.36、3,044。
  - B4。26.43 / 26.70、3,090。
  - B8。25.97 / 26.17、3,200。

</details>

## Sapiens2 の対象外判断と試行

<!-- wiki-assets:begin top-down-pose-model-comparison/sapiens2-status -->

### Sapiens2 の試行と採点状況

![Sapiens2 の試行と採点状況。GPU 時間を理由に比較範囲から除外。TRT16 は ReduceMean の変換で停止。5B PT32 はロードの完了を確認。 数値と状態は直下のテキスト表を参照。](assets/top-down-pose-model-comparison/sapiens2-status.svg)

[SVG 原寸](assets/top-down-pose-model-comparison/sapiens2-status.svg) · [互換 PNG](assets/top-down-pose-model-comparison/sapiens2-status.png)

GPU 時間を理由に比較範囲から除外。TRT16 は ReduceMean の変換で停止。5B PT32 はロードの完了を確認。

<details>
<summary>Sapiens2 の試行と採点状況のテキスト表</summary>

| モデル | Backend | 平均 OKS | P50 (ms/人) | 状態 |
| --- | --- | ---: | ---: | --- |
| Sapiens2-1B | PT32 | — | — | 打ち切り・未計測 |
| Sapiens2-1B | PT16 | — | — | 取消・未計測 |
| Sapiens2-1B | TRT16 | — | — | 変換停止・計測取消 |
| Sapiens2-5B | PT32 | — | — | 重みロードのみ |
| Sapiens2-5B | PT16 | — | — | 取消・未計測 |
| Sapiens2-5B | TRT16 | — | — | 変換停止・計測取消 |

</details>

<!-- wiki-assets:end top-down-pose-model-comparison/sapiens2-status -->

1B の PT32 は採点結果を得る前に打ち切り、5B の PT32 は重みロードのみでした。両サイズの PT16 は精度計測を取り消し、TRT16 は変換が停止したため精度計測を取り消しました。

- **1B PT32** の精度計測は約8時間で約34%まで進み、途中で終了しました。処理は約3.2秒/人、全26,276人物では約23時間の見込みでした。全コホート完了時に予測を保存するため、採点に使える途中結果はありません。
- **5B PT32** の重みデータは20,480,794,652 bytes、CUDA 報告のデバイス容量は17,074,749,440 bytesでした。ロード時の PyTorch allocated peak は20,540,379,648 bytesです。CUDA へのロードは完了し、親は WSL のホストメモリへの退避と記録しました。この試行の記録はロード完了です。常駐 VRAM と forward の速度・精度は未計測です。
- 両サイズの ONNX は構造検査を通りました。TensorRT の初回 build は、RMSNorm の `ReduceMean` に渡す軸入力が TensorRT の要求する定数 initializer になっていないため停止しました。使用できる engine とその出力差は得られていません。
- ユーザーは GPU 時間を理由に両サイズの全条件を対象から外しました。本番採用を検討する場合は、姿勢推定への biometric processing 条項の適用、派生物を再配布する際のライセンス同梱、発表時の利用明記が確認事項です。

[ユーザー判断](https://github.com/Motoki0705/tennis-lab/issues/2492)・[Sapiens2 のロード・変換・取り消し](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/sapiens2.md#conversion-and-accuracy-evidence)

## 難条件と欠測

小人物は高さ80 px未満の13,330人物行です。高速手首は、配置済み SMPL の左右のうち大きい手首速度が上位10%の2,609人物行で、閾値は3.749 m/sでした。遮蔽疑いは370人物行のうち、70行・989関節が OKS の採点対象に残りました。図表は群ごとの有効参照・欠測・PCK を示します。左手首の画素誤差は直下の補足に記載しています。 [難条件の定義](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/README.md#difficulty-and-temporal-diagnostics)・[関節別の全714行](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/difficulty_pt32.csv)

<!-- wiki-assets:begin top-down-pose-model-comparison/pose-pt32-difficulty -->

### 難条件別の PT32 診断

![難条件別の PT32 診断。固定 BBox・SMPL 由来疑似GT。各群で 17 関節の PCK .10 適合数を合計し、欠測込みの有効参照数で割る。 群は重複可。手首の高速移動は参照速度の上位 10% を使用。 数値と状態は直下のテキスト表を参照。](assets/top-down-pose-model-comparison/pose-pt32-difficulty.svg)

[SVG 原寸](assets/top-down-pose-model-comparison/pose-pt32-difficulty.svg) · [互換 PNG](assets/top-down-pose-model-comparison/pose-pt32-difficulty.png)

固定 BBox・SMPL 由来疑似GT。各群で 17 関節の PCK .10 適合数を合計し、欠測込みの有効参照数で割る。 群は重複可。手首の高速移動は参照速度の上位 10% を使用。

<details>
<summary>難条件別の PT32 診断のテキスト表</summary>

| モデル | 有効参照 | 欠測 | PCK .10 (%) |
| --- | ---: | ---: | ---: |
| **全条件** | | | |
| ViTPose-H（flip あり） | 437714 | 0 | 79.48 |
| RTMPose-M | 437714 | 0 | 76.12 |
| RTMPose-X | 437714 | 0 | 77.80 |
| PMPose-L | 437714 | 0 | 78.76 |
| PMPose-H | 437714 | 0 | 79.47 |
| ViTPose-H（flip なし） | 437714 | 0 | 79.22 |
| **小人物** | | | |
| ViTPose-H（flip あり） | 218764 | 0 | 74.41 |
| RTMPose-M | 218764 | 0 | 71.73 |
| RTMPose-X | 218764 | 0 | 72.86 |
| PMPose-L | 218764 | 0 | 73.09 |
| PMPose-H | 218764 | 0 | 74.29 |
| ViTPose-H（flip なし） | 218764 | 0 | 74.07 |
| **BBox 重なり** | | | |
| ViTPose-H（flip あり） | 29696 | 0 | 70.97 |
| RTMPose-M | 29696 | 0 | 70.65 |
| RTMPose-X | 29696 | 0 | 71.69 |
| PMPose-L | 29696 | 0 | 71.48 |
| PMPose-H | 29696 | 0 | 73.22 |
| ViTPose-H（flip なし） | 29696 | 0 | 70.44 |
| **画像端** | | | |
| ViTPose-H（flip あり） | 4317 | 0 | 76.60 |
| RTMPose-M | 4317 | 0 | 73.31 |
| RTMPose-X | 4317 | 0 | 73.96 |
| PMPose-L | 4317 | 0 | 74.45 |
| PMPose-H | 4317 | 0 | 74.31 |
| ViTPose-H（flip なし） | 4317 | 0 | 76.21 |
| **選手間遮蔽の疑い** | | | |
| ViTPose-H（flip あり） | 989 | 0 | 42.47 |
| RTMPose-M | 989 | 0 | 53.69 |
| RTMPose-X | 989 | 0 | 51.67 |
| PMPose-L | 989 | 0 | 46.51 |
| PMPose-H | 989 | 0 | 55.81 |
| ViTPose-H（flip なし） | 989 | 0 | 41.86 |
| **参照関節不足** | | | |
| ViTPose-H（flip あり） | 7954 | 0 | 61.64 |
| RTMPose-M | 7954 | 0 | 61.05 |
| RTMPose-X | 7954 | 0 | 62.45 |
| PMPose-L | 7954 | 0 | 62.58 |
| PMPose-H | 7954 | 0 | 64.43 |
| ViTPose-H（flip なし） | 7954 | 0 | 61.28 |
| **手首の高速移動** | | | |
| ViTPose-H（flip あり） | 43243 | 0 | 72.89 |
| RTMPose-M | 43243 | 0 | 69.24 |
| RTMPose-X | 43243 | 0 | 70.72 |
| PMPose-L | 43243 | 0 | 72.10 |
| PMPose-H | 43243 | 0 | 72.48 |
| ViTPose-H（flip なし） | 43243 | 0 | 72.66 |

</details>

<!-- wiki-assets:end top-down-pose-model-comparison/pose-pt32-difficulty -->

<details>
<summary>難条件ごとの PT32 左手首の誤差 P95</summary>

疑似GTに対する距離の P95（px）です。

- **全体**（採点 25,749 関節）
  - ViTPose-H。flip あり 16.44、なし 16.57。
  - RTMPose。M 19.52、X 18.32。
  - PMPose。L 16.92、H 16.00。
- **小人物**（採点 12,851 関節）
  - ViTPose-H。flip あり 13.54、なし 13.83。
  - RTMPose。M 15.81、X 14.31。
  - PMPose。L 13.56、H 12.29。
- **高速手首**（採点 2,536 関節）
  - ViTPose-H。flip あり 28.32、なし 28.92。
  - RTMPose。M 30.76、X 30.16。
  - PMPose。L 28.56、H 28.00。
- **BBox 重なり**（採点 1,753 関節）
  - ViTPose-H。flip あり 22.73、なし 22.92。
  - RTMPose。M 21.97、X 22.92。
  - PMPose。L 23.40、H 19.99。
- **画面端**（採点 271 関節）
  - ViTPose-H。flip あり 31.77、なし 32.50。
  - RTMPose。M 32.64、X 34.73。
  - PMPose。L 33.56、H 32.58。
- **選手間の遮蔽疑い**（採点 65 関節）
  - ViTPose-H。flip あり 43.83、なし 43.79。
  - RTMPose。M 38.65、X 37.09。
  - PMPose。L 41.45、H 37.03。
- **参照関節の欠け**（採点 469 関節）
  - ViTPose-H。flip あり 36.53、なし 36.67。
  - RTMPose。M 32.64、X 33.75。
  - PMPose。L 30.87、H 30.38。

</details>

- BBox 重なりは同じ画像で疑似 BBox の IoU が0.10を超える群、画面端は BBox が元画像の端から10 px以内に来る群です。参照関節の欠けは有効17点未満の群です。遮蔽と参照関節の欠けを含む群でも、集計対象は各人物の有効参照関節に限ります。
- 高速手首の PT32 左手首で、ViTPose-H flipありと PMPose-H は画素誤差 P95 が28.32 / 28.00 px、時間方向の残差 jitter P95 が33.75 / 29.04 pxでした。jitter は同じ視点・選手の等間隔3時刻で、元画素残差の二階差の大きさです。高速手首の群はスイングの代理指標で、動作種別は未判定です。
- 遮蔽疑い群の同じ2モデルの PT32 平均 OKS は0.41310 / 0.56607でした。左手首の補足はこの部位だけを対象にしているので、この全有効関節の OKS と母数が異なります。
- RTMPose-X TRT16 の小人物 OKS は0.74393（現行0.74486）、高速手首は0.72147（現行0.74060）です。固定枠でも難条件で差の出方が変わり、全体平均だけからは読み取れません。
- 18条件の保存予測で、各96のクリップ・カメラ・選手系列のフレーム順と CPU float32 の `(F,17,3)` への変換を検証しました。RTMPose-M TRT16 で右手首1点の座標が NaN になり、現行パイプラインの有限値契約には欠測処理が必要です。

[難条件と出力契約の確認](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000091-run-meiji-topdown-pose-comparison.md)・[現行の姿勢入力の契約](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/components/person_features.py)

代表の6クリップ × 4視点を固定して各候補の同期重ね描きを生成しました。backend 間の大きい差と画面端の手首の外れ例も保存しています。可視化はローカルに保管しており、Wiki には載せていません。 [同期確認の手順](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/README.md#review-synchronized-overlays)

## 比較図と下流で試す候補

<!-- wiki-assets:begin top-down-pose-model-comparison/pose-b1-pareto -->

### Top-down pose の精度と遅延 · 速度 B1

![Top-down pose の精度と遅延 · 速度 B1。速度 B1・固定 300 crop・RTX 5060 Ti の同期 wall。 精度 B8・6 クリップ・26,276 人物枠・437,714 関節の SMPL 由来疑似GT。 外枠は OKS・P50・NVML（全体）の 3 指標で非支配。 数値と状態は直下のテキスト表を参照。](assets/top-down-pose-model-comparison/pose-b1-pareto.svg)

[SVG 原寸](assets/top-down-pose-model-comparison/pose-b1-pareto.svg) · [互換 PNG](assets/top-down-pose-model-comparison/pose-b1-pareto.png)

速度 B1・固定 300 crop・RTX 5060 Ti の同期 wall。 精度 B8・6 クリップ・26,276 人物枠・437,714 関節の SMPL 由来疑似GT。 外枠は OKS・P50・NVML（全体）の 3 指標で非支配。

<details>
<summary>Top-down pose の精度と遅延 · 速度 B1のテキスト表</summary>

| モデル | Backend | P50 (ms/人) | 平均 OKS | NVML (MiB) | 3 指標 Pareto |
| --- | --- | ---: | ---: | ---: | --- |
| PMPose-H | PT16 | 60.98 | 0.78084 | 2206 | 支配あり |
| PMPose-H | TRT16 | 41.25 | 0.78085 | 2044 | 非支配 |
| PMPose-L | PT16 | 65.68 | 0.77662 | 1334 | 非支配 |
| PMPose-L | TRT16 | 30.98 | 0.77662 | 1292 | 非支配 |
| RTMPose-M | PT16 | 31.04 | 0.75193 | 528 | 非支配 |
| RTMPose-M | TRT16 | 7.28 | 0.75181 | 548 | 非支配 |
| RTMPose-X | PT16 | 35.76 | 0.76831 | 610 | 非支配 |
| RTMPose-X | TRT16 | 9.01 | 0.76826 | 698 | 非支配 |
| ViTPose-H（flip あり） | PT16 | 22.17 | 0.77778 | 4388 | 非支配 |
| ViTPose-H（flip あり） | TRT16 | 12.64 | 0.77777 | 1752 | 非支配 |

</details>

<!-- wiki-assets:end top-down-pose-model-comparison/pose-b1-pareto -->

<details>
<summary>速度 B4 と B8 の精度・遅延グラフ</summary>

<!-- wiki-assets:begin top-down-pose-model-comparison/pose-b4-pareto -->

### Top-down pose の精度と遅延 · 速度 B4

![Top-down pose の精度と遅延 · 速度 B4。速度 B4・固定 384 crop・RTX 5060 Ti の同期 wall。 精度 B8・6 クリップ・26,276 人物枠・437,714 関節の SMPL 由来疑似GT。 外枠は OKS・P50・NVML（全体）の 3 指標で非支配。 数値と状態は直下のテキスト表を参照。](assets/top-down-pose-model-comparison/pose-b4-pareto.svg)

[SVG 原寸](assets/top-down-pose-model-comparison/pose-b4-pareto.svg) · [互換 PNG](assets/top-down-pose-model-comparison/pose-b4-pareto.png)

速度 B4・固定 384 crop・RTX 5060 Ti の同期 wall。 精度 B8・6 クリップ・26,276 人物枠・437,714 関節の SMPL 由来疑似GT。 外枠は OKS・P50・NVML（全体）の 3 指標で非支配。

<details>
<summary>Top-down pose の精度と遅延 · 速度 B4のテキスト表</summary>

| モデル | Backend | P50 (ms/人) | 平均 OKS | NVML (MiB) | 3 指標 Pareto |
| --- | --- | ---: | ---: | ---: | --- |
| PMPose-H | PT16 | 36.36 | 0.78084 | 2212 | 支配あり |
| PMPose-H | TRT16 | 26.66 | 0.78085 | 2064 | 非支配 |
| PMPose-L | PT16 | 26.80 | 0.77662 | 1332 | 非支配 |
| PMPose-L | TRT16 | 22.28 | 0.77662 | 1312 | 非支配 |
| RTMPose-M | PT16 | 8.68 | 0.75193 | 572 | 非支配 |
| RTMPose-M | TRT16 | 2.71 | 0.75181 | 570 | 非支配 |
| RTMPose-X | PT16 | 7.31 | 0.76831 | 680 | 非支配 |
| RTMPose-X | TRT16 | 3.70 | 0.76826 | 720 | 非支配 |
| ViTPose-H（flip あり） | PT16 | 15.86 | 0.77778 | 4638 | 非支配 |
| ViTPose-H（flip あり） | TRT16 | 8.77 | 0.77777 | 1772 | 非支配 |

</details>

<!-- wiki-assets:end top-down-pose-model-comparison/pose-b4-pareto -->

<!-- wiki-assets:begin top-down-pose-model-comparison/pose-b8-pareto -->

### Top-down pose の精度と遅延 · 速度 B8

![Top-down pose の精度と遅延 · 速度 B8。速度 B8・固定 384 crop・RTX 5060 Ti の同期 wall。 精度 B8・6 クリップ・26,276 人物枠・437,714 関節の SMPL 由来疑似GT。 外枠は OKS・P50・NVML（全体）の 3 指標で非支配。 数値と状態は直下のテキスト表を参照。](assets/top-down-pose-model-comparison/pose-b8-pareto.svg)

[SVG 原寸](assets/top-down-pose-model-comparison/pose-b8-pareto.svg) · [互換 PNG](assets/top-down-pose-model-comparison/pose-b8-pareto.png)

速度 B8・固定 384 crop・RTX 5060 Ti の同期 wall。 精度 B8・6 クリップ・26,276 人物枠・437,714 関節の SMPL 由来疑似GT。 外枠は OKS・P50・NVML（全体）の 3 指標で非支配。

<details>
<summary>Top-down pose の精度と遅延 · 速度 B8のテキスト表</summary>

| モデル | Backend | P50 (ms/人) | 平均 OKS | NVML (MiB) | 3 指標 Pareto |
| --- | --- | ---: | ---: | ---: | --- |
| PMPose-H | PT16 | 32.14 | 0.78084 | 2274 | 支配あり |
| PMPose-H | TRT16 | 25.04 | 0.78085 | 2064 | 非支配 |
| PMPose-L | PT16 | 24.96 | 0.77662 | 1344 | 非支配 |
| PMPose-L | TRT16 | 21.78 | 0.77662 | 1312 | 非支配 |
| RTMPose-M | PT16 | 4.73 | 0.75193 | 660 | 非支配 |
| RTMPose-M | TRT16 | 1.98 | 0.75181 | 572 | 非支配 |
| RTMPose-X | PT16 | 5.70 | 0.76831 | 770 | 非支配 |
| RTMPose-X | TRT16 | 3.05 | 0.76826 | 722 | 非支配 |
| ViTPose-H（flip あり） | PT16 | 16.34 | 0.77778 | 4498 | 非支配 |
| ViTPose-H（flip あり） | TRT16 | 8.16 | 0.77777 | 1772 | 非支配 |

</details>

<!-- wiki-assets:end top-down-pose-model-comparison/pose-b8-pareto -->

</details>

図の縦軸は batch 8 の固定枠 OKS、横軸は表示された速度 batch の wall P50 です。同じ速度 batch の NVML 最大値はテキスト表で確認できます。旧 B1 図では右側の横軸に NVML 最大値を表示しています。速度 batch ごとに OKS を最大化し、wall P50 と NVML を最小化する3指標で Pareto を判定しました。各 batch の10条件のうち9条件が残り、PMPose-H PT16 は同モデルの TRT16 に対し優位な指標がありませんでした。図の全点で新規計時の出力差判定は「PT32未計測」です。保存済みの座標差は「保存済みの精度と PT32 差」で確認できます。 [Pareto の計算と入力条件](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/README.md#speed-and-memory)

- **RTMPose-X TRT16**
  - 親の推奨。batch 1 で 9.01 / 12.11 ms/人、698 MiB。現行比 P50 28.7%・P95 10.1%・NVML 60.2%低下、B8 精度の平均 OKS は−0.95ポイント。
  - 高速動作やクリップ別のばらつき、SimCC confidence の較正、実 BBox、追跡・3Dへの影響、重みと engine の本番利用・再配布条件が未確認。
- **RTMPose-M TRT16**
  - batch 8 のスループット475.9人/秒。batch 1 の P50 は7.28 ms/人、P95 は14.22 ms/人で現行13.47より長い。平均 OKS は現行より2.60ポイント低い。
  - 右手首の欠測への対応と、速さを優先できる条件の確認。
- **PMPose-H TRT16**
  - 平均 OKS は0.78085、現行比＋0.31ポイント。batch 1 の P50 は41.25 ms/人で現行の3.26倍。
  - 精度差はクリップで方向が変わる。GPL-3.0 の組み込み・配布方法と expected OKS の運用を確認。
- **PMPose-L TRT16**
  - 平均 OKS は0.77662、batch 1 の P50 は30.98 ms/人。GPU forward P50 は9.77 ms、前処理 P50 は16.06 ms。
  - 前後処理を含む時間と品質を下流で確認。

重み・engine の利用条件は推論速度や精度だけでは決まりません。2D座標と confidence が実検出の crop、追跡・選別、三角測量・身体配置へ与える影響は未確認です。 [結果ノードと採用前の検証](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000091-run-meiji-topdown-pose-comparison.md)・[RTMPose 利用条件](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/rtmpose.md)・[PMPose 利用条件](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/PMPose.md#license)

## 出典・関連ページ

本文の比較・判断記録の参照時点は 2026-11-26 です。

- [精度・速度比較](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/comparison.csv)
- [精度と出力差](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/accuracy.csv)
- [比較手順](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/README.md)
- [人物モデル比較の概要](Person-Model-Comparison-Overview)
- [Pillar I: 標準パイプライン全体仕様](Tennis-Scene-Pipeline-Overview)
- [検出器・ECPose の実 BBox 比較](Person-Detector-and-ECPose-Comparison)
- [人物検出・2D姿勢・追跡の標準経路](Component-Person-Detection-and-Tracking)
- [旧 B1 Pareto 図](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/pareto-batch1.png)

### 図表の正本

- [`run-meiji-topdown-pose-comparison/accuracy.csv`](https://github.com/Motoki0705/tennis-lab/blob/8d629a35289f475e514291167435c333876afdd2/knowledge/runs/run-meiji-topdown-pose-comparison/accuracy.csv)
- [`run-meiji-topdown-pose-comparison/comparison.csv`](https://github.com/Motoki0705/tennis-lab/blob/8d629a35289f475e514291167435c333876afdd2/knowledge/runs/run-meiji-topdown-pose-comparison/comparison.csv)
- [`run-meiji-topdown-pose-comparison/difficulty_pt32.csv`](https://github.com/Motoki0705/tennis-lab/blob/8d629a35289f475e514291167435c333876afdd2/knowledge/runs/run-meiji-topdown-pose-comparison/difficulty_pt32.csv)
- [`run-meiji-topdown-pose-comparison/sapiens2_attempts.json`](https://github.com/Motoki0705/tennis-lab/blob/8d629a35289f475e514291167435c333876afdd2/knowledge/runs/run-meiji-topdown-pose-comparison/sapiens2_attempts.json)
- [`run-person-model-speed-low-precision/cases.csv`](https://github.com/Motoki0705/tennis-lab/blob/8d629a35289f475e514291167435c333876afdd2/knowledge/runs/run-person-model-speed-low-precision/cases.csv)
