# 要望 → ゴール → 要件 → 納品を1本の線でつなぐ

> 正本: awake-infra `templates/agents-rules/requirements.md`（2026-11-18・DECISIONS 同日・設計 awake-infra `docs/plans/2026-11-18-requirements-line-design.md`）。
> 読むとき: お客様の案件で、新しい機能・作り直し・追加の依頼を受けた時、見積や提案の前、実装の前、見本を本人に見せる前・納品の前。社内だけの小さな直しには使わない。

- 正本は、その案件の repo の `docs/REQUIREMENTS.md` の1ファイル。会話・LINE・議事録の要望は、ここへ写した物だけを「受けた」と数える。
- 中身は4つの表: ゴール（測る物・今の値・目標・納品後の値）／要望（原文そのまま・出典・扱い＝採る・見送る・保留・未決・つながる要件）／要件（何ができれば済みか・元・確かめ方・段階・状態・証拠）／未決の問い。
- 個人名・電話・メールアドレス・鍵は書かない（役割で書く）。
- 門は2つ。手元では skill `requirements` が手順とひな形を持つ:
  - 着手の門（見積・提案・実装の前）: `node ~/.claude/skills/requirements/scripts/req-check.mjs docs/REQUIREMENTS.md --gate start`
  - 納品の門（見本を見せる前・本番の前）: 同じ道具に `--gate delivery [--stage <段階>]`
- `docs/REQUIREMENTS.md` のある repo では、手元のフック `requirements-gate.sh` が、本番への反映と PR のマージの前に着手の門を流す（外れていれば止まる）。
- 点検を通すために、要望を消す・「見送る」に書き替える・確かめ方を弱める、をしない。変える時は「変更の記録」に、誰の言葉で変わったかを書く。
- お客様へ聞く事は、文案まで作って本人待ち（外への送信は本人が決める）。聞くのは1回にまとめる。
- クラウドの会話（`~/.claude` が無い）では、道具を awake-infra `templates/global-skills/requirements/scripts/req-check.mjs` から取って使う。取れない時は、上の表のつながりを目で確かめ、確かめ方を報告に書く。
