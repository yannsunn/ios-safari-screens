# インフラ原則

> 正本: awake-infra `templates/agents-rules/infra.md`（AGENTS.md v4 で節本文をここへ分離・2026-09-16）。
> 読むとき: 本番経路・監視・通知を新設・変更するとき。常時守る要点は AGENTS.md の表に 1 行で載っている。

- **新規の**本番経路（量産パイプライン等）は自宅PC・自宅回線に依存させず、VPS / マネージドサービスで完結させる
  （DECISIONS 2026-08-20）。既存の自宅機稼働基盤（litellm / Ollama / Hermes 等）は確定済みアーキテクチャであり、
  この原則を理由に再設計を提案しない（絶対ルール1）。移すかどうかは DECISIONS への追記で決める。
- 監視・検知結果は journal 止まりにせず、既存の通知経路（Discord/Slack/Telegram）へ配線する。
