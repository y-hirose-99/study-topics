# trend-scout 調査メモ（2026-12-09 JST 実行分）

- 対象期間: 前回レポート（reports/2026-12-08.md）以降。主に 12/8〜12/9
- 結論: **目立った新ネタなし（新規候補 1 件、11 点の見込みで TOP3 には届かない）。** 大きな動きは Claude Code 2.1.340（12/8）と、**新しい Projects の Team 既定 ON 日が support 記事で「12/17」になっていること**。どちらも既出候補の更新・周知事項。
- 前提の確認: backlog のフィードバック欄は空。過去テーマ 3 件・backlog の既出候補・却下済みとの重複は避けた

---

## 新規候補

### 1. Claude Tag in Slack（GA、12/8）: Slack のスレッドで Claude にタスクを渡す

- **概要**: claude.com/changelog（12/8）で、Claude Tag in Slack が public beta から GA になった。Team / Enterprise 向け。Claude を追加したチャンネルでスレッド内で Claude をタグ付けすると、スレッドにチェックリストを投稿・更新しながら作業し、結果を同じスレッドに返す。12/7 には、管理者が許可すれば Slack から GitHub リポジトリについて読み取り専用で質問できる機能も追加された。2.1.340 の changelog にも Claude Tag 関連の修正（環境の setup script の再実行抑止など）がある。
- **公開日**: 2026-12-08（GA）。読み取り専用 GitHub は 2026-12-07
- **根拠 URL**:
  - https://claude.com/changelog/claude-tag-in-slack-is-generally-available
  - https://claude.com/changelog/claude-tag-read-only-github-access （個別ページ本文は未取得。changelog 一覧の要約で確認）
  - https://claude.com/changelog
- **未確認・注意**:
  - **社内のツール一覧（CLAUDE.md）に Slack がない。** 社内チャットは Google Chat の可能性が高く（リードの手順 7 より、推測）、Slack を使っていなければ実務への効きはほぼない
  - Owner による設定が必要。既定 ON かどうかは記事に書かれていない
  - 公開 beta の開始日は今回確認していない
- **仮採点**: 新しさ 5（12/8 GA）/ 実務への効き 1（社内ツールに Slack がない）/ 15 分で話せるか 3（Owner 設定・チャンネル追加・GitHub 連携の前提がある）/ デモ映え 2（Slack ワークスペースと Owner 設定が前提で、社内ではデモ環境がない可能性が高い）= **11**
- **扱いの提案**: 社内に Slack を使うチーム（客先との共有チャンネルなど）がなければ見送りでよい（推測）。Owner 確認事項（Computer use / Projects / Remote Control）と一緒に「Claude Tag の扱い」を聞く程度

---

## 既出候補の更新（一次情報あり）

### 【周知・重要】新しい Projects の Team 既定 ON 日が「12/17」と記載されている
- support 記事 "Turn on the new version of projects for your Team or Enterprise organization" の現在の本文（2 回取得して一致）:
  - "In eligible Team organizations, the new version starts turning on by default December 17, 2026, unless an Owner or Primary Owner keeps it off before then."
  - "Click "Keep disabled" before December 17, 2026."
  - Chat and Cowork unified の既定 ON は "December 1, 2026" のまま
- backlog・前回レポートは「12/9 から順次既定 ON」。二次情報の検索結果（fourweekmba など）も「Dec. 9」のまま。**記事が更新されて 12/17 に延期された可能性が高い（推測。変更履歴は記事に書かれておらず、"Updated this week" とだけある）。**
- claude.com/changelog の Projects 項目（11/30）は既定 ON の日付に触れていない。12/9 時点で新しい告知はない
- 影響: 「今日中に Keep disabled」の周知は「12/17 までに」に直してよい。backlog の「12/9 に一斉 ON と言わない」注意は「12/17」に書き換えが必要
- 出典: https://support.claude.com/en/articles/18672918 （ja 版 /ja/articles/18672918 はリダイレクトループで取得できず）

### Claude Code 2.1.340（2026-12-08）
出典: https://code.claude.com/docs/en/changelog （2.1.340 の節は全部確認）

