# trend-scout 調査メモ（2026-12-08 JST 実行分）

- 対象期間: 前回レポート（reports/2026-12-07.md）以降。主に 12/5〜12/8
- 結論: **目立った新ネタなし。** 新規候補は 1 件（11 点、TOP3 には届かない見込み）。大きな動きは Claude Code 2.1.339（12/7）で、多くは既出候補の更新。
- 前提の確認: backlog のフィードバック欄は空。過去テーマ 3 件・backlog の既出候補・却下済みとの重複は避けた

---

## 新規候補

### 1. auto mode の安全チェックがサーバー側の審査に移る: 入力を書き換える hook と gateway 利用者が確認すること

- **概要**: Claude Code 2.1.339（12/7）で、「auto mode に内蔵の安全チェック（classifier）が終了する」という警告と、「チェック終了後に、tool input を書き換える hook の扱いがどう変わるか」という警告が追加された。対象は、Anthropic に直接つなぐセッションと gateway 経由のセッションのうち、置き換え先のサーバー側チェックを受けていないもの。docs（permission-modes.md「Server-side classifier review」）によると、サーバー側の審査では判定（verdict）がなければ実行せず拒否する。審査の後に hook や mod が入力を変えると、判定なしで拒否されることがある（文言: `a hook changed this call's input after auto mode reviewed it`）。gateway / proxy が審査を通さない場合は、運用者に依頼するまで Manual mode に切り替える。
- **公開日**: 2026-12-07（2.1.339）
- **根拠 URL**:
  - https://code.claude.com/docs/en/changelog （2.1.339 の Added 2 行と、"Changed auto mode to ask you in more cases, instead of refusing, when its safety check can't run"）
  - https://code.claude.com/docs/en/permission-modes.md （Server-side classifier review。版の要件は端末 Pro/Max/Ultra/Team が v2.1.271 以上、`-p`・VS Code が v2.1.278 以上。オプトアウトは `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1`、強制 ON は `CLAUDE_CODE_AUTO_MODE_SERVER=1`）
  - https://code.claude.com/docs/en/auto-mode-config.md （`/status` で `Auto mode server` が Enabled の間は、サーバーの組み込みルールが `claude auto-mode defaults` の出力と異なり得る。サーバー側で拒否されたときのカテゴリ名 `[Destructive or Unwanted Actions]` など）
- **未確認・注意**:
  - 内蔵チェックが「いつ」終わるかの日付は、changelog・docs のどちらにも書かれていない。「○日に終了」とは言えない
  - docs は「サーバー側の審査に置き換わる」と書いており、「終了」という表現は changelog の警告文にしか出てこない
  - 社内で auto mode を使っているかは未確認（backlog の継続確認事項）
- **仮採点**: 新しさ 4（12/7 の changelog だが、サーバー側審査自体は v2.1.271 からあり、新規部分は警告 2 行）/ 実務への効き 2（auto mode の利用者と、入力を書き換える PreToolUse hook や gateway を使う人に限られる。社内利用は不明）/ 15 分で話せるか 3（要点は「審査の場所が変わる / hook の書き換えに注意 / gateway の通し方」の 3 つに収まるが、auto mode 自体の前提説明が要る）/ デモ映え 2（警告や判定なしの拒否が手元で再現するかわからない。`/status` の表示を見せる程度）= **11**
- **想定デモ**: `/status` で `Auto mode server` の状態を見せる → `updatedInput` を返す PreToolUse hook を入れた状態で auto mode を動かし、拒否されたときの文言を見せる（再現できるかは推測の域。リハーサルが必須）
- **扱いの提案**: 単独の枠ではなく、TOP3「許可確認との付き合い方」の注意 1 行に入れるか、auto mode の利用者だけに周知する程度が妥当（推測）

---

## 既出候補の更新（一次情報あり）

### Claude Code 2.1.339（2026-12-07）※ 2.1.338 は changelog に存在しない
出典: https://code.claude.com/docs/en/changelog

