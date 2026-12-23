# 試合を追加する流れ

[Home](Home) › [tennis-sceneの全体像](Tennis-Scene-Overview) › 試合を追加する流れ

試合の動画を1本追加するときは、`python -m src.tennis_scene.match_pipeline` という1つのコマンドで、元動画から3Dシーンと統計までを作ります。このページでは、どこが自動で、どこで人が作業し、どんなときに止まるかを説明します。各処理の中身は [scene抽出層：処理の詳細](Scene-Processing) と [analysis層](Analysis-Layer) にあります。

## 自動の部分と、人が行う部分

人の作業は、始める前の入力と、途中の終了原因の確認の2回です。それ以外は自動で進みます。

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 280}}}%%
flowchart TD
    RAW(["元動画<br>固定カメラ3〜5台"])
    H1["【人】始める前の入力<br>時刻合わせ・ポイント区間・カウント"]
    CLIP["クリップの書き出し"]
    AI["AIの注釈<br>ボール位置・イベント・終了原因"]
    SCENE["コート・人物の観測 → 3D復元<br>→ 選手ID"]
    REL(["試合の目録<br>全クリップの3Dシーン"])
    H2["【人】終了原因の確認<br>同期映像を見て判定する"]
    STAT["分析DBへの取り込みと統計"]
    OUT(["試合の統計"])
    RAW --> H1 --> CLIP --> AI --> SCENE --> REL --> H2 --> STAT --> OUT
    style H1 fill:#fff3cd,stroke:#b58900,color:#333
    style H2 fill:#fff3cd,stroke:#b58900,color:#333
```

| 人の待ちが入る箇所 | 何をするか | 待っている間の動き |
|---|---|---|
| 始める前の入力 | [Human Annotation](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/human_annotation/README.md) の画面で、カメラ間の時刻を合わせ、ポイントの区間を切り出し、カウントを入力する | 統計まで進める指定で入力が足りないと、理由を `human-inputs.json` に残して終了する。入力を保存して同じコマンドを実行する |
| 終了原因の確認 | 端末に表示されたURLをブラウザで開き、AIが推定したポイントの終わり方を同期映像で確かめる。「合っている」か「違う」を選び、違うときは直す | 同じ実行が保存を待つ。全件を保存すると、そのまま統計へ進む |

3Dシーンだけが必要なら、統計の出力先（`--statistics-output`）を省きます。その場合は試合の目録ができた時点で終わり、終了原因の確認は入りません。人の確認を使わず、AIの推定だけで統計を作る指定（`--statistics-mode annotated_sequence`）もあります。

## 必要な入力

| 入力 | 条件 |
|---|---|
| 元動画 | 固定カメラ3〜5台。`raw/` に `cam0.mp4` から順に置く。fpsや解像度がカメラで違うときは、そろえる値を指定する |
| 試合の登録 | `match.json`（種目、採点ルール、ペア、最初のサーバー） |
| 人の入力 | `human_annotation/` の `sync.json`（時刻合わせ）、`clips.json`（区間）、`score.json`（カウント） |
| ポイントの区間 | 3件以上。コートの白線の位置を3クリップ以上で照合するため |
| 片側の人数 | シングルスは1、ダブルスは2 |
| 出力先 | 入力とは別の場所で、フォルダ名は同じ試合ID。元動画もコピーするので、その分の空き容量が要る |

人の確認を使う統計では、カウントがポイントからポイントへつながる必要があります。区間を選んで作るときは、間を抜かずに連続したポイントを選びます。

## 実行する

ダブルスの試合を、厳格な読み方の統計まで進める例です。

```bash
.venv/bin/python -m src.tennis_scene.match_pipeline \
  data/tennis_multiview/matches/match_002 \
  --output outputs/reconstruction/match_002 --players-per-side 2 \
  --statistics-output outputs/statistics/match_002 --statistics-database cleanup --strict
