# scene抽出層：出力の詳細

[Home](Home) › [tennis-sceneの全体像](Tennis-Scene-Overview) › [scene抽出層](Scene-Extraction-Layer) › 出力の詳細

scene抽出層の出力は、ラリー（クリップ）ごとの3Dシーン `SceneResult` です。このページは、その中身（配列の形、座標、単位）、値が有効かどうかの表し方、保存場所を説明します。作り方は [処理の詳細](Scene-Processing) にあります。

## 保存場所

1試合の入力と出力は、試合ごとの1つのフォルダにまとまります。

```text
tennis_multiview/matches/match_001/
├── match.json                  試合台帳（種目、ルール、ペア、カメラ、最初のサーバー）
├── raw/                        元動画（cam0.mp4 …）
├── human_annotation/           人の作業（時刻合わせ、ラリー区間、カウント、終了原因のレビュー）
├── ai_annotation/              AIの注釈（ボール位置、ボールイベント）
├── evaluation/                 評価用の参照（学習・評価の分割、選手IDの正解など）
├── clips/clip_NNN/
│   ├── clip.json, media/       切り出したクリップ（全カメラのfps・フレーム数・解像度をそろえた動画）
│   └── scene/                  このクリップの3Dシーン
├── scene/                      試合全体で共有する結果（コート、コートの向き、選手IDの連結）
└── manifest.json, SHA256SUMS   全体の来歴とハッシュ
```

クリップの `scene/` は、処理の部品ごとの結果と、それらを1つにまとめた3Dシーンを持ちます。

```text
clips/clip_NNN/scene/
├── scene.json                              採用中の結果を指す索引
├── annotation.json                         完成の印
├── configs/<設定のSHA-256>.yaml             実行時の設定の写し
├── components/<部品>/<成果物ID>/            部品ごとの結果（JSONと配列）
└── exports/<成果物ID>/scene.npz             3Dシーン本体（SceneResult）
    exports/<成果物ID>/scene.metadata.json   3Dシーンの付帯情報
```

- **採用版は `scene.json` が決める。** 部品の結果は内容から決まるIDで保存し、上書きしません。`scene.json` が「いまどの版を使うか」を指します。
- **依存をハッシュで辿れる。** 各部品の記述は、入力にした成果物、設定、モデルの重み、実装のSHA-256を持ちます。3Dシーンから元動画まで遡れます。
- **試合全体を検証できる。** `python -m src.tennis_scene.match_manifest verify <試合フォルダ>` が、`manifest.json` と `SHA256SUMS` を照合します。終了原因のレビューを保存すると、そのファイルと、`SHA256SUMS` の該当する1行だけが変わります。

読み込みは `src.tennis_scene.archive.load_scene_result(<クリップ>/scene)` を使います。チェックサムと依存の整合を確かめてから `SceneResult` を返します。

## 軸と座標

| 記号 | 意味 | 明治の試合での値 |
|---|---|---|
| N | カメラの台数 | 4 |
| P | 選手の人数（クリップ内の行） | 4（ダブルス） |
| T | フレーム数 | クリップごとに235〜2,108 |
| 17 | 関節の数（COCO17：鼻、目、耳、肩、肘、手首、腰、膝、足首） | 17 |
| 14 | コートの特徴点の数 | 14 |
| E | ボールイベントの数 | クリップごとに可変 |

**コート座標**は、コート中央（ネット中央の真下の地面）を原点にしたメートル単位の座標です。

| 軸 | 向き | 目安 |
|---|---|---|
| X | コートの横方向 | ダブルスのサイドラインが ±5.485 m |
| Y | コートの縦方向 | ベースラインが ±11.885 m、ネットが Y=0。Yの符号がコートの側を表す |
| Z | 上向き | 地面が 0 |

**画像上の2D座標**は、画素の位置を画像の幅と高さで割った値（0〜1）で保存します。**時刻**は、クリップ先頭を0とするフレーム番号です。明治の試合は59.94 fps、1920×1080です。

## 配列の一覧

### 選手

| 配列 | 形 | 内容 |
|---|---|---|
| `player_position` | P, T, 3 | 身体の基準点（骨盤）の位置。コート座標（m） |
| `player_yaw` | P, T | 身体の向き（Z軸まわりの角度） |
| `player_kp_3d` | P, T, 17, 3 | 複数カメラから三角測量した関節の3D位置（m） |
| `player_canonical_pose` | P, T, 17, 3 | 腰を原点にした関節の相対位置 |
| `smpl_body_pose` | P, T, 63 | 身体モデル（SMPL）の関節の回転 |
| `smpl_global_orient` | P, T, 3 | 身体全体の回転 |
| `smpl_betas` | P, 10 | 体格。選手ごとに1つ |
| `smpl_vertices_local` | P, T, 6890, 3 | 身体のメッシュの頂点（腰を原点にした局所座標） |
| `human_kp_2d` / `human_kp_vis` | P, N, T, 17, 2 / P, N, T, 17 | 各カメラでの関節の2D位置と信頼度 |
| `player_track_ids` | P | クリップ内での追跡ID |

### ボール