- **TOP1 `/code-review` + `/loop`**
  - "Fixed `/code-review` showing "Invalid tool parameters" instead of accepting its findings when one had a label that was too long" → 2.1.332 固定でデモする場合、指摘のラベルが長いとこのエラーが出る可能性がある。リハーサルで出たら版の判断材料にする（スライドには載せない）
  - "Fixed recurring scheduled tasks skipping a run after a resume or restart, and firing extra times on `*/11` and `*/55` minute schedules" → `/loop`（セッション内タスク）が対象かは文面からは断定できない。デモで `*/11` や `*/55` を使わない、resume を挟まない、をリハーサルのメモに
- **TOP3 許可確認との付き合い方**
  - "Changed permission prompts and questions to wait while you have an unsent message: send, clear or stash it (Ctrl+S) to answer" → 許可確認の挙動が変わったので、デモでは入力欄を空にしておく
  - "Removed auto mode's one-time question before its first read outside the working directories; `permissions.blockReadsOutsideWorkingDirectories` still blocks such reads"
  - "Windows: Changed Claude Code's temp paths to long names where `%TEMP%` has a short (8.3) name; hooks and permission rules that name the short path should name the long one too" → Windows 利用者向けの落とし穴 1 行
  - "Changed how HTTP hooks are sent behind a company proxy with the Bash sandbox on; list each hook's host in `sandbox.network.allowedDomains`"
  - 2.1.337 に続いて許可確認の画面が変わる版なので、スクリーンショットとデモの版を揃える方針は維持
- **VS Code 拡張 Fix / Resolve（次点）**
  - "[VSCode] Changed new installs to start in the panel's new look; to go back, turn off `claudeCode.newLook` in the settings" → **docs（vs-code.md）の設定表は依然として既定 `false`、「新規インストールで既定」とも書いていない（changelog と食い違い）**。「既定で new look」と言うなら「新規インストールのみ（changelog による）」と限定する
  - "[VSCode] Fixed both sides of a merge conflict being lost from the file when Claude reads it while VS Code's merge editor is open" → **Resolve Merge Conflicts のデモに直結する。** 2.1.339 未満では merge editor を開いたままデモしない
  - "[VSCode] Fixed proposed diffs: accepting one change also marked others with the same text as accepted, and, in the new look, closing the tab declined the edit"
  - "[VSCode] Fixed permission prompts ignoring clicks in their first half second, and losing words typed on them when you chose Yes or pressed Esc"
  - 追加機能（new look のみ）: suggested tasks（ワンクリックで新しいセッションを開始）、チャット内 Find（Ctrl+F / Cmd+F）、Claude によるセッション名の変更、MCP サーバーの入力フォーム、セッションの前後移動コマンド。vs-code.md には suggested tasks・Find の記載がまだない（docs にあるのは "suggested next prompt" で別物の可能性）。紹介するならスライド 1 枚まで
  - IME 関連: "Fixed text that you paste, dictate or type in Japanese, Chinese or Korean at a permission prompt being lost: it now goes to your message"（[VSCode] タグなし＝ターミナル側の修正と推測）。前回の VS Code の IME 周知（「最大 20 秒待てば受け付ける」）を書き換える根拠にはならない
- **チームの道具をリポジトリで配る（保留、11 点）**
  - "Changed `/plugin install <name>@<marketplace>` to install at user scope right away when you type it, instead of opening the details screen" → 「project scope で配る」軸とは逆向きの既定（user scope）になった点は落とし穴として要確認
  - "Changed open sessions to load newly installed plugins on their own, instead of asking or waiting for `/reload-plugins`"
  - "Changed edits to a plugin loaded from a local marketplace folder to ask first in default and accept edits modes"
- **cloud scheduled task の One-time / Custom（保留）**
  - "[Claude Code on the web] Fixed some scheduled task runs triggered by a new pull request failing to start when the pull request couldn't yet be fetched from GitHub; the fetch is now retried" → PR 起点のデモが安定する方向の修正
  - "[Claude Code on the web] Improved the error when a cloud session can't clone a GitHub repository: it can now name single sign-on, an IP allow list or a missing GitHub connection as the cause"
