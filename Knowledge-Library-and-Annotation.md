# `knowledge/` 実験知識ベースと注釈運用基盤

| 項目 | 内容 |
|---|---|
| **想定読者** | 実験結果・採用重みの根拠を探す研究者、データ収集・レビュー・継続学習を運用する開発者 |
| **検索キーワード** | `knowledge/`, `summary_impact`, `kg_query.py`, `deployments.yaml`, `artifact-manifest.json`, `citation_map`, `prediction_preview`, `LocalAnnotationController` |
| **正本ファイル** | [ライブラリの保存規約](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/README.md), [実験記録スキル](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/skills/knowledge-control/SKILL.md), [統合注釈 CLI](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/annotation/README.md), [注釈運用スキル](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/skills/annotation-workflow/SKILL.md) |

> ← [Pillar VI: 研究モデル・基盤リファレンス入口へ戻る](Research-and-Infra-Overview)

---

## 現在の判断・過去の経緯・実測の読み分け

`knowledge/` は研究の実測、判断とその変化、関連研究を Git で共有するライブラリです。執筆時点では16トピック（active 15、retired 1）に run / group ノードが **725件**あります。廃止した `ball_refiner` は履歴として読み、後継は `ball_refiner_3d` です。標準 pipeline の現行ボール検出重みの根拠には、旧トピックのノードも参照されています。[トピック登録簿](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/registry/tasks.yaml)・[配備登録簿](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/registry/deployments.yaml)

