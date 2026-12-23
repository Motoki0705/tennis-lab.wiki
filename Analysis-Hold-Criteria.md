# analysis層：保留基準

[Home](Home) › [tennis-sceneの全体像](Tennis-Scene-Overview) › [analysis層](Analysis-Layer) › 保留基準

analysis層は、根拠が足りない事実を「保留」として残します。このページは、何がそろえば確定になり、何が足りないと保留になるかの基準と、保留した予測をどこまで使うかの決め方、実際の件数と正しさを説明します。処理の流れは [処理の詳細](Analysis-Processing)、記録の形は [出力の詳細](Analysis-Output) にあります。

## 保留とは

事実台帳の各記録は、次のどれかの状態を持ちます。

| 状態 | 意味 | 一緒に残すもの |
|---|---|---|
| 確定（`confirmed`） | 根拠がそろい、値が決まった | 値 |
| 保留（`held`） | 根拠が足りず、値を決めなかった | 理由コード、候補の予測、由来 |
| 対象外（`not_applicable`） | その事実を問えない場面（ポイント外の接触、着弾のないネットなど） | 対象外の理由 |

analysis層は、多くの事実を確定させることよりも、**確定した事実が正しいこと**を優先します。明治の試合の test（基準を調整していない11クリップ）では、確定した事実の誤りは、照合できた236件と217件のどちらでも0件でした（[明治の試合での実測](#明治の試合での実測)）。

保留は「分からない」で終わりではありません。多くの保留は候補の予測を持ち、その予測がどれだけ当たるかを実測して、用途ごとに使うかどうかを選べます。

## 保留の記録に残るもの

| 項目 | 内容 |
|---|---|
| `hold_reason` | 保留の理由コード。このページ末尾に一覧がある |
| `prediction` | 第1候補の予測。値、出どころ、スコアと次点との差（あれば） |
| `prediction_missing_reason` | 予測も出せないときの理由（候補がない、候補が同点、系列との対応がない、など） |
| `chain` | `root`：自分の根拠不足による保留。`inherited`：依存する上流の事実が保留なので保留 |
| `blocking_dependencies` | 保留の原因になった上流の記録のID |
| `hold_origin` | 保留の由来。判定した段階、発火した規則、適用した閾値、そのときの観測値、上流の理由コード |

`hold_origin` があるので、「閾値が0.18のところ、差が0.11だったので保留」のように、1件ごとに理由を数値で確かめられます。明治の試合では、保留4,261件のすべてで由来を辿れました。

## 事実の種類ごとの確定の条件

| 事実の種類 | 確定になる条件 | 保留のときの第1候補 | 依存する事実 |
|---|---|---|---|
| 接触の種類、細かい分類（`contact_kind`、`contact_subtype`） | 確かさが `certain` で、ポイント内にあり、統計に使える接触で、該当のラベルがある。注釈の系列では、注釈として採用済みであること | 保存済みのラベル（確信度つき） | 細かい分類は、接触の種類に依存 |
| 接触のコートの側（`contact_court_side`） | 側が −1 か +1 に決まっている | — | 接触 |
| 打者（`shot_hitter`） | 打者の判定が解決済みで、クリップ内の追跡が決まっている | スコアが最上位の候補（スコアと次点との差つき） | 接触 |
| 選手ID（`player_identity`） | 対応が解決済みで、試合を通したIDがある | 保存済みのID（スコアと差つき） | — |
| ペア、得点チーム（`court_pair`、`scoring_team`） | ペアの鍵があり保留がない。A/Bの割り当てが解決済みで保留がない | 保存済みの鍵やA/B。サーブ側・レシーブ側の顔ぶれから集めた票が一致する場合の値 | 選手ID → ペア → 得点チーム |
| イン・アウト（`landing_result`） | 実測の着弾で、`in`、`out_long`、`out_wide`、`out_both` のどれかに決まる | 推定の着弾の結果、または不確かな判定の名目の値（他の候補と余裕つき） | 打球 |
| 着弾のレーン・深さ・コース、打点の立ち位置 | 実測の着弾の区分、または解決済みの立ち位置 | 推定の区分、または名目の位置に区分の境界を当てた値 | 着弾または打球 |
| 最初のバウンド、ネットの通過時刻、打点の高さ、打球の速さ | 実測に基づく値 | 推定の値 | 打球 |
| 選手の立ち位置（`player_position_zone`） | 接触の時刻の幅の全体で、同じ選手・同じペア・同じ区分の有効な位置がある | — | 接触、選手ID、ペア |
| ショットの結果（`shot_outcome`） | 終了を決めた接触、または結果に依存しない実測の着弾の判定 | 「プレーが続いた」ことに基づく「有効」の予測 | 接触、返球の並び |
| ポイントの対応（`point_correspondence`） | 系列推定で「同じポイント」と確かめられた | なし | — |
| サーバー（チーム・ペア・選手）、勝者（チーム・ペア）、終了原因、得点前後のスコア | 保存済みの値があり、出どころに保留がない。終了原因の `unknown` と `other` は保留のまま | 保存済みのポイントや系列の候補 | ポイントの対応、サーバーのペア、A/Bの割り当て |
| サーブが何本目か、サーブの結果（`serve_number`、`serve_result`） | 番号が保存されている。結果が解決している（2つは別々に判定する） | 系列や重なった観測から1つに決まる値。未解決の結果には、サービスボックスの判定 | ポイントの対応、前の試行、打球、着弾 |
| サーブのやり直しの番号（`serve_replay_index`） | 確定させない | 重なった観測から得たやり直しの番号の候補 | 打球 |

## 主題別の基準

保留になる場合と、その基準（閾値）を主題ごとにまとめます。行の番号（A1 など）は、ページ末尾の [理由コードの一覧](#理由コードの一覧) と対応します。

### A. 接触の確かさ

| 番号 | 保留になる場合 | 基準 |
|---|---|---|
| A1 | ポイント内の接触が、必要な確かさ、または統計に使える条件を満たさない | 確かさが `certain` で、統計に使える観測であること |
| A2 | 保存された接触に、求めるラベルがない | 種類が分かっている、または細かい分類があること |
| A3 | 接触・打者・ポイントの役割について、使えるコートの側がない | 側が −1 か +1 に決まっていること。役割の対応には基準のフレームも必要 |

### B. 打者

| 番号 | 保留になる場合 | 基準 |
|---|---|---|
| B1 | 打者を探すためのボールや選手の根拠がない | 有効なボールと選手のサンプルが少なくとも1つずつあること。ボールが1サンプルだけなら、接触のフレームにあること |
| B2 | 最良の候補が届く範囲を超える。または腰だけで支持されている | 手首から1.30 m、腰から1.85 m 以内。確定には手首の観測が必要 |
| B3 | 上位2人のスコアが近すぎる | スコアの差が0.18以上 |
| B4 | 打球の時刻、コートの側、関節の支持のどれかが足りない | 時刻の不確かさが0.10秒以内。ネット際の範囲は0.70 m。コートの側の不感帯は0.15 m |

### C. 選手ID・ペア・得点チーム

| 番号 | 保留になる場合 | 基準 |
|---|---|---|
| C1 | 選手IDの対応に、IDのない区間、または解決済みのIDがない行がある | 固定した対応表の状態に従う |
| C2 | コート上の顔ぶれが足りない、続く時間が短い、または各人に一意のIDがない | 各側に決まった人数の別々の選手が、ネットから0.35 m以上離れて、0.25秒以上（かつ2フレーム以上）いること。0.25秒以内の途切れは、同じ顔ぶれで、秒速12 mでもネットまで往復できない場合だけつなぐ |
| C3 | ペアをA/Bに対応付けられない。または対応付けた側が、観測した側と矛盾する | その区間を覆うペアがちょうど1つあり、チームが解決済みで、側が一致すること |
| C4 | A/Bを決める基準点がない、基準点の票が割れる、顔ぶれが矛盾する | 関係する基準点が1つ以上あり、顔ぶれごとに票が一致すること |
| C5 | 自動の選手ID付けで、比べられる外観がない、最良の照合が弱い、同じクリップの別の選手に取られた、次点との差が小さい、または登録済みの選手の集まりに入らない | 1対1の対応で、スコアと次点との差が設定の下限以上であること。または、登録済みの選手を含む集まりに入ること |
| C6 | 評価用の人物IDで、同じIDが複数の追跡に付く、観測したフレームにIDがない、または追跡の観測がない | 1つのIDが、その追跡の観測した全フレームを支え、ほかの追跡に付いていないこと |

基準点は、確定したスコアが示すサーバーと、確かなサーブの注釈が示すサーブの側を突き合わせたものです。

### D. 軌道と飛行

| 番号 | 保留になる場合 | 基準 |
|---|---|---|
| D1 | 飛行が、ボールの追跡や注釈の欠測、不明なイベント、重なったイベントの窓をまたぐ | 必要な飛行の区間が観測で覆われ、イベントの順序が決まっていること。欠測があっても、範囲を限定した飛行の検査（D7）を満たせばよい |
| D2 | 使えるバウンドの前に、飛行が終わるか、ポイントの境界が来る | 飛行の中に、根拠のある最初のバウンドがあること |
| D3 | 飛行の当てはめに、観測の欠測がある、実測の3Dがない、当てはめを作れない | 接触の前後およそ0.10秒に、片側3つ以上の実測サンプルがあること |
| D4 | 当てはめた飛行が、実測のサンプルや、隣の飛行から外れる | サンプルの残差が最大0.30 m以内。2本の飛行の食い違いが0.35 m以内 |
| D5 | 補正の対象の窓に、ボールを直接観測していないフレームがある | 窓の全フレームに、直接の観測があること |
| D6 | 接触の時刻、または地面との接触が、2本の飛行で支持されない | 時刻の標準偏差が0.070秒以内で、正規化した速度変化が3以上。バウンドは、地面の高さの誤差が0.20 m以内で、下降の後に上昇すること |
| D7 | 欠測したフレームの間に、接触やラインの通過がありうる。または欠測の両端に実測がない | 欠測の間の飛行の範囲を、測定誤差0.12 mと、加速度の上限800 m/s²（ソフトテニス）で見積もる |
| D8 | ネットの通過時刻、打点の高さ、打球の速さに、実測の支持がない | 確定には、出どころが実測（`observed`）であること |

### E. 着弾・ライン・区分

| 番号 | 保留になる場合 | 基準 |
|---|---|---|
| E1 | 着弾や区分が、推定、不確か、または得られない | 確定には、実測の出どころと、決まった値が必要 |
| E2 | 着弾の誤差の幅が、ラインやコートの半分の境界をまたぐ。またはサーブの左右やコースの左右を区別できない | 誤差の幅の全体が、1つの判定だけを与えること。水平方向の誤差には0.15 mの下限を置く |
| E3 | 着弾位置の誤差の幅が、複数の区分にかかる | レーンの境界は、コート幅の3等分の位置。深さの境界は、ベースラインから 0、2、4 m |
| E4 | 打点の誤差の幅が、立ち位置の区分の境界をまたぐ。または必要な位置の根拠がない | 区分の境界は、サービスライン（ネットから6.40 m）とベースライン（11.885 m）の前後 ±1 m。区分が1つに決まること |
| E5 | ポイントの規則が使うラインの根拠では、イン・アウトを区別できない。またはアウトは確かでも、方向（長い・横）が定まらない | ラインから0.15 m以内は判定しない。方向は、支持される判定の間で一致すること |

水平方向の誤差の下限0.15 mは、明治の試合の train の着弾を参照にして決めた値です。E2 は軌道の当てはめ（S4）の誤差の幅を使い、E5 はバウンドの時刻の幅に入る観測位置を使います。同じ着弾で2つの結論が食い違うことがあります。

### F. 選手の位置

| 番号 | 保留になる場合 | 基準 |
|---|---|---|
| F1 | 位置のサンプルに、有効な選手、ID、ペア、ペアのA/B、コートの側のどれかがない | 有効な3Dの観測と、一意のID・ペア・チーム・コートの側が必要 |
| F2 | 接触の時刻の幅の中で、立ち位置の区分が変わる、または観測が欠ける | 接触のフレーム ± 時刻の幅の全体が、同じID・同じペア・同じ区分で覆われること。区分の境界は、サービスライン（ネットから6.40 m）とベースライン（11.885 m） |
| F3 | シーンに4人分の追跡がない。または接触の時点で、1つのチームが両側に、または両チームが同じ側にいることになる | 追跡がちょうど4人分あり、2つのチームが反対側にいること |

### G. ポイントの終わり方

| 番号 | 保留になる場合 | 基準 |
|---|---|---|
| G1 | クリップに、根拠のある終わりがない。または不確か・不明な接触が判定を妨げる | 根拠のある接触と、順序の決まった終了のイベント、または「返球なし」が観測された末尾が必要 |
| G2 | 連続する打球を、相手どうしの打球として解釈できない。または期待する着弾を確かめられない | ラリーの打球は、側が交互になること。着弾、または根拠のある返球があること |
| G3 | 後の接触が、想定した終わり方、やり直し、サーバーと矛盾する | 終わり方が1つに整合し、やり直しの前後でサーバーが同じであること |

### H. サーブ

| 番号 | 保留になる場合 | 基準 |
|---|---|---|
| H1 | フォルトやレットの後に、根拠のないやり直しが続く | やり直しまでが観測で覆われ、接触の順序が決まっていること。自動の条件では、やり直しまで0.85秒以上空いていること |
| H2 | ポイントの始まりがない、根拠が弱い、または何本目かを決めるには映像の始まりが遅い | 根拠のあるサーブがあること。始まりが写っていない場合は、0.5秒の前置きがあること |
| H3 | 1本目のフォルトやレットの後に、必要なやり直しがない。またはサーブを直接ボレーした場面で、ネットに触れたかを確かめられない | 1本目のフォルトの後の2本目、レットの後のやり直し、ネット接触を裏付ける根拠があること |
| H4 | 観測したサーブややり直しに、結果を決める根拠がない | サービスの判定には、該当する飛行・接触・着弾の根拠が必要 |
| H5 | 前の試行が決まらず、番号を付けられない。または重なったクリップの観測が食い違う、時刻が曖昧で同じサーブか区別できない | 前の番号・結果・やり直しの根拠から、続き方が1つに決まること。まとめる観測は、どの2つの時刻の差も、それぞれのクリップの半フレーム分の合計以内であること |
| H6 | サーブの事実に、保存済みの値がない。または幾何の「イン」の予測が、確定した2本目と矛盾する | 番号か結果が分かっていて、確定した試行と整合すること |
| H7 | 人のレビューで、サーブの番号や結果を確かめられない | 番号が分かっている、または結果に独立した根拠があること |
| H8 | 人のレビューのサーブに、引用する観測がない、根拠と矛盾する、または結果が「不明」と記録されている | 対応する接触と、根拠のある1つの結果があること |
| H9 | 注釈から導くサーブで、サーブの注釈が不確か、結果を決めるイベントがない・不確か・途中に欠測がある、または有効なサーブと言えない | 確かなサーブから、確かなネットフォルト、レット、または1回のバウンド後の相手の返球までが、観測で覆われていること |
| H10 | 注釈から導くサーブで、サーブがプレーの後にある、番号やサーブ側が1つに決まらない、確定したポイントと矛盾する、または間に別のイベントが入る | 試行の順序が1つに決まり、すべての結果、サーブ側、確定したポイントと整合すること |
| H11 | 系列の推定で、選んだ経路が、観測したサーブの判定や返球と食い違う。または接触の時刻が重なり、順序が決まらない | 観測した判定と返球が経路と一致し、接触の順序が1つに決まること |

### I. ポイントの対応・スコア・系列

| 番号 | 保留になる場合 | 基準 |
|---|---|---|
| I1 | 系列に、一意のポイント、欠けのない値、ルール上の経路がない。または成り立つ経路どうしが食い違う | 成り立つすべての経路で、同じポイント、同じ値になること |
| I2 | スコアが未確定。または、そのポイント自体は決まっていても、前のポイントのスコアの不確かさが伝わる | 成り立つすべての遷移で、同じスコアになること |
| I3 | 自動の条件で、開始の状態がない、観測が両立しない、途切れがある、候補が多すぎる | ルール上つながった状態で、開始の設定が分かっていて、スコアの候補が1,024以下であること |
| I4 | 過去の形式のポイントや系列の項目が、具体的な理由なしに欠けている | 解決済みの値が必要 |
| I5 | 系列やスコアの記録に、引用できるクリップ内の結果がない | クリップ内の結果が1つ以上保存されていること |
| I6 | クリップが、自動のスコアにポイントを提供できない | 規則の系列から推定したポイントが必要 |
| I7 | 「プレーが続いた」ことから、打球は有効だったと予測できる（ショットの結果） | 予測は出すが、確定には、結果に依存しない別の根拠が必要 |
| I8 | サーブの試行がクリップ内の終わり方と矛盾する、または観測の切れ目にポイントがある。上流の原因としてだけ現れる | サーブの試行と整合する終わり方が、観測で覆われた範囲にあること |

### J. 人のレビューとの照合

| 番号 | 保留になる場合 | 基準 |
|---|---|---|
| J1 | レビューが食い違う、原因を未確定のままにしている、または数えられない原因（`other`、`unknown`）を記録している | 勝者が整合し、根拠のある原因があること |
| J2 | 人のレビューを、保存した系列のポイント、始まり、スコアに結び付けられない | 一意に結び付いたポイント、一致する始まり、整合するスコアがあること |
| J3 | レビューに勝者がない。または、原因を採用するのに必要な、勝者がいたコートの側が分からない | 勝者が記録されていること。原因には、勝者がいた側も必要 |
| J4 | レビューした終わり方が勝者の記録と矛盾する、勝者がいた側がスコアや系列と矛盾する、または原因が、系列で確定した原因と違う | 勝者、コートの側、原因が、分かっているすべての記録と一致すること |
| J5 | レビューに対応する系列のポイントが、クリップにない、または2つ以上ある | クリップの系列のポイントが、ちょうど1つであること |

### K. 根拠の欠落

| 番号 | 保留になる場合 | 基準 |
|---|---|---|
| K1 | 保存した幾何に、時刻の当てはめを棄却したときの比較値がない | 幾何を抽出し直す、または取り込み直して比較値を保存する |
| K2 | 台帳に、出どころの行、または出どころの説明がない | 既知の読み出しを通じて根拠を得られること |

## 保留の連鎖

事実は互いに依存します。上流の事実が保留なら、それを使う下流の事実も保留になります。矢印は「上流 → 下流」です。

**接触から決まる事実**

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 280}}}%%
flowchart TD
    CK["接触の種類"]
    SUB["接触の細かい分類"]
    HIT["打者"]
    LAND["着弾・イン・アウト"]
    BIN["着弾の区分"]
    CK --> SUB
    CK --> HIT
    CK --> LAND --> BIN
