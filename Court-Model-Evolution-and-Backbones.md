# コートモデル進化・SSL・DINOv3 バックボーン比較

コート検出は14交点の専用器から、交点・領域・白線・白線の種類とカメラ姿勢を推定する統合モデルへ発展しました。配備重みの根拠と、同条件で比較した DINOv3 の4サイズを記録します。

## 1. KP14・Line 専用器から4つの dense head と Pose へ

初代の階層型 `kp512` は、順序付き14交点（KP14）を推定し、コート座標系の復元に使った。3DGS の初期アライメントでは、コート全体が見える必要のある点ベースの手法が行き詰まり、Line 専用器の部分的な線も地面へ投影して使うようになった。実写・合成を混ぜた中間の LoRA モデルは KP・SEG・LINE とカメラ Pose を監視し、その後の統合モデルでは線の種類を区別する `semantic_line` が加わった。[初代 KP14](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_detection/000006-run-i621-court-kp512-resume-r4.md) · [Line 専用器の地面投影](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/synthetic_data_generation/000006-run-i618-b00-ground-line-court-fit-v1.md) · [中間モデルの構成](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_detection/000026-run-court-residual-wideline-pose-lora-b8-e20-s42-resume-e5-retry1.md)

```mermaid
---
config:
  flowchart:
    nodeSpacing: 8
    padding: 6
---
flowchart TD
    Image["RGB画像"] --> Backbone["DINOv3<br/>4段の特徴"]
    Backbone --> Projection["共通の幅へ<br/>そろえる"]
    Projection -->|最深段| Encoder["Transformer"]
    Projection -->|浅い3段| Decoder["DPTで4段を融合"]
    Encoder -->|最深段の特徴| Decoder
    Encoder -->|Pose query| Pose["カメラ位置<br/>回転・焦点距離"]
    Decoder --> KP["kp<br/>14交点"]
    Decoder --> SEG["seg<br/>コート領域"]
    Decoder --> LINE["line<br/>2値の線"]
    Decoder --> Semantic["semantic_line<br/>線の種類"]
```

