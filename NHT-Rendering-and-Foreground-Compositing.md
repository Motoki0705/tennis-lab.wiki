# NHT レンダリング契約と動的前景合成の限界

NHT の RGB・alpha・期待深度は、視線方向の背景全体を集約した出力です。ネットの後ろに人物やボールを置く合成には、前景までの透過率と色を別に評価する必要があります。

## 1. RGB・alpha・expected depth が持つ情報

採用済みの B00〜B03 export で `NHTRenderClient` が使う公開配列は次の3つです。

- **`rgb.npy`**
  - 全背景の Gaussian から蓄積した調和特徴を、ビュー依存の非線形 shader で復号した float32 RGB。符号化は学習画像に由来し、物理的な linear-light や alpha との関連付けの保証はありません。
- **`alpha.npy`**
  - 視線全体で積算した Gaussian の opacity。ネットとその奥の面の寄与を含みます。
- **`depth.npy`（`expected_depth`）**
  - 透過率を含む重み `w_i` で得る期待 camera z-depth `sum(w_i * z_i) / sum(w_i)`。不透明 z-buffer が返す最近面の z や斜めの視線に沿う距離とは異なる量です。NHT 単位から m への変換で変わるのは単位だけです。

```mermaid
---
config:
  flowchart:
    nodeSpacing: 16
    padding: 8
---
flowchart TD
    Camera["カメラの1画素の視線"] --> Net["手前の半透明ネット"]
    Net -.-> Plane["前景を挿入する深度"]
    Plane -.-> Background["奥の背景面"]
    Net -->|前景までの寄与| Prefix["prefixの特徴<br/>透過率"]
    Net --> Full["全背景特徴<br/>全背景alpha"]
    Background --> Full
    Full --> Shader["非線形shaderで<br/>全背景RGBを復号"]
    Full --> Depth["全視線にわたる<br/>期待camera z"]
```

不透明な前景を途中に置くと、前景より手前にあるネットなどの色は残り、手前の透過率に応じて前景が見える。全背景の集約結果から、任意の前景深度までの寄与を求めることはできない。#1728 の反例では、赤半透明層（alpha 0.5、z=2）＋赤不透明層（z=8）と、赤不透明層1枚（z=5）は同じ赤 RGB・alpha 1・期待深度5になる。z=4 に緑の前景を挿入すると、前者は赤半分と緑半分、後者は緑だけが正解となる。[公開配列の意味](https://github.com/Motoki0705/tennis-lab/blob/main/src/synthetic_data_generation/rendering/nht/README.ja.md) · [反例と検証（syn:000030）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/synthetic_data_generation/000030-run-player-depth-compositing-20261108.md)

B00 の実描画では、zero 特徴の空 prefix でも shader が RGB **0.23〜0.70** を出力し、特徴の混合を復号した結果と復号色を線形に混ぜた結果の差は最大 **0.190**。eye 0 の投影ネット帯では全 alpha 平均が **0.9999**、前景までの prefix alpha が6 mで **0.050**、10 mで **0.402** だった。ネットより奥の Gaussian の寄与で全 alpha はほぼ1になる。この帯では投影位置をもとに opacity の深度変化を調べた。[実背景の probe](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-player-depth-compositing-20261108/README.md)

## 2. 再学習せずに使う3種の prefix 近似