- **Computer use（保留）**: "macOS: Changed computer use to require macOS 14 or later, and to refuse apps on the Claude desktop app's denied apps list"。これは Claude Code 側の computer use の話。backlog の「Claude の Computer use（claude.ai の Team 向け beta、Claude Code 非対応）」とは別物の可能性があるので混同しない
- **周知候補（勉強会ネタではない）**:
  - "Changed Remote Control to ask in the terminal before it turns on by default; admins can still turn it on with `remoteControlAtStartup` in MDM or `managed-settings.json`" / "Changed how `disableRemoteControl` is read: to get Remote Control back where it's now off, remove `disableRemoteControl: true` from your settings files"
  - Linux: "it may fail to start with `vm.overcommit_memory=2`, at some `ulimit -d` values under 7 GB, or as x64 under Rosetta with its cache on"。バイナリが AOT コンパイルになり、Linux / macOS ではスタック上限 540 KB 以上が必要 → CI やコンテナで Claude Code を動かしている場合は要確認
  - "Reverted the 2.1.337 fix for repeated refused requests in cloud sessions at a usage limit"（2.1.337 の修正 1 件が取り消された）
  - Haiku 5.5 が Bedrock / Vertex / Foundry の `/model` に追加。Haiku 5.5 自体のリリースは 2026-10-07（検索結果。anthropic.com/claude-haiku-5-5 は未取得）なので新ネタではない

### Flutter
- stable は **3.50.2（2026-12-05T00:07:12Z、Dart 3.14.2）のまま。3.50.3 はない**（releases_linux.json、CHANGELOG ともに確認）
- beta **3.51.0-0.3.pre（2026-12-02 23:11:51Z、Dart 3.15.0）** が出ている。前回のレポートには記載がない。中身（CHANGELOG の節）は未確認
- 出典: https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json 、https://raw.githubusercontent.com/flutter/flutter/master/CHANGELOG.md

### CocoaPods Specs（SwiftPM 移行候補）
- 12/4 の `[Add] BonreeSDK 8.35.2` 以降、`[Add]` はない。**12/7 に `[Deprecate] ASATools` が 7 件**ある（vdugnist）。12/5・12/6・12/8 のコミットはない
- deprecate も trunk 経由の操作なので、12/7 時点で trunk が書き込みを完全には止めていない可能性がある（推測。read-only の計画で deprecate が許されているかどうかは未確認）
- 二次情報の startdebugging.net（検索要約のみ、本文は ENOTFOUND）は「12/2 正午（米東部）に切り替え」と書いているが、12/4 に `[Add]` があるので一次の事実と矛盾する。根拠には使わない
- 出典: https://github.com/CocoaPods/Specs/commits/master

### 変化なし（確認済み）
- gh CLI: 最新は v2.106.1（12/4）のまま。`gh event listen` は preview のまま（v2.106.1 は「Event Subscriptions が有効なときだけヒントを出す」変更）。https://github.com/cli/cli/releases
- GitHub MCP Server: 最新は v2.3.0（11/24）のまま。https://github.com/github/github-mcp-server/releases
- Backlog MCP Server: 最新は v0.24.2（12/3）のまま。https://github.com/nulab/backlog-mcp-server/releases
- claude.com/changelog: 12/4（Inference hooks の file checks）より新しい項目はない。**新しい Projects の 12/9 既定 ON について、新しい告知は見つからなかった**（support 記事本文は今回は確認していない）。https://claude.com/changelog
- **support.claude.com のリリースノート（/en/articles/12138966-release-notes）は claude.com/changelog に 302 リダイレクトされるようになった。** 今後の参照先は claude.com/changelog に一本化してよい
- claude-code-action: v1.0.296（12/5）が最新。前回のレポートに記載済み（依存のセキュリティ更新、`.gitattributes` の扱い）

