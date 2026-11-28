# ボール検出・再構成 概要と評価契約マップ

標準パイプラインは短系列の 2D 検出器を使い、採用した観測を LOESS で平滑化してから三角測量する。長系列の X3D/CSN は明示選択で使える。検出器・3D 平滑化・欠損補完の結果を読むときは、それぞれの評価対象と分母を確認する。

## このカテゴリの詳細ページ一覧（Pillar III）

公開済みの 6 ページから、調べたい工程や評価に進める。

1. **ボール検出・再構成 概要と評価契約マップ**（このページ）
   - 6 フェーズの系譜、現行 3 プロファイル、6 系統の評価契約と比較時の注意点。
2. [2Dボール検出ベースラインと明治ドメイン適応](Ball-2D-Detector-Baseline-and-Domain-Adaptation)
   - `#551`・`#579`、`#618` ConvNeXt＋subpixel と scratch の棄却、正規化修正、`#934`→`#935` e9 での指標順位の逆転。
3. [2D Ball Refiner 廃止の経緯と 3D Refiner 転換](Ball-Refiner-2D-Failure-and-3D-Transition)
   - 2D MDN の過信、Source B (+46.3px)、安全ベンチの誤判定、2026-10-06 の廃止、`ball_refiner_3d`（`#1014`・`#1032`）。
4. [ボール3D平滑化（LOESS）と凍結LOVO 6方式評価](Ball-3D-Smoothing-and-Scene-Evaluation)
   - `ball_points` v4 LOESS、凍結 `clip_000` の評価基盤、誤差分解、6 方式の不採用と 2026-11-05 の baseline 維持。
5. [長系列 720p 5ch・X3D/CSN・mHC・MSDA 探索](Ball-Long-Sequence-and-Architecture-Exploration)
   - `#986` の学習 I/O、`#1049` の 2 段 Query と Stress での脆弱性、`#1514` T64、`#1675` X3D/mHC、`#1899` の統制比較、`#1859` の効率化。
6. [ボールデータセット・注釈・独立Test契約の現状](Ball-Datasets-Annotation-and-Test-Contracts)
   - Frame store v1〜v4 と Meiji 注釈 v3 への移行、128f 共通パックと Colab での再開、`#1476` 独立 Test の配布停止、Chat の不在ラベルの偏り、`#1088`・`#988` の注釈。

> [!CAUTION]
> **【最大の検索トラップ】現行既定検出器（`i935-mixed-ft-s42-epoch09.ckpt`）の採用根拠ノードは、`knowledge/nodes/ball_detection/` ではなく、2026-10-06 に廃止された `knowledge/nodes/ball_refiner/` にあります**（`000013`–`000015`, `000025`–`000028`）。

---

## 1. ボール研究 6 フェーズの系譜と採否分岐

### 初期 2D 検出から既定と LOESS へ

```mermaid
flowchart TD
    P1["Phase 1: 初期2D検出<br/>#551 DINOv3+RoPE、#579 Webmix<br/>#618 ConvNeXt-UNet ft-e13<br/>F1 0.7218"] --> P2Norm["Phase 2a: ImageNet 正規化修正<br/>Meiji cam0 欠測 84.1% → 62.5%"]
    P2Norm --> P2Mix["#934 閾値 F1 の ep0 を見送り<br/>#935 recall@8 で e9 (90.84%) を発見"]
    P2Mix --> Deploy["現行既定 2D 検出器<br/>i935-mixed-ft-s42-epoch09<br/>2026-10-01 ユーザー判断で採択"]
    Deploy --> SceneLOESS["Phase 4: ball_points v4 LOESS<br/>#1554 導入<br/>#1556–#1568 で 6 方式敗退<br/>2026-11-05 Baseline 維持"]
```

### 混合 FT から分岐した 2D / 3D Refiner

```mermaid
flowchart TD
    P2Mix["#934 → #935 の混合 FT"] --> Ref2D["2D MDN Refiner + Conf Filter<br/>Source B +46.3px<br/>安全ベンチで誤判定"]
    Ref2D -->|"却下"| Coord["#991/#1014 2D / 3D Refiner<br/>GAN 単独崩壊<br/>2026-10-06 2D 廃止"]
    Coord --> Ref3D["Phase 3: ball_refiner_3d<br/>#1014 EventHead (missing 0.428m)<br/>#1032 物理 Head 見送り<br/>scene 未統合"]
```

### 正規化修正から分岐した長系列研究

```mermaid
flowchart TD
    P2Norm["Phase 2a: ImageNet 正規化修正"] --> LongSeq["Phase 5: 720p 5ch 長系列研究<br/>#986 I/O 工学 (14.7 win/s)<br/>#1049 2 段 Query<br/>#1367 全 frame 教師"]
    LongSeq --> Seq1514["#1514 query-T64 (28.20px)<br/>#1675 X3D/CSN DPT-T32 (34.43px)"]
    Seq1514 --> OptIn["明示プロファイル<br/>pipeline_x3d_dpt.yaml<br/>#2150 BF16 許容特例"]
    Seq1514 --> Next["#1675 mHC、#1899 統制<br/>#1859 効率化<br/>val 28.20px 未更新<br/>#1476 test 未実施"]
```

---

<a name="2-現行-3-つの実行プロファイル対照表"></a>

## 2. 現行 3 つの実行プロファイル

### 標準既定（`pipeline.yaml`）

