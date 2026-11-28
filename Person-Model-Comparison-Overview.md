# 人物モデル比較（#2492）概要・結論

標準経路の既定モデルと `recipe=standard` を維持しています。次に下流で試す候補として、比較をまとめた #2492 は RF-DETR-L TRT16 と RTMPose-X TRT16 の組み合わせを推奨しています。ECPose は選手の取りこぼしを理由に #2492 の推奨候補から外れ、FastHMR への置き換えは速度を理由にユーザーが見送りました。

## 比較結果と採否

図表の「現行」は、運用中のモデルを同じ実験で測った対照条件を指します。精度と速度で母集団や batch が異なる場合は、各詳細ページに計測単位を記載しています。既定のモデルと `recipe=standard` を維持しています。 [比較方法](Person-Model-Comparison-Methods)・[検出と統合モデル](Person-Detector-and-ECPose-Comparison)・[Top-down pose](Top-Down-Pose-Model-Comparison)・[人体メッシュ](Body-Recovery-FastHMR-vs-GVHMR)・[実行構成](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/README.md)

> [!NOTE]
> 精度の数値は、現行の人物観測を使って配置した SMPL から作った疑似GTへの一致度です。人手の独立正解に対する精度は未測定です。 [疑似GTの作り方と限界](Person-Model-Comparison-Methods)

<!-- wiki-assets:begin person-model-comparison-overview/overview-detection -->

### 代表条件 · 人物検出

![代表条件 · 人物検出。画像 B1。6クリップ・6,844 画像・26,276 人物枠の部分疑似GT（SMPL）。速度は固定 96 画像。 数値と状態は直下のテキスト表を参照。](assets/person-model-comparison-overview/overview-detection.svg)

[SVG 原寸](assets/person-model-comparison-overview/overview-detection.svg) · [互換 PNG](assets/person-model-comparison-overview/overview-detection.png)

画像 B1。6クリップ・6,844 画像・26,276 人物枠の部分疑似GT（SMPL）。速度は固定 96 画像。

<details>
<summary>代表条件 · 人物検出のテキスト表</summary>

| 経路 / Backend | 同期 P50 (ms/画像) | Recall IoU .50 (%) | NVML Δ (MiB) |
| --- | ---: | ---: | ---: |
| DINO Swin-L / TRT16 | 94.79 | 96.67 | 984 |
| RF-DETR-L / TRT16 | 26.43 | 96.81 | 142 |

</details>

<!-- wiki-assets:end person-model-comparison-overview/overview-detection -->

RF-DETR-L TRT16 の Recall（IoU 0.75）は、現行の 47.07% に対して 42.09% でした。保存済み PT32 との差は、両条件とも共通基準で不成立でした。

<!-- wiki-assets:begin person-model-comparison-overview/overview-joint -->

### 代表条件 · 検出＋pose

![代表条件 · 検出＋pose。画像 B1。6クリップ・6,844 画像・26,276 人物枠の SMPL 由来疑似GT、欠測込み OKS。速度は固定 96 画像。 数値と状態は直下のテキスト表を参照。](assets/person-model-comparison-overview/overview-joint.svg)

[SVG 原寸](assets/person-model-comparison-overview/overview-joint.svg) · [互換 PNG](assets/person-model-comparison-overview/overview-joint.png)

画像 B1。6クリップ・6,844 画像・26,276 人物枠の SMPL 由来疑似GT、欠測込み OKS。速度は固定 96 画像。

<details>
<summary>代表条件 · 検出＋poseのテキスト表</summary>

| 経路 / Backend | 同期 P50 (ms/画像) | 平均 OKS |
| --- | ---: | ---: |
| DINO + ViTPose-H / TRT16 | 148.58 | 0.76312 |
| ECPose-L O365 / PT16 | 56.89 | 0.29081 |

</details>

<!-- wiki-assets:end person-model-comparison-overview/overview-joint -->

PT32 出力差は、現行が共通基準で不成立、ECPose は未計測です。

<!-- wiki-assets:begin person-model-comparison-overview/overview-top-down -->

### 代表条件 · 固定 BBox の pose

![代表条件 · 固定 BBox の pose。速度 B1 は先頭 300 crop、B8 は固定 384 crop。同じ候補の精度は B8・SMPL 由来疑似GT。 数値と状態は直下のテキスト表を参照。](assets/person-model-comparison-overview/overview-top-down.svg)

[SVG 原寸](assets/person-model-comparison-overview/overview-top-down.svg) · [互換 PNG](assets/person-model-comparison-overview/overview-top-down.png)

