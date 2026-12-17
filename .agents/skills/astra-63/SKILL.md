---
name: astra-63
description: どのプロジェクトでも、作業を始める時・再開する時・実装／見直し／調べ／数字の確かめ／文案の見直しを行う時に使う。GPT-6.3 Astra（gpt-6.3-astra）に必ず頼む決まりと、その頼み方・確かめ方・頼めない時の扱い。Codex やモデルの選び方が話に出た時も使う。
---

# astra-63 — GPT-6.3 Astra を必ず使う（全プロジェクト共通）

## 決まり（本人の言葉）
- 2026-12-16「必ずアストラ 6.3 を使いましょう。」
- 2026-12-17「6.3アストラを必ず使うことをスキルにして全てのプロジェクトへ引き継ぎ」「6.3アストラに頼みながらそれぞれ漏れなくお願い」「6.3アストラと連携を取りながら」
- 各プロジェクトは 12-17 に GPT-6.3 Astra へ引き継ぐ予定（引継ぎメモは awake-infra の `docs/handoff-*-astra-20261217.md`）。

## Claude の会話がすること
1. 作業の始めに「Astra に頼む部分」を決めて、返事の冒頭に1行で書く（実装・見直し・調べ・数字の確かめ・文案の見直しは原則すべて頼む）。Claude は宛先・判断の確かめと本人への報告を受け持つ。
2. 頼む入口は awake-infra の `scripts/codex-sub/codex-sub.mjs` だけ（デスクトップ PC＝`~/awake/internal/awake-infra`・ノート PC＝`~/projects/awake-infra`）。
   - 実装: `node <awake-infra>/scripts/codex-sub/codex-sub.mjs impl --cwd <未コミット0の worktree> --prompt-file <依頼書.md>`
   - 見直し: `... review`（重要な変更は `review --critical`）
   - 3つとも `gpt-6.3-astra`（`scripts/codex-sub/common.mjs` の `PURPOSES` が正・DECISIONS 2026-12-16）。
3. 確かめる: 実行の記録 `~/.local/state/codex-sub/jobs/<job>.json` の `model` が `gpt-6.3-astra`。違ったら結果を使わず止めて報告する。
4. Astra の差分と指摘は Claude が全部読み、試験は呼んだ側が動かしてから commit する。指摘は反映してから報告する。
5. 報告に1行: 何を Astra に頼んだか（ジョブ番号）。頼まなかった時はその理由。

## Codex（Astra）自身がこれを読んだ時
- 自分が `gpt-6.3-astra` で動いているかを確かめる（`~/.codex/config.toml` の `model`・`codex debug models` に `gpt-6.3-astra` があるか・CLI は 0.177.4 以上）。違えば作業を始めずに止めて報告する。

## 頼めない時
- 週の使用率の止める印・未ログイン・時間切れ: 別のモデル（Sol・Luna・6.2）や従量の API へ自分で切り替えない。止まった事と理由を報告し、作業は Claude の手で続けてよい（その旨を報告に書く）。
- repo が `scripts/codex-sub/repos.json`（見直し）・`impl-repos.json`（実装）に無い（主にお客様の PJ）: その repo のコードとデータは Astra に渡さない（写して頼むのも不可）。例外は公開済みの音のファイルを awake-infra の使い捨ての worktree で聞かせる形だけ（DECISIONS 2026-12-16 sns-console の件）。一覧へ足すのは、本人がその repo を名指しで「Codex に渡してよい」と言った時だけ＝awake-infra の受信箱へ本人の言葉を添えて頼む（本人 12-14「本人の情報は Claude と GPT に共有」は本人の情報の話で、お客様のデータは含まない・DECISIONS 2026-12-17）。

## 変えない物
- 鍵・支払い・お客様への送信・本番 DB・削除・本番反映は今までどおり本人の承認ごと。Astra に鍵や発注の権限を渡さない。
- 定時の自動の経路（アダプター :11500・LiteLLM・Hermes・company-portal の API クレジットの処理）は、この skill の対象外。切り替えは awake-infra が経路ごとに実測してから決める（`.agents/rules/model-tags.md`）。
