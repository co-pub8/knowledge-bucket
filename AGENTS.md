# AGENTS.md — knowledge-bucket

> このファイルは **tas-autopilot** が kind=`product`（product）向けに自動生成した**運用規約の種**です。
> 憲法・存在意義（`SYSTEM_CONSTITUTION.md` / `PURPOSE.md`）の**下位**。矛盾時は上位が優先され、本ファイルが修正されます。
> 生成後は自由に編集してください（**再生成は行われません** — AGENTS.md が存在すれば上書きしません）。
> 生成元: `tas_autopilot/templates/agents_md/product.md.j2`

優先順位: `SYSTEM_CONSTITUTION.md` > `PURPOSE.md` > `adr/ADR-*.md` > `AGENTS.md`。

共通ファイル・運用手順の役割・適用条件・skill呼出契約は [tas-repository-standard `registry/standards.yaml`](https://github.com/jinno0/tas-repository-standard/blob/main/registry/standards.yaml) が正本。標準の維持・適用は [`repository-standard-maintenance` skill](https://github.com/jinno0/tas-repository-standard/blob/main/skills/repository-standard-maintenance/SKILL.md) に従い、worker 向け手順は `docs/DOT.md`、現在の標的と次の一手は `docs/GOAL.md` / `docs/MILESTONES.md`、長期計画の正本は `ORDER.md`、自律巡回の実行手順は `LOOP.md` を参照する。

---

## §1 着手した作業は検証・PR handoffまで届ける

作業ツリーと index は共有資源です。並行作業を保全し、自分の変更だけを扱います。

1. 受入条件に必要な確認を行い、同じ作業ターンで path-scoped commit を作る。
2. git add は自作業ファイルだけにする。git add -A / git add . は使わない。
3. 設定済み TAS publish route で topic branch を公開し、通常は非 draft PR が既存 merge scope に入ったことを確認する。default branch へ直接 push しない。
4. 即時 merge は task が明示した場合だけ既存 TAS route で行う。force-push や認証・remote・scope の迂回は行わない。
5. 明示 local-only / draft-only 指定や実在 gate は守り、未解決の変更を作業ツリーに残さない。

### sweep（`make-run`）の実態 —— 未 commit 放置は吸収される

バックグラウンドの `make-run` が未 commit 残差を定期的に一括回収します（例: `chore(make-run): commit N remaining change(s)`）。汎用 catch-all メッセージで**自作業と無関係のファイルも混載**され得ます。未 commit 放置 → 巻き込まれ → driver が上に commit を積む → 履歴書換不可、を防ぐため、**自分が手を入れたものは例外なく即 commit して main まで**。

---

## §2 フルオート同時開発環境の実態と協調

- **driver**: `goaldev` がゴールを選択・駆動し、`docs/GOAL.md` を更新します。
- **sweep**: `make-run` が未 commit 残差を回収（§1）。
- **subagent**: 個別 feature を担う実装エージェントが `subagent-<Role>-*` ブランチで稼働します。

### 協調エチケット

- **driver の live 管理ドキュメントを直接編集しない**（`docs/GOAL.md` / `docs/GOAL_PLAN.md` / `docs/MEMO.txt` は driver がサイクル中に書き換えます）。意思表示は signal 経由。
- **mid-edit 変更の再検出**。編集中にファイルが他エージェントに変更されたら、commit 直前に `git diff` / `git status` で検出。Edit が "file modified mid-edit" で失敗したら**再 Read してから再適用**（古い内容で上書きしない）。
- **役割分担**。並行 dev エージェントが個別 feature 実装を担い、あなたは全体計画・アーキテクチャ・横断修正・文書を担います。**自分が手を入れたものは例外なく main まで**。
- **driver 稼働ブランチから `checkout` で退避しない**。退避が必要なら `git worktree` で隔離。

---

## §3 検証ゲート

CI の有無・実コマンドは `README.md` / `Makefile` で確認してください（リポ固有）。標準的なゲート:

```bash
make test          # テスト本体（リポの実コマンドを README で確認）
make lint          # 静的解析（実コマンドを確認）
```

### 検証規律

- **e2e と lint/test は並行しない**（ブラウザ/プロセスが CPU 枯渇し timeout flake）。順次・分離。
- **全量回帰は serial**（`--workers=1` 相当）。
- **exit code を信じない**。"completed (exit code 0)" が実出力と乖離することがあります。**出力を必ず読み**、passed/failed 件数を確認。
- **fresh HEAD で再検証**。final review は commit 時の「緑」主張を現 invocation で独立再実行して裏取る。

---

## §4 runtime vs seed（何を commit するか）

`.gitignore` が runtime artifact を commit 対象から除外します。原則: **生成された構造情報・ソース・seed 設定は commit、実行ごとに変わる runtime 出力は commit しない**。詳細は `.gitignore` の tas-autopilot repo-standard 管理ブロックを参照（repo-standard 機能が維持）。

---

## §5 commit 規約

**Conventional Commits + scope**。実測の scope は `git log --oneline -20` で確認してください。1 commit = 1 關心事。

---

## §6 既知の落とし穴（リポ固有・追記せよ）

- この節は**空欄の種**です。リポジトリで実際に踏んだ gotcha（環境・依存・実行時の罠）を追記してください。
- `git add -A` 禁止（§1）。runtime artifact や他エージェントの in-flight を巻き込む。
- driver 管理ファイルを直接編集しない（§2）。

---

## §7 報告

- 日本語で報告する。
- 何を変更したか、検証結果、PR / handoff 状態、残課題を明示する。merge 完了を通常の作業側完了条件にしない。
