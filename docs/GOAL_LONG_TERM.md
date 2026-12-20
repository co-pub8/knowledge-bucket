# kb-tools (knowledge-bucket) — 全体計画（長期方針）

計画確認日: 2026-12-20。基準: knowledge-bucket default commit `faf4842`。
文書の役割: この文書は kb-tools の**全体計画（長期計画）の正本**。到達点・現状の証拠・依存・段階と進む条件を管理する。
短期の順序・直近の成果・Plan ID の対応表は [ORDER.md](../ORDER.md)、実行用の分解は [docs/MILESTONES.md](MILESTONES.md)、現在の標的の原文は [docs/GOAL.md](GOAL.md)。
作成: 2026-10-24（owner 指示 OI-20261024-28。2026-12-20 OI-20261220-452 で旧 `ORDER.md`（長期計画）から段階・到達点・依存・出口条件を移行）。

## 目的と変更してはいけない条件

- 目的: [SYSTEM_CONSTITUTION.md](../SYSTEM_CONSTITUTION.md) が不変の設計原則と究極ゴール（変更不可）。本計画はそれを段階に落とした実現手順にすぎず、憲法に矛盾する段階は作らない。
- 保護制約・権限: [docs/GOVERNANCE.md](GOVERNANCE.md) が上位制約（完全プライベート・外部共有ゼロ・PyPI 公開禁止・計画経由のみ機能追加）。全段階はこの制約内で完結し、進行判定もリポ内証拠（テスト・run ログ）で行う。
- 責務境界: 基準 4（外部 fine-tune）の学習実行は owner（jinno）が手元で行う。kb 側は `kb finetune submit` のジョブ記録まで。`--real-llm` 経路は外部 LLM プロキシ（ai-hub-agent-proxy 等）に依存し、CI は LLM 経路 skip の smoke のみ。
- 事業参照: Task Packet に許可済み事業参照がないため、本計画はリポの既存目的（[docs/GOAL.md](GOAL.md)「現在の標的」）へ接続する。Plan ID と許可済み参照の対応表は [ORDER.md](../ORDER.md)「事業ゴールと計画IDの対応」が正本。許可済み参照が供給された時点でそのID列だけを更新する。
- [PURPOSE.md](../PURPOSE.md) は構想期の文書で、現在の Python 実装（`src/kb` / pytest / ruff）と技術スタックが乖離している。全面更新は owner 作業とし、本計画では到達点の根拠に使わない。

## 到達点（2026-12-11 時点、HEAD e3656d9）

- v0.2.0（内部リリース、[CHANGELOG.md](../CHANGELOG.md) 2026-06-16）: フィードバックループ基盤（Phase 13-15）が実装済み — `kb models` / `kb finetune prepare,submit` / `kb evaluate`（4 指標 + LLM judge）/ `kb improve run`（採用判定 + run ログ）。
- テスト: MS-002 完了（commit 12c7dc38、2026-12-11）で `examples/demo-bucket/` の 18 fixture が git 追跡され、`tests/test_demo.py` 15 件を含め `python -m pytest tests/ -q` が green。
- CI: `.github/workflows/tests.yml` に test（ruff + pytest、Python 3.11-3.13）/ demo-smoke / install-smoke を保持。
- Git: GOVERNANCE 準拠（release.yml は削除済み、公開経路なし）。標準 commit guard（`tools/commit_guard.py` + `COMMIT_GUARD.json`）導入済み。

## 現状との差（ギャップ）

1. **実 corpus でのループ実走がゼロ**: GOAL.md 完了基準 1-7 のうち基準 1（`bin/build-self-corpus.sh`）と基準 7（`bin/self-dogfood.sh`）が未作成（`bin/` ディレクトリ自体が不在）。[docs/FEEDBACK_LOOP.md](FEEDBACK_LOOP.md) §11 に実 run の `run_id` 記録なし（現状はモックテストと demo のみ）。

