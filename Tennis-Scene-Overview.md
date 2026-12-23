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

元動画を置いてから統計が出るまでの操作と、人が作業する箇所は [試合を追加する流れ](Match-Build) にあります。

## 4つの層

| 層 | 受け取るもの | 作るもの |
|---|---|---|
| [scene抽出層](Scene-Extraction-Layer) | 同期した複数の固定カメラの試合動画。人が入力した時刻合わせ・ラリー区間・カウント | ラリーごとの3Dシーン（選手の3D動作、ボールの軌道、打球やバウンドなどのイベント） |
| [analysis層](Analysis-Layer) | 3Dシーン。人が確定したカウント | データベース（ポイント、ショット、選手、統計、事実台帳） |
| [web](Tennis-Web) | データベース。ポイントごとの映像 | 選手が自分を1人選び、試合の流れ・ミス・フォーム・配球・各ポイントの映像をふり返る画面 |
| [VLMのデータセット](VLM-Datasets) | データベースの事実。試合の映像 | 映像についての質問と答えの組（動画QA）などの学習・評価データ |

## 全体に共通する考え方

- **わからないことは、わからないまま残す。** 根拠が足りない箇所は、欠測や保留として理由と一緒に保存し、黙って埋めることはしません。AIの注釈が補間や推定で付けたボールの位置も、直接見えた位置と区別して残します。scene抽出層の「有効性の印と理由」、analysis層の「確定と保留」がこれに当たります。
- **推定で補うときは、分けて記録する。** 確定した事実だけでは、求められない統計が多く残ります。そこで、根拠のある範囲で保留を補う [最善推定](Analysis-Best-Estimate) を、補わない統計とは別に作り、どの値をどの規則で補ったかを残します。
- **結果から根拠を辿れる。** 各段階の出力は、どの入力からどの処理で作ったかの記録（ハッシュ）を持ちます。統計の1つの値から、元になったポイントやショットまで戻れます。
- **人が確定した記録を優先する。** 人が入力したカウント（得点の記録）がある場合は、得点の正解として扱い、自動の推定より優先します。人の記録どうしが矛盾する箇所は、どちらかに決めずに保留にします。

## 対応するコード

このWikiは全体をつかむための説明です。仕様の正本は、本体リポジトリのコードと各ディレクトリのREADMEです。

| 層 | 場所 |
|---|---|
| scene抽出層 | [`src/tennis_scene`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/README.md) |
| analysis層 | [`src/tennis_scene/analytics`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/analytics/README.md) |
| web | [`src/tennis_web`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_web/README.md) |
| VLMのデータセット | [`src/tasks/event_vlm`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/event_vlm/README.md) |

このページは、本体リポジトリのコミット `222cf5bdc`（2026-12-21）の内容に基づきます。