既定の混合学習は各バッチを合成4枚・実画像4枚とする。4つの dense head が両方の画像で学習し、Pose は実画像の loss・指標をマスクして合成のカメラ教師だけを使う。現行学習では変換済みの KP14 から教師をオンザフライで作り、SEG と2種の線は8倍格子でサブピクセルの被覆率を求める。通常線7.5 cm・baseline 15 cm を用い、padding は背景にする。配備重みと過去の評価は当時のハード教師の契約を参照する。[モデル・教師の仕様](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/court_detection/README.md#モデルと教師) · [現行教師設定](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/court_detection/configs/data/processing/all.yaml)

- **配備 `b863df1f01f0.ckpt`**
  - 凍結 ViT-B/16 と Transformer 8層・幅768・12 heads。
  - DPT は512 chで、4 head とも residual depth 3（`multiscale_depth3`）。
  - 保存 `train_scales` は256/320/384/448/512、`val_short_side=512` で、旧ハード教師を使います。**採用中**の重みは保存構成で strict load します。
- **現行の `train.yaml` と `dinov3_dpt.yaml`**
  - 凍結 ViT-B/16 と Transformer 8層・幅1024・16 heads。
  - DPT は512 chで、4 head とも residual depth 2。
  - **現行の新規学習設定**の既定 `pose_safe` は長辺256で、サブピクセル被覆率教師を使います。
- **#983 の共通後段**
  - 凍結 S・S+・B・L と Transformer 8層・幅1024・16 heads。共通後段は128.6M学習パラメータ。
  - DPT は512 chで、4 head とも residual depth 2。
  - 4条件とも長辺512、サブピクセル被覆率教師。対照実験では出力ごとに最良サイズが異なりました。

幅が異なる backbone では段ごとに学習可能な1×1射影を使う。#983 の L は1024次元がそろうので Identity となる。128.6M は Transformer・DPT・head の共通部分で、射影と凍結 backbone のパラメータは別集計。[配備重みと一致する保存構成](https://github.com/Motoki0705/tennis-lab/blob/main/paper/court_robustness/evidence/checkpoint_config.json) · [現行の学習設定](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/court_detection/configs/train.yaml) · [#983 の条件](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/group-i983-court-dinov3-shared1024-s42/README.md)

## 2. Phase 1 — テニス画像での SSL と初代 KP512

- **#524 ドメイン特化 SSL**
  - Wikimedia のテニスコート画像で DINOv3 ViT-B/16 を LoRA で自己教師あり学習。LoRA をベース重みへマージして凍結し、同じ SEG 学習で `val/miou` は **0.517 → 0.800**。
  - SEG で効果を確認。
- **#621 階層型 KP14**
  - PR #613 の constrained-retry 可視性修正後、epoch 19 の保存状態から再開。旧 best 13.45 px から、再開後2 epoch の epoch 21 で `val/mean_dist` **2.23 px**。
  - 当時の初代モデルとして epoch 21 を採用（PR #623）。
- **#621 固定済み epoch 21 の比較**
  - 2,211件の再評価は **1.708886 px**。`tennis_clip` の手動参照への誤差は、epoch 17 の5.91 pxから **0.76 px**。
  - 当時の採用を支持する検証。改善要因の切り分けは未実施。

SSL の効果は、マージ後の重みだけを差し替えた凍結 SEG の比較で測った。KP512 では画面外へ出た点の可視性・教師の修正が寄与した可能性がある。[SSL の一連の実験（court:000001〜000005）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_detection/000005-group-i524-dinov3-ssl-court.md) · [KP512 の再開と比較（court:000006）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_detection/000006-run-i621-court-kp512-resume-r4.md)

> [!WARNING]
> KP512 当時の `test_dataloader` は `data_val.json` を読んでいた。記録名が `test/mean_dist` の1.708886 pxは **validation の再評価値**。2.23 px は同じ epoch を選んだ際の学習中の監視値。[評価の注記](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_detection/000006-run-i621-court-kp512-resume-r4.md#メトリクスの解釈)

## 3. Phase 4 — LoRA depth 2 から凍結 multiscale depth 3 へ

- **#867 の LoRA 混合学習、旧構成から residual depth 2 へ**
  - KP平均 **15.01 → 3.44 px**、LINE Dice **0.461 → 0.542**。SEG mIoU **0.859 → 0.802**、Pose 再投影 **6.51 → 15.82 px**。
  - 部分成功。head、線幅、Pose 監視を同時変更。
- **旧配備 `dd3a39…`、Meiji `clip_000` 全画面**
  - 3カメラがそろう校正フレーム **0/1,010**。cam0 の frame 0 raw KP は手動点から平均701.36 px。
  - 旧配備を交代。
- **`b863df1f01f0.ckpt` と画像ベースの領域探索**
  - 3カメラ×1,010の **全3,030フレーム**で KP14 が画像内有効、先頭フレームの校正も成功。手動点に対するカメラ別平均 **8.37〜13.13 px**。
  - **現行配備を採用**。同一クリップの静的手動参照で確認。

#867 の指標は学習終端の epoch 19 の test。Pose loss で選んだ旧配備用の epoch 17 とは評価時点が異なる。Meiji の改善は重み・入力解像度・crop が同時に変わった結果で、個別の効果は未分離。領域探索と先頭フレーム推論への移行は [幾何後処理・動画共有](Court-Geometry-Postprocessing-and-Video-Shared) を参照。[LoRA 基準（court:000025）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_detection/000025-run-court-mixed-pose-lora-b8-e20-s42.md) · [#867（court:000026）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_detection/000026-run-court-residual-wideline-pose-lora-b8-e20-s42-resume-e5-retry1.md) · [Meiji 旧配備](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000003-run-tennis-scene-cleanup-meiji-court-model-20260922.md) · [領域探索（court:000032）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_detection/000032-run-court-meiji-model-only-regions-20260922.md) · [全フレーム結果](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000004-run-tennis-scene-meiji-court-regions-dino-block-20260922.md)

> [!IMPORTANT]
> `b863df1f01f0.ckpt` を学習した run は knowledge の Court ノードに未登録。保存された混合学習の設定・実行来歴は論文の evidence にあり、#1031 の定性保存検証では実重みの strict load と旧ハード教師の復元を確認した。論文の旧推論が期待した重み `e11b494366a2…` と現物は、構成・出力契約・epoch/step が一致してもバイト列が異なる。配備重みの独立 held-out 精度は未確立。[学習時の記録](https://github.com/Motoki0705/tennis-lab/blob/main/paper/court_robustness/evidence/training_provenance.json) · [現物照合](https://github.com/Motoki0705/tennis-lab/blob/main/paper/court_robustness/evidence/checks.json) · [#1031 の検証（court:000035）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_detection/000035-run-i1031-court-ckpt-qualitative-20261008b.md)

## 4. Phase 5 — #983 の凍結 DINOv3 サイズ比較と L4 診断

合成 B00〜B03 と実画像の4:4バッチ、共通後段の初期値、seed 42、長辺512、20 epoch を固定した。合成 test を見る前に `val/loss` 最小の保存重みを選び、4サイズとも結果として **epoch 17 / step 29,844** になった。KP と再投影の px は長辺512に変換したモデル入力座標。実画像 val は選択にも用いた集合で、Pose の教師は合成だけにある。[比較条件（court:000044）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_detection/000044-group-i983-court-dinov3-shared1024-s42.md)

**Synthetic test（886枚）**

**合成の KP・SEG**

| DINOv3 | KP 平均（px）↓ | SEG mIoU ↑ |
| --- | ---: | ---: |
| S | 4.035 | 0.9494 |
| S+ | 4.127 | 0.9494 |
| B | **3.986** | **0.9521** |
| L | 4.488 | 0.9515 |

**合成の LINE**

| DINOv3 | LINE Dice ↑ | semantic LINE mIoU ↑ |
| --- | ---: | ---: |
| S | 0.6371 | 0.4482 |
| S+ | 0.6443 | 0.4550 |
| B | 0.6447 | 0.4591 |
| L | **0.6501** | **0.4619** |

**Pose の再投影と位置**

| DINOv3 | 再投影（px）↓ | 位置（m）↓ |
| --- | ---: | ---: |
| S | 184.28 | 0.672 |
| S+ | 14.255 | 0.680 |
| B | 11.091 | 0.572 |
| L | **9.580** | **0.528** |

**Pose の回転と焦点**

| DINOv3 | 回転（°）↓ | 焦点相対誤差 ↓ |
| --- | ---: | ---: |
| S | 2.491 | 6.24% |
| S+ | 2.326 | 6.44% |
| B | **1.756** | 6.22% |
| L | 1.776 | **5.47%** |

**結果の読み方**

- **S**。Pose平均を2点の外れ値が支配。
- **S+**。比較条件・速度診断に使用。
- **B**。合成 KP・SEG・回転で最良。
- **L**。合成 LINE 系と再投影・並進・焦点で最良。

**Real val（2,211枚）**

**実画像の KP・SEG**

| DINOv3 | KP 平均（px）↓ | SEG mIoU ↑ |
| --- | ---: | ---: |
| S | 1.34646 | 0.96959 |
| S+ | **1.34260** | 0.96957 |
| B | 1.34265 | 0.96975 |
| L | 1.36751 | **0.97011** |

**実画像の LINE**

| DINOv3 | LINE Dice ↑ | semantic LINE mIoU ↑ |
| --- | ---: | ---: |
| S | 0.705336 | 0.484466 |
| S+ | 0.705545 | 0.484569 |
| B | 0.706100 | 0.484282 |
| L | **0.707917** | **0.485927** |

**結果の読み方**

- **S**。4条件の差は小さい。
- **S+**。KPはBとほぼ同等。
- **B**。KPはS+とほぼ同等。
- **L**。SEG・LINE系は最良、KP差は小さい。

実画像の KP 平均は **1.343〜1.368 px**。S の合成 Pose は、`B01:court-sample-002077` の深度無効2点が誤差総和の **91.65%** を占め、有効点だけの補足平均は **15.39 px**。表は全可視点で集計した公式値を用いた。1 seed の観測であり、L は VM 消失後に保存状態から再開した。配備変更には至っていない。[全指標・定性パネル](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/group-i983-court-dinov3-shared1024-s42/comparison/comparison.md) · [S の点別診断（court:000038）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_detection/000038-run-i983-court-dinov3-s-s42.md)

**S+・Colab L4 の短時間診断**

| batch | 画像/秒 | peak allocated VRAM（GB） | 秒/step |
|---:|---:|---:|---:|
| 8 | 10.06 | 9.1 | 0.7953 |
| 16 | 10.36 | 16.2 | 1.5438 |

batch 8 が4サイズ比較の固定条件です。batch 16 の動作を確認し処理量は **+3.03%** でした。比較は batch 8 を維持しました。

学習入力は VM へ取得済みで、batch 8 の32 step 診断ではデータ待ち約0.42 ms、転送約15.95 msに対し、**学習可能な共通後段の backward が約517 ms/step**。長時間ジョブではこれに加え、checkpoint 保存と Drive 同期が学習プロセスをブロックする。S+ の last 20回と validation 6世代から、公開データ量は **約43 GB/run と概算**された。転送実測量・待ち時間の内訳は未計測。[短時間診断（court:000040〜000042）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_detection/000042-group-i983-court-throughput-s42.md) · [本学習の所要時間記録](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/group-i983-court-throughput-s42/training-wall-time.json)

## 出典・関連ページ

- モデル・学習データ・推論の仕様。 [`court_detection/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/court_detection/README.md)
- 現行モデルの構成。 [`dinov3_dpt.yaml`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/court_detection/configs/model/dinov3_dpt.yaml)
- 配備 checkpoint の台帳。 [`deployments.yaml`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/registry/deployments.yaml)
- コート検出の全体構成と年表。 [コート検出の概要と9フェーズ年表（Pillar II）](Court-Detection-Overview)
