# 2D Ball Refiner 廃止の経緯と 3D Refiner 転換

| 項目 | 内容 |
|---|---|
| **想定読者** | 旧 `ball_refiner` の結果を読む研究者、欠測とイベントの扱いを設計する開発者 |
| **検索キーワード** | `ball_refiner`, `ball_refiner_3d`, `Temporal MDN`, `anchored_12k`, `Source B Gate`, `LOCO`, `#935`, `#991`, `#1014`, `#1032` |
| **正本ファイル** | [`ball_refiner_3d/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/ball_refiner_3d/README.md), [`tasks.yaml`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/registry/tasks.yaml), [`tennis_scene/pipeline/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/README.md) |

> ← [Pillar III: ボール検出・再構成 概要と評価契約マップへ戻る](Ball-Detection-Overview)

---

旧 `ball_refiner` はカメラごとにボール位置の混合分布と存在確率を推定した。単眼での誤差の裾や欠損位置を改善する試みだったが、入力媒体が変わったときの誤差と、点の選別が下流の `court_side` に与える影響が採用を阻んだ。2026-10-06 の判断で 2D Refiner を廃止し、観測不足による欠損は 3D 側で扱う方針に移った。[現行方針](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/summary.md#3d-ball-refinerball_refiner_3d) · [廃止記録](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/registry/tasks.yaml)

## 2D Temporal MDN の位置精度と不確実性

Temporal Mixture Density Network（MDN）は時系列の検出候補を受け取り、各 frame の位置を Gaussian mixture（GMM）で返した。点推定には最大重み成分の平均を使った。HDR は指定した確率質量を持つ高密度領域、HDR95 の被覆率は正解がその領域に入った割合を表す。位置の中央値、誤差の裾、分布の較正は別の量である。[初期の較正診断](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_refiner/000004-run-i935-calibration-hdr-ft-e13-r5-20260928.md)

| 試行 | 比較集合・母数 | 観測した結果 | 結論 / 採否 | 根拠 |
|---|---|---|---|---|
| `r4` 文脈なし MDN、`ft-e13` 候補 | Meiji の選定側 observed 10,939 frame、元動画 px。HDR は別の較正側 12,068 frame | p95 `594.0 → 342.7 px`、中央値 **`10.3 → 25.3 px`**。HDR95 被覆は `85.9%` 台 | 見送り。典型誤差と過信が残る | [r4](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_refiner/000003-run-i935-detector-only-ft-e13-s42-r4-20260928.md) · [HDR 診断](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_refiner/000004-run-i935-calibration-hdr-ft-e13-r5-20260928.md) |
| `anchored_12k`、`e9` 候補からの残差を予測 | Meiji `video_000` 全 validation、observed 23,007 frame | observed 中央値 **`3.11 px`**。同じ `e9` 検出器は `6.09 px` | 候補に選定。較正側の HDR95 は `84.7%` にとどまる | [候補にアンカーした比較](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_refiner/000018-run-i935-precision-variants-s42-r21-20260930.md) |
| LOCO 共分散較正 | Meiji の較正側6同期 clip 群を順に留保。observed 12,068、人工 gap 内 observed 2,584 frame | 共分散倍率 **`1.8125`**。observed HDR50 は `48.75% → 63.69%` に過大被覆、HDR95 は `84.74% → 88.95%`。人工 gap と TrackNet の位置 NLL が悪化 | 固定倍率は後続比較に使用。較正全体の受入は見送り | [LOCO 較正](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_refiner/000019-run-i935-covariance-loco-s42-r23-20260930.md) |
| seed 再現の事前判定 | Meiji 全 validation の通常 23,007、人工 gap 内 observed 5,077 frame | 10項目中9項目通過。seed 44 の gap 位置 NLL で1項目を落とし、全項目通過の条件では **FAIL** | FAIL を記録。人間は再現性を十分と判断し、次の切替判定に Source B を使用 | [seed 比較](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_refiner/000023-run-i935-seed-reproduction-r25-20260930.md) · [判断の記録](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_refiner/000025-run-i935-source-b-gate-r26-20261001.md) |

## Source B Gate と `court_side` の安全ベンチ

**Source B Gate** は、同じ `clip_010` の 3カメラ×270 frame に対し、中間 720p＋JPEG90 の保存キャッシュと元 MP4 の直接推論を比較した。observed 654点の 3カメラ合算 p90 が **94.35 → 140.69 px（+46.34 px）** となり、許容増分 `5 px` を超えた。`cam2` は observed 217点で **55.05 → 158.18 px**。保存と別プロセスの再読込は通過し、精度の条件で既定切替を見送った。[Source B Gate の判定](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_refiner/000025-run-i935-source-b-gate-r26-20261001.md)

後続の `cam2` 介入では、同じ元動画を中間 720p に縮小するだけで p90 が `78.59 px`、JPEG90 まで加えると `55.16 px` に戻った。小さな RGB 差が MDD の局所時間差分で増幅し、Top-K のピーク順位が変わると、候補をアンカーとする混合成分の位置や最大重み成分も変わる。中間縮小と JPEG は両方が関与し、それぞれの寄与を足し合わせて説明できる系ではない。単一 clip の結果であり、pooled p90 差の一般化には不確実性が残る。[入力介入と候補・成分の監査](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_refiner/000026-run-i935-source-tail-audit-r27-20261001.md)

**`court_side` の安全ベンチ** では、存在確率 `p ≥ 0.9` かつモーメント整合した 90% 楕円面積 `≤ 30,000 px²` の点を残す confidence filter を検証した。いずれも28条件×400試行、既定 margin `0.15` で、合格条件は誤採用0件だった。[フィルタの選定](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_refiner/000028-run-i935-confidence-r29-20261001.md)

| 合成安全ベンチの入力 | 誤判定 / 11,200 試行、無選別 → 選別 | 結論 / 採否 | 根拠 |
|---|---|---|---|
| 既存の合成摂動に実データ由来の confidence の連続ブロックを付与 | **0 → 3** | 棄却。多視点支持の減少で誤った向きを選んだ | [最初の安全ベンチ](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_side/000004-run-i935-filtered-side-safety-r29-20261001.md) |
| 残差と confidence の相関を保つ摂動 | **0 → 2** | 棄却。相関を考慮しても誤採用が残った | [相関安全ベンチ](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_side/000005-run-i935-correlated-safety-r30-20261001.md) |

2026-10-02 に人間が confidence filter の廃止を決定した。無選別に戻した実装は回帰テストを通過したが、元の合成データが見つからず、同じ安全ベンチでの再測定は0件だった。[廃止判断と再測定の状態](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_side/000006-run-i935-unfiltered-production-safety-20261002.md)

## 座標 Refiner の比較と 2D 廃止

`#991` と `#1014` は BLCS 合成 `single_object` の 1,280ラリーを共有し、1,024 / 128 / 128ラリーを train / validation / test に固定した。最初の15条件はイベント選択率25・50・75%と、2D の回帰・GAN、3D の回帰・GAN・Flow を比較した。次の RoPE＋GAN は劣化条件を変え、ノイズのない観測とイベント周辺の連続欠損で試した。[15条件の記録](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_refiner/000040-group-i991-i1014-coordinate-refiners-s42.md)

| 合成比較 | 共有 test の条件 | 全体 test RMSE | 結論 / 採否 | 根拠 |
|---|---|---|---|---|
| 座標 Refiner 15条件 | seed 42、128ラリー、ノイズと欠損あり。2D は元画像 px、3D は m | validation 選定の2D GAN `15.188 px`、3D 回帰 `0.425 m` | 比較完了・配備見送り。GAN に一貫した優位は見えず、急な折り返しの丸まりも残った | [全15条件](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_refiner/000040-group-i991-i1014-coordinate-refiners-s42.md) |
| RoPE＋位置 loss＋軌道 GAN | 同じ128ラリー、ノイズなし、イベント連続欠損のみ（11.32% の frame が欠損） | 2D `6.981 px`、3D `0.1471 m` | 研究用対照。観測区間の改変と速度振動が残る | [RoPE＋GAN](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_refiner/000044-group-i991-i1014-rope-gan-eventonly-s42.md) |
| RoPE の最終 GAN 単独 | 直上と同じ test。位置 loss を後半でゼロにし、最終1,000更新は GAN のみ | 2D **`289.49 px`**、3D **`12.313 m`** | 棄却。観測から離れた軌道を生じた | [GAN 単独の最終結果](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_refiner/000047-group-i991-i1014-gan-only-eventonly-s42.md) |

2026-10-06 の廃止判断で、**三角測量前の 2D 補完点を観測に混ぜず、実観測の mask を保持する**方針が確定した。現行の `ball_points` は採用した実検出だけを幾何へ渡し、補間点は診断に記録する。標準経路では欠測を残した 3D 軌道を出力し、その欠測を補う学習モデルは別の研究タスクで扱う。[トピック廃止](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/registry/tasks.yaml) · [現行の点と欠損](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/README.md#ボール点と欠損)

```mermaid
flowchart TD
    Old["旧経路の 2D 検出"] --> MDN["各カメラの 2D Refiner で補完"]
    MDN --> OldTri["補完点も含めて三角測量"]
    Current["現行経路の 2D 検出"] --> Observed["採用した実観測と mask"]
    Observed --> Tri["有効な 2 視点以上を三角測量"]
    Tri --> Scene["欠測 mask 付きの 3D 軌道"]
    Scene -.-> Research["欠測補完とイベント推定の 3D Refiner 研究"]
```

## 3D Refiner の到達点と標準経路への未統合

`#1014` の RoPE 8層＋イベントヘッド回帰は 3D 座標と欠損 mask を受け取り、観測区間を含む軌道全体を推論する。合成 test の128ラリー・54,420 frame では全体 RMSE `0.158 m`、欠損 RMSE **`0.428 m`**（同じ入力の線形補間 `0.896 m` 比で約52%減）、イベント Brier `0.00324`（Gaussian 軟教師に対する値）だった。ノイズのない観測にも約 **6.8 cm の RMSE** が生じ、代表1ラリーの速度 RMSE は `3.01 m/s`。学習外のノイズ・外れ値を入れた1ラリーでは位置 RMSE が `1.952 m` まで悪化した。[#1014 の固定 test とストレス診断](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_refiner_3d/000011-run-i1014-3d-eventhead-regression-eventonly-s42-20261006-v1.md)

`#1032` は物理教師付きの合成 test 128ラリーを使用し、seed 42・各4,000更新で比較した。3条件ともイベントヘッドを持ち、対照 A の「座標のみ」は物理ヘッドなしを指す。直接座標の RMSE と、推定した物理パラメータを積分した軌道の RMSE を区別する。[物理ヘッド比較の条件](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_refiner_3d/000015-group-i1032-physics-heads-s42.md)

| 条件 | 直接座標 RMSE 全体 / 欠損 | イベント F1 | 物理診断 | 結論 / 採否 |
|---|---|---:|---|---|
| A 座標のみの対照 | **0.162 / 0.414 m** | **0.980** | 非物理加速度率 `40.6%`（欠損区間 `98.9%`）、jerk 比 `2,343` | この比較の対照を維持。標準 scene への統合は見送り |
| B 物理パラメータ head 追加 | 0.265 / 0.549 m | 0.927 | 非物理加速度率 `65.5%`、予測区間での積分 RMSE `1.518 m` | 既定採用見送り |
| C ODE 積分再構成と直接出力への整合性勾配 | 0.257 / 0.539 m | 0.926 | 非物理加速度率 `63.1%`、予測区間での積分 RMSE `1.223 m` | 既定採用見送り |

B/C の予測イベントからの区間抽出は、128ラリーのうち約68% / 70% で失敗した。イベントを1つ見逃すと積分区間が真の境界をまたぎ、初期状態の小さなずれも区間内で累積する。公開 API と評価ツールは `ball_refiner_3d` にあり、実動画での物理的な安定性の検証が残る。標準 `tennis_scene` には未統合である。[物理ヘッドの診断](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_refiner_3d/000015-group-i1032-physics-heads-s42.md) · [未統合の記録](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/summary.md#3d-ball-refinerball_refiner_3d)

[標準2D検出器の採用経緯](Ball-2D-Detector-Baseline-and-Domain-Adaptation) · [現在の LOESS と三角測量の評価](Ball-3D-Smoothing-and-Scene-Evaluation) · [BLCS の研究モデル](Research-Models-PLCS-BLCS-SLCS)
