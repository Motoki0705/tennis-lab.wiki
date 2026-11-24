# 現行共有 Memory 要約カタログ（テーマ別ガイド）

| 項目 | 内容 |
|---|---|
| **想定読者** | 過去の人間の判断や、開発・AI 運用・実験中の失敗事例を調べたい開発者・運用者 |
| **検索キーワード** | `shared_memory`, `applies_to`, `evidence`, `last_verified`, `AutoDream`, `ops-report`, `WSL2`, `Colab` |
| **正本ファイル** | [`.agents/memory/SUMMARY.md`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/memory/SUMMARY.md), [`memory` skill](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/skills/memory/SKILL.md), [`ops-report/SUMMARY.md`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/memory/ops-report/SUMMARY.md) |

> ← [Pillar V: 共有 Memory と AutoDream の仕組みへ戻る](Shared-Memory-and-AutoDream)

---

## このページの読み方と件数

共有 Memory は検証待ちの観察を集めています。正本の入口は `SUMMARY.md` で、各層の `index.md` から個別エントリを開けます。下の表で事例を見つけたら、`evidence` と `citations` から観察が今も成り立つか確かめ、運用上の仕様や手順は現行コードと README で確認します。[共有 Memory の正本](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/memory/SUMMARY.md)

| 層と索引 | 実測件数 | `applies_to` |
|---|---:|---|
| [`workflow`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/memory/workflow/index.md) | 1 | `all` 1 |
| [`decision`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/memory/decision/index.md) | 7 | `all` 7 |
| [`environment`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/memory/environment/index.md) | 4 | `all` 4 |
| [`gotcha`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/memory/gotcha/index.md) | 13 | `all` 12、`claude` 1 |
| **共有4層の合計** | **25** | **`all` 24、`claude` 1、`codex` 0、`gemini` 0** |
| [`ops-report` 専用領域](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/memory/ops-report/index.md) | 0 | 全体調査用の独立領域。上の合計の集計外 |

本文ファイルを数え、索引と `applies_to` を照合した執筆時点の件数です。Codex を名前に含む観察にも `all` が付くため、適用先は個別ファイルのメタデータを確認してください。[公開と定期保守の仕組み](Shared-Memory-and-AutoDream)

## 開発規律・PR・命名・文書方針

| エントリ | 層 | 要点 | 背景と確認の手掛かり |
|---|---|---|---|
| [`focused-pull-requests`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/memory/decision/focused-pull-requests.md) | `decision` | PR はレビュー・採用できる目的単位で組む。 | Colab 操作、定期監視、レビュー運用が分割の例。同じ完了条件を支える実装・テスト・文書は一緒にし、依存があればベースを明示する。 |
| [`one-off-experiment-code-not-in-src`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/memory/decision/one-off-experiment-code-not-in-src.md) | `decision` | 一度限りの実験進行コードは、再現に要る分を `knowledge/` に収める。 | BLCS の整理では、再利用する比較部品と、run の列挙・再試行・集計を担った一時コードの再利用性を見極めた。 |
| [`semantic-implementation-names`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/memory/decision/semantic-implementation-names.md) | `decision` | 機能や比較条件が名前で伝わるようにする。 | DINOv3 サイズ比較の設定名が発端。Issue 番号は追跡情報に使い、既存の run ID は参照をたどれるよう保つ。 |
| [`public-docs-english-default`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/memory/decision/public-docs-english-default.md) | `decision` | 外部向け README・導入・ライセンス文書などは英語を既定にし、日本語・簡体字中国語版に言語リンクを付ける。 | 公開資産の検査値はコードに置く。言語版の表やアンカーを維持する検査はエントリの参照先からたどれる。 |
| [`gitignore-generic-rules-hide-new-paths`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/memory/gotcha/gitignore-generic-rules-hide-new-paths.md) | `gotcha` | 一括 stage 後に想定した新規ファイルが入ったか確認する。 | `lib/`、`runs/`、`*.json` の汎用規則で共通ランナーや実験記録が抜けた。`git check-ignore -v` で一致した規則を特定できる。 |
| [`precommit-mypy-follow-imports-skip`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/memory/gotcha/precommit-mypy-follow-imports-skip.md) | `gotcha` | 型エラーは staged ファイルの集合と hook の引数をそろえて再現する。 | `--follow-imports=skip` の影響で依存の型が `Any` になることがある。個別の `pyproject.toml` の例外も照合する。 |

