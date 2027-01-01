# trend-scout 調査メモ（2027-01-01 JST 実行）

- 対象期間: 前回レポート（reports/2026-12-31.md、12/31 朝 JST）以降〜今回（2027-01-01 09:10 JST）
- 参照: CLAUDE.md、backlog.md、reports/2026-12-31.md、前回の notes/trend-scout.md

## 結論: 新規 0 件

年末年始で、主な確認先にはどれも 12/31〜1/1 の stable リリースや新しい告知がなかった。新規候補は出さない（無理に埋めない）。
期間内に動いたのは dev / canary / nightly の版だけだった。
- Dart 3.15.0-315〜317.0.dev（317 は 2027-01-01 付け）
- Next.js v16.6.0-canary.42（12/31）
- Gemini CLI v0.76.0-nightly.20261230（GitHub 上は 12/31 公開）

どれも本番では使わない版なので、勉強会の軸にならない。

## 既出の更新

- **実質なし。** backlog の各候補に関わる一次情報で、12/31 以降に点やメモが変わるものは見つからなかった。
- runner-images（次点「ランナーイメージ」）:
  - #15552（.NET 9 削除）: Open とみられる（取得ページに Closed 表示なし、"Todo" ラベル）。コメントなし。本文は "The rollout is planned to start on January 4, 2027." のまま。
  - #15557（MSYS2 の既定が UCRT64 に）: Open とみられる（Closed 表示なし）。コメントなし（👍 が 1 件だけ）。"Image deployment will start on January 4, 2027 and will take 2-3 days." のまま。
  - #15606（WS2022 の PostgreSQL 14→17）: Open、コメントなし。"Image deployment will start on January 25, 2027 and will take 2-3 days." のまま。
  - Announcement ラベルの新しい issue はない（最新は #15606、12/28 作成）。
  - **1/4（月）開始予定は変わっていない。** 注意: 取得ツールの要約には「Open」と明記されておらず、Closed 表示がないことから Open と判断した。
- Claude Code: v2.1.358（12/24）のまま。npm dist-tags は stable 2.1.352 / latest 2.1.358 / next 2.1.358 で変わらない。TOP2 の「2.1.352 に固定」の前提は崩れていない。
- claude.com/changelog: 最新は 12/22「Projects can now message each other」のまま。advisor 停止（1/5）と auto mode（2/16）に関する新しい項目はない。

## 変化なしを確認した確認先（一次情報、実際に取得したもの）

| 確認先 | 最新 | 12/31 以降の変化 |
|---|---|---|
| https://github.com/anthropics/claude-code/releases | v2.1.358（12/24） | なし |
| https://code.claude.com/docs/en/changelog | 2.1.358（December 24, 2026） | なし（先頭 10 万字のみ取得） |
| https://registry.npmjs.org/-/package/@anthropic-ai/claude-code/dist-tags | stable 2.1.352 / latest 2.1.358 / next 2.1.358 | なし |
| https://claude.com/changelog | 12/22「Projects can now message each other」 | なし |
| https://github.com/anthropics/claude-code-action/releases | v1.0.298（12/12） | なし |
| https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json | stable 3.50.4（2026-12-21T22:22Z）/ beta 3.52.0-0.2.pre（12/19） | なし（先頭 10 万字のみ取得） |
| https://github.com/dart-lang/sdk/tags | 3.15.0-317.0.dev（2027-01-01） | dev タグのみ。stable / beta のタグは 1 ページ目になし |
| https://github.com/cli/cli/releases | v2.108.0（12/16） | なし |
| https://github.com/github/github-mcp-server/releases | v2.4.2（12/22） | なし |
| https://github.com/nulab/backlog-mcp-server/releases | v0.26.1（12/24） | なし |
| https://github.com/firebase/firebase-tools/releases | v16.0.1（12/17） | なし |
| https://github.com/microsoft/vscode/releases | 1.151.1（12/19） | なし |
| https://github.com/google-gemini/gemini-cli/releases | stable v0.74.1（12/17）、preview v0.75.0-preview.1（12/17）、nightly v0.76.0-nightly.20261230（12/31） | nightly のみ |
| https://github.com/microsoft/TypeScript/releases | 7.1.2（12/17） | なし |
| https://github.com/vitejs/vite/releases | v8.4.6（12/24、Latest）、v8.5.0-beta.0（12/24） | なし |
| https://github.com/vercel/next.js/releases | v16.6.0-canary.42（12/31） | canary のみ。1 ページ目に stable なし |
| https://github.com/actions/runner-images/issues?q=is%3Aissue+label%3AAnnouncement+sort%3Acreated-desc | #15606（12/28 作成）が最新 | なし |
| https://github.com/actions/runner-images/issues/15552 ・ /15557 ・ /15606 | 3 件ともコメントなし、日程も変わらず | なし |

## 参考: 検索で見たが候補にしないもの

- 「developer tools release announced January 1 2027」で WebSearch した。1/1 付けのリリースは見つからなかった。
  - 出てきたのは、11 月のまとめ記事に載っていた Azure AI Gateway の有料課金が 2027-01-01 に始まる話だけだった。二次情報で、しかもリリースではなく課金の変更。社内の主なツールでもないので候補にしない。

## 取得できなかった URL

- 今回は 403 や ENOTFOUND になった URL はない（試したものはすべて取得できた）。
- 一部だけ取得したもの（必要な部分は読めている）:
  - https://code.claude.com/docs/en/changelog （先頭 10 万字）
  - https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json （先頭 10 万字）
  - https://github.com/dart-lang/sdk/tags （1 ページ目のみ）
  - https://github.com/vercel/next.js/releases （1 ページ目のみ）
- ENOTFOUND が続いているため今回は試していないホスト: androidstudio.googleblog.com、workspaceupdates.googleblog.com、github.blog、firebase.google.com、blog.google、workspace.google.com、vercel.com、docs.cloud.google.com、code.visualstudio.com、devblogs.microsoft.com、docs.github.com、dart.dev、nulab.com、backlog.com、help-center.backlog.com

## 運用メモ

- 今回も、ツールを呼ぶたびに PostToolUse フックのエラーが出た（`/root/.claude/hooks/wf-collector.py` が見つからない、`base64: invalid input`）。調査には影響していない。
