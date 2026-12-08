# VLMのデータセット

[Home](Home) › [tennis-sceneの全体像](Tennis-Scene-Overview) › VLMのデータセット

VLM（Vision-Language Model、映像と言葉を一緒に扱うモデル）にテニスの映像を理解させるための、学習・評価データです。[analysis層](Analysis-Layer) が確定した事実を「映像についての質問と答え」に変えます。人が1問ずつ作らなくても、試合のデータから教師データを作れます。

## 入力と出力

| | 内容 |
|---|---|
| 入力 | analysis層の事実台帳（確定した事実と、採用を認めた保留の予測）。試合の映像（複数カメラ） |
| 出力 | 動画QA。映像・質問・答え・根拠（どの事実から作ったか）の組 |

## 処理の流れ

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 280}}}%%
flowchart TD
    DB[("analysis層のデータベース")]
    V(["試合の映像"])
    READ["1. 事実を読む<br>事実台帳と採否の方針"]
    Q["2. 設問を組み立てる<br>12種類の質問と答え"]
    CUT["3. 映像を切り出す<br>時間の窓とカメラの選択"]
    FIX["4. 検査して固定する<br>学習用と検証用の分離<br>ハッシュの記録"]
    OUT(["動画QAデータセット"])
    DB --> READ --> Q --> CUT --> FIX --> OUT
    V --> CUT
```

| 段階 | 何をするか |
|---|---|
| 1. 事実を読む | データベースの固定した時点から事実台帳を読む。保留のうちどこまでを採用するかは、方針ファイルで決める。 |
| 2. 設問を組み立てる | 事実から質問と答えを作る。各設問は、答えの根拠になった事実のIDを持つ。根拠が食い違う設問は出題しない。 |
| 3. 映像を切り出す | 設問ごとに、答えに必要な場面が入る時間の窓を決め、2〜4台のカメラを選んで並べる。 |
| 4. 検査して固定する | 同じポイントが学習用と検証用にまたがらないことを検査する。入力と出力のハッシュを記録し、同じ版を再現できるようにする。 |

## 設問の種類

事実台帳から12種類の設問を作ります。

| 観点 | 設問 |
|---|---|
| 接触 | 接触の種類の分類 |
| 選手 | 連続する2打が同じ選手・ペアか。ネット付近にいる選手の人数 |
| ボールの軌道 | ショットのコース。着弾のイン・アウト。打球から着弾までの時間。ネットの前後でかかった時間の比較。一定時間内にバウンドするか |
| ラリー | 区間内の打球数 |
| ポイントの結果 | サーブの結果。ポイントの終わり方。ポイントの勝者側 |

## 関連するデータ

同じVLMの学習では、analysis層を経由しないデータも使います。

| データ | 内容 |
|---|---|
| 詳細イベント分類の短い動画 | イベント候補の前後を切り出した動画と、接触の詳細な種類のラベル |
| 推論教師 | 映像のどこを見てどう判断したかを添えた教師 |
| SFTデータセット | 上の2つと、Web上のテニス動画への注釈を統合した学習用の版 |
| テニス知識コーパス | 公開資料から集めた競技知識の文章。映像の学習の前に行う事前学習に使う |

## 対応するコード

| 内容 | 正本 |
|---|---|
| 事実台帳からの動画QA | [`db_qa`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/event_vlm/db_qa/README.md) |
| 事実台帳と採否の方針 | [`src/tennis_scene/analytics`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/analytics/README.md#fact-ledger) |
| 詳細イベント分類の短い動画 | [`src/tasks/event_vlm`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/event_vlm/README.md) |
| 推論教師 | [`teacher`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/event_vlm/teacher/README.md) |
| SFTデータセット | [`sft`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/event_vlm/sft/README.md) |
| テニス知識コーパス | [`domain_corpus`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/event_vlm/domain_corpus/README.md) |

各データセットの詳細ページと、VLMの学習・評価のページは、今後この下に追加します。
