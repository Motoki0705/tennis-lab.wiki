# `tennis_scene` 変遷史と推論最適化（FP16 / Batch / TensorRT）

`tennis_scene` は PLCS/BLCS を中心とした試作から、独立した幾何コンポーネントと `SceneResult v2` を使う構成へ移行しました。以降は FP16、モデルのロード分離、動画一括処理、TensorRT を順に検証しています。

固定ベンチマークでの代替モデルと半精度の比較結果は [人物モデル比較（#2492）](Person-Model-Comparison-Overview) を参照してください。

---

## 1. `tennis_scene` 74 ノードの 8 フェーズ年表

`knowledge/nodes/tennis_scene/` に蓄積された 74 ノードの変遷を、アーキテクチャ・精度・実行効率の転換点で 8 フェーズに整理します。

### Phase 1 — 旧 PLCS 時代と初期障害修正

2026-09-13〜23 · `000001`–`000013`

PLCS/BLCS 中心構成での DINO ABI 修正、ROI 5m→10m 拡張、Ball ImageNet 正規化漏れ修正。ニューラル対応付けが `side acc=0.50` / `ID acc=0.0079–0.0246` で破綻し、独立幾何への転換を決定。

### Phase 2 — Component Store ＆ `SceneResult v2`

2026-09-25〜27 · `#915`, `#931` · `000014`–`000025`

`declared_components_v1` で Immutable Component Store 確立、Court 先頭 frame 固定（`b863`）、`SceneResult v2` 誕生、`court_side` / `player_association` の初代 component 置換（bit 一致）。

### Phase 3 — 公開サンプル E2E ＆ クリーン導入検証

2026-10-16〜21 · `#1273`–`#1276` · `000026`–`000030`

公開 3 カメラ `clip_000` で標準パイプライン完走（clean install `1827.13s` / 標準 `1835.98s`、VRAM ピーク `4,928 MiB`、ディスク `~20.87 GB`）。Blender reveal・CLIP-ReID 重み一致・DINOv3 188 テンソル一致を確認。

### Phase 4 — ボール 3D 平滑化（LOESS）＆ 6 方式不採用

2026-10-26〜11-05 · `#1360`, `#1554`–`#1568` · `000031`–`000041`

`ball_points` v4 LOESS を導入（有効 3D `821→859/1010`, step p95 `0.688→0.412 m`）。凍結 `clip_000` LOVO で後処理 6 方式全 20+4 条件が baseline を上回れず、**2026-11-05 に baseline 維持決定**（詳細: [Ball 3D 平滑化・評価](Ball-3D-Smoothing-and-Scene-Evaluation)）。

### Phase 5 — X3D/CSN+DPT 接続 ＆ 長 clip 上限拡張

2026-11-16〜17 · `#2150`/`#2151`, `#1748` · `000042`–`000047`

`pipeline_x3d_dpt.yaml` を明示 opt-in として受入（BF16 許容差超過は数値保持）。DINO batch 推論（`B=4: 3.21 img/s`）。`frame_sampling.max_frames` を 1024→**2048** へ拡張（`clip_035` 1055 点で上限 4096 と完全一致）。

### Phase 6 — FP16 検証 ＆ `InferenceRuntime` 分離

2026-11-17〜18 · `#1750`–`#1756`, `#2238` · `000048`–`000059`

DINO FP16（`1.72×`）・ViTPose FP16（`2.79×`, 3D P95 差 `0.08 mm`）を確認。pose/CLIP・HMR2/GVHMR を明示ノードへ分離（HMR2/GVHMR 分離後の全 43 配列差 `0.0`）。CLIP 再利用は `15.82s` の `frame_sha256` コスト増で却下。

### Phase 7 — 動画一括バッチ ＆ Player-only 本番転換

2026-11-18〜19 · `#1752`, `#2269` · `000064`–`000074`

3-clip (`000/037/027`) ダブルス X3D バッチ完走（`114/114` nodes in `1912.9s`）。共有コート下 `clip_000` の `ambiguous_players` 停止（`000069`）やボール起因停止を踏まえ、`meiji_4cam` 69-clip 本番目標を **Player-only（`court_side.evidence=player`, ball off）** へ転換（CPU 計画 `2622` nodes in `549.3s`, `000072`）。

### Phase 8 — TensorRT 単体・統合最適化検証

2026-11-20〜22 · `#2297`, `#2303`–`#2305`, `#2335`, `#2355`, `#2362` · `000075`–`000082`

ViTPose/HMR2/CLIP/GVHMR の大幅高速化を単体実証したが、5 エンジン統合スモーク（`000081`）が DINO 精度差と GVHMR gravity-world 閾値未達で `failed` → `#2363` へ継続。

---

## 2. 公開サンプル基準値と GPU 非決定性の注意点（Phase 3）

公開 3 カメラサンプル（`Meiji clip_000`）を RTX 5060 Ti 16GB で完走させた基準値（`tennis_scene/000028`, `000030`）は以下の通りです。

- **実行時間**: クリーン導入環境 `1827.13 s`（約 30 分 27 秒）、標準環境 `1835.98 s`
- **リソース**: VRAM ピーク `4,928 MiB`（idle `1,215 MiB` 含む）、必要ディスク容量 `~20.87 GB`
- **GPU 非決定性による揺らぎ**: 同設定の再実行でも `ball_3d` 有効 frame 数（`821 vs 822`）や `player0_smpl` 有効数（`1000 vs 984`）に微小差が生じることを確認済みです。

---

## 3. Precision・Runtime 分離・動画一括バッチ最適化（Phase 6–7）

### 3.1 FP16・Runtime 分離の検証結果（`000048`–`000059`）

- **DINO 検出** (`#2238`)
  - 比較条件は `fp32` vs `fp16`。
  - 推論 **`1.72×`** 高速化。
  - **採用（本番 overrides で明示指定、`pipeline.yaml` 既定は `fp32`）**。
- **ViTPose-H** (`#2238`)
  - 比較条件は `fp32` vs `fp16`（`flip_test=true` 維持）。
  - 推論 **`2.79×`** 高速化、3D 関節 P95 差 **`0.08 mm`**（`flip_test=false` は `16.34 mm` で不採用）。
  - **採用（`flip_test=true` 必須、本番 overrides で明示指定）**。
- **ViTPose 限定抽出** (`000050`)
  - 比較条件は selection 後のみ抽出。
  - tracking 入力変化で ID が変わる。
  - **不採用**（全検出に対して抽出を維持）。
- **CLIP 再利用** (`000059`)
  - 比較条件は `reuse_clip_embeddings=true`。
  - 協会段 `-0.58 s` に対し初回 `frame_sha256` `+15.82 s`。
  - **不採用**（既定 `false` 維持）。
- **HMR2 / GVHMR 分離** (`000056`–`000057`)
  - 比較条件は 単一ノード vs `after_all_inputs` バリア分離。
  - 全 43 出力配列の数値差 **`0.0`**、モデル単一ロード・VRAM 解放を確立。
  - **採用**。

### 3.2 動画一括推論 `run_video_batch`（`#1752`, `000064`–`000072`）

[`run_video_batch.yaml`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/configs/run_video_batch.yaml) は同一 `video_id` の全 clip を 1 つの `ExecutionPlan` に統合し、モデルを段階ごとに単一ロード・共有します。

- **横断バッチ上限**: `batching.enabled: false` が既定。有効時は `sizes: {court: 2, dino: 2, vitpose: 4, clip: 16, hmr2: 4, ball: 1}`, `max_sources: 4`, `max_pending_items: 32`, `max_working_bytes: 3 GiB`。
- **3-clip ダブルス X3D 過去 GPU 証拠（`000064`–`000065`）**: `000/037/027` の全 `114/114` node が `1912.9 s` で完走し、C3 管理 7 resource は各 1 load / 1 unload（ただし CPU `AFLink` は都度 load 4 / unload 0 記録）。単一 `027` 比較は最終 scene 29 配列・metadata・全離散値が exact 一致した一方、**Ball 補助 evidence 9 配列**が従来許容を超過（`failed` 記録）。
- **現行本番構成（`000072`, 2026-11-19）**: `meiji_4cam` 全 69 clip 向けに「共有コート load ＋ clip 単位 `court_side.evidence=player` ＋ ball 両機能 off ＋ ダブルス 2 ＋ DINO/ViTPose `fp16`」の CPU 計画（`2622` nodes in `549.3 s`）と 3-clip 単独/共有一致まで検証完了。**全 69 clip の GPU 本番実行と歩留まり確認は未実施**です。

---

## 4. TensorRT 最適化検証（Phase 8: `#2303`–`#2362`, `000075`–`000082`）

各モデルの TensorRT 単体計測（ModelOpt を使った量子化試行を含む。`000077` 等）では大幅な高速化が確認されましたが、5 エンジン統合スモーク（`000081`, `#2362`）は精度基準未達により `failed` 判定となり、**現行既定は PyTorch 推論を維持**しています。

### 単体の速度と精度

- **ViTPose-H（FP16 / INT8 / FP8）**
  - 速度の中央値は FP16 で `54.423 → 8.468 ms`。
  - **FP16 のみ基準内**。INT8/FP8 は 5 px 基準を超過。
- **HMR2（FP16 / FP8）**
  - 速度の中央値は FP16 で `36.6 → 6.54 ms`、FP8 で `5.399 ms`。
  - **FP8 も単体精度基準を満たす**。
- **CLIP-ReID（INT8 / FP8、224 crop）**
  - 速度の中央値は `2,358 / 2,958 crop/s`、cosine P05 は `0.999602 / 0.995416`（いずれも INT8 / FP8 の順）。
  - FP32 との ID 一致は **`224/224`**。
- **GVHMR（FP16、`#2355`、`000082`）**
  - 速度の中央値は `18.9 → 2.51 ms`。
  - `additive-finite` (`-32768`) により `B=4` の SIGSEGV `-11` を解消。
- **DINO（FP16 / INT8、`#2362`）**
  - 速度の中央値は `268.2 → 56.98 / 41.47 ms`（矢印の右は FP16 / INT8 の順）。

### 統合スモークの判定

`000081` では GVHMR の **gravity-world が閾値未達**で、DINO の **IoU P05 = `0.9306`** も合格基準に届きませんでした。DINO の精度差が統合失敗の主因で、検証は `#2363` へ継続しました。

## 出典・関連ページ

- ナレッジの概要。 [`knowledge/summary.md`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/summary.md)
- 2026-11-05 時点の概要。 [`knowledge/history/summary-2026-11-05.md`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/history/summary-2026-11-05.md)
- 推論リソース管理の実装。 [`inference_runtime.py`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/inference_runtime.py)
- 動画一括プロファイル。 [`run_video_batch.yaml`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/configs/run_video_batch.yaml)
- 現行の標準パイプラインと出力契約。 [標準パイプライン全体仕様（Pillar I）](Tennis-Scene-Pipeline-Overview)
