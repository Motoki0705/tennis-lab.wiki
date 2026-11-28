# 2Dボール検出ベースラインと明治ドメイン適応

標準の `pipeline.yaml` は `conv_next_unet` と `i935-mixed-ft-s42-epoch09.ckpt` を使用する。入力は 288×512 の RGB から作る 2ch MDD、T=8、stride 4、FP32。保存された ImageNet 正規化をモデル入出力の境界で一度適用し、native heatmap 上でサブピクセル復号する。配備履歴を追うと、TrackNet の確定検出 F1、明治での候補 recall、下流の幾何が判断材料になった時期が異なる。[標準設定](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/configs/pipeline.yaml) · [採用台帳](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/registry/deployments.yaml)

## 初期バックボーン探索と Web 混合

- **#551 凍結 DINOv3 ViT-B/16＋3軸 RoPE。** 旧 Lightning の TrackNet test で、F1 は T=1 が `0.080`、T=3 が `0.094`。時系列入力で小幅に改善したが、loss が収束してもピーク検出が弱く、採用を見送った。採点件数は集約ノードに未記載。 [#551 実験群](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000003-group-i551-dinov3-rope.md)
- **#579 Webmix 段階学習。** 同系列の固定 TrackNet test で、F1 は T=1 が `0 → 0.035`、TrackNet 単独の可変 T が `0.106`、多フレーム Web 混合が `0.048`。単フレームの退化から脱した後、Web 混合で退行したため採用を見送った。採点件数は集約ノードに未記載。 [#579 実験群](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000004-group-i579-staged.md)

#579 ではデータ源、系列長、追加 epoch 数が段階により変わる。段階ごとの結果は、Web データや可変 T の効果を単独で測った値には使えない。[4段階の条件](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000004-group-i579-staged.md)

## `conv_next_unet` とサブピクセル精密化

入力 288×512 に対し heatmap は 72×128。旧方式では原画像に戻した格子間隔が約 10 px で、4 px の照合半径に対して丸め誤差が大きかった。`subpixel_refine` はピークと近傍を使う log-parabolic 補正で、格子内の位置を復元する。`ft-e13` ではこの復号に加え、追加学習と `val/f1` による checkpoint 選択を行った。[精密化と学習の記録](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000009-run-i618-convnext-v2-ft.md)

### #618 の旧重みと復号条件

