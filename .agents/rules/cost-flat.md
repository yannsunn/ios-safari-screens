# コスト一定原則（cost-flat）

> 正本: awake-infra `templates/agents-rules/cost-flat.md`（AGENTS.md v4 で節本文をここへ分離・2026-09-16）。
> 読むとき: LLM の経路・fallback・コストを設計するとき。常時守る要点は AGENTS.md の表に 1 行で載っている。

- LLM は「**ローカル → サブスク定額 → 従量API（上限ガード付き・最小限）**」の順。metered は既定で経路から排除する。
- 読取/探索/要約はローカル軽量、計画/設計は上位モデル、実装は Codex 等へ委譲。「読むだけ」に高価なモデルを使わない。
  分類/日次バッチの primary は**サブスク定額（Luna）+ local fallback**（DECISIONS 2026-07-23。local primary は実負荷で
  timeout 全滅の実測記録あり — 戻さない）。
- primaryの認証は更新方法・失効検知・復旧手順を定義する。APIキーやサブスク認証が失効しないとは仮定しない。秘密情報は1Password参照を維持し、本人のログインが必要な場合は明示する。
- fallbackを定義し「無料 or 定額」を優先する。401/403・課金・安全拒否では停止して報告し、fallbackで回避しない。
- Codexの契約内利用枠とAPI従量料金は別管理。モデル対応だけを根拠に利用枠・費用・認証済みを推定しない。