## AI 協調・指示・監視運用

| エントリ | 層 | 要点 | 背景と確認の手掛かり |
|---|---|---|---|
| [`broadcast-to-parents-check-targets`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/memory/workflow/broadcast-to-parents-check-targets.md) | `workflow` | 一斉依頼は応答した親から進め、人間の操作は送信した親が取りまとめる。 | 掲示板導入時に停止したセッションを待ち続けた。宛先選択と稼働確認の手順は現行の掲示板仕様で確認する。 |
| [`ask-only-open-decisions`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/memory/decision/ask-only-open-decisions.md) | `decision` | 既回答を照合して、残った判断に具体的な選択肢を添える。 | 同じ質問の繰り返しと説明不足への指摘が発端。注釈の計画では素材・対象・完了条件のうち既決の項目を先に拾う。 |
| [`agents-ops-local-failures-not-regressions`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/memory/gotcha/agents-ops-local-failures-not-regressions.md) | `gotcha` | 親 CLI の E2E は実セッション識別子を外した環境でも比較する。 | ローカルの AGY 識別子と fixture の Claude 識別子が同時に入り、実装が同じ `origin/main` でも識別子が曖昧になった。 |
| [`claude-background-monitor-dies-with-session`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/memory/gotcha/claude-background-monitor-dies-with-session.md) | `gotcha` | Claude Code の会話を再開したら監視と実ジョブの両方を確かめる。 | `applies_to: claude`。元の会話とともに監視も終了し、再開先には終了通知が届かなかった。 |
| [`codex-followup-timer-script-path`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/memory/gotcha/codex-followup-timer-script-path.md) | `gotcha` | timer が呼ぶスクリプトは登録時の checkout に結び付く。 | 配送先 cwd は別途設定される。checkout を更新・整理する前に、稼働中 service の `ExecStart` と保存状態を照合する。 |
| [`codex-worker-defers-without-numeric-budget`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/memory/gotcha/codex-worker-defers-without-numeric-budget.md) | `gotcha` | 注釈 worker の終了が早いときは、実際の指示にある対象範囲・時間・終了条件を確認する。 | #1234 の5 worker は各10〜21分で終了し、780 frame のうち64〜192 frame を確認した。ball と player の現行指示はエントリから確認できる。 |

## WSL2・GPU・共有 venv・NHT 実行環境

| エントリ | 層 | 要点 | 背景と確認の手掛かり |
|---|---|---|---|
| [`wsl2-host-ram-silent-kill`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/memory/environment/wsl2-host-ram-silent-kill.md) | `environment` | traceback が残らない停止は WSL 内の RAM 上限と同時処理を調べる。 | 学習と複数の並列テストが重なった際に worker が停止し、人間が `.wslconfig` を24 GBから40 GBへ引き上げた。 |
| [`wsl2-vram-overflow-freezes-host`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/memory/environment/wsl2-vram-overflow-freezes-host.md) | `environment` | 16 GB GPU の学習ではモデルと系列長を変えたときにピーク VRAM を測る。 | PLCS multiview で使用率約97%のとき Windows が周期的に固まり、`batch_size=8` で約16.3 GBに達した記録がある。共通設定と VRAM 制約下の別再計測は `batch_size=4`。 |
| [`wsl2-nvidia-smi-polling-stalls-gpu`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/memory/environment/wsl2-nvidia-smi-polling-stalls-gpu.md) | `environment` | GPU 照会のタイムアウトと推論の進捗を時刻で照合する。 | #1757 の1秒周期照会で監視が停止をかけ、0.17秒前にも DINO の heartbeat が更新されていた。以前の GPU 停止の原因は未確定。 |
| [`wsl2-distro-restart-keeps-boot-id`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/memory/environment/wsl2-distro-restart-keeps-boot-id.md) | `environment` | distro の再起動は PID 1 の開始時刻と旧プロセスの所属を照合する。 | VM の kernel が稼働し続けた例では `boot_id` が同じだった。回収には supervisor の子孫プロセス記録も使う。 |
| [`shared-venv-lags-lockfile`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/memory/gotcha/shared-venv-lags-lockfile.md) | `gotcha` | 共有 venv で必要な依存を import できるか確認する。 | git-sync 後に宣言済みの `jsonschema` が venv に入っておらず、構造化出力を使う統合レビューが起動直後に止まった。 |
| [`src-imported-from-cwd`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/memory/gotcha/src-imported-from-cwd.md) | `gotcha` | 起動・enqueue は試す worktree から行い、`src.__file__` などで実行版を確かめる。 | 共有 venv でも起動 cwd により `src` の参照先が変わった。#540 の誤った checkout での2 run は撤回し、#535 で再計測した。 |
| [`tests-dir-not-a-package`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/memory/gotcha/tests-dir-not-a-package.md) | `gotcha` | standalone スクリプトで `import tests` が失敗したら読み込み元を確かめる。 | 外部の同名パッケージが優先された事例がある。pytest の importlib mode と単独 Python の検索経路を確認する。 |
| [`main-submodule-checkout-lags-pointer`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/memory/gotcha/main-submodule-checkout-lags-pointer.md) | `gotcha` | NHT の実 checkout を gitlink と照合し、整理前に scene の保存済み設定を確認する。 | submodule がメインの更新に追従せず、editable install が旧版を参照していた。未追跡設定も scene が参照している場合がある。 |
| [`setup-nht-binds-global-tool-to-checkout`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/memory/gotcha/setup-nht-binds-global-tool-to-checkout.md) | `gotcha` | `spin setup-nht` が結び付ける共用コマンドの参照先を把握する。 | 削除済み worktree のソースを参照して `nht-render` が起動に失敗した。個別検証用 wrapper の例はエントリを参照。 |

