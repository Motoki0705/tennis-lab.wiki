# web

[Home](Home) › [tennis-sceneの全体像](Tennis-Scene-Overview) › web

webは、[analysis層](Analysis-Layer) のデータベースを、選手が自分の試合をふり返る画面として届けます。招待された選手が、試合の流れ、強みと課題、配球、各ポイントの映像をブラウザで見られます。

## 入力と出力

| | 内容 |
|---|---|
| 入力 | analysis層のデータベース（統計、ポイント、ショットと軌道、選手の位置）。ポイントごとの映像 |
| 出力 | ブラウザで見る選手向けの画面 |

## 構成

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 280}}}%%
flowchart TD
    U(["選手のブラウザ"])
    FE["フロントエンド<br>選手向けの画面"]
    API["API<br>保存済みの分析データを読む"]
    DB[("analysis層のデータベース")]
    MEDIA[("ポイントの映像")]
    U --> FE
    FE -- "認証付きの接続" --> API
    API --> DB
    API --> MEDIA
    MEDIA -. "期限付きURLで直接配信" .-> U
```

| 部品 | 役割 |
|---|---|
| フロントエンド | 選手向けの画面。Next.jsで作り、クラウド（Vercel）に公開する |
| API | データベースと映像を読んで返す。FastAPIで作り、データのあるローカルPCで動かす |
| 公開ホームページ | プロジェクトの紹介と、アプリへの入口 |
| デプロイ | データベースとAPIの起動、公開の設定 |

ブラウザはフロントエンドのサーバーと通信し、フロントエンドのサーバーが認証付きの接続でAPIを呼びます。映像だけは、期限付きのURLを使ってブラウザが直接取得します。

## 設計の要点

- **分析をやり直さない。** webは保存済みの結果を読むだけです。画面の数値は、analysis層が保存した統計と同じものです。
- **招待制。** 許可された選手だけが、許可された試合を見られます。
- **古い集計を見せない。** 元のデータが変わって再集計が必要な試合は、APIがその状態を返します。
- **データの形式を1か所で決める。** フロントエンドとAPIの間の形式はOpenAPIの定義を正本にし、そこから型を生成します。

webは開発中です。部品ごとの現在の状態は、下のREADMEの表にあります。

## 対応するコード

| 内容 | 正本 |
|---|---|
| 全体・部品ごとの状態 | [`src/tennis_web`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_web/README.md) |
| フロントエンド | [`frontend`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_web/frontend/README.md) |
| API | [`backend`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_web/backend/README.md)、[OpenAPI](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_web/backend/openapi.json) |
| 公開ホームページ | [`site`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_web/site/README.md) |
| デプロイ | [`deployment`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_web/deployment/README.md) |

各画面と各部品の詳細ページは、今後この下に追加します。