旧ギャップ「demo-bucket サンプル doc 未追跡」は MS-002 で解消済み（2026-12-11）。

つまり「基盤は完成・demo 証跡も回復、実走は未着手」が現在位置。

## 段階と進む条件

|段階|利用者が得る成果|必要な証拠|未達原因・依存|次の実行波に進む条件|
|---|---|---|---|---|
|第1段階 — 自己 corpus でループ 1 サイクル完走（Plan `PLAN-SELF-LOOP-1`、MS-003〜MS-009）|kb-tools 自身の corpus で `kb init` → analyze → sft → 外部 fine-tune → evaluate → improve を 1 サイクル実走できる|GOAL.md 完了基準 1-7 がすべて確認コマンドで検証でき、§11 に `run_id` 付きの実 run 記録が存在すること|`bin/build-self-corpus.sh` 未作成。基準 4 は owner（jinno）の学習実行待ち|第1段階の出口条件（下記）を満たすこと|
|第2段階 — 2 周目 dogfooding（Plan `PLAN-DOGFOOD-2`、MS-010）|1 周目採用モデルをベースに 2 周連続で `concept_jaccard_mean` 改善を e2e 証明|2 周目の evaluate レポートと improve ログ（run_id 2 件）で指標が連続改善していること|第1段階（MS-008, MS-009）の完走|1 周目完走後|
|標的達成後 — corpus 拡大・規模化・Web UI 刷新（Plan `PLAN-EXPAND-LATER`、MS-011〜MS-013）|corpus 拡大・16 shard 規模化・ローカル Web UI での dogfooding 履歴追跡|各 MS の Acceptance（着手条件成立時に分解）|着手条件未成立（GOAL.md「標的達成後」表のとおり）|corpus が質・量ともに不足してきた時 / ユーザー規模が要件を満たしたら / CLI ログで iteration 履歴を追うのが辛くなった時|

## 依存

- 基準 4（外部 fine-tune）は jinno が手元で学習を実行する前提（GOAL.md 範囲外: 自動 fine-tune はしない）。kb 側は `kb finetune submit` のジョブ記録まで。
- `--real-llm` 経路は外部 LLM プロキシ（ai-hub-agent-proxy 等）に依存。CI は LLM 経路 skip の smoke のみ。
- 外部公開は一切行わない（GOVERNANCE.md）。計画進行の判定はリポ内証拠のみで行う。

## 出口条件

- 第 1 段階（現在の標的）: GOAL.md 完了基準 1-7 がすべて確認コマンドで検証でき、§11 に `run_id` 付きの実 run 記録が存在すること。
- 第 2 段階: 2 周連続で `concept_jaccard_mean` 改善を e2e 証明。
- 全段階共通: `python -m pytest tests/ -q` green・`ruff check src/ tests/` clean を維持。

## 計画の再評価条件

- 上流ID/revision/承認状態の変化、所有者の目的・制約変更、受入の完了または失敗、計画スコープ内の前提を崩す新証拠、共通契約変更、リンク欠落・重複の検出。
- 計画キー（[ORDER.md](../ORDER.md) の Plan ID 表 + [docs/MILESTONES.md](MILESTONES.md) の Work ID）と受入証拠が有効で、対象範囲に差分がなければ全体を再分析せず、影響する段階と依存 Work だけを更新する。

## 更新ルール

- 段階レベルの計画変更時のみ本文件を更新する。マイルストーンの状態変更は [docs/MILESTONES.md](MILESTONES.md)、短期の順序・直近の成果は [ORDER.md](../ORDER.md) で行う。
- 達成記録は git log と [docs/FEEDBACK_LOOP.md](FEEDBACK_LOOP.md) §11 に置き、本文件の「到達点」は要約として維持する。
- 本文件を変更したら `REPO_METADATA.json` の `long_term.source_hash` / `updated_at` を更新する。