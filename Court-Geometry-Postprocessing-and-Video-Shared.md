# コート幾何後処理・#2190失敗分析・#2191動画共有

コート後処理は KP と白線を合わせてホモグラフィ H を推定します。単クリップ既定の採否を戻した #2190 と、固定カメラの動画全体で共通 H を使う #2191 の評価を記録します。

## 1. 固定12候補から KP＋LINE 共同推定へ

TennisCourtDetector（TCD）は固定12組からホモグラフィ H を選ぶ。指定写真4枚では **TCD 公式の H 生成が0/4、argmax 補助版が1/4、KP＋LINE 共同推定が4/4**。argmax はこの比較の履歴に残る。共同推定では信頼度順位による PROSAC と非退化4点組から候補を作り、2値 LINE の稜線と規格線を両方向から照合する。外れ点や支持が弱い点を目的関数から除き、最大8点の KP と双方向 LINE 残差を SciPy の信頼領域法（`least_squares(method="trf")`）で共同最適化する。写真4枚の確認は H の成立と予測間の整合まで。[写真の比較表](https://github.com/Motoki0705/tennis-lab/blob/main/paper/court_robustness/tables/homography.tex) · [共同推定（court:000030）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_detection/000030-run-court-kp-line-hybrid-20260920.md) · [solver 実装](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/court_detection/geometry/hybrid_homography.py)

#1207 では KP のみの PROSAC で `IDENTITY` と `X_REFLECTED` の入力を評価し、打ち切り付き再投影誤差の小さい方を選ぶ。反転側も最終 H は元テンプレートから原画像への写像へ戻す。Court val 先頭300件から選んだ `BiOnysEJdYE_2200` では、同じ可視 GT 点への距離が **KP のみ16.40 → 共同推定1.73 px**（GPU 版）。この発表素材は改善を示す条件で選んだ例で、次点 `UwuccciC0Jg_100` は10.63 → 2.89 pxだった。[向き修正後の探索（court:000045）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_detection/000045-run-court-hybrid-fit-search-20261021.md) · [採用素材（court:000046）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_detection/000046-run-court-hybrid-fit-bionys-20261021.md) · [次点（court:000047）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_detection/000047-run-court-hybrid-fit-uwuccci-20261021.md)

Meiji では画像寸法と黒 padding から生成する固定グリッドを導入し、raw KP の支持数と confidence を使って crop を選ぶことで、全画面では失敗したカメラでも校正できた。全3,030フレームを処理した時期はコート工程に約116分を要した。別の CPU 計測では共同推定だけで各1.77〜2.58秒、cam0 の profile で `least_squares` が17回呼ばれた。2026-09-25 に固定カメラの **frame 0 だけを推論する**判断があり、その幾何をクリップ全体へ展開する構成に切り替えた。[領域探索（court:000032）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_detection/000032-run-court-meiji-model-only-regions-20260922.md) · [CPU 計測（court:000033）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_detection/000033-run-court-meiji-hybrid-cpu-profile-20260923.md) · [frame 0 への切替記録](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000016-run-scene-component-meiji-fullclip-b863-20260925.md)

## 2. #2190 — 1フレームでの採否と白線精密化

`meiji_4cam` の69クリップ×4カメラの先頭276画像で、`legacy` は **124件を棄却**。最良診断候補の内訳は inlier 8点未満のみ79、画像外投影のみ15、両方30。全14点を画像・有効 crop 内に求める制約は、下流の校正が扱える部分視野まで排除する。inlier 数の緩和だけでは、点が狭い範囲に集中した候補や線を誤対応した候補も通る。[採否の段階診断（court:000069）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_detection/000069-run-court-acceptance-diagnosis-20261116.md)

旧手指定 H を白線中心で作り直すと、両参照の画像内 KP 差はカメラ別平均9.07〜22.33 px、最大47.68 pxだった。5クリップの先頭・中央・末尾から15フレーム×4カメラを調べ、承認済み参照 `court_paint_reference_v2` を固定した。1920×1080の参照可視点で **平均10 px以下・最大25 px以下** を正解とする。奥 baseline は外挿を含み、cam3 の1フレームは白線 fit が不成立だった。[白線参照（court:000071）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_detection/000071-run-court-white-line-reference-20261116.md) · [承認後の照合（court:000072）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_detection/000072-run-court-approved-error-analysis-20261116.md)

**Meiji 4カメラ276画像の採否**

| 方式 | TP | FP |
|---|---:|---:|
| **既定 `legacy`** | 47 | 105 |
| 初回品質判定 | 64 | 116 |
| 固定支持＋RGB | 5/221（2.3%） | 0 |
| 候補探索＋RGB | 59/181（32.6%） | 34 |

- **既定 `legacy`**
  - Meiji で124件を棄却。Court val では2,211件の geometry が成立し、画像外投影と inlier 数で領域を選別しました。
  - **clip 既定を復元**しました。
- **初回品質判定（`court_quality_v1`）**
  - 後処理と採否を変更すると Court val の114/2,211件で geometry が回帰。喪失ケースの684 seed中667で支持点集合 S が循環し、残り17も上限内で安定しませんでした。
  - 当時の変更を棄却しました。
- **固定支持 ＋ `paired_edges_v1` RGB**
  - Meiji の cam1〜3 は採用0。固定支持で val の geometry 114件を回復し、RGB 採用数は旧2,153→2,035でした。
  - 部分成功でしたが、過棄却のため RGB 方式を削除しました。
- **`candidate_subsets` ＋ `semantic_consensus_v2` RGB**
  - Meiji の cam3 は0/69。cam1 の33件は service 線支持のない同型の誤採用で、代表例はネット上端。cam0 `clip_023` は近側線を奥 baseline と誤対応し最大831 pxでした。
  - 受入未達で、部品は明示選択で保持しました。

FP は誤った H の採用、TP は許容内 H の採用。TP の率の分母は各方式で選択した H または棄却時の診断 H が正しかった件数で、276画像は全条件で共通。固定支持で geometry の成立が戻っても、RGB 精密化後に採否を通る件数や、線の意味対応には別の問題が残った。[初回（court:000070）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_detection/000070-run-court-acceptance-implementation-20261116.md) · [支持点の再実験（court:000072）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_detection/000072-run-court-approved-error-analysis-20261116.md) · [固定支持＋RGB（court:000073）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_detection/000073-run-court-fixed-support-rgb-20261117.md) · [候補探索＋意味確認（court:000074）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_detection/000074-run-court-semantic-support-20261117.md)

Revision 4 では精度目標を動画共有へ移し、PR #2200 で clip 既定の `support_method=legacy`、`acceptance_method=legacy`、`refinement_method=model` を完全復元した。凍結入力 **3,545画像・8,530領域で不一致0**。対象は採否、H、支持 mask、残差、solver 状態、選択領域。[復元と再現比較（court:000075）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_detection/000075-run-court-legacy-default-20261117.md) · [PR #2200](https://github.com/Motoki0705/tennis-lab/pull/2200)

- **clip 既定**
  - `legacy` 支持と採否、`model` 精密化。全14点が有効 crop 内、凸性・面積に合格し、8 inlier 以上を要します。
- **明示選択**
  - `fixed_subsets` または `candidate_subsets`、`acceptance_method=quality`、`refinement_method=rgb_paint` と `semantic_consensus_v2`。RGB には quality 採否が必須です。
- **廃止**
  - 中間の `adaptive` と `paired_edges_v1`。現在の設定に指定するとエラーになります。

## 3. #2191 — 共通 H を作り、線 offset で変位を検査

```mermaid
---
config:
  flowchart:
    nodeSpacing: 10
    rankSpacing: 30
    padding: 6
---
flowchart TD
    Start([開始]) --> Mode["コートモード<br/>を選択"]
    Mode -->|clip| Clip["frame 0で推論<br/>領域を選択"]
    Mode -->|video_shared| Shared["動画・カメラ別の<br/>共通Hを<br/>buildまたはload"]
    Clip -->|領域採用| Ready["コート観測を<br/>下流へ渡す"]
    Clip -->|候補なし| Fail["理由付きで停止"]
    Shared -->|共通Hを取得| Drift["保存済みの<br/>drift診断に<br/>方針を適用"]
    Shared -->|"H不成立<br/>または<br/>入力エラー"| Fail
    Drift -->|合格| Ready
    Drift -->|"変位警告<br/>または検査不能<br/>（warn）"| Warn["警告付きで<br/>共通Hを使用"]
    Drift -->|"閾値超過<br/>または検査不能<br/>（fail）"| Fail
    Warn --> Ready
    Ready --> End([終了])
    Fail --> End
```

同じ dataset・video・camera の凍結候補から共通 H を求める。単フレーム採否では棄却された **有限な H も初期値**に使い、複数フレームの RGB 白線で検証する。`endpoints` は線の有限端を確認し、横線が2本だけのときは `centre_service` も使ってネットなどの別の帯との混同を抑える。有効解どうしの14点がすべて **3 px以内**なら線残差最小の H を選ぶ。これを超える別解は曖昧として失敗し、H 係数の平均は禁止する。[共有幾何の契約](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/court_detection/geometry/video_shared/README.ja.md) · [初期の設計（court:000076）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_detection/000076-run-court-video-shared-stage1-20261117.md)

- **Run 77 共通 H と局所 H 再fit**
  - 4/4 カメラで承認済み参照の許容内。各カメラの mean/max を通じ0.38〜3.36 px、誤採用0カメラ。局所 drift は169/276件が検査不能となり4カメラ利用は0/69クリップ。
  - 共通 H は有効。局所 H 再fit は可観測性が不足。
- **Run 78 線 offset の4自由度相似変位**
  - 開発56/56、独立人工24/24が期待どおり。実動画は1クリップに5フレームを診断し、厳格 `fail` で155/276 camera-clip が停止。
  - 共通 H を固定した診断を実装。厳格判定の観測不足を記録。
- **2026-11-17 人間確認後の `warn`**
  - 3クリップ×4カメラと原寸 crop で共通 H を承認。69/69クリップ、276/276 camera-clip が利用可（警告159、失敗0）。
  - **動画共有の既定方針に採用**。H と測定値は同じ。

4自由度は画像上の平行移動2軸・回転・一様 scale。共通 H が持つ物理線との垂直 offset を使い、`min_lines=4`、横1本以上・縦2本以上、12°以上離れた2方向と rank 4 を要する。矛盾線、離れた同等支持の解、rank 不足、不確かさ超過は `drift_unobservable` で扱う。1920×1080換算で、平均変位から2標準偏差を引いても3 pxを超えれば警告する。事後に矛盾線を外すと、検査不能437フレーム中384で平均変位0.09〜4.66 pxを条件付きで測れた。残る53フレームは事後分析でも検査不能。信頼できる **mean >10 px または max >25 px は0件**で、閾値超過は `warn` でも失敗とする。判定は最悪フレームを使い、判定対象外の時刻や矛盾線がある場合にはカメラ移動の見逃しがありうる。[局所 H の結果（court:000077）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_detection/000077-run-court-video-shared-acceptance-20261117.md) · [4自由度診断と採用（court:000078）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_detection/000078-run-court-video-drift-lines-20261117.md) · [診断仕様](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/court_detection/geometry/video_drift/README.ja.md)

## 4. 設定・Web UI・歴代 checkpoint

- **クリップ単体を標準構成で再構成**
  - `court_kp.mode=clip` が既定。frame 0の領域探索と KP＋LINE でコートを推定。[pipeline 設定](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/configs/pipeline.yaml)
- **固定カメラの同一動画で共通コートを使う**
  - `court_kp.mode=video_shared` を明示。凍結候補と request から `action=build`、保存 digest で `action=load`。別途生成した線 offset 診断を使うときは `drift_directory`・`drift_digest` を対で指定。[成果物の契約](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/video_court/README.ja.md) · [#1752 の一括 CLI 接続](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/README.md#登録済みvideoの一括再構成)
- **3DGS のコート配置を補正**
  - Court Alignment Studio（8765）。位置・向き・尺度を確認・調整する。[起動と保存の仕様](https://github.com/Motoki0705/tennis-lab/blob/main/src/synthetic_data_generation/alignment/manual/README.md)
- **合成視点・軌道を検品**
  - Court Review UI（8905）。スケーリング試走で方式・データ版を切り替える例は8906。[Court Review の案内](https://github.com/Motoki0705/tennis-lab/blob/main/src/synthetic_data_generation/dataset/court/review/README.md)
- **保存教師・検出結果を検品**
  - Dataset UI（8774）は教師の閲覧、Inference UI（8775）は raw 出力と教師の比較。[Dataset / Inference の案内](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/court_detection/visualization/README.md)

| checkpoint | 役割と採否 |
|---|---|
| `kp512` epoch 21（#621） | 初代 KP14 自動推論。歴史的配備 |
| Line 専用 ViT-B/16 LoRA epoch 19 | 初期 3DGS の地面投影。現行は統合重みの LINE head を使用 |
| `dd3a39…`、#867 LoRA depth 2 epoch 17 | 旧共同推定用。Meiji 全画面で校正が成立せず交代 |
| `b863df1f01f0.ckpt` | **標準 Court 推論と新規 3DGS alignment の既定** |

`b863df1f01f0.ckpt` は保存構成を復元して使います。

学習構成・checkpoint の根拠は [コートモデル進化](Court-Model-Evolution-and-Backbones)、領域探索から下流への座標の流れは [Tennis Scene Pipeline](Tennis-Scene-Pipeline-Overview) を参照。

## 出典・関連ページ

- コート検出と幾何後処理の仕様。 [`court_detection/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/court_detection/README.md)
- 動画共有の成果物と設定。 [`video_court/README.ja.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/video_court/README.ja.md)
- 単クリップの標準設定。 [`pipeline.yaml`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/configs/pipeline.yaml)
- コート検出の全体構成と年表。 [コート検出の概要と9フェーズ年表（Pillar II）](Court-Detection-Overview)