人間の「再学習せず近似で進める」判断を受け、同じ学習済み shader `D` で3案を比べた。`F_<` は前景より手前の蓄積特徴、`a=1−T_<` は prefix opacity、`A` は全背景 alpha。表の差は0〜1の符号化 RGB で測った。[近似の選定（syn:000031）](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/synthetic_data_generation/000031-run-player-prefix-approximation-20261108.md) · [人間の判断](https://github.com/Motoki0705/tennis-lab/issues/1723#issuecomment-6722754922)

| 候補 | 全 prefix と元 RGB の最大差 | opacity 減衰時の代理色の最大差 |
|---|---:|---:|
| W | 0.02032 | 0.52783 |
| N | 0.01922 | 0.00073 |
| R | **0.0** | **0.00061** |

- **W・alpha 掛け直し**。代理色は `D(F_<)`、混合重みは `a`。両基準を超過し棄却しました。
- **N・特徴を単純に正規化**。代理色は `D(F_< / a)`、混合重みは `a`。全 prefix の再現基準を超過し棄却しました。
- **R・full-alpha closure**。代理色は `D(A F_< / a)`、混合重みは `a/A`。**C5 向けの近似に採択**しました。

採択名は **`nht_prefix_alpha_closed_srgb_v1`**。空 prefix は前景色をそのまま使い、全 prefix では `a=A` となって元の shader 入力と背景色に戻る。実測で両極限の最大差は0.0、前景のない画素・mask 外でも元 RGB と一致した。混合は sRGB を仮定して双方の色を線形化し、合成後に符号化し直す。`a/A` は近似用の混合重みで、選定基準は両極限の再現や数値安定性。局所色との精度は未測定。[3候補の数値](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-player-prefix-approximation-20261108/README.md) · [式と色・座標の契約](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-player-depth-compositing-20261108/contract.md#c5-approximation)

B00 の3視点・54配置の probe では、ネットより奥に球を置くと3視点とも prefix alpha 平均が0.02以上増えた。共通 SSAA2（縦横2倍）の2視点×8位置では、細い解析球が各配置で **4〜13 working sample** 残った。これは解析球・人物シルエットでの確認で、実人物の輪郭や小球のちらつきは実動画での確認が残る。[ネット前後・細球の実測](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-player-prefix-approximation-20261108/README.md)

> [!WARNING]
> Gaussian 中心の camera z で寄与を丸ごと選ぶため、前景が大きい Gaussian の中心を **2 mm** 跨ぐだけで、prefix alpha が最大 **0.797**、RGB が最大 **0.617** 跳んだ。ray 上の Gaussian 密度の頂点（ray-peak）と平均 z による前後順は **388/576 sample** で異なった。ネットや輪郭付近での突然の遮蔽・誤順序が既知の故障モード。[故障条件の実測](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-player-prefix-approximation-20261108/README.md)

## 3. 主系の Court データ生成との境界

現行の合成データ生成は `request.targets=[court]` だけを扱う。BLCS / PLCS 向け RGB 生成、動的前景合成とその設定は主系から撤去済み。Court 教師の生成は公開 NHT 描画を使い、前景の深度入力や遮蔽合成を必要としない。[主系の対象範囲](https://github.com/Motoki0705/tennis-lab/blob/main/src/synthetic_data_generation/README.md#court-detection-dataset) · [3DGS アライメントと教師生成](Synthetic-3DGS-Alignment-and-Generation)

C4（#1728）で完了したのは方式の調査・近似の選定。C5（#1729）の前景深度ごとの特徴・透過率取得、公開 API、背景と前景の共通サンプルでの本実装は別系統の未接続範囲にある。C3 の受入と第2フェーズ動画の人間確認も独立した条件として追跡する。[C5 の残作業](https://github.com/Motoki0705/tennis-lab/issues/1729) · [主系からの境界と未達項目](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/summary.md#合成データ生成synthetic_data_generation)

## 出典・関連ページ

- NHT の公開出力とレンダリング仕様。 [`rendering/nht/README.ja.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/synthetic_data_generation/rendering/nht/README.ja.md)
- 合成データ生成の全体仕様。 [`synthetic_data_generation/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/synthetic_data_generation/README.md)
- C5 の近似と検証条件。 [C5 の研究契約](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-player-depth-compositing-20261108/contract.md#c5-approximation)
- コート検出の全体構成と年表。 [コート検出の概要と9フェーズ年表（Pillar II）](Court-Detection-Overview)
