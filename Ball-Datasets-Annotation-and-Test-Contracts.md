# ボールデータセット・注釈・独立Test契約の現状

| 項目 | 内容 |
|---|---|
| **想定読者** | ボール検出器の学習・評価データを選ぶ開発者、注釈の公開履歴を確認する担当者 |
| **検索キーワード** | `BallFrameStore`, `ball_all_frame_windows.v2`, `train-val-v1`, `active_ball`, `review_then_pose.v1`, `#1367`, `#1476`, `#1714`, `#1088`, `#988` |
| **正本ファイル** | [`ball_detection/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/ball_detection/README.md), [`データセット体系`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/ball_detection/data/README.md), [`配布 store`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/ball_detection/data/distribution/README.md), [`annotation/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/annotation/README.md) |

> ← [Pillar III: ボール検出・再構成 概要と評価契約マップへ戻る](Ball-Detection-Overview)

---

## 128-frame 共通パックと Colab 配布

`#1367`・`#1369` の初案は各窓の中央16 frame に教師を絞ったが、長い文脈を置ける部分だけに支持が偏り、`reviewed_empty` の validation 支持数も0になった。採用した契約では、同じ clip 内で参照・PTS の境界を守り、128 frame を置ける連続区間全体を全 T に共通化する。T の全 frame に対して確定した教師を使い、推定・未知・未確認の空ラベルは教師 mask で除く。Chat の notes 付き空ラベル **14,347 frame** は不在の集合から除外した。[中央16案の調査](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000062-run-ball-temporal-target-survey-20261022.md) · [全フレーム契約の決定](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000063-run-ball-all-frame-protocol-20261022.md)

1パックの同じ128入力 frame は **`T32×4 = T64×2 = T128×1`** として学習に渡せる。現在の窓作成は、train では単一 observed を1点以上含むパックを採用し、分割した子窓は mask にかかわらず保持する。validation/test はそれぞれの共通区間を全て覆い、重複窓が同じ frame を含むときは中央に近い窓を owner にして一度だけ採点する。初期の「既知教師1点以上」の train 調査から、現行実装ではパックの採用条件を絞っている。[現行のパック・owner 契約](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/ball_detection/data/windows/README.md)

```mermaid
flowchart LR
    Store["TrackNet・Meiji・Chat の凍結 frame store"] --> Split["元収録グループを保った split"]
    Split --> Train["train 共通区間から128-frame pack"]
    Train --> Children["T32×4・T64×2・T128×1"]
    Split --> Val["validation 共通区間を owner 窓で採点"]
    Children --> TrainVal["train-val-v1 を Colab へ配布"]
    Val --> TrainVal
    Split --> Test["別配布版の独立 Test"]
    Test --> Pending["配布が未完、モデルの採点は未実施"]
```

