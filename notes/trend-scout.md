# trend-scout 調査メモ（2026-12-28 JST 実行）

- 対象期間: 前回レポート（2026-12-25 JST 朝）以降〜今回（12/25〜12/28）
- 参照: CLAUDE.md、backlog.md、reports/2026-12-25.md

## 結論: 新規 0 件

年末で、確認した一次情報の確認先はどれも 12/25 以降の新しいリリースや告知がなかった。無理に埋めず、新規候補は出さない。

## 既出の更新

なし。既出候補に関わる一次情報は、どれも前回レポートの時点から動いていない。

- Claude Code: 最新は v2.1.358（12/24）のままで、前回反映済み。docs changelog の先頭も 2.1.358 → 2.1.357 → 2.1.356（後の 2 つは "Bug fixes and reliability improvements" のみ）
- claude.com/changelog: 最新は 12/22「Projects can now message each other」のまま（前回レポートの時点と同じ）
- Backlog MCP Server: v0.26.1（12/24）のままで、前回反映済み
- Flutter: stable 3.50.4（2026-12-21T22:22Z、Dart 3.14.4）/ beta 3.52.0-0.2.pre（12/19）のまま
- runner-images: Announcement ラベルで 12/23 以降に作られた issue はない（最新は #15557 の 12/18）。#15552・#15557（2027-01-04 開始予定）は Open のまま

## 変化なしを確認した確認先（一次情報、実際に取得したもの）

| 確認先 | 最新 | 12/25 以降の変化 |
|---|---|---|
| https://github.com/anthropics/claude-code/releases | v2.1.358（12/24） | なし |
| https://code.claude.com/docs/en/changelog | 2.1.358（December 24, 2026） | なし（先頭 10 万字のみ取得） |
| https://claude.com/changelog | 12/22 の項目 | なし |
| https://github.com/anthropics/claude-code-action/releases | v1.0.298（12/12） | なし |
| https://github.com/cli/cli/releases | v2.108.0（12/16） | なし |
| https://github.com/nulab/backlog-mcp-server/releases | v0.26.1（12/24） | なし |
| https://github.com/github/github-mcp-server/releases | v2.4.2（12/22） | なし |
| https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json | stable 3.50.4 / beta 3.52.0-0.2.pre | なし（先頭 10 万字のみ取得） |
| https://github.com/microsoft/vscode/releases | 1.151.1（12/19） | なし |
| https://github.com/firebase/firebase-tools/releases | v16.0.1（12/17） | なし |
| https://github.com/google-gemini/gemini-cli/releases | stable v0.74.1（12/17）、最新の nightly は 12/18 | なし |
| https://github.com/actions/runner-images/issues?q=is%3Aissue+label%3AAnnouncement+sort%3Acreated-desc | #15557（12/18 作成） | なし |

## 参考: 期間外で、検索結果の要約でしか見ていないもの（候補にしない）

一次情報の本文を取得できていないので、根拠に使わないこと。

- Google Workspace の 12/18 週次まとめ（検索の要約のみ）: 対象の Workspace 顧客が、既存の Workspace アカウントで Google Antigravity を使えるようになる、Gemini Helium が Gemini アプリと Docs / Sheets / Slides / Apps Script の一部に来る、とある。backlog に載っていない。ただし期間外（12/18）で、workspaceupdates.googleblog.com は今回も ENOTFOUND。backlog の保留「Gemini agent と minis」の再調査と合わせて、一次情報が読めるときに確認する価値はある（推測）。
  - 検索で出た URL（取得失敗）: https://workspaceupdates.googleblog.com/2026/12/weekly-recap-12-18-2026.html
- GitHub Copilot code review（検索の要約のみ）: 請求先を選んでいない組織は、メンバーの code review が 2026-12-30 から組織に請求される、既定の effort が 2027-01-14 に Adaptive になる、とある。期間外で、社内は Claude 中心。社内の org で Copilot code review を使っている場合に限り、周知 1 行の候補になる（推測）。github.blog は ENOTFOUND で未確認。

## 取得できなかった URL

- https://workspaceupdates.googleblog.com/2026/12/weekly-recap-12-18-2026.html → ENOTFOUND
- https://workspaceupdates.googleblog.com/ → ENOTFOUND
- https://github.blog/changelog/month/12-2026/ → ENOTFOUND
- https://support.claude.com/en/articles/12138966-release-notes → 302 で https://claude.com/changelog にリダイレクト（リダイレクト先は取得済み）
- 前回まで ENOTFOUND が続いていたので試していないホスト: blog.google、workspace.google.com、vercel.com、docs.cloud.google.com、code.visualstudio.com、devblogs.microsoft.com、docs.github.com、dart.dev、firebase.google.com、nulab.com
  - ENOTFOUND はセッションのネットワーク許可外の可能性がある。workspaceupdates.googleblog.com と github.blog を許可すれば、上の参考 2 件を一次情報で確認できる

## 運用メモ

- 今回も、ツールを呼ぶたびに PostToolUse フックのエラーが出た（`/root/.claude/hooks/wf-collector.py` が見つからない、`base64: invalid input`）。調査には影響していない。
