# モデルタグ統一規約（silent 廃止対策・DECISIONS 2026-07-10 / 2026-07-15 / 2026-07-23 / 2026-09-24 / 2026-09-30）

> 正本: awake-infra `templates/agents-rules/model-tags.md`（AGENTS.md v4 で節本文をここへ分離・2026-09-16）。
> 読むとき: LLM のモデル名・タグを指定・変更するとき。常時守る要点は AGENTS.md の表に 1 行で載っている。

| 用途 | 使うタグ | 禁止 |
| --- | --- | --- |
| Gemini(text) | `gemini-flash-latest`（エイリアス＝版廃止で壊れない） | pin版（廃止で 404） |
| 画像 | GPT Image 2.6（`gpt-image-2.6-sunburst`=細部・編集の一貫性 / `gpt-image-2.6-flare`=速い・2026-11-06 に 2.5 から更新、2.5 は予備）をサブスク経路で使う | Gemini 画像（2026-09 時点で全モデル無料枠なし＝従量）・`gemini-2.5-flash-image`（既存利用者のみ）を無承認で使う |
| Ollama(local) | 実在サイズ明示タグ（`ornith:9b`＝既定・`gemma4:8b`＝longform。DECISIONS 2026-09-23） | `:latest`（VRAMサイズ不定・実体が変わる） |
| Codexアプリ / CLI | 本人指定を優先し、対応一覧・認証方式・利用枠を確認。`gpt-6-astra`を含む利用可能モデルから選ぶ | 無断のモデル変更・従量APIへの切替 |
| Codex の子（`codex-sub`・2026-11-18〜・12-16 更新） | 見直し・重要な見直し（`--critical`）・実装の3つとも `gpt-6.3-astra`（本人 2026-12-16「必ずアストラ 6.3 を使いましょう」）。`scripts/codex-sub/common.mjs` の `PURPOSES` が正。頼み方と頼めない時の扱いは skill `astra-63`（各 repo の `.agents/skills/astra-63/`・12-17）。確かめ方＝実行の記録（`~/.local/state/codex-sub/jobs/<job>.json` の `model`）。経緯: 11-18〜は見直しと実装が `gpt-6.2-sol`、重要な見直しが `gpt-6.2-astra`（11-18 に本人のログイン（Pro）・CLI 0.166.0 で2つとも実行し、記録（`~/.codex-sub/sessions`）のモデル名で確かめた）、12-13 に重要な見直しだけ `gpt-6.3-astra` |
| 既存のLiteLLM / Hermes / cron経路 | サブスク経路の実体は `gpt-6.1-sol`（品質・2026-09-30〜。`gpt-6-sol` は別名として残し中身を 6.1 へ向ける）/ `gpt-6-luna`（大量・分類。6.1 Luna は未提供）。旧名の別名（`gpt-5.4*` 等）は互換のため残し中身を現行へ向ける（DECISIONS 2026-09-24） | `gpt-6-astra` を自動経路に入れる（利用枠の消費大）・従量 API への切替 |
| Claude(Claude Code) | `~/.claude/settings.json` の `model` / `effortLevel` が正（Fable 系＝判断層・DECISIONS 2026-09-01） | 版名を AGENTS/CLAUDE.md に固定・自動経路(LiteLLM/Hermes/cron)から呼ぶ |

- 既存の pin版 / `:latest` は見つけ次第この規約へ寄せる。正本 = awake-infra `DECISIONS.md`（2026-07-10 エントリ）。
  Ollama/GPU 運用の詳細は awake-infra `integrations/local-llm-models.md`。
- 「モデルが廃止された」と前提を置く前に、必ず live curl 等で status を実測してから本番を変える。

## Codexのモデルと実行環境（2026-09-20）

- モデル名・推論強度・接続経路・課金方式を別々に確認する。アプリ/CLIでの利用にLiteLLMを必須としない。既存サーバー経路のAstra対応は別途検証する。
- 本人の指定がなければ利用環境の既定を維持する。固定表を理由にAstraをSolへ戻さず、Astraを理由に全案件を移行しない。
- APIの推論強度は対応仕様で確認する。CodexのUltraはサブエージェントを使う実行モードであり、APIのreasoning.effortにそのまま渡さない。
- API公称コンテキスト上限と各クライアントの実効設定を区別する。機能対応は接続済み・検証済みを意味しない。
- 根拠: https://learn.chatgpt.com/docs/models / https://developers.openai.com/api/docs/models/gpt-6-astra （2026-09-20確認）。

- 対話Codexのモデル・推論強度は実セッションと `~/.codex/config.toml` を確認する。Codexは担当作業を直接実行し、再委譲・並列化は環境の委譲条件に従う。承認・sandboxを迂回しない。
