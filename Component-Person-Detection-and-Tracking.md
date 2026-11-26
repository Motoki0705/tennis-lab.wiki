# 人物検出・2D姿勢・追跡・選手選別（コンポーネント詳細）

| 項目 | 内容 |
|---|---|
| **想定読者** | 開発者・人物系モデルの改善・デバッグ担当者 |
| **検索キーワード** | `player_detection`, `person_tracking`, `DINO`, `#937`, `#964`, `ViTPose-H`, `CLIP-ReID`, `StrongSORT++`, `AFLink`, `GSI`, `court_linking`, `merge_duplicate_person_boxes` |
| **正本ファイル** | [`src/tasks/player_detection/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/player_detection/README.md), [`src/tasks/person_tracking/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/person_tracking/README.md), [`strongsort_NOTICE.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/person_tracking/strongsort_NOTICE.md), [`court_linking.py`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/person_tracking/court_linking.py) |

> ← [Pillar I: 標準パイプライン全体仕様へ戻る](Tennis-Scene-Pipeline-Overview)

代替モデルの比較は [人物検出・統合モデル（ECPose）](Person-Detector-and-ECPose-Comparison) と [Top-down 2D pose](Top-Down-Pose-Model-Comparison) を参照してください。

---

## 1. 担当ステージと処理フロー

本ページは標準パイプラインの **ステージ 3〜8** をカバーします。

```mermaid
flowchart LR
    S3["3. person_detection\nCOCO DINO 全画面 (conf>=0.30)"] --> S4["4. person_pose_features\nViTPose-H (非クリップ17点)"]
    S4 --> S5["5. person_appearance_features\nCLIP-ReID ViT-B/16 (1280d)"]
    S5 --> S6["6. person_tracking\nStrongSORT++ + pose/CLIP + AFLink"]
    S6 --> S7["7. player_selection\ncourt_linking (コート滞在選別)"]
    S7 --> S8["8. pose_estimation\n採用選手pose抽出整列"]
```

---

## 2. パラダイム転換：なぜ専用 FT 検出（`#937`）を捨て、全画面 COCO＋滞在選別（`#964`）を選んだか

### 2.1 実験比較（`player_detection/000003`–`000008`, `person_tracking/000005`–`000006`）

当初は「テニス選手だけを直接検出する DINO ファインチューニング（`#937`）」を検証しましたが、ドメイン外の遠方選手で致命的な欠損が露呈し、**2026-09-29 の `#964` ユーザー判断**で「全人物を COCO 事前学習 DINO で漏れなく拾い、下流のコート座標滞在で選手を選別する」設計へ転換しました。

| 手法 | `chat-player-v1` val 成績 | Meiji 実動画（20,558 units）での挙動 | 結論 |
|---|---|---|---|
| **専用 FT DINO (`#937`: `chat-player-v1-e8-best-pr937.pth`)** | mAP50 **`0.945`**, F1 **`0.942`**（圧倒的） | 遠方選手を **3,517 / 20,558 units 欠損**（うち遠方側 3,489、cam0 単独 2,659、IoU=0 が 3,354：`player_detection/000004`）。高解像度化（2880px, `000005`）は VRAM/計算時間破綻で中止。 | **既定不採用**（明示 checkpoint override 専用として維持） |
| **COCO 事前学習 DINO（`#964` 現行既定）** | mAP50 `0.780`, F1 `0.382`（観客も検出） | ROI 制限なし全画面（`conf>=0.30`, `800/1333`）で **`19,843 / 20,558` units・`8/8` IDs 保持**。下流選別後の非選手混入は **`3 / 4,454`**（`person_tracking/000005`–`000006`）。 | **現行既定採用**（`dino/checkpoint0029_4scale_swin.pth`） |

### 2.2 重複 box 統合（`merge_duplicate_person_boxes: false`）

`person_tracking/000013`（`#964` r11）で IoU `>= 0.8` の高スコア優先統合を比較したところ、40,531 検出中 26 件しか削減されず IDF1・pair F1 とも有意差がなかったため、下流の抑制挙動を壊さないよう既定 `false` を維持しています。

---

## 3. 2D 姿勢（ViTPose-H）と外観特徴（CLIP-ReID）の契約

### 3.1 `person_pose_features`（ViTPose-H）
- **現行仕様**: `vitpose/vitpose-h-multi-coco.pth`（`bbox_enlarge=1.25`, `flip_test=true`, `batch_size=16`）。`#1295` で GPL 依存を排除し、`#1753`（`tennis_scene/000058`）で追跡から独立した CUDA ノードへ分離しました。
- **非クリップ契約（`person_tracking/000001`–`000002`）**: `TopdownHeatmapSimpleHead` の回帰ピークは `1.0053` のように `1.0` をわずかに超える有限実数を返します。これを `[0, 1]` にクリップせず有限実数としてそのまま保持する契約（schema `v2`）を固定しています。
- **全検出抽出の維持**: 選別後だけに ViTPose を限定すると追跡 ID が変動するため不採用（`tennis_scene/000050`）。`pose_estimation`（ステージ 8）は GPU 再推論せず、`selected_player_tracks.evidence` から対応する既存 pose を厳格照合して整列します。

### 3.2 `person_appearance_features`（CLIP-ReID）
- **現行仕様**: `player_association/person_vit_clip_reid.pth`（ViT-B/16, 256×128 crop, `min_appearance_height_px=24`, `batch_size=64`, 1280 次元 L2 正規化）。
- **再利用設定**: `player_association.reuse_clip_embeddings` は既定 `false` です（有効化すると協会段は `0.58 s` 短縮する一方、初回 `frame_sha256` 計算に `15.82 s` 要して逆に遅くなるため：`tennis_scene/000059`）。

---

## 4. 追跡手法の比較実験と `StrongSORT++` 採用根拠（`#964` r7–r11）

`person_tracking/000006`–`000013` では、BoT-SORT・Deep OC-SORT+pose・StrongSORT++・外観エンコーダ（CLIP-ReID vs SOLIDER-REID）・Native KPR・ハイブリッド 2 種を同一検出入力上で比較しました。

| 検討要素 | 主な観察・数値（`person_tracking/000006`–`000013`） | 採否判断 |
|---|---|---|
| **トラッカー本体** | 指標ごとに優位が入れ替わり一律の勝者はない（Pair F1 では Deep OC-SORT+pose/CLIP `0.9676` が上回る場面あり）。**`strongsort_pp_pose`**（NSA Eq.9, `pose_weight=0.15`, AFLink, GSI 別 mask 保持）が **raw IDF1 `0.9554` / group IDF1 `0.9699` / 12/12 完走**で最もバランス良く安定。 | **`strongsort_pp_pose` 採用**（CC BY 4.0 論文からの独立再実装・GPL 非依存） |
| **外観エンコーダ** | CLIP-ReID と SOLIDER-REID / Native KPR を比較し、後段 `player_association` とも共通利用できる **CLIP-ReID ViT-B/16** を採用。 | **`clipreid_vitb16_market1501` 採用** |
| **補間（GSI）の扱い** | 補間 box は実検出と明確に分離した mask で保持し、無観測フレームの人物に実観測由来の 3D 権限を与えない。 | **別 mask 保持を採用** |

> [!CAUTION]
> **`AFLink_epoch20.pth` のライセンス注意点**: コード自体は CC BY 4.0 論文から再実装して GPL-3.0 依存を切り離していますが、上流配布重み `AFLink_epoch20.pth` の利用条件は一次資料で未確認です。2026-09-30 / 2026-10-19 の人間判断により、**研究用途の暫定利用のみ・再配布禁止**として運用しています（正本: [`LICENSES.ja.md`](https://github.com/Motoki0705/tennis-lab/blob/main/LICENSES.ja.md)）。また `DatasetTrackingConfig`（データ構築用プロファイル）では `pose_weight = 0` です。

---

## 5. 選手選別（`court_linking.py`）の幾何ルール

全画面 COCO DINO は観客・審判・隣コートの選手も検出するため、[`court_linking.py`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/person_tracking/court_linking.py) がコート座標上の滞在と連続性で選手候補を選別・連結します（`person_tracking/000003`–`000005` で隣コート漏洩を **`395 → 0`** へ削減）。

1. **Fragment 分割**: `> 1.0 s` の欠測 gap または `0.25 s` 以内に `3.0 m` 超の足元飛躍がある track を分割。
2. **コア滞在領域判定**: 対象コートのコア帯（`|x| <= 4.115 m, |y| <= 16.885 m`）への滞在を必須とし、ダブルス幅の境界バッファを保護。
3. **Fragment 連結**: 移動許容距離（`0.8 m + 6.0 m/s × dt`）・重複 `<= 0.2 s`・CLIP cosine `>= 0.8`・次点 margin `>= 0.2` を満たす断片を連結。
4. **最終選別**: `< 1.0 s` の曖昧短断片を除外し、コート滞在率 `>= 25%` を満たす上位 **`max_tracks_per_camera = 6`** 連鎖までに制限（raw person tracks ではなく選別後 group に対して上限適用）。

> [!NOTE]
> `court_linking.py` の各種閾値は 4 件のシングルス dev クリップから調整されたルールであり、汎用的な会場セグメンテーションモデルではありません。ダブルスの実データにおける定量精度（IDF1 / pair F1）は未検証です。