```

ほかの指定と、モデル・Codex CLIの準備は [`tennis_scene` README「試合を追加する」](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/README.md#試合を追加する) にあります。

## 段の並びと出力

段の状態、所要時間、失敗の理由は、出力先の隣の `.match_NNN-build/progress.json` に記録します。

| 順 | 段 | 出力 | 使う資源 |
|---:|---|---|---|
| 1 | 入力の取り込みと、クリップの書き出し | 全カメラの時刻とフレーム数をそろえたクリップ | CPU |
| 2 | AIの注釈。Codexが1クリップの全カメラの映像を1回の実行で見る | 各カメラのボール位置、ボールイベント、サーブの試行、終了原因、勝者の推定 | Codex（既定で3クリップ並列） |
| 3 | コートの候補の検出 | カメラごとのコートの候補 | **GPU** |
| 4 | 試合で共有するコート | コートと画像の対応、カメラの動きの診断 | CPU |
| 5 | 人物の観測 | コートの校正、全人物の枠・姿勢・外観 | **GPU** |
| 6 | コートの向き | 各カメラがどちら側から見ているか。段2のボール位置から決める | CPU |
| 7 | 選手とボールの3D | 選手の3D骨格と追跡、ボールの3D軌道、コートの側を付けたイベント | CPU |
| 8 | 身体の復元とシーンの組立 | クリップごとの3Dシーン | **GPU** |
| 9 | イベントと選手IDの追加、公開 | 試合の目録（`manifest.json`、`SHA256SUMS`） | CPU |
| 10 | 終了原因の確認と統計 | 人の判定、分析DB、`statistics.json` | CPU（使い捨てのPostgreSQL） |

GPUを使う3つの段は、入口が1段ずつ共有キューに登録し、順番が来てから動きます。学習などほかのジョブが先にあれば待ちます。注釈や人の確認を待つ間は、GPUを確保しません。

注釈のAIには、人が入力したカウントも3Dの結果も渡しません。注釈ができた後に、推定した勝者と人のカウントを照合し、一致か矛盾かを記録します。

## 止まる条件と再開

根拠が足りないときは、別の方法へ切り替えずに、理由を残して止まります。1つのクリップの失敗でも、試合の目録は公開しません。

| 止まる条件 | どうするか |
|---|---|
| 人の入力が足りない。統計の読み方を選んでいない | 入力や指定を足して、同じコマンドを実行する |
| 注釈が失敗した。1クリップにつき自動で1回やり直し、2回とも失敗すると、残りのクリップの注釈を試みた後に止まる | 端末の理由とログを確かめ、同じコマンドを実行する |
| コートの対応が決まらない。カメラのずれが平均10画素または最大25画素を超える（1920×1080基準） | 映像を確かめる |
| コートの向きが試合全体で決まらない、クリップ単独の判定が試合全体と矛盾する、またはクリップの観測がどの向きにも合わない | 理由と仮説ごとのスコアを確かめる |
| ボールの3Dが1フレームも求まらないクリップがある | そのクリップのボールの注釈を確かめる |
| コートの片側で、選手を所定の人数だけ選べない | 理由を確かめる |
| 1つの段が期限（既定4時間）を超えた。GPUの順番待ちと、人の確認を待つ時間は含めない | 同じコマンドを実行する |
| 共有キューが止まっている | キューを動かし、同じコマンドを実行する。登録済みのジョブに再接続する |
| 人のカウントが前のポイントとつながらない（ポイントの抜け、サーブ順の食い違い） | カウントを直し、別の出力先で作り直す |

**再開**は、同じコマンドをもう一度実行するだけです。完成した段は、入力と成果物のハッシュが一致すれば計算し直さずに使います。元動画、人の入力、設定、コードのどれかが変わったときは、出力先も変えます。コードだけが変わり、試合の目録が公開済みなら、目録から統計の部分だけを続けられます。

コマンドの終了値は、0が完了、3が人の入力待ち、1が失敗、124が期限超過、130が中断です。

## 統計の読み方を選ぶ

このコマンドでは、確かな事実だけを数える厳格（`--strict`）か、評価で確かめた採否の方針（`--fact-policy`）を選びます。確かさの低い注釈も使って保留を減らす最善推定は、公開した目録に対して `match-build run --best-estimate` で作ります。違いは [最善推定](Analysis-Best-Estimate) で説明しています。

方針をその場で導く指定（`--derive-fact-policy`）には、学習用に分けたクリップが必要です。このコマンドで作る試合は全クリップが評価用（`test`）の扱いなので、そのままでは使えません。

## 実データで確かめた範囲

どれも、明治4カメラのダブルス1試合（`match_001`）の動画を使った確認です。

| 確認（日付） | 範囲 | 結果 |
|---|---|---|
| [元動画から目録まで](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000230-run-i3786-combined-full.md)（2026-12-09） | 連続しない3クリップ | 目録を公開できた。終了原因は既存の注釈と、勝者は人のカウントとも、3件すべて一致した |
| [統計の部分だけ](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000231-run-i4033-match-statistics.md)（2026-12-10） | 公開済みの69クリップと、上の3クリップ | 69クリップでは、別の手順で作った統計の全3,412セルと一致した。連続しない3クリップはカウントがつながらず、人の確認を使う統計は入力待ちで止まった |
| [元動画から統計まで](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000232-run-i4033-continuous-match.md)（2026-12-10） | 連続した3クリップ | カメラ間で選手を対応付ける経路では、どの候補を選手にするか決められずに止まった。[全人物の3D骨格を追跡する経路](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-i4033-continuous-match/direct-run.md)では目録まで完走し、人の確認の後に統計ができた。このコマンドが使うのは後者 |
| [ボールの注釈から向きも決める構成](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000239-group-i4181-match-ball-annotation.md)（2026-12-10〜11） | 同じ連続3クリップ | 既定のモデル（`gpt-6.2-sol`）の注釈で、3件とも向き・終了原因・勝者の側が、上の通し実行の結果と一致した。イベントの細かい分類には違いがあった |
| [端末からの通し実行](https://github.com/Motoki0705/tennis-lab/pull/4218)（2026-12-11） | 同じ連続3クリップ | 確認の画面が開くまで約2時間32分（うちGPUの順番待ち約12分）。人が3件を確認した後、約5分で統計ができた。実行環境の再起動後も、完成した28段を再利用して確認の画面まで戻れた |

連続3クリップは、合計2,433フレーム（約41秒）です。所要時間は、映像の長さ、カメラの台数、キューの混み具合で変わります。人のカウントとの照合を除き、一致は既存の注釈や別の実行との比較で、独立した正解に対する精度を測ったものではありません。

次は、実データでの記録がありません。

- **現在の既定の人物モデルを使った、このコマンドの通し実行。** 元動画から作った上の確認は、人物の検出にDINO、姿勢にViTPose-Hを使ったものです。既定のRF-DETR-LとRTMPose-Xは、別の入口で1クリップ（235フレーム）の完走を確かめた段階です（[記録](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000246-run-i3476-clip027-default-tensorrt.md)）。
- **1試合分のポイントすべてを、元動画から通した実行。** コートの向きの判定だけは、`match_001` の公開済みのAI注釈を使い、69クリップすべてで確かめました。すべてのクリップが単独でも決まり、採用中の向きと一致しました（[記録](https://github.com/Motoki0705/tennis-lab/pull/4905)）。
- **シングルス、カメラ3台または5台、別の会場の試合での実行。**

このコマンドの到達点は、試合の目録と統計です。[web](Tennis-Web) への公開は含みません。

## 対応するコード

| 内容 | 正本 |
|---|---|
| 入口の使い方、再開、期限 | [`tennis_scene` README「試合を追加する」](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/README.md#試合を追加する) |
| 入口の実装 | [`match_pipeline`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/match_pipeline/README.md) |
| AIが注釈する項目 | [`ai_annotation_schema.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/match_pipeline/ai_annotation_schema.md) |
| 始める前の入力、終了原因の確認 | [`human_annotation`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/human_annotation/README.md)、[「ポイント終了原因の確認」](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/human_annotation/README.md#ポイント終了原因の確認) |
| 目録から統計を作る手順 | [`analytics` README](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/analytics/README.md#build-statistics-from-a-published-match) |
| モデルと重みの準備 | [導入案内](https://github.com/Motoki0705/tennis-lab/blob/main/docs/installation/README.ja.md#必要資産) |

このページは、本体リポジトリのコミット `f63feed63`（2026-12-23）の内容に基づきます。実データで確かめた範囲は、表に示した日付の記録です。
