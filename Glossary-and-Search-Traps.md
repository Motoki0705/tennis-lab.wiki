# 横断用語集・表記揺れ索引・検索の落とし穴ガイド

## 1. 初見者が必ず踏む「検索・解釈の落とし穴」トップ 15

### A. 実験記録・モデル選定の落とし穴（#1〜#9）

1. **現行ボール既定（`i935 e9`）の採用根拠は、廃止トピック `ball_refiner/` にある**
   - [`deployments.yaml`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/registry/deployments.yaml) が指す `i935-mixed-ft-s42-epoch09.ckpt` の根拠ノード（`000013`–`000015`, `000025`–`000028`）は `knowledge/nodes/ball_detection/` ではなく、2026-10-06 に廃止された **`knowledge/nodes/ball_refiner/`** に格納されています。`ball_detection/` だけ読むと `#934` ep0 見送りから突然 `#986` 720p 研究へ飛んで見えます。
2. **現行コート既定（`b863df1f01f0.ckpt`）の学習 run ノードは `knowledge/nodes/court_detection/` に存在しない**
   - 採用根拠は Meiji 3-camera 校正通過（`court_detection/000032`, `tennis_scene/000016`–`000017`, `000030`）であり、学習自体のノードは未登録です。来歴断片は `paper/court_robustness/evidence/`（旧予想ハッシュとの不一致注記あり）および `deployments.yaml` に記載されています。
3. **`status: done` は「実験目標の達成・採用」を意味しない**
   - `knowledge/nodes/` の `status: done` は「実験と検証記録が完了した」という意味です。仮説棄却や負の知見（例: `#2190` 単フレーム RGB 精密化 `court_detection/000070`–`000074`、`#1728` NHT 深度合成不可証明 `synthetic_data_generation/000030`）も `status: done` で記録されます。必ず本文・`tags`・`knowledge/summary.md` で採否を確認してください。
4. **ボール実験の 6 系統の評価プロトコルを横並び比較してはならない**
   - `#618` TrackNet Test F1、`#935` candidate `recall@8`、`#1049` clean/stress mean px、`#1514`–`#1899` 全フレーム 85,473 observed px、`clip_000` 3D LOVO 再投影 px、BLCS 合成 3D RMSE (m) は**分母・解像度・ラベル定義が全く別物**です。たとえば `#1049`（`13.49 px`）と `#1514`（`28.20 px`）の数値は直接比較できません。
5. **単一指標（offline F1・coverage）の最高値＝採用ではない**
   - `#618` の `scratch`（Test F1 `0.7692` > `ft-e13` `0.7218`）は実動画で `179.9 px` テレポートを起こし不採用、`tennis_scene/000035` Dense heatmap は coverage を `56.43% → 99.73%` に上げましたが新規 633 点が p90 `313.39 px` で崩壊しました。LOVO 比較では共通集合（`paired_error_summary`）を必ず併読してください。
6. **`#1514` 以降のボール長系列モデルはすべて同一 validation のみで、独立 test（`#1476`）未評価**
   - `#1476` 独立 test（225 clips）は Drive 転送失敗（同名 `shards` フォルダ 3 分裂、`distribution.json` 欠落）・PR `#1489` クローズ・ローカル元 snapshot 欠損により未実施のままです。さらに validation の不在ラベル `31,885` 件のうち 99.5% 超は `chat_annotation` 由来で、**Meiji クリップには不在ラベルが 0 件**（FPR = `null`）という供給源バイアスがあります。
7. **`pipeline.yaml`（単発）と `run_video_batch`（本番一括）で `court_side.evidence` が異なる**
   - 単発 [`pipeline.yaml`](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/configs/pipeline.yaml) は `court_side.evidence: ball`・ボール有効が既定ですが、`meiji_4cam` 向け動画一括本番構成（`#1752`, `tennis_scene/000072`）では `court_side.evidence: player`・`ball_detection.enabled: false`・`ball_reconstruction.enabled: false` を明示指定します。
8. **`SceneResult v1`（旧 PLCS/BLCS 時代）と現行 `SceneResult v2` の名称混同**
   - `tennis_scene/000001`–`000013` 等の初期ノートに登場する `gvhmr_aligned_*` や PLCS/BLCS 統合経路は廃止済みです。現行 `SceneResult v2` は 6 種の bool mask＋3 種の棄却コードを必須とし、`gvhmr_aligned_*` を使用しません。また `ball_refiner_3d`・`PLCS`・`BLCS`・`SLCS` は標準パイプラインに未統合です。
