# コート検出（Court Detection）概要・9フェーズ年表・現行構成

| 項目 | 内容 |
|---|---|
| **想定読者** | 全開発者・コート検出モデル / 幾何後処理 / 3DGS 合成データ担当者 |
| **検索キーワード** | `court_detection`, `multiscale_depth3`, `b863df1f01f0`, `legacy`, `video_shared`, `video_drift`, `3DGS`, `synthetic_data_generation`, `#2190`, `#2191` |
| **正本ファイル** | [`src/tasks/court_detection/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/court_detection/README.md), [`video_court/README.ja.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/video_court/README.ja.md), [`src/synthetic_data_generation/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/synthetic_data_generation/README.md), [`knowledge/summary.md`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/summary.md), [`deployments.yaml`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/registry/deployments.yaml) |

## このカテゴリの詳細ページ一覧（Pillar II）

| # | ページ | カバー範囲 | 状態 |
|---|---|---|---|
| 1 | **コート検出 概要・9フェーズ年表・現行構成**（このページ） | 現行採用構成、9 フェーズ変遷、主要判断ログ、未解決ギャップ 5 点 | ✅ 公開済 |
| 2 | [コートモデル進化・SSL・DINOv3 バックボーン比較](Court-Model-Evolution-and-Backbones) | `#524` SSL、`#621` KP512、`#867` `dd3a`→`b863` 逆転と来歴欠落、`#983` S/S+/B/L・L4 スループット | 📝 執筆予定 |
| 3 | [コート幾何後処理・#2190失敗分析・#2191動画共有](Court-Geometry-Postprocessing-and-Video-Shared) | Hybrid PROSAC+LM、frame 0 固定、`#2190` 失敗と `legacy` 復元、`#2191` 共通 H・4-DoF drift、UI/設定 | 📝 執筆予定 |
| 4 | [3DGS アライメント・合成視点生成・外観・SfM誤差](Synthetic-3DGS-Alignment-and-Generation) | B00–B03 PR `#836`、`#878` NHT RGB、`sfm_bounded` & canonical v3、SfM 1–3cm ドリフト、クレー変換 | 📝 執筆予定 |
| 5 | [合成データスケーリング・多様性・全6ペア比較](Synthetic-Scaling-Diversity-and-Pair-Studies) | `#1350` D1–D6 契約、L4 一致＆耐久生成、`#1343` 非単調と A1/A2 中止、`#1581` 同群 vs 異群 6 ペア | 📝 執筆予定 |
| 6 | [NHT レンダリング契約と動的前景合成の限界](NHT-Rendering-and-Foreground-Compositing) | 非線形シェーダ・半透明ネット問題、3 種 prefix 近似（`#1728`）、主系からの分離状況 | 📝 執筆予定 |

---

## 1. 現行採用構成ワンシート要約

| レイヤー | 採用構成・識別子 | なぜこれを選んだか（根拠） |
|---|---|---|
| **推論モデル**<br>（標準・Alignment 共通） | `court_detection/multiscale_depth3/b863df1f01f0.ckpt`<br>（凍結 DINOv3-B + Transformer 8L d=768 + DPT512 + Residual depth3×4 + multiscale `[256..512]`） | 前既定 `dd3a...`（LoRA depth2）が Meiji `clip_000` で 0/1010 frame 失敗したのに対し、領域探索と併用し全 3,030 frame を通過（手動 GT 比 8.37–13.13 px、`court_detection/000032`）。`#983` でも凍結 DINOv3-B は合成 KP 最良・実 val 最高群。Alignment `production.yaml` も本重みへ統一済。 |
| **単クリップ既定**<br>（`court_kp.mode=clip`） | frame 0 のみ推論 ＋ `region_search`（`acceptance_method: legacy`, `min_inliers: 8`, `refinement_method: model`）＋ `postprocess`（`support_method: legacy`） | `#2190` の単フレーム RGB 塗線精密化は val 回帰（114/2211）や過棄却（TP 2.3%）またはネット誤認 FP（34 件）で未達。CPU 後処理 ~2s/frame 対策も含め、単クリップ既定は再現性 100%（3,545/3,545 一致）の `legacy` + frame 0 固定を復元保持（`000075`）。 |
| **動画共有（バッチ推奨）**<br>（`court_kp.mode=video_shared`） | 多フレーム凍結候補から白線残差最小の共通 H を構築 ＋ 4-DoF 相似線 offset drift 検査（`unobservable_policy: warn` 既定） | 単フレーム `legacy` が `meiji_4cam` で 124/276 棄却する部分視野問題に対し、共通 H で **4/4 カメラ全数参照許容内（0.38–3.36 px, FP 0）** を達成。`warn` 既定により **全 69 clip（276/276）通過**（`000076`–`000078`, `#1752` 接続済）。 |
| **合成データ・評価分割** | canonical v3（厳密半回転 `Rz(π)`）＋ `stratified_counter_production_v1`、実評価専用 `real-video-v1`（val 249 動画 / test 249 動画） | RTX 5060 Ti vs Colab L4 で 0 KP 不一致・PSNR `>= 57 dB/scene` を確認（`syn:000026`–`000027`）。合成単独学習の 2〜4 シーン非単調結果を受け大規模スケーリングは中止済。 |

---

## 2. 9 フェーズ実験年表（109 ノード俯瞰）

```mermaid
flowchart LR
    P1["Phase 1: DINOv3 SSL + KP512\n#524, #621"] --> P2["Phase 2: 3DGS B00-B03 Alignment\n#618, PR #836"]
    P2 --> P3["Phase 3: SfM Bounds + v3 + Clay + Drift\n#878, court:000007-24"]
    P3 --> P4["Phase 4: Hybrid KP+LINE + b863\n#867, #1207"]
    P4 --> P5["Phase 5: Backbone S/S+/B/L + L4速度\n#983, #1031"]
    P5 --> P6["Phase 6: Trajectory D1-D6 + Diversity/6-Pair\n#1350, #1343, #1581"]
    P3 --> P7["Phase 7: NHT Prefix Compositing\n#1728"]
    P4 --> P8["Phase 8: Single-Frame Audit + Legacy Restore\n#2190"]
    P8 --> P9["Phase 9: video_shared + 4-DoF Drift\n#2191, #1752"]
```

| Phase | 時期 / 主 Issue | 要点と転換 | 詳細ページ |
|---|---|---|---|
| **Phase 1** | 2026-06〜07 / `#524`, `#621` | DINOv3 LoRA SSL で `val/miou 0.517→0.800`。`kp512` 修正後 `1.71 px` で初代自動推論配備。 | [モデル進化・Backbone](Court-Model-Evolution-and-Backbones) |
| **Phase 2** | 2026-07〜08 / `#618`, PR `#836` | B00–B03 で KP14 単体挫折（0/363）→ Line 投影＋`boundary_lattice_assisted` で多コート自動アライメント確立。 | [3DGS アライメント・生成](Synthetic-3DGS-Alignment-and-Generation) |
| **Phase 3** | 2026-09 / `#878`, `000007`–`000024` | NHT 描画 RGB 入力化、`sfm_bounded` と canonical v3（8,433 枚）確立、SfM 地面高さ 1–3 cm 誤差とクレー変換の限界を特定。 | [3DGS アライメント・生成](Synthetic-3DGS-Alignment-and-Generation) |
| **Phase 4** | 2026-09 / `#867`, `#1207` | Hybrid KP+LINE PROSAC+LM を確立。`dd3a` 失敗を受け **`b863df1f01f0` ＋ frame 0 固定** へ交代（2026-09-25）。 | [モデル進化](Court-Model-Evolution-and-Backbones) / [幾何・動画共有](Court-Geometry-Postprocessing-and-Video-Shared) |
| **Phase 5** | 2026-10 / `#983`, `#1031` | 凍結 DINOv3 `S/S+/B/L` 比較（単調スケールせず、128.6M 後段 backward と 43GB ckpt 同期が律速）。 | [モデル進化・Backbone](Court-Model-Evolution-and-Backbones) |
| **Phase 6** | 2026-10〜11 / `#1350`, `#1343`, `#1581` | D1–D6 契約と L4 一致検証を確立。シーン多様性で 2-scene 悪化（`53.95→83.45 px`）し A1/A2 中止。6 ペア比較で同群 `57.36 px` vs 異群 `4.57 px` を観測。 | [スケーリング・多様性・6ペア](Synthetic-Scaling-Diversity-and-Pair-Studies) |
| **Phase 7** | 2026-11-08 / `#1728` | NHT 出力のみでの前景合成不可を証明し、再学習なし近似 `nht_prefix_alpha_closed_srgb_v1` を選定（主系から分離済）。 | [NHT 描画・前景合成](NHT-Rendering-and-Foreground-Compositing) |
| **Phase 8** | 2026-11-16〜17 / `#2190` | 単フレーム採否・RGB 塗線精密化が連続未達 → 旧参照誤差訂正（`court_paint_reference_v2`）のうえ `clip` 既定を `legacy` へ完全復元。 | [幾何後処理・動画共有](Court-Geometry-Postprocessing-and-Video-Shared) |
| **Phase 9** | 2026-11-17 / `#2191`, `#1752` | 動画共有共通 H（FP 0）＋ 4-DoF 相似線 offset drift を確立。`unobservable_policy=warn` 既定で全 69 clip 通過。 | [幾何後処理・動画共有](Court-Geometry-Postprocessing-and-Video-Shared) |

---

## 3. 重大な意思決定ログ（日付つき）

- **2026-09-25**: CPU 後処理 ~2s/frame 対策と Meiji 3-cam 通過を受け、**固定カメラは frame 0 のみ推論＋`b863df1f01f0.ckpt`＋領域探索**を標準配備。
- **2026-10-22**: スケーリング契約 D1–D6 合意（**合成は学習専用・実画像は動画非重複評価専用 `real-video-v1`・Pose は主評価除外**）。
- **2026-10-30**: 6,000 枚シーン多様性実験（`#1343`）の非単調悪化を受け、**大規模画像数スケーリング（A1/A2）を中止**。
- **2026-11-17**: `#2190` Revision 4 で単フレーム目標を動画共有へ移し **`clip` 既定を `legacy` へ復元**。同時に `#2191` の共通 H を人間が承認し **`unobservable_policy=warn` 既定**を決定。

---

## 4. 未解決ギャップ（5 点）

1. **配備モデル `b863df1f01f0.ckpt` の学習来歴欠落と独立実画像テスト未確立**: `knowledge/nodes/court_detection/` に学習ノードが存在せず、`paper/court_robustness/evidence/` の旧予想ハッシュとの不一致理由も未解消。収録を分けた実画像テストでの精度と下流 E2E が未確立。
2. **単フレーム `mode: clip` の部分コート棄却は未解決のまま据え置き**: `pipeline.yaml` の既定は依然 `clip` であり、`meiji_4cam` のような部分コートでは `video_shared` を明示指定しないと `124/276` 棄却・停止が起きる。
3. **`video_shared` における動的カメラ移動の自動検知・分割未対応**: `warn` 既定で 159/276 件が警告通過するため、clip 途中の小幅なカメラ移動と隣接線混入の分離は今後の改善課題。
4. **合成単独学習・6 ペア差の因果未特定**: 単一 seed (42)・途中再開・サーフェスと会場/照明/カメラ密度の交絡が残る。
5. **3DGS 合成データの物理限界**: SfM 地面高さ 1–3 cm 誤差、クレー変換の視点間不整合、NHT 近似の 2 mm 境界ジャンプ（C5 本組込み未了）。
