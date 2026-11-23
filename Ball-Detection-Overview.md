# ボール検出・再構成 概要と評価契約マップ

| 項目 | 内容 |
|---|---|
| **想定読者** | 全開発者・ボール検出 / 3D 平滑化 / 3D Refiner 研究者 |
| **検索キーワード** | `ball_detection`, `i935-mixed-ft-s42-epoch09`, `pipeline_x3d_dpt`, `ball_refiner`, `ball_refiner_3d`, `LOESS`, `LOVO`, `query-T64`, `X3D/CSN`, `#1476` |
| **正本ファイル** | [`src/tasks/ball_detection/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/ball_detection/README.md), [`src/tasks/ball_refiner_3d/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/ball_refiner_3d/README.md), [`pipeline.yaml`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/configs/pipeline.yaml), [`pipeline_x3d_dpt.yaml`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/configs/pipeline_x3d_dpt.yaml), [`deployments.yaml`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/registry/deployments.yaml), [`tasks.yaml`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/registry/tasks.yaml) |

## このカテゴリの詳細ページ一覧（Pillar III）

| # | ページ | カバー範囲 | 状態 |
|---|---|---|---|
| 1 | **ボール検出・再構成 概要と評価契約マップ**（このページ） | 6 フェーズ系統図、現行 3 プロファイル対比、6 系統評価比較禁止表 | ✅ 公開済 |
| 2 | [2Dボール検出ベースラインと明治ドメイン適応](Ball-2D-Detector-Baseline-and-Domain-Adaptation) | `#551`/`#579`、`#618` ConvNeXt+subpixel（scratch 却下）、正規化修正、`#934`→`#935` e9 指標逆転 | 📝 執筆予定 |
| 3 | [2D Ball Refiner 廃止の経緯と 3D Refiner 転換](Ball-Refiner-2D-Failure-and-3D-Transition) | 2D MDN 過信・Source B (+46.3px)・安全 Bench 崩壊、2026-10-06 廃止、`ball_refiner_3d`（`#1014`/`#1032`） | 📝 執筆予定 |
| 4 | [ボール3D平滑化（LOESS）と凍結LOVO 6方式評価](Ball-3D-Smoothing-and-Scene-Evaluation) | `ball_points` v4 LOESS、凍結 `clip_000` 基盤、誤差分解、6 方式全敗と 2026-11-05 baseline 維持 | 📝 執筆予定 |
| 5 | [長系列 720p 5ch・X3D/CSN・mHC・MSDA 探索](Ball-Long-Sequence-and-Architecture-Exploration) | `#986` I/O 工学、`#1049` 2 段 Query/Stress 脆弱性、`#1514` T64、`#1675` X3D/mHC、`#1899` 統制、`#1859` 効率化 | 📝 執筆予定 |
| 6 | [ボールデータセット・注釈・独立Test契約の現状](Ball-Datasets-Annotation-and-Test-Contracts) | v1→v4 / v3 移行、128f 共通パック＆Colab 再開、`#1476` 独立 Test 断絶、Chat バイアス、`#1088`/`#988` 注釈 | 📝 執筆予定 |

> [!CAUTION]
> **【最大の検索トラップ】現行既定検出器（`i935-mixed-ft-s42-epoch09.ckpt`）の採用根拠ノードは、`knowledge/nodes/ball_detection/` ではなく、2026-10-06 に廃止された `knowledge/nodes/ball_refiner/` にあります**（`000013`–`000015`, `000025`–`000028`）。

---

## 1. ボール研究 6 フェーズの系譜と採否分岐

```mermaid
flowchart TD
    P1["Phase 1: 初期2D検出\n#551 DINOv3+RoPE / #579 Webmix\n#618 ConvNeXt-UNet ft-e13 (F1 0.7218)"] --> P2Norm["Phase 2a: ImageNet正規化修正\nMeiji cam0欠測 84.1% -> 62.5%"]
    P2Norm --> P2Mix["#934 閾値F1 ep0見送り\n-> #935 recall@8 で e9 (90.84%) 発見"]
    P2Mix --> Deploy["現行既定 2D検出器\ni935-mixed-ft-s42-epoch09\n(2026-10-01 ユーザー判断で採択)"]
    P2Mix --> Ref2D["2D MDN Refiner + Conf Filter\nSource B +46.3px & 安全Bench誤判定"]
    Ref2D -->|"却下"| Coord["#991/#1014 2D vs 3D Refiner\nGAN単独崩壊 -> 2026-10-06 2D廃止"]
    Coord --> Ref3D["Phase 3: ball_refiner_3d\n#1014 EventHead (missing 0.428m)\n#1032 物理Head見送り (scene未統合)"]
    Deploy --> SceneLOESS["Phase 4: ball_points v4 LOESS\n#1554導入 -> #1556-#1568 6方式敗退\n2026-11-05 Baseline維持決定"]
    P2Norm --> LongSeq["Phase 5: 720p 5ch 長系列研究\n#986 I/O工学 (14.7 win/s)\n#1049 2段Query -> #1367 全frame教師"]
    LongSeq --> Seq1514["#1514 query-T64 (28.20px)\nvs #1675 X3D/CSN DPT-T32 (34.43px)"]
    Seq1514 --> OptIn["明示Profile: pipeline_x3d_dpt.yaml\n#2150 BF16許容特例で接続"]
    Seq1514 --> Next["#1675 mHC / #1899 統制 / #1859 効率\n(val 28.20px未更新・#1476 test未実施)"]
```

