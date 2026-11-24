# 研究用3D推定モデル（PLCS・BLCS・SLCS）の現在地

| 項目 | 内容 |
|---|---|
| **想定読者** | 3D 推定の研究者、教師データ・実験指標・学習済み重みの適用範囲を調べる開発者 |
| **検索キーワード** | `PLCS`, `BLCS`, `SLCS`, `physical_v1`, `single_object`, `canonical pose`, `real_rgb_v1`, `rollout`, `camera_view_v2` |
| **正本ファイル** | [PLCS](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/plcs/README.md), [BLCS](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/blcs/README.md), [SLCS](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/slcs/README.md), [研究の現在の判断](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/summary.md), [実 RGB 総括](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/reports/slcs-real-rgb.md) |

> ← [Pillar VI: 研究モデル・基盤リファレンス入口へ戻る](Research-and-Infra-Overview)

---

## 標準パイプラインとの境界

> [!IMPORTANT]
> PLCS・BLCS・SLCS はいずれも標準 `tennis_scene` の外で動く研究モデルです。標準パイプラインは、各視点の2D観測を使ってカメラを校正し、人物の関節とボールを三角測量します。実 RGB SLCS の実験では、別の教師生成経路で PLCS・BLCS の推論を多視点幾何補正と組み合わせました。[標準パイプライン](Tennis-Scene-Pipeline-Overview)・[SLCS の教師生成と評価](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/reports/slcs-real-rgb.md)

| モデル | 視点と学習データ | 現行の契約と旧系統 | 到達点 | ノード数 |
|---|---|---|---|---:|
| PLCS | 複数視点。ACCAD/AMASS の SMPL-H モーションをコート上に配置して投影した合成観測 | `PLCSMultiViewAxialModel`、`single_object` / `physical_v1`。`multi_object`・tracking・axial reference・残差補正・broadcast 専用データ・`camera_view_v2` 専用データは廃止 | 位置・回転の最適な容量配分が分かれ、canonical pose の時間安定性が課題 | 123 |
| BLCS | 複数視点。物理シミュレーションで生成したボール軌道とカメラ投影 | `BLCSMultiViewAxialModel`、`single_object` / `physical_v1` と物理記録付き `blcs_generated_dataset_v3`。PLCS と同じ旧系統を廃止 | 段階的損失比較で直接座標は改善し、積分出力と窓境界は課題が残る | 68 |
| SLCS | 単眼の時間窓。実 RGB に対応する2D観測・画像特徴と疑似3D教師 | player / ball 同時推定。旧 v1 注釈レイアウトを廃止し、視点ごとの camera-view v2 座標契約を使用 | RGB の寄与を検証。欠損・裾誤差・速度スパイクへの頑健性と固定 test は未達 | 139 |

ノード数は、各トピックにある `run` と `group` の実ファイルを集計した計330件です。PLCS / BLCS が廃止した `camera_view_v2` 専用データと、SLCS が使う camera-view v2 の注釈・座標契約は別の対象です。現行設定での入力検証や重みの互換性は各タスクの README を参照してください。[PLCS](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/plcs/README.md)・[BLCS](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/blcs/README.md)・[SLCS](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/slcs/README.md)

```mermaid
flowchart LR
    PlayerViews["複数視点の人物 COCO17 とコート点"] --> PLCS["PLCS"] --> Player3D["単一選手の 3D 位置・yaw・任意の canonical pose"]
    BallViews["複数視点のボール UV とコート点"] --> BLCS["BLCS"] --> Ball3D["単一ボールの 3D 軌道・任意の速度"]
    SingleView["単眼の選手 pose・ボール UV・コート点"] --> SLCS["SLCS"] --> Scene3D["選手の 3D 位置・yaw とボールの 3D 時系列"]
    RGB["10フレーム間隔の DINOv3 トークン"] --> SLCS
```

## PLCS の位置・向き・姿勢

