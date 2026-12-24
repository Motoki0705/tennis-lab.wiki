# ボール検出のデータセット

[Home](Home) › [tennis-sceneの全体像](Tennis-Scene-Overview) › [scene抽出層](Scene-Extraction-Layer) › ボール検出のデータセット

動画の各フレームからボールの2D位置を求めるモデルの、学習・評価に使うデータです。出自ごとに分けた7つのデータセットがあります。学習の設定では、下の表の「呼び名」で選びます。

## 一覧

| 呼び名 | 中身 | 競技 | 位置の付け方 | clip数 | フレーム数 |
|---|---|---|---|---:|---:|
| `web` | YouTubeのテニス動画307本 | テニス | 本プロジェクトでAIが注釈 | 1,534 | 957,242 |
| `tracknet` | [TrackNet](https://github.com/yastrebksv/TrackNet) の公開データ。放送映像10本 | テニス | 配布の注釈 | 95 | 19,835 |
| `meiji`（`3cam`） | 明治で撮影した3台のカメラの収録 | テニス | 本プロジェクトでAIが注釈 | 171 | 88,872 |
| `meiji`（`4cam`） | 明治で撮影した4台のカメラの1試合 | テニス | 本プロジェクトでAIが注釈 | 276 | 184,912 |
| `tta` | [TTA_Tracking](https://huggingface.co/datasets/AugustRushG123/TTA_Tracking) | 卓球 | 配布の手動注釈 | 329 | 32,144 |
| `tthq` | [TTHQ](https://github.com/KieDani/UpliftingTableTennis)（Uplifting Table Tennis） | 卓球 | 配布の手動注釈 | 86 | 18,861 |
| `ball_yolo` | [Ball-YOLO](https://github.com/Zoutianjian/Ball-Yolo-A-Sport-Ball-Dataset) | テニス24 clip、卓球45 clip | 配布の手動注釈 | 69 | 29,873 |
| `latte_mv` | [LATTE-MV](https://huggingface.co/datasets/ember-lab-berkeley/LATTE-MV) | 卓球 | **自動推定の擬似ラベル** | 23,781 | 2,861,287 |

- **clipの数え方**：カメラ1台分の映像を1 clipと数えます。同じ場面を4台で撮ると4 clipです。
- **フレーム数**：保存した全フレームの数です。ボールの位置がないフレームや、前後の文脈として付けたフレームも含みます。

## 呼び方

| 呼び方 | 意味 |
|---|---|
| Web・TrackNet・Meiji | テニスの3つのデータセット |
| 外部4件 | `tta`・`tthq`・`ball_yolo`・`latte_mv`。外部で公開されている卓球・テニスのデータ |
| `3cam`・`4cam` | `meiji` の中の収録の種類。別のデータセットではなく、設定の `recording_kinds` で選び分ける |
| `chat_annotation` | `web` の別名。学習の集計名と、clip IDの先頭に使う |
| `ball-mix-v1`・`ball-mix-v2`・`ball-mix1800-…` | 出自ごとに分ける前の、混合データの名前。過去の実験記録に出てくるが、いまの設定では使わない |

## 学習・検証・テストの分け方

| 呼び名 | 分ける単位 | train | val | test |
|---|---|---:|---:|---:|
| `web` | YouTube動画 | 1,224 | 155 | 155 |
| `tracknet` | 放送映像（game） | 74 | 9 | 12 |
| `meiji`（`3cam`） | 収録 | 72 | 36 | 63 |
| `meiji`（`4cam`） | 同時に撮った4台の組 | 188 | 44 | 44 |
| `tta` | 動画 | 203 | 52 | 74 |
| `tthq` | 動画 | 68 | 7 | 11 |
| `ball_yolo` | 動画 | 46 | 14 | 9 |
| `latte_mv` | 試合 | 18,918 | 2,419 | 2,444 |

数字はclip数です。`meiji` の `4cam` は1試合だけなので、trainとtestに同じ試合の別の場面が入ります。`tta` は配布元の分け方に従うため、同じ試合の別のゲームがtrainとtestに入ることがあります。どちらも、別の試合での精度を示すものではありません。

## 既定の学習で使うもの

| モデル | 使うデータ | clip数 |
|---|---|---:|
| ConvNeXt（3Dシーンの処理の、既定の検出器） | `tracknet`、`meiji` の `3cam`、`web` の先頭1,034件 | 1,300 |
| 長系列モデル（長い時間の並びをまとめて見る） | `tracknet`、`meiji` の `3cam`、`web` の全件 | 1,800 |

clip数は、train・val・testの合計です。`meiji` の `4cam` と外部4件は、どちらの既定にも入っていません。使うときは、設定の `datasets` に加えます。

## 使うときの注意

- **`latte_mv` は明示が必要です。** 位置が自動推定なので、`pseudo_labels: positive` を書かないと設定エラーで止まります。
- **AIの注釈には、未解決の位置が残っています。** ボールが隠れたフレームなどです。既定の方針（`observed_only`）は、映像で観測した位置だけを正解の位置に使います。補間や推定の位置は使いません。
- **元の映像の権利は、それぞれの権利者にあります。** データ本体は、本体リポジトリから再配布していません。扱いは [ライセンスの説明](https://github.com/Motoki0705/tennis-lab/blob/main/LICENSES.ja.md#third-party-data) にあります。

## 対応するコード

| 内容 | 正本 |
|---|---|
| 学習・評価での選び方、教師の決め方 | [`data`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/ball_detection/data/README.md) |
| 保存形式、座標、検証の方法 | [`data/datasets`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/ball_detection/data/datasets/README.md) |
| 出自ごとの生成 | [`generate_dataset`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/ball_detection/generate_dataset/README.md) |
| 学習の手順 | [`training`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/ball_detection/training/README.md) |

このページは、本体リポジトリのコミット `58ba1c4cc`（2026-12-24）の内容に基づきます。clip数とフレーム数は、同じ日に保存済みのデータから数えました。`web` は注釈の追加で増えることがあります。
