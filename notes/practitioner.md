# practitioner 調査メモ（2026-12-08 JST 実行）

- 対象期間: reports/2026-12-07.md（12/7 実行）の後から今回まで（約 1 日分）
- 観点: 社内の実務で明日から試せるか。デモを 30 分で準備できるか。参加者の半数以上が触る技術か
- 結論: **新規 1 件（条件付き）。既出の更新は 6 件。** 今回の一次情報はほぼ Claude Code 2.1.339（12/7）だけ。Flutter・gh・Backlog MCP・GitHub MCP・runner-images に新しいリリースや告知はない。**目立った新ネタは少ない**

---

## 新規候補

### 1. 席を離れても Claude Code の作業を止めない: Remote Control とスマホへの push 通知

- **概要**: 手元で動いている Claude Code のセッションを、claude.ai/code や Claude のスマホアプリから続けて操作する機能。実行はずっと手元のマシンで行われるので、ローカルのファイル・MCP サーバー・設定はそのまま使える。`/config` で「Push when actions required」を ON にすると、許可確認や質問が出たときにスマホに通知が届く。長いビルドやテストを待つ間に席を離れても、許可確認で止まったままにならない。機能自体は以前からある。2.1.339（12/7）で、新規セッションのフォルダ選択（claude.ai/code から、`claude remote-control` を起動したフォルダの下位フォルダを選べる）と、実行中コマンドの「View live output」が追加された。あわせて「既定で ON にする前にターミナルで確認する」挙動に変わった
- **公開日**: 2.1.339 は 2026-12-07。Remote Control 自体は以前からある機能（docs に v2.1.200 などの記述あり）
- **参加者が持ち帰れるもの**: 「`/remote-control` を実行して QR を読み、`/config` で push を ON にする」の 2 手順で、許可待ちで止まったセッションをスマホから再開できる
- **根拠 URL**（取得・確認済み）:
  - https://code.claude.com/docs/en/remote-control.md （要件: "On Team and Enterprise, an Owner must first enable the Remote Control toggle in Claude Code admin settings"。トラブルシューティングにも "Remote Control is off by default on Team and Enterprise plans" とある。起動方法は `claude remote-control`（server mode）/ `claude --remote-control` / `/remote-control`（VS Code・Desktop でも可）。push は `/config` の "Push when Claude decides" / "Push when actions required"。接続は外向き HTTPS のみで受信ポートは開かない。接続中の会話は Anthropic のサーバーに保存される。API キー・Bedrock・Vertex・Foundry・`ANTHROPIC_BASE_URL` を書き換えた環境・`CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` を設定した環境では使えない。Owner が有効化できる「Trusted Devices」がある。`/plugin` や `/resume` はスマホやブラウザからは使えない）
  - https://code.claude.com/docs/en/changelog （2.1.339、2026-12-07: "Added View live output to running commands in Remote Control sessions"、"[Remote Control] Added a folder picker for new sessions at claude.ai/code ... (requires Claude Code v2.1.334 or later)"、"Changed Remote Control to ask in the terminal before it turns on by default; admins can still turn it on with `remoteControlAtStartup`"、"Changed how `disableRemoteControl` is read"、"Remote Control: Fixed Changes and Create PR using the default branch instead of the branch the session's worktree was made from"）
- **仮採点**: 新しさ 3 / 実務への効き 3 / 15 分で話せるか 4 / デモ映え 5 = **15**（Owner がトグルを ON にしていない場合は 13 程度。推測）
  - 新しさ 3: 新しいのは 12/7 の改善だけで、機能の中心は以前からある
  - 実務 3: Claude Code を使う全員に効く。ただし Team では Owner が有効化しない限り OFF。社内の状態は未確認
  - 15 分 4: 要点は「どこで動くか（手元）」「つなぎ方」「通知と安全設定」の 3 つに収まる
  - デモ映え 5: ターミナルの QR をスマホで読み、スマホから指示を送ってターミナル側が動く様子をスクリーンに映せる。許可確認の push が届く場面もそのまま見せられる
