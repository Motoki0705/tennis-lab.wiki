# Wiki 表示方式の比較

検出と姿勢推定の同じ抜粋を使い、表の表示密度、狭幅での可読性、テーマと日本語描画を比較する。

- [画像の比較](#画像の比較) · [Wiki 表](#wiki-表) · [幅とテーマ](#幅とテーマ) · [グラフ](#グラフ) · [階層の比較](#階層の比較)

精度は代表6クリップの 6,844 画像内の対象 26,276 BBox を採点。R50・R75 は IoU 0.50・0.75 の選手 recall。速度は RTX 5060 Ti の固定96画像、画像 B1、PyTorch 4／OpenCV 1 スレッドの同期 wall（ms/画像）。VRAM は NVML のロード直前からの増分。

精度は固定 BBox の B8 予測による疑似GT採点（26,276 BBox、437,714 適格関節）。速度は B1、固定順の先頭300 crop を RTX 5060 Ti で同期計時（ms/人）。VRAM は NVML のデバイス全体のサンプル最大値。B1 で採点した値は未計測。

Recall・PCK は割合を百分率に換算。表の表示精度は Recall・PCK・時間が小数2桁、OKS が5桁、VRAM が整数。太字は丸め前の比較可能行で R50・R75・OKS・PCK が高い値と P50・P95 が低い値。疑似GTは独立した人手正解を持たず、現行経路の観測を使った SMPL 射影に対する一致を測る。

— は同条件の値なし。RT-DETRv4-L TRT16 の 0.00 は実測。旧計時は PyTorch 2 スレッドで同期比較から外す。変換異常のうち FP32 attention で同期計時がある行は診断値。RT-DETRv4-L の同変種は後処理前の出力が NaN。RF-DETR-2XL はライセンスで除外。Sapiens2 は GPU 時間の判断で対象外。両サイズの TRT16 は ReduceMean の軸入力で変換停止。5B PT32 は容量を超える重みのロードを確認した記録。forward・精度の採点は未計測。

[検出条件 CSV](https://github.com/Motoki0705/tennis-lab/blob/8d629a35289f475e514291167435c333876afdd2/knowledge/runs/run-meiji-player-model-comparison/conditions.csv) · [検出の計測契約](https://github.com/Motoki0705/tennis-lab/blob/8d629a35289f475e514291167435c333876afdd2/knowledge/runs/run-meiji-player-model-comparison/README.md) · [姿勢比較 CSV](https://github.com/Motoki0705/tennis-lab/blob/8d629a35289f475e514291167435c333876afdd2/knowledge/runs/run-meiji-topdown-pose-comparison/comparison.csv) · [姿勢の計測契約](https://github.com/Motoki0705/tennis-lab/blob/8d629a35289f475e514291167435c333876afdd2/knowledge/runs/run-meiji-topdown-pose-comparison/README.md) · [Sapiens2 の結果](https://github.com/Motoki0705/tennis-lab/blob/8d629a35289f475e514291167435c333876afdd2/knowledge/runs/run-meiji-topdown-pose-comparison/sapiens2.md#conversion-and-accuracy-evidence)

## 画像の比較

各候補を開くと、ライト／ダークの SVG と PNG が並ぶ。画像リンクで原寸を開く。

### 人物検出

<details><summary>Typst の人物検出表</summary>

#### ライト SVG

[![Typst の人物検出表、ライト SVG。数値と状態は Markdown 表にも掲載](assets/_preview-style-comparison/detection-typst-light.svg)](assets/_preview-style-comparison/detection-typst-light.svg)

#### ライト PNG

[![Typst の人物検出表、ライト PNG。数値と状態は Markdown 表にも掲載](assets/_preview-style-comparison/detection-typst-light.png)](assets/_preview-style-comparison/detection-typst-light.png)

#### ダーク SVG

[![Typst の人物検出表、ダーク SVG。数値と状態は Markdown 表にも掲載](assets/_preview-style-comparison/detection-typst-dark.svg)](assets/_preview-style-comparison/detection-typst-dark.svg)

#### ダーク PNG

[![Typst の人物検出表、ダーク PNG。数値と状態は Markdown 表にも掲載](assets/_preview-style-comparison/detection-typst-dark.png)](assets/_preview-style-comparison/detection-typst-dark.png)

</details>

<details><summary>LuaLaTeX + booktabs の人物検出表</summary>

#### ライト SVG

[![LuaLaTeX + booktabs の人物検出表、ライト SVG。数値と状態は Markdown 表にも掲載](assets/_preview-style-comparison/detection-lualatex-light.svg)](assets/_preview-style-comparison/detection-lualatex-light.svg)

#### ライト PNG

[![LuaLaTeX + booktabs の人物検出表、ライト PNG。数値と状態は Markdown 表にも掲載](assets/_preview-style-comparison/detection-lualatex-light.png)](assets/_preview-style-comparison/detection-lualatex-light.png)

#### ダーク SVG

[![LuaLaTeX + booktabs の人物検出表、ダーク SVG。数値と状態は Markdown 表にも掲載](assets/_preview-style-comparison/detection-lualatex-dark.svg)](assets/_preview-style-comparison/detection-lualatex-dark.svg)

#### ダーク PNG

[![LuaLaTeX + booktabs の人物検出表、ダーク PNG。数値と状態は Markdown 表にも掲載](assets/_preview-style-comparison/detection-lualatex-dark.png)](assets/_preview-style-comparison/detection-lualatex-dark.png)

</details>

<details><summary>Matplotlib の人物検出表</summary>

#### ライト SVG

[![Matplotlib の人物検出表、ライト SVG。数値と状態は Markdown 表にも掲載](assets/_preview-style-comparison/detection-matplotlib-light.svg)](assets/_preview-style-comparison/detection-matplotlib-light.svg)

#### ライト PNG

[![Matplotlib の人物検出表、ライト PNG。数値と状態は Markdown 表にも掲載](assets/_preview-style-comparison/detection-matplotlib-light.png)](assets/_preview-style-comparison/detection-matplotlib-light.png)

#### ダーク SVG

[![Matplotlib の人物検出表、ダーク SVG。数値と状態は Markdown 表にも掲載](assets/_preview-style-comparison/detection-matplotlib-dark.svg)](assets/_preview-style-comparison/detection-matplotlib-dark.svg)

#### ダーク PNG

[![Matplotlib の人物検出表、ダーク PNG。数値と状態は Markdown 表にも掲載](assets/_preview-style-comparison/detection-matplotlib-dark.png)](assets/_preview-style-comparison/detection-matplotlib-dark.png)

</details>

<details><summary>HTML + CSS（Chromium） の人物検出表</summary>

#### ライト SVG

[![HTML + CSS（Chromium） の人物検出表、ライト SVG。数値と状態は Markdown 表にも掲載](assets/_preview-style-comparison/detection-html-css-light.svg)](assets/_preview-style-comparison/detection-html-css-light.svg)

#### ライト PNG

[![HTML + CSS（Chromium） の人物検出表、ライト PNG。数値と状態は Markdown 表にも掲載](assets/_preview-style-comparison/detection-html-css-light.png)](assets/_preview-style-comparison/detection-html-css-light.png)

#### ダーク SVG

[![HTML + CSS（Chromium） の人物検出表、ダーク SVG。数値と状態は Markdown 表にも掲載](assets/_preview-style-comparison/detection-html-css-dark.svg)](assets/_preview-style-comparison/detection-html-css-dark.svg)

#### ダーク PNG

[![HTML + CSS（Chromium） の人物検出表、ダーク PNG。数値と状態は Markdown 表にも掲載](assets/_preview-style-comparison/detection-html-css-dark.png)](assets/_preview-style-comparison/detection-html-css-dark.png)

</details>

### Top-down 2D pose

<details><summary>Typst のTop-down 2D pose表</summary>

#### ライト SVG

[![Typst のTop-down 2D pose表、ライト SVG。数値と状態は Markdown 表にも掲載](assets/_preview-style-comparison/pose-typst-light.svg)](assets/_preview-style-comparison/pose-typst-light.svg)

#### ライト PNG

[![Typst のTop-down 2D pose表、ライト PNG。数値と状態は Markdown 表にも掲載](assets/_preview-style-comparison/pose-typst-light.png)](assets/_preview-style-comparison/pose-typst-light.png)

#### ダーク SVG

[![Typst のTop-down 2D pose表、ダーク SVG。数値と状態は Markdown 表にも掲載](assets/_preview-style-comparison/pose-typst-dark.svg)](assets/_preview-style-comparison/pose-typst-dark.svg)

#### ダーク PNG

[![Typst のTop-down 2D pose表、ダーク PNG。数値と状態は Markdown 表にも掲載](assets/_preview-style-comparison/pose-typst-dark.png)](assets/_preview-style-comparison/pose-typst-dark.png)

</details>

<details><summary>LuaLaTeX + booktabs のTop-down 2D pose表</summary>

#### ライト SVG

[![LuaLaTeX + booktabs のTop-down 2D pose表、ライト SVG。数値と状態は Markdown 表にも掲載](assets/_preview-style-comparison/pose-lualatex-light.svg)](assets/_preview-style-comparison/pose-lualatex-light.svg)

#### ライト PNG

[![LuaLaTeX + booktabs のTop-down 2D pose表、ライト PNG。数値と状態は Markdown 表にも掲載](assets/_preview-style-comparison/pose-lualatex-light.png)](assets/_preview-style-comparison/pose-lualatex-light.png)

#### ダーク SVG

[![LuaLaTeX + booktabs のTop-down 2D pose表、ダーク SVG。数値と状態は Markdown 表にも掲載](assets/_preview-style-comparison/pose-lualatex-dark.svg)](assets/_preview-style-comparison/pose-lualatex-dark.svg)

#### ダーク PNG

[![LuaLaTeX + booktabs のTop-down 2D pose表、ダーク PNG。数値と状態は Markdown 表にも掲載](assets/_preview-style-comparison/pose-lualatex-dark.png)](assets/_preview-style-comparison/pose-lualatex-dark.png)

</details>

<details><summary>Matplotlib のTop-down 2D pose表</summary>

#### ライト SVG

[![Matplotlib のTop-down 2D pose表、ライト SVG。数値と状態は Markdown 表にも掲載](assets/_preview-style-comparison/pose-matplotlib-light.svg)](assets/_preview-style-comparison/pose-matplotlib-light.svg)

#### ライト PNG

[![Matplotlib のTop-down 2D pose表、ライト PNG。数値と状態は Markdown 表にも掲載](assets/_preview-style-comparison/pose-matplotlib-light.png)](assets/_preview-style-comparison/pose-matplotlib-light.png)

#### ダーク SVG

[![Matplotlib のTop-down 2D pose表、ダーク SVG。数値と状態は Markdown 表にも掲載](assets/_preview-style-comparison/pose-matplotlib-dark.svg)](assets/_preview-style-comparison/pose-matplotlib-dark.svg)

#### ダーク PNG

[![Matplotlib のTop-down 2D pose表、ダーク PNG。数値と状態は Markdown 表にも掲載](assets/_preview-style-comparison/pose-matplotlib-dark.png)](assets/_preview-style-comparison/pose-matplotlib-dark.png)

</details>

<details><summary>HTML + CSS（Chromium） のTop-down 2D pose表</summary>

#### ライト SVG

[![HTML + CSS（Chromium） のTop-down 2D pose表、ライト SVG。数値と状態は Markdown 表にも掲載](assets/_preview-style-comparison/pose-html-css-light.svg)](assets/_preview-style-comparison/pose-html-css-light.svg)

#### ライト PNG

[![HTML + CSS（Chromium） のTop-down 2D pose表、ライト PNG。数値と状態は Markdown 表にも掲載](assets/_preview-style-comparison/pose-html-css-light.png)](assets/_preview-style-comparison/pose-html-css-light.png)

#### ダーク SVG

[![HTML + CSS（Chromium） のTop-down 2D pose表、ダーク SVG。数値と状態は Markdown 表にも掲載](assets/_preview-style-comparison/pose-html-css-dark.svg)](assets/_preview-style-comparison/pose-html-css-dark.svg)

#### ダーク PNG

[![HTML + CSS（Chromium） のTop-down 2D pose表、ダーク PNG。数値と状態は Markdown 表にも掲載](assets/_preview-style-comparison/pose-html-css-dark.png)](assets/_preview-style-comparison/pose-html-css-dark.png)

</details>

## Wiki 表

[AsciiDoc](_Preview-Wiki-Style-Comparison-AsciiDoc) · [reStructuredText](_Preview-Wiki-Style-Comparison-RST)

<details><summary>Markdown · 人物検出</summary>

| モデル | Backend | R50 (%) | R75 (%) | P50 (ms) | P95 (ms) | VRAM (MiB) | 状態 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | --- |
| **現行** |  |  |  |  |  |  |  |
| DINO 4scale Swin-L | PT16 | 96.69 | 46.99 | 165.69 | 170.71 | 2406 | 同条件で計測 |
| DINO 4scale Swin-L | TRT16 | 96.67 | **47.07** | 94.79 | 101.53 | 984 | 同条件で計測 |
| **RF-DETR** |  |  |  |  |  |  |  |
| RF-DETR-L | PT16 | 96.82 | 42.03 | 39.77 | 48.48 | 368 | 同条件で計測 |
| RF-DETR-L | TRT16 | 96.81 | 42.09 | **26.43** | **33.46** | 142 | 同条件で計測 |
| RF-DETR-2XL | TRT16 | — | — | — | — | — | ライセンス除外 |
| **EdgeCrafter** |  |  |  |  |  |  |  |
| ECDet-L O365 | PT16 | **98.19** | 44.88 | 52.91 | 63.14 | 324 | 同条件で計測 |
| ECDet-L O365 | TRT16 | 63.02 | 21.53 | — | — | — | 変換異常・旧計時 |
| ECDet-L O365 | TRT16+FP32 attn | 81.04 | 32.56 | 31.48 | 34.10 | 172 | 変換異常・診断のみ |
| **RT-DETRv4** |  |  |  |  |  |  |  |
| RT-DETRv4-L | PT16 | 98.12 | 45.57 | 53.67 | 60.03 | 338 | 同条件で計測 |
| RT-DETRv4-L | TRT16 | 0.00 | 0.00 | — | — | — | 変換異常・旧計時 |
| RT-DETRv4-L | TRT16+FP32 attn | — | — | — | — | — | 変換異常・実行不能 |

</details>

<details><summary>Markdown · Top-down 2D pose</summary>

| モデル | Backend | 平均 OKS | PCK 0.10 (%) | P50 (ms/人) | P95 (ms/人) | NVML (MiB) | 欠測関節 | 状態 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| **現行** |  |  |  |  |  |  |  |  |
| ViTPose-H（flip あり） | PT16 | 0.77778 | 79.48 | 22.17 | 28.72 | 4388 | 0 | 速度 B1・精度 B8 |
| ViTPose-H（flip あり） | TRT16 | 0.77777 | **79.48** | 12.64 | 13.47 | 1752 | 0 | 速度 B1・精度 B8 |
| **RTMPose** |  |  |  |  |  |  |  |  |
| RTMPose-M | PT16 | 0.75193 | 76.12 | 31.04 | 42.98 | 528 | 0 | 速度 B1・精度 B8 |
| RTMPose-M | TRT16 | 0.75181 | 76.12 | **7.28** | 14.22 | 548 | 1 | 速度 B1・精度 B8 |
| RTMPose-X | PT16 | 0.76831 | 77.81 | 35.76 | 83.82 | 610 | 0 | 速度 B1・精度 B8 |
| RTMPose-X | TRT16 | 0.76826 | 77.80 | 9.01 | **12.11** | 698 | 0 | 速度 B1・精度 B8 |
| **PMPose** |  |  |  |  |  |  |  |  |
| PMPose-L | PT16 | 0.77662 | 78.76 | 65.68 | 115.16 | 1334 | 0 | 速度 B1・精度 B8 |
| PMPose-L | TRT16 | 0.77662 | 78.75 | 30.98 | 50.31 | 1292 | 0 | 速度 B1・精度 B8 |
| PMPose-H | PT16 | 0.78084 | 79.48 | 60.98 | 93.20 | 2206 | 0 | 速度 B1・精度 B8 |
| PMPose-H | TRT16 | **0.78085** | 79.48 | 41.25 | 49.84 | 2044 | 0 | 速度 B1・精度 B8 |
| **Sapiens2（比較対象外）** |  |  |  |  |  |  |  |  |
| Sapiens2-1B | PT32 | — | — | — | — | — | — | 中止・採点なし |
| Sapiens2-1B | PT16 | — | — | — | — | — | — | 取消・未計測 |
| Sapiens2-1B | TRT16 | — | — | — | — | — | — | 変換停止・取消 |
| Sapiens2-5B | PT32 | — | — | — | — | — | — | 重みロードのみ |
| Sapiens2-5B | PT16 | — | — | — | — | — | — | 取消・未計測 |
| Sapiens2-5B | TRT16 | — | — | — | — | — | — | 変換停止・取消 |

</details>

<details><summary>HTML · 人物検出</summary>

<table class="wiki-style-probe" id="wiki-style-probe" style="border:3px solid #1766a1" border="7" cellspacing="0" cellpadding="2" width="95%" data-probe="wiki-style" aria-label="HTML 表の属性確認">
<caption>HTML 表 · 人物検出</caption>
<thead><tr><th scope="col">モデル</th><th scope="col">Backend</th><th scope="col">R50 (%)</th><th scope="col">R75 (%)</th><th scope="col">P50 (ms)</th><th scope="col">P95 (ms)</th><th scope="col">VRAM (MiB)</th><th scope="col">状態</th></tr></thead>
<tbody>
<tr><th scope="rowgroup" colspan="8">現行</th></tr>
<tr><td>DINO 4scale Swin-L</td><td>PT16</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">96.69</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">46.99</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">165.69</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">170.71</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">2406</td><td>同条件で計測</td></tr>
<tr><td>DINO 4scale Swin-L</td><td>TRT16</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">96.67</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa"><strong>47.07</strong></td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">94.79</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">101.53</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">984</td><td>同条件で計測</td></tr>
<tr><th scope="rowgroup" colspan="8">RF-DETR</th></tr>
<tr><td>RF-DETR-L</td><td>PT16</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">96.82</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">42.03</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">39.77</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">48.48</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">368</td><td>同条件で計測</td></tr>
<tr><td>RF-DETR-L</td><td>TRT16</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">96.81</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">42.09</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa"><strong>26.43</strong></td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa"><strong>33.46</strong></td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">142</td><td>同条件で計測</td></tr>
<tr><td>RF-DETR-2XL</td><td>TRT16</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td>ライセンス除外</td></tr>
<tr><th scope="rowgroup" colspan="8">EdgeCrafter</th></tr>
<tr><td>ECDet-L O365</td><td>PT16</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa"><strong>98.19</strong></td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">44.88</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">52.91</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">63.14</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">324</td><td>同条件で計測</td></tr>
<tr><td>ECDet-L O365</td><td>TRT16</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">63.02</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">21.53</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td>変換異常・旧計時</td></tr>
<tr><td>ECDet-L O365</td><td>TRT16+FP32 attn</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">81.04</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">32.56</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">31.48</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">34.10</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">172</td><td>変換異常・診断のみ</td></tr>
<tr><th scope="rowgroup" colspan="8">RT-DETRv4</th></tr>
<tr><td>RT-DETRv4-L</td><td>PT16</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">98.12</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">45.57</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">53.67</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">60.03</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">338</td><td>同条件で計測</td></tr>
<tr><td>RT-DETRv4-L</td><td>TRT16</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">0.00</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">0.00</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td>変換異常・旧計時</td></tr>
<tr><td>RT-DETRv4-L</td><td>TRT16+FP32 attn</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td>変換異常・実行不能</td></tr>
</tbody>
</table>

</details>

<details><summary>HTML · Top-down 2D pose</summary>

<table class="wiki-style-probe" id="wiki-style-probe" style="border:3px solid #1766a1" border="7" cellspacing="0" cellpadding="2" width="95%" data-probe="wiki-style" aria-label="HTML 表の属性確認">
<caption>HTML 表 · Top-down 2D pose</caption>
<thead><tr><th scope="col">モデル</th><th scope="col">Backend</th><th scope="col">平均 OKS</th><th scope="col">PCK 0.10 (%)</th><th scope="col">P50 (ms/人)</th><th scope="col">P95 (ms/人)</th><th scope="col">NVML (MiB)</th><th scope="col">欠測関節</th><th scope="col">状態</th></tr></thead>
<tbody>
<tr><th scope="rowgroup" colspan="9">現行</th></tr>
<tr><td>ViTPose-H（flip あり）</td><td>PT16</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">0.77778</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">79.48</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">22.17</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">28.72</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">4388</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">0</td><td>速度 B1・精度 B8</td></tr>
<tr><td>ViTPose-H（flip あり）</td><td>TRT16</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">0.77777</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa"><strong>79.48</strong></td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">12.64</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">13.47</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">1752</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">0</td><td>速度 B1・精度 B8</td></tr>
<tr><th scope="rowgroup" colspan="9">RTMPose</th></tr>
<tr><td>RTMPose-M</td><td>PT16</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">0.75193</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">76.12</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">31.04</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">42.98</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">528</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">0</td><td>速度 B1・精度 B8</td></tr>
<tr><td>RTMPose-M</td><td>TRT16</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">0.75181</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">76.12</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa"><strong>7.28</strong></td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">14.22</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">548</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">1</td><td>速度 B1・精度 B8</td></tr>
<tr><td>RTMPose-X</td><td>PT16</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">0.76831</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">77.81</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">35.76</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">83.82</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">610</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">0</td><td>速度 B1・精度 B8</td></tr>
<tr><td>RTMPose-X</td><td>TRT16</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">0.76826</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">77.80</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">9.01</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa"><strong>12.11</strong></td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">698</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">0</td><td>速度 B1・精度 B8</td></tr>
<tr><th scope="rowgroup" colspan="9">PMPose</th></tr>
<tr><td>PMPose-L</td><td>PT16</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">0.77662</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">78.76</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">65.68</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">115.16</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">1334</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">0</td><td>速度 B1・精度 B8</td></tr>
<tr><td>PMPose-L</td><td>TRT16</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">0.77662</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">78.75</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">30.98</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">50.31</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">1292</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">0</td><td>速度 B1・精度 B8</td></tr>
<tr><td>PMPose-H</td><td>PT16</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">0.78084</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">79.48</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">60.98</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">93.20</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">2206</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">0</td><td>速度 B1・精度 B8</td></tr>
<tr><td>PMPose-H</td><td>TRT16</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa"><strong>0.78085</strong></td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">79.48</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">41.25</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">49.84</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">2044</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">0</td><td>速度 B1・精度 B8</td></tr>
<tr><th scope="rowgroup" colspan="9">Sapiens2（比較対象外）</th></tr>
<tr><td>Sapiens2-1B</td><td>PT32</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td>中止・採点なし</td></tr>
<tr><td>Sapiens2-1B</td><td>PT16</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td>取消・未計測</td></tr>
<tr><td>Sapiens2-1B</td><td>TRT16</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td>変換停止・取消</td></tr>
<tr><td>Sapiens2-5B</td><td>PT32</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td>重みロードのみ</td></tr>
<tr><td>Sapiens2-5B</td><td>PT16</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td>取消・未計測</td></tr>
<tr><td>Sapiens2-5B</td><td>TRT16</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td align="right" style="padding:1px;text-align:end" bgcolor="#eaf3fa">—</td><td>変換停止・取消</td></tr>
</tbody>
</table>

</details>

## 幅とテーマ

### 狭幅での分割

同じ人物検出の行を精度表と速度表に分ける。状態と VRAM は上の全列のテキスト表から追える。

[![人物検出の狭幅向け精度表。R50とR75](assets/_preview-style-comparison/detection-quality-narrow-typst-light.svg)](assets/_preview-style-comparison/detection-quality-narrow-typst-light.svg)

[![人物検出の狭幅向け速度表。P50とP95](assets/_preview-style-comparison/detection-speed-narrow-typst-light.svg)](assets/_preview-style-comparison/detection-speed-narrow-typst-light.svg)

[精度の PNG](assets/_preview-style-comparison/detection-quality-narrow-typst-light.png) · [速度の PNG](assets/_preview-style-comparison/detection-speed-narrow-typst-light.png)

<details><summary>画像の相対参照</summary>

![Markdownの相対ファイル参照](assets/_preview-style-comparison/detection-quality-narrow-typst-light.svg)
![Markdownのドット相対ファイル参照](./assets/_preview-style-comparison/detection-quality-narrow-typst-light.svg)
[[assets/_preview-style-comparison/detection-quality-narrow-typst-light.svg|alt=Wiki 画像記法での相対参照]]
![raw 直リンクのSVG](https://raw.githubusercontent.com/wiki/Motoki0705/tennis-lab/assets/_preview-style-comparison/detection-quality-narrow-typst-light.svg)
![raw.github.com 経由のSVG](https://raw.github.com/wiki/Motoki0705/tennis-lab/assets/_preview-style-comparison/detection-quality-narrow-typst-light.svg)

</details>

<details><summary>picture とテーマフラグ</summary>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/_preview-style-comparison/detection-typst-dark.svg">
  <img src="assets/_preview-style-comparison/detection-typst-light.svg" alt="picture の日本語・ライトとダークの切替確認">
</picture>

![テーマフラグ ライト SVG](assets/_preview-style-comparison/detection-typst-light.svg#gh-light-mode-only)
![テーマフラグ ダーク SVG](assets/_preview-style-comparison/detection-typst-dark.svg#gh-dark-mode-only)

</details>

## グラフ

検出図は同じ計時境界で精度と速度が揃った14点。変換異常4点を × で表示して順位から外し、残る10点で同期 wall P50 の最小化と R50 の最大化を比較。破線は観測点の非支配集合を結ぶ。PT32 旧計時、同条件で未計時、変換異常で実行不能、ライセンス除外は別掲。縦軸を拡大した右図は R50 96–99% の表示範囲。精度は独立した GT に対する値ではない。

1 RF-DETR-L TRT16、2 RF-DETR-L PT16、3 ECDet-X O365 PT16、4 ECDet-L O365 PT16

[![人物検出の同期wall P50対疑似GT Recall。正常点のParetoと変換異常の診断点](assets/_preview-style-comparison/detection-recall-wall-matplotlib-light.svg)](assets/_preview-style-comparison/detection-recall-wall-matplotlib-light.svg)

<details><summary>この図のダーク SVG と PNG</summary>

[![人物検出の同期wall P50対疑似GT Recall。正常点のParetoと変換異常の診断点 · ダーク SVG](assets/_preview-style-comparison/detection-recall-wall-matplotlib-dark.svg)](assets/_preview-style-comparison/detection-recall-wall-matplotlib-dark.svg)

[![人物検出の同期wall P50対疑似GT Recall。正常点のParetoと変換異常の診断点 · ライト PNG](assets/_preview-style-comparison/detection-recall-wall-matplotlib-light.png)](assets/_preview-style-comparison/detection-recall-wall-matplotlib-light.png)

[![人物検出の同期wall P50対疑似GT Recall。正常点のParetoと変換異常の診断点 · ダーク PNG](assets/_preview-style-comparison/detection-recall-wall-matplotlib-dark.png)](assets/_preview-style-comparison/detection-recall-wall-matplotlib-dark.png)

</details>

<details><summary>検出図の数値</summary>

| モデル | Backend | P50 (ms/画像) | R50 (%) | 表示 |
| --- | --- | ---: | ---: | --- |
| DINO 4scale Swin-L | PT16 | 165.69 | 96.69 | 比較 |
| DINO 4scale Swin-L | TRT16 | 94.79 | 96.67 | 比較 |
| RF-DETR-L | PT16 | 39.77 | 96.82 | Pareto |
| RF-DETR-L | TRT16 | 26.43 | 96.81 | Pareto |
| ECDet-L COCO | PT16 | 53.61 | 97.61 | 比較 |
| ECDet-L COCO | TRT16+FP32 attn | 45.78 | 83.05 | 診断 |
| ECDet-X COCO | PT16 | 52.45 | 97.58 | 比較 |
| ECDet-X COCO | TRT16+FP32 attn | 32.97 | 78.25 | 診断 |
| ECDet-L O365 | PT16 | 52.91 | 98.19 | Pareto |
| ECDet-L O365 | TRT16+FP32 attn | 31.48 | 81.04 | 診断 |
| ECDet-X O365 | PT16 | 50.75 | 97.97 | Pareto |
| ECDet-X O365 | TRT16+FP32 attn | 32.11 | 45.46 | 診断 |
| RT-DETRv4-L | PT16 | 53.67 | 98.12 | 比較 |
| RT-DETRv4-X | PT16 | 58.16 | 97.97 | 比較 |

</details>

ViTPose-H flipありのバーは速度だけを表示。固定順の先頭300 crop（B1）または384 crop（B4/B8）、RTX 5060 Ti、条件当たり30回のウォームアップと300反復。P50 を各人物 batch で割った ms/人。PT32 の同条件計時は未計測。 [計時 CSV](https://github.com/Motoki0705/tennis-lab/blob/8d629a35289f475e514291167435c333876afdd2/knowledge/runs/run-person-model-speed-low-precision/cases.csv)

[![ViTPose-H flipありの人物batch 1、4、8におけるPT16とTRT16の同期wall P50](assets/_preview-style-comparison/vitpose-backend-wall-matplotlib-light.svg)](assets/_preview-style-comparison/vitpose-backend-wall-matplotlib-light.svg)

<details><summary>この図のダーク SVG と PNG</summary>

[![ViTPose-H flipありの人物batch 1、4、8におけるPT16とTRT16の同期wall P50 · ダーク SVG](assets/_preview-style-comparison/vitpose-backend-wall-matplotlib-dark.svg)](assets/_preview-style-comparison/vitpose-backend-wall-matplotlib-dark.svg)

[![ViTPose-H flipありの人物batch 1、4、8におけるPT16とTRT16の同期wall P50 · ライト PNG](assets/_preview-style-comparison/vitpose-backend-wall-matplotlib-light.png)](assets/_preview-style-comparison/vitpose-backend-wall-matplotlib-light.png)

[![ViTPose-H flipありの人物batch 1、4、8におけるPT16とTRT16の同期wall P50 · ダーク PNG](assets/_preview-style-comparison/vitpose-backend-wall-matplotlib-dark.png)](assets/_preview-style-comparison/vitpose-backend-wall-matplotlib-dark.png)

</details>

<details><summary>速度図の数値</summary>

| Backend | 人物 batch | P50 (ms/人) | 固定入力数 |
| --- | ---: | ---: | ---: |
| PT16 | 1 | 22.17 | 300 |
| PT16 | 4 | 15.86 | 384 |
| PT16 | 8 | 16.34 | 384 |
| TRT16 | 1 | 12.64 | 300 |
| TRT16 | 4 | 8.77 | 384 |
| TRT16 | 8 | 8.16 | 384 |

</details>

## 階層の比較

<details><summary>multiview-v1 · ファイルと依存関係</summary>

- `videos/video_000/clips/clip_XXX/`
  - `media/` · 同期映像
    - `cam0.mp4` … `cam3.mp4`
  - `scene/` · 復元成果
    - `scene.json` · 採用成果の索引
    - `exports/<artifact>/`
      - `scene.npz`
      - `scene.metadata.json`

<details><summary>ツリーのテキスト表示</summary>

```text
clip_XXX/
├── media/
│   └── camN.mp4
└── scene/
    ├── scene.json
    └── exports/<artifact>/
        ├── scene.npz
        └── scene.metadata.json
```

</details>

</details>

<details><summary>空行を省いた場合の確認</summary>
- この行の Markdown リスト化を確認
  - この行の入れ子化を確認
</details>

```mermaid
flowchart TD
    V1["multiview-v1 · 同期映像と復元"]
    V1 --> V2["multiview-v2 · ボール3クリップ更新"]
    V1 --> Eval["人物評価v1 · 固定入力と疑似GT"]
    V2 --> HF["Hugging Face 配布版"]
```

v1 から v2 と人物評価v1 が派生し、配布版は v2 から作成。
[ベンチマークの仕様](Meiji-4cam-Benchmarks)
