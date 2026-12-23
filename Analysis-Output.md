# analysis層：出力の詳細

[Home](Home) › [tennis-sceneの全体像](Tennis-Scene-Overview) › [analysis層](Analysis-Layer) › 出力の詳細

analysis層の出力は、データベース（PostgreSQL）に保存した試合の事実と統計です。このページは、保存する表、事実台帳の1記録の形、統計の1セルの形を説明します。作り方は [処理の詳細](Analysis-Processing)、確定と保留を分ける基準は [保留基準](Analysis-Hold-Criteria) にあります。

## 出力の3つの形

| 形 | 何か | 主な使い道 |
|---|---|---|
| データベースの表 | 各段階が書き込む元の記録。32個の表 | すべての根拠。照会・書き出しができる |
| 事実台帳 | 表の内容を、種類が違っても同じ形式の「事実の記録」として読み出したもの | 確定と保留の区別、VLMの学習データ、統計の入力 |
| 統計 | 指標辞書に沿って集計した値。1つの値が1セル | webでの表示 |

事実台帳は別の表として二重に保存するものではなく、表から読み出す形式です。同じ入力なら、同じバイト列の台帳になります。

## データベースの表

すべての行は、所有するチームと公開範囲を持ちます。表の間は、試合・クリップ・ポイント・イベントのIDでつながります。

### 取り込みと試合の骨格

| 表 | 1行の単位 | 主な内容 |
|---|---|---|
| `ingest_runs` | 1回の取り込み | 入力のSHA-256（試合のmanifest、カウント、補足）、定義の版、要約 |
| `match_contexts` | 1試合 | 種目、ルール、ペアの表示名、最初のサーバー、ネットとボールの寸法、時刻の変換 |
| `clips` | 1クリップ | クリップID、学習・評価の分割、試合内の開始・終了時刻、fps、フレーム数、3Dシーンの版とハッシュ、すべてのカメラで「プレー中のボールがない」とされた区間 |
| `court_net_profiles` | 1つのコート条件 | ネットの高さ（中央・ポスト）、ボールの半径、出どころ（標準・実測・独自） |
| `event_streams` | クリップごとのイベントの系列 | 出どころ（注釈・規則・モデル）、作成者と版、判定できたフレームの範囲 |
| `ball_events` | 1つの接触 | フレームと時刻、時刻の幅、種類、細かい分類、確かさ、コートの側、採用したか、統計に使えるか、ポイント内か、除外の理由 |
| `points` | クリップ内の1ポイント | ポイントの鍵（クリップ内・試合内）、開始・終了フレーム、得点前後のスコア、サーバー、勝者、終了原因とその出どころ、強制・非強制の判定 |

同じポイントが重なった複数のクリップに写っている場合、`points` の行はクリップごとに持ち、試合内の鍵（`match_point_key`）で同じポイントだと分かるようにします。

### 誰が打ったか

| 表 | 1行の単位 | 主な内容 |
|---|---|---|
| `shot_hitter_estimates` | 1つの打球 | 判定の状態、打者（クリップ内の行と追跡ID）、根拠にした部位、最良のスコア、次点との差、棄権の理由、全候補 |
| `player_identity_maps` | クリップ内の追跡の1区間 | クリップ内の追跡ID、試合を通した選手ID、区間、判定の状態、根拠 |
| `team_pair_assignments` | クリップ内のペアの1区間 | ペアの鍵（2人の選手ID）、得点チーム（A/B）、コートの側、区間、判定の状態 |
| `player_position_samples` | 打球またはポイントの終わりの時点の1選手 | 位置（x、y）、立ち位置の区分、選手、ペアの側、ポイントの得失、欠測の理由。最善推定だけが使う補足の観測（`estimation_support`） |
| `shot_pose_samples` | 1つの打球の打者 | 体幹の傾き、膝の曲がり、打球の成功・ミス・保留とその根拠、打点の前後の骨格、欠測の理由 |

### どう飛んだか

| 表 | 1行の単位 | 主な内容 |
|---|---|---|
| `flight_arcs` | 接触から次の接触までの1飛行 | 開始・終了のイベントとフレーム、有効なフレーム数、実測か推定か |
| `shot_geometry_features` | 1つの打球 | 打点（x、y、z、高さ）、打球後・打球前の速さ、進む向き、最初のバウンドの位置と時刻、着弾の深さ・レーン・コース、ラインまでの余裕、イン・アウトの判定、着弾が実測か推定か、欠測の理由、区分の候補、当てはめの品質 |
| `net_plane_crossings` | ネット面の1回の通過 | 通過の位置と時刻、打球からの経過時間、ネットの上端からの余裕、通過の状態 |

### サーブとポイントの結果