- **モデルと入力。** `conv_next_unet`（`i935-mixed-ft-s42-epoch09.ckpt`）。2ch MDD、`T=8`、`288×512`、`stride=4`、`fp32`、`normalize_imagenet=true`。
- **採用点の処理。** `score_threshold=0.5` と `trajectory_gate` を適用し、CPU `ball_points` v4 のコンセンサスと 2 次 LOESS に進む。
- **実績。** Meiji val の `recall@8 = 90.84%`（`ball_refiner/000014`–`000015`）。`clip_000` LOVO 共通 768 点では中央値 / p90 が `8.97 / 25.40 px`（LOESS 無し `9.70 / 28.02 px`）。
- **受入時の限界。** 低解像度・短系列で閾値 F1 は `0.475` へ低下した。Source B Gate は不合格のまま、2D Refiner を外した検出器を既定に昇格した。

### 明示 opt-in（`pipeline_x3d_dpt.yaml`）

- **モデルと入力。** `x3d_csn_dpt`（`x3d-csn-dpt-T32-common-u10000-scene.pt`）。5ch RGB+MDD、`T=32`、`720×1280`、`stride=16`、`bf16`、`compile_mode=default`、`normalize_imagenet=false`。
- **採用点の処理。** `score_threshold=0.5380124` は val の均衡閾値。標準既定と同じ LOESS と三角測量を使う。
- **実績。** 共通 val 85,473 obs で平均 `34.43 px`、`<=20px` は `86.14%`（`ball_detection/000070`）。`meiji_4cam` の 69 clip は `video_shared` で `court_side` が全件解決した（`court_side/000007`）。
- **受入時の限界。** **BF16 の決定性許容差超過（最大 16.38 px）を人間承認で保持**（`000043`）。`video_batch` の厳密比較では補助 9 配列が許容差を超えた（`000065`）。`#1476` 独立 Test は未評価。

### 動画一括本番（`run_video_batch`、`#1752`）

- **モデルと入力。** `ball_detection.enabled=false`。ボール検出は benchmark 時のみ有効化する。
- **採否。** `court_side.evidence=player` とし、ボールに起因する `court_side` 停止を避けて人物再構成の本番処理を優先する（`tennis_scene/000072`）。
- **出力。** `SceneResult v2` の ball 配列は無効 mask になる。

---

<a name="3-重要6-系統の評価契約-比較禁止表"></a>

## 3. 【重要】6 系統の評価契約と比較禁止条件

ボール研究では時期・目的に応じて評価プロトコルが大きく変化しています。**分母・解像度・ラベル定義が異なるため、以下の系統を跨いで数値を直接比較してはなりません。**

1. **TrackNet Test F1（`#618`、`ball_detection/000008`–`000010`）**
   - TrackNet test の F1 と位置誤差（px）。`scratch` の F1 は `0.7692`、`ft-e13` は `0.7218`。scratch は実動画で `179.9 px` のテレポートが発生し棄却した。
2. **Candidate `recall@8`（`#935`、`ball_refiner/000014`–`000015`）**
   - Meiji val 23,007 点で、閾値なし top-8 内に `<=20px` の候補がある割合。閾値付き F1 の最良は ep0 の `0.5665`。`recall@8` の最良は ep9 の `90.84%` で、閾値 F1 は `0.475` と順位が逆転した。
3. **`#1049` の 2 段階 Clean / Stress（`#1049`・`#1050`、`ball_detection/000060`）**
   - 720p の中央枠を中心に採点し、clean / camera stress の平均位置誤差（px）を測る。Clean `13.49 px` と `#1514` の `28.20 px` は教師枠と val の分母が異なるため比較不可。
4. **全フレーム共通 val（`#1367` 以降の `#1514`、`#1675`、`#1899`、`#1859`）**
   - 195 clips・**85,473 observed + 31,885 absent**（128f 共通区間）。不在ラベルの 99.5% 超は `chat_annotation` 由来で Meiji は 0 件。全モデルで `#1476` 独立 Test は未評価。
5. **`clip_000` 3D LOVO 再投影（`#1554`–`#1568`、`tennis_scene/000032`–`000041`）**
   - 後半 `[505, 1010)` の 2-view LOVO 再投影誤差（中央値 / p90、px）と coverage。Dense の coverage `99.73%` には多数の外れ値が混じるため、`paired_error_summary` の共通集合を併読する。
6. **BLCS 合成 3D RMSE（`#1014`・`#1032`、`ball_refiner_3d/000011`–`000015`）**
   - 合成軌道を対象に、全体と欠損の 3D RMSE（m）を測る。`ball_refiner_3d` は標準パイプラインへの未統合モデルで、観測点にも約 6.8 cm の改変がある。

---

## 4. 採否判断の原則（ボール実験から確立されたルール）

1. **offline 単一指標の最高値だけで採用しない**: 実動画での coverage 低下・テレポート（`#618`）、圧縮差の非線形増幅（Source B Gate, `#935`）、下流 `court_side` での誤判定急増（安全ベンチ）を必ず確認する。
2. **三角測量前に 2D 幻覚補完を混ぜない**: 2026-10-06 の 2D Refiner 廃止以降、欠損は実観測 mask のまま 3D 側へ渡し、LOESS 補間点は診断専用に留める。
3. **後処理より検出器本体の改善を優先する**: 2026-11-05 の 6 方式 LOVO 統合比較（`tennis_scene/000041`）で後処理側の限界が明確になり、長系列検出器の学習戦略と `#1476` 独立 test の復旧が最優先課題となっている。

## 出典・関連ページ

- [`src/tasks/ball_detection/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/ball_detection/README.md)
- [`src/tasks/ball_refiner_3d/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/ball_refiner_3d/README.md)
- [`pipeline.yaml`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/configs/pipeline.yaml)
- [`pipeline_x3d_dpt.yaml`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/configs/pipeline_x3d_dpt.yaml)
- [`deployments.yaml`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/registry/deployments.yaml)
- [`tasks.yaml`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/registry/tasks.yaml)
