# 人物検出・統合モデル（ECPose）の比較

| 項目 | 内容 |
|---|---|
| **想定読者** | DINO の代替や、検出と2D姿勢を一度に行う経路を評価する開発者 |
| **検索キーワード** | DINO Swin-L, RF-DETR, EdgeCrafter, ECDet, ECPose, RT-DETRv4, Recall, FP32 attention, `recipe=ecpose` |
| **正本ファイル** | [全44条件の表](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/conditions.csv)、[検出・統合モデルの記録](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/README.md)、[ECPose の実装契約](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/ECPOSE.md) |

> ← [人物モデル比較の概要へ戻る](Person-Model-Comparison-Overview)・[Pillar I: 標準パイプライン全体仕様](Tennis-Scene-Pipeline-Overview)

基準日 2026-11-26

## 比較の対象

検出器単体の置換と、DINO＋ViTPose-H を全画面から検出・pose を推定する ECPose に置換する場合を調べました。両方とも、同じ6,844画像・26,276選手 BBox の疑似GTで採点しています。統合モデルの pose は検出できなかった選手も含めて集計します。 [比較方法](Person-Model-Comparison-Methods)・[実験記録 #2487](https://github.com/Motoki0705/tennis-lab/issues/2487)

| 系列 | 評価に使った重みと学習条件 | 公開元・利用条件の記録 | PT16 / TRT16 |
|---|---|---|---|
| DINO 4-scale Swin-L | `checkpoint0029_4scale_swin.pth`、COCO | IDEA Research。コード Apache-2.0。重み単体の条件は確認できていない | 両方を計測 |
| DINO＋ViTPose-H | 上記 DINO と `vitpose-h-multi-coco.pth`、flipあり | ViTPose 公式、GVHMR 配布の重み。重み・元学習データの条件はコードのライセンスと別途確認 | 両方を計測 |
| RF-DETR-L | `rf-detr-large-2026.pth`。Objects365 の事前学習、SAM2 疑似マスク、COCO 検出 | Roboflow。評価した L は Apache-2.0 | 両方を計測 |
| RF-DETR-2XL | `rf-detr-xxlarge.pth`、COCO 検出 | Roboflow PML 1.0。契約、オフラインの利用量報告、商用自前運用に関する条件を理由に除外 | 両方とも対象外。PT32 も除外 |
| ECDet-L/X COCO | `ecdet_l.pth` / `ecdet_x.pth`、COCO 検出 | EdgeCrafter 公式。固定コードの条件は非商用ベンチマーク。商用運用には別ライセンス | PT16 計測。TRT16 は変換不具合を調査 |
| ECDet-L/X O365 | `ecdet_l_o3652coco.pth` / `ecdet_x_o3652coco.pth`、Objects365 事前学習から COCO 検出へ適応 | EdgeCrafter 公式、同上 | PT16 計測。TRT16 は変換不具合を調査 |
| RT-DETRv4-L/X | `RTv4-L-hgnet.pth` / `RTv4-X-hgnet.pth`、COCO2017、DINOv3 ViT-B/16 から学習時に蒸留 | AIMIA-PKU 公式。コード Apache-2.0。重みの本番利用・再配布は未確認 | PT16 計測。TRT16 の候補は精度低下、FP32 attention 版は実行不能 |
| ECPose-L/X O365 | `ecpose_l_o3652coco.pth` / `ecpose_x_o3652coco.pth`、Objects365 検出から COCO 関節へ転移 | EdgeCrafter 公式、同上 | PT16 計測。TRT16 は変換不具合、ECDet 用の修正は適用不可 |

EdgeCrafter の配布ホストには別の Apache-2.0 表記があります。この評価では固定した上流コードの非商用条件を適用しています。配布物ごとの条件は個別に確認する必要があります。DETRPose・RTMO は公表された COCO 指標を見て対象外にし、この実験では ECPose L/X O365 を測りました。 [利用条件と配布元](https://github.com/Motoki0705/tennis-lab/blob/main/LICENSES.md)・[RF-DETR](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/rfdetr.md)・[EdgeCrafter](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/EDGECRAFTER.md)・[RT-DETRv4](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/rtdetrv4.md)・[統合モデルを絞った理由](https://github.com/Motoki0705/tennis-lab/issues/2487)

### 入力と出力

| 経路 | モデルに渡す画像と選手候補の扱い |
|---|---|
| DINO | 750 × 1,333、person score ≥ 0.30、重複 BBox の統合を無効化 |
| DINO＋ViTPose-H | DINO が残した全人物を枠の長辺の1.2倍の正方形 crop にし、256 × 192、最大8人ずつ flipありで推論 |
| RF-DETR-L | 704 × 704 に直接リサイズし、公式 top-300 の person score ≥ 0.25 |
| ECDet・RT-DETRv4 | 640 × 640。公式 top-300 から person を取り出して元画像へ戻す。採点は指定の範囲の score を保持 |
| ECPose | 640 × 640。公式 top-60 の同じ query から人物 score と COCO17 を取り出す。画像内関節の外接枠を各辺10%広げ、クリップした BBox を検出として採点 |

ECPose の BBox には、元画像内の有限な関節が2点以上あり正の幅・高さが必要です。人物 score はモデルの値を保存し、関節ごとの第3成分には座標の有効性を入れます。モデル間の速度は記録された入力解像度・前後処理を含む測定です。 [対照経路の設定](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/README.md)・[ECPose の画像と出力](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/EDGECRAFTER.md#image-and-output-contracts)

## 精度・速度・VRAM の全44条件

- **R50 / R75** は IoU 0.50 / 0.75 の選手 Recall。単位は % です。主列は各モデルが保存した候補を使い、スコア下限0.50の R50 は共通の下限で採点した補助列です。小人物は疑似 BBox 高さ80 px未満です。
- **wall** は画像 batch 1 の P50 / P95（ms/画像）、VRAM はロード直前を基準とした NVML サンプル最大増分（MiB）です。精度は画像 batch 1 の全コホート、速度は96画像の固定順で、主要計時は PyTorch 4・OpenCV 1スレッドです。
- **PT32 出力差**の成立・不成立は、保存済み比較の共通基準による判定です。同期境界をそろえた新規計時は「PT32未計測」です。ダッシュはこの比較条件で値が未取得または対象外です。

[全条件 CSV](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/conditions.csv)・[計測と出力差の意味](Person-Model-Comparison-Methods)

### DINO と RF-DETR

<!-- table: det_baseline_rf -->
| モデル | 条件 | R50 | R75 | R50 スコア ≥ 0.50 | 小人物 R50 | wall P50 / P95 | NVML 増分 | PT32 出力差 | 計測状態 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DINO Swin-L | PT32 | — | — | — | — | — | — | — | 精度対象外・旧計時のみ |
| DINO Swin-L | PT16 | 96.69% | 46.99% | 95.62% | 95.17% | 165.69 / 170.71 | 2,406 | 成立 | 同一条件で計時 |
| DINO Swin-L | TRT16 | 96.67% | 47.07% | 95.59% | 95.19% | 94.79 / 101.53 | 984 | 不成立 | 同一条件で計時 |
| RF-DETR-L | PT32 | 96.81% | 42.06% | 95.94% | 95.27% | — | — | — | 速度対象外 |
| RF-DETR-L | PT16 | 96.82% | 42.03% | 95.94% | 95.29% | 39.77 / 48.48 | 368 | 成立 | 同一条件で計時 |
| RF-DETR-L | TRT16 | 96.81% | 42.09% | 95.92% | 95.31% | 26.43 / 33.46 | 142 | 不成立 | 同一条件で計時 |
| RF-DETR-2XL | PT32 | — | — | — | — | — | — | — | 対象外・PML 1.0 |
| RF-DETR-2XL | PT16 | — | — | — | — | — | — | — | 対象外・PML 1.0 |
| RF-DETR-2XL | TRT16 | — | — | — | — | — | — | — | 対象外・PML 1.0 |
<!-- /table -->

DINO PT32 の既存 P50 は 289.97 ms/画像、検出＋pose の PT32 は 590.33 ms/画像でした。両方とも同期境界の修正前の暫定値です。RF-DETR-L の PT32 は保存済みの精度を掲載しています。 [旧ハーネスの速度記録](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-person-model-speed-baseline/cases.csv)・[RF-DETR-L の精度ノード](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/player_detection/000009-run-meiji-rfdetr-large-accuracy.md)

### ECDet COCO / O365

<!-- table: det_ecdet -->
| モデル | 条件 | R50 | R75 | R50 スコア ≥ 0.50 | 小人物 R50 | wall P50 / P95 | NVML 増分 | PT32 出力差 | 計測状態 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ECDet-L COCO | PT32 | 97.61% | 41.60% | 94.95% | 96.37% | — | — | — | 速度対象外 |
| ECDet-L COCO | PT16 | 97.61% | 41.60% | 94.97% | 96.37% | 53.61 / 62.97 | 324 | 成立 | 同一条件で計時 |
| ECDet-L COCO | TRT16 | 64.88% | 17.85% | 32.25% | 86.95% | — | — | PT32未計測 | 旧CPU設定のみ・変換不具合 |
| ECDet-L COCO | TRT16・FP32 attention | 83.05% | 33.47% | 62.97% | 95.04% | 45.78 / 97.98 | 172 | PT32未計測 | 同一条件で計時・変換不具合 |
| ECDet-X COCO | PT32 | 97.58% | 39.83% | 95.00% | 96.42% | — | — | — | 速度対象外 |
| ECDet-X COCO | PT16 | 97.58% | 39.79% | 95.00% | 96.41% | 52.45 / 59.56 | 432 | 成立 | 同一条件で計時 |
| ECDet-X COCO | TRT16 | 70.29% | 21.22% | 35.89% | 86.33% | — | — | PT32未計測 | 旧CPU設定のみ・変換不具合 |
| ECDet-X COCO | TRT16・FP32 attention | 78.25% | 27.16% | 40.83% | 87.78% | 32.97 / 36.94 | 210 | PT32未計測 | 同一条件で計時・変換不具合 |
| ECDet-L O365 | PT32 | 98.19% | 44.87% | 95.79% | 97.37% | — | — | — | 速度対象外 |
| ECDet-L O365 | PT16 | 98.19% | 44.88% | 95.79% | 97.38% | 52.91 / 63.14 | 324 | 不成立 | 同一条件で計時 |
| ECDet-L O365 | TRT16 | 63.02% | 21.53% | 34.23% | 77.64% | — | — | PT32未計測 | 旧CPU設定のみ・変換不具合 |
| ECDet-L O365 | TRT16・FP32 attention | 81.04% | 32.56% | 59.52% | 94.25% | 31.48 / 34.10 | 172 | PT32未計測 | 同一条件で計時・変換不具合 |
| ECDet-X O365 | PT32 | 97.97% | 46.63% | 96.05% | 97.07% | — | — | — | 速度対象外 |
| ECDet-X O365 | PT16 | 97.97% | 46.62% | 96.04% | 97.06% | 50.75 / 55.68 | 432 | 不成立 | 同一条件で計時 |
| ECDet-X O365 | TRT16 | 65.88% | 23.87% | 36.84% | 89.17% | — | — | PT32未計測 | 旧CPU設定のみ・変換不具合 |
| ECDet-X O365 | TRT16・FP32 attention | 45.46% | 16.01% | 27.55% | 67.30% | 32.11 / 34.74 | 210 | PT32未計測 | 同一条件で計時・変換不具合 |
<!-- /table -->

FP32 attention 版の4条件は同じホスト設定で計時しました。変換不具合を示す診断条件なので Pareto の候補としては扱いません。元の TRT16 の速度と VRAM は PyTorch 2スレッド時の記録にあります。 [FP32 attention の精度・速度](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/edgecrafter-trt16-fp32attn-results.json)・[旧設定の計時](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/edgecrafter-speed.json)

### RT-DETRv4

<!-- table: det_rtdetr -->
| モデル | 条件 | R50 | R75 | R50 スコア ≥ 0.50 | 小人物 R50 | wall P50 / P95 | NVML 増分 | PT32 出力差 | 計測状態 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RT-DETRv4-L | PT32 | — | — | — | — | — | — | — | 対象外・PT32 方針 |
| RT-DETRv4-L | PT16 | 98.12% | 45.57% | 95.31% | 97.31% | 53.67 / 60.03 | 338 | PT32未計測 | 同一条件で計時 |
| RT-DETRv4-L | TRT16 | 0.00% | 0.00% | 0.00% | 0.00% | — | — | PT32未計測 | 旧CPU設定のみ・変換不具合 |
| RT-DETRv4-L | TRT16・FP32 attention | — | — | — | — | — | — | — | 実行不能・生出力 NaN |
| RT-DETRv4-X | PT32 | — | — | — | — | — | — | — | 対象外・PT32 方針 |
| RT-DETRv4-X | PT16 | 97.97% | 44.66% | 95.47% | 97.05% | 58.16 / 73.34 | 570 | PT32未計測 | 同一条件で計時 |
| RT-DETRv4-X | TRT16 | 0.03% | 0.00% | 0.00% | 0.00% | — | — | PT32未計測 | 旧CPU設定のみ・変換不具合 |
| RT-DETRv4-X | TRT16・FP32 attention | — | — | — | — | — | — | — | 実行不能・生出力 NaN |
<!-- /table -->

元の TRT16 では推論と採点を完了し、R50 が Lで0.00%、Xで0.03%でした。FP32 attention 版では検証画像の後処理前出力がすべて NaN となり、全コホートの採点と同条件の計時を実施できませんでした。 [RT-DETRv4 の計時・診断](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/rtdetrv4.md)

### 検出＋pose の合計と ECPose

<!-- table: det_joint -->
| モデル | 条件 | R50 | R75 | R50 スコア ≥ 0.50 | 小人物 R50 | 欠測込み OKS | PCK 0.10 | 関節 coverage | wall P50 / P95 | NVML 増分 | PT32 出力差 | 計測状態 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DINO＋ViTPose-H | PT32 | — | — | — | — | — | — | — | — | — | — | 精度対象外・旧計時のみ |
| DINO＋ViTPose-H | PT16 | 96.69% | 46.99% | 95.62% | 95.17% | 0.76313 | 77.99% | 98.24% | 266.30 / 359.32 | 6,484 | 不成立 | 同一条件で計時 |
| DINO＋ViTPose-H | TRT16 | 96.67% | 47.07% | 95.59% | 95.19% | 0.76312 | 77.95% | 98.24% | 148.58 / 194.14 | 2,292 | 不成立 | 同一条件で計時 |
| ECPose-L O365 | PT32 | — | — | — | — | — | — | — | — | — | — | 対象外・PT32 方針 |
| ECPose-L O365 | PT16 | 52.19% | 40.31% | 23.09% | 10.99% | 0.29081 | 25.81% | 52.89% | 56.89 / 66.94 | 362 | PT32未計測 | 同一条件で計時 |
| ECPose-L O365 | TRT16 | 50.32% | 37.52% | 18.30% | 9.89% | 0.27511 | 24.19% | 50.98% | — | — | PT32未計測 | 旧CPU設定のみ・変換不具合 |
| ECPose-L O365 | TRT16・FP32 attention | — | — | — | — | — | — | — | — | — | — | 適用不可・attention 構造が異なる |
| ECPose-X O365 | PT32 | — | — | — | — | — | — | — | — | — | — | 対象外・PT32 方針 |
| ECPose-X O365 | PT16 | 40.09% | 33.44% | 22.69% | 1.43% | 0.25880 | 24.42% | 40.68% | 56.06 / 65.74 | 472 | PT32未計測 | 同一条件で計時 |
| ECPose-X O365 | TRT16 | 9.99% | 5.09% | 0.64% | 0.05% | 0.05337 | 4.51% | 9.95% | — | — | PT32未計測 | 旧CPU設定のみ・変換不具合 |
| ECPose-X O365 | TRT16・FP32 attention | — | — | — | — | — | — | — | — | — | — | 適用不可・attention 構造が異なる |
<!-- /table -->

OKS、PCK 0.10、関節 coverage は、検出できなかった選手を含む集計です。ECPose-L PT16 の対応済みだけの平均 OKS は0.55002、欠測込みは0.29081です。検出時に選手を取りこぼすと、同じ枠内の関節精度が出ても経路全体の品質は下がります。 [EdgeCrafter の欠測込み・対応済み集計](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/edgecrafter-accuracy.json)・[現行 TRT16 の採点](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/baseline-trt16.json)

### 画像 batch 2 の補助計時

各候補の速度を同じスレッド数で測れた18条件です。batch 2 の精度は未計測です。RF-DETR-L TRT16 は batch 2 で P50 が下がり、P95 は33.46 → 52.00 ms/画像になりました。画像/秒もメモリと遅延の分布と合わせて読みます。 [RF-DETR-L 速度ノード](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/player_detection/000010-run-meiji-rfdetr-large-speed.md)

<!-- table: det_batch2 -->
| モデル | 条件 | wall P50 / P95 (ms/画像) | 画像/秒 | NVML 増分 (MiB) |
| --- | --- | --- | --- | --- |
| DINO Swin-L | PT16 | 162.36 / 167.80 | 6.13 | 3,290 |
| DINO Swin-L | TRT16 | 85.91 / 94.22 | 11.56 | 996 |
| DINO＋ViTPose-H | PT16 | 270.61 / 352.13 | 3.52 | 7,618 |
| DINO＋ViTPose-H | TRT16 | 145.65 / 182.93 | 6.62 | 2,284 |
| RF-DETR-L | PT16 | 27.40 / 41.15 | 33.66 | 442 |
| RF-DETR-L | TRT16 | 24.14 / 52.00 | 35.64 | 158 |
| ECDet-L COCO | PT16 | 39.23 / 42.59 | 25.18 | 372 |
| ECDet-L COCO | TRT16・FP32 attention | 30.19 / 43.97 | 30.20 | 172 |
| ECDet-X COCO | PT16 | 39.89 / 43.47 | 24.70 | 532 |
| ECDet-X COCO | TRT16・FP32 attention | 29.84 / 33.11 | 32.99 | 210 |
| ECDet-L O365 | PT16 | 39.19 / 42.22 | 25.28 | 372 |
| ECDet-L O365 | TRT16・FP32 attention | 29.34 / 35.74 | 32.86 | 172 |
| ECDet-X O365 | PT16 | 41.19 / 46.33 | 23.87 | 532 |
| ECDet-X O365 | TRT16・FP32 attention | 30.07 / 31.77 | 33.01 | 210 |
| RT-DETRv4-L | PT16 | 38.55 / 42.08 | 25.67 | 468 |
| RT-DETRv4-X | PT16 | 44.80 / 62.33 | 21.15 | 696 |
| ECPose-L O365 | PT16 | 41.86 / 45.13 | 23.69 | 458 |
| ECPose-X O365 | PT16 | 42.86 / 50.79 | 22.76 | 592 |
<!-- /table -->

[RF-DETR-L・DINO](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-rfdetr-large-speed/comparison.csv)・[検出＋pose の合計](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/joint-speed/cases.csv)・[EdgeCrafter PT16](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/edgecrafter-pt16-speed-matched.json)・[ECDet FP32 attention](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/edgecrafter-trt16-fp32attn-results.json)・[RT-DETRv4](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/rtdetrv4-results.json)

### 保存済み PT32 との差

<!-- table: det_parity -->
| モデル | 条件 | 保存時の母集団 | IoU P05 | score差 P95 | 欠落率 | 過剰率 | 関節差 P95 (px) | 関節差 最大 (px) | 関節スコア差 P95 | 当時の判定 | 共通基準 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DINO Swin-L | PT16 | 96画像・score ≥ 0.30 | 0.9954 | 0.0064 | 0.0029 | 0.0029 | — | — | — | 当時は通過 | 成立 |
| DINO Swin-L | TRT16 | 96画像・score ≥ 0.30 | 0.9298 | 0.0133 | 0.0072 | 0.0015 | — | — | — | 当時は不成立 | 不成立 |
| DINO＋ViTPose-H | PT16 | 96画像・score ≥ 0.30 | 0.9954 | 0.0064 | 0.0029 | 0.0029 | 0.1246 | 30.6377 | 0.0095 | 当時は不成立 | 不成立 |
| DINO＋ViTPose-H | TRT16 | 96画像・score ≥ 0.30 | 0.9298 | 0.0133 | 0.0072 | 0.0015 | 0.6473 | 57.8738 | 0.0455 | 当時は不成立 | 不成立 |
| RF-DETR-L | PT16 | 6,844画像・score ≥ 0.25 | 0.9963 | 0.0020 | 0.0017 | 0.0015 | — | — | — | 当時は通過 | 成立 |
| RF-DETR-L | TRT16 | 6,844画像・score ≥ 0.25 | 0.9620 | 0.0050 | 0.0036 | 0.0038 | — | — | — | 当時は通過 | 不成立 |
| ECDet-L COCO | PT16 | 6,844画像・保存済み全score | 0.9911 | 0.0012 | 0.0045 | 0.0054 | — | — | — | 当時は通過 | 成立 |
| ECDet-X COCO | PT16 | 6,844画像・保存済み全score | 0.9897 | 0.0010 | 0.0061 | 0.0055 | — | — | — | 当時は通過 | 成立 |
| ECDet-L O365 | PT16 | 6,844画像・保存済み全score | 0.9874 | 0.0027 | 0.0139 | 0.0114 | — | — | — | 当時は通過 | 不成立 |
| ECDet-X O365 | PT16 | 6,844画像・保存済み全score | 0.9767 | 0.0056 | 0.0213 | 0.0271 | — | — | — | 当時は通過 | 不成立 |
<!-- /table -->

DINO と DINO＋ViTPose-H は初回速度入力の96画像、RF-DETR-L と ECDet は評価コホートの6,844画像です。RF-DETR-L TRT16 は保存済み精度と今回の batch 1 計時で同じ plan を確認済みです。旧基準では通過しましたが、共通基準の IoU P05 0.98 に届きません。ECDet O365 の判定も保存した生出力を使った判定範囲を確認できます。 [保存済みの出力差の正本](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/conditions.csv)・[EdgeCrafter の照合](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/edgecrafter-shared-parity.json)・[RF-DETR-L の旧判定](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-rfdetr-large-accuracy/results.json)

## 比較図と結果の読み方

![検出。横軸は画像あたり wall P50、縦軸は選手 Recall（IoU 0.50）。右に同条件の計時がない精度、下に保存済み PT32 差](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/pareto-detection.png?raw=true)

青線は、遅延を短くしながら Recall（IoU 0.50）を高くできる実測点を結んでいます。RF-DETR-L PT16/TRT16 と ECDet-L/X O365 PT16 がこの線に残りました。×は原因未特定の TensorRT 変換不具合です。同じ設定の速度がある × は左の比較面、旧設定の速度しかない条件と実行不能は右枠に出ています。保存済み PT32 差は図の下に記載されています。 [図と判定の記録](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/README.md#accuracy-and-speed-comparison)

RF-DETR-L TRT16 の batch 1 は前処理等込みの wall P50 26.43 ms/画像に対し、forward の GPU P50 は約4.4 ms/画像です。モデル外の処理も経路速度に効きます。固定した疑似 BBox での R75 は現行より低く、さらに RF-DETR-L PT32 の余白感度では各辺5% / 10% / 15%で R75 が13.94 / 42.06 / 56.87%と変化しました。BBox 規約をそろえた順位として解釈し、実際の crop への影響は下流で確認が必要です。 [速度の段別記録](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/player_detection/000010-run-meiji-rfdetr-large-speed.md)・[疑似 BBox 余白の感度](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/player_detection/000009-run-meiji-rfdetr-large-accuracy.md)

![検出＋pose。横軸は画像あたり wall P50、縦軸は検出欠測込み平均 OKS。右に実行状態、下に保存済み PT32 差](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/pareto-detection_and_pose.png?raw=true)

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
flowchart LR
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

パイプラインの起動時に `recipe=ecpose` を指定し、`ecpose` 設定に固定 EdgeCrafter checkout、公式重み、L/X、backend、batch、confidence、box margin を渡します。下の構成は L・PT16 の例です。人物観測を有効にし、重複 BBox の統合を無効にします。 `pt32` は CPU / CUDA、`pt16` は CUDA autocast、`trt16` は CUDA と明示した同一 release の engine が必要です。 [設定とコマンド例](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/ECPOSE.md)

```text
recipe=ecpose
+ecpose={repository:EdgeCrafter,checkpoint:ecpose/ecpose_l_o3652coco.pth,model:ecpose-l-o365,backend:pt16,batch_size:1,confidence:0.30,box_margin:0.10}
```

- 公式ヘッドは関節別 confidence を出しません。v2 出力は `xyxy` と人物 score、同じ文脈の元画像座標 COCO17 です。関節の第3成分は座標あり1・欠測0で、欠測は `[0,0,0]` とします。設定された閾値を超える人物だけを残し、最後の端数 batch と空の検出結果を扱います。 [成分・出力の実装](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/components/ecpose.py)
- 選んだ recipe の保存先は `recipes/ecpose` です。計画時とデータセット公開・完了マーカー再利用時に、同じカメラの BBox と COCO17 が同一の ECPose 成果由来で、宣言した backend・重み・前処理・decode 設定に一致することを照合します。標準経路の保存済みキャッシュと互換性を回帰確認しました。 [成果の照合コード](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/ecpose_artifacts.py)・[公開の実装](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/dataset_publication.py)
- #2499 のレビューで、ロードごとに独立した YAML 作業辞書を使うよう修正しました。L→X→L、X→L→X の両順で公式重みの厳密ロードを確認しています。同じレビューで公開時の出自照合と RF-DETR-L TRT16 の保存済み PT32 差の表示を修正しました。 [#2499 のレビューと実行証拠](https://github.com/Motoki0705/tennis-lab/pull/2499)

関連ページ。[人物検出・2D姿勢・追跡の標準経路](Component-Person-Detection-and-Tracking)・[Top-down 2D pose の比較](Top-Down-Pose-Model-Comparison)