| 配列 | 形 | 内容 |
|---|---|---|
| `ball_3d` | T, 3 | ボールの3D位置。コート座標（m） |
| `ball_uv` / `ball_vis` | N, T, 2 / N, T | 各カメラでのボールの2D位置と、観測の有無 |

### コートとカメラ

| 配列・項目 | 形 | 内容 |
|---|---|---|
| `court_kp` / `court_vis` | N, T, 14, 2 / N, T, 14 | 各カメラでのコート特徴点の2D位置と可視性 |
| `metadata.court_reference` | — | 各カメラの内部・外部パラメータ（K、R、t）、コート上のカメラ位置、校正の誤差、基準カメラ、各カメラが半回転しているか |

カメラの校正は、コート平面のホモグラフィから作る近似（単一平面のピンホール、歪み補正なし）です。

## 有効かどうかの表し方

座標の値とは別に、「その値を使ってよいか」を示す印（mask）と、無効の理由コードを保存します。**無効な座標は0で埋めますが、0という値から有効かどうかを判断しません。** 必ず印を見ます。印や理由コードが欠けたり矛盾したりするファイルは、保存も読み込みも拒否します。

| 印 | 形 | 何が有効か | 理由コード |
|---|---|---|---|
| `player_observed` | P, T | その時刻に実際の2D観測がある | — |
| `player_valid` | P, T | 選手の位置（コート上への配置） | `player_rejection_code` |
| `player_heading_valid` | P, T | 選手の向き | — |
| `player_kp_3d_vis` | P, T, 17 | 三角測量した各関節 | `player_kp_3d_rejection_code` |
| `player_smpl_valid` | P, T | 配置した身体のメッシュ | — |
| `ball_3d_valid` | T | ボールの3D位置 | `ball_rejection_code` |

理由コードの0は「有効」です。0以外は次の意味を持ちます。

**関節とボールの三角測量**

| コード | 意味 |
|---|---|
| 1 | 視点が足りない（使える2D観測が2台未満） |
| 2 | 光線がほぼ平行で、位置が定まらない |
| 3 | 求めた点がカメラの後ろ側になる |
| 4 | 再投影誤差が大きい |
| 5 | 物理的にあり得ない範囲（関節では骨の長さの超過を含む） |
| 6 | 前後のフレームとの間で速すぎる |
| 7 | 幾何の計算が成立しない |

**選手の配置**

| コード | 意味 |
|---|---|
| 1 | その時刻に配置できる身体がない |
| 6 | 前後のフレームとの間で速すぎる |
| 101 | 配置に使える関節が足りない |
| 102 | 向きが幾何的に決まらない |
| 103 | 体格（スケール）を決める根拠が足りない |
| 104 | 体格（スケール）が許容範囲の外 |
| 105 | 最適化が収束しない |

後段の処理は、この印に従います。たとえば描画は、メッシュが無効なフレームでは有効な関節だけを描き、軌跡や速度は欠測をまたいで結びません。

## ボールイベント

打球・バウンド・ネット接触を、疎な表（イベント1件が1行）として持ちます。作り方によって2つの形式があり、どちらの形式かは `metadata.ball_events` の `version` と `source` に記録します。

| | 注釈の形式（明治の試合で採用） | 予測の形式 |
|---|---|---|
| 作り方 | AIが映像を見て付けた注釈 | 規則、または学習モデル |
| `ball_event_frame` | フレーム番号 | フレーム番号 |
| `ball_event_kind` | `shot`、`bounce`、`net`、`unknown` | `shot`、`bounce`、`net` |
| `ball_event_subtype` | 13分類（下表） | なし |
| `ball_event_status` | 確かさ：`certain`、`probable`、`uncertain` | なし |
| `ball_event_frame_uncertainty` | 時刻の幅（中心フレームからの±フレーム数） | なし |
| `ball_event_side` | 打者のコート側（−1：Y<0、+1：Y>0、0：不明または打球以外） | なし |
| `ball_event_score` | なし | 0〜1のスコア |
| `ball_event_coverage`（形はT） | イベントの有無を判定できたフレーム | 同じ |

細かい分類（subtype）は次の13種です。

| 大分類 | 細かい分類 |
|---|---|
| 打球 | `serve_overhead`、`serve_underhand`、`groundstroke_forehand`、`groundstroke_backhand`、`volley_forehand`、`volley_backhand`、`volley_center`、`smash` |
| ネット | `service_let`、`net_in`、`net_fault` |
| バウンド | `bounce` |
| 不明 | `unknown` |

注釈の形式は、**ポイント中の接触だけ**を表に入れます。ポイントが終わった後の球の扱いなどは表から外し、理由と一緒に部品 `event_detection` の根拠（`excluded_events`）へ残します。`ball_event_coverage` が偽のフレームは「イベントがなかった」ではなく「判定できなかった」を意味します。

## 選手ID

クリップ内の追跡IDは、そのクリップの中でしか通用しません。試合を通して同じ選手を指すために、匿名のID（`player_01` など）を割り当てます。

