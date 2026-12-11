# 長期計画 — kb-tools (knowledge-bucket)

> この文書は長期計画の**正本**（内容の正本）。到達点・現状との差・優先順・依存・出口条件・次の一手を管理する。
> 実行用の分解は [docs/MILESTONES.md](docs/MILESTONES.md)、現在の標的の原文は [docs/GOAL.md](docs/GOAL.md)。
> 作成: 2026-10-24（owner 指示 OI-20261024-28）。

## 既存目的との関係

- [SYSTEM_CONSTITUTION.md](SYSTEM_CONSTITUTION.md) が不変の設計原則と究極ゴール（変更不可）。本計画はそれを段階に落とした実現手順にすぎず、憲法に矛盾する段階は作らない。
- [docs/GOVERNANCE.md](docs/GOVERNANCE.md) が上位制約（完全プライベート・外部共有ゼロ・PyPI 公開禁止・計画経由のみ機能追加）。全段階はこの制約内で完結し、進行判定もリポ内証拠（テスト・run ログ）で行う。
- [docs/GOAL.md](docs/GOAL.md) は「今の標的」の実行文書（driver 管理の live 文書）。本計画は上位から参照するのみで置き換えない。
- [PURPOSE.md](PURPOSE.md) は構想期の文書で、現在の Python 実装（`src/kb` / pytest / ruff）と技術スタックが乖離している。全面更新は owner 作業とし、本計画では到達点の根拠に使わない。

## 事業ゴールと計画IDの対応

|Plan ID|Business ID|Goal ID@Revision|Business Activity ID|許可済みTask/Receipt Ref|対象範囲|計画ノード|
|---|---|---|---|---|---|---|
|PLAN-SELF-LOOP-1|none|none|none|OI-20261024-28|`bin/`・`src/kb/`・`docs/FEEDBACK_LOOP.md` §11・`tests/`・`.github/workflows/tests.yml`|第1段階 — 自己corpusでフィードバックループ1サイクル完走（GOAL.md 完了基準 1-7 → MS-003〜MS-009）|
|PLAN-DOGFOOD-2|none|none|none|OI-20261024-28|`src/kb/`・`docs/FEEDBACK_LOOP.md` §11|第2段階 — 2周連続 `concept_jaccard_mean` 改善の e2e 証明（MS-010）|
|PLAN-EXPAND-LATER|none|none|none|OI-20261024-28|corpus ソース・`src/kb/`・Web UI|標的達成後 — corpus拡大・規模化・Web UI 刷新（MS-011〜MS-013、着手条件成立時に分解）|

- Business ID / Goal ID@Revision / Business Activity ID は Task Packet に許可済み事業参照がないため `none`。計画はリポの既存目的（GOAL.md「現在の標的」）へ接続する。許可済み参照が供給された時点でこのID列だけを更新する。
- Plan ID はリポ内で一意かつ安定（文言・commit・再試行で変更しない）。この表のID列が計画キーであり、別台帳や内容hashは作らない。
- 当該計画を再評価する条件: 上流ID/revision/承認状態の変化、所有者の目的・制約変更、受入の完了または失敗、計画スコープ内の前提を崩す新証拠、共通契約変更、リンク欠落・重複の検出。

## 到達点（2026-12-11 時点、HEAD e3656d9）

- v0.2.0（内部リリース、[CHANGELOG.md](CHANGELOG.md) 2026-06-16）: フィードバックループ基盤（Phase 13-15）が実装済み — `kb models` / `kb finetune prepare,submit` / `kb evaluate`（4 指標 + LLM judge）/ `kb improve run`（採用判定 + run ログ）。
- テスト: MS-002 完了（commit 12c7dc38、2026-12-11）で `examples/demo-bucket/` の 18 fixture が git 追跡され、`tests/test_demo.py` 15 件を含め `python -m pytest tests/ -q` が green。
- CI: `.github/workflows/tests.yml` に test（ruff + pytest、Python 3.11-3.13）/ demo-smoke / install-smoke を保持。
- Git: GOVERNANCE 準拠（release.yml は削除済み、公開経路なし）。標準 commit guard（`tools/commit_guard.py` + `COMMIT_GUARD.json`）導入済み。

## 現状との差（ギャップ）

1. **実 corpus でのループ実走がゼロ**: GOAL.md 完了基準 1-7 のうち基準 1（`bin/build-self-corpus.sh`）と基準 7（`bin/self-dogfood.sh`）が未作成（`bin/` ディレクトリ自体が不在）。[docs/FEEDBACK_LOOP.md](docs/FEEDBACK_LOOP.md) §11 に実 run の `run_id` 記録なし（現状はモックテストと demo のみ）。

旧ギャップ「demo-bucket サンプル doc 未追跡」は MS-002 で解消済み（2026-12-11）。

つまり「基盤は完成・demo 証跡も回復、実走は未着手」が現在位置。

## 優先順

1. 自己 corpus でフィードバックループ 1 サイクル完走（GOAL.md 基準 1-7、MS-003〜MS-009、Plan `PLAN-SELF-LOOP-1`）。
2. 2 周目 dogfooding による改善継続性の証明（MS-010、Plan `PLAN-DOGFOOD-2`）。
3. corpus 拡大 → 規模化 → Web UI 刷新（MS-011〜MS-013、Plan `PLAN-EXPAND-LATER`、着手条件は GOAL.md「標的達成後」表のとおり）。

## 依存

- 基準 4（外部 fine-tune）は jinno が手元で学習を実行する前提（GOAL.md 範囲外: 自動 fine-tune はしない）。kb 側は `kb finetune submit` のジョブ記録まで。
- `--real-llm` 経路は外部 LLM プロキシ（ai-hub-agent-proxy 等）に依存。CI は LLM 経路 skip の smoke のみ。
- 外部公開は一切行わない（GOVERNANCE.md）。計画進行の判定はリポ内証拠のみで行う。

## 出口条件

- 第 1 段階（現在の標的）: GOAL.md 完了基準 1-7 がすべて確認コマンドで検証でき、§11 に `run_id` 付きの実 run 記録が存在すること。
- 第 2 段階: 2 周連続で `concept_jaccard_mean` 改善を e2e 証明。
- 全段階共通: `python -m pytest tests/ -q` green・`ruff check src/ tests/` clean を維持。

## 次の一手

- Work `SELF-CORPUS-001`（MS-003、Plan `PLAN-SELF-LOOP-1`）: `bin/build-self-corpus.sh` を新設し、kb-tools 自身の md/txt を `~/kb-self-corpus` へ idempotent に `kb init` / ingest する（GOAL.md 完了基準 1。受入条件の正本は `docs/MILESTONES.md` の Work カード）。

## 更新ルール

- マイルストーンの状態変更は [docs/MILESTONES.md](docs/MILESTONES.md) で行う。本文件は段落レベルの計画変更時のみ更新する。
- 達成記録は git log と [docs/FEEDBACK_LOOP.md](docs/FEEDBACK_LOOP.md) §11 に置き、本文件の「到達点」は要約として維持する。
- 本文件を変更したら `REPO_METADATA.json` の `long_term.source_hash` / `updated_at` を更新する。