```

**ポイントの事実**

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 280}}}%%
flowchart TD
    ID["選手ID"]
    PAIR["ペア"]
    TEAM["得点チーム A/B"]
    CORR["ポイントの対応"]
    PT["サーバー・勝者<br>終了原因・スコア"]
    SRV["サーブの番号・結果"]
    ID --> PAIR --> TEAM --> PT
    CORR --> PT
    CORR --> SRV
```

サーブの番号と結果は、ポイントの対応のほかに、サーブの接触、その着弾、前の試行にも依存します。

台帳は、保留ごとに「自分の根拠不足か（`root`）」「上流から引き継いだか（`inherited`）」と、原因になった上流の記録を残します。これにより、元になった保留を特定でき、「この保留を解消すると、下流の何件が解けるか」を数えられます。

明治の試合では、保留のうち上流から引き継いだものは、レビュー済み系列で1,246件中146件、自動で3,015件中845件でした。自動の845件のうち701件は、規則が検出した接触の確かさが `probable` 止まりで種類を確定できず、細かい分類がそれを引き継いだものです。

## スコアの連鎖で進めるか止めるか

自動の条件では、クリップ内の規則が保留にしたポイントでも、スコアの連鎖を続けられる場合があります。「どちらかが1点取った」ことだけは確かな保留なら、両方の場合を候補として持って進めます。ポイントの数やサーバーが変わりうる保留では、連鎖を止めます。

