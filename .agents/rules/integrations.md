# 連携・ナレッジ規律

> 正本: awake-infra `templates/agents-rules/integrations.md`（AGENTS.md v4 で節本文をここへ分離・2026-09-16）。
> 読むとき: 外部連携を追加・変更するとき、PJ の方向性やスタックを変えるとき。常時守る要点は AGENTS.md の表に 1 行で載っている。

- 連携（n8n / Hermes / 外部API 等）は会話の口約束で終わらせず、必ずファイル（awake-infra `integrations/`）に
  固定してから実装する。
- PJ の方向性・スコープ・技術スタックを変えたら、awake-infra `integrations/projects.json` の該当 project の
  `knowledge`（`topics` / `focus` / `updated`）を同じ変更で更新して commit する。新規 PJ 追加時も同時に書く。