## 資産整理・Colab・長時間ジョブ運用

| エントリ | 層 | 要点 | 背景と確認の手掛かり |
|---|---|---|---|
| [`ckpt-force-delete-policy`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/memory/decision/ckpt-force-delete-policy.md) | `decision` | 2026-06-21 の承認は当時の PLCS ローカル整理に適用された。 | 指標が保存済みで旧コードとの不整合により予測を作り直せない checkpoint は、当時の条件で手動整理を許可した。通常の prune は検証済み `pred_test.npz` を要求する。 |
| [`colab-single-session-sequential`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/memory/decision/colab-single-session-sequential.md) | `decision` | 複数条件は同じ Colab セッションで順に実行し、Drive に段階ごとの完了印と checkpoint を残す。 | Court のシーン組合せ比較では入力取得の重複を避け、復旧時も完了済み8評価を保持して P23 を途中の checkpoint から再開した。 |
| [`colab-idle-vm-reclaimed`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/memory/gotcha/colab-idle-vm-reclaimed.md) | `gotcha` | 修正待ちから戻ったら、所有セッションと入力の保存先を確認する。 | 約1.4時間待機した後に VM の消失を確認し、取得済みの画像・pool・重みを取り直した。 |
| [`bash-script-edit-while-running`](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/memory/gotcha/bash-script-edit-while-running.md) | `gotcha` | 稼働中の bash スクリプトは inode が変わる置き換え方で更新する。 | 旧 dispatcher で実行中に同じ inode を上書きし、途中から変更後の内容が読まれた。更新前に稼働中の実行と編集方法を確認する。 |

## 記録・昇格・定期保守

1. `decision/` に記録するのは、人間本人の発言のうち今後の別作業にも使える判断です。直接の会話か、前後の文脈を含む元コメント・人間の確認発言を読める合意記録で発言者を確かめます。GitHub のログイン名が共通の場合は文脈と出典を照合し、親や reviewer の指摘は issue・PR の経緯に残します。[人間の指示を確かめる手順](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/skills/memory/SKILL.md#ユーザーの指示を記録する)
2. 繰り返し有効だった観察は、規則なら `AGENTS.md`、手順なら skill、仕様なら該当 README へ昇格し、共有 Memory から削除します。反証・陳腐化・参照切れも利用時や AutoDream で再検証し、修正または削除します。`last_verified` は根拠を検証した時に更新します。[共有 Memory の保守手順](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/skills/memory/SKILL.md)
3. 全体調査で継続観察を探すときは `ops-report/SUMMARY.md`、索引、各観察の `evidence` と再検証条件の順に確認します。最終確認から90日を過ぎた観察や再検証条件を満たした観察が優先され、確かめたものを完了レポートの記録に基づいて更新します。[運用レポート専用 Memory](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/memory/ops-report/SUMMARY.md)・[保存契約](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/ops-report/README.md#専用memoryの保存)