- **旧 ConvNeXt の legacy 復号。** TrackNet test の公表値は F1 `0.4111`。288×512 に拡大、NMS 9、subpixel 無効の旧基準で、格子の量子化が律速だった。 [旧評価と復号条件](https://github.com/Motoki0705/tennis-lab/issues/618#issuecomment-4903616792)
- **同じ旧重み＋`subpixel_refine`。** TrackNet test を native 72×128、NMS 3、subpixel 有効で再評価し、F1 は `0.5764`。重みを替える前に復号を改善し、採用した。 [native 比較](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000009-run-i618-convnext-v2-ft.md)

### #618 の TrackNet game10 と実動画での配備判断

game10 の native 採点は 4,168 frame のうち負例 114、照合半径は原画像の 4 px。一致時平均距離の分母は各条件で照合が成立した検出。配備判断には別途 `tennis_clip` の観測を用いた。

- **`ft-e13`。** game10 は F1 **`0.7218`**、P `0.7357`、R `0.7084`、一致時平均距離 `2.18 px`。実動画 811 frame の coverage が 648/811 → 746/811（79.9% → 92.0%）に増え、テレポートも解消したため当時の配備に採用した。 [実動画の測定](https://github.com/Motoki0705/tennis-lab/issues/618#issuecomment-4903616792) · [game10 再現](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000011-run-i618-3dgs-blcs-real-baseline-v1.md)
- **scratch ep25。** `ft-e13` と同じ native 採点で F1 **`0.7692`**、一致時平均距離 `2.01 px`。640×360 の実動画 `tennis_clip` では coverage が 91.1% に低下し、179.9 px のテレポートが1件発生したため棄却した。 [scratch の判定](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000010-run-i618-convnext-v2-scratch.md)

配備の判断には、offline F1 に加えて実動画で観測が続く割合と、大きく飛ぶ誤検出を使う。`ft-e13` を採用した根拠は、この2点での実動画の安定性にある。[採否の原則](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/summary.md#ball-detection)

## 3DGS×BLCS 合成窓の混合率

合成処置では、訓練予算を維持したまま実窓の一部を 3DGS 背景と BLCS の球軌道から作った窓へ置換した。比較は seed 731 の TrackNet game9 validation（元 split は3,040 frame、負例60）で、表の F1 は同じ学習 loop で集計した。配備重みの固定 manifest による再採点は別の集計である。[固定データの内訳](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000011-run-i618-3dgs-blcs-real-baseline-v1.md) · [集計方式の違い](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000015-run-i618-3dgs-blcs-v1-control-s731.md)

| 訓練窓の配合 | best val F1 | 統制との差 |
|---|---:|---:|
| 実データのみ | 0.6729 | — |
| 合成 1/6 | 0.6631 | −0.0098 |
| 合成 1/12 | 0.6914 | +0.0185 |

- 実データのみを統制に採用した。 [統制](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000013-run-i618-3dgs-blcs-half-rate-v1-control-s731.md)
- 合成 1/6 は事前の qualification を通過せず棄却した。 [1/6 混合](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000016-run-i618-3dgs-blcs-v1-treatment-s731.md)
- 合成 1/12 は seed 731 の qualification を通過した。複数 seed と game10 の最終比較は未完。 [1/12 混合](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000014-run-i618-3dgs-blcs-half-rate-v1-treatment-s731.md)

## ImageNet 正規化の復元と明治での指標転換

`#934` に先立つ Meiji 3カメラの診断では、学習時の RGB 正規化が推論で欠落していた。checkpoint の正規化を復元すると、同じ公開サンプルで `cam0` の観測ラベル付き frame の欠測率が **84.1% → 62.5%** に下がった。修正後も大きな誤検出が残り、明治の実データを含む混合 FT を試した。[修正前](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000009-run-tennis-scene-meiji-raw-ball-baseline-20260923.md) · [修正後](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000010-run-tennis-scene-meiji-corrected-pipeline-20260923.md)

### #934 の混合 validation と Meiji holdout

- **候補選び。** TrackNet・Meiji・Chat の混合 validation 窓を epoch 選定に用い、閾値付き F1 `0.5665` の `ep0` を評価候補に選んだ。 [混合 FT の選定](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000021-run-i934-mixed-ft-s42-r6.md)
- **全 frame holdout。** Meiji `video_001` の 63 camera-clip / 36,006 frame（observed 28,806）では、`ft-e13` → `ep0` で recall は `44.49% → 68.00%`。score 0.5 以上の採用検出における p95 は元動画画素で **`346.08 → 386.30 px`** と悪化した。切替は見送り、`ft-e13` を既定に維持した。 [holdout の判定](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000022-run-i934-meiji-holdout-e0-r7.md)

### #935 の Meiji validation と候補 recall

- **保存重みの再採点。** Meiji `video_000` の単一 observed 球 23,007 frame で、距離 ≤20 元動画 px の閾値なし `recall@8` を取った。`ft-e13` **74.25%**、`e0` **86.96%**、#934 の `e11` **90.22%**。候補を残せる割合を次の選定指標に採用した。 [保存重みの再採点](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_refiner/000013-run-i935-val-candidate-recall-r15-20260929.md)
- **混合 FT の再学習。** 同じ Meiji 23,007 frame の BF16 validation で、完了した epoch から `recall@8` **90.84%（20,900 / 23,007）** の `e9` を選び、後日標準検出器に採用した。同 run の閾値付き F1 は別の母数である3 source 集計で、epoch 0 の約 0.565 から **0.475** へ低下した。 [epoch 選定](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_refiner/000014-run-i935-mixed-ft-val-recall-s42-r16-20260929.md) · [FP32 キャッシュで照合](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_refiner/000015-run-i935-evidence-mixed-e9-trainval-r17-20260930.md)

```mermaid
flowchart TD
    A["#934 混合 validation の F1<br/>ep0 を選定"] --> B["明治 holdout で誤差の裾が悪化"]
    B --> C["#935 明治 validation<br/>閾値なし recall@8 へ変更"]
    C --> D["再学習から e9 を選定"]
    D --> E["2026-10-01 人間の判断<br/>標準検出器に採用"]
```

`recall@8` は native heatmap の局所ピークの上位8候補に正解近傍がある割合。距離は元動画の画素で測り、複数窓に現れる frame は窓中心に最も近い予測を一度だけ数える。分母には未レビュー、推定、複数球、不在を含めない。候補の採りやすさを示す指標で、確定検出の閾値付き F1 や存在確率の較正とは別に読む。[候補 recall の現行仕様](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/ball_detection/README.md#毎epochの候補recallとcheckpoint)

## `clip_000` の反実仮想と既定採用

Meiji 3カメラの `clip_000` の同じ近似校正・既定 margin 0.15 で比較した。`cam0` の recall は observed 841 frame に対する 20 元動画 px 以内の一致率、p90 はそのうち予測もある frame で計算した。[診断の評価条件](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_side/000003-run-i964-clip000-side-diagnosis-r15-20261001.md)

| 入力 | `court_side` margin | `cam0` recall |
|---|---:|---:|
| 元 MP4（`ft-e13`） | 0.1185 | 0.2568（216/841） |
| 保存キャッシュ（`e9` top-1） | 0.4070 | 0.7895（664/841） |

- 元 MP4 の `ft-e13` は score/gate 適用後に margin 不足で停止した。予測がある frame の p90 は `312.7 px`。
- 保存キャッシュの `e9` top-1 は同じ score/gate で side 判定を通過し、採用判断を支えた。予測がある frame の p90 は `11.30 px`。

`ft-e13` は元 MP4 を直接縮小し窓間の最大 score を採用した。`e9` は中間 720p 縮小＋JPEG90 の保存キャッシュと窓中心優先を使った。重み・入力媒体・窓選択が異なるため、重みだけの効果や元動画での全 pipeline 完走まではこの比較から判定できない。2026-10-01 に人間が `e9` を既定とし、2D Refiner を含んだ元動画 Source B Gate は不合格の記録を保持した。[反実仮想の制約](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_side/000003-run-i964-clip000-side-diagnosis-r15-20261001.md) · [既定切替](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_refiner/000028-run-i935-confidence-r29-20261001.md)

> [!NOTE]
> 現行重みの選定・採用記録は、廃止済み研究トピック `knowledge/nodes/ball_refiner/` の `000014`・`000015`・`000028` にある。トピック廃止と検出器の配備状態は別々の台帳で確認できる。[採用台帳](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/registry/deployments.yaml) · [トピック登録簿](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/registry/tasks.yaml)

[Source B Gate と2D Refiner の経緯](Ball-Refiner-2D-Failure-and-3D-Transition) · [候補が3D評価でどこまで効くか](Ball-3D-Smoothing-and-Scene-Evaluation) · [別設定の長系列検出器](Ball-Long-Sequence-and-Architecture-Exploration)

## 出典・関連ページ

- [`ball_detection/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/ball_detection/README.md)
- [`pipeline.yaml`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/configs/pipeline.yaml)
- [`deployments.yaml`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/registry/deployments.yaml)
- [ボール検出・再構成の評価契約マップ](Ball-Detection-Overview)