9. **Knowledge Graph のタグ表記揺れと未付与ノード**
   - 過去ノードには `court_detection` / `court-detection` / `court`、`negative-result` / `negative`、`seed42` / `seed-42` のような表記揺れやタグ未付与ノードが混在しています。単一タグ検索だけで網羅したと思い込まず、後述の `kg_query.py` で `--task` 単位やキーワード併用で検索してください。

### B. AI 運用・`parent-session`・ホスト運用の落とし穴（#10〜#15）

10. **`parent register`（担当登録）だけでは作業開始できない**
    - `register` は排他ロックと表示同期のみです。実装・委任へ進むには、人間の確定発言に基づく `agree --spec`（`human_agreement`）または `dispatcher` による `autonomous_decision` が別に必須です。
11. **掲示板（`parent-board`）の `human` 投稿や `ops-report` のチェックは「要件合意」にならない**
    - Web UI（`http://localhost:8790`）での人間の返信・リアクションは連絡手段であり、正式な要件合意・レビュー承認の代替には使えません。同様に `ops-report` の提案チェックは「方向性採用」であり、自律根拠や人間合意とは別物です。
12. **`task_success: null` と上限回数（3 回）の契約**
    - 共通ランナー `agent_exec.sh` は AI ターンの終了だけを返し、`task_success` は常に `null` です（合否は親が差分・テスト・`final_file` を照合して判定）。また手動委任の `worker_monitor` 自動再開も、正式レビュー進行の自動 CI/gate 修正も、上限は **3 回** です。
13. **限定 merge 例外は厳密に 4 系統のみ**
    - 通常レビューやフル CI を省ける限定例外は、`worker_logs`（3 ファイル追記 PR）・`decision_logs`（`event-*.json`＋再生成一致 `README.md`）・`shared_memory`（4 層＋`SUMMARY.md`）・`ops-report` 専用 memory の 4 系統に限られます。保存実装や運用規則を変えるコード PR には通常のレビューと `Python` CI が必須です。
14. **`ops-code.blocked` の手動削除厳禁と `checkout_job.py` 必須契約**
    - `git-sync` 中断時に残る `ops-code.blocked` を手動削除してはいけません（main checkout を修復してから `git-sync` を再実行して解除）。運用スクリプトを `checkout_job.py`（共通ロック）なしで直接起動すると exit 75 で拒否されます。
15. **`worktree-cleanup` は 336 時間（14 日）経過した worktree を dirty でも強制削除する**
    - 期限掃除（`worktree-cleanup`、日次 04:30）と、worktree の無い merge 済み branch ref だけを自動削除する `cleanup` は別物です。また `d_capacity`（20 GiB 未満で新規起動を exit 75 拒否する門番）と、E: 退避を担う `storage_tier` も別役割です。

---

<a name="2-技術領域の用語バージョン差異-対比表"></a>

## 2. 技術領域の用語とバージョン差異

### コートとカメラ

- **Court の `clip` と `video_shared`**
  - 既定の `clip` は単一クリップの frame 0 だけを `legacy` の採否条件で処理します。
  - 明示選択の `video_shared` はバッチと4カメラ構成で推奨されます。全クリップの凍結候補から多フレームの白線残差を最小にする共通 H を構築し、4-DoF の相似変換で線 offset の drift を検査します。 [Court 幾何・動画共有](Court-Geometry-Postprocessing-and-Video-Shared)
- **単フレームコート後処理 4 系統**
  - 現行の `clip` 既定は `legacy` で、3,545 画像が完全一致しました。
  - `candidate_subsets`、`quality`、`semantic_consensus_v2` は明示 opt-in の部品として残っています。`adaptive` と `paired_edges_v1` は `#2190` Revision 4 で削除済みです。 [Court 幾何・動画共有](Court-Geometry-Postprocessing-and-Video-Shared)
- **Court Dataset `v1` / `v2` / `v3`**
  - コート前後反転時、`v1` と `v2` は主に Y 軸反転で左右を正規化します。`v3`（`CAMERA_VIEW_HALF_TURN_INDEX`）は厳密な 2D 半回転 `Rz(π)` でカメラ基準の正規化を行います。 [3DGS アライメント・生成](Synthetic-3DGS-Alignment-and-Generation)

