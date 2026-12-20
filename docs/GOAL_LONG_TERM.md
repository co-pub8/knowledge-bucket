# 長期計画 — kb-tools (knowledge-bucket)

> 本文の正本はこの文書。短期の優先順は [ORDER.md](../ORDER.md)、現在の標的は [GOAL.md](GOAL.md)、実行用分解と受入証拠は [MILESTONES.md](MILESTONES.md)。
> 初版: 2026-10-24（owner 指示 OI-20261024-28）。長期計画の正本と短期計画を分けた更新: 2026-12-21。

## 目的と境界

[SYSTEM_CONSTITUTION.md](../SYSTEM_CONSTITUTION.md) の不変原則に従い、知識資産を不変ID付き Markdown 正本として Git に保存し、検索・概念グラフ等の派生物を再生成可能なキャッシュとして維持する。

[GOVERNANCE.md](GOVERNANCE.md) に従い、完全プライベート運用、外部共有ゼロ、PyPI・公開 release 禁止を維持する。新機能は [GOAL.md](GOAL.md) の標的と受入条件に沿って進める。現在の実装は [pyproject.toml](../pyproject.toml) が示す Python / src layout / pytest 構成であり、構想期の [PURPOSE.md](../PURPOSE.md) にある初期 TypeScript 環境整備は現行の次作業として扱わない。

## 長期アウトカム

### PLAN-SELF-LOOP-1 — 自己 corpus のフィードバックループ 1 サイクル

- Outcome: kb-tools 自身の corpus で ingest から評価・採用判定までを 1 サイクル実行し、実 run の結果を [FEEDBACK_LOOP.md](FEEDBACK_LOOP.md) §11 に run_id 付きで残す。
- Status: active。MS-001 と MS-002 の基盤は達成済みで、その根拠は [MILESTONES.md](MILESTONES.md) にある。実 corpus の run は未開始。現行の作業は MS-003 の Work SELF-CORPUS-001 で、唯一の実行ポインタは [GOAL.md](GOAL.md) に置く。
- Dependencies: MS-003 から MS-009 を順に進める。fine-tune の実学習は owner が外部で行い、自動 fine-tune はしない。real-LLM 経路は既存の外部 proxy に依存する。
- Evidence: MS-001 と MS-002 の完了根拠・コマンドは [MILESTONES.md](MILESTONES.md) に保持する。割当 baseline faf4842d2724c52e31991f1e18598239e766c200 には bin/build-self-corpus.sh がなく、[FEEDBACK_LOOP.md](FEEDBACK_LOOP.md) §11 に実 run_id がない。
- Exit: GOAL.md の完了基準 1–7 が検証され、§11 に同一 run の run_id と結果が記録される。

### PLAN-DOGFOOD-2 — 2 周連続改善の e2e 証明

- Outcome: 1 周目で採用されたモデルを基に次の fine-tune / evaluate / improve を行い、concept_jaccard_mean が 2 周連続で改善することを実 run の証拠で示す。
- Dependency: PLAN-SELF-LOOP-1 の受入完了。実行分解は MS-010。
- Evidence: 2 周分の evaluate レポートと improve の run_id を MILESTONES および [FEEDBACK_LOOP.md](FEEDBACK_LOOP.md) §11 から参照する。現時点では pending。
- Exit: 2 周のレポートとログから連続改善が再確認できる。

### PLAN-EXPAND-LATER — corpus 拡大・規模化・Web UI

- Outcome: 実際の利用条件が成立した場合に限り corpus を拡張し、必要な規模に対応し、CLI で不足する利用体験だけを補う。
- Dependencies and switch conditions: corpus の質・量が不足した時に追加ソースを定義する。利用者規模が要件を満たした時に規模化を具体化する。CLI の iteration 履歴確認が困難になった時に Web UI を再評価する。
- Evidence: 条件成立の記録、対象データ量、負荷確認、利用上の不足をその時点の MILESTONES に残す。現時点では着手条件未成立。
- Exit: 各着手時に具体的受入条件を定め、GOVERNANCE の範囲内で確認する。

## 計画IDと認可済み参照

| Plan ID | Task / Receipt Ref | Outcome | Scope |
|---|---|---|---|
| PLAN-SELF-LOOP-1 | OI-20261024-28 | 自己 corpus の 1 サイクル（MS-003〜MS-009） | bin、src/kb、FEEDBACK_LOOP §11、tests、CI workflow |
| PLAN-DOGFOOD-2 | OI-20261024-28 | 2 周連続改善の証明（MS-010） | src/kb、FEEDBACK_LOOP §11 |
| PLAN-EXPAND-LATER | OI-20261024-28 | 着手条件成立後の拡張（MS-011〜MS-013） | corpus sources、src/kb、Web UI |

Business ID、Goal ID@Revision、Business Activity ID は許可済み Task Packet に含まれないため none とする。Plan ID は安定キーとして維持し、別台帳や内容 hash は作らない。

## 改訂条件

上流 ID・revision・承認状態、owner の目的・制約、受入結果、計画の前提を変える新証拠、適用 Contracts、またはリンク・計画 ID の欠落や重複が変化した時に再評価する。完了済み証拠は MILESTONES と FEEDBACK_LOOP.md に保持し、長期目標は一時的な current goal の完了だけを理由に削除しない。
