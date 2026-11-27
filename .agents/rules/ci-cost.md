# CI（GitHub Actions）の費用

> 正本: awake-infra `templates/agents-rules/ci-cost.md`（DECISIONS 2026-09-23）。
> 読むとき: workflow を追加・変更するとき、PR を作るとき、テストを CI で流すとき。

- 目標: 全 repo 合計で GitHub Actions の無料枠（月3,000分）内、超過請求 $0。2026-05〜09 は毎月超過（計 $209）した。
  原因は「PR の本数 × 重いテスト × 同じ検査の二重実行 × やり直し」。
- 重いテスト（E2E 等）は**先に手元で流す**（ローカル実行は $0）。CI の重い検査は**マージ直前の1回**だけにする。
- **1タスク＝1 PR**。作業中は draft にし、push はまとめる。小さな修正を PR に分けすぎない。
- 同じ検査を二度走らせない。PR で通した変更を、マージ後の main/master への push で再実行しない
  （squash マージの件名末尾 `(#番号)` で push 時の job を skip する等）。push に branch 指定の無い workflow を作らない。
- 必須チェックの job を `if:` で skip しない（skip は成功扱いになり素通りする）。走らせない場合は即失敗させて理由を出す。
- 定期実行（schedule）を足すときは、理由・頻度・1回の分数を awake-infra `docs/reviews/2026-09-23-gha-schedule-ledger.md` に書く。
- macOS ランナーは Linux の約10倍の単価。既定値や自動実行で macOS を起動しない。
- 使用量は請求 API（`gh api /users/yannsunn/settings/billing/usage?year=Y&month=M`、`user` スコープ）で repo 別に確認する。

## Vercel のビルド（DECISIONS 2026-10-20）

- Vercel は1回のデプロイごとに「分単位の切り上げ × コア数」で課金する。standard は4コアで、Ignored Build Step で飛ばした回も 1分×4 = 4 CPU 分かかる。
- **main/master への push は作業の区切りでまとめる**（目安: 1作業＝1 push）。小さな commit ごとに push しない。文書だけの commit を単独で push しない。
- プレビューはコミットのメッセージに `[preview]` がある時だけ作られる。見せる必要がある時だけ付ける。
- 新しいプロジェクトの Ignored Build Step は先頭に `[ $VERCEL_ENV = preview ]&&! git log -1|grep -qF \[preview]&&exit 0;` を入れる（256文字まで）。
