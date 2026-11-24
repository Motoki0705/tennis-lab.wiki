# 環境構築・16資産ライセンス・出力規約・D:/E:階層

| 項目 | 内容 |
|---|---|
| **想定読者** | 標準パイプラインを新規導入する利用者、学習出力・worktree・ローカル容量を管理する開発者 |
| **検索キーワード** | `uv sync --locked`, `cu130`, `build_dino_extension.sh`, `preflight`, `OUTPUTS.md`, `resume`, `init_weights`, `storage_tier`, `prepare-worktree`, `d_capacity` |
| **正本ファイル** | [導入ガイド](https://github.com/Motoki0705/tennis-lab/blob/main/docs/installation/README.ja.md), [ライセンスと出典](https://github.com/Motoki0705/tennis-lab/blob/main/LICENSES.ja.md), [出力規約](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/OUTPUTS.md), [ストレージ規約](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/storage_tier/README.md), [配置構成](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/storage_tier/config.toml) |

> ← [Pillar VI: 研究モデル・基盤リファレンス入口へ戻る](Research-and-Infra-Overview)

---

## 標準パイプラインのクリーン導入

対象は Linux x86-64、または NVIDIA GPU が使える WSL2 です。Python 3.11 と `uv sync --locked` で環境を固定し、PyTorch は cu130 ビルドです。CUDA 対応 C++ compiler と `nvcc` を用意します。確認構成は CUDA Toolkit **13.0.88**、driver **610.88** で、CUDA 13.x の driver 最低系列は **580**（13.0 GA の Linux 版は **580.65.06** 以降）です。MP4 可視化には `ffmpeg`、拡張ビルドには Ninja も用意します。[動作環境と依存](https://github.com/Motoki0705/tennis-lab/blob/main/docs/installation/README.ja.md#requirements)

公開3カメラサンプルによるクリーン導入では、clone、venv、キャッシュ、資産、実行・可視化出力まで含めて **約20.87 GB（19.43 GiB）** 使用しました。RTX 5060 Ti 16 GB での **4,928 MiB** は、約5秒間隔で測った GPU 全体の最大値で、他プロセス分を含みます。Toolkit・OS の導入容量と資産取得の一時領域は別途確保します。VRAM の動作下限は未測定です。[クリーン導入の実測](https://github.com/Motoki0705/tennis-lab/blob/main/knowledge/nodes/tennis_scene/000030-run-clean-standard-install-20261021.md)

```mermaid
flowchart LR
    Dependencies["clone と uv sync --locked"] --> Sources["DINO と dinov3 の submodule を初期化"]
    Sources --> Extension["DINO と共通 CUDA 拡張をビルド"]
    Dependencies --> Assets["16点のモデル関連資産と公開サンプルを配置"]
    Extension --> Preflight["preflight で構成・資産・拡張を一括確認"]
    Assets --> Preflight
    Preflight --> Sample["3カメラのサンプルを実行"] --> Result["SceneResult v2 を reader で確認"]
```

1. `third_party/DINO` と `third_party/dinov3` を checkout の gitlink で初期化します。GPU の compute capability を指定し、`scripts/build_dino_extension.sh` で DINO と共通の CUDA 拡張をビルドします。`PYTHONPATH` に生成先の `lib`、`TENNIS_LAB_DINO_EXTENSION` に DINO バイナリの絶対パスを指定します。Torch の変更時は新しい出力先に再ビルドします。[拡張のビルドと検査](https://github.com/Motoki0705/tennis-lab/blob/main/docs/installation/README.ja.md#dino-cuda-extension)
2. 重み・body model の16点と公開サンプルを指定位置にそろえ、`preflight` の JSON で `status: ok` と終了値0を確認します。CPU で欠損・内容不一致・無効パス・拡張の不適合をまとめて報告する検査です。[preflight のコマンドと検査範囲](https://github.com/Motoki0705/tennis-lab/blob/main/docs/installation/README.ja.md#preflight)
3. 同じ拡張の指定でサンプルを実行し、`scene.npz` と `scene.metadata.json` を確認します。`scene_schema_version=2` と `status=ok`、1,010フレームの読み戻し、欠測 mask・理由コード・座標系を正規の reader で確認します。クリーン導入記録で確認した範囲は公開1 clip の処理・保存・読み戻しです。[サンプル実行手順](https://github.com/Motoki0705/tennis-lab/blob/main/docs/installation/README.ja.md#run-the-sample)・[標準パイプラインの構成](Tennis-Scene-Pipeline-Overview)

## 必要な16資産と取得トラブル

導入ガイドの16点には、プロジェクトの公開重み2点と、利用者が外部から調達する14点が含まれます。公開サンプルは別枠で、3動画・manifest・LICENSE を `data/samples/` に置きます。各資産の取得先・正確なファイル名・帰属表示は正本で確認してください。[16資産の配置表](https://github.com/Motoki0705/tennis-lab/blob/main/docs/installation/README.ja.md#required-assets)・[ライセンスと出典](https://github.com/Motoki0705/tennis-lab/blob/main/LICENSES.ja.md)

| 資産 | 点数 | 利用条件と取得時の確認 |
|---|---:|---|
| プロジェクト公開の ball / court 重み | 2 | ball は CC BY-NC 4.0。court は DINOv3 backbone を含むため DINOv3 License が適用される。 |
| DINOv3 単体重み | 1 | Meta の公式経路で申請。court checkpoint を置いた後も、モデル構築に単体ファイルが必要。 |
| GVHMR 重み | 1 | GVHMR の非商用条件。教育・研究・非営利目的の条項を確認する。 |
| SMPL-X、SMPL-H | 2 | それぞれ公式登録・同意で取得。非商用の科学研究・教育・芸術目的と再配布制限を確認する。 |
| SMPL 補助資産 | 5 | GVHMR の固定版から取得。GVHMR・SMPL・SMPL-X の条件と、検査済みの配置手順を確認する。 |
| DINO、ViTPose-H、HMR2、CLIP-ReID | 4 | 上流コードには Apache-2.0 または MIT の表示がある。重み、学習元データ、HMR2 が使う SMPL は個別条件で確認する。 |
| `AFLink_epoch20.pth` | 1 | 重みの利用条件は一次資料で未確認。プロジェクトは標準経路で暫定利用を継続し、重みの再配布は行わない。 |

公開映像と manifest は CC BY-NC-ND 4.0 です。元映像を使った切り抜きや注釈重畳を公開するときの条件はライセンス正本を参照してください。[公開サンプルの利用条件](https://github.com/Motoki0705/tennis-lab/blob/main/LICENSES.ja.md#sample-dataset-terms)・[AFLink の NOTICE](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/person_tracking/strongsort_NOTICE.md)

> [!WARNING]
> 導入資産は repo 内の指定位置に実ファイルとして配置します。checkpoint root の外へ出る symlink は `preflight` と標準パイプラインが拒否します。ファイルの検証はコードが保持する固定値を使います。[一括確認](https://github.com/Motoki0705/tennis-lab/blob/main/docs/installation/README.ja.md#preflight)・[検査用の資産定義](https://github.com/Motoki0705/tennis-lab/blob/main/src/tennis_scene/installation_assets.py)

### GVHMR の公式 Drive で quota を超過したとき

ViTPose-H と HMR2 の取得では、HTTP 200 で quota 超過の HTML が返った例があります。`ckpt/` の外に一時保存し、応答先頭の `Google Drive - Quota exceeded` 表示を導入ガイドの診断手順で確認します。公式配布が回復した後に再試行するか、条件に従って取得済みの同じファイルを使います。[Drive の診断と復旧](https://github.com/Motoki0705/tennis-lab/blob/main/docs/installation/README.ja.md#drive-quota)

Hugging Face の `camenduru/GVHMR` は、導入ガイドで利用者が明示選択できる任意の候補です。2026-11-14 UTC の照合では、対象2点の LFS メタデータと期待値が一致しました。再配布許諾は未確認なので、利用条件を確認して取得可能と判断した場合に限って選びます。どの取得元でもサイズ・SHA-256 をコピー前と配置後に検証し、既存の異なる内容は保持します。その後に全体の `preflight` を実行します。[ミラーの選択条件](https://github.com/Motoki0705/tennis-lab/blob/main/docs/installation/README.ja.md#drive-quota)・[両ファイルの検証と配置](https://github.com/Motoki0705/tennis-lab/blob/main/docs/installation/README.ja.md#verify-gvhmr-weights)

## 論理パスの4 root

| root | 設定 | 用途 |
|---|---|---|
| `OUTPUT` | `paths.output_root` | 新しい学習・評価・解析の run、CLI ログ、学習で生成する checkpoint の書き先。 |
| `ARTIFACT` | `paths.artifact_root` | 過去の学習結果や scene を読む入口、または入口が明示する preview・GIF・stage JSON の保存先。 |
| `DATA` | `paths.data_root` | 学習入力や生成した dataset。版・split・教師が変わるときは識別できる dataset-version を使う。 |
| `CHECKPOINT` | `paths.checkpoint_root` | 配布重みや事前学習 checkpoint の入力。入口の設定で解決する。 |

`OUTPUT` と `ARTIFACT` の既定はどちらも `outputs` です。run の相対名は `<task>/<purpose>/<experiment>/<run-id>/` の4階層で、学習なら `slcs/train/meiji_rgb_v1/s42-001/` のように指定します。反復・seed・条件が変わるときは新しい run ID を使います。固定の dataset 配置は `DATA` 内で別の版名を持ちます。[入口ごとの root 契約](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/OUTPUTS.md#入口ごとのroot契約)

`run.resume` は既存 run の出力ディレクトリを明示して optimizer・scheduler などを含む学習状態を再開します。`run.init_weights` は新しい run ID で重みだけを初期値にします。同時指定はエラーです。入力を文字列で指定すると `CHECKPOINT` 相対で解決し、既存の学習成果物を指す場合は `role: artifact` を明示します。[実験設定と checkpoint の解決](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/OUTPUTS.md#新しい実験の設定)

推論 UI の `request.json` と結果の `result.bin` / `error.json` は、元 repo の共有 `.training_queue/ui_requests/<task>-<unique>/` に残ります。このパスは UI と queue worker が受け渡しと調査に使う IPC 領域です。再利用する図や動画の保存には各タスクの可視化入口を使います。[非 Hydra の閲覧・推論 UI](https://github.com/Motoki0705/tennis-lab/blob/main/src/tasks/OUTPUTS.md#非hydraの閲覧推論ui)

## 物理配置の D:/E: 階層

D: は高速作業用の WSL ext4（`relatime`）です。E: は `/mnt/wsl/tennis-data` にマウントした HDD ext4（`noatime`）で、D: の管理単位の正本ミラーを持ちます。現行設定では、worktree の永続出力と一部の入力参照も E: 上の実体を指します。[物理配置の正本](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/storage_tier/README.md#placement-and-boundaries)

```mermaid
flowchart LR
    DWork["D: メインの data・outputs・ckpt"] -->|検証してミラー| EMirror["E: 対応する管理単位の正本"]
    EMirror -->|hydrate| DWork
    DLinks["D: data の宣言済みリンク"] --> ESource["E: 管理単位外の入力実体"]
    WT["worktree の outputs"] --> WTRoot["D: メインの .worktree-outputs を経由"] --> EWt["E: worktree 名ごとの永続出力"]
```

| 区分 | 現行設定での管理 |
|---|---|
| `resident_units` | D: に永久保持する6単位。ACCAD、samples、smplh、smplx、Meiji 4カメラの raw と processed。ミラー・検証・復元の対象で、`evict` は常に保持する。 |
| `dataset_containers` / `dataset_units` | 8つの container の直下を dataset-version 単位で管理し、例外の単位 root 1件を明示する。管理範囲は設定に登録し、曖昧な旧配置は `unmanaged` として報告される。 |
| `unmanaged_data_links` | 設定で列挙した9参照を、標準 DATA root から E: 上の正確な対応先に直接結ぶ。管理単位の探索・ミラー・退避の対象外。 |
| メインの `ckpt/` | 子ディレクトリ単位と直下のファイルの単位に分けてミラー・検証・復元。全単位が削除対象外。 |
| メインの `outputs/` | 4階層を満たす run がミラー・退避の単位。 |
| `.worktree-outputs` | `worktree_outputs_on_mirror = true` により E: に集約。D: のリンクは同じ実体を参照し、ミラー・退避・復元の管理単位から外れる。 |

`git worktree add` の後に `prepare-worktree` で `data`、`ckpt`、`.venv` の共有リンクと、名前別の `outputs` を作ります。現行の E: 集約では、メインの `.worktree-outputs` が検証済みの E: 実体を指していることが前提です。正しい既存リンクは再利用され、D: の入力と E: の永続出力の間ではハードリンクを作れません。[worktree の初期化手順](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/storage_tier/README.md#worktrees-and-service)・[E: 集約時の実装](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/storage_tier/layout.py)

`evict` は、単位内の全通常ファイルが `atime` 上で14日以上未使用の場合に、D: の再ハッシュ・E: の記録済みメタデータとファイル集合・同一 UID の稼働プロセスの fd / cwd / mmap などを照合します。削除直前に各ファイルの `F_SETLEASE(F_WRLCK)` と内容を確認し、確認不能・競合時は停止します。中断時は journal を残して `recover` を実行し、隔離された内容を復旧します。部分復旧で保留マーカーが付いた単位は、完全な `hydrate` または `verify` で照合してから運用に戻します。[退避の検証条件](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/storage_tier/README.md#verification-and-exclusion)・[journal と復旧](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/storage_tier/README.md#journals-and-recovery)

`d_capacity` は Windows の物理 D: の空きを測り、既定 **20 GiB** を下回ると queue・dispatcher・agent の新規起動を止めます。稼働中の処理は継続し、`storage_tier` の定期 cycle も起動できます。退避対象の判断には上記のミラーと安全検査を使います。[物理 D: の起動判定](https://github.com/Motoki0705/tennis-lab/blob/main/.agents/ops/d_capacity/README.md)