現行の `single_object` 生成では、ACCAD/AMASS の SMPL-H モーションを物理コートに置き、カメラ別の正規化 UV と可視性を生成します。保存するコート点は CourtKP20 で、通常の学習入力は先頭14点です。ワールド座標の COCO17 と root 位置・yaw から、canonical pose の教師を組み立てます。train の都度生成を使う場合も、val / test は固定 split です。[PLCS のデータ契約](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/plcs/README.md#データセットの体系)

### 位置と回転の Pareto 構造

`S` は各分岐、`H` は共有 trunk の深さです。#545 では、おおむね同じ容量の分配を振った後に、位置損失の重みと姿勢補助損失を変えました。下表は #545 と #560 の各比較における test 平均です。[容量配分の実験](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/plcs/000051-group-i545-trunk-allocation.md)・[loss・head の調整](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/plcs/000067-group-i545-loss-head-tuning.md)

| 比較 | 設定 | 位置誤差 | 回転誤差 |
|---|---|---:|---:|
| #545 の位置最良 | 完全分岐 `S=6/H=0 + auxoff + posw8` | **0.166 m** | 8.46° |
| #545 の回転最良 | `S=4/H=4 + posw4` | 0.258 m | **8.01°** |
| #560 の回転最良 | `S=5/H=2`、canonical head を外して回転の損失重みを強化 | 0.332 m | **7.54°** |

共有がある `S=4/H=4` では、補助損失を保ったまま `posw4` から `posw8` にすると回転誤差が 8.01° → 52.27° になりました。位置重みを変える実験では、回転も同時に比較します。上表の最良はそれぞれの実験系列内での結果です。[#560 の比較](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/plcs/000073-group-i560-nocanon-sweep.md)

### 姿勢・再投影と旧系統の証拠

| 比較 | 分かったことと残る検証 |
|---|---|
| [canonical temporal 分解 `000087`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/plcs/000087-run-plcs-canonical-temporal-decomp-beta01-noaug.md) | 固定姿勢成分と時間平均ゼロの動きに分け、100 test scene の時間平均を除いた相関は **0.795**。平均姿勢への退化を脱した。高周波成分の割合は予測 **0.391**、GT **0.069**。canonical だけを教師にした比較なので、位置・回転損失を併用した場合の精度は別に確かめる。 |
| [再投影 loss `000090`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/plcs/000090-group-plcs-multiview-axial-reprojection-loss-w1-v4-t128.md) | 同一 seed・4視点・128フレームの weight 0 / 1 比較で、平均位置は約1.386 → 1.353 m、平均角度は約66.97 → 63.60°。0.5 m 以内率と X 軸誤差には退行があり、重みと失敗層の検証が残る。 |
| [幾何残差補正 v2 `000111`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/plcs/000111-group-geometric-residual-v2.md) | 廃止した系統の実験。合成 test の平均位置は約0.156 → 0.120 m。Meiji の長すぎる骨も減ったが、同観測への平均再投影誤差は増え、実映像に独立した3D正解はなかった。 |
| 固定 track の Re-ID [学習 `000122`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/plcs/000122-run-plcs-fixed-track-reid-eager-e60-s42-20260924.md)・[再評価 `000123`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/plcs/000123-run-plcs-headless-reid-export-eval-20260925.md) | 廃止した追跡系統の実験。合成100 scene で、同じ embedding を保って真の track も落としていた補助 head を外すと、通常 matching の F1 は約0.854 → 0.964、人物 group 完全一致は33 → 77 scene。実映像への適用と head なしの再学習は未検証。 |

次に調べるのは、canonical の動きと相関を保ったまま jitter を抑え、位置・回転の教師を戻しても平均姿勢への退化を防げるかです。比較には同じ split・視点数・時間窓を使い、時間指標と位置・回転を併記します。[研究の現在の判断](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/summary.md)

## BLCS のボール軌道と物理損失

`blcs_generated_dataset_v3` は、時刻刻み・速度・スピン・力の場・イベントなどを保存する単一ボールの合成データです。生成時に記録状態の積分が保存軌道を再現することを検査します。物理教師は `loss=physics` の明示設定で損失側が使い、モデルにはコート点とボールの2D観測を渡します。再生成版で学習した `000043` は、合成 test の固定中心128フレーム窓で平均位置誤差 0.265211 m でした。[BLCS のデータと学習契約](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/blcs/README.md)・[v3 での再学習 `000043`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/blcs/000043-run-i1032-blcs-physics-v3-e200-s42.md)

### #1044 の段階的物理損失比較

各4,000更新の固定予算で、位置＋clean 再投影を主対照に、速度教師、同じ飛行区間での位置・速度 rollout、物理 head などを順に比較しました。val で選んだ候補 B の直接座標は、同じ合成 test 100 scene・35,704フレームの軌道 RMSE を3 seed 平均で **1.146 → 0.930 m** に下げました。方式選定に使った seed42 を除く確認 seed43/44 の平均は **1.199 → 1.021 m** です。学習期間と checkpoint が異なる `000043` の中心窓の平均位置誤差とは、評価対象も集約指標も異なります。[段階比較 `000068`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/blcs/000068-group-i1044-progressive-losses-u4000.md)

| 診断 | 結果と限界 |
|---|---|
| 層別と運動 | seed42 の128フレーム未満 clip と有効6視点、seed44 の全視点欠損フレームで退行。rollout 速度残差も3 seed とも増加した。 |
| ODE 積分 | 候補 B の予測した初期状態・場を正解のイベント区間で積分すると、3 seed の軌道 RMSE は約 **4.23〜4.34 m**。直接座標より誤差が大きく、予測イベント区間での積分にも課題が残る。 |
| 128フレーム非重複窓 | 連結した全長軌道の主対照では、同一飛行区間の窓またぎ差分が速度 SSE の **80.55%**、加速度 SSE の **93.87%** を占めた。各 stencil の0.64%、1.28%に集中しており、B でも78.39%、92.90%が窓またぎに残る。 |

窓ごとの位置や速度 head の良さだけでは継ぎ目の安定性を判断できません。次の比較候補は窓の重複・結合、同予算の長期比較、B にまとめて加えた項の切り分け、独立の実3D正解による検証です。[層別・窓境界診断と次の比較](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/blcs/000068-group-i1044-progressive-losses-u4000.md)

通常推論はモデル設定と state dict を厳密に復元し、学習用の loss・指標から独立しています。`physics_head` の指定がない既存の epoch189 重みは、`physics_head=false` を明示した `*-inference-v1.ckpt` に移行しました。固定した CPU 入力で移行前後の131 tensor と座標出力の一致を確認しています。[推論重みの移行 `000069`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/blcs/000069-run-blcs-inference-checkpoint-migration.md)

## SLCS の実 RGB・欠損比較

1サンプルは1カメラの時間窓です。同じフレーム内の entity attention と、各 entity の temporal attention を交互に使います。DINOv3 の patch token は10フレーム間隔で保持し、実フレーム番号の RoPE と cross-attention で情報を渡します。`real_rgb_v1` の比較は Meiji 56 clip と broadcast 5 clip で行い、同じ収録は同じ split に置きました。PLCS / BLCS と幾何補正などで作った疑似3D教師に対して、重複窓の出現単位で非加重の平均距離を測っています。[SLCS の入出力](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/slcs/README.md)・[実 RGB のデータと指標](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/reports/slcs-real-rgb.md)・[実験グループ `000009`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/slcs/000009-group-slcs-real-rgb.md)

固定 validation 343窓の基準モデルでは、full のボール平均 **2.5210 m** が、train 教師から求めた定数の **7.6922 m**、RGB 特徴を消した `no_rgb` の **2.6813 m** より小さくなりました。この比較条件で RGB の寄与が観測できました。一方、full の位置誤差 p95 は **7.6934 m**、最大予測速度は **481.77 m/s**（疑似教師の最大は63.94 m/s）で、誤差の裾と時系列スパイクが残っています。[全体版の基準評価 `000075`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/slcs/000075-run-slcs-full-real-rgb-no-ball-smooth-val-v3.md)

6施策の比較は同じ validation 窓で行いました。full は通常入力、gap は時間窓の中央でボール・全選手の2D観測を隠す条件です。最初の4施策の直接対照は全体基準（full / gap のボール平均 2.5210 / 3.0973 m）です。後の2施策は両側 TemporalContext の学習・入力処理をそれぞれ変えました。[施策別比較と採否](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/reports/slcs-real-rgb.md)

| 施策 | 変更 | full / gap のボール平均 [m] | 全体置換を見送った根拠 |
|---|---|---:|---|
| [`gap48`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/slcs/000069-run-slcs-full-real-rgb-gap48-val-v1.md) | 学習の連続欠損を最大24 → 48フレームへ延長 | 2.4544 / 2.8979 | 全体平均は改善。broadcast の full / gap で退行。 |
| [`velocity`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/slcs/000082-run-slcs-full-real-rgb-velocity-val-v2.md) | 隣接フレームの予測速度を教師に合わせる | 2.5475 / 3.1569 | full の最大速度は下がったが、位置平均と gap の欠損境界で退行。 |
| [`missing_ball_court`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/slcs/000071-run-slcs-full-real-rgb-missing-ball-court-val-v1.md) | 欠損ボール token にコート観測を加える | 2.5373 / 3.1814 | broadcast のボールは部分改善。全体のボール・選手と gap の境界で退行。 |
| [両側 `TemporalContext`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/slcs/000066-run-slcs-full-real-rgb-ball-temporal-context-val-v1.md) | 欠損の左右にある観測特徴を補間して渡す | 2.4899 / 2.8936 | ボール平均と境界が改善し、broadcast と選手で退行。 |
| [`DomainBalanced`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/slcs/000079-run-slcs-full-real-rgb-temporal-domain-balanced-val-v1.md) | TemporalContext の train 抽出頻度を domain 間で均衡化 | 2.4896 / 2.9157 | 選手の誤差は改善。ボールの裾・境界・RGB ありの振る舞いが退行。 |
| [`OneSidedContext`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/slcs/000077-run-slcs-full-real-rgb-one-sided-context-val-v1.md) | 非均衡 TemporalContext に片側だけ観測がある場合の特徴を追加 | 2.5318 / 2.9050 | 片側欠損の局所誤差は改善。ボール全体の平均と高速域の裾が退行。 |

`real_rgb_v1` の固定 test **239窓**は探索の選定から外し、validation で選定を閉じてから評価する計画です。現行の v2 注釈レイアウトでは Meiji `clip_000` を再生成し、3カメラの DINOv3 特徴を作り直して loader で48窓を読み戻せました。これは1 clip の入力契約の確認です。残る clip の v2 再生成、欠損・高速区間と domain 別の失敗に対する改善、複数 seed・未知会場での確認が残ります。[v2 の scene 再生成](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000023-run-i931-v2-dataset-meiji-one-clip-20260927.md)・[v2 の特徴抽出 `000139`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/slcs/000139-run-i931-v2-dataset-meiji-dino-precompute-20260927.md)・[実 RGB 総括](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/reports/slcs-real-rgb.md)