速度 B1 は先頭 300 crop、B8 は固定 384 crop。同じ候補の精度は B8・SMPL 由来疑似GT。

<details>
<summary>代表条件 · 固定 BBox の poseのテキスト表</summary>

| 経路 / Backend | B1 P50 (ms/人) | B8 P50 (ms/人) | 平均 OKS |
| --- | ---: | ---: | ---: |
| ViTPose-H（flip あり） / TRT16 | 12.64 | 8.16 | 0.77777 |
| RTMPose-X / TRT16 | 9.01 | 3.05 | 0.76826 |

</details>

<!-- wiki-assets:end person-model-comparison-overview/overview-top-down -->

新規計時は両条件とも PT32 未計測です。精度用の保存済み PT32 との差（P95 / 最大）は、ViTPose-H が 0.0239 / 90.80 px、RTMPose-X が 0.2915 / 93.56 px でした。

<!-- wiki-assets:begin person-model-comparison-overview/overview-body -->

### 代表条件 · 身体復元

![代表条件 · 身体復元。系列 B1。固定 24 系列（各 16 フレーム）・RTX 5060 Ti・同期 wall。NVML はデバイス全体。 FastHMR は CPU 2・特徴 B4、現行は CPU 4・特徴 B16。計時経路が異なるため参考比較。 身体復元は定性評価のみ。目視評価は未実施。 数値と状態は直下のテキスト表を参照。](assets/person-model-comparison-overview/overview-body.svg)

[SVG 原寸](assets/person-model-comparison-overview/overview-body.svg) · [互換 PNG](assets/person-model-comparison-overview/overview-body.png)

系列 B1。固定 24 系列（各 16 フレーム）・RTX 5060 Ti・同期 wall。NVML はデバイス全体。 FastHMR は CPU 2・特徴 B4、現行は CPU 4・特徴 B16。計時経路が異なるため参考比較。 身体復元は定性評価のみ。目視評価は未実施。

<details>
<summary>代表条件 · 身体復元のテキスト表</summary>

| 経路 / Backend | 同期 P50 (ms/系列) | NVML (MiB) | 状態 |
| --- | ---: | ---: | --- |
| HMR2 + GVHMR PT16 | 492.28 | 4926.1 | PT32 差未判定 |
| HMR2 + GVHMR TRT16 | 408.72 | 1994.1 | PT32 差未判定 |
| FastHMR CameraHMR PT16 | 1090.92 | 4934.1 | 参考・経路差 |

</details>

<!-- wiki-assets:end person-model-comparison-overview/overview-body -->

独立した人体メッシュ精度は未測定です。FastHMR の保存済み 8 フレーム試行では関節差の P95 が 45.12 mm でした。

## 背景と対象