---

## 見送った話題（参考）

| 話題 | 日付 | 見送った理由 |
|---|---|---|
| Google Workspace「December Workspace Drops」（Gmail の AI Inbox、Slides の 1 プロンプトでのデッキ編集、Vids など） | 12/2 | 社内の公式 AI（Gemini）に直結するが、一次情報（workspace.google.com）が ENOTFOUND で本文未確認。見出しと検索要約のみ（減点対象）。日本語対応やエディションの条件も不明。許可リストに入れば最有力の再調査対象 |
| Firebase CLI v15.38.0 / v15.38.1 | 12/3 | 前回までの対象期間内で、報告されていない。Firebase MCP の「Flutter 検出の改善」、Python 3.15 ランタイムが新しい既定、`NO_PROXY` / `HTTPS_PROXY` の修正、Secret Manager の値がデバッグログに出る件の修正など。過去の却下条件（firebase.google.com が読める、社内で Crashlytics を使っている）は満たしていない。周知するなら「Secret Manager の値がデバッグログに出る件の修正」と「proxy の修正」くらい。https://github.com/firebase/firebase-tools/releases |
| TypeScript 7.1.1 RC | 12/4 | Releases 本文は npm リンクのみ。告知ブログ（devblogs.microsoft.com）は ENOTFOUND。stable は 7.0.2（8/20）。中身が確認できない。https://github.com/microsoft/TypeScript/releases |
| Gemini CLI v0.72.0 / v0.72.1 | 12/2・12/7 | 細かい修正のみ（A2A server の bearer 認証の強制、resume で選ばれるセッションの変更など）。backlog で Gemini CLI 系は却下済み。https://github.com/google-gemini/gemini-cli/releases |
| Vite v8.4.1 | 12/2 | 小さな修正のみ。8.4.0 は却下済み |
| Anthropic の耐量子暗号に関する共同声明 | 12/2・12/5 | 開発ネタではない |

---

## 取得できなかった URL

DNS 解決エラー（ENOTFOUND）。セッションのネットワーク許可リストに入っていないためと推測。
- https://docs.cloud.google.com/release-notes （cloud.google.com/release-notes から 301 でリダイレクトされた先。今回 1 回だけ再試行）
- https://workspaceupdates.googleblog.com/ （今回 1 回だけ再試行）
- https://workspace.google.com/blog/product-announcements/december-workspace-drops-ai-inbox-in-gmail-longer-sharper-videos-in-vids-one-prompt-deck-editing-in-slides-and-more （今回が初めて）
- https://devblogs.microsoft.com/typescript/ （今回が初めて）
- https://startdebugging.net/2026/12/cocoapods-trunk-goes-read-only-today-what-flutter-ios-builds-still-get/ （今回が初めて、二次情報）

前回までに ENOTFOUND だったため、今回は試していないもの: github.blog / nextjs.org / docs.github.com / flutter.dev / firebase.google.com / support.google.com / blog.cocoapods.org / nulab.com / modelcontextprotocol.io

一部だけ確認したもの:
- https://code.claude.com/docs/en/changelog （先頭から 20 万字。2.1.339 の節は全部確認済み）
- https://code.claude.com/docs/en/permission-modes.md （全部確認。ただし「内蔵チェックの終了日」の記載はない）
- https://code.claude.com/docs/en/hooks.md （先頭 10 万字のみ。`updatedInput` と auto mode のサーバー側審査の関係の節は未読）
- https://code.claude.com/docs/en/vs-code.md （先頭 10 万字のみ）
- https://github.com/dart-lang/sdk/blob/main/CHANGELOG.md （GitHub の UI 部分だけで、本文は取得できなかった）

## 運用メモ
- 今回もツールを使うたびに PostToolUse フックのエラーが出た（`/root/.claude/hooks/wf-collector.py` が見つからない、`base64: invalid input`）。調査への影響はない