---

## 2. 現行 3 つの実行プロファイル対照表

| 項目 | 標準既定 (`pipeline.yaml`) | 明示 opt-in (`pipeline_x3d_dpt.yaml`) | 動画一括本番 (`run_video_batch`, `#1752`) |
|---|---|---|---|
| **2D 検出モデル** | `conv_next_unet` (`i935-mixed-ft-s42-epoch09.ckpt`) | `x3d_csn_dpt` (`x3d-csn-dpt-T32-common-u10000-scene.pt`) | **無効**（`ball_detection.enabled=false`；benchmark 時のみ有効化） |
| **入力・解像度・精度** | 2ch MDD, `T=8`, `288×512`, `stride=4`, `fp32`, `normalize_imagenet=true` | 5ch RGB+MDD, `T=32`, `720×1280`, `stride=16`, `bf16`, `compile_mode=default`, `normalize_imagenet=false` | — |
| **しきい値・後処理** | `score_threshold=0.5`, `trajectory_gate`, CPU `ball_points` v4（コンセンサス + 2 次 LOESS） | `score_threshold=0.5380124`（val 均衡閾値）、同左 LOESS + 三角測量 | `court_side.evidence=player`（ボール非依存） |
| **採用根拠と主な実績** | Meiji val `recall@8 = 90.84%`（`ball_refiner/000014`–`000015`）。`clip_000` LOVO 共通 768 点 `8.97 / 25.40 px`（LOESS 無し `9.70 / 28.02 px`）。 | 共通 val 85,473 obs で mean `34.43 px` / `<=20px 86.14%`（`ball_detection/000070`）。`meiji_4cam` 69 clip `video_shared` `court_side` 全解決（`court_side/000007`）。 | ボール起因の `court_side` 停止を避け人物再構成の本番処理を優先（`tennis_scene/000072`）。 |
| **既知の限界** | 低解像度・短系列で閾値 F1 `0.475` へ低下。Source B Gate 不合格のまま昇格（現行は 2D Refiner 抜き）。 | **BF16 決定性許容差超過（最大 16.38 px）を人間承認で保持**（`000043`）。`video_batch` 厳密比較で補助 9 配列超過（`000065`）。`#1476` 独立 Test 未評価。 | 出力 `SceneResult v2` の ball 配列は無効 mask。 |

---

## 3. 【重要】6 系統の評価契約 比較禁止表

ボール研究では時期・目的に応じて評価プロトコルが大きく変化しています。**分母・解像度・ラベル定義が異なるため、以下の系統を跨いで数値を直接比較してはなりません。**

| 評価系統 | 代表 Issue / ノード | 指標と分母・前提 | よくある誤比較の罠 |
|---|---|---|---|
| **1. TrackNet Test F1** | `#618` (`ball_detection/000008`–`000010`) | TrackNet test F1 / dist (px) | `scratch` (0.7692) > `ft-e13` (0.7218) だが、実動画で `179.9 px` テレポートして却下。 |
| **2. Candidate `recall@8`** | `#935` (`ball_refiner/000014`–`000015`) | Meiji val 23,007 点、閾値なし top-8 内 `<=20px` 率 | 閾値付き F1 最良 (`ep0: 0.5665`) と `recall@8` 最良 (`ep9: 90.84%`, 閾値 F1 `0.475`) が逆転する。 |
| **3. `#1049` 2 段階 Clean / Stress** | `#1049`/`#1050` (`ball_detection/000060`) | 720p 中央枠中心の clean / camera stress mean px | Clean `13.49 px` と `#1514` (`28.20 px`) は教師枠と val 分母が異なるため比較不可。 |
| **4. 全フレーム共通 val (`#1367` 以降)** | `#1514`, `#1675`, `#1899`, `#1859` | 195 clips・**85,473 observed + 31,885 absent**（128f 共通区間） | 不在ラベルの 99.5% 超が `chat_annotation` で Meiji 不在は 0 件。さらに全モデル `#1476` 独立 test 未評価。 |
| **5. `clip_000` 3D LOVO 再投影** | `#1554`–`#1568` (`tennis_scene/000032`–`000041`) | 後半 `[505, 1010)` の 2-view LOVO median / p90 (px) & coverage | Coverage 増（Dense `99.73%`）は外れ値大量混入を隠す。共通集合 `paired_error_summary` を必読。 |
| **6. BLCS 合成 3D RMSE (m)** | `#1014`, `#1032` (`ball_refiner_3d/000011`–`000015`) | 合成軌道上の全体 / missing 3D RMSE (m) | `ball_refiner_3d` は標準パイプライン未統合であり、観測点も ~6.8 cm 改変する。 |

---

## 4. 採否判断の原則（ボール実験から確立されたルール）

1. **offline 単一指標の最高値だけで採用しない**: 実動画での coverage 低下・テレポート（`#618`）、圧縮差の非線形増幅（Source B Gate, `#935`）、下流 `court_side` での誤判定急増（安全ベンチ）を必ず確認する。
2. **三角測量前に 2D 幻覚補完を混ぜない**: 2026-10-06 の 2D Refiner 廃止以降、欠損は実観測 mask のまま 3D 側へ渡し、LOESS 補間点は診断専用に留める。
3. **後処理より検出器本体の改善を優先する**: 2026-11-05 の 6 方式 LOVO 統合比較（`tennis_scene/000041`）で後処理側の限界が明確になり、長系列検出器の学習戦略と `#1476` 独立 test の復旧が最優先課題となっている。