| クリップ内の規則の保留理由 | 連鎖の扱い | 理由 |
|---|---|---|
| なし | 進める | ポイントが保留なしで決まっている |
| `no_decisive_contact`、`second_bounce_side_unresolved`、`net_stopped` | 両方の勝者で進める | 終わりの根拠では結果が決まらない |
| `hitter_side_unknown`、`intercepted_before_bounce`、`landing_unavailable`、`near_line`、`no_landing`、`self_court_bounce`、`service_box_side_unknown`、`uncertain_landing` | 両方の勝者で進める | 接触や着弾の幾何では結果が決まらない |
| `point_truncated`、`tracking_gap`、`uncertain_contact`、`serve_result_unknown` | 両方の勝者で進める | 始まりは分かっているが、結果の前で根拠が途切れる |
| `contact_side_unknown`、`no_live_contact`、`point_start_unresolved`、`serve_contact_uncertain`、`serve_not_observed` | 止める | 始まりやサーブの側を決められない |
| `ambiguous_event_order`、`legal_serve_followed_by_serve`、`multiple_points_or_server_conflict`、`serve_restart_tracking_gap`、`serve_restart_unknown_contact`、`serve_restart_unresolved`、`service_fault_followed_by_return` | 止める | 想定外のやり直しや順序の不確かさで、ポイントの数やサーバーが変わりうる |
| `first_fault_without_second_serve`、`let_after_bounce`、`serve_attempt_number_unknown`、`serve_volley_net_contact_unresolved`、`service_let`、`service_let_without_replay` | 止める | フォルトややり直しだけで、得点が入っていない可能性がある |
| `bounce_outside_point`、`net_fault_followed_by_contact`、`point_boundary`、`same_side_or_unresolved_consecutive_contacts`、`terminal_landing_followed_by_contact`、`unknown_contact`、`unknown_event` | 止める | ポイントの境界や、プレーが続いていたかが決まらない |

