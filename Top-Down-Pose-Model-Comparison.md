# Top-down 2D pose の比較

| 項目 | 内容 |
|---|---|
| **想定読者** | 固定 BBox 入力に対する姿勢推定モデルを選ぶ開発者・研究者 |
| **検索キーワード** | ViTPose-H, RTMPose-M/X, PMPose-L/H, Sapiens2, flip test, COCO17, OKS, SimCC, TRT16 |
| **正本ファイル** | [精度・速度比較](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/comparison.csv)、[精度と出力差](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/accuracy.csv)、[比較手順](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/README.md) |

> ← [人物モデル比較の概要へ戻る](Person-Model-Comparison-Overview)・[Pillar I: 標準パイプライン全体仕様](Tennis-Scene-Pipeline-Overview)

基準日 2026-11-26

## 比較したモデルと入力

どのモデルにも同じ疑似 BBox を渡し、COCO17 を元画像の画素座標に戻して比較しました。評価は6,844画像・26,276人物枠・437,714採点関節です。関節が1点以上採点可能な25,811人物行が平均 OKS の分母です。候補の BBox が後段をどう変えるかは、実検出器の枠を使った下流確認に残っています。 [共通の採点方法](Person-Model-Comparison-Methods)・[結果ノード](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000091-run-meiji-topdown-pose-comparison.md)

| モデル | 固定した重み・学習条件 | 入力・出力と flip | 利用条件の記録 |
|---|---|---|---|
| ViTPose-H flipあり／なし | GVHMR 配布の `vitpose-h-multi-coco.pth`。COCO17 用の現行重み | 256 × 192、長辺1.2倍の正方形 crop、UDP。flipありでは正順と反転を同じ forward にまとめる。なしは正順だけ | ViTPose 公式コード Apache-2.0。配布重み・元学習データの条件は別途確認 |
| RTMPose-M / X | MMPose 公式 Body7 学習、Halpe26、700 epoch の重み。設定名の Body8 は OCHuman を足した評価用の組み合わせ | 384 × 288、余白1.25。水平 flip の2回の forward を融合し、SimCC を復号。先頭17点は COCO17 | MMPose コード Apache-2.0。公開重みや engine の商用利用・再配布は未確認 |
| PMPose-L / H | BBoxMaskPose の公式 `PMPose-l-1.0.0.pth` / `PMPose-h-1.0.0.pth`、COCO / AIC / MPII に対応する23点定義 | BBox から作る矩形マスク、余白1.25、256 × 192、flip の2 forward、DARK UDP。先頭17点を採点し、expected OKS を関節 score として保存 | コード・PMPose 重みは GPL-3.0。配布形態と変換物への条件の適用は採用時に確認 |
| Sapiens2-1B / 5B | Meta 公式 `sapiens2_1b_pose.safetensors` / `sapiens2_5b_pose.safetensors` | 1,024 × 768、flip の2 forward。名前で照合した COCO17 の熱マップから復号 | Meta Sapiens2 License の固定版に2026-11-24に評価目的で同意。両サイズとも比較から除外 |

