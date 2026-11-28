# 3DGS アライメント・合成視点生成・外観・SfM誤差

3DGS の再構成座標に規格コートを合わせ、合成視点に交点と線の教師を投影します。シーン別の配置精度と、撮影範囲・SfM・外観が教師に与える制約を記録します。

## 1. B00〜B03 の多コートアライメント

3DGS の再構成座標に規格コートを配置し、カメラ・コート・投影教師を同じ変換で扱う。#618 の B00 では KP14 から直接コート全体を求める経路が固定 gate で **0/363**。Line 専用器に切り替え、SfM 点群から RANSAC で地面平面を求め、各カメラの LINE 確率を視線で平面に落とした。カメラからの距離と確率で重みを付けて集約することで、複数視点の部分的な線から隣接する2面を識別できた。[KP14 の結果（syn:000005）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/synthetic_data_generation/000005-run-i618-b00-fit-court-detections-v1.md) · [地面への線投影（syn:000006）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/synthetic_data_generation/000006-run-i618-b00-ground-line-court-fit-v1.md)

B00 の大域探索を fit の一部分で繰り返すと、別のコートや直交する候補を選び、最大 **9.08 m・89.94°** のずれが出た。同じコートに絞った局所再fit では最大0.053 m・0.118°まで縮まったが、固定の holdout では q95 が1.240 m、最低 group coverage が0.223で棄却された。人間の確認による `accepted_by_user_override` を別に記録し、機械棄却を保持したまま SceneContract を公開した。判定 artifact は v2 で入力を不変な記録に固定した。[大域再fit（syn:000001）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/synthetic_data_generation/000001-run-i618-b00-alignment-calibration-global-v1.md) · [局所再fit（syn:000002）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/synthetic_data_generation/000002-run-i618-b00-alignment-calibration-local-v2.md) · [holdout（syn:000003）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/synthetic_data_generation/000003-run-i618-b00-alignment-holdout-v1.md) · [人間による採用（syn:000004）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/synthetic_data_generation/000004-run-i618-b00-alignment-user-override-v1.md)

PR #836 の B01 では中央2面は十分観測できたが、端の第3コートは外周の線が弱く、1面ずつ採る探索は先に見つけた1〜2面で止まった。確率と距離で重み付けした残差探索で各候補数に最大 **128状態の frontier** を確保し、共通 scale と非重複を検証した。`boundary_lattice_assisted` は独立に確認できた2面の等間隔格子から、部分観測の**ちょうど1面**を補助する。追加位置でも意味線・等間隔・残差を fit と holdout の両方で確認する。B01 は32視点で候補を選び、保留40視点は最終確認にのみ使用した。[探索の経緯と計数](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/reports/20260829-b01-b03-alignment.md) · [PR #836](https://github.com/Motoki0705/tennis-lab/pull/836)

B00 は論文同梱の配置（32 fit / 16 holdout）。B01〜B03 は #836 の試行（それぞれ32 fit / 40 holdout）です。

| シーン | 面数 | scale（NHT単位/m） |
|---|---:|---:|
| B00 | 2 | 0.06984 |
| B01 | 3 | 0.05667 |
| B02 | 1 | 0.06489 |
| B03 | 1 | 0.06294 |

| シーン | 説明した重み付き証拠 | holdout 線 RMS（m） |
|---|---:|---:|
| B00 | — | 0.105 / 0.130 |
| B01 | 60.91% | 0.186 / 0.171 / 0.166 |
| B02 | 96.49% | 0.111 |
| B03 | 97.36% | 0.121 |

B00 の保存配置は自動受理されました。重み付き証拠は同じ定義の集約値が未掲載です。B01 は3面が受理され、第3コートに境界格子補助を使いました。B02 と B03 は1面ずつ受理されました。

PR #836 の holdout RMS は約0.111〜0.186 m。RMS は選択された線対応の残差で、独立した測量値はない。表の B01〜B03 は実施報告の試行で、後日の公開データが参照する配置とは版が異なる。例として、下記 v3 公開時の B01 は既存手動配置を再利用した。[B00 保存値](https://github.com/Motoki0705/tennis-lab/blob/main/paper/court_robustness/evidence/scene_sources/B00.json) · [B01〜B03 実測](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/reports/20260829-b01-b03-alignment.md#11-最終結果) · [公開時の各シーンの来歴](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_detection/000007-group-court-b00-b03-canonical-sfm.md)