この表は、クリップの中にポイントがいくつあるか分からない場合の扱いです。1クリップが1ポイントと分かっている場合は、どの保留でも両方の勝者で進めます。連鎖が止まると、その後のポイントのスコアは `score_chain_interrupted` で保留になります。

## 保留の予測を使うかどうかの方針

保留の予測を使ってよいかは、推測ではなく、実測の正解率で決めます。

1. **群に分ける。** 保留の記録を、「事実の種類」「保留の理由コード」「予測の出どころ」の組で群に分けます。
2. **train で照合する。** 各群について、予測を独立した参照（人が確定したカウント、人のレビュー、目視の正解など）と照合し、正解率を測ります。予測と同じ根拠から作った参照は、独立した照合に数えません。
3. **群ごとに扱いを決める。**

| 扱い | 条件 | 意味 |
|---|---|---|
| 採用（`relax`） | 照合が10件以上で、正解率が90%以上 | 予測を確定と同じように使ってよい |
| 推定（`estimate`） | 照合が10件以上で正解率が70%以上90%未満、または照合が10件未満 | 推定と明示すれば使える |
| 棄却（`reject`） | 照合が10件以上で、正解率が70%未満 | 予測を使わない |
| 判定なし | 独立した照合が1件もない | 保留のまま |

4. **方針を固定する。** 方針は、元になった照合結果のSHA-256、入力のハッシュ、閾値、train の件数を記録したファイルです。同じ照合結果と閾値からは、同じファイルができます。方針は入力の条件ごとに別々に作ります。
5. **test は1回だけ採点する。** 方針を固定した後、test を1回だけ採点します。データベースに予約を書き込み、同じ入力の条件での2回目の採点を拒否します。

