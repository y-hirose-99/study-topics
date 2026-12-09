# practitioner 調査メモ（2026-12-09 JST 実行）

- 対象期間: reports/2026-12-08.md の後から今回まで（12/8〜12/9）
- 観点: 社内の実務で明日から試せるか。デモを 30 分で準備できるか。参加者の半数以上が触る技術か
- 結論: **新規なし。既出の更新は 5 件。** 新しい一次情報は Claude Code 2.1.340（12/8）と claude.com/changelog の 12/7〜12/8 の項目だけ。Flutter・gh・Backlog MCP・GitHub MCP・runner-images には新しいリリースも告知もない。2.1.340 は修正と挙動変更が中心で、15 分枠の新しい軸になる機能はなかった

---

## 新規候補

**新規なし。** 検討したが候補にしなかったものは末尾の「見送り」に書いた。

---

## 既出候補の更新（Claude Code 2.1.340、12/8）

根拠はすべて https://code.claude.com/docs/en/changelog の 2.1.340 節（2026-12-08）。2.1.338 は今回も見当たらない。

### A. TOP3「許可確認との付き合い方」: デモと説明に影響あり

- **"Changed accept edits mode to ask before every `mv`; headless, background and scheduled runs in that mode now need an allow rule such as `Bash(mv *)`"**
  - 一方で permission-modes.md（今回取得）は今も「`acceptEdits` mode auto-approves common filesystem Bash commands: `mkdir`, `touch`, `rm`, `rmdir`, `mv`, `cp`, and `sed`」のまま。**changelog と docs が食い違っている。**
  - 発表への影響: 「Accept edits なら `mv` は聞かれない」とは言わない。2.1.340 以上でデモするなら、Accept edits で `mv` の確認が出る場面を「allow ルールを書く理由」の実例として使える（推測。リハーサルで確認）
  - `claude -p` などの無人実行を Accept edits で動かしている人は、`Bash(mv *)` を allow に入れないと止まる。構成 1 の「無人実行で deny/allow を書く理由」に 1 行足せる
- "Changed auto mode to block browser and simulator actions from MCP servers, such as Playwright clicks, when its safety check flags them, even if a rule allows them" → allow ルールより auto mode の安全チェックが優先される例。auto mode は社内で有効な場合のみ扱う方針なので、想定問答のみ
- "Fixed auto mode refusing many actions that one of your hooks had changed" → 12/8 に却下した「auto mode のサーバー側審査」の件に関係する修正。却下判断は変えない（hooks.md の記述どおり、ほとんどの hook は変更不要）
- "Fixed Ctrl+C and Ctrl+D doing nothing at some prompts" → デモ中の中断操作が安定する。リハーサルメモのみ
- Windows: "Changed how Bash commands treat backslashes, to match Git Bash; check skills and instructions for commands with two backslashes in a row" → Windows で skill を配っている人向け。脚注 1 行まで

### B. 保留「cloud scheduled task の One-time / Custom」

- 上の `mv` の変更: "scheduled runs in that mode now need an allow rule such as `Bash(mv *)`" → scheduled task を Accept edits で動かす場合は allow ルールが必要（cloud scheduled task も含むかは文面から断定できない）
- "Improved cloud scheduled tasks: if nobody answers when Claude asks to open a web page, it now searches for the page instead"
- "[Claude Code on the web] Fixed scheduled tasks for draft pull requests often not running, and one-time tasks missing from the Scheduled tasks page while they run" → **One-time のデモ（実行中に一覧に出ない）と、draft PR 起点のデモの失敗要因が減った**
- "[Claude Code on the web] Improved scheduled tasks that can't run because GitHub isn't connected: their page now usually says so" → 12/8 の clone 失敗時の原因表示と合わせ、デモ前の切り分けが楽になる
- 保留条件（Owner の Scheduled tasks トグル、Cloud sessions、GitHub App）は変わらない

### C. 保留「Remote Control とスマホへの push 通知」

- "Fixed a message you type at startup being taken as your answer to the question about Remote Control" → 2.1.339 の「既定で ON にする前にターミナルで確認する」質問に、起動直後の入力が答えとして取られていた。**デモでは起動直後に何も打たない**（2.1.339 で再現する場合）
- "Changed Remote Control to stop when the computer signs in to a different account" → 個人アカウントと会社の Team を切り替える人は接続が切れる
- "[Remote Control] Fixed sessions seeming stuck while they wait for an answer that you can only give on your computer; they now say so" → スマホから見て「止まって見える」理由が表示される。デモで説明しやすくなる
- "Remote Control: Fixed messages being lost when Claude Code closed or restarted before Claude had read them"
- 出し直し条件（Owner ON + データ保存の了承 など）は変わらない。点は据え置きでよいと考える

### D. 保留「チームの Claude Code の道具をリポジトリで配る」

- "Changed skills, commands, and agents from a project or plugin to not load if the frontmatter at the top of their file is over 64 KB; `/status` names the file" → 落とし穴として 1 行。通常の skill では当たらない（推測）
- "Fixed some plugins being turned off by an update (regression in 2.1.339)" → **2.1.339 で plugin のリハーサルをしていたなら 2.1.340 でやり直す**
- "Added warnings when a plugin that your organization set up can't be installed"
- "Changed plugin downloads to fail when git can't apply an address rewrite (`insteadOf`) from your git template" → 社内で `insteadOf` を使っている人のみ関係
- 出し直し条件は変わらない

### E. 次点「VS Code 拡張 Fix / Resolve」

