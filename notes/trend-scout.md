# trend-scout 調査メモ 2026-12-25（JST 朝）

- 対象期間: 前回レポート（reports/2026-12-24.md、12/24 JST 朝）の後、概ね 12/24〜12/25
- 結論: **目立った新ネタなし（新規候補 0 件）**。一次情報で新しく出たのは次の 3 つだけ。
  - Claude Code 2.1.358（12/24）: Windows の auto mode で、Git Bash の `rm` の対象が書かれていない場合の扱いを改善（1 行のみ）
  - Backlog MCP Server v0.26.1（12/24）: 組み込み MCP ツールすべてに表示用タイトルを追加（PR #321）
  - Next.js v16.6.0-canary.35（12/24、pre-release）
- claude.com/changelog の最新は 12/22「Projects can now message each other」のまま（前回までに見送り済み）。

---

## 新規候補

なし。

検討したが候補にしなかったもの:
- **Claude Code 2.1.358（12/24）単独**: 中身は Windows + Git Bash + auto mode の `rm` 判定 1 行のみ。15 分にならない。既出の更新として下に記載。
- **Next.js v16.6.0-canary.35（12/24）**: canary（pre-release）。前回と同じく対象外。
  - https://github.com/vercel/next.js/releases
- **Gemini CLI**: 最新 stable は v0.74.1（12/17）のまま。12/18 以降は nightly / preview のみ（ページ上の最新は v0.76.0-nightly.20261218）。却下済み（11/24）の状況は変わらない。
  - https://github.com/google-gemini/gemini-cli/releases
- **Firebase（Web 検索の結果表示のみ、本文未取得）**: 検索結果の要約では Firebase release notes の最新は 12/18 の Firebase AI Logic の修正（再デプロイ後も関数が secret binding を保持していた件）と 12/17 の CLI v16.0.1。12/24 以降の項目は見当たらない。firebase.google.com は直接取得していない（前回まで ENOTFOUND）ので、これは根拠にしない。
  - 検索結果の URL（未取得）: https://firebase.google.com/support/releases.md

---

## 既出候補の更新

- **Claude Code 2.1.358（12/24）** — TOP3「許可確認との付き合い方」に関係（弱い）:
  - 原文（GitHub Releases と docs changelog で一致）: "Windows: Improved auto mode to check an `rm` in Git Bash whose target isn't written out, such as `cd out && rm -rf *`, instead of asking or refusing"
  - GitHub Releases の表示は「24 Dec, 03:55」（年・タイムゾーンは表示なし）。docs changelog は December 24, 2026。前回レポートの時点では未確認だった版。
  - 影響: Windows + Git Bash + auto mode に限った話。これまでの方針（auto mode の再帰削除ブロック等は想定問答、deny デモに `rm -rf ~` 系を使わない）のまま、想定問答に 1 行足す程度。デモを Windows でやる場合のみ「`cd X && rm -rf *` は 2.1.357 以前なら確認か拒否、2.1.358 以降は auto mode が中身を審査する」と言える（推測ではなく changelog の言い換え。実際にどう判定されるかは未確認）。
  - TOP2（`/code-review`、2.1.352 固定）、次点（VS Code）、Remote Control、`/doctor prompt-audit` などには影響する記載なし。
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.358
  - https://code.claude.com/docs/en/changelog
- **Backlog MCP Server v0.26.1（12/24）** — 保留「Backlog MCP Server を Claude に繋ぐ最小構成と toolset の絞り方」（16）に関係（弱い）:
  - 変更は「feat: add display titles to all built-in MCP tools」（PR #321）の 1 件のみ。
  - 影響: クライアント側でツールの表示名が変わる可能性がある（推測、Claude Code での見え方は未確認）。ツール名（`mcp__backlog__...` の deny 書式に使う名前）が変わるとは書かれていない。点は変わらない見込み。スクショを撮るなら v0.26.1 以上で撮り直す程度。
  - https://github.com/nulab/backlog-mcp-server/releases/tag/v0.26.1
  - https://github.com/nulab/backlog-mcp-server/releases

## 変化なし（確認済み）

- **Flutter**: stable 3.50.4（2026-12-21T22:22Z、Dart 3.14.4）、beta 3.52.0-0.2.pre（12/19）のまま。stable CHANGELOG の先頭も 3.50.4。TOP1 に変化なし。
  - https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json
  - https://raw.githubusercontent.com/flutter/flutter/stable/CHANGELOG.md
- **gh CLI**: v2.108.0（12/16）が Latest のまま。`gh event listen` の保留に変化なし。
  - https://github.com/cli/cli/releases
- **GitHub MCP Server**: v2.4.2（12/22）が Latest のまま。
  - https://github.com/github/github-mcp-server/releases
- **Firebase CLI**: v16.0.1（12/17）が Latest のまま。
  - https://github.com/firebase/firebase-tools/releases
- **GitHub Actions ランナーイメージ**: Announcement ラベルの新しい issue なし（作成日の新しいものは #15557 12/18、#15552 12/17 のまま）。#15456（macOS 15 非推奨）がページ上で 12/22 に Closed と表示（予定の変更かどうかは本文未確認、前回までの扱いは 1 行補足のみなので影響小と推測）。#15566 は既に追跡終了。
  - https://github.com/actions/runner-images/issues?q=is%3Aissue+label%3AAnnouncement+sort%3Acreated-desc
- **VS Code**: 1.151.1（12/19）が Latest のまま。
  - https://github.com/microsoft/vscode/releases
- **claude.com/changelog**: 最新は 12/22「Projects can now message each other」。12/21 の 3D Builds / Duet のモデル選択 / Opus・Sonnet 5.6 関連はいずれも前回以前の期間。
  - https://claude.com/changelog

---

## 取得できなかった URL

- 一部だけ取得（必要な節は取得済み）:
  - https://code.claude.com/docs/en/changelog （先頭 100,000 文字。2.1.358・2.1.357 の節は取得済み）
  - https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json （先頭 100,000 文字。最新の版は取得済み）
  - https://raw.githubusercontent.com/flutter/flutter/stable/CHANGELOG.md （先頭 100,000 文字。先頭節は取得済み）
- 本文未取得（検索結果に出ただけ）: https://firebase.google.com/support/releases.md
- 前回まで ENOTFOUND が続いているため今回は試していない: workspaceupdates.googleblog.com、blog.google、vercel.com、docs.cloud.google.com、github.blog、code.visualstudio.com、devblogs.microsoft.com、docs.github.com、dart.dev、firebase.google.com
- 備考: 今回もツール呼び出しごとに PostToolUse フックのエラー（`/root/.claude/hooks/wf-collector.py` が見つからない、`base64: invalid input`）が出たが、調査には影響なし。
