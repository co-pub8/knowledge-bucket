# DOT — knowledge-bucket worker instructions

このファイルは TAS repository standard の canonical worker guidance。worker は [docs/GOAL.md](GOAL.md) の唯一の Next Action、[docs/MILESTONES.md](MILESTONES.md) の対応 Work、[ORDER.md](../ORDER.md) の短期優先順に従う。長期アウトカムは [docs/GOAL_LONG_TERM.md](GOAL_LONG_TERM.md) を参照する。

## Scope

- リポジトリ: knowledge-bucket / kb-tools。Python src layout、pytest、ruff を使う local-first の Markdown knowledge bucket CLI。
- 目的と不変条件は [SYSTEM_CONSTITUTION.md](../SYSTEM_CONSTITUTION.md)、[PURPOSE.md](../PURPOSE.md)、[GOVERNANCE.md](GOVERNANCE.md) を参照する。
- 通常の実装作業は GOAL の pointer が指す ready Work 1 件に限る。Work ID は retry や continuation でも維持する。
- 自律巡回の trigger と stop 条件は [LOOP.md](../LOOP.md) が所有する。依頼された作業は時間目安で途中終了しない。

## Current ready work

- Plan: PLAN-SELF-LOOP-1（短期優先順は [ORDER.md](../ORDER.md)、長期計画は [GOAL_LONG_TERM.md](GOAL_LONG_TERM.md)）。
- Work: SELF-CORPUS-001（MS-003）。GOAL の Next Action もこの Work を指す。
- Task: bin/build-self-corpus.sh を作り、リポジトリ自身の md / txt 系ファイルを ~/kb-self-corpus に idempotent に init / ingest する。
- Acceptance: bash bin/build-self-corpus.sh を連続 2 回実行し、2 回目の ingest 差分が 0 件で終了コード 0 になること。

## Procedure for the current Work

- Change site: bin/build-self-corpus.sh。入力一覧はリポジトリ内の対象 md / txt 系ファイルから構成し、生成される .kb cache や一時出力を入力へ含めない。
- Invariant: 同じ repository state を連続 ingest しても 2 回目に新しい document を追加しない。1 repository は 1 bucket とする。
- Consumer: ~/kb-self-corpus が後続の analyze / sft / evaluate / improve 手順の入力になる。実 fine-tune は owner が外部で行い、自動化しない。
- Verification: bash bin/build-self-corpus.sh を 2 回実行する。期待結果は両方の終了コード 0、2 回目の ingest 差分 0 件。

## Setup / commands

- Install: pip install -e ".[dev]"。
- Test: python -m pytest tests/ -q。slow marker は opt-in。
- Lint: ruff check src/ tests/。
- CI の test、demo-smoke、install-smoke の定義は [.github/workflows/tests.yml](../.github/workflows/tests.yml) を参照する。

## Safety boundaries

- 完全プライベート運用。PyPI 公開、外部配布、外部共有は禁止（[GOVERNANCE.md](GOVERNANCE.md)）。
- .env、token、credential 等の秘密は読まず、commit しない。本番 API は呼ばず mock で検証する。
- Commit guard: COMMIT_GUARD.json と tools/commit_guard.py が tracked repository entrypoints と canonical GOAL/MILESTONES pair を保護する。
- default branch へ直接 push せず、force-push、履歴改変、tag/release、deploy をしない。既存 TAS publish route が認可する通常のコード・文書変更は非 draft PR にして merge scope へ handoff する。即時 merge は依頼が明示した場合だけ既存 TAS route で行う。

## Handoff

- 変更は path-scoped commit にまとめ、Conventional Commit message を付ける。git add -A や git add . を使わない。
- Repository の設定済み TAS publish route で PR を公開し、通常は非 draft PR が既存 TAS merge scope に入ったことを確認して作業側を完了する。task が即時 merge を明示しない限り merge 完了を待たない。
- 検証は受入条件を直接判定する最小コマンドを使う。コード変更なら repo の test / lint entrypoints、文書限定なら関連文書と pointer を検証する。