読む側は、次の3通りから選びます。

| 読み出し | 含まれる記録 | 主な用途 |
|---|---|---|
| 厳格（`strict`） | 確定だけ | 統計の値、正解率の高さが必要な用途 |
| 教師（`teacher`） | 確定と、「採用」の群の予測 | VLMの学習データ |
| 実用（`practical`） | 教師に加えて、「推定」の群の予測と、照合が1件もない群の予測 | 選手に見せる参考の値 |

「棄却」の群の予測、train に現れなかった群の予測、予測のない保留は、どの読み出しにも入りません。読み出した記録は、元の状態（確定か保留か）と、採用の根拠（確定、方針による採用、推定、未検証の推定）を持ち続けます。下流の事実は、上流が採用されても自動では採用されません。下流自身の予測と、下流の群の扱いが必要です。

この3通りは、事実台帳の記録の読み出し方です。統計の [最善推定](Analysis-Best-Estimate) は、これとは別の仕組みです。実測の正解率ではなく、保留の理由ごとに決めた規則で値を埋めます。

## 統計での扱い

統計の既定の読み方は厳格で、確定した事実だけを値に入れます。そのうえで、値の確かさを4種類に分けて保存します。

| 種類 | 使う場面 |
|---|---|
| `exact` | 確定した根拠だけから出した値 |
| `reference` | 推定を含む参考値 |
| `bounds` | 区間。結果によって観測できるかどうかが変わる単位があるとき |
| `unavailable` | 値も区間も出せない |

区間は、次の考え方で作ります。たとえば「相手が返球した」ことから「サーブは入っていた」と分かる場合、その根拠は、入ったサーブにしか現れません。これを分母に入れると、率が高い方へ偏ります。こうした単位（m件）は分母から外し、「全部が成功だった場合」と「全部が失敗だった場合」の間を区間として示します。独立した分子を n、分母を d とすると、区間は n/(d+m) から (n+m)/(d+m) です。

自動の条件では、規則が推定した勝者・終了原因・サーブの結果は、すべて「結果によって観測が変わる根拠」として扱います。そのため、自動の条件の率の多くは、値ではなく区間になります。

保留の方針を統計に渡すと、方針が認めた保留の予測も入れた「実用の推定」を、厳格な値と並べてセルに保存します。厳格な値は変わりません。

厳格では、保留を1つでも含むセルが多く残ります。そこで、保留を規則で埋めて数字を出す [最善推定](Analysis-Best-Estimate) を、別の世代の統計として作れます。確定の条件と台帳の保留は、最善推定を作っても変わりません。

統計のセルが持つ保留理由は、`contact_not_certain`（確かでない打球）や `shot_role_unknown`（打球の役割が決まらない）のように、統計の数え方に合わせた別の語彙を含みます。このページ末尾の一覧は、事実台帳の理由コードです。

## 明治の試合での実測

明治の1試合（69クリップ：train 47、val 11、test 11）での結果です。2026-12-08 に、試合フォルダへの移行前の同じ試合のデータで計測しました。方針は train から作り、閾値は「採用90%以上、棄却70%未満、最小10件」です。