#878 では、撮影 RGB から **NHT が同じ公開カメラで描画した RGB** へ検出入力を変更した。B00 の48視点で、撮影画像と描画画像の平均絶対画素差を視点ごとに求めた中央値は **4.271/255**。検出 RGB と地面投影は同じカメラ姿勢・内部パラメータ・解像度・アライメント前の NHT 座標に結び付く。現行の `production.yaml` は `b863df1f01f0.ckpt` に統一し、原画全体の native LINE 確率を投影する。複数面の証拠を保つため、単一コート H への描き直しは行わない。[NHT 入力の実測（syn:000011）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/synthetic_data_generation/000011-run-i878-b00-rendered-line-projection.md) · [production 設定](https://github.com/Motoki0705/tennis-lab/blob/main/src/synthetic_data_generation/configs/alignment/production.yaml) · [共通モデルと配備来歴](Court-Model-Evolution-and-Backbones)

## 2. SfM 外周制約と Canonical Dataset v3

B01 の無制約計画では **3,769/4,800** 視点が、撮影カメラが支持する XY 凸包を外れた。`sfm_bounded` は軌道全体を凸包の半平面で制約し、半径を撮影半径の分位点でも抑える。円・楕円・長方形・スーパー楕円の4形状を扱い、高さは別設定。B01 では HFOV を45〜90°に広げると幾何採用率が88.1%から91.8%へ上がった。1 m の XY セルを基準に形状のバランスと未使用セルを考慮した選択は、占有セルを **747 → 1,124** に広げた。形状を増やすだけの案は **632** セルで棄却した。[SfM 制約（court:000009）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_detection/000009-run-b01-court-sfm-bounds.md) · [HFOV（court:000010）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_detection/000010-run-b01-court-sfm-bounds-full.md) · [セル選択（court:000012）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_detection/000012-run-b01-court-shapes-balanced.md) · [形状のみ（court:000013）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_detection/000013-run-b01-court-shapes-only.md)

B02 はコート中心に対する撮影範囲が非対称で、広角化して枚数が増えてもコート全体が写る候補がなかった。`sfm_complex_center_on_hull=true` で複合軌道中心だけを凸包の頂点平均に移し、広い側を利用した。個別コートの軌道中心と注視点はコート幾何に従う。途中には混在 GPU での tinycudann の非対応アーキテクチャ選択、実行中のコード更新での設定クラス不一致も起き、実行時の GPU とコード版を固定する根拠になった。[B02 の失敗と対処（court:000021）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_detection/000021-run-court-b02-wide-no-full.md) · [B02 公開（court:000019）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_detection/000019-run-court-b02-canonical-sfm.md) · [GPU 混在（court:000011）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_detection/000011-run-b01-court-sfm-bounds-gpu-mismatch.md) · [コード混在（court:000014）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_detection/000014-run-court-b00-alignment-v14.md)

<details>
<summary>canonical v1〜v3 の交点と対象</summary>

- **canonical v1（旧形式）**。7クラス×物理2点。target は軌道グループ単位。
- **canonical v2（旧形式）**。14クラス×1点。カメラ側で Y 方向の near/far だけを入れ替え、left/right はコート local X。target はサンプル単位。
- **canonical v3（現行 Court 学習、`canonical_court_dataset_v3`）**。カメラが反対端なら `CAMERA_VIEW_HALF_TURN_INDEX` と同じ厳密な平面半回転 `Rz(π)` を点の順序とカメラ変換に共有する。target はサンプル単位。

</details>