| 調べたいこと | 入口 | 記録する単位 |
|---|---|---|
| 今の採用構成と根拠、残る課題 | [`summary.md`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/summary.md) | 20,000文字以内の現在の判断。変化があった節を置き換える。 |
| 2026-11-05までに記した経緯 | [`history/summary-2026-11-05.md`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/history/summary-2026-11-05.md) | 日付順の凍結アーカイブ。 |
| 個別実験の条件・数値・失敗・考察 | [`nodes/<task>/`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/README.md#ノードのfrontmatter) | 1 run = 1ノード。比較群は `group` にまとめ、前提や関連は不変 ID で結ぶ。 |

ノードの新規追加や `status` 変更では、現在の判断を書き換えたときに `summary_impact: updated` を記録します。判断を維持するときは `summary_impact: none` と本文に照合理由を残します。タスク内の6桁連番は登録順で、検索と関係参照には `run-…` / `group-…` の ID を使います。[summary の更新契約](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/README.md#summaryと履歴)

| 関連ディレクトリ | 役割と執筆時点の実測 |
|---|---|
| `registry/` | トピック・関係語彙・配備の3正本。 |
| `runs/<run-id>/` | 再現コマンド、設定、指標、小さな図、削除の記録。 |
| `Papers/` | 人間が採録した論文 **3件**。一次資料 URL・要約・採録理由と、実験からの参照先。 |
| `citation_map/` | 自動引用探索の文献文書 **167件** と探索記録 **2件**。未読の参照先や同定・役割判定の状態も保持する。 |
| `reports/` | 実 RGB SLCS などの横断集計・設計・比較判断。配下を再帰集計すると **Markdown 7本・JSON 15件**。 |
| `webui/` | 実験、summary、論文と引用関係を閲覧する UI。 |

Papers は人間の採録判断を記録します。探索で得た候補は `citation_map` に保存し、明示的な採録判断を経て Papers に登録します。UI では外部 ID が対応する登録済み論文へ移動できます。[保存構造と探索の仕様](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/README.md)

## 登録・保持・横断検索

| 登録簿 | 参照すると分かること | 検査すること |
|---|---|---|
| [`tasks.yaml`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/registry/tasks.yaml) | トピックの active / retired、対応モジュール、廃止時の後継 | パスの実在、ノード・論文のトピック登録、廃止トピックへの追加拒否。 |
| [`relations.yaml`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/registry/relations.yaml) | 8つの関係語彙 `compares`、`confirms`、`contradicts`、`supersedes`、`replicates`、`retries`、`evaluates`、`related` | 登録済みの語彙と対象 ID を使う。`related` には関係の説明を付ける。 |
| [`deployments.yaml`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/registry/deployments.yaml) | 標準 pipeline の checkpoint と採用根拠。現在の登録は7行 | 追跡する設定の `checkpoint` / `*_checkpoint` キーと登録行を1対1で結び、パスの値、根拠ノード・論文、外部重みの出典を照合する。1行には複数の根拠ノードを添えられる。 |

`runs/` の上限は、通常ファイル **256 KiB**、図（PNG・SVG・PDF）**512 KiB**、1 run 合計 **2 MiB** です。checkpoint、NPZ / NPY の予測配列、動画などは Git に入れず、再現に必要な小さな証拠を残します。承認済みの削除は `artifact-manifest.json` で元の相対パス・サイズ・内容の照合値・理由・削除前の版を追跡でき、本文から該当する記録を指します。既存の大型成果物の固定例外は正本で管理します。[保存基準と削除記録](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/README.md#run成果物の保存基準)

比較を始めるときは `find` で候補の実験を絞り、`show` で群や関係を見て、`metrics` で同じキーの値を取り出せます。使用中の重みを調べる場合は `deployments`、トピック名を調べる場合は `tasks` を使います。各コマンドに `--json` を付けると機械で読み取れます。[検索手順](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/skills/knowledge-control/SKILL.md#plan-an-experiment)

```bash
PY=.venv/bin/python
QUERY=.agents/skills/knowledge-control/scripts/kg_query.py
"$PY" "$QUERY" find --task blcs --issue 1044 --limit 5
"$PY" "$QUERY" show group-i1044-progressive-losses-u4000
"$PY" "$QUERY" metrics --task slcs --key full_ball_position_error_m --limit 5
"$PY" "$QUERY" tasks
"$PY" "$QUERY" deployments
```

`knowledge/webui/` は Next.js と React Flow で、ノードの検索・比較、グラフ、論文の逆引き、引用探索のマップとランキングを閲覧できます。評価値を比べる際は、ノード本文のデータ・split・seed・指標定義を照合します。CI `Knowledge library` は登録簿・参照・保存容量・番号・summary・再現スクリプト参照などの契約を検査し、UI も lint・ビルド・テストします。[Web UI の使い方](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/webui/README.md)・[検証と CI](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/README.md#移行検証)

## 注釈基盤の責務

統合入口 `python -m src.tasks.annotation` が、共通の `base/annotation` と ball / player の adapter を構成します。基盤は plan と予算、台帳、画像・編集サービス、実行・復旧、来歴を扱います。タスク側は予測・ラベル・教師形式の意味を持ち、ball の production では公開・追加学習にもつながります。旧 `src.tennis_scene.chat_annotation` の CLI やリモート経路は撤去済みです。通常の統合 CLI が使う共有保存先の名前は `outputs/chat_annotation/` です。[基盤と adapter の責務](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/base/annotation/README.md)・[実装済み経路](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/annotation/README.md)

```mermaid
flowchart TD
    CLI["src.tasks.annotation の統合入口"] --> Core["base/annotation の台帳・サービス・共通実行"]
    CLI --> Ball["ball_detection の注釈 adapter"]
    CLI --> Player["player_detection の注釈 adapter"]
    Ball --> Core
    Player --> Core
    Ball --> Dataset["ball/frames の snapshot 公開と学習"]
    Player --> Preview["人物予測の preview"]
    Local["scene のローカル白紙入力"] --> Ball
    Local --> Core
```

### 系統1　Web 取得キャンペーン

1. **入力と計画を固定する。** 取得・プレー窓選別・clip 準備・予測を行います。候補とモデル、コード版、入力、資源 scope、レビュー方針を plan に固定します。新規 plan の Codex worker 条件は `worker-decision` が返す `worker-decision.toml` の決定値です。[キャンペーンの起動契約](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/annotation/README.md#固定入力と起動)・[worker 条件の正本](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/skills/annotation-workflow/worker-decision.toml)
2. **保存済み予測を画像で確認する。** `prediction_preview` で固定済みの予測を可視化し、モデル候補やレビュー条件の判断に使います。Codex の本レビューは、親が検証した画像・編集要求を通じて進み、採用には worker に実画像を提示した根拠と task の検証を照合します。[予測 preview・根拠の照合](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/annotation/README.md#画像確認公開学習)
3. **全 clip の採用を確認して公開する。** 取得・準備・予測の receipt と採用済みレビューの集合を照合し、累積 snapshot を公開します。race や再開時は固定した receipt を使って版を照合します。[公開と完了の条件](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/annotation/README.md#画像確認公開学習)
4. **設定が揃えば追加学習・固定評価へ進む。** 次のキャンペーンが参照する重みは採用台帳で確定します。追加教師なし、設定不足、失敗、不採用はそれぞれの状態で記録します。公開した教師と、評価・採用まで完了した成果は receipt で追跡できます。[運用の報告と採用](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/skills/annotation-workflow/SKILL.md#公開学習報告)

> [!IMPORTANT]
> production の接続済み product は **`ball/frames`** です。人物 bbox / pose を含む production plan は CLI が拒否します。preview では人物予測を扱えます。実データで公開から追加学習・モデル採用まで通す本番受入は運用スキルに残っています。[統合 CLI の対応範囲](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/annotation/README.md)・[本番投入前の確認](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/skills/annotation-workflow/SKILL.md#本番投入前の関門)

### 系統2　ローカル動画の白紙注釈

`configure_local_videos` は scene が指定した動画を受け取り、camera ごとの画像 manifest、白紙 context、`WorkRequest` を登録します。カメラと元フレーム・PTS、版付き探索方針、公開選択を固定し、白紙 state からレビューを始めます。`LocalAnnotationController` が保存済み v3 注釈の完成を管理し、scene 側が三角測量と選択された dataset 公開を担当します。[登録と controller](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/annotation/README.md#ローカル動画の白紙入力登録)・[scene の白紙注釈経路](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/pipeline/direct_annotation/README.ja.md)

各 camera の1 attempt は **5,400秒**です。期限後に supervisor が終了を回収し、開始 revision 以降の保存済み処理フレームを検証します。増分と未処理フレームがあれば `authorize_retry` で `ready` を記録し、次の tick が同じ要求・予算 scope で保存済み head から再開します。全フレーム処理済みなら正式 store の完成 receipt を回収し、最後の応答が失われていても完成にできます。[自動継続の契約](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/annotation/README.md#白紙注釈の自動継続)

| 停止・変更 | 次の操作 |
|---|---|
| `timed_out`、有効な増分あり、未処理あり | 自動で `authorize_retry`。次の tick で通常の資源受付へ戻る。 |
| `timed_out`、増分なし | 保留の理由と worker を確認し、元 attempt を指定して明示 retry。 |
| `invalid_saved_progress` | 根拠と hold 記録を保存し、入力・revision・保存物を修復。同じ runtime の `tick` が全処理済みを照合できれば完成を回収し、未処理があれば明示復旧へ進む。 |
| `quota` | 新規受付を止め、未起動予約を取り消す。利用枠が回復してから `ResumeWorkers` と `RetryWorker` で明示再開する。 |
| `failed` | exit・event・保存物から原因を確認し、解消してから明示 retry。 |
| コード更新（Web キャンペーン） | 所有 job の停止・終了を確認し、修正版を検証・commit して `code-update` を実行する。同じ plan・scope と検証記録を結び、新しい runtime の receipt で続ける。 |

`code-update` は通常の Web キャンペーンの `Runtime` に対するコマンドです。白紙注釈の `LocalAnnotationRuntime` で使える操作は `run` / `tick` / `status` / `recover` / `resume-budget` / `report` です。[Web のコード更新手順](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/annotation/README.md#不具合修正後に同じcampaignを続ける)・[白紙 runtime の CLI 分岐](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/annotation/local_cli.py)