2026-12-20 に人のレビューが32ポイント分加わり、厳格で採用する終了原因が26件から58件に増えたため（[記録](https://github.com/Motoki0705/tennis-lab/issues/4505#issuecomment-7889457414)）、現在の入力で数え直すと、レビュー済み系列の値はこの節の表と一致しない可能性があります。

### 確定と保留の件数と正しさ

「照合できた」は、独立した参照がある記録の数です。

| 入力の条件 | 分割 | 確定 | 照合できた確定 | 誤り | 保留 | 照合できた保留の予測 | 正解 |
|---|---|---:|---:|---:|---:|---:|---:|
| レビュー済み系列 | train | 4,850 | 737 | 3 | 823 | 46 | 40 |
| レビュー済み系列 | val | 1,270 | 246 | 0 | 199 | 17 | 13 |
| レビュー済み系列 | test | 1,140 | 236 | 0 | 224 | 13 | 10 |
| 自動 | train | 2,575 | 709 | 5 | 2,008 | 375 | 366 |
| 自動 | val | 686 | 223 | 1 | 558 | 96 | 95 |
| 自動 | test | 578 | 217 | 0 | 449 | 89 | 86 |

確定の誤り（train と val の計9件）の内訳は、レビュー済み系列が選手ID 2件とイン・アウト1件、自動が選手ID 2件、サーブの結果3件、サーブの番号1件です。test では0件でした。

### 読み出しごとの採用数と誤り（test）

| 入力の条件 | 読み出し | 採用 | 照合できた件数 | 誤り |
|---|---|---:|---:|---:|
| レビュー済み系列 | 厳格 | 1,140 | 236 | 0 |
| レビュー済み系列 | 教師 | 1,145 | 241 | 2 |
| レビュー済み系列 | 実用 | 1,234 | 249 | 3 |
| 自動 | 厳格 | 578 | 217 | 0 |
| 自動 | 教師 | 687 | 298 | 2 |
| 自動 | 実用 | 708 | 306 | 3 |

教師の読み出しの誤り2件は、どちらの条件でも、1つのポイントの得点前と得点後のスコアです（ポイントは条件ごとに別です）。前のポイントの不確かさが伝わった保留（`score_uncertainty_propagated`）を、方針が採用した中から出ました。スコアは、1ポイントの誤りが複数の記録に及びます。

### 方針が「採用」にした群

数字は「正解数／照合数」です。

| 入力の条件 | 事実の種類と保留の理由 | train | val | test |
|---|---|---:|---:|---:|
| レビュー済み系列 | 得点後のスコア／`multiple_candidates` | 12/12 | 2/2 | 2/3 |
| レビュー済み系列 | 得点前のスコア／`multiple_candidates` | 12/13 | 3/3 | 1/2 |
| 自動 | 接触の種類／`contact_probable` | 303/307 | 84/85 | 69/69 |
| 自動 | 得点後のスコア／`score_after_unresolved` | 20/21 | 4/4 | 5/6 |
| 自動 | 得点前のスコア／`score_before_unresolved` | 26/27 | 3/3 | 5/6 |

自動の「接触の種類」は、規則が検出した接触の確かさが `probable` のため保留になりますが、予測はほぼ当たります。スコアの群は、test での正解率が train より低く出ました。ただし test の照合件数は最小の10件に届かず、この差から方針の良し悪しは結論できません。test の結果で方針を変えると、test は検証データでなくなります。見直す場合は、別の試合のデータで検証します。

### 事実の種類ごとの確定と保留（全69クリップ）

| 事実の種類 | レビュー済み系列：確定 | 保留 | 自動：確定 | 保留 |
|---|---:|---:|---:|---:|
| 接触の種類 | 592 | 24 | 86 | 701 |
| 接触の細かい分類 | 592 | 24 | 0 | 787 |
| 接触のコートの側 | 330 | 286 | 0 | 787 |
| 打者 | 326 | 4 | 365 | 59 |
| 選手ID | 276 | 0 | 276 | 0 |
| ペア | 160 | 93 | 160 | 93 |
| 得点チーム | 142 | 383 | 160 | 93 |
| 最初のバウンド | 224 | 16 | 250 | 17 |
| イン・アウト | 206 | 34 | 215 | 52 |
| 着弾のレーン | 221 | 19 | 220 | 47 |
| 着弾の深さ | 208 | 32 | 207 | 60 |
| 着弾のコース | 210 | 30 | 208 | 59 |
| 打点の立ち位置 | 282 | 48 | 332 | 85 |
| 打点の高さ | 318 | 0 | 360 | 0 |
| 打球の速さ | 318 | 0 | 360 | 0 |
| サーブが何本目か | 167 | 21 | 82 | 2 |
| サーブの結果 | 150 | 38 | 69 | 15 |
| ポイントの勝者 | 128 | 10 | 36 | 33 |
| 終了原因 | 111 | 27 | 35 | 34 |
| 得点前のスコア | 119 | 19 | 24 | 45 |
| 得点後のスコア | 118 | 20 | 24 | 45 |

レビュー済み系列のポイントの勝者とサーバーは、同じポイントについて、系列推定による記録と、人の記録に結び付けた記録を別々に持つため、ポイントの数（69）より多くなります。2つの条件は接触の出どころが違うので（注釈と規則）、接触の総数も一致しません。

### 件数の多い保留理由（全69クリップ）

| レビュー済み系列 | 件数 | 自動 | 件数 |
|---|---:|---|---:|
| `no_confirmed_scoring_anchor`（A/Bの基準点がない） | 290 | `contact_probable`（接触の確かさが足りない） | 1,402 |
| `contact_court_side_unresolved`（接触の側が決まらない） | 286 | `contact_court_side_unresolved`（接触の側が決まらない） | 787 |
| `court_pair_unresolved`（ペアが決まらない） | 93 | `court_pair_unresolved`（ペアが決まらない） | 93 |
| `court_roster_incomplete`（コート上の顔ぶれが足りない） | 70 | `contact_subtype_missing`（細かい分類がない） | 86 |
| `outcome_dependent_confirmation`（結果に依存する根拠しかない） | 62 | `landing_bin_unresolved`（着弾の区分が決まらない） | 78 |
| `multiple_candidates`（候補が複数残る） | 57 | `court_roster_incomplete`（コート上の顔ぶれが足りない） | 70 |
| `contact_probable`（接触の確かさが足りない） | 46 | `tracking_gap`（ボールの追跡の欠測） | 66 |
| `tracking_gap`（ボールの追跡の欠測） | 40 | `trajectory_residual_too_large`（当てはめの残差が大きい） | 53 |

保留理由は、レビュー済み系列で43種類、自動で37種類が現れました。

## 理由コードの一覧

事実台帳の保留と対象外の理由コードのうち、READMEの表に載っている215個の一覧です。番号は [主題別の基準](#主題別の基準) の行に対応します。

<details>
<summary>A. 接触の確かさ</summary>

| 番号 | 理由コード |
|---|---|
| A1 | `contact_probable`、`contact_uncertain`、`contact_status_missing`、`contact_not_statistically_eligible` |
| A2 | `contact_kind_missing`、`contact_subtype_missing` |
| A3 | `contact_court_side_unresolved`、`contact_side_unknown`、`hitter_side_unknown`、`court_side_undecided` |

</details>

<details>
<summary>B. 打者</summary>

| 番号 | 理由コード |
|---|---|
| B1 | `ball_3d_invalid`、`no_valid_player`、`sparse_ball_observations` |
| B2 | `too_far`、`root_only_low_confidence` |
| B3 | `competing_players`、`same_side_competing_players` |
| B4 | `high_time_uncertainty`、`net_area_ambiguous`、`side_mismatch`、`player_side_unavailable`、`same_side_competitor_wrists_missing`、`hitter_unresolved` |

</details>

<details>
<summary>C. 選手ID・ペア・得点チーム</summary>

| 番号 | 理由コード |
|---|---|
| C1 | `mixed_track_gap`、`identity_unresolved` |
| C2 | `court_roster_incomplete`、`court_roster_not_stable`、`global_identity_unresolved`、`duplicate_global_identity`、`pair_unresolved` |
| C3 | `court_pair_unresolved`、`scoring_team_unresolved`、`court_side_team_conflict` |
| C4 | `no_confirmed_scoring_anchor`、`conflicting_scoring_anchors`、`conflicting_match_rosters` |
| C5 | `no_common_appearance`、`below_min_score`、`one_to_one_conflict`、`below_min_margin`、`no_anchored_cluster` |
| C6 | `duplicate_gt_id_in_clip`、`unverified_observed_frames`、`no_selected_observations` |

</details>

<details>
<summary>D. 軌道と飛行</summary>

| 番号 | 理由コード |
|---|---|
| D1 | `tracking_gap`、`unknown_event`、`ambiguous_event_order` |
| D2 | `point_truncated`、`landing_unavailable`、`no_landing`、`first_bounce_unobserved` |
| D3 | `trajectory_coverage_gap`、`trajectory_missing_3d`、`trajectory_insufficient_samples` |
| D4 | `trajectory_residual_too_large`、`trajectory_flights_disagree` |
| D5 | `trajectory_direct_observation_gap` |
| D6 | `trajectory_time_unresolved`、`trajectory_ground_contact_unresolved` |
| D7 | `flight_gap_contact_possible`、`flight_gap_missing_measured_anchors`、`flight_gap_boundary_uncertain` |
| D8 | `net_crossing_estimated`、`measurement_estimated` |

</details>

<details>
<summary>E. 着弾・ライン・区分</summary>

| 番号 | 理由コード |
|---|---|
| E1 | `landing_estimated`、`landing_uncertain`、`landing_unresolved`、`landing_bin_unresolved` |
| E2 | `line_boundary_spanned`、`opponent_half_ambiguous`、`contact_x_side_unresolved`、`landing_x_side_unresolved`、`service_box_side_unknown` |
| E3 | `boundary_spanned` |
| E4 | `contact_zone_boundary_spanned`、`contact_zone_window_incomplete`、`contact_zone_not_generated` |
| E5 | `near_line`、`uncertain_landing`、`out_direction_uncertain` |

</details>

<details>
<summary>F. 選手の位置</summary>

| 番号 | 理由コード |
|---|---|
| F1 | `player_not_observed`、`body_position_invalid`、`identity_map_unresolved`、`player_identity_unresolved`、`duplicate_player_identity`、`pair_assignment_unresolved`、`pair_side_unresolved`、`conflicting_pair_sides`、`court_end_unresolved`、`player_zone_unobserved` |
| F2 | `event_timing_uncertainty_missing`、`timing_window_outside_clip`、`timing_window_position_missing`、`timing_window_crosses_zone`、`timing_window_crosses_identity_or_pair` |
| F3 | `four_player_slots_unavailable`、`conflicting_team_ends` |

</details>

<details>
<summary>G. ポイントの終わり方</summary>

| 番号 | 理由コード |
|---|---|
| G1 | `no_live_contact`、`no_decisive_contact`、`uncertain_contact`、`unknown_contact`、`second_bounce_side_unresolved`、`net_stop_unobserved` |
| G2 | `same_side_or_unresolved_consecutive_contacts`、`intercepted_before_bounce`、`self_court_bounce` |
| G3 | `service_fault_followed_by_return`、`terminal_landing_followed_by_contact`、`net_fault_followed_by_contact`、`legal_serve_followed_by_serve`、`multiple_points_or_server_conflict` |

</details>

<details>
<summary>H. サーブ</summary>

| 番号 | 理由コード |
|---|---|
| H1 | `serve_restart_tracking_gap`、`serve_restart_unknown_contact`、`serve_restart_unresolved` |
| H2 | `point_start_unresolved`、`serve_not_observed`、`serve_contact_uncertain`、`serve_attempt_number_unknown`、`rule_serve_within_clip_lead_in`、`service_lead_in_unobserved` |
| H3 | `first_fault_without_second_serve`、`service_let_without_replay`、`serve_volley_net_contact_unresolved` |
| H4 | `serve_result_unknown`、`serve_result_unobserved`、`service_contacts_uncorroborated`、`replay_call_unobserved`、`replay_service_line_unconfirmed` |
| H5 | `prior_serve_result_unresolved`、`prior_serve_number_unresolved`、`conflicting_prior_serve_evidence`、`overlapping_serve_evidence_conflict`、`ambiguous_serve_time_match` |
| H6 | `serve_number_unknown`、`serve_number_unresolved`、`result_unresolved`、`geometry_first_serve_conflicts_with_confirmed_second` |
| H7 | `gt_serve_number_unresolved`、`gt_serve_result_unobserved`、`terminal_gt_visual_serve_result_unknown` |
| H8 | `terminal_gt_serve_observations_missing`、`terminal_gt_serve_evidence_unresolved`、`terminal_gt_serve_contact_missing`、`terminal_gt_serve_evidence_conflict`、`reviewed_serve_result_unknown` |
| H9 | `serve_not_certain`、`outcome_not_annotated`、`outcome_gap_or_uncertain`、`legal_serve_not_established` |
| H10 | `serve_after_live_play`、`contradictory_serve_sequence`、`serve_conflicts_with_confirmed_point`、`serve_restart_interrupted` |
| H11 | `rejected_service_observation`、`contact_time_order_unresolved` |

</details>

<details>
<summary>I. ポイントの対応・スコア・系列</summary>

| 番号 | 理由コード |
|---|---|
| I1 | `point_correspondence_unresolved`、`point_opening_unobserved`、`point_or_value_unobserved`、`multiple_candidates`、`one_point_per_clip_infeasible` |
| I2 | `score_before_unresolved`、`score_after_unresolved`、`score_uncertainty_propagated`、`score_chain_interrupted`、`initial_or_transition_unconfirmed` |
| I3 | `initial_service_order_unknown`、`initial_court_side_unavailable`、`score_server_conflict`、`score_court_end_conflict`、`point_after_match_end`、`score_candidate_limit_exceeded`、`excluded_split_gap`、`overlapping_clip_point_identity_unresolved` |
| I4 | `server_team_unresolved`、`server_pair_unresolved`、`server_player_unresolved`、`winner_team_unresolved`、`winner_pair_unresolved`、`terminal_cause_unresolved` |
| I5 | `local_outcome_unobserved` |
| I6 | `no_point_segment_detected`、`point_inference_requires_rule_stream`、`point_missing` |
| I7 | `outcome_dependent_confirmation` |
| I8 | `service_and_terminal_conflict`、`unobserved_point_in_gap` |

</details>

<details>
<summary>J. 人のレビューとの照合</summary>

| 番号 | 理由コード |
|---|---|
| J1 | `human_review_conflict`、`outcome_gt_winner_conflict`、`gt_terminal_cause_undetermined`、`terminal_cause_other`、`terminal_cause_unknown` |
| J2 | `sequence_point_unresolved`、`sequence_opening_end_unresolved`、`sequence_opening_contact_mismatch`、`confirmed_score_unavailable`、`outcome_gt_score_mismatch`、`sequence_score_conflict` |
| J3 | `confirmed_winner_unavailable`、`outcome_gt_winner_end_unavailable` |
| J4 | `outcome_gt_terminal_winner_conflict`、`outcome_gt_winner_end_conflict`、`sequence_terminal_cause_conflict` |
| J5 | `sequence_point_missing`、`sequence_point_ambiguous` |

</details>

<details>
<summary>K. 根拠の欠落</summary>

| 番号 | 理由コード |
|---|---|
| K1 | `trajectory_timing_comparison_unavailable` |
| K2 | `source_evidence_unavailable`、`unsupported_hold_source` |

</details>

<details>
<summary>対象外の理由</summary>

観測が、その事実を問う範囲の外にあるときの理由です。保留ではなく、対象外として記録します。

| 理由コード | 意味 |
|---|---|
| `unadopted_annotation` | 注釈として採用されなかった接触 |
| `outside_point`、`not_a_point`、`bounce_outside_point` | ポイントの外の接触・バウンド、またはポイントではないクリップ |
| `landing_not_applicable`、`net_stopped` | 着弾を問えない打球（ネットで止まった、など） |
| `let_after_bounce`、`service_let` | サービスレットと、その後のバウンド |

</details>

## 対応するコード

| 内容 | 正本 |
|---|---|
| 確定の条件、保留の理由と基準の表 | [`analytics` README（Fact ledger、Hold reasons）](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/analytics/README.md#hold-reasons-and-upstream-causes) |
| 保留の方針と読み出し | [`analytics` README（Freeze a hold policy）](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/analytics/README.md#freeze-a-hold-policy-and-read-facts)、[`facts/policy.py`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/analytics/facts/policy.py) |
| スコアの連鎖の扱い | [`analytics` README（Restore scores in Auto）](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/analytics/README.md#restore-scores-in-auto) |
| 統計の値の種類と区間 | [`analytics` README（Regenerate statistics）](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/analytics/README.md#regenerate-statistics-and-inspect-a-cell)、[`statistics_confirmation.py`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/analytics/statistics_confirmation.py) |
| 最善推定の規則 | [`analytics` README（Best estimates）](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/analytics/README.md#best-estimates-and-hold-counts) |
| 打者の閾値 | [`hitter.py`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/analytics/hitter.py) |
| 実測の出典 | [test の1回限りの採点](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-i3714-meiji-v6-test-scoring/README.md)、[保留の由来の照合](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-i3773-meiji-v6-fact-hold-origins/README.md)、[保留の採否](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/runs/run-i3737-meiji-v6-fact-hold-policy/README.md) |

このページは、本体リポジトリのコミット `f63feed63`（2026-12-23）の内容に基づきます。「明治の試合での実測」の値は 2026-12-08 の計測です。
