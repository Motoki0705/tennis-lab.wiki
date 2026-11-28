# 長系列 720p 5ch・X3D/CSN・mHC・MSDA 探索

720p 長系列の `RGB+MDD` 入力は、RGB に 2ch の MDD（時系列の動き差分）を足した 5ch。共通 validation で `query-T64` は平均誤差の基準、`X3D/CSN＋DPT T32` は存在判定を含む scene の明示選択肢になった。標準の `pipeline.yaml` は短系列の i935 を使う。[学習系譜](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/summary.md#ball-detection) · [scene 設定](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/configs/pipeline_x3d_dpt.yaml)

## #986 の 720p 5ch 化と学習 I/O

CPU で JPEG 復号と MDD を行う初期の 720p T32 診断は、条件により **0.57〜1.85 窓/s** だった。まず RGB を GPU へ渡し、固定 FP32 の MDD をモデル内で作り、学習計算を BF16 と `torch.compile` で実行した。次に nvJPEG 復号を先読みしたが、1,020窓の試行では初出 clip の reader 待ちが再発した。[CPU 入力の初期比較](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000024-run-i986-query-gpu-reader-20261008.md) · [GPU MDD と compile](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000029-run-i986-native-rgb-compile-20261009.md) · [長い試行での待ち](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000039-run-i986-nvjpeg-long-reader-20261009.md)

mmap で遅かった8窓を同順で調べると、初回読込で major page fault が集中した。必要な JPEG 範囲だけを `preadv` で最終 buffer に読む方式へ変え、初回の壁時間を **0.175 s → 0.044 s** に減らした。nvJPEG・`preadv`・batch 1・8 workers・prefetch 4 の組合せは、初回12窓を除く1,008更新で **14.7 窓/s**、CPU reader 待ち平均0.270 ms（約 **0.4%**）だった。選んだ8窓での初回読込と長時間試行での定常処理は別の計測である。[`preadv` の対照](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000041-run-i986-reader-pread-20261009.md) · [1,020窓の実測](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000043-run-i986-pread-prefetch-long-20261009.md)

先読みの画像バッファは stream の依存関係を fence で保護し、入力の CPU 整合性検査を CUDA state 作成前に移した。実 CLI で学習・保存・再開・別プロセス評価を確認したが、旧本学習で観測された CUDA エラーの原因は確定していない。[最終 I/O 設定の CLI 確認](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000044-run-i986-final-pread-cli-20261009.md) · [fence 付きの試走](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000051-run-i986-fenced-startup-cli-20261009.md)

## DPT 事前学習から Query へ転換した理由

`#986` の scratch query-only は Full validation の平均位置誤差が約 **237 px** に停滞した。`#1050` では空間 heatmap を出す DPT を用いて ConvNeXt V2 系の encoder を先に学習し、`#1049` で encoder を転送して query decoder を学習した。通常評価は改善したものの、カメラ変換、frame 間隔の拡大、遮蔽への弱さが残った。[scratch の結果](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000052-run-i986-query-main-s42-nvjpeg-v2.md) · [DPT 事前学習](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000059-run-i1050-convnext-v2-pretrain-s42.md)

```mermaid
flowchart TD
    Scratch["#986 scratch query-only"] -->|"停滞を受けて転換"| DPT["#1050 DPT で encoder を<br/>事前学習"]
    DPT -->|"encoder を転送"| Query["#1049 query decoder を<br/>学習"]
    Query --> Scores["Clean と Stress を<br/>別々に採点"]
```

- **Clean。** 通常評価の平均位置誤差は Common（56 clips）で **13.49 px**、Full（190 clips・155,080 frame/FPS）で **15.38 px**。2段階学習の研究結果。
- **Camera Stress。** 変換後に画面外となる GT を除いた Full 154,977 frame/FPS では **32.21 px**、Full の 1/4 FPS 層は **41.11 px**。Common は 30.63 px。頑健性の要件は未達。
- **合成遮蔽が球に重なった点。** Full の9,204 frame/FPS では **32.94 px**。Common の値は記載なし。裾の弱さが確認され、自然遮蔽への一般化は未確認。

この評価は旧 720p T32 manifest の位置教師枠を使い、元 FPS・1/2・1/4 FPS のそれぞれで重複を除いた後、FPS 別の平均に等しい重みを置く。Common は pose 側と照合できる部分集合で、検出器の入力は RGB＋MDD。`#1514` 以降の全フレーム教師とは分母・教師枠が異なる。`#1231` の3段 hybrid は原評価 JSON・重みを回収できず、issue 報告値だけが残るため順位付けから外した。[#1049 の評価条件](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000060-run-i1049-convnext-query-posttrain-s42.md) · [#1231 の原成果物の探索](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000092-run-i1231-hybrid-720p-e333-20261018.md)

## 全フレーム共通 validation の比較

共通データは195 clips・128,668 owner frame。各表の位置指標は **85,473 observed** の元画像 px で計算し、存在判定には別に **31,885 absent** を使う。DPT の位置誤差は存在閾値で棄却した observed も含む。座標を直接回帰する query には presence head がなく、FPR/FNR は得られない。表は seed 42 の validation で、独立 Test は [配布・採点が未完](Ball-Datasets-Annotation-and-Test-Contracts)。[母数と指標](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000068-run-ball-sequential-length-20261025.md)

### DPT の共通事前学習と T64 の追加学習

| DPT | 平均 / 中央値 / P95（px） | ≤20 px |
|---|---:|---:|
| ConvNeXt T32 | 42.58 / 12.26 / 248.14 | 84.03% |
| ConvNeXt T64 | 36.56 / 12.24 / 183.20 | 86.58% |
| X3D T32 | 34.43 / 8.87 / 170.75 | 86.14% |

- **ConvNeXt T32（#1514）。** 10k の共通事前学習として使用した。 [逐次比較](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000068-run-ball-sequential-length-20261025.md)
- **ConvNeXt T64（#1514）。** 同じ DPT を T64 で追加6k 学習した。旧4条件で20 px 以内率が最高だったが、既定切替は見送った。 [逐次比較](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000068-run-ball-sequential-length-20261025.md)
- **X3D T32（#1675）。** `x3d_csn` の共通 DPT を10k 学習し、`pipeline_x3d_dpt.yaml` の opt-in に採用した。 [X3D DPT の評価](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000070-run-ball-capacity-common-dpt-s42-20261103.md)

### #1514 の ConvNeXt＋1query と系列長

| query の終端 | 平均 / 中央値 / P95（px） | ≤20 px |
|---|---:|---:|
| T32 6k | 42.99 / 24.20 / 136.21 | 30.64% |
| T32 6k → T64 6k | 28.20 / 7.66 / 116.89 | 76.29% |

T32 は複数 FPS 層で中央値が大きく、方向性のある系統ずれかは未解明。 [FPS 別の診断](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000068-run-ball-sequential-length-20261025.md)

T64 を位置精度の研究基準とした。20 px 以内率は DPT T64 より低く、presence head もない。 [基準結果](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000068-run-ball-sequential-length-20261025.md)

### #1675 と #1899 の query 12k 終端

| 12k 条件 | 平均 / 中央値 / P95（px） | ≤20 px |
|---|---:|---:|
| #1675 X3D 最良 | 32.48 / 9.01 / 149.47 | 75.59% |
| #1899 ConvNeXt 4query | 36.42 / 7.56 / 199.29 | 75.30% |
| #1899 X3D 1query | 33.98 / 10.72 / 145.59 | 72.42% |
| #1899 ConvNeXt 1query | 28.53 / 7.65 / 120.72 | 76.17% |

12k の各条件は採用を見送った。#1675 の容量7条件はすべて6k時点より平均が下がったが、旧基準には届かなかった。#1899 でも旧基準の平均28.20 px を更新しなかった。

<details>
<summary>12k の学習条件と見送り理由</summary>

- **#1675 X3D＋4query/mHC。** 容量7条件の平均は **32.48〜35.38 px**。最良平均は `d512-l8` で、表にはその条件の各指標を掲載した。12層・24層は保留。 [7容量の6k→12k](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000088-group-i1675-capacity-12k-s42.md)
- **#1899 ConvNeXt＋4query/mHC（T32→T64）。** query 数と mHC を同時に変更し、裾が悪化した。 [統制比較](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000094-group-i1899-controlled-query-ablation-s42.md)
- **#1899 X3D＋1query（T32→T64）。** 事前学習込みで CNN を入れ替え、退行した。 [統制比較](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000094-group-i1899-controlled-query-ablation-s42.md)
- **#1899 ConvNeXt＋1query（T64→T64）。** L4→RTX 5060 Ti への移管を含む。 [終端結果](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000093-run-i1899-convnext-1query-t64-t64-s42-12k.md)

</details>

### #1859 の MSDA＋cross-attention

| T1 の query | 平均 / 中央値 / P95（px） | ≤20 px |
|---|---:|---:|
| 6k | 43.17 / 15.86 / 196.94 | 60.59% |
| 12k | 35.34 / 8.94 / 176.74 | 74.19% |

T1 は6kから12kの途中で RTX 5060 Ti へ移管した。これは途中結果で、C3 の再開後の終端と5条件の統合比較は未確認。 [T1 前半](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000091-run-i1859-t1-front-t64-s42-6k.md) · [移管と終端記録](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000096-run-ball-arch-desktop-20261113.md)

`#1859` には学習前の L4 効率計測もある。CNN の高・低解像度段を組み替えた C2 は、対照 C0 の `4.265 ms/frame` を `3.308 ms/frame` に短縮（**−22.4%**）。MSDA は4 level が実形状で OOM、3 level の T1/T2 は全層 cross-attention に対し更新時間が **1.96倍 / 1.95倍**。この速度測定に validation の採点はなく、表中の学習済みモデルの精度とは別の根拠である。ローカル移管では T1/T2 に限り activation checkpointing を追加した。[L4 効率実測](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000079-run-ball-arch-efficiency-s42-20261111.md) · [ローカル移管](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000096-run-ball-arch-desktop-20261113.md)

## 明示 opt-in と BF16 の受入範囲

子 `#2151` は `ball_detection.model_type=x3d_csn_dpt` を明示する `pipeline_x3d_dpt.yaml` を接続した。5ch・720×1280・T32・stride 16・BF16・`compile_mode=default` を使い、必要に応じて末尾に窓を追加する。存在閾値は固定 validation で FPR と FNR の和を 2 で割った値を最小化した **0.5380124**。位置誤差の20 px 条件は不在判定の閾値較正に使っていない。[明示 profile](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/configs/pipeline_x3d_dpt.yaml) · [scene 接続と閾値較正](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000043-run-scene-x3d-dpt-20261116.md)

- **実動画の接続確認。** `meiji_4cam/video_000/clip_000` で `cam1–3` を明示した回は i935 が `court_side_ambiguous_margin` で停止し、X3D は **123/356 frame** の有効3Dを出した。通常の4カメラ構成は両モデルとも court 推定で停止した。別の固定幾何 replay では i935 も113/356 frame を復元した。いずれも独立した3D正解は使っていない。[実動画と固定幾何の比較](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000043-run-scene-x3d-dpt-20261116.md)
- **`video_shared` の side 判定。** 固定コートと X3D の観測を使う `meiji_4cam/video_000` では、単独判定で採用51 clip・margin 不足18 clip。全 clip の観測を共有すると margin `0.2673` で `cam2/3` の half-turn を選び、**69/69 clip** の `court_side` が通った。この計数は side 工程の完了範囲である。[69 clip の照合](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/court_side/000007-run-court-side-video-shared-20261118.md)
- **学習時 validation との数値差。** L4 の保存履歴と scene 側の BF16 で5/104 frame が事前許容を超え、座標成分の最大差は **16.38 px** だった。同一 GPU 上の参照実装とは FP32 で一致した。2026-11-16 に人間が明示 profile の移植を現状の証拠で受け入れ、元の許容と不合格結果は記録に残した。[#2150 の受入判断](https://github.com/Motoki0705/tennis-lab/issues/2150#issuecomment-6907003882) · [比較の内訳](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000043-run-scene-x3d-dpt-20261116.md)
- **`video_batch` は別の比較。** `#1751` の共有 runtime では BF16 Ball の物理量基準を改訂して受け入れた。一方、`#1752` の `clip_027` の単一入口と一括入口の厳密照合では最終 scene の29配列と主ボール点が一致したが、heatmap・patch・候補座標の **補助9配列** が既存許容を超えた。[共有 runtime の受入](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000052-run-i1751-runtime-gpu-a5.md) · [単一・一括入口の照合](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000065-run-i1752-shared-fp16-reference-20261118.md)

[全フレーム教師と独立 Test の契約](Ball-Datasets-Annotation-and-Test-Contracts) · [既定の短系列検出器](Ball-2D-Detector-Baseline-and-Domain-Adaptation) · [固定カメラの動画共有](Court-Geometry-Postprocessing-and-Video-Shared)

## 出典・関連ページ

- [`ball_detection/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/ball_detection/README.md)
- [`MDD モデル`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/ball_detection/models/mdd/README.md)
- [`pipeline_x3d_dpt.yaml`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/configs/pipeline_x3d_dpt.yaml)
- [`knowledge/summary.md`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/summary.md)
- [ボール検出・再構成の評価契約マップ](Ball-Detection-Overview)
