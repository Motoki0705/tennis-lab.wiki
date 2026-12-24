# scene抽出層

[Home](Home) › [tennis-sceneの全体像](Tennis-Scene-Overview) › scene抽出層

scene抽出層は、試合の動画を、ラリーごとの **3Dシーン** に変えます。3Dシーンは、コートを基準にした座標の上に、選手の体の動きとボールの軌道を時刻ごとに並べたデータです。

## 入力と出力

| | 内容 |
|---|---|
| 入力 | 同期した固定カメラ3〜5台の試合動画 |
| 人の作業 | 試合の登録、カメラ間の時刻合わせ、ラリー区間の切り出し、カウントの入力。統計に使う前に、AIが推定した終了原因の確認 |
| 出力 | ラリー（クリップ）ごとの3Dシーン `SceneResult` |

`SceneResult` は次の情報を持ちます。

- **選手**：3Dの関節位置、身体のメッシュ、コート上の位置と向き
- **ボール**：3Dの軌道
- **ボールイベント**：打球・バウンド・ネット接触の時刻と種類
- **選手ID**：クリップをまたいで同じ選手を指す匿名のID
- **有効性の印と理由**：どの時刻のどの値が有効か。無効な場合はその理由

## 処理の流れ

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 280}}}%%
flowchart TD
    RAW(["試合の動画<br>固定カメラ3〜5台"])
    PREP["0. 試合の準備（人の作業）<br>時刻合わせ・ラリー切り出し<br>カウント入力"]
    CLIP(["ラリーごとの同期クリップ"])
    subgraph OBS["1. カメラごとの2D観測"]
        direction LR
        C["コート"]
        P["人物<br>検出・姿勢・追跡"]
        B["ボール"]
        C ~~~ P ~~~ B
    end
    GEO["2. カメラ間の統合<br>コートの向き・共通座標<br>同じ選手の対応付け"]
    REC["3. 3D復元<br>関節とボールの三角測量<br>身体の復元と配置"]
    SEM["4. シーンの組立と意味付け<br>ボールイベント・試合を通した選手ID"]
    OUT(["3Dシーン SceneResult"])
    RAW --> PREP --> CLIP --> OBS --> GEO --> REC --> SEM --> OUT
```

| 段階 | 何をするか |
|---|---|
| 0. 試合の準備 | 人がブラウザ上で、カメラ間の時刻を合わせ、ラリーの区間を切り出し、カウントを入力する。区間ごとに、全カメラの時刻とフレーム数をそろえたクリップを書き出す。1試合を最後まで作る手順は [試合を追加する流れ](Match-Build) を参照。 |
| 1. カメラごとの2D観測 | コートの線と特徴点を検出し、そのカメラとコートの位置関係を求める。人物を検出・追跡して姿勢を推定し、コート上にいる選手を選ぶ。ボールを検出する。 |
| 2. カメラ間の統合 | コートは半回転させても同じ形なので、各カメラがどちら側から見ているかを複数カメラの観測から決める。同じ選手をカメラ間で対応付け、全カメラを共通のコート座標にそろえる。 |
| 3. 3D復元 | 複数カメラの2D観測を三角測量し、選手の関節とボールの3D位置を求める。身体の形と姿勢を映像から復元し、三角測量した関節に合わせてコート上に配置する。 |
| 4. シーンの組立と意味付け | 選手とボールを1つのシーンにまとめる。打球・バウンド・ネット接触のイベントを加える。試合の全クリップがそろった後に、クリップをまたいで同じ選手へ同じIDを付ける。 |

ボールの位置とイベントには、検出モデルや規則で求める経路と、AIによる注釈を取り込む経路があります。元動画から1コマンドで試合を作る入口（`match_pipeline`）は、AIの注釈を使い、コートの向きも同じ注釈のボール位置から決めます。

## 出力の性質

- **根拠のない位置は作らない。** ボールや関節の3D位置は、2台以上のカメラで2D位置が得られた時刻だけ求めます。それ以外の時刻は欠測として残します。AIの注釈では、隠れたボールの位置を、前後の動きや別のカメラから補った値も、状態を区別したうえで2D位置に含みます。
- **有効かどうかを値と別に持つ。** 座標の値とは別に、有効性の印と無効の理由を保存します。後段は、この印を見て使える値だけを使います。
- **試合ごとに1つの場所へまとめる。** 元動画、人の作業、AIの注釈、クリップ、3Dシーンを試合単位のフォルダに保存します。全体の来歴はmanifestとハッシュで検証できます。

## 対応するコード

| 段階 | 正本 |
|---|---|
| 全体・`SceneResult` の定義 | [`src/tennis_scene`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/README.md)、[`pipeline`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/README.md) |
| 1コマンドで全段階を実行する入口 | [`match_pipeline`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/match_pipeline/README.md) |
| 0. 試合の準備 | [`human_annotation`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/human_annotation/README.md) |
| 1. カメラごとの2D観測 | [`court_detection`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/court_detection/README.md)、[`person_tracking`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/person_tracking/README.md)、[`ball_detection`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/ball_detection/README.md) |
| 2. カメラ間の統合 | [`court_side`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/court_side/README.md)、[`player_association`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/player_association/README.md) |
| 3. 3D復元 | [`motion_alignment`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/motion_alignment/README.md) |
| 4. シーンの組立と意味付け | [`ball_events`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/ball_events/README.md)、[`player_identity`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/player_identity/README.md) |

## 詳細ページ

| ページ | 内容 |
|---|---|
| [処理の詳細](Scene-Processing) | 部品ごとの入力・処理・出力と、欠測や停止になる条件。明治4カメラの試合で採用中の構成と、1コマンドの入口や既定の設定との違い |
| [出力の詳細](Scene-Output) | 3Dシーンの配列、有効性の印と理由コード、ボールイベントと選手IDの形、保存場所、実例 |
| [試合を追加する流れ](Match-Build) | 元動画から統計までを1コマンドで作る手順。人の待ちが入る箇所、止まる条件、実データで確かめた範囲 |
| [ボール検出のデータセット](Ball-Detection-Datasets) | ボールの2D検出の学習・評価に使う7つのデータセットの呼び名、中身、件数、分け方 |

このページは、本体リポジトリのコミット `222cf5bdc`（2026-12-21）の内容に基づきます。
