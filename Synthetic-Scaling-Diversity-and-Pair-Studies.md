# 合成データスケーリング・多様性・全6ペア比較

画像数のスケーリングには入れ子の合成視点を使い、実画像は動画単位で分けて評価します。固定枚数での多様性と、4シーンから選ぶ全6ペアの結果を追います。

## 1. 軌道設計と D1〜D6 の採用契約

#1350 の CPU 診断では、旧軌道の弧長刻みを1.05 → 0.525 m（0.5倍）にしても B00 の例は **32 → 56点、共通点は8点**だった。並び順の連番を注視点 jitter に使うため、既存点より前へ候補を挿入すると同じ位置の姿勢が変わり得た。グループ総数に依存する旧 split では、同じ seed でも既存グループの所属が変わった。[計画診断（syn:000024）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/synthetic_data_generation/000024-run-court-nested-plan-cpu-20261022.md)

新計画は弧長表と基準点数を一度固定し、密度段を1つ上げるごとに点数を2倍にする。粗い段の点と細かい段の偶数番目が同じ既約分数になり、軌道・view・分数から決定論的なハッシュ ID を得る。点 ID と生成 seed から jitter を引くので、既存点の姿勢は追加順や shard の分け方に依存しない。[2倍細分と ID の設計](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/reports/court-scale-trajectory-design.md#3-弧長の2倍細分とstable-idseed論点3)

Court Review で比べた候補は、既存軌道を再現する `grid_budget_replay`、固定層を順に追加する `stratified_counter`、同じ分布を準乱数列で探索する `sobol`、撮影カメラ周辺の `capture_local`、開曲線の `open_bezier` の5方式。別の **2,080視点** の描画プローブでは `roi_hole=0` でもぼけが残り、明るい稜線を追う指標は暗所の白線を取り逃した。穴率は生成不良の検査、見え方の判断には画像・動画を使った。2026-10-22 の合意で、本番 recipe は **`stratified_counter_production_v1`** に決まった。[5方式の設計](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/reports/court-scale-trajectory-design.md#2-court-reviewで比べる5方式論点127d1) · [描画プローブ（syn:000025）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/synthetic_data_generation/000025-run-court-novel-view-quality-20261022.md) · [採用の合意（#1343）](https://github.com/Motoki0705/tennis-lab/issues/1343)

- **D1 軌道生成**
  - `stratified_counter` のみ。層別の閉軌道、2倍入れ子弧長、明示した recipe と seed。
- **D2 領域と画角**
  - 撮影カメラ XY 凸包の拡張0%、内側0.5 m。HFOV **75° / 92.5° / 110°**、描画640×360。
- **D3 枚数**
  - 許容条件を通った候補を全て採用し、枚数を実測値として記録。quota による調整や棄却分の補充なし。
- **D4 データと評価**
  - 合成は train。実画像は評価専用の **`real-video-v1`** で動画の重複0、val **249動画・4,468枚**、test **249動画・4,372枚**。Pose は合成で学習し、主評価は実画像の KP / SEG / LINE / semantic LINE。
- **D5 品質 gate**
  - 対象コートの renderer 可視 KP が4点以上、かつ ROI 穴率が0.01以下。ROI がない候補は棄却。
- **D6 注視点 jitter**
  - stable point ID から半径 **1.0 m** の円盤内を面積一様に抽選。

この契約は画像数スケーリングの専用生成・学習用。固定 val/test の元となる実画像 store は旧 train/val の両方を含み、動画 ID で再分割する（#1354）。後述の6,000枚比較は別の固定予算実験として、元の実画像 val 2,211枚と条件ごとの合成 val 500枚を使った。[採用 recipe](https://github.com/Motoki0705/tennis-lab/blob/main/src/synthetic_data_generation/configs/dataset/court/scale_stratified_counter_production_v1.json) · [評価分割の実測（court:000048）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_detection/000048-run-court-data-scaling-smoke-s42.md) · [専用 profile と学習の仕様](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/court_detection/scaling/README.md)

## 2. Colab L4 の数値照合と Drive 復旧

- **#1351 RTX 5060 Ti と Colab L4**
  - B00〜B03 の同じ公開カメラを各2回描画し、KP 投影・深度・可視判定の不一致 **0/784点**。raw RGB の PSNR はシーン集計の最小57.99 dB、個別視点の最小55.86 dB。
  - 教師の完全一致と PSNR **各シーン57 dB以上・全視点55 dB以上** を採用基準とし、`court_scene_assets_v1` を確定。全画素の alpha/depth には差が残る。
- **#1355 生成中断・復元**
  - 最大64候補の cache shard を単位に保存。1 shard の保存で中断し、空の出力先へ復元。303候補から282枚を採用し、保存済み ID の再描画0、fetch 後の184ファイルが内容一致。
  - 同一 VM 内で旧出力先を使えない状態からの復旧を確認。

生成本体は **137秒**（描画・QA・JPEG/index 公開を含む）。Drive を介した再開は **8,622秒**、fetch は **3,663秒**。再開・取得には転送と照合も含む。Drive の各操作で繰り返す path 解決は遅延候補として挙がったが、API 単位の内訳は未計測。[GPU 間照合（syn:000026）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/synthetic_data_generation/000026-run-court-assets-colab-l4-20261022.md) · [耐久生成（syn:000027）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/synthetic_data_generation/000027-run-court-scale-colab-resume-l4-20261023.md)

## 3. 固定6,000枚でのシーン多様性と A1/A2 の中止

各条件は合成 **5,500枚だけで学習**し、別の合成500枚を fit 時の val に使った。凍結 DINOv3 ViT-S、Transformer 幅384、batch 8、**33,160更新、seed 42**を固定。元の実画像 val（2,211枚）を同じ順序で最終評価した。KP の px は長辺512へ前処理したモデル座標。[合成データの準備（syn:000028）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/synthetic_data_generation/000028-run-court-scene-diversity-6000-v1.md) · [4条件の学習と比較（court:000050〜000055）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_detection/000055-group-court-scene-diversity-colab-s42.md)

| 学習シーン | 実画像 KP 平均（px）↓ | 実画像 KP 中央値（px）↓ |
|---|---:|---:|
| 1（B00） | 53.95 | 5.81 |
| 2（B00＋B01） | **83.45** | **67.92** |
| 3（＋B02） | 43.70 | 3.68 |
| 4（＋B03） | **23.61** | **3.42** |

1シーンを比較基準とすると、2シーンで悪化し、3シーンで2シーンから回復しました。4シーンはこの4条件の実画像の全5指標で最良でした。

シーンを足す効果は単調でなかった。2026-10-30 の人間判断で、#1343 はこの結果で完了とし、当初の ViT-B・幅768を使う主実験 A1（軌道数）と A2（同じ軌道で密度）、主実験 B、追加 seed を中止した。後続の #1581 は、画像総数を固定したまま**どのシーンを組み合わせるか**を問う実験となった。[中止の合意](https://github.com/Motoki0705/tennis-lab/issues/1343#issuecomment-6522278422) · [全6ペアの合意](https://github.com/Motoki0705/tennis-lab/issues/1581#issuecomment-6533537917)

## 4. 同群と異群の全6ペア（#1581〜#1913）

オムニ群は B00・B01、クレー群は B02・B03。各ペアは2,750枚ずつ、計5,500枚で学習した。既存の scene-2 と入力・順序が一致する P01 を再利用し、残り5ペアを独立に学習した。全条件の最終更新は33,160。表は同じ元の実画像 val 2,211枚で比較した値で、比較用に scene-1 と scene-4 も示す。[全ペアの manifest（syn:000029）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/synthetic_data_generation/000029-run-court-scene-pair-manifests-v1.md) · [学習・復旧の記録（court:000056）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_detection/000056-run-court-scene-pair-execution-s42.md)

### 対応するシーンと群

| 条件 | シーン | 群 |
| --- | --- | --- |
| scene-1 | B00 | 単一 |
| P01 | B00＋B01 | 同群 |
| P02 | B00＋B02 | 異群 |
| P03 | B00＋B03 | 異群 |
| P12 | B01＋B02 | 異群 |
| P13 | B01＋B03 | 異群 |
| P23 | B02＋B03 | 同群 |
| scene-4 | B00〜B03 | 4シーン |

### 実画像 val の KP

| 条件 | 平均（px）↓ | 中央値（px）↓ |
| --- | ---: | ---: |
| scene-1 | 53.95 | 5.81 |
| P01 | 83.45 | 67.92 |
| P02 | 22.00 | 3.49 |
| P03 | **18.58** | **2.97** |
| P12 | 57.83 | 7.78 |
| P13 | 37.31 | 4.02 |
| P23 | 83.24 | 46.81 |
| scene-4 | 23.61 | 3.42 |

### 実画像 val の領域と線

SEG と semantic LINE は mIoU、LINE は Dice で比較します。

| 条件 | SEG ↑ | LINE ↑ | semantic LINE ↑ |
| --- | ---: | ---: | ---: |
| scene-1 | 0.2413 | 0.4398 | 0.2213 |
| P01 | 0.1637 | 0.3610 | 0.1906 |
| P02 | 0.5464 | 0.4178 | 0.2336 |
| P03 | **0.5608** | **0.4792** | 0.2385 |
| P12 | 0.3631 | 0.3729 | 0.1825 |
| P13 | 0.3405 | 0.4032 | 0.1890 |
| P23 | 0.3158 | 0.2906 | 0.1438 |
| scene-4 | 0.5251 | 0.4776 | **0.2496** |

### 条件別の観測

- **scene-1**。旧単一シーン基準。
- **P01**。旧 scene-2 を再利用。
- **P02**。KP と SEG で良好。
- **P03**。KP・SEG・LINE の実画像指標で最良。
- **P12**。異群内でも誤差に幅。
- **P13**。KP中央値は同群2条件より小さい。
- **P23**。KP中央値は異群4条件より大きい。
- **scene-4**。実画像の semantic LINE と共通合成の4シーン平均で最良。

条件ごとの KP 中央値を平均すると、**同群57.36 px、異群4.57 px、差は +52.80 px**。各シーンの出現比率をそろえた対比で、加法性の点検値 `(P02 + P13) − (P03 + P12)` は **−3.24 px**。これはシーン間の組合せや学習の揺れが残ることを点検する量で、反復試行によるばらつきの推定はない。共通合成評価は4シーンの別軌道から採った計2,439枚で、シーン別 KP 中央値を等重みで平均した値は scene-4 が1.878 px、P03 が3.123 pxだった。[比較と対比（court:000067）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_detection/000067-group-court-scene-pair-s42.md) · [再現と全指標](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-court-scene-pair-comparison-s42/README.md)

> [!NOTE]
> これは seed 42 の暫定観察。会場、面数、照明、シーン内の生成密度がサーフェス群と交絡する。P03 / P13 / P23 と旧 P01 は途中再開を含み、未完了 epoch のサンプル順まで同一とは確認できない。実画像2,211枚は既存 val、共通合成は同じ4会場の別軌道であり、配備や一般的なサーフェス効果に踏み込む判断には独立した評価が残る。

シーン資産と教師の原版は [3DGS アライメント・合成視点生成](Synthetic-3DGS-Alignment-and-Generation)、同じデータで backbone だけを比較した条件は [コートモデル進化](Court-Model-Evolution-and-Backbones) を参照。

## 出典・関連ページ

- スケーリング用の軌道設計。 [`court-scale-trajectory-design.md`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/reports/court-scale-trajectory-design.md)
- 採用契約と評価の仕様。 [`scaling/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/court_detection/scaling/README.md)
- 全6ペアと共通評価。 [全6ペアと共通評価](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_detection/000067-group-court-scene-pair-s42.md)
- コート検出の全体構成と年表。 [コート検出の概要と9フェーズ年表（Pillar II）](Court-Detection-Overview)