- "[VSCode] Fixed typed text being lost and clicks being ignored in the chat panel, and keyboard shortcuts acting on the open file after you answer a prompt" → **許可確認に答えた直後のショートカットが開いているファイルに効いてしまう不具合**の修正。Fix / Resolve のデモ中の誤操作の要因が減る。デモは 2.1.340 以上を推奨（Resolve は前回どおり 2.1.339 以上必須）
- "[VSCode] Improved the start screen in the new look: recent sessions now show which one needs your input"、"[VSCode] Fixed suggested tasks starting in your default mode instead of the one their session uses" → new look の補足スライド 1 枚に入る程度
- Fix / Resolve の機能自体は変わっていない。点は据え置きでよいと考える

### TOP1「`/code-review` + `/loop`」・TOP2「Flutter 3.50 移行」

- TOP1: 2.1.340 に `/code-review` と `/loop` を名指しした項目はない。"Fixed Claude Code hanging when git doesn't respond, such as when you quit, resume a session or use a worktree" はデモの安定に効く可能性がある（推測）。2.1.332 固定の方針は変えない
- TOP2: stable は 3.50.2（12/5 公開）のまま、beta は 3.51.0-0.3.pre（12/2）のまま（releases_linux.json で確認）。3.50.3 はない。ja で直るかは引き続き社内リハーサル待ち

### その他（変化なし）

- gh: v2.106.1（12/4）が最新。`gh event` は preview のまま
- Backlog MCP Server: v0.24.2（12/3）が最新
- GitHub MCP Server: v2.3.0（11/24）が最新
- runner-images: Announcement の最新は #15456（12/3）のまま

---

## 周知候補（勉強会ネタではない、リード判断用）

- **Accept edits で `mv` が毎回確認になる（2.1.340）**: Accept edits で `claude -p` やスケジュール実行を回している人は `Bash(mv *)` の allow が必要。docs（permission-modes.md）は未更新で食い違っている
- **Team のログインが切れたら止まる（2.1.340）**: "Changed Claude Code to usually stop when a Team or Enterprise login expires, instead of continuing on a saved Console sign-in" → 個人の Console ログインで黙って課金が続くことがなくなる。Team と個人の Console を併用している人に関係
- **Mac（Apple silicon）上の Intel Linux コンテナでのクラッシュ修正**: インフラ担当向け
- **Claude Desktop が 12/17 に 4 つの設定（`chatTabEnabled` など）を受け付けなくなる**: changelog では Gateway の起動時警告として書かれている。gateway を使っていなければ関係ない可能性が高い（推測）

---

## 見送り（今回検討したもの）

| 候補 | 理由 |
|---|---|
| Claude Tag in Slack GA（12/8）+ GitHub 読み取り専用アクセス（12/7） | 社内のチャットは Google Workspace 側（CLAUDE.md に Slack の記載なし）で、Slack の利用が確認できない。Slack を使っている部署があれば再検討可。根拠: https://claude.com/changelog |
| `lockedEffortLevel`（managed settings） | 管理者向けで、一般の参加者が持ち帰れるものがない |
| Intuit QuickBooks plugin（12/8） | 開発業務と無関係 |
| Usage Policy の暗号解析に関する更新（12/8） | 実務の手順に影響しない |
| 2.1.340 の `mv` 変更を単独ネタにする | 1 行の挙動変更で 15 分にならない。TOP3 の更新として扱う |
| VS Code new look のスタート画面改善 | 見た目の改善のみ。次点候補の補足 |

---

## 取得できなかった URL

- https://workspaceupdates.googleblog.com/ （ENOTFOUND。session のネットワーク設定でこのドメインの許可が必要。Gemini / Workspace の 12 月の更新は今回も確認できていない）
- 前回までに ENOTFOUND だったドメイン（github.blog / docs.github.com / flutter.dev / firebase.google.com / support.google.com / nulab.com / developer.nulab.com / nextjs.org / docs.cloud.google.com / blog.cocoapods.org / modelcontextprotocol.io / workspace.google.com）は今回は試していない

## 一部だけ確認したもの

- https://code.claude.com/docs/en/changelog （先頭 10 万字。2.1.340 の節は全部読めた）
- https://code.claude.com/docs/en/permission-modes.md （先頭 10 万字。Accept edits の節は確認済み）
- https://raw.githubusercontent.com/flutter/flutter/stable/CHANGELOG.md （先頭 10 万字。最新節は 3.50.2）
- https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json （先頭 10 万字）

## 確認した一次情報

- https://code.claude.com/docs/en/changelog
- https://code.claude.com/docs/en/permission-modes.md
- https://claude.com/changelog
- https://github.com/cli/cli/releases
- https://github.com/nulab/backlog-mcp-server/releases
- https://github.com/github/github-mcp-server/releases
- https://github.com/actions/runner-images/issues?q=is%3Aissue+label%3AAnnouncement
- https://raw.githubusercontent.com/flutter/flutter/stable/CHANGELOG.md
- https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json

## 未確認の事項

- 2.1.340 の「scheduled runs」に cloud scheduled task が含まれるか
- permission-modes.md が `mv` の変更に合わせて更新されるか（現時点では食い違い）
- 社内に Slack を使っている部署があるか（Claude Tag の前提）
- 新しい Projects の 12/9 既定 ON の続報（claude.com/changelog に新しい項目なし）

## 運用メモ

- 今回も PostToolUse フックのエラーがツールを使うたびに出た（`/root/.claude/hooks/wf-collector.py` が無い、`base64: invalid input`）。調査には影響していない