| 表 | 1行の単位 | 主な内容 |
|---|---|---|
| `serve_attempts` | 1回のサーブの試行 | 何本目か、やり直しの番号、結果（`in`、`fault`、`let`、`unknown`）、フォルトの原因、出どころ |
| `point_outcome_predictions` | 規則が推定した1ポイントの結果 | 終了原因、勝者の側、終了のフレームと時刻、根拠 |
| `point_score_predictions` | 規則が復元した1ポイントのスコア | 基準点の方針、サーバー、勝者、得点前後のスコア |
| `match_sequence_runs` / `_points` / `_options` / `_transitions` | 試合全体の系列推定 | 実行の設定と入力のハッシュ、ポイントごとの確定値・候補・保留、クリップ内の選択肢、スコアの遷移 |

### 評価用の正解・統計・その他

| 表 | 1行の単位 | 主な内容 |
|---|---|---|
| `point_outcome_gt_releases` / `_labels` / `_serve_attempts` | 人がレビューしたポイントの結果 | 終了原因、決め手の接触、勝者（未確定なら空）、確信度、レビューの出どころ、サーブの試行 |
| `metric_snapshots` | 統計の1セル | 下の「統計の1セル」を参照 |
| `published_match_summaries` | 公開する試合の要約 | web向けの要約と、入力の指紋 |
| `fact_test_score_receipts` | test の採点の受領記録 | 1回限りの採点を保証する予約と結果 |
| `organizations`、`teams`、`users`、`team_memberships` | 利用者とチーム | アクセスの境界 |

## 事実台帳

### 1記録の形

| 項目 | 内容 |
|---|---|
| `id` | 記録のID。出どころの表・行・列と事実の種類から決まる（例：`points/41/score_after_json/score_after`） |
| `kind` | 事実の種類（下の30種類） |
| `subject` | 何についての事実か。試合、クリップ、分割、フレーム、関連するポイント・イベント・サーブの試行・追跡。重なったクリップに写った同じポイントや接触は、同じ `identity_key` を持つ |
| `source` | 出どころ。表、行のID、出どころの種類、列 |
| `decision` | 状態：`confirmed`（確定）、`held`（保留）、`not_applicable`（対象外） |
| `value` | 確定した値 |
| `prediction` / `candidates` | 保留のときの第1候補と、他の候補。値、出どころ、スコア、次点との差 |
| `hold_reason` | 保留の理由コード |
| `prediction_missing_reason` | 保留で候補も出せないときの理由（候補なし、候補が同点など） |
| `exclusion_reason` | 対象外の理由 |
| `dependencies` / `blocking_dependencies` | この事実が依存する他の記録と、そのうち保留の原因になった記録 |
| `chain` | 保留が自分の根拠不足によるか（`root`）、上流の保留を引き継いだか（`inherited`） |
| `hold_origin` | 保留の由来。判定した段階、発火した規則、適用した閾値、そのときの観測値、上流の理由コード |
| `metadata` | 種類ごとの補足 |

**実際の記録の例**（明治の試合、`clip_040` の得点後スコア）

| 項目 | 値 |
|---|---|
| `id` | `points/41/score_after_json/score_after` |
| `kind` | `score_after` |
| `decision` | `held` |
| `hold_reason` | `multiple_candidates`（スコアの候補が複数残った） |
| `prediction` | ゲーム 2–3、ポイント 2–0（出どころは試合全体の系列推定） |
| 上流の理由コード | `score_uncertainty_propagated`（前のポイントの不確かさが伝わった） |

この記録は、人が確定したカウント（ゲーム 2–3、ポイント 1–1）と照合すると、予測が外れていた例です。保留にしていたので、確定だけを読む用途には入りません。

### 事実の種類

| まとまり | 種類 | 値の例 |
|---|---|---|
| 接触 | `contact_kind`、`contact_subtype`、`contact_court_side`、`contact_zone`、`contact_height`、`outgoing_speed` | 種類は打球・バウンド・ネット。立ち位置の区分は `net_front`、`service_line`、`midcourt`、`baseline`、`behind_baseline` |
| 誰が打ったか | `shot_hitter`、`player_identity`、`court_pair`、`scoring_team`、`player_position_zone` | 打者はクリップ内の追跡、選手IDは `player_01` など、得点チームは A/B。選手の位置の区分は `net_to_service_line`、`service_line_to_baseline`、`behind_baseline` |
| どう飛んだか | `first_bounce`、`net_crossing_time`、`landing_result`、`landing_lane`、`landing_depth`、`landing_course`、`shot_outcome` | イン・アウトは `in`、`out_long`、`out_wide`、`out_both`。打球の結果（`shot_outcome`）は、有効（`legal`）か、ミスの種類 |
| サーブ | `serve_number`、`serve_result`、`serve_replay_index` | 1本目・2本目。結果は `in`、`fault`、`let` |
| ポイント | `point_correspondence`、`point_server_team`、`point_server_pair`、`point_server_player`、`point_winner`、`point_winner_pair`、`terminal_cause`、`score_before`、`score_after` | 終了原因は `net_error`、`out_long`、`out_wide`、`out_both`、`double_fault`、`unreturned`、`other` |