| 配列 | 形 | 内容 |
|---|---|---|
| `player_global_id_index` | P | 試合を通したIDの番号。確定していない行は −1 |
| `player_identity_status` | P | 状態（下表） |
| `player_identity_score` | P | 照合のスコア |
| `player_identity_margin` | P | 次点との差 |
| `player_frame_global_id_index` | P, T | フレームごとのID。未確定は −1 |

| 状態 | 意味 |
|---|---|
| `accepted` | 既知の選手に確定した。クリップ全体で同じID |
| `unresolved` | 照合を保留した（スコアや次点との差が基準に届かない） |
| `new_identity` | 登録済みのどの選手にも当てはめず、新しい人物として扱った |
| `mixed_track` | 1本の追跡の中で人物が入れ替わっている。区間ごとにIDを持つ |

`metadata.player_identities` に、IDの一覧、割り当ての方法、行ごとの状態と理由を保存します。試合全体の対応表は `scene/player_identity/<連結のSHA-256>/` に置きます（`player_identity_links.json`、`identity_registry.json`、`identity_gallery.json`）。打球を選手に結び付けるときは、打者の行と打球のフレームで `player_frame_global_id_index` を引き、−1 なら集計を保留します。

## 実例：明治の試合

明治4カメラの1試合（`match_001`、ソフトテニスのダブルス）で採用中の3Dシーンを集計した値です（2026-12-08 時点）。

| 項目 | 値 |
|---|---|
| クリップ数 | 69 |
| フレーム数の合計 | 46,228（約771秒） |
| カメラ・解像度・fps | 4台、1920×1080、59.94 fps |
| 選手の行 | 全クリップで4 |
| 形式 | 全クリップで選手IDつき（版5）、イベントは注釈の形式 |

| 有効性 | 有効な割合 | 無効の内訳 |
|---|---|---|
| ボールの3D位置 | 99.4% | 270フレームすべてが「視点が足りない」 |
| 選手の位置 | 99.6% | 「配置できる身体がない」692、「関節が足りない」44 |
| 身体のメッシュ | 99.3% | — |
| 関節の3D位置 | 99.6% | 「視点が足りない」7,272、「再投影誤差」5,633、「範囲外」427 |

| イベント | 件数 |
|---|---|
| 合計 | 620（打球330、バウンド259、ネット31） |
| 確かさ | `certain` 595、`probable` 24、`uncertain` 1 |
| 判定できたフレームの割合 | 95.9% |

選手IDは、4人×69クリップの276行すべてが `accepted` です。

1クリップの例（`clip_000`、356フレーム、約5.9秒）では、イベントは次の7件です。

| フレーム | 種類 | 細かい分類 | 打者の側 |
|---|---|---|---|
| 132 | 打球 | `serve_overhead` | +1 |
| 170 | バウンド | `bounce` | — |
| 198 | 打球 | `groundstroke_forehand` | −1 |
| 225 | 打球 | `volley_center` | +1 |
| 274 | バウンド | `bounce` | — |
| 299 | 打球 | `groundstroke_forehand` | −1 |
| 326 | ネット | `net_fault` | — |

7件とも確かさは `certain`、時刻の幅は±1フレームです。このクリップのフレーム100では、4人が Y=−11.8、−4.2、+1.5、+12.0 m 付近にいて、ボールは Y=+11.5 m、高さ3.8 mにあります（フレーム132のサーブの前）。

## 1コマンドの入口で作った試合

[試合を追加する流れ](Match-Build) のコマンドで作った試合も、保存場所と配列の形は同じです。値を読むときに、次の点が `match_001` と違います。

- **ボールがない時間は欠測になる。** 最初のトスの前、フォルトから次のトスまで、ポイントが終わった後は、AIの注釈が `no_active_ball`（プレー中のボールがない）と記録し、ボールの3D位置を求めません。`match_001` の注釈にはこの状態がないので、ボールの有効な割合は比べられません。同じ `clip_000` の356フレームのうち、3D位置があるのは、`match_001` では全フレーム、このコマンドで作った確認用の試合では263フレームです（[2026-12-09 の記録](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-i3786-combined-full/README.md)）。
- **全クリップが評価用（`test`）の扱いになる。** 学習用のクリップは設けません。

## 対応するコード

| 内容 | 正本 |
|---|---|
| `SceneResult` の定義と検証 | [`schema.py`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/schema.py) |
| 保存と読み込み | [`archive.py`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/archive.py) |
| 版ごとの配列の仕様 | [`tennis_scene` README](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/README.md#sceneresult-v2) |
| 部品の保存形式と `scene.json` | [`pipeline` README](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/README.md#成果物) |
| 三角測量の理由コード | [`triangulation.py`](https://github.com/Motoki0705/tennis-lab/blob/main/src/utils/geometry/triangulation.py) |
| 配置の理由コード | [`motion_alignment/temporal.py`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/motion_alignment/temporal.py) |
| 選手IDの対応表 | [`player_identity`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/player_identity/README.md) |

このページは、本体リポジトリのコミット `222cf5bdc`（2026-12-21）の内容に基づきます。「実例」の値は、2026-12-08 に作った3Dシーンの集計です。