- **TOP3 許可確認との付き合い方（影響大）**
  - "Changed accept edits mode to ask before every `mv`; headless, background and scheduled runs in that mode now need an allow rule such as `Bash(mv *)`"
  - **docs（permission-modes.md）は未更新**: acceptEdits の節は今も "auto-approves common filesystem Bash commands: `mkdir`, `touch`, `rm`, `rmdir`, `mv`, `cp`, and `sed`" のまま（changelog と食い違い）。スライドで acceptEdits の自動承認一覧を出すなら「2.1.340 から `mv` は毎回確認（changelog による）」と注記する
  - 無人実行の話（構成 1「無人実行で deny を書く理由」）に「acceptEdits の無人実行で `mv` を使うなら `Bash(mv *)` の allow が必要になった」を 1 行足せる。デモの版を 2.1.340 以上にするなら挙動が変わる点に注意
  - "Changed auto mode to block browser and simulator actions from MCP servers, such as Playwright clicks, when its safety check flags them, even if a rule allows them"（auto mode の話は入れない方針なので想定問答のみ）
  - "Fixed auto mode refusing many actions that one of your hooks had changed" → 12/8 に却下した「auto mode のサーバー側審査と入力書き換え hook」の懸念が修正された方向。却下は維持でよい
  - "Fixed a mistyped `maxEffortLevel` or `forceLoginMethod` in managed settings being ignored without a warning"（managed settings 利用者のみ）
- **cloud scheduled task の One-time / Custom（保留）**
  - 上記の `mv` 変更は "scheduled runs" も対象。acceptEdits で動かす定期タスクは `Bash(mv *)` の allow が必要
  - "[Claude Code on the web] Fixed scheduled tasks for draft pull requests often not running, and one-time tasks missing from the Scheduled tasks page while they run" → One-time のデモに直結する修正
  - "Improved cloud scheduled tasks: if nobody answers when Claude asks to open a web page, it now searches for the page instead"
  - "[Claude Code on the web] Improved scheduled tasks that can't run because GitHub isn't connected: their page now usually says so"
- **VS Code 拡張 Fix / Resolve（次点）**: 機能変更なし。"[VSCode] Fixed typed text being lost and clicks being ignored in the chat panel…"、"[VSCode] Fixed suggested tasks starting in your default mode…"、new look のスタート画面で入力待ちのセッションを表示、メモリ改善。デモの安定化のみ
- **TOP1 `/code-review` + `/loop`**: `/code-review` / `/loop` を名指しした変更はなし。"Fixed Claude Code hanging when git doesn't respond, such as when you quit, resume a session or use a worktree" はデモの安定化（メモのみ）
- **チームの道具をリポジトリで配る（保留）**
  - "Changed skills, commands, and agents from a project or plugin to not load if the frontmatter at the top of their file is over 64 KB; `/status` names the file"
  - "Changed plugins from third-party marketplaces: most edits to a plugin's marketplace listing now reach you only with a new version or a reinstall"
  - "Changed plugin downloads to fail when git can't apply an address rewrite (`insteadOf`) from your git template"
  - "Fixed some plugins being turned off by an update (regression in 2.1.339)" → 2.1.339 でプラグインが無効化される回帰があった
- **Remote Control（保留）**: "Changed Remote Control to stop when the computer signs in to a different account"、"Fixed a message you type at startup being taken as your answer to the question about Remote Control"、"Remote Control: Fixed messages being lost when Claude Code closed or restarted before Claude had read them" ほか [Remote Control] の修正 3 件。出し直し条件は変わらない
- **Claude Code 側の computer use**: "Changed computer use on macOS 15 or later to work in the background"。claude.ai の Team 向け Computer use beta（保留）とは別物の可能性、混同しない方針を継続
- **周知候補（勉強会ネタではない）**:
  - "Changed Claude Code to usually stop when a Team or Enterprise login expires, instead of continuing on a saved Console sign-in" → Team と個人 Console を併用している人は、ログイン期限切れで止まるようになる
  - "Windows: Changed how Bash commands treat backslashes, to match Git Bash; check skills and instructions for commands with two backslashes in a row" → Windows で skill / CLAUDE.md にバックスラッシュ 2 連続のコマンドを書いている人は要確認
  - "Fixed Claude Code crashing in Intel (x64) Linux containers on Macs with Apple silicon"（12/8 に周知した 2.1.339 の Linux 起動要件とは別件）
  - Gateway: Claude Desktop が 12/17 に 4 つの設定（`chatTabEnabled` など）を受け付けなくなる警告。gateway 利用者のみ（社内には当てはまらない可能性が高い、推測）
  - 新規の managed setting `lockedEffortLevel`、Self-hosted runner の破壊的変更は社内に当てはまらない可能性が高い（推測）