[ViTPose 重みの由来](https://github.com/Motoki0705/tennis-lab/blob/main/LICENSES.md#third-party-weights-and-body-model-assets)・[RTMPose の重みと入出力](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/rtmpose.md)・[PMPose の重みと入出力](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/PMPose.md)・[Sapiens2 の試行条件](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/sapiens2.md)

採点対象の BBox と品質マスクは候補間で共通です。枠の照合は全条件で26,276/26,276件でした。各モデルの confidence は意味が異なるため、固定枠の精度集計では有限な生 score をすべて有効としています。推定関節が非有限なら欠測として扱います。 [精度計測の入口](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/README.md#accuracy-command)

## 同期済みの速度・VRAMと固定枠精度

- 主比較表はモデル5種 × backend 2種 × 速度 batch（B）1・4・8の全30条件です。全条件で計時を完了し、新規計時の出力差判定は **PT32未計測** です。
- B1/B4/B8 の P50 / P95 は同期済み wall の **ms/人**、MiB は **NVML のデバイス全体のサンプル最大値**です。
- OKS と保存済み座標差は精度用全コホートの batch 8 です。batch 1・4 の精度は未計測です。保存済み座標差は同じモデルの PT32 出力との差で、疑似GTへの画素誤差と区別します。

<!-- table: pose_main -->
| モデル | 条件 | 平均 OKS (B8) | B1 P50 / P95 | B1 MiB | B4 P50 / P95 | B4 MiB | B8 P50 / P95 | B8 MiB | 保存済み PT32 差 P95 / 最大 (px) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ViTPose-H flipあり | PT16 | 0.77778 | 22.17 / 28.72 | 4,388 | 15.86 / 16.17 | 4,638 | 16.34 / 16.58 | 4,498 | 0.0088 / 61.50 |
| ViTPose-H flipあり | TRT16 | 0.77777 | 12.64 / 13.47 | 1,752 | 8.77 / 9.11 | 1,772 | 8.16 / 8.36 | 1,772 | 0.0239 / 90.80 |
| RTMPose-M | PT16 | 0.75193 | 31.04 / 42.98 | 528 | 8.68 / 15.26 | 572 | 4.73 / 8.30 | 660 | 0.2719 / 157.36 |
| RTMPose-M | TRT16 | 0.75181 | 7.28 / 14.22 | 548 | 2.71 / 3.60 | 570 | 1.98 / 2.82 | 572 | 0.3359 / 119.33 |
| RTMPose-X | PT16 | 0.76831 | 35.76 / 83.82 | 610 | 7.31 / 8.86 | 680 | 5.70 / 5.86 | 770 | 0.2120 / 72.17 |
| RTMPose-X | TRT16 | 0.76826 | 9.01 / 12.11 | 698 | 3.70 / 4.00 | 720 | 3.05 / 3.16 | 722 | 0.2915 / 93.56 |
| PMPose-L | PT16 | 0.77662 | 65.68 / 115.16 | 1,334 | 26.80 / 28.62 | 1,332 | 24.96 / 27.47 | 1,344 | 0.0121 / 1,926.60 |
| PMPose-L | TRT16 | 0.77662 | 30.98 / 50.31 | 1,292 | 22.28 / 25.13 | 1,312 | 21.78 / 24.71 | 1,312 | 0.0312 / 1,325.30 |
| PMPose-H | PT16 | 0.78084 | 60.98 / 93.20 | 2,206 | 36.36 / 45.16 | 2,212 | 32.14 / 34.68 | 2,274 | 0.0128 / 88.34 |
| PMPose-H | TRT16 | 0.78085 | 41.25 / 49.84 | 2,044 | 26.66 / 31.48 | 2,064 | 25.04 / 28.69 | 2,064 | 0.0296 / 98.74 |
<!-- /table -->

[主比較の30条件](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/comparison.csv)・[RTMPose の計時記録](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/rtmpose_speed.json)・[PMPose の計時記録](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/pmpose_speed.json)

### ViTPose-H flipなしの補助比較

<!-- table: pose_noflip -->
| モデル | 条件 | 平均 OKS (B8) | B1 P50 / P95 | B1 MiB | B4 P50 / P95 | B4 MiB | B8 P50 / P95 | B8 MiB | 保存済み PT32 差 P95 / 最大 (px) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ViTPose-H flipなし | PT16 | 0.77594 | 19.43 / 25.97 | 4,382 | 9.19 / 10.13 | 4,392 | 8.49 / 8.77 | 4,538 | 0.0106 / 144.65 |
| ViTPose-H flipなし | TRT16 | 0.77592 | 8.89 / 10.18 | 1,694 | 5.48 / 5.61 | 1,772 | 4.92 / 5.14 | 1,772 | 0.0313 / 144.65 |
<!-- /table -->

flipなし TRT16 の各 batch の計時用 plan と、batch 8 の精度用 plan は異なります。flip を外す採用判断には、同じ plan での精度と下流確認が残ります。 [現行モデルの12計時条件](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-person-model-speed-low-precision/cases.csv)・[補助精度の plan](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/vitpose_accuracy.json)

### 保存済みの精度と PT32 差

主比較15条件と flipなし補助3条件を、候補の順序を固定した採点器で再採点しました。18条件すべてで精度の数値が保存済みの結果と一致しています。PT32 行は方針変更前の精度です。 `PT32差` の P95 と最大は、モデルごとに保存した全コホートの出力差です。 [精度の全条件](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/accuracy.csv)・[再採点と条件別の記録](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000091-run-meiji-topdown-pose-comparison.md)

<!-- table: pose_accuracy -->
| モデル | 条件 | 平均 OKS | PCK 0.10 | PCK 0.20 | 平均 px | 中央値 px | P95 px | 欠測関節 | PT32差 P95 px | PT32差 最大 px |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ViTPose-H flipあり | PT32 | 0.77777 | 79.48% | 96.36% | 4.52 | 3.39 | 11.94 | 0 | — | — |
| ViTPose-H flipあり | PT16 | 0.77778 | 79.48% | 96.36% | 4.52 | 3.39 | 11.94 | 0 | 0.0088 | 61.50 |
| ViTPose-H flipあり | TRT16 | 0.77777 | 79.48% | 96.36% | 4.52 | 3.39 | 11.94 | 0 | 0.0239 | 90.80 |
| ViTPose-H flipなし | PT32 | 0.77594 | 79.22% | 96.22% | 4.55 | 3.40 | 12.05 | 0 | — | — |
| ViTPose-H flipなし | PT16 | 0.77594 | 79.22% | 96.22% | 4.55 | 3.40 | 12.05 | 0 | 0.0106 | 144.65 |
| ViTPose-H flipなし | TRT16 | 0.77592 | 79.21% | 96.22% | 4.55 | 3.40 | 12.05 | 0 | 0.0313 | 144.65 |
| RTMPose-M | PT32 | 0.75205 | 76.12% | 94.52% | 4.99 | 3.63 | 13.69 | 0 | — | — |
| RTMPose-M | PT16 | 0.75193 | 76.12% | 94.51% | 4.99 | 3.63 | 13.69 | 0 | 0.2719 | 157.36 |
| RTMPose-M | TRT16 | 0.75181 | 76.12% | 94.49% | 5.00 | 3.63 | 13.71 | 1 | 0.3359 | 119.33 |
| RTMPose-X | PT32 | 0.76835 | 77.80% | 95.66% | 4.72 | 3.47 | 12.78 | 0 | — | — |
| RTMPose-X | PT16 | 0.76831 | 77.81% | 95.66% | 4.72 | 3.47 | 12.78 | 0 | 0.2120 | 72.17 |
| RTMPose-X | TRT16 | 0.76826 | 77.80% | 95.65% | 4.72 | 3.47 | 12.79 | 0 | 0.2915 | 93.56 |
| PMPose-L | PT32 | 0.77663 | 78.76% | 96.68% | 4.53 | 3.43 | 11.80 | 0 | — | — |
| PMPose-L | PT16 | 0.77662 | 78.76% | 96.68% | 4.53 | 3.43 | 11.81 | 0 | 0.0121 | 1,926.60 |
| PMPose-L | TRT16 | 0.77662 | 78.75% | 96.68% | 4.53 | 3.43 | 11.80 | 0 | 0.0312 | 1,325.30 |
| PMPose-H | PT32 | 0.78084 | 79.47% | 97.04% | 4.45 | 3.40 | 11.55 | 0 | — | — |
| PMPose-H | PT16 | 0.78084 | 79.48% | 97.04% | 4.45 | 3.40 | 11.55 | 0 | 0.0128 | 88.34 |
| PMPose-H | TRT16 | 0.78085 | 79.48% | 97.04% | 4.45 | 3.40 | 11.55 | 0 | 0.0296 | 98.74 |
<!-- /table -->

小さい P95 と大きい最大差が同時に観測されました。ViTPose-H flipあり TRT16 は446,692出力関節のうち97点で差が5 pxを超え、最大は90.80 pxでした。共通基準には最大5 pxも含まれます。精度全コホートの座標差は上の表に保持し、新規の計時条件の判定は「PT32未計測」です。 [ViTPose の PT32 差と母数](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/vitpose_accuracy.json)・[共通基準](Person-Model-Comparison-Methods)

384固定 crop を使った初回の保存済み速度比較では、ViTPose-H flipありの PT16/TRT16 は当時の各 batch の判定を通過し、flipなしの PT16/TRT16 は不成立でした。例として batch 1 の最大関節差は flipあり TRT16 が1.93 px、flipなし TRT16 が20.55 pxです。精度用の全コホートと初回速度用 crop では母集団が異なります。 [初回の結果と出力差](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-person-model-speed-baseline/cases.json)

### 現行 PT32 の旧計時

バッチ終端の同期修正前の暫定値です。上の同期済み比較や Pareto に使っていません。 [初回ハーネスの条件別結果](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-person-model-speed-baseline/cases.csv)

<!-- table: pose_history -->
| 条件（PT32） | 人物 B | wall P50 / P95 (ms/人) | NVML (MiB) |
| --- | --- | --- | --- |
| ViTPose-H flipあり | 1 | 57.48 / 58.61 | 3,060 |
| ViTPose-H flipあり | 4 | 50.99 / 51.61 | 3,182 |
| ViTPose-H flipあり | 8 | 50.76 / 51.00 | 3,376 |
| ViTPose-H flipなし | 1 | 35.45 / 37.36 | 3,044 |
| ViTPose-H flipなし | 4 | 26.43 / 26.70 | 3,090 |
| ViTPose-H flipなし | 8 | 25.97 / 26.17 | 3,200 |
<!-- /table -->

## Sapiens2 の対象外判断と試行

<!-- table: pose_excluded -->
| モデル | 条件 | 比較から外した条件の記録 |
| --- | --- | --- |
| Sapiens2-1B | PT32 | 精度計測を途中で終了・採点結果なし |
| Sapiens2-1B | PT16 | 精度計測を取り消し |
| Sapiens2-1B | TRT16 | ReduceMean の軸入力で変換停止・精度計測は取り消し |
| Sapiens2-5B | PT32 | 容量超過の重みロードのみ・forward未計測 |
| Sapiens2-5B | PT16 | 精度計測を取り消し |
| Sapiens2-5B | TRT16 | ReduceMean の軸入力で変換停止・精度計測は取り消し |
<!-- /table -->

- **1B PT32** の精度計測は約8時間で約34%まで進み、途中で終了しました。処理は約3.2秒/人、全26,276人物では約23時間の見込みでした。全コホート完了時に予測を保存するため、採点に使える途中結果はありません。
- **5B PT32** の重みデータは20,480,794,652 bytes、CUDA 報告のデバイス容量は17,074,749,440 bytesでした。ロード時の PyTorch allocated peak は20,540,379,648 bytesです。CUDA へのロードは完了し、親は WSL のホストメモリへの退避と記録しました。この試行の記録はロード完了です。常駐 VRAM と forward の速度・精度は未計測です。
- 両サイズの ONNX は構造検査を通りました。TensorRT の初回 build は、RMSNorm の `ReduceMean` に渡す軸入力が TensorRT の要求する定数 initializer になっていないため停止しました。使用できる engine とその出力差は得られていません。
- ユーザーは GPU 時間を理由に両サイズの全条件を対象から外しました。本番採用を検討する場合は、姿勢推定への biometric processing 条項の適用、派生物を再配布する際のライセンス同梱、発表時の利用明記が確認事項です。

[ユーザー判断](https://github.com/Motoki0705/tennis-lab/issues/2492)・[Sapiens2 のロード・変換・取り消し](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/sapiens2.md#conversion-and-accuracy-evidence)

## 難条件と欠測

小人物は高さ80 px未満の13,330人物行です。高速手首は、配置済み SMPL の左右のうち大きい手首速度が上位10%の2,609人物行で、閾値は3.749 m/sでした。遮蔽疑いは370人物行のうち、70行・989関節が OKS の採点対象に残りました。次の表は保存済み PT32 の左手首位置の疑似GTに対する誤差 P95（px）です。 [難条件の定義](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/README.md#difficulty-and-temporal-diagnostics)・[関節別の全714行](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/difficulty_pt32.csv)

<!-- table: pose_difficulty -->
| 左手首の群 | 採点関節数 | ViTPose-H flipあり | ViTPose-H flipなし | RTMPose-M | RTMPose-X | PMPose-L | PMPose-H |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 全体 | 25,749 | 16.44 | 16.57 | 19.52 | 18.32 | 16.92 | 16.00 |
| 小人物 | 12,851 | 13.54 | 13.83 | 15.81 | 14.31 | 13.56 | 12.29 |
| 高速手首 | 2,536 | 28.32 | 28.92 | 30.76 | 30.16 | 28.56 | 28.00 |
| BBox 重なり | 1,753 | 22.73 | 22.92 | 21.97 | 22.92 | 23.40 | 19.99 |
| 画面端 | 271 | 31.77 | 32.50 | 32.64 | 34.73 | 33.56 | 32.58 |
| 選手間の遮蔽疑い | 65 | 43.83 | 43.79 | 38.65 | 37.09 | 41.45 | 37.03 |
| 参照関節の欠け | 469 | 36.53 | 36.67 | 32.64 | 33.75 | 30.87 | 30.38 |
<!-- /table -->

- BBox 重なりは同じ画像で疑似 BBox の IoU が0.10を超える群、画面端は BBox が元画像の端から10 px以内に来る群です。参照関節の欠けは有効17点未満の群です。遮蔽と参照関節の欠けを含む群でも、集計対象は各人物の有効参照関節に限ります。
- 高速手首の PT32 左手首で、ViTPose-H flipありと PMPose-H は画素誤差 P95 が28.32 / 28.00 px、時間方向の残差 jitter P95 が33.75 / 29.04 pxでした。jitter は同じ視点・選手の等間隔3時刻で、元画素残差の二階差の大きさです。高速手首の群はスイングの代理指標で、動作種別は未判定です。
- 遮蔽疑い群の同じ2モデルの PT32 平均 OKS は0.41310 / 0.56607でした。上の表は左手首だけを抜き出しているので、この全有効関節の OKS と母数が異なります。
- RTMPose-X TRT16 の小人物 OKS は0.74393（現行0.74486）、高速手首は0.72147（現行0.74060）です。固定枠でも難条件で差の出方が変わり、全体平均だけからは読み取れません。
- 18条件の保存予測で、各96のクリップ・カメラ・選手系列のフレーム順と CPU float32 の `(F,17,3)` への変換を検証しました。RTMPose-M TRT16 で右手首1点の座標が NaN になり、現行パイプラインの有限値契約には欠測処理が必要です。

[難条件と出力契約の確認](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000091-run-meiji-topdown-pose-comparison.md)・[現行の姿勢入力の契約](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/components/person_features.py)

代表の6クリップ × 4視点を固定して各候補の同期重ね描きを生成しました。backend 間の大きい差と画面端の手首の外れ例も保存しています。可視化はローカルに保管しており、Wiki には載せていません。 [同期確認の手順](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/README.md#review-synchronized-overlays)

## 比較図と下流で試す候補

![Top-down pose の Pareto 図。batch 1 の wall 時間・NVML 使用量と batch 8 の固定枠 OKS、囲みが3指標の非支配点](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/pareto-batch1.png?raw=true)

図の縦軸は batch 8 の固定枠 OKS、左の横軸は batch 1 の wall P50、右は同じ batch の NVML 最大値です。速度 batch ごとに OKS を最大化し、wall P50 と NVML を最小化する3指標で Pareto を判定しました。各 batch の10条件のうち9条件が残り、PMPose-H PT16 は同モデルの TRT16 に対し優位な指標がありませんでした。図の全点で新規計時の出力差判定は「PT32未計測」です。保存済みの座標差は上の表で併せて確認できます。 [Pareto の計算と入力条件](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/README.md#speed-and-memory)

| 候補 | 測定から分かること | 採用前の確認 |
|---|---|---|
| **RTMPose-X TRT16** | 親の推奨。batch 1 で 9.01 / 12.11 ms/人、698 MiB。現行比 P50 28.7%・P95 10.1%・NVML 60.2%低下、B8 精度の平均 OKS は−0.95ポイント | 高速動作やクリップ別のばらつき、SimCC confidence の較正、実 BBox、追跡・3Dへの影響、重みと engine の本番利用・再配布条件が未確認 |
| **RTMPose-M TRT16** | batch 8 のスループット475.9人/秒。batch 1 の P50 は7.28 ms/人、P95 は14.22 ms/人で現行13.47より長い。平均 OKS は現行より2.60ポイント低い | 右手首の欠測への対応と、速さを優先できる条件の確認 |
| **PMPose-H TRT16** | 平均 OKS は0.78085、現行比＋0.31ポイント。batch 1 の P50 は41.25 ms/人で現行の3.26倍 | 精度差はクリップで方向が変わる。GPL-3.0 の組み込み・配布方法と expected OKS の運用を確認 |
| **PMPose-L TRT16** | 平均 OKS は0.77662、batch 1 の P50 は30.98 ms/人。GPU forward P50 は9.77 ms、前処理 P50 は16.06 ms | 前後処理を含む時間と品質を下流で確認 |

重み・engine の利用条件は推論速度や精度だけでは決まりません。2D座標と confidence が実検出の crop、追跡・選別、三角測量・身体配置へ与える影響は未確認です。 [結果ノードと採用前の検証](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000091-run-meiji-topdown-pose-comparison.md)・[RTMPose 利用条件](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/rtmpose.md)・[PMPose 利用条件](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/PMPose.md#license)

関連ページ。[検出器・ECPose の実 BBox 比較](Person-Detector-and-ECPose-Comparison)・[人物検出・2D姿勢・追跡の標準経路](Component-Person-Detection-and-Tracking)