- **15 分構成案**:
  1. （4 分）Remote Control とは何か: 実行は手元のマシン、スマホやブラウザは「窓」。cloud session とは違う（docs の比較表 1 枚）。外向き HTTPS だけで動くこと、会話が Anthropic のサーバーに保存されることを最初に言う
  2. （7 分）デモ: Flutter 以外の小さなリポジトリで `claude --remote-control "demo"` → QR をスマホで読む → スマホからテスト実行を頼む → 許可確認の push がスマホに届く → スマホで許可 → ターミナル側で処理が進む。時間があれば claude.ai/code の diff ペインを見せる
  3. （4 分）実務で使うときの注意: Team は Owner のトグルが必要。リポジトリの `.claude/settings.json` で `remoteControlAtStartup: false` は効くが `true` は無視される（チームで一斉に ON にはできない）。PC がスリープすると止まる。SSH 先では tmux を使う。`/plugin` などはスマホから使えない。Trusted Devices（Owner が ON にすると生体認証が必要）
- **30 分で準備できるデモ手順**:
  1. Owner に Remote Control のトグルが ON か確認する（OFF なら、このネタは Owner の判断待ち）
  2. Claude Code を 2.1.339 にする（View live output とフォルダ選択を見せる場合。基本機能だけなら既存の版でも可）
  3. スマホに Claude アプリを入れ、ターミナルと同じアカウント・組織でログインする。`/config` で "Push when actions required" を ON にする
  4. デモ用リポジトリ（テストが 1〜2 分で終わるもの）で `claude --remote-control "demo"` を起動し、QR から接続できることを確認する
  5. 許可確認が出る操作（例: テストコマンド）を allow に入れずにおき、push が届くことを確認する。iOS の集中モードは OFF にしておく
  6. 投影用に、スマホの画面をミラーリングする手段を用意する
- **社内で前提となる条件**:
  - **Team の Owner が Claude Code の管理画面で Remote Control を ON にしていること**（既定は OFF）
  - claude.ai のログインで使っていること（API キー・LLM ゲートウェイ・Bedrock などでは使えない）
  - 会話内容が Anthropic のサーバーに保存されることを社内の情報管理ルール上許容できるか（推測で可否を言わない。Owner に確認）
- **懸念点**:
  - 2.1.339 の「既定で ON にする前にターミナルで確認する」は changelog の記述だけ。docs には「一度だけの確認ダイアログ」の記述はあるが、「既定で ON になる」予定の有無は書かれていない。**「もうすぐ自動で ON になる」とは言わない**
  - 保留中の「新しい Projects」は、Remote Control を使って自分の PC でスレッドを動かす。同じ回に出すなら Projects 側は触れない（Projects は Owner 判断待ちで保留のまま）
  - TOP1 の `/loop` とは「長い作業を見張る」点で近い。`/loop` は CI を見張る、Remote Control は人が離席している間に許可確認に答える、で切り分ける
  - 通知の上限設定や、通知を受けたスマホから操作できる範囲は docs の記述まで。社内の MDM でスマホアプリの使用が制限されていないかも確認が必要（12/2 の「Control mobile app access」で Owner がモバイルアクセスを制限できる）

---

## 既出の更新（Claude Code 2.1.339、12/7）

根拠はすべて https://code.claude.com/docs/en/changelog の 2.1.339 節（2.1.338 は出ていない）。

### A. TOP1「`/code-review` + `/loop`」

- "Fixed `/code-review` showing "Invalid tool parameters" instead of accepting its findings when one had a label that was too long" → 2.1.332 固定のデモでは、まれにこのエラーが出る可能性がある（推測）。リハーサルで出たら撮り直す
- "Fixed recurring scheduled tasks skipping a run after a resume or restart, and firing extra times on `*/11` and `*/55` minute schedules" → `/loop` が含まれるかは changelog からは断定できない。**デモ中にセッションを resume しない、`*/11` のような間隔は使わない**（リハーサルメモのみ）
- デモ方針（2.1.332 固定、REVIEW.md 不使用、ターミナルで実施）は変えない

### B. TOP2「Flutter 3.50 移行」

- stable の CHANGELOG の最新は 3.50.2 のまま（3.50.3 はない）
- Issue #191072 は 11/23 に PR #194500 でクローズ済み。12/7 に bot が自動ロックした。**ja などで直ったという確認コメントは見当たらない**（最後の非英語ロケールの報告は 11/14 のヘブライ語。折りたたまれた 1 件は未確認）。ロックされたので、今後この issue で確認が増えることはない → **ja の確認は社内のリハーサルでしかできない**（前回の条件どおり）
- breaking-changes ページは今回は確認していない

### C. TOP3「許可確認との付き合い方」