<details>
<summary>3 種類の「ドリフト」</summary>

- **SfM 地面高さドリフト。** 3DGS シーン自体の 1–3 cm 級の誤差です（`syn:000022`–`000023`）。
- **アライメント大域再 fit ドリフト。** subset の再 fit で `9.08 m / 89.94°` まで発散した例です（`syn:000001`）。 [3DGS](Synthetic-3DGS-Alignment-and-Generation)
- **動画内線 offset drift。** 固定カメラ動画の途中にカメラが移動したかを線 offset で調べます（`#2191`）。 [Court 幾何](Court-Geometry-Postprocessing-and-Video-Shared)

</details>

### 描画・再構成とモデル

- **NHT `expected_depth` と不透明 z-buffer。** NHT の深度は視線透過重み付き期待深度です。通常の不透明 z-buffer と同じ扱いでは半透明ネットと人物前景の前後を判定できず、再学習なしの近似 `nht_prefix_alpha_closed_srgb_v1` を採用しました（`#1728`）。 [NHT 描画・前景合成](NHT-Rendering-and-Foreground-Compositing)
- **`ball_points` の補間点と実観測。** CPU `ball_points` v4 の 2 次 LOESS は診断用に欠損区間を補間し、補間点を `observed=False` とします。三角測量には実観測を 2 view 以上渡します。 [Ball 3D 平滑化・評価](Ball-3D-Smoothing-and-Scene-Evaluation)
- **`court_side.evidence` の `ball` と `player`**
  - 単発既定の `ball` は、ボールの 2D 軌道から多視点幾何で `2^(V-1)` 通りの半回転仮説を検定します。
  - `player` は `#2269` のバッチ本番で使い、選手の足元の `z=0` 投影を Hungarian 照合（`3.0 m`）して検定します。 [コート向き・人物対応](Component-CourtSide-Association-Alignment)
- **`PLCS` / `BLCS` / `SLCS` の現行系統と廃止系統。** 3 モデルは標準 `tennis_scene` の外で動く研究用モデルです。`PLCS` と `BLCS` は単一対象（`single_object` / `physical_v1`）を維持し、`multi_object`・追跡・残差補正・`camera_view_v2` 専用データを廃止しました。 [研究用3Dモデル](Research-Models-PLCS-BLCS-SLCS)

---

<a name="3-ai-運用parent-sessionmemory-の用語対比表"></a>

## 3. AI 運用・`parent-session`・Memory の用語

### 担当・起票・着手

- **担当登録（`register`）と要件合意（`agree`）**
  - よくある誤解は「担当登録すればすぐ実装できる」です。`register` の役割は排他ロックと表示同期です。実行には `agree --spec`（`human_agreement`）または `autonomous_decision` が必須です。 [`parent-session` ライフサイクル](Parent-Session-Lifecycle)
- **自律根拠（`autonomous_decision`）と採用チェック**
  - `ops-report` のチェックを全権委任として読むと誤ります。チェックは方向性の採用を示し、triage が Issue を起票します。`dispatcher.judgement` は全条件を検証して `autonomous_decision` を記録します。人間合意への読み替えは禁止です。 [親子Issue・着手判定](Issues-Adoption-and-Dispatcher)
- **証拠用 Issue（`parent-evidence`）**
  - 作業対象 Issue の一種と誤解されることがあります。`parent-evidence` ラベルは機械記録専用で、作業候補・親子階層・Project 同期から完全に除外されます。 [親子Issue・着手判定](Issues-Adoption-and-Dispatcher)
- **`supplement:pending / done / failed / skipped`**
  - 起票直後にすぐ作業できると誤解されることがあります。有効化時刻以降の `issue:parent` は、Gemini 補足（`issue-supplement.yml`）が `pending` の間は停止します。`done` または `failed` で進行でき、待機を省略するときは人間が `supplement:skipped` を付けます。 [親子Issue・着手判定](Issues-Adoption-and-Dispatcher)

### 実行・通知・レビュー

- **Sol / Astra / dsh と `#1863` の経緯**
  - 「レビューは常に Astra、dsh も同じランナー」は誤解です。`#1863`（2026-11-11）は `select` を棄却し、`fixed`（当時 Astra）を維持しました。その後の `agents.conf` 更新で、実装子・正式レビューとも **Sol（`gpt-6.2-sol`）に固定**しました。旧 Astra の救済に `--handoff-from-astra` があり、`dsh` はユーザー明示時のみ別 wrapper で実行します。 [AI運用 全体像](AI-Ops-Overview) · [正式レビュー](Review-and-Merge-Gate)