v3 で左右は canonical 座標の X で決まり、正規化後も同じ物理点の投影 pixel と深度が一致する。Court 学習は1面を共有する `court_scope: target_court` を要求し、旧 v2 の14チャンネルは別の教師契約として扱う。カメラの local Y が中央の許容帯に入る視点は near/far 不定として棄却する。[教師の版と半回転](https://github.com/Motoki0705/tennis-lab/blob/main/src/synthetic_data_generation/dataset/court/README.md#corrected-v3-camera-view-algorithm) · [Court 学習の入力契約](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/court_detection/README.md#学習データ)

| シーン | コート数 | v3 採用枚数 | 採用率 |
| --- | ---: | ---: | ---: |
| B00 | 2 | 2,176 | 95.10% |
| B01 | 3 | 2,052 | 92.27% |
| B02 | 1 | 2,112 | 94.62% |
| B03 | 1 | 2,093 | 92.77% |
| **合計** | **7** | **8,433** |  |

正式公開 run（court:000007）の全採用位置は、撮影カメラの XY 凸包を5%拡大した境界から0.5 m以上内側だった。論文掲載時のデータは B02 が2,094枚で、全体は8,415枚。後続の学習集合や採用率を比較するときはデータ版を確認する。[正式公開の集計](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_detection/000007-group-court-b00-b03-canonical-sfm.md) · [論文の split 集計](https://github.com/Motoki0705/tennis-lab/blob/main/paper/court_robustness/report.tex) · [後続のスケーリング実験](Synthetic-Scaling-Diversity-and-Pair-Studies)

## 3. SfM の撮影区間による地面高さの差

保存した共通コート面を高さの基準とし、登録フレームを撮影順に前半・後半へ分けた。両期間で観測された **0.5 m の共通セル**ごとに地面高さの中央値を取り、後半−前半の差を集計した。[診断（syn:000023）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/synthetic_data_generation/000023-run-court-sfm-all-scenes-drift-20260920.md) · [論文の測定表](https://github.com/Motoki0705/tennis-lab/blob/main/paper/court_robustness/tables/sfm_drift.tex)

| シーン | 共通セル数 | 高さの差の中央値 |
|---|---:|---:|
| B00 | 617 | +8.8 mm |
| B01 | 246 | +0.9 mm |
| B02 | 69 | −13.8 mm |
| B03 | 6 | +15.5 mm |

B00 は後半の高さがやや高く、B01 はこの集計での差が小さく、B02 は後半の高さが低くなりました。B03 は後半の高さが高く、共通セルの少なさに留意が必要です。

初回の B00 だけの4区間診断では第3−第1区間が **+3.19 cm**（33セル）。区間と支持セルが異なるため数値の低下を補正効果に数えない。この観測は合成 GT の幾何に **1〜3 cm級の不確実性**がありうることを示す。独立な地面基準がなく、SfM の drift、地面の凹凸、特徴点・三角測量の誤差は分離できていない。B03 は支持が6セルで格子幅にも敏感。[初回 B00（syn:000022）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/synthetic_data_generation/000022-run-court-sfm-ground-drift-20260919.md)

## 4. B00 のクレー外観バリエーション

B00 の撮影画像を同じ外観参照に沿ってクレー風に編集し、元 SfM とカメラを固定して NHT を再学習した。同条件の Sunburst と Flare の画像編集では見た目に大差がなく、Flare は地面がより粒状で、単回応答も17.61秒と Sunburst の24.25秒より短かった。この比較では Flare を採択した。[画像編集の比較（syn:000012〜000014）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/synthetic_data_generation/000014-group-b00-clay-sunburst-flare-high-v1.md) · [外観派生の設定](https://github.com/Motoki0705/tennis-lab/blob/main/src/synthetic_data_generation/appearance/README.md)

**共通8視点の Flare 比較**

| 入力 / 学習 | PSNR（dB）↑ | SSIM ↑ | LPIPS ↓ |
|---|---:|---:|---:|
| 50枚 / 7k | 22.72 | 0.6527 | 0.2625 |
| 50枚 / 30k | 23.13 | 0.6247 | 0.2303 |
| 100枚 / 30k | **24.25** | **0.6588** | **0.1809** |

比較基準は50枚 / 7k。50枚 / 30k では PSNR・LPIPS が改善し、SSIM は低下して白線が薄くなりました。100枚 / 30k は共通集合で3指標とも最良でした。

100枚版には元の50枚を含み、同じ8視点の評価画像を比較した。100枚・30kで白線の再現が改善しても、編集画像の視点間不整合により近距離のネットのぼけや白線の細り・欠けは残った。元の未編集画像で同条件の対照は未実施で、元再構成の影響との切り分けは残る。[枚数とステップの比較（syn:000021）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/synthetic_data_generation/000021-group-b00-clay-flare-images-steps-v1.md) · [100枚 run（syn:000020）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/synthetic_data_generation/000020-run-b00-clay-flare-100-nht-30k-v1.md)

## 出典・関連ページ

- アライメントとデータ生成の全体仕様。 [`synthetic_data_generation/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/synthetic_data_generation/README.md)
- 教師データの仕様。 [`dataset/court/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/synthetic_data_generation/dataset/court/README.md)
- B01〜B03 の配置記録。 [`20260829-b01-b03-alignment.md`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/reports/20260829-b01-b03-alignment.md)
- コート検出の全体構成と年表。 [コート検出の概要と9フェーズ年表（Pillar II）](Court-Detection-Overview)