- "Changed permission prompts and questions to wait while you have an unsent message: send, clear or stash it (Ctrl+S) to answer" → **デモでは許可確認が出る前に入力欄を空にしておく**。入力中だと確認が出てこない（2.1.339 以上で）。スクリーンショットとデモの版を揃える方針に 1 行追加
- "Fixed text that you paste, dictate or type in Japanese, Chinese or Korean at a permission prompt being lost: it now goes to your message" → ターミナルの話。VS Code の IME 周知（「最大 20 秒待てば受け付ける」）とは別の不具合なので、周知文は書き換えない
- "Removed auto mode's one-time question before its first read outside the working directories; `permissions.blockReadsOutsideWorkingDirectories` still blocks such reads" → auto mode を紹介する場合、作業ディレクトリ外の読み取りを止めたいなら設定で止める、の 1 行に使える
- "Added a warning that auto mode's built-in safety check is ending ..." と、hook で tool input を書き換えている場合の警告 → permission-modes.md には「built-in の安全チェックが終わる」記述も日付もない（server-side classifier review の節があるだけ）。**docs に載るまで紹介しない。** auto mode を社内で使っている人向けの周知候補（リード判断）
- Windows: "`%TEMP%` が短い名前（8.3）の環境で temp パスが長い名前になる。短いパスを書いた hook と permission rules は長いパスに直す" → Windows でルールを書いている人だけ関係
- HTTP hooks を Bash sandbox ON・社内プロキシ環境で使う場合、`sandbox.network.allowedDomains` に hook の送信先を書く必要がある（変更）

### D. 次点「VS Code 拡張 Fix / Resolve」

- "[VSCode] Fixed both sides of a merge conflict being lost from the file when Claude reads it while VS Code's merge editor is open" → **Resolve Merge Conflicts のデモに直結する。** 2.1.339 未満でデモするなら、merge editor を開いたまま Claude に読ませない。できれば 2.1.339 以上でリハーサルする
- "[VSCode] Changed new installs to start in the panel's new look; to go back, turn off `claudeCode.newLook`" → 新しく入れた人は new look になる。スクリーンショットを new look で撮るか、旧 look と明記する
- new look の追加機能: suggested tasks（Claude が次の作業を提案し、ワンクリックで新しいセッションを開始）、チャット内検索（Ctrl+F / Cmd+F）、セッション一覧の本文検索、MCP サーバーの入力フォーム。デモ映えはあるが、Fix / Resolve の中身は変わっていない。スライド 1 枚までの補足
- 修正: "accepting one change also marked others with the same text as accepted, and, in the new look, closing the tab declined the edit"、"permission prompts ignoring clicks in their first half second" → 提案 diff のデモが安定する
- 点は据え置きでよいと考える（Fix / Resolve の機能自体の変化なし）

### E. 保留「チームの Claude Code の道具をリポジトリで配る」

- "Changed `/plugin install <name>@<marketplace>` to install at user scope right away when you type it, instead of opening the details screen" → **`/plugin install` で入れるとすぐ user scope に入る。project scope で入れたいなら CLI の `claude plugin install ... --scope project` を使う**、を落とし穴に追加
- "Changed open sessions to load newly installed plugins on their own, instead of asking or waiting for `/reload-plugins`" → デモで `/reload-plugins` が不要になる
- "Changed edits to a plugin loaded from a local marketplace folder to ask first in default and accept edits modes"
- 出し直し条件（`.claude/skills` を軸に、社内に配る skill / hook が実在、など）は変わらない

### F. 保留「cloud scheduled task の One-time / Custom」

- "Fixed some scheduled task runs triggered by a new pull request failing to start when the pull request couldn't yet be fetched from GitHub; the fetch is now retried" → PR 起点のデモの失敗要因が 1 つ減った
- "Improved the error when a cloud session can't clone a GitHub repository: it can now name single sign-on, an IP allow list or a missing GitHub connection as the cause" → 社内 GitHub に SSO や IP 制限があれば、デモ前の切り分けに使える

### その他（変化なし）

- gh: v2.106.1（12/4）が最新のまま。`gh event listen` は preview → 保留のまま
- Backlog MCP Server: v0.24.2（12/3）が最新のまま
- GitHub MCP Server: v2.3.0（11/24）が最新のまま（Skills over MCP / Dependabot は保留のまま）
- runner-images: Announcement の最新は #15456（12/3）のまま
- claude.com/changelog: 12/4（Inference hooks のファイル検査）以降の新しい項目はない
- CocoaPods/Specs: 12/7 付けで `[Deprecate] ASATools ...` が 7 件コミットされた。`[Add]` の最新は 12/4 のまま。**deprecate が read-only の下でも許されるのかは一次情報で確認していないので、read-only になったかどうかは断定できない**

