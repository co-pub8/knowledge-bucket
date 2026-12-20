# DOT — knowledge-bucket worker instructions

このファイルは TAS repository standard（`tas-repository-standard` `registry/standards.yaml`）の canonical worker guidance。通常の worker はこの文書と `docs/GOAL.md` の `## Next Action` ポインタに従って作業する。

## Scope

- リポジトリ: `knowledge-bucket`（`kb-tools`）— local-first・Markdown ネイティブのナレッジ bucket CLI（src/ layout、pytest、ruff）。
- 正本の優先順位: `SYSTEM_CONSTITUTION.md`（不変原則）> `PURPOSE.md`（目的・非目標）> `docs/GOAL_LONG_TERM.md`（全体計画）> `ORDER.md`（短期計画）> `docs/GOAL.md` / `docs/MILESTONES.md`（実行分解）。
- 実行するのは `docs/GOAL.md` `## Next Action` が指す `docs/MILESTONES.md` の `Status: ready` Work 1 件だけ。Work ID は retry・継続タスクでも維持する。
- 自律 run の手順・禁止事項は `LOOP.md` が正本（1 run = 1 改善、push・deploy・リリースは禁止）。

## Current ready work

- 対象ID: Plan `PLAN-SELF-LOOP-1`（`ORDER.md`「事業ゴールと計画IDの対応」）→ Work [SELF-CORPUS-001](MILESTONES.md#work-self-corpus-001)（MS-003、`docs/MILESTONES.md`）。`docs/GOAL.md` `## Next Action` も同じ Work を指す。
- `SELF-CORPUS-001`: `bin/build-self-corpus.sh` を新設し、kb-tools 自身の md/txt を `~/kb-self-corpus` へ idempotent に `kb init` / ingest する。

## Setup / commands

- Install: `pip install -e ".[dev]"`（`pyproject.toml` の `pythonpath=["src"]` により、editable install なしでも pytest は collect 可能）
- Test: `python -m pytest tests/ -q`（`slow` marker は opt-in。既存テストを壊したまま commit しない）
- Lint: `ruff check src/ tests/`
- CI: `.github/workflows/tests.yml` — `ruff check` + `pytest`（3.11-3.13）、demo-smoke（`bash examples/demo.sh --smoke`）、install-smoke

## Safety boundaries

- 完全プライベート運用: PyPI 公開・外部配布・外部共有は禁止（`docs/GOVERNANCE.md`）。
- 秘密情報（`.env`・トークン・認証情報）の読み出し・コミット禁止。本番 API の実呼び出しはせずモックで検証する。
- push / force-push / 履歴改変 / タグ・リリース / deploy は worker 権限外（`LOOP.md` 禁止事項）。
- `git add` は変更ファイルのみ（`-A`・`.` は禁止）。未コミットのまま残さない。
- commit-msg guard（`tools/commit_guard.py` + `COMMIT_GUARD.json`）が tracked entrypoints（`README.md` / `PURPOSE.md` / `REPO_ENVIRONMENT.json` / `docs/DOT.md` / `tools/commit_guard.py` と `docs/GOAL.md`+`docs/MILESTONES.md` の pair）を保護する。これらを削除する commit はブロックされる。
- `docs/GOAL.md` 等の driver 管理文書は、assigned mission が明示した場合のみ編集する。

## Handoff

- 変更は path-scoped commit 1 件（Conventional Commits）で残し、公開・merge は既存の PR/CI・landing 担当経路に委ねる。
- 検証は受入条件に効く最小コマンドで行う。コード変更なら `pytest tests/ -q` と `ruff check src/ tests/`、文書限定の変更なら文書検証で足りる。
- 受入が確認できたら結果を owning plan（`docs/MILESTONES.md` の該当 Work / MS）に記録し、Work を done/blocked に更新する。完了・残課題は最終出力に記す。
