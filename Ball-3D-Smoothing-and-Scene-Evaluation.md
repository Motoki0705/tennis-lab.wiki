# ボール3D平滑化（LOESS）と凍結LOVO 6方式評価

標準 scene の 3D 軌道は、カメラごとに実検出点を平滑化してから三角測量する。2026-11-05 の採否決定ではこの既定を維持した。比較に使った Meiji `clip_000` の LOVO は、留保したカメラの 2D 参照へ再投影する評価である。[標準経路](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/README.md#ボール点と欠損) · [採否記録](https://github.com/Motoki0705/tennis-lab/issues/1554#issuecomment-6652565114)

## CPU `ball_points` v4 の実観測と診断用補間

`#1554` の導入時は、score と `trajectory_gate` を通過した 2D 観測を起点に、局所2次運動のコンセンサスで外れ値を除き、残った点を confidence 重み付きのロバスト2次 LOESS で平滑化した。`ball_smoothing` の時間窓は元動画の FPS、距離条件は画像の対角長に合わせ、短い急な方向転換には近傍の実測移動量による再検査をかける。短い補間の座標は診断に保存し、**幾何へ渡す `observed` には採用された実検出だけを立てる**。不足した view を補間で増やせないため、有効な観測が2 view 未満の時刻は 3D でも欠測になる。[点の実装](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/components/ball_points.py) · [平滑化設定](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/configs/pipeline.yaml)

```mermaid
flowchart TD
    Detect["実検出点と confidence"] --> Gate["score 閾値と trajectory_gate"]
    Gate --> Consensus["局所2次運動コンセンサス"]
    Consensus --> Smooth["採用実観測の<br/>ロバスト2次 LOESS"]
    Consensus --> Diagnostics["短い補間は<br/>診断に保存"]
    Smooth --> Geometry["実観測 mask 付きで幾何へ"]
    Geometry --> Tri["2視点以上で三角測量"]
```

導入時の球だけの CPU replay は Meiji `video_000/clip_000` の3カメラ・1,010 frame で、カメラ、side、人物復元を固定した。コンセンサスでは2,423点の実観測から108点（`cam0/1/2` で31/35/42点）を除外した。[#1554 の導入記録](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000031-run-scene-ball-loess-20261026.md)

- **有効区間。** 1,010 frame 中の有効3Dは 821 → 859 frame に増えた。
- **有効な隣接3D移動量。** p95 は 0.688 m → 0.412 m で、多くの区間で滑らかになった。最大値は 1.074 m → 1.077 m で、3 view から2 view に変わる箇所の大きな跳びが残った。
- **共通802 frame の生2D観測への再投影。** 中央値は 3.554 px → 4.810 px と、元観測への追従が悪化した。

後続の `#1558` で同じ採用観測を平滑化の前後で比べると、後半の飛行中1,014点は平均 `1.481 px` 改善した一方、バウンド前後65点と打球前後46点は平均 `0.145 px`、`0.149 px` 悪化した。イベント窓は元注釈行の前後3 frame の和集合で、独立した 3D 正解はこの評価にない。[方向転換と飛行中の診断](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000034-run-ball3d-error-decomposition-20261103.md#loess-方向転換と飛行中)

## 凍結 `clip_000` の LOVO と共通集合

`#1556` の `FixedInputBundle` は、凍結した3カメラの近似校正、native heatmap、候補、閾値・gate 後の観測、軸・出自を照合する。方式には選択 view の入力だけを渡し、正解注釈と保存済み baseline 出力は採点・replay 検証に使う。全3 view の復元と3つの Leave-One-View-Out（LOVO）fold を実行し、各 LOVO fold では2 view で復元して除外 view の元動画画素に再投影する。元校正は全 view 由来なので、独立性は再構成入力の留保に限られる。[固定入力の設計](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/evaluation/README.md) · [初回 replay](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000032-run-ball3d-evaluation-foundation-20261103.md)

前半 `[0, 505)` を調整、後半 `[505, 1010)` を主評価に固定した。全区間の採点可能な参照2,959点は直接観測2,589点と承認推定370点を含み、互いの出自を保持する。後半の対象は1,462点。LOVO は fold ごとの中央値を平均せず、除外カメラ・frame ごとの残差を集めて分位点を求める。`without_loess` はコンセンサスの採用 mask を保ったまま旧座標を使うため、平滑化だけを比較できる。[採点・採用 mask の契約](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/evaluation/README.md#scoring-reference) · [レビュー後の replay](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000033-run-ball3d-foundation-review-20261103.md)

> [!IMPORTANT]
> 方式ごとの残差には、予測が得られた点だけが入る。coverage と誤差の両方を確認し、`paired_error_summary` で同じ除外 camera・元 frame の組だけを比較する。追加・喪失した点も確認する。全方式共通集合と2方式の共通集合は分母が違う。 [共通集合の定義と実測](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000033-run-ball3d-foundation-review-20261103.md) · [ペア採点仕様](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/evaluation/README.md#scoring-reference)

baseline・`without_loess`・注釈 oracle の3方式共通768点での LOVO 再投影誤差。

| 方式 | 中央値（px） | p90（px） |
|---|---:|---:|
| Baseline（LOESS） | 8.972 | 25.403 |
| `without_loess` | 9.697 | 28.024 |
| 注釈 oracle | 7.263 | 19.193 |

## 検出・候補・幾何の誤差分解

- 検出入力を人間参照へ置換する `annotation_oracle` は、後半の共通801点で **中央値 `1.777 px`、p90 `6.432 px`** を減らした。置換では位置・観測の採用範囲・confidence・平滑化の扱いも変わるため、復号だけの改善幅としては使えない。[#1558 の共通点比較](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000034-run-ball3d-error-decomposition-20261103.md)
- 後半で argmax が参照から20 px 超外れた222点のうち、127点（**57.2%**）は top-8 に20 px 以内の候補があった。一方、既存の 2D 採用 mask を固定し、注釈で候補を選ぶ `candidate8_oracle` と `candidate1_oracle` の共通785点では p90 の改善は **`0.187 px`** だった。この診断の候補は単位重みで、LOESS と 3D 速度 gate を外して比較している。[候補の回収と比較契約](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000034-run-ball3d-error-decomposition-20261103.md#候補の回収可能性)
- 時刻補正 oracle では、注釈だけを使って前半で相対時刻を合わせても、後半の共通1,316点では中央値が `0.342 px` 悪化し、p90 は `0.262 px` 改善した。校正・同期・注釈の誤差が交絡し、校正だけの誤差や改善上限は特定できない。[時刻診断](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000034-run-ball3d-error-decomposition-20261103.md#注釈三角測量と時刻診断)

## 6方式の統合比較と baseline 維持

Meiji `clip_000` 後半 `[505, 1010)` の LOVO は留保 view の元動画画素で誤差を測る。coverage の分母は採点対象1,462点で、全 view 有効3Dの分母は後半505 frame。#1568 では以下に掲載した条件のほか、変種と組合せを含む予測20条件と oracle 参考4条件を同じ固定入力で実行した。 [全24条件の実測](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-ball3d-integrated-comparison-20261104/metrics.md) · [共通・追加・喪失点](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-ball3d-integrated-comparison-20261104/cohort-primary.md)

### 採点対象1,462点に対する coverage

| 方式 | 採点数 | coverage |
|---|---:|---:|
| Baseline（LOESS） | 825 | 56.43% |
| `without_loess` | 793 | 54.24% |
| 注釈 oracle | 1,345 | 92.00% |
| 3×3 logit（補正なし） | 829 | 56.70% |
| 選定 affine | 828 | 56.63% |
| Top-K | 533 | 36.46% |
| 候補 GMM（MAP） | 927 | 63.41% |
| Dense heatmap | 1,458 | 99.73% |
| 区間物理（候補点） | 756 | 51.71% |
| 区間物理（heatmap） | 0 | 0.00% |
| Court＋Ball BA | 798 | 54.58% |
| BA の camera＋baseline | 833 | 56.98% |

### 方式ごとの誤差と採否

下の中央値 / p90（px）は、各方式で予測が得られた点を集計した値。採点数と採点される点が異なるため、方式間の改善幅は上の3方式共通集合や、各項目にあるペアの共通集合で判断する。

- **Baseline（LOESS あり）。** 825点で `9.340 / 27.078 px`。既定を維持した。 [#1556](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000032-run-ball3d-evaluation-foundation-20261103.md)
- **`without_loess`。** 793点で `9.798 / 29.810 px`。平滑化の対照で、3方式共通点でも baseline より悪化した。 [#1556 レビュー後](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000033-run-ball3d-foundation-review-20261103.md)
- **`annotation_oracle`。** 1,345点で `7.859 / 20.722 px`。採点専用の幾何参照。 [#1558](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000034-run-ball3d-error-decomposition-20261103.md)
- **Heatmap 復号・座標補正（#1559）。** 補正なしの3×3 logit は829点で `9.230 / 28.232 px`、前半で選定した affine は828点で `9.491 / 29.633 px`。補正なしでは中央値が小幅に改善したが p90 は悪化し、affine も後半で退行したため不採用。 [#1559](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000037-run-i1559-heatmap-decoding-20261103.md)
- **Top-K 多仮説（#1560）。** 533点で `10.780 / 103.597 px`。時系列で候補をつないでも裾と coverage が悪化したため不採用。 [#1560](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000038-run-ball3d-topk-multihypothesis-20261103.md)
- **候補 GMM（#1563）。** MAP 代表の927点では `16.202 / 255.719 px`。4変種すべてで LOVO が悪化し、MAP の全 view 有効3Dは **420 → 62 / 505 frame** に減ったため不採用。 [#1563](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000036-run-ball3d-candidate-gmm-20261103.md)
- **Dense heatmap（#1564）。** 選定条件の1,458点で `16.468 / 106.914 px`。追加633点の p90 は **313.39 px**。共通825点も `9.340 / 27.078 → 12.676 / 36.828 px` に悪化したため不採用。 [#1564](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000035-run-ball3d-dense-likelihood-20261103.md)
- **区間物理＋camera 相対時刻（#1565）。** 候補点版は756点で `13.637 / 58.198 px`。baseline と同じ756点でも悪化した。heatmap 版は全4 fold で未収束、誤差は未測定。両方とも不採用。 [#1565](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000039-run-i1565-segment-physics-offset-20261103.md)
- **Court＋Ball の bundle adjustment（#1567）。** 798点で `10.946 / 35.507 px`。全 view の自己再投影中央値は改善したが、LOVO と court の未使用 raw KP のうち `cam0/1` の中央値は悪化した。`cam2` は改善した。方式は不採用。 [#1567](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000040-run-court-ball-ba-20261103.md)
- **組合せ6条件（#1568）。** 例として BA の camera＋baseline は833点で `10.824 / 37.279 px`。追加8点が20 px以内でも、共通825点の p90 は37.548 pxに悪化したため不採用。 [#1568](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000041-run-ball3d-integrated-comparison-20261104.md)

2026-11-05 に人間が baseline 維持を決め、誤差分解の PR #1670 を採用した。6方式と統合の PR #1672、#1673、#1674、#1676、#1679、#1681、#1682 は未マージでクローズした。後処理を追加で探る #1683 を取り消し、検出器の学習戦略へ戻った。結論の適用範囲は1 clip・固定された近似校正・承認推定を含む 2D 参照である。[採否決定](https://github.com/Motoki0705/tennis-lab/issues/1554#issuecomment-6652565114) · [#1683 の取消](https://github.com/Motoki0705/tennis-lab/issues/1683#issuecomment-6651785549)

[2D候補を出す検出器の採用経緯](Ball-2D-Detector-Baseline-and-Domain-Adaptation) · [長系列検出器の探索](Ball-Long-Sequence-and-Architecture-Exploration) · [シーン再構成コンポーネント](Component-3D-Reconstruction-and-Tooling)

## 出典・関連ページ

- [`tennis_scene/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/README.md)
- [`pipeline/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/README.md)
- [`evaluation/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/evaluation/README.md)
- [`#1568 統合ノード`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000041-run-ball3d-integrated-comparison-20261104.md)
- [ボール検出・再構成の評価契約マップ](Ball-Detection-Overview)