- **呼び鈴の `notified`、`read`、`answered`、`ack`**
  - `notified` は呼び鈴経路での受理です。相手の既読は `read`、回答は `reply` による `answered`、承諾・完了は `ack` で確認します。`agy` 宛ての `awaiting_hook` は次の入力時の提示待ちです。 [掲示板・可視化・監査ログ](Communication-Visibility-and-Audit-Logs)
- **`AGENT_AUTO_MERGE=1` と軽い gate**
  - `approve` が無条件の自動マージを意味すると誤ります。マージには `AGENT_AUTO_MERGE=1` の明示、現 HEAD の `Python` CI 成功、PR 形状正常、`needs-human` 不在、停止不在、先行依存の全充足が必要です。 [正式レビュー・Merge Gate](Review-and-Merge-Gate)
- **親の停止（`stop`）、ワーカー停止（`stop-worker`）、取消**
  - `stop` は親 Issue 全体を保留します。複数担当のうち特定の1ワーカーを止めるときは `stop-worker --worker <name>` を使います。取り消した子 Issue は `closed/not_planned` と `record-cancellation` で成功完了と区別します。 [ワーカー委任・待機](Worker-Delegation-and-Waits)

### Memory

- **共有 memory 4 層と `ops-report` 専用 memory**
  - 保存先だけで同じ運用とみなすと誤ります。共有4層（`workflow`、`decision`、`environment`、`gotcha`）は全エージェントと AutoDream が管理します。`ops-report` 専用領域は3日周期の全体調査だけが読み、共有層との相互参照は禁止です。 [共有 Memory の仕組み](Shared-Memory-and-AutoDream)

---

## 4. `knowledge/` を直接検索するためのコマンド早見表

Wiki に載っていない個別の実験 run や最新ノードを探す場合は、本体リポジトリの [`kg_query.py`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/skills/knowledge-control/scripts/kg_query.py) を使います。

```mermaid
flowchart TD
    Search{"調べたい内容"}
    Search -->|"配備済み重み"| Deployed["配備登録簿"]
    Search -->|"実験条件・指標"| Query["タスク別の検索"]
    Deployed --> Evidence["採用根拠ノード"]
    Query --> Runs["run / group ノード"]
```

`--task` で指定できるトピックの例は `court_detection`、`ball_detection`、`tennis_scene` です。

```bash
PY=.venv/bin/python
SKILLS=.agents/skills
KG="$SKILLS/knowledge-control"
QUERY="$KG/scripts/kg_query.py"

# トピック別のノード一覧
"$PY" "$QUERY" find \
  --task court_detection

# 配備済み checkpoint と根拠ノード
"$PY" "$QUERY" deployments

# 特定メトリクスでノードを比較
"$PY" "$QUERY" metrics \
  --task ball_detection \
  --key val_mean_px

# ノード詳細を表示
"$PY" "$QUERY" show 'NODE_ID'
```

最後の例の `NODE_ID` には、`find` で見つけた実際のノード ID を指定します。

### 推奨検索ファセット（表記揺れ対策の補助キーワード）

- **コート領域**: `ssl`, `backbone-ablation`, `3dgs-alignment`, `sfm_bounded`, `canonical v3`, `hybrid-homography`, `legacy`, `video_shared`, `video_drift`, `nht`
- **ボール領域**: `conv_next_unet`, `i935`, `ball_refiner`, `ball_refiner_3d`, `LOESS`, `LOVO`, `x3d_csn_dpt`, `query-T64`, `mHC`, `MSDA`, `#1476`
- **AI 運用領域**: `parent-session`, `human_agreement`, `autonomous_decision`, `PARENT_RESULT`, `progression`, `parent-board`, `worker_logs`, `decision_logs`, `shared_memory`, `AutoDream`

## 出典・関連ページ

- [`knowledge/summary.md`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/summary.md)
- [`knowledge/registry/deployments.yaml`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/registry/deployments.yaml)
- [`knowledge/registry/tasks.yaml`](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/registry/tasks.yaml)
- [`.agents/README.md`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/README.md)
- [`.agents/skills/parent-session/SKILL.md`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/skills/parent-session/SKILL.md)