この比較は、人物検出・2D姿勢・身体復元を高速化しながら、選手の検出と関節の品質を保てる候補を探すために行いました。着手時には、DINO がパイプライン処理時間の50%以上を占めるという問題認識がありました。比率は構成と計時範囲で変わります。先行の `clip_000`（356フレーム × 4カメラ、人物対応まで）では、総時間1,201秒のうち DINO 378秒、ViTPose 514秒でした。この境界での DINO の比率は約31.5%（378 ÷ 1,201）です。 [問題設定 #2487](https://github.com/Motoki0705/tennis-lab/issues/2487)・[先行計測 #2238](https://github.com/Motoki0705/tennis-lab/issues/2238)・[単体最適化 #2278](https://github.com/Motoki0705/tennis-lab/issues/2278)

今回の比較は DINO 単体、検出＋2D姿勢、固定 BBox での2D姿勢、身体復元をそれぞれ計時しています。標準パイプラインの総時間に占める DINO の割合は、この計測では未確認です。

固定コホートは #1739 の再構成から選んだ `meiji_4cam` の代表6クリップです。全69クリップは選定母集団として使いました。3カメラ版、旧経路のラベル、追加学習、ボール再注釈は対象外です。 [親 Issue #2492](https://github.com/Motoki0705/tennis-lab/issues/2492)・[Meiji 4cam ベンチマーク](Meiji-4cam-Benchmarks)

```mermaid
flowchart TD
    Source["標準経路で再構成した<br/>meiji_4cam の<br/>代表6クリップ"]
    Eval["#2495 固定入力<br/>疑似GT・採点器"]
    Timer["#2496 固定計時入力<br/>共通ハーネス<br/>現行基準"]
    Det["#2487 人物検出と<br/>ECPose"]
    Pose["#2490 固定 BBox の<br/>Top-down 2D pose"]
    Body["#2491 GVHMR と<br/>FastHMR"]
    Report["#2492 段別の結果を<br/>統合して候補を選定"]
    Next["追跡・3D で確かめる<br/>候補は選択待ち"]
    Source --> Eval
    Source --> Timer
    Eval --> Det
    Eval --> Pose
    Eval -->|"固定入力のみ"| Body
    Timer --> Det
    Timer --> Pose
    Timer --> Body
    Det --> Report
    Pose --> Report
    Body --> Report
    Report --> Next
```

先に比較入力と計測方法を共通化し、その上で3つの段の検証を並行して進めました。検出・pose は疑似GTで採点し、FastHMR は入力と計時方法を共有しました。 [共通の評価条件](Person-Model-Comparison-Methods)

## ユーザーが決めた範囲と採否

### 2026-11-24

- **固定4カメラの代表6クリップを共用**。GVHMR の実推論時刻を評価軸に固定し、補間のみの時刻は対象外。 [要件合意](https://github.com/Motoki0705/tennis-lab/issues/2494#issuecomment-7128985700)
- **疑似GTの同期重ね描きを目視確認し、採点に使用**。検出と pose は共通の疑似GTを使用。 [#2492 の合意事項](https://github.com/Motoki0705/tennis-lab/issues/2492)
- **統合型は ECPose L/X O365 に絞り、ECPose と FastHMR を別経路として実装**。DETRPose・RTMO は比較対象外。明示指定した場合だけ別経路を使う。 [#2487 の範囲](https://github.com/Motoki0705/tennis-lab/issues/2487)・[#2492 の合意事項](https://github.com/Motoki0705/tennis-lab/issues/2492)
- **RF-DETR-2XL をライセンス条件で除外**。PML 1.0 の契約・利用報告などの条件があるため、RF-DETR は L だけを比較。 [RF-DETR の重みと利用条件](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/rfdetr.md#checkpoints-and-licenses)・[#2492 の合意事項](https://github.com/Motoki0705/tennis-lab/issues/2492)
- **Sapiens2 の固定版ライセンスに評価目的で同意。CameraHMR の登録制資産も評価に使用**。許諾の範囲を評価に限定して記録。本番採用は別判断。 [#2492 の合意事項](https://github.com/Motoki0705/tennis-lab/issues/2492)

### 2026-11-25

- **Sapiens2-5B、続いて1Bを GPU 時間の制約で除外**。両サイズ・全 backend の試行や停止理由を記録。 [#2492 の方針変更](https://github.com/Motoki0705/tennis-lab/issues/2492)・[Sapiens2 の実測状況](Top-Down-Pose-Model-Comparison)
- **出力差の共通基準を決め、検出・pose の測定点と判定を併記**。共通基準で不成立でも、有効な疑似GT採点と比較可能な計時の点は図に残す。身体の出力差が不成立の点は図の対象外。 [#2492 の方針変更](https://github.com/Motoki0705/tennis-lab/issues/2492)・[共通の基準](Person-Model-Comparison-Methods)
- **PT32 の新規精度・速度および参照推論を停止**。保存済みの値を保持し、新規条件は「PT32未計測」。PT32 重みから TRT16 用の ONNX を書き出す変換は可。 [#2492 の方針変更](https://github.com/Motoki0705/tennis-lab/issues/2492)
- **FastHMR PT16・TRT16 は速度だけを参考にする**。新規の品質採点と出力差判定は対象外。速度条件は表に記録。 [#2492 の方針変更](https://github.com/Motoki0705/tennis-lab/issues/2492)

### 2026-11-26

- **FastHMR の明示選択経路を先にマージ**。#2501、続いて #2499 を進め、既定の切替は別判断。 [マージ順の判断](https://github.com/Motoki0705/tennis-lab/issues/2492#issuecomment-7168562086)
- **優位な速度がなければ FastHMR への置き換えは見送り**。実測は現行より遅く、置き換えを見送った。同期比較動画の目視は未実施で、`recipe=fasthmr` は明示選択として利用可能。 [見送りの判断記録](https://github.com/Motoki0705/tennis-lab/issues/2494#issuecomment-7178978237)

## 採用前に確かめる候補

親の推奨は、**RF-DETR-L TRT16 と RTMPose-X TRT16 の組み合わせを下流で試すこと**です。RF-DETR-L は画像 batch 1 の計時で VRAM 増分も 984 → 142 MiB と低く、IoU 0.50 で現行と同程度の Recall でした。IoU 0.75 の Recall は約5.0ポイント低下し、保存済み PT32 との IoU P05 は共通基準に届きません。枠がずれると後段に渡す crop も変わります。 [親の推奨と次の判断](https://github.com/Motoki0705/tennis-lab/issues/2492#issuecomment-7174092502)・[検出の全条件](Person-Detector-and-ECPose-Comparison)

RTMPose-X は固定 BBox で平均 OKS が約0.95ポイント下がり、速度とメモリには余裕ができました。高速手首の群では全体平均に比べ差が大きく、confidence の較正も未確認です。入力枠のずれとモデル固有の2D関節誤差が追跡・三角測量・身体配置でどう重なるかは、実際の組み合わせで確かめる必要があります。 [Top-down pose の難条件と残件](Top-Down-Pose-Model-Comparison)

- **RT-DETRv4-L PT16**。親の精度優先候補。Recall（IoU 0.50）98.12%、53.67 ms/画像。重みの本番利用・再配布条件は未確認
- **ECDet-L/X O365 PT16**。52.91 / 50.75 ms/画像で Recall（IoU 0.50）が98%前後。保存済み出力は共通基準で不成立。利用条件は非商用評価に制約
- **RTMPose-M TRT16**。crop の処理件数優先の候補。OKS 低下が大きく、非有限の関節を1点観測
- **PMPose-H TRT16**。固定 BBox の平均 OKS が最も高い条件。batch 8 で約25.0 ms/人と、現行の8.16 ms/人より遅い
- **ViTPose-H flipなし TRT16**。小さい平均 OKS 低下で高速化した補助条件。精度と速度の plan が異なり、同一 plan と下流の確認が残る
- **ECPose L/X**。検出と pose を一度に得る速度には利点。小人物を含む選手の検出不足で、欠測込み OKS が大きく低下
- **EdgeCrafter・RT-DETRv4 の変換不具合がある TRT16 条件**。実測した精度は保持。共通設定で計時できた診断用の点も含め、候補の Pareto 判定から除外。変換差の原因は未特定
- **FastHMR CameraHMR / HMR 2.0**。CameraHMR PT16 の速度で優位がなく、TRT16 は書き出し停止。HMR 2.0 の公開経路では Mask-ToMe を再現できない

[検出の候補と制約](Person-Detector-and-ECPose-Comparison)・[2D姿勢の候補と制約](Top-Down-Pose-Model-Comparison)・[人体メッシュの採否](Body-Recovery-FastHMR-vs-GVHMR)

## 経路全体での見込みと未完了の確認

検出と pose は、人物特徴・追跡・選手選別を経由してカメラ間の対応・三角測量に入ります。取りこぼしや枠の位置は、同じ選手の観測が複数視点にそろう割合にも影響し得ます。身体復元は選ばれた視点と crop を使い、その後に三角測量した骨格へ身体を配置します。 [人物観測と追跡の仕様](Component-Person-Detection-and-Tracking)・[3D三角測量と身体配置の仕様](Component-3D-Reconstruction-and-Tooling)

- RF-DETR-L で全画面処理を、RTMPose-X で人物 crop を短縮できる見込みです。画像あたりの crop 数は検出結果で変わり、身体復元や他の段の計時単位も異なります。この組み合わせで経路を通した処理時間・FPS は未計測です。
- #2487 では、有望な検出器を標準経路につなぎ、その実 BBox を使った pose、追跡・選別・カメラ間対応と3Dの品質を確認する作業が残っています。下流で試す候補はユーザーの選択待ちです。
- 固定6クリップ外での一般化、独立した人手ラベルでの精度、未ラベル人物に対する precision / AP、身体復元の目視品質は未確認です。 [比較方法](Person-Model-Comparison-Methods)・[人体メッシュの結果](Body-Recovery-FastHMR-vs-GVHMR)
- ECPose と FastHMR は明示選択経路として実装済みです。標準の計画・キャッシュ・出力の回帰を確認しています。標準経路の採用モデルや既定 recipe の切替は別の承認事項です。 [ECPose 実装 #2499](https://github.com/Motoki0705/tennis-lab/pull/2499)・[FastHMR 実装 #2501](https://github.com/Motoki0705/tennis-lab/pull/2501)

## Issue・PR と詳細ページ

#2495 の評価基盤、#2496 の計時基準、#2490 の固定枠 pose 比較は完了しています。#2487 は候補を標準経路につなぐ下流確認が残っています。#2491 は速度による見送りを [#2593](https://github.com/Motoki0705/tennis-lab/pull/2593) で記録して完了しました。 [各子 Issue の状態](https://github.com/Motoki0705/tennis-lab/issues/2492)・[FastHMR の判断記録](https://github.com/Motoki0705/tennis-lab/issues/2494#issuecomment-7178978237)

- **比較全体**
  - [#2492](https://github.com/Motoki0705/tennis-lab/issues/2492)
  - [要件合意・判断記録 #2494](https://github.com/Motoki0705/tennis-lab/issues/2494)
- **固定コホート・疑似GT・採点器**
  - [#2495](https://github.com/Motoki0705/tennis-lab/issues/2495)
  - [#2498](https://github.com/Motoki0705/tennis-lab/pull/2498)
  - [比較方法](Person-Model-Comparison-Methods)
- **共通ハーネス・現行の速度基準**
  - [#2496](https://github.com/Motoki0705/tennis-lab/issues/2496)
  - [#2497 ハーネスと計時](https://github.com/Motoki0705/tennis-lab/pull/2497)、[#2580 実行記録の保全](https://github.com/Motoki0705/tennis-lab/pull/2580)
  - [比較方法](Person-Model-Comparison-Methods)
- **人物検出と ECPose**
  - [#2487](https://github.com/Motoki0705/tennis-lab/issues/2487)
  - [#2499 比較記録と明示選択経路](https://github.com/Motoki0705/tennis-lab/pull/2499)
  - [人物検出・統合モデル](Person-Detector-and-ECPose-Comparison)
- **固定 BBox の2D姿勢**
  - [#2490](https://github.com/Motoki0705/tennis-lab/issues/2490)
  - [#2500 比較記録](https://github.com/Motoki0705/tennis-lab/pull/2500)
  - [Top-down 2D pose](Top-Down-Pose-Model-Comparison)
- **人体メッシュ**
  - [#2491](https://github.com/Motoki0705/tennis-lab/issues/2491)
  - [#2501 明示選択経路](https://github.com/Motoki0705/tennis-lab/pull/2501)、[#2573 テスト境界の修正](https://github.com/Motoki0705/tennis-lab/pull/2573)、[#2534 実重み・速度・比較用成果の記録](https://github.com/Motoki0705/tennis-lab/pull/2534)、[#2593 見送りの記録PR](https://github.com/Motoki0705/tennis-lab/pull/2593)
  - [FastHMR と GVHMR](Body-Recovery-FastHMR-vs-GVHMR)

比較と並行して、knowledge の論文フィルタのテストを実データに追従させました。 [#2541 テスト修正](https://github.com/Motoki0705/tennis-lab/pull/2541)

## 出典・関連ページ

本文の比較・判断記録の参照時点は 2026-11-26 です。

- [検出・統合モデルの全条件](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/conditions.csv)
- [Top-down pose の比較](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/comparison.csv)
- [FastHMR の速度記録](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000095-run-fasthmr-camerahmr-pt16-speed.md)
- [Pillar I: 標準パイプライン全体仕様](Tennis-Scene-Pipeline-Overview)
- [標準パイプラインの変遷・推論最適化](Tennis-Scene-History-and-Optimizations)
- [Meiji 4cam ベンチマーク](Meiji-4cam-Benchmarks)

### 図表の正本

- [`run-fasthmr-camerahmr-pt16-speed/speed-summary.json`](https://github.com/Motoki0705/tennis-lab/blob/8d629a35289f475e514291167435c333876afdd2/knowledge/runs/run-fasthmr-camerahmr-pt16-speed/speed-summary.json)
- [`run-meiji-player-model-comparison/comparison-evidence.json`](https://github.com/Motoki0705/tennis-lab/blob/8d629a35289f475e514291167435c333876afdd2/knowledge/runs/run-meiji-player-model-comparison/comparison-evidence.json)
- [`run-meiji-player-model-comparison/conditions.csv`](https://github.com/Motoki0705/tennis-lab/blob/8d629a35289f475e514291167435c333876afdd2/knowledge/runs/run-meiji-player-model-comparison/conditions.csv)
- [`run-meiji-topdown-pose-comparison/accuracy.csv`](https://github.com/Motoki0705/tennis-lab/blob/8d629a35289f475e514291167435c333876afdd2/knowledge/runs/run-meiji-topdown-pose-comparison/accuracy.csv)
- [`run-meiji-topdown-pose-comparison/comparison.csv`](https://github.com/Motoki0705/tennis-lab/blob/8d629a35289f475e514291167435c333876afdd2/knowledge/runs/run-meiji-topdown-pose-comparison/comparison.csv)
- [`run-person-model-speed-low-precision/cases.csv`](https://github.com/Motoki0705/tennis-lab/blob/8d629a35289f475e514291167435c333876afdd2/knowledge/runs/run-person-model-speed-low-precision/cases.csv)