---

## 周知候補（勉強会ネタではない、リード判断用）

いずれも 2.1.339 の changelog のみが根拠。

- **アカウントの取り違え防止**: 会話が開始時と違うアカウントや組織で続く前に、ターミナルで確認が出るようになった（"exit, change login or continue in a copy"）。個人の Pro / Max と会社の Team を使い分けている人に関係する。`CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1` で無効化できるが、会社では無効化を勧めない（推測）
- **auto mode の built-in safety check 終了の警告**: Anthropic に直接、またはゲートウェイ経由で接続していて、server-side check を受けないセッションで警告が出る。docs には日付も詳細もない。auto mode を使っている人が警告を見て驚かないよう、「docs 未掲載、詳細待ち」として周知するかはリード判断
- **CRLF / LF 混在ファイルの改行が全行書き換えられる不具合の修正**（"Fixed Edit rewriting every line ending in files that mix CRLF and LF"）: Windows 混在のリポジトリで差分が膨らんでいた人は 2.1.339 に上げる
- **Linux の起動要件の変更**（インフラ担当向け）: 全プラットフォームのバイナリが AOT コンパイルになり、Linux / macOS では stack limit 540 KB 以上が必要。Linux では `vm.overcommit_memory=2`、`ulimit -d` 7 GB 未満の一部、Rosetta 上の x64 で起動しない可能性がある。サーバーや CI で Claude Code を動かしている場合は更新前に確認
- **worktree が作業中に消える不具合の修正**: "Fixed worktrees being removed although work had just been saved in them ..."

---

## 見送り（今回検討したもの）

| 候補 | 理由 |
|---|---|
| VS Code 拡張の new look（suggested tasks、Find、セッション検索） | 次点の VS Code 拡張候補の更新として扱う。単独では見た目の話が中心 |
| auto mode の built-in safety check 終了 | docs に記述がなく、何が変わるか説明できない。周知候補へ |
| Haiku 5.5 が Bedrock / Vertex / Foundry の `/model` に追加 | 社内は Claude Team プランのログインで、Bedrock などは使っていない（推測） |
| Self-hosted runner の breaking changes | 社内で self-hosted 環境を使っているか不明。使っていなければ無関係 |
| Mods（`$.model.complete` の `from`） | 一般の利用者向けではなく、前提説明が重い |

---

## 取得できなかった URL

- https://workspaceupdates.googleblog.com/ （ENOTFOUND。再試行 1 回目も失敗。session のネットワーク設定で許可が必要。Gemini / Workspace の 12 月の更新は今回も確認できていない）
- 前回までに ENOTFOUND だったドメイン（github.blog / docs.github.com / flutter.dev / firebase.google.com / support.google.com / nulab.com / developer.nulab.com / nextjs.org / docs.cloud.google.com / blog.cocoapods.org / modelcontextprotocol.io）は今回は試していない

## 一部だけ確認したもの

- https://code.claude.com/docs/en/changelog （先頭 10 万字。2.1.339 の節は全部読めた）
- https://raw.githubusercontent.com/flutter/flutter/stable/CHANGELOG.md （先頭 10 万字。最新節は 3.50.2）
- https://code.claude.com/docs/en/permission-modes.md （全体を 2 回に分けて取得。auto mode の安全チェック終了の記述はなかった）
- https://github.com/flutter/flutter/issues/191072 （折りたたまれた 1 件は未確認）

## 未確認の事項

- 社内の Team 組織で Remote Control のトグルが ON か（新規候補の前提）
- 2.1.339 の「既定で ON にする前に確認する」が、今後 Remote Control の既定を ON にする予定を意味するのか（docs に記述なし）
- 2.1.339 の recurring scheduled tasks の修正に `/loop` が含まれるか
- CocoaPods trunk で、read-only の下でも `[Deprecate]` が許されるか
- Flutter 3.50.2 で ja ロケールが実際に動くか（社内のリハーサルでのみ確認可能）

## 運用メモ

- 今回も PostToolUse フックのエラーがツールを使うたびに出た（`/root/.claude/hooks/wf-collector.py` が無い、`base64: invalid input`）。調査には影響していない
