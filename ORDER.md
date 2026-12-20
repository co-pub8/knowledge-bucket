# 短期計画 — kb-tools (knowledge-bucket)

> この文書は**短期計画**の正本。現在進む到達点・直近の成果・順序・制約と Plan ID の対応を管理する。
> 全体計画（長期計画）の正本は [docs/GOAL_LONG_TERM.md](docs/GOAL_LONG_TERM.md)。実行用の分解は [docs/MILESTONES.md](docs/MILESTONES.md)、現在の標的の原文は [docs/GOAL.md](docs/GOAL.md)。
> 作成: 2026-10-24（owner 指示 OI-20261024-28）。2026-12-20（OI-20261220-452、dot-milestone-loop）に長期部分を docs/GOAL_LONG_TERM.md へ分離し、本文件は短期計画へ移行した。

## 事業ゴールと計画IDの対応

|Plan ID|Business ID|Goal ID@Revision|Business Activity ID|許可済みTask/Receipt Ref|対象範囲|計画ノード|
|---|---|---|---|---|---|---|
|PLAN-SELF-LOOP-1|none|none|none|OI-20261024-28|`bin/`・`src/kb/`・`docs/FEEDBACK_LOOP.md` §11・`tests/`・`.github/workflows/tests.yml`|第1段階 — 自己corpusでフィードバックループ1サイクル完走（GOAL.md 完了基準 1-7 → MS-003〜MS-009）|
|PLAN-DOGFOOD-2|none|none|none|OI-20261024-28|`src/kb/`・`docs/FEEDBACK_LOOP.md` §11|第2段階 — 2周連続 `concept_jaccard_mean` 改善の e2e 証明（MS-010）|
|PLAN-EXPAND-LATER|none|none|none|OI-20261024-28|corpus ソース・`src/kb/`・Web UI|標的達成後 — corpus拡大・規模化・Web UI 刷新（MS-011〜MS-013、着手条件成立時に分解）|

- Business ID / Goal ID@Revision / Business Activity ID は Task Packet に許可済み事業参照がないため `none`。計画はリポの既存目的（GOAL.md「現在の標的」）へ接続する。許可済み参照が供給された時点でこのID列だけを更新する。
- Plan ID はリポ内で一意かつ安定（文言・commit・再試行で変更しない）。この表のID列が計画キーであり、別台帳や内容hashは作らない。
- 当該計画を再評価する条件: 上流ID/revision/承認状態の変化、所有者の目的・制約変更、受入の完了または失敗、計画スコープ内の前提を崩す新証拠、共通契約変更、リンク欠落・重複の検出。
- 段階の定義・到達点・依存・出口条件の正本は [docs/GOAL_LONG_TERM.md](docs/GOAL_LONG_TERM.md)。

## 現在進む到達点

第1段階 — 自己corpusでフィードバックループ1サイクル完走（GOAL.md 完了基準 1-7 → MS-003〜MS-009、Plan `PLAN-SELF-LOOP-1`）。段階の定義と次の実行波に進む条件は [docs/GOAL_LONG_TERM.md](docs/GOAL_LONG_TERM.md)「段階と進む条件」。

## 直近の成果

- MS-001（フィードバックループ基盤、v0.2.0）achieved。MS-002（demo-bucket fixtures のリポ復元、commit 12c7dc38、2026-12-11）achieved。MS-002 時点で `python -m pytest tests/ -q` が green。
- 実 corpus でのループ実走は未着手（ギャップの正本は [docs/GOAL_LONG_TERM.md](docs/GOAL_LONG_TERM.md)「現状との差（ギャップ）」）。

## 順序

1. MS-003: `bin/build-self-corpus.sh` を新設（Work `SELF-CORPUS-001`、ready）
2. MS-004: 自己 corpus の `kb analyze --retry-failed -w 4` 完走・QC4 100%
3. MS-005: SFT ペア生成
4. MS-006: 外部 fine-tune モデル登録（owner の学習実行待ち）
5. MS-007: baseline との評価レポート
6. MS-008: `kb improve` 実 run と §11 記録
7. MS-009: `bin/self-dogfood.sh` と CI smoke（LLM 経路 skip のため MS-003 と並行可）

## 制約

- 完全プライベート運用（[docs/GOVERNANCE.md](docs/GOVERNANCE.md)）。外部公開は一切行わない。計画進行の判定はリポ内証拠のみ。
- 自動 fine-tune はしない（`kb finetune submit` のジョブ記録まで、学習は owner）。`--real-llm` 経路は外部プロキシ依存で、CI は LLM 経路 skip の smoke のみ。
- 全段階共通: `python -m pytest tests/ -q` green・`ruff check src/ tests/` clean を維持。

## 次の一手

- Work `SELF-CORPUS-001`（MS-003、Plan `PLAN-SELF-LOOP-1`）: `bin/build-self-corpus.sh` を新設し、kb-tools 自身の md/txt を `~/kb-self-corpus` へ idempotent に `kb init` / ingest する（GOAL.md 完了基準 1。受入条件の正本は [docs/MILESTONES.md](docs/MILESTONES.md) の Work カード、実行入口は [docs/GOAL.md](docs/GOAL.md) `## Next Action`）。

## 更新ルール

- 本文件（短期計画）を変更したら `REPO_METADATA.json` の `short_term.source_hash` / `updated_at` を更新する。段階レベルの変更は [docs/GOAL_LONG_TERM.md](docs/GOAL_LONG_TERM.md) の更新ルールに従う。
- マイルストーンの状態変更は [docs/MILESTONES.md](docs/MILESTONES.md) で行う。