種類ごとの「確定とする条件」は [保留基準](Analysis-Hold-Criteria#事実の種類ごとの確定の条件) にまとめています。

### 出どころの種類

台帳の `source` は、決まった語彙から選びます。同じ種類の事実でも、出どころが違えば区別して扱います。

| 分類 | 出どころの種類 |
|---|---|
| 人の記録 | `projects_json`（人が確定したカウント）、`manual_confirmed`（人が確認した補足）、`outcome_gt`（人がレビューしたポイントの結果）、`annotation_identity`（人が目視で付けた選手ID） |
| 注釈 | `annotation`（接触の詳細な注釈。明治の試合ではAIが付けたもの） |
| 記録と注釈から導いた値 | `derived_annotation_score`（注釈と確定カウントから導いた値）、`reviewed_opening_serve`（レビュー済みの系列で、最初のサーブから決めた値） |
| 自動の推定 | `rule`、`model`、`auto_link`（選手IDの連結）、`court_pair`、`geometry`、`geometry_observed`、`geometry_estimated`、`point_rule`、`auto_score`、`match_sequence`、`continued_play` |
| その他 | `unknown`。`vlm` は予約語で、現在は行がない |

## 統計

### 指標辞書

指標辞書は43個の指標を定義します。各指標は、数える単位、対象（チーム、ペア、選手）、絞り込みの条件、分子と分母に必要な根拠を持ち、指標ごとに版を付けます。

| 分野 | 指標 |
|---|---|
| ポイント（5） | `point.played_count`、`point.win_rate`、`point.terminal_cause_count`、`point.forced_error_count`、`point.unforced_error_count` |
| サーブ（11） | `serve.point_win_rate`、`serve.first_in_rate`、`serve.first_point_win_rate`、`serve.second_point_win_rate`、`serve.double_fault_count`、`serve.double_fault_rate`、`serve.ace_count`、`serve.ace_rate`、`serve.type_share`、`serve.course_share`、`serve.mean_speed` |
| リターン（2） | `return.point_win_rate`、`return.in_play_rate` |
| ショット（11） | `shot.count`、`shot.type_share`、`shot.terminal_error_rate`、`shot.unreturned_point_count`、`shot.miss_rate`、`shot.net_error_rate`、`shot.out_long_rate`、`shot.out_wide_rate`、`shot.out_both_rate`、`shot.mean_speed`、`shot.mean_contact_height` |
| ラリー（2） | `rally.contact_count`、`rally.completed_shot_count` |
| 条件つき（5） | `conditional.point_win_rate`、`conditional.shot_error_rate`、`conditional.landing_out_rate`、`conditional.landing_geometry_out_rate`、`conditional.landing_point_win_rate` |
| ゲーム（2） | `game.service_win_rate`、`game.return_win_rate` |
| スコアの局面（4） | `score.break_point_conversion_rate`、`score.break_point_saved_rate`、`score.game_point_conversion_rate`、`score.match_point_conversion_rate` |
| 立ち位置（1） | `position.zone_share` |

### 統計の1セル

`metric_snapshots` の1行が、1つの指標・1つの対象・1つの条件の値です。厳格と最善推定は別の世代として保存するので、同じ指標・対象・条件のセルが、読み方ごとに1つずつあります。現在の統計の生成の版は `analytics_statistics.v21` です。

| 項目 | 内容 |
|---|---|
| `metric_id`、`definition_version` | 指標と、その定義の版 |
| `subject_type`、`subject_id` | 対象（チーム A/B、ペア、選手、ポイント） |
| `filters` | 条件。入力の条件（`mode`）、事実ごとに許した出どころと、厳格か最善推定か（`input_policy`）、区分、確定の根拠の内訳（`confirmation_evidence`） |
| `numerator`、`denominator`、`value` | 分子、分母、値 |
| `estimate_kind` | 値の確かさの種類（下表） |
| `lower_bound`、`upper_bound` | 区間の下限と上限 |
| `candidate_count`、`resolved_count`、`unknown_count`、`excluded_by_reason` | 候補の数と、解決・不明・除外の内訳 |
| `status` | 網羅の状況：`complete`（不明なし）、`partial`（不明あり）、`unavailable`（分母が0） |
| `source_ids` | 分子と分母の根拠になった行のID |

| `estimate_kind` | 意味 |
|---|---|
| `exact` | 確定した根拠だけから出した値 |
| `reference` | 推定を含む参考値（予測した接触、自動の選手ID、幾何のライン判定の候補、最善推定で埋めた入力などに基づく） |
| `bounds` | 値を1つに決めず、取りうる範囲を示す区間。`value` は空 |
| `unavailable` | 値も区間も出せない |

最善推定のセルは、`filters.confirmation_evidence` の中に、埋めた入力の一覧（`estimated_inputs`）と件数（`estimated_input_count`）を持ちます。1件ごとに、表、行のID、項目、元の保留理由、使った規則、埋めた値が残ります。厳格のセルの件数は0です。

`source_ids` を辿ると、1つの値から、元になったポイント・ショット・サーブの試行、さらにカメラ映像のフレームまで戻れます（`metrics evidence` コマンド）。

## 読み出し方

事実台帳は、保留の扱いを選んで読み出せます。

| 読み出し | 含まれる記録 |
|---|---|
| 厳格（`strict`） | 確定した事実だけ |
| 教師（`teacher`） | 確定に加えて、実測の正解率が高いと確かめた保留の予測 |
| 実用（`practical`） | 教師に加えて、推定として使える保留の予測 |

読み出した各記録は、元の `decision` と、採用した値（`adopted_value`）、採用の根拠（確定、方針による採用、推定、未検証の推定）を持ちます。どの保留を採用するかの決め方は [保留基準](Analysis-Hold-Criteria#保留の予測を使うかどうかの方針) を参照してください。

この3通りは、事実台帳の記録の読み出し方です。統計の [最善推定](Analysis-Best-Estimate) は、統計を計算するときに保留を規則で埋める別の仕組みで、「実用」とは採用の決め方も結果も異なります。

主なコマンドは次のとおりです。

| コマンド | 出力 |
|---|---|
| `analytics facts export` | 事実台帳（JSON）。全体のSHA-256も出力する |
| `analytics facts read --mode strict｜teacher｜practical` | 保留の扱いを選んだ読み出し |
| `analytics match-build run` | 試合フォルダから統計までの一括生成 |
| `analytics metrics generate` | 統計の生成（既定は厳格。`--best-estimate` で最善推定） |
| `analytics metrics compare-holds` | 厳格と最善推定の `statistics.json` を比べた、保留を持つセルの数と理由の内訳 |
| `analytics metrics evidence --id <セルのID>` | 1つのセルの根拠 |
| `analytics export` / `analytics query <表>` | 表の書き出しと照会（JSON、CSV） |

## 規模の実例：明治の試合

明治の1試合（69クリップ）を2つの入力の条件で処理したときの、事実台帳の記録数です（2026-12-08 計測）。その後、人のレビューが加わったため、現在の入力で数え直すと一致しない可能性があります（[明治の試合での実測](Analysis-Hold-Criteria#明治の試合での実測)）。

| 入力の条件 | 確定 | 保留 | 対象外 | 厳格な統計のセル数 |
|---|---:|---:|---:|---:|
| レビュー済み系列（AIの注釈と、人が確定したカウント・終了原因を使う） | 7,260 | 1,246 | 1,341 | 3,412 |
| 自動（ラベルを使わない） | 3,839 | 3,015 | 900 | 3,304 |

種類ごとの内訳と、確定・保留それぞれの正しさは [保留基準](Analysis-Hold-Criteria#明治の試合での実測) に、最善推定で保留がどこまで減るかは [最善推定](Analysis-Best-Estimate#明治の試合での実測) に載せています。

## 対応するコード

| 内容 | 正本 |
|---|---|
| 表の定義 | [`db/models.py`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/analytics/db/models.py) |
| 事実台帳の記録の形と語彙 | [`facts/contracts.py`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/analytics/facts/contracts.py) |
| 事実台帳の仕様 | [`analytics` README（Fact ledger）](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/analytics/README.md#fact-ledger) |
| 指標辞書 | [`metrics.py`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/analytics/metrics.py) |
| 統計のセルと根拠 | [`analytics` README（Regenerate statistics）](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/analytics/README.md#regenerate-statistics-and-inspect-a-cell) |
| 最善推定の記録 | [`statistics_estimates.py`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/analytics/statistics_estimates.py) |
| 記録数の出典 | [保留の由来の照合](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-i3773-meiji-v6-fact-hold-origins/README.md)、[test の採点](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-i3714-meiji-v6-test-scoring/README.md) |

このページは、本体リポジトリのコミット `222cf5bdc`（2026-12-21）の内容に基づきます。「規模の実例」の値は 2026-12-08 の計測です。