### Flutter / Dart
- Flutter stable は **3.50.2（2026-12-05T00:07:12Z、Dart 3.14.2）のまま。3.50.3 はない**（releases_linux.json、master CHANGELOG ともに 3.50.3 の節なし）。beta も 3.51.0-0.3.pre（12/2）のまま
- **Dart 3.14.3 が 2026-12-08 にリリース**（dart-lang/sdk stable CHANGELOG）。中身は 1 件のみ: "Updates `dart migrate` to reject pub workspace roots instead of editing workspace member files without bumping member SDK constraints. (issue #65165)"。gen-l10n や material_ui 移行とは無関係。Flutter 3.50.3 として同梱されるかは未確認（推測では次の hotfix で入る可能性がある）。TOP2 の構成・結論（3.50.2 以上）に影響なし
- 出典: https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json 、https://raw.githubusercontent.com/flutter/flutter/master/CHANGELOG.md 、https://raw.githubusercontent.com/dart-lang/sdk/stable/CHANGELOG.md 、https://github.com/dart-lang/sdk/tags

### CocoaPods Specs（SwiftPM 移行候補）
- 変化なし。最新コミットは 12/7 の `[Deprecate] ASATools` 7 件。`[Add]` は 12/4 の BonreeSDK 8.35.2 が最後。12/8・12/9 のコミットはない。read-only は断定しない方針を継続
- 出典: https://github.com/CocoaPods/Specs/commits/master

### 変化なし（確認済み）
- gh CLI: v2.106.1（12/4）が最新のまま。`gh event listen` は preview のまま。https://github.com/cli/cli/releases
- GitHub MCP Server: v2.3.0（11/24）が最新のまま。https://github.com/github/github-mcp-server/releases
- Backlog MCP Server: v0.24.2（12/3）が最新のまま。https://github.com/nulab/backlog-mcp-server/releases
- runner-images: Announcement の最新は #15456（12/3）のまま。https://github.com/actions/runner-images/issues?q=is%3Aissue+label%3AAnnouncement+sort%3Acreated-desc
- claude.com/changelog: 12/7「Plugins page is now available on Enterprise plans」「Claude Tag now supports read-only GitHub access」、12/8「Claude Tag in Slack GA」「Intuit QuickBooks in Claude」「Usage Policy と暗号解析の cyber safeguards 更新」。Team の開発業務に関わる新項目は Claude Tag のみ。https://claude.com/changelog

---

## 見送った話題（参考）

| 話題 | 日付 | 見送った理由 |
|---|---|---|
| Gemini CLI v0.73.0 / v0.74.0-preview.0 | 12/8 | 細かい修正（hook コマンド名の正規化、shell wrapper の検査強化、MCP OAuth の origin チェックなど）。Gemini CLI 系は却下済み。https://github.com/google-gemini/gemini-cli/releases |
| Vite v8.4.2 | 12/8 | 小さな修正のみ（中身は未確認）。8.4.0 は却下済み。https://github.com/vitejs/vite/releases |
| Next.js v16.6.0-canary.1〜10 | 12/3〜12/8 | canary のみ。Next.js は社内利用未確認で却下済み。canary.5 で `next dev` 起動時に MCP endpoint を表示、canary.7 で dev の lazy dynamic import 既定化など。https://github.com/vercel/next.js/releases |
| Firebase CLI | — | v15.38.1（12/3）から更新なし。https://github.com/firebase/firebase-tools/releases |
| Google Workspace / Gemini の 12 月更新（December Drops） | 12/2 | workspaceupdates.googleblog.com が今回も ENOTFOUND。検索でも 12 月の一次情報に届かなかった |
| Anthropic の Usage Policy 更新（暗号解析の safeguards） | 12/8 | 開発ネタではない |
| Intuit QuickBooks in Claude | 12/8 | 社内業務に無関係 |

---

## 取得できなかった URL

- https://workspaceupdates.googleblog.com/ （ENOTFOUND。今回 1 回だけ試行。セッションのネットワーク許可リストに入っていないためと推測）
- https://support.claude.com/ja/articles/18672918 （Too many redirects。en 版は取得できた）

前回までに ENOTFOUND だったため今回は試していないもの: github.blog / docs.github.com / flutter.dev / firebase.google.com / support.google.com / nulab.com / workspace.google.com / docs.cloud.google.com / devblogs.microsoft.com / nextjs.org / blog.cocoapods.org

一部だけ確認したもの:
- https://code.claude.com/docs/en/changelog （先頭 10 万字。2.1.340 の節は全部確認）
- https://code.claude.com/docs/en/permission-modes.md （先頭 10 万字。acceptEdits の節は確認済み）
- https://raw.githubusercontent.com/dart-lang/sdk/stable/CHANGELOG.md （先頭 10 万字。3.14.3 / 3.14.2 の節は確認済み）
- https://claude.com/changelog/claude-tag-read-only-github-access （個別ページは未取得。一覧の要約のみ）

## 運用メモ
- 今回もツールを使うたびに PostToolUse フックのエラーが出た（`/root/.claude/hooks/wf-collector.py` が見つからない、`base64: invalid input`）。調査への影響はない
