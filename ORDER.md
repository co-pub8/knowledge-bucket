# 短期計画 — kb-tools (knowledge-bucket)

> 長期アウトカム・依存・証拠の正本は [docs/GOAL_LONG_TERM.md](docs/GOAL_LONG_TERM.md)。
> この文書は現在の優先順・制約・Plan ID を示す。Work 状態は [docs/MILESTONES.md](docs/MILESTONES.md)、現在の一手は [docs/GOAL.md](docs/GOAL.md) が正本。
> 更新: 2026-12-21。既存 Plan ID と owner 指示 OI-20261024-28 を維持。

## 現在の短期アウトカム

- Plan ID: PLAN-SELF-LOOP-1
- Outcome: kb-tools 自身の corpus で、ingest、分析、SFT、外部 fine-tune 済みモデルの登録、評価、improve を経る 1 サイクルを完走し、実 run の run_id と結果を FEEDBACK_LOOP.md §11 に残す。
- Current Work: SELF-CORPUS-001（MS-003）。[docs/GOAL.md](docs/GOAL.md) の唯一の Next Action と [docs/MILESTONES.md](docs/MILESTONES.md) の ready Work を維持する。
- Acceptance: 完了条件の正本は [docs/GOAL.md](docs/GOAL.md) の 1–7、各 Work の確認手順と Evidence は [docs/MILESTONES.md](docs/MILESTONES.md)。

## 優先順

1. PLAN-SELF-LOOP-1: 現在の active goal。MS-003 の SELF-CORPUS-001 から進める。
2. PLAN-DOGFOOD-2: PLAN-SELF-LOOP-1 の受入後、2 周連続の改善証明へ進む。
3. PLAN-EXPAND-LATER: corpus 拡大・規模化・Web UI は [docs/GOAL_LONG_TERM.md](docs/GOAL_LONG_TERM.md) の条件成立後にだけ具体化する。

## 制約

- 完全プライベート運用、外部共有ゼロ、PyPI と公開 release の禁止を [docs/GOVERNANCE.md](docs/GOVERNANCE.md) に従って維持する。
- 自動 fine-tune は行わない。owner による外部学習が必要な段階では MS-006 に待機条件を残す。
- real-LLM 経路は既存 proxy に依存する。CI smoke は LLM 経路を skip する。
- Work の受入と状態は MILESTONES に記録する。受入が済んだら同じ公開 revision で GOAL のポインタを次の actionable Work に移す。

## 再評価

長期アウトカムの依存・Evidence・改訂条件は [docs/GOAL_LONG_TERM.md](docs/GOAL_LONG_TERM.md) を参照する。短期優先順を変えるのは、現 Work の受入、目的・制約の変更、前提を変える新しい証拠、または適用 Contracts の変更が確認された時とする。