split の単位は TrackNet の game、Meiji の収録 video、Chat の元 YouTube 動画である。`#1374` の `ball-mix1800-720p-all-frame-train-val-v1` は train 1,342・validation 195 の **1,537 clips** で、共通区間は **793,017 frame**、保存した clip 全体は903,807 frame。manifest 込みの **2,926ファイル・157.03 GB** を Drive へ配置し、異なる2台の Colab L4 VM で全件と窓の意味を照合した。[split の出自](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/ball_detection/data/README.md#既存sourceと教師) · [配布・照合の実測](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000064-run-ball-portable-distribution-20261023.md)

`#1375` は4 clip の診断用 subset で、Drive に逐次保存した checkpoint の学習状態を新 VM で復元し、無中断の対照との `max_loss_diff` を **`8.97e-7`** と確認した。全量の配布検証と小規模な学習再開の実証は別の範囲である。[VM をまたぐ再開の実測](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000067-run-ball-colab-checkpoint-resume-20261024.md)

## 独立 Test の配布停止と validation の不在バイアス

> [!WARNING]
> **`#1476` の独立 Test で `#1514` 以降の長系列モデルは未評価。** 固定契約では225 clips、全 T 共通143,074 frame、採点可能127,202 frame（observed 91,496＋確認済み不在35,706）を照合した。位置・存在の validation 指標は [長系列比較](Ball-Long-Sequence-and-Architecture-Exploration) にあり、独立 Test の成績はまだない。[評価契約と未完了の記録](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000080-run-ball-separate-test-contract-20261024.md)

初回転送は新規 `shards` の並列作成で停止した。2026-11-12 の棚卸しでは同名の `shards` が3フォルダ、分散した payload は4ファイルで、`distribution.json`、完了 receipt、全 T の評価 manifest は見つからなかった。記録済みのローカル元 snapshot と作業コピーも見つからず、元データを内容照合できる状態まで回収する作業が残る。別版を照合する評価・転送・動画の実装は PR #1489 を未マージでクローズした時点の branch にあり、main には検証記録を収録した。[#1476 の棚卸し](https://github.com/Motoki0705/tennis-lab/issues/1476#issuecomment-6824782605) · [実装と実データの状態](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000080-run-ball-separate-test-contract-20261024.md#2026-11-12の現状と記録の経緯)

validation は195 clips・128,668 owner frame。位置の分母は observed 85,473 frame、不在判定の負例は **31,885 frame**（`reviewed_empty` 29,173＋`out_of_frame` 2,712）、残り11,310 frame は mask 対象である。不在の **31,855 / 31,885（99.91%、99.5%超）** は `chat_annotation`、TrackNet は30件、Meiji は0件。**Meiji FPR は `null`** で、混合 validation での閾値較正は Meiji 単独の不在識別性能を示さない。[source 別の支持数](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000063-run-ball-all-frame-protocol-20261022.md#共通集合内の不在と専用集合案の監査)

## Frame store の版と Meiji 注釈 v3 移行

frame store の schema、元動画注釈の schema、snapshot の版名はそれぞれ独立している。[データセット体系](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/ball_detection/data/README.md)

| Frame store | 保存する入力・教師 | 意味上の境界 |
|---|---|---|
| `v1` | RGB JPEG shard と注釈。既存生成 CLI の出力 | レビュー状態と点種から observed-only 教師を解釈 |
| `v2` | 採用時の位置・heatmap 教師 mask を明示して保存 | notes 付きの未確定な空 frame は負例にしない。既存 clip の解釈を保つ明示的な legacy モードもある |
| `v3` | 旧 JPEG clip と prepared MP4 clip を同じ snapshot に保持可能 | MP4 の窓は実 PTS と JPEG 内容を照合して生成。教師 mask は `v2` と同じ |
| `v4` | 元動画注釈 v3、native RGB、`active_ball` 用の教師 mask | 観測と位置のある推定は同じ重みで採用し、出自を保持。負例はプレー球の不在。未知・位置のない遮蔽は教師対象外。専用 `ActiveBallWindowDataset` で読む |

`#1714` は Meiji 57 clips・171 camera 入力を棚卸しし、**123/171 camera・63,540 frame（41 clips）** を `meiji-active-ball-v3-20261113` へ公開した。残り48 camera の保留理由は、手持ち・プレー前後などの対象球の不一致39本と、完了根拠の report 欠落15本（重複6本）。公開分は v4 読み込み、全 camera の scene import、同一要求の再送で同じ receipt が返ることを確認した。移行はラベルの形式と意味の照合であり、追加学習や精度の改善は別の検証となる。[移行結果](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/ball_detection/000095-run-ball-v3-migration-20261113.md) · [`active_ball` 教師の契約](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/ball_detection/data/README.md#active_ballの学習reader)

## 注釈キャンペーンとの接続

- **ボール・frame の production campaign（#1088）。** 保存した予測をレビューの初期値に使い、採用済み clip を累積 snapshot として公開し、追加学習・固定評価・モデル採否へつなぐ。2026-10-15 の YouTube パイロットは1920×1080 の1 clip・**898 frame**（対象778 frame）を入力照合・初期化・復号・推論・保存込み **87.3秒** で処理した。人物 bbox/pose を含む production plan は現行 CLI が拒否し、初期の player 予測パイロットも CUDA 拡張のロードで停止した。追加学習の2サイクルの実証は未完のまま、#1088 は2026-11-01 に取りやめでクローズした。[接続仕様](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/annotation/README.md) · [球パイロット](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/annotation/000001-run-i1088-ball-prediction-pilot-20261015.md) · [人物パイロット](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/annotation/000002-run-i1088-player-prediction-pilot-20261015.md) · [クローズ時の判断](https://github.com/Motoki0705/tennis-lab/issues/1088#issuecomment-6550705482)
- **学習データの pose 拡張（#988）。** `review_then_pose.v1` は pose なしで追跡し、選手 ID をレビューしてから、選ばれた選手の実観測だけに ViTPose を適用する。固定した **1,300 clips のうち1,172 clips が生成対象**で、起動時に既承認の442 clips を再公開した。新規730 clips の完了と、pose を使う下流モデルでの効果は記録上未確認。派生 pose はレビューの補助にも使うモデル出力であり、独立した pose 正解とは区別する。[生成順序と起動記録](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/player_pose_annotation/000003-run-i988-pose-after-review-20261005.md)

[注釈基盤と knowledge の仕様](Knowledge-Library-and-Annotation) · [長系列モデルの固定 validation 比較](Ball-Long-Sequence-and-Architecture-Exploration) · [明治データを混ぜた既定検出器の選定](Ball-2D-Detector-Baseline-and-Domain-Adaptation)
