# 人物モデル比較の方法（疑似GT・採点・速度計測・出力差）

固定した代表6クリップから検出・2D姿勢の採点対象を決めました。配置済み SMPL に由来する疑似GTを使い、速度は用途別の固定入力で測定します。

## 代表6クリップと固定入力

`meiji_4cam/multiview-v1` の69クリップから、撮影距離、選手の重なり、身体配置の欠け、高速動作、長いラリーを含む6クリップを選びました。v1/v2 の系譜と利用条件はベンチマークのページを参照してください。v2 のボール修正対象は代表6クリップに含まれず、この比較は v1 の版に固定しています。 [Meiji 4cam ベンチマーク](Meiji-4cam-Benchmarks)・[#2492 の母集団と選定](https://github.com/Motoki0705/tennis-lab/issues/2492)

<details>
<summary>代表6クリップの選定理由と観測数</summary>

- **`clip_003`**。全員の身体配置が有効な基準例。
  - 元フレーム 369、評価時刻 185、4人の配置が有効 369 / 369、観測の重なり 42 / 369、観測 BBox 高さ中央値 70.59 px。
- **`clip_057`**。選手同士の重なりが最多。
  - 元フレーム 285、評価時刻 143、4人の配置が有効 283 / 285、観測の重なり 108 / 285、観測 BBox 高さ中央値 71.20 px。
- **`clip_004`**。選手同士の重なりと身体配置の欠け。
  - 元フレーム 586、評価時刻 294、4人の配置が有効 388 / 586、観測の重なり 207 / 586、観測 BBox 高さ中央値 67.99 px。
- **`clip_013`**。身体配置の欠けが多い。
  - 元フレーム 469、評価時刻 235、4人の配置が有効 195 / 469、観測の重なり 129 / 469、観測 BBox 高さ中央値 68.98 px。
- **`clip_040`**。小人物と速い動き。
  - 元フレーム 417、評価時刻 209、4人の配置が有効 414 / 417、観測の重なり 80 / 417、観測 BBox 高さ中央値 65.70 px。
- **`clip_028`**。長いラリーで時間方向を確認。
  - 元フレーム 1,288、評価時刻 645、4人の配置が有効 1,281 / 1,288、観測の重なり 78 / 1,288、観測 BBox 高さ中央値 67.68 px。

</details>

代表6クリップは合計3,414元フレームです。クリップごとに、選手別の保存済み GVHMR 推論インデックスの和集合を取り、1,711時刻 × cam0〜cam3 で6,844画像を固定しました。おおむね30 fpsの格子ですが、正確な元フレーム番号は保存済みインデックスで決まります。選手ごとに実推論フレームだけを使い、補間のみの身体は評価から外します。重なりの件数は、いずれかのカメラで観測関節の外接枠同士が IoU 0.10 を超えた元フレーム数です。 [選定記録](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-multiview-player-evaluation/publication.json)・[品質監査ノード](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000084-run-meiji-multiview-player-evaluation.md)

<details>
<summary>固定入力の用途と manifest の SHA-256</summary>

- `meiji_4cam/multiview-v1`。採用済み scene と元画像の出典。
  - SHA-256 `b9a33f87ac980c55ebc285c9a5a6f5edd657687be920aea2e14857c1ee845a45`
- `meiji_4cam/multiview-player-evaluation-v1`。検出・姿勢の評価画像、疑似GT、品質マスク。
  - SHA-256 `3dc496513380a39d4511ff7f8711f4192eababa5109f6a0506f88a60baa70580`
- `meiji_4cam/multiview-player-evaluation-v1/body-recovery-inputs`。選手・選択視点・時刻・crop・校正・上流の成果を照合する身体復元用入力。
  - SHA-256 `0b823674c269b395f2e67de2cb84851e8dcba7409b928ced92b69639480c939f`
- `meiji_4cam/person-model-speed-v1`。速度専用の全画面・人物 crop・身体系列。
  - SHA-256 `64c74d75e5f1afe869911f1620b9c8e8a793fc4c4e4ac830f4abd97b21fb1a62`

[評価バンドルの記録](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000084-run-meiji-multiview-player-evaluation.md)・[速度入力の manifest](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-person-model-speed-baseline/inputs/manifest.json)

</details>

## 疑似GTの生成

```mermaid
flowchart TD
    Obs["DINO と ViTPose<br/>による人物観測"]
    Tri["選手対応と<br/>COCO17 三角測量"]
    Body["HMR2 特徴と<br/>GVHMR の身体推定"]
    Place["姿勢を保ち<br/>コート座標系に身体を配置"]
    Mesh["配置済み SMPL から<br/>COCO17 を復元"]
    Cam["保存済み校正で<br/>各カメラの元画像へ射影"]
    Gate["観測支持・可視性の<br/>条件で採点対象を固定"]
    Box["疑似 BBox と<br/>2D関節・品質マスク"]
    Obs --> Tri
    Obs --> Body
    Tri --> Place
    Body --> Place
    Place --> Mesh --> Cam --> Gate --> Box
    Obs -->|"観測有無"| Gate
```

1. 採用済みの GVHMR 区間、SMPL、身体配置がそろった選手・時刻を使います。レンダラーと同じ配置合成で、配置時のスケールが反映済みの頂点を使います。SMPL joint 0 を原点に補償回転の逆、Y-up から Z-up、コート yaw を適用します。
2. 固定された回帰行列で root 相対の SMPL 頂点から COCO17 を得て、コート上の root 位置を一度加えます。顔と左右を含む17点の順序を検証済みです。
3. `court_reference.camera_fits` の無歪み pinhole 校正で、1,920 × 1,080 の元画像座標へ投影します。カメラの前方かどうかを正深度で判定し、画像内かどうかも保存します。
4. 画像内・正深度の関節が12点以上ある場合、その外接矩形を左右に幅の10%ずつ、上下に高さの10%ずつ拡張し、画像の境界でクリップします。選手検出の採点には BBox の品質条件も適用します。

[生成コード](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-multiview-player-evaluation/build.py)・[射影・品質マスクの実装](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/evaluation/player_pose/reference.py)・[標準経路の仕様](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/README.md)

### 品質マスクと母数

- **検出**では人物観測が2視点以上あり、推定遮蔽を除いた画像内関節が12点以上ある箱が採点対象です。そのカメラに ViTPose 観測がない BBox も、条件を満たした465件が残ります。
- **pose**では有効な BBox と、関節の同じ視点での観測、および2視点以上の関節観測を求めます。参照関節が採点対象外なら、その関節をモデルの失敗には数えません。
- **選手間の遮蔽疑い**は、同じ視点で関節観測がなく、投影点が手前選手の胴体三角形内にあり、深度差が0.25 m以上のときに付けます。画像内で観測がなく遮蔽の根拠が足りない点は「判定不能」です。
- **除外コード**は複数該当時にコードの昇順で先に当てはまった除外理由を記録します。コード0は採点対象です。候補の予測で評価マスクを更新しません。

<details>
<summary>BBoxの品質コードと件数</summary>

| コード | 理由 | BBox 件数 |
| ---: | --- | ---: |
| 0 | 採点対象 | 26,276 |
| 1 | GVHMR 欠測 | 908 |
| 2 | SMPL 無効 | 80 |
| 3 | 正深度関節不足 | 0 |
| 4 | 画像内関節不足 | 112 |
| 5 | 退化した BBox | 0 |
| 6 | 遮蔽疑いを除くと関節不足 | 0 |
| 7 | 人物の支持視点不足 | 0 |

</details>

<details>
<summary>関節の品質コードと件数</summary>

| コード | 理由 | 関節 件数 |
| ---: | --- | ---: |
| 0 | 採点対象 | 437,714 |
| 1 | GVHMR 欠測 | 15,436 |
| 2 | SMPL 無効 | 1,360 |
| 3 | カメラの後方 | 0 |
| 4 | 画面外 | 1,971 |
| 5 | 選手間の遮蔽疑い | 634 |
| 6 | 可視性が判定不能 | 8,000 |
| 7 | 関節の支持視点不足 | 2 |
| 8 | BBox が除外 | 275 |

</details>

<!-- wiki-assets:begin person-model-comparison-methods/evaluation-cohort -->

### 疑似GT の採点対象と除外

![疑似GT の採点対象と除外。1,711 時刻・6,844 画像。各クリップの全カメラ・選手の件数を集計。 固定マスクの除外理由は正本を参照。参照のない人物のラベル状態は不明。 数値と状態は直下のテキスト表を参照。](assets/person-model-comparison-methods/evaluation-cohort.svg)

[SVG 原寸](assets/person-model-comparison-methods/evaluation-cohort.svg) · [互換 PNG](assets/person-model-comparison-methods/evaluation-cohort.png)

1,711 時刻・6,844 画像。各クリップの全カメラ・選手の件数を集計。 固定マスクの除外理由は正本を参照。参照のない人物のラベル状態は不明。

<details>
<summary>疑似GT の採点対象と除外のテキスト表</summary>

| クリップ | 採点 BBox | 除外 BBox | 採点関節 | 除外関節 |
| --- | ---: | ---: | ---: | ---: |
| clip 003 | 2960 | 0 | 49571 | 749 |
| clip 057 | 2246 | 42 | 37939 | 957 |
| clip 004 | 4297 | 407 | 70243 | 9725 |
| clip 013 | 3184 | 576 | 50999 | 12921 |
| clip 040 | 3340 | 4 | 56231 | 617 |
| clip 028 | 10249 | 71 | 172731 | 2709 |

</details>

<!-- wiki-assets:end person-model-comparison-methods/evaluation-cohort -->

6クリップ合計は、採点 BBox 26,276 件・除外 1,100 件、採点関節 437,714 点・除外 27,678 点です。BBox のコードは 0〜7 です。

全6,844画像を入力コホートに保持しています。参照のない人やフレームを背景の正解へ読み替える扱いはありません。身体入力のリクエストは6,617件で、共通評価時刻における選手・時刻の欠測は227件でした。 [クリップ・カメラ・選手別の品質集計](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-multiview-player-evaluation/quality_counts.csv)・[入力の構成](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-multiview-player-evaluation/bundle-layout.md)

### 座標の監査と循環性

固定した1フレームの独立計算との最大差は 4.60×10⁻⁷ m、OpenCV との全カメラでの投影差は 10⁻⁶ px 未満でした。投影したメッシュの外接 BBox と疑似 BBox の IoU 中央値は、各辺の余白 0% / 5% / 10% / 15% / 20% で 0.6745 / 0.8151 / 0.8756 / 0.8110 / 0.7314 でした。撮影画像における人手の全身枠はここでは得ていません。 [射影監査の数値](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-multiview-player-evaluation/projection_audit.json)

三角測量 COCO17 と ViTPose の座標は参照との残差を診断するために使い、疑似GTの座標への代入や欠測補完には使いません。ViTPose 観測と疑似GTの中央値 / P95 は 3.43 / 12.03 px、三角測量骨格の射影との差は 2.18 / 9.27 px でした。保存済み観測を使った smoke 採点は、候補の正式な対照推論とは別の確認です。 [座標の品質監査](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000084-run-meiji-multiview-player-evaluation.md)・[smoke 採点](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-multiview-player-evaluation/vitpose_smoke_summary.json)

一方、三角測量と身体配置には標準経路の DINO・ViTPose の観測が入り、pose の採点対象も観測支持で絞ります。そのため現行モデルに有利な偏りがあり得ます。GVHMR の推定と SMPL の人体形状、カメラ校正と選手対応の誤差、身体を配置できた区間だけが参照に残る選択も影響します。自己遮蔽、他の人物による遮蔽、未ラベル人物の正誤を解決する独立ラベルはありません。FastHMR の人体メッシュ品質はこの疑似GTで採点していません。 [生成と可視性の規約](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-multiview-player-evaluation/README.md)・[人体メッシュの評価範囲](Body-Recovery-FastHMR-vs-GVHMR)

## 検出と pose の採点

### 検出

- 各画像で候補 BBox と採点可能な選手 BBox を一対一対応させます。IoU が閾値以上の組数を最大にし、次に IoU 合計を最大にします。Recall（IoU 0.50）と Recall（IoU 0.75）は、各閾値で対応した選手数を全採点 BBox 数で割った値です。
- 同率の場合は score 降順、元画素の `xyxy` の辞書順、COCO17 の x/y/confidence の辞書順（NaN は末尾）に候補を正規化します。score の下限を変える場合は、候補を絞って割当をやり直します。
- 対応 IoU や辺の座標誤差は IoU 0.50 の対応で集計します。未対応の人物予測はラベル不明です。観客・審判なども写るので、この部分ラベルの下では precision と AP は算出しません。
- 大きさ別の群は疑似 BBox の高さが80 px未満、80以上160 px未満、160 px以上です。

### 2D姿勢

- OKS は疑似 BBox の幅 × 高さを面積 $A$、元画素での関節距離を $d_i$ とし、$\exp(-d_i^2 / (2A(2\sigma_i)^2))$ を使います。COCOeval の関節別 $\sigma_i$ は、鼻0.026、目0.025、耳0.035、肩0.079、肘0.072、手首0.062、股関節0.107、膝0.087、足首0.089です。左右は同じ値です。
- 採点関節で平均した選手ごとの OKS を、その群の選手について平均します。予測が欠測した採点関節は0点です。PCK は $d_i / \sqrt{A}$ が0.10 / 0.20以内の関節の割合で、欠測は失敗として数えます。画素誤差の分布は参照・予測が共に有限な関節だけで計算し、件数と coverage を併記します。
- **検出＋pose**では IoU 0.50 の検出対応に従う欠測込み平均 OKS と対応済みのみの OKS を集計します。未検出の選手の採点関節も、欠測込みでは分母に入ります。予測関節は各要素が有限かつ confidence が閾値（既定0）より大きい場合に有効です。
- **Top-down** では全候補に同じ疑似 BBox を渡し、その枠で対応を固定します。バンドルの関節座標や関節マスクはモデル入力に渡しません。メインの集計は全ての有限な生 confidence を有効とし、非有限値を欠測にします。crop の得られやすさや検出器の誤差は、別途、実 BBox で確かめる対象です。

[採点 API の契約](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/evaluation/player_pose/README.md)・[OKS・PCK のコード](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/evaluation/player_pose/scoring.py)・[Top-down の採点条件](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/README.md#accuracy-command)

## 速度と VRAM

### 固定 workload と精度

<!-- wiki-assets:begin person-model-comparison-methods/timed-inputs -->

### 速度計測の入力と単位

![速度計測の入力と単位。RTX 5060 Ti・ウォームアップ 30 回・100 回 × 3 ブロック。 同期 wall は前処理から返却後のデバイス同期まで。GPU event と NVML は別指標。 数値と状態は直下のテキスト表を参照。](assets/person-model-comparison-methods/timed-inputs.svg)

[SVG 原寸](assets/person-model-comparison-methods/timed-inputs.svg) · [互換 PNG](assets/person-model-comparison-methods/timed-inputs.png)

RTX 5060 Ti・ウォームアップ 30 回・100 回 × 3 ブロック。 同期 wall は前処理から返却後のデバイス同期まで。GPU event と NVML は別指標。

<details>
<summary>速度計測の入力と単位のテキスト表</summary>

| workload | 固定入力 | Batch | 単位 | 備考 |
| --- | ---: | --- | --- | --- |
| 検出 / 検出＋pose | 96 | B1 / B2 | ms/画像 | 固定順 |
| Top-down pose | 384 | B1 / B4 / B8 | ms/人 | B1 は先頭 300 crop |
| 身体復元 | 24 | B1 / B2 / B4 | ms/系列 | 固定順 |

</details>

<!-- wiki-assets:end person-model-comparison-methods/timed-inputs -->

- **検出・検出＋pose**。デコード済み全画面 BGR 96画像。検出＋pose は画像内の検出人物を内部 crop batch で処理します。
- **Top-down pose**。固定順の人物 crop 384件。人物 B1 の計時は先頭300件です。
- **身体復元**。固定した選択視点と BBox で24系列、各16フレームを処理します。ms/系列と ms/人・フレームで表示します。

各条件は固定順で30回ウォームアップ、100回 × 3ブロックを計時しました。現行と検出の比較用再計時は PyTorch 4・OpenCV 1 CPUスレッド。Top-down の主要条件も PyTorch 4スレッドです。旧変換試行と FastHMR の2スレッド計時は該当ページで明記しています。 [固定入力と実行条件](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-person-model-speed-baseline/README.md)・[入力順と計時プロトコル](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-person-model-speed-baseline/timing-protocol.json)

- **PT32** は PyTorch CUDA の FP32。ハーネスは FP32 matmul と cuDNN の精度を IEEE に設定し、TF32 を無効にします。保存済みの精度・暫定速度・出力差を参照し、新規 PT32 推論は 2026-11-25 の判断で停止しました。
- **PT16** は PyTorch の FP16 cast または FP16 autocast。DINO の独自 deformable attention や GVHMR の復号・補正・IK など、記録された処理は FP32 を使います。
- **TRT16** は TensorRT FP16 plan を使う経路です。前後処理や、一部の補助演算が PyTorch FP32 の条件もあります。PT32 重みからの ONNX 変換は書き出しとして許可しました。

共通の再計時記録は NVIDIA GeForce RTX 5060 Ti 16 GB、ドライバ 621.24、CUDA 13.0、PyTorch 2.13.0+cu130、TensorRT 10.14.1.48.post1 です。モデルごとのリサイズ、入力形状と plan はそれぞれの記録で固定しています。 [再計時の環境と結果](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000086-run-person-model-speed-low-precision.md)

### 計時境界と集計

- **stage wall** はデコード済みの入力をアダプターに渡してから、リサイズ・crop・正規化、H2D、forward、後処理、D2H およびアダプター返却後のデバイス同期が済むまでです。検出＋pose ではその画像の検出結果から crop を作って復号するまでを同じ反復に含めます。
- **model GPU** は各 forward の CUDA event の時間を反復内で合計します。CPU処理と、計測 stage をまたぐ前後処理のコストは stage wall で読み取ります。
- 重みのロード、最初の実入力1回、ONNX export、engine build は別記録です。動画デコードとパイプライン全体の cache・配置・書き出しは各段の定常計時に含みません。
- **P50 / P95** は反復の標本分位点を線形補間した値です。1件あたりの表示は入力単位で正規化し、スループットは総件数を総 wall 時間で割ります。遅延中央値の逆数とは別の集計です。
- **NVML** はロード直前、ロード後、初回推論後、ウォームアップ後、各ブロック終端（出力差判定時はその後も）でデバイス使用量を読みます。比較表は検出ではロード直前からの増分、Top-down と身体復元ではデバイス全体のサンプル最大値を使います。
- **PyTorch allocator** の allocated / reserved はロード直前から最後の stage までの PyTorch の割当・予約の最大値です。TensorRT など別の allocator の消費を含む NVML と定義が異なります。

初回は39条件で11,700反復を取得しました。レビューで、adapter 返却後の CUDA 作業も同じ反復に含める同期を追加し、PT16・TRT16 の現行22条件と検出＋poseの4条件を再計時しました。PT32 の初回 wall P50 は暫定値として保持しています。 [初回の記録](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000085-run-person-model-speed-baseline.md)・[ハーネス修正 #2497](https://github.com/Motoki0705/tennis-lab/pull/2497)・[実装](https://github.com/Motoki0705/tennis-lab/blob/main/src/utils/inference_benchmark.py)

## PT32 との出力差（parity）

同じモデル・重み・設定・入力の PT32 から、精度を切り替えたときにどの程度結果が変わるかを測ります。疑似GTへの一致度とは別の比較です。同じ入力 ID・出力 shape・有効関節マスクを照合し、比較対象の要素が有限であることを確認します。 [共通判定コード](https://github.com/Motoki0705/tennis-lab/blob/main/src/utils/inference_parity.py)

- **検出**
  - 画像内で IoU 0.50 以上の組を一対一対応。対応 IoU P05 ≥ 0.98、score の絶対差 P95 ≤ 0.01、欠落率・過剰率がそれぞれ ≤ 0.01。
  - 欠落率は PT32 全 BBox、過剰率は候補の全 BBox が分母。辺の差 P95 は統計として保存。
- **COCO17 pose**
  - 元画素での関節座標差 P95 ≤ 1 px、最大 ≤ 5 px、confidence 絶対差 P95 ≤ 0.02。
  - 検出と一体の場合は検出の基準も適用。
- **身体復元**
  - カメラ座標の関節差 P95 ≤ 10 mm、回転差 P95 ≤ 1度。
  - 並進・betas の差は統計を保存。特徴を比較する場合は cosine P05 ≥ 0.995、相対 L2 P95 ≤ 0.05。

- 2026-11-25 以降の新規計時は理由を渡して `not_evaluated` とし、表に「PT32未計測」と記載します。判定のためだけの参照推論も実施しません。
- 保存済みの比較は母数と当時の判定を記録します。検出・統合モデルの10条件では共通基準による判定を表と図の注記に載せています。たとえば RF-DETR-L TRT16 は当時通過し、共通基準に適用すると不成立でした。 [保存済み10条件の出力差](Person-Detector-and-ECPose-Comparison)
- 検出と pose は、疑似GT採点と共通計時の比較点を出力差だけで落としません。変換不具合や旧ホスト設定だけで計時した点の扱いは図に明記します。FastHMR は独立精度の比較ができず、新規条件の出力差を評価していないため、速度だけの参考値を表に記録しています。
- OOM、変換の停止、未対応演算などは理由付きの実行不能です。旧条件の出力差不成立と、新規計時が完了したかどうかは別々に読みます。

[ユーザー判断 #2492](https://github.com/Motoki0705/tennis-lab/issues/2492)・[計測と状態の契約](https://github.com/Motoki0705/tennis-lab/blob/main/src/utils/inference_benchmark.md)

## 再現スクリプト

- **固定疑似GT・身体入力を組み立てる**。[生成 `build.py`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-multiview-player-evaluation/build.py)、[監査 `audit.py`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-multiview-player-evaluation/audit.py)、[入力形式](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-multiview-player-evaluation/bundle-layout.md)
- **現行モデルを計時・集計する**。[計時 `run.py`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-person-model-speed-baseline/run.py)、[集計 `record.py`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-person-model-speed-baseline/record.py)、[再計時の記録](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-person-model-speed-low-precision/cases.csv)
- **検出・統合モデルの表と図を生成する**。[計測・採点手順](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/README.md)、[比較 `compare_conditions.py`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-player-model-comparison/compare_conditions.py)
- **Top-down pose を採点・再集計する**。[採点 `evaluate.py`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/evaluate.py)、[計時比較 `compare_speed.py`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/compare_speed.py)、[難条件 `pose_difficulty.py`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-topdown-pose-comparison/pose_difficulty.py)
- **FastHMR の参考速度を測る**。[計時 `benchmark_fasthmr.py`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-fasthmr-camerahmr-pt16-speed/benchmark_fasthmr.py)、[固定資産と実行設定](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/FASTHMR.md)

再現には各記録で指定する固定入力と許諾済み資産が必要です。入力順の SHA-256、計測時の code、重み、TensorRT plan を実行記録で照合できます。

## 出典・関連ページ

本文の比較・判断記録の参照時点は 2026-11-26 です。

- [評価バンドル](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-meiji-multiview-player-evaluation/README.md)
- [採点器](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/evaluation/player_pose/README.md)
- [計時ハーネス](https://github.com/Motoki0705/tennis-lab/blob/main/src/utils/inference_benchmark.md)
- [共通出力差基準](https://github.com/Motoki0705/tennis-lab/blob/main/src/utils/inference_parity.py)
- [人物モデル比較の概要](Person-Model-Comparison-Overview)
- [Pillar I: 標準パイプライン全体仕様](Tennis-Scene-Pipeline-Overview)

### 図表の正本

- [`run-meiji-multiview-player-evaluation/publication.json`](https://github.com/Motoki0705/tennis-lab/blob/8d629a35289f475e514291167435c333876afdd2/knowledge/runs/run-meiji-multiview-player-evaluation/publication.json)
- [`run-meiji-multiview-player-evaluation/quality_counts.csv`](https://github.com/Motoki0705/tennis-lab/blob/8d629a35289f475e514291167435c333876afdd2/knowledge/runs/run-meiji-multiview-player-evaluation/quality_counts.csv)
- [`run-person-model-speed-baseline/timing-protocol.json`](https://github.com/Motoki0705/tennis-lab/blob/8d629a35289f475e514291167435c333876afdd2/knowledge/runs/run-person-model-speed-baseline/timing-protocol.json)
- [`run-person-model-speed-low-precision/cases.csv`](https://github.com/Motoki0705/tennis-lab/blob/8d629a35289f475e514291167435c333876afdd2/knowledge/runs/run-person-model-speed-low-precision/cases.csv)
