# tennis-sceneの全体像

[Home](Home) › tennis-sceneの全体像

tennis-sceneは、テニスの試合動画を「コートの上で何が起きたか」を表すデータに変える仕組みです。動画から3Dシーンを取り出す **scene抽出層** と、3Dシーンを試合の事実と統計に変える **analysis層** の2層でできています。analysis層の結果（構造化データ・データベース）は、**web** と **VLMのデータセット** で使います。

## パイプライン

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 280}}}%%
flowchart TD
    V(["試合の動画<br>同期した複数の固定カメラ"])
    subgraph TS["tennis-scene"]
        direction LR
        SE["scene抽出層<br>動画から3Dシーンを取り出す"]
        AN["analysis層<br>3Dシーンを試合の事実と統計に変える"]
        SE -- "ラリーごとの3Dシーン" --> AN
    end
    DB[("構造化データ<br>データベース")]
    WEB["web<br>選手が試合をふり返る"]
    VLM["VLMのデータセット<br>映像と言葉を結ぶ学習データ"]
    V --> TS
    TS --> DB
    DB --> WEB
    DB --> VLM
    click SE "https://github.com/Motoki0705/tennis-lab/wiki/Scene-Extraction-Layer" "scene抽出層へ"
    click AN "https://github.com/Motoki0705/tennis-lab/wiki/Analysis-Layer" "analysis層へ"
    click WEB "https://github.com/Motoki0705/tennis-lab/wiki/Tennis-Web" "webへ"
    click VLM "https://github.com/Motoki0705/tennis-lab/wiki/VLM-Datasets" "VLMのデータセットへ"
```

## 4つの層

| 層 | 受け取るもの | 作るもの |
|---|---|---|
| [scene抽出層](Scene-Extraction-Layer) | 同期した複数の固定カメラの試合動画。人が入力した時刻合わせ・ラリー区間・カウント | ラリーごとの3Dシーン（選手の3D動作、ボールの軌道、打球やバウンドなどのイベント） |
| [analysis層](Analysis-Layer) | 3Dシーン。人が確定したカウント | データベース（ポイント、ショット、選手、統計、事実台帳） |
| [web](Tennis-Web) | データベース。ポイントごとの映像 | 選手が試合の流れ・強みと課題・配球・各ポイントの映像をふり返る画面 |
| [VLMのデータセット](VLM-Datasets) | データベースの事実。試合の映像 | 映像についての質問と答えの組（動画QA）などの学習・評価データ |

## 全体に共通する考え方

- **わからないことは、わからないまま残す。** 根拠が足りない箇所は、欠測や保留として理由と一緒に保存し、推測で埋めません。scene抽出層の「有効性の印と理由」、analysis層の「確定と保留」がこれに当たります。
- **結果から根拠を辿れる。** 各段階の出力は、どの入力からどの処理で作ったかの記録（ハッシュ）を持ちます。統計の1つの値から、元になったポイントやショットまで戻れます。
- **人が確定した記録を優先する。** 人が入力したカウント（得点の記録）がある場合は、それを正解として扱います。自動の推定と食い違ったときは、人の記録を採ります。

## 対応するコード

このWikiは全体をつかむための説明です。仕様の正本は、本体リポジトリのコードと各ディレクトリのREADMEです。

| 層 | 場所 |
|---|---|
| scene抽出層 | [`src/tennis_scene`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/README.md) |
| analysis層 | [`src/tennis_scene/analytics`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/analytics/README.md) |
| web | [`src/tennis_web`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_web/README.md) |
| VLMのデータセット | [`src/tasks/event_vlm`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/event_vlm/README.md) |
