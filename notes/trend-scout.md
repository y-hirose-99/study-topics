# trend-scout 調査メモ 2026-12-16（JST）

- 対象期間: 前回レポート（reports/2026-12-15.md、12/15 朝 JST）以降、おおむね 2026-12-15〜12-16
- 結論: **新規候補 2 件（どちらも TOP3 圏外の見込み、仮点 14 / 12）**。目立った新ネタはなし。主な動きは Claude Code **2.1.348**（GitHub Releases "15 Dec 20:07"）と、claude.com/changelog の 12/15 付け 6 件。
- 一次情報で動きがあったもの:
  - Claude Code **v2.1.348**（GitHub Releases では 12/15 公開。**docs の changelog ページは 12/16 朝の時点でまだ 2.1.347 が先頭**）
  - claude.com/changelog 12/15 付け: Voice conversations in Claude Code（beta）/ SSH sessions in Claude Desktop GA / MCP events beta / Salesforce in Claude GA / `/buddy` / Claude profiles on Max（12/16 付けのエントリはなし）
  - Claude Desktop **v19.28495.1**（2026-12-15、Claude Code 2.1.347 同梱）
  - claude.com/changelog の 12/14 付け "Claude Design is now built into Claude" で **claude.ai/design は 12/14 に閉鎖済み**と過去形で明記（前回の未確認事項が解消）
- 変化なし: Flutter stable 3.50.3 / beta 3.52.0-0.1.pre（releases_linux.json、stable CHANGELOG の先頭も 3.50.3）、gh v2.107.0、GitHub MCP Server v2.3.0、Backlog MCP Server v0.25.0、Projects / Duet の 12/17 既定 ON
- 参考（候補にしない）: Vite v8.4.4（12/15、パッチ）、Gemini CLI v0.74.0（12/15、Web 検索のタイムアウト・Docker イメージ整理など小粒）
- 重複確認: backlog.md の候補・却下欄、CLAUDE.md の過去テーマと照合済み。

---

## 新規候補

### 1. Claude Code に「話しかけて」仕事を頼む: Desktop / Web の Voice call（public beta、Team 対象）
- **概要**: Claude Desktop の Code タブと claude.ai/code の cloud session で「Talk to Claude」ボタンから音声通話を始めると、Claude が声で応答しながら依頼をセッションに渡して作業し、結果を報告する。許可確認・プラン承認・選択式の質問は画面で答える。ローカルと cloud の両方のセッションで使える。
- **日付**: 2026-12-15（claude.com/changelog）
- **根拠 URL（一次情報、取得済み）**:
  - https://claude.com/changelog/voice-conversations-in-claude-code （"Beta on Pro, Max, Ultra, and Team plans"、Web とデスクトップ）
  - https://code.claude.com/docs/en/desktop.md （"Talk to Claude in a voice call" 節: "Voice calls are in public beta on Pro, Max, Ultra, and Team plans."）
- **前提・不明点**:
  - CLI と VS Code では使えない（changelog・docs とも Web とデスクトップのみ言及）。
  - **対応言語は docs・changelog とも記載なし。日本語で会話できるかは未確認**（デモの成否を左右する）。
  - Owner の有効化トグルは docs に記載なし（不要と推測、断定しない）。Enterprise は対象プランに列挙されていない。
  - 最低バージョンの記載なし。「ボタンが見えれば使える」という書き方。
- **仮点**: 新しさ 5 / 実務への効き 2 / 15 分で話せるか 4 / デモ映え 3 = **14**
  - 実務 2: 社内の主な利用面は CLI / VS Code と推測。Desktop の Code タブ利用者がどれだけいるか不明。オフィスで声を出して使う場面が限られる。
  - デモ 3: 見せ場は強いが、日本語対応が未確認、会場のマイク・スピーカー事情に左右される。日本語で通れば 4（15 点、推測）。
- **なぜ今か**: Team プランで追加設定なしに試せる（と推測される）新しい「AI 活用の具体例」で、12/15 に出たばかり。
- **注意**: Remote Control（保留、スマホから操作）とは別物。束ねるなら「席を離れても / 手を離しても Claude Code を動かす」で 1 枠にできるが、どちらも Desktop 前提が重く、TOP3 入りは難しいと推測。

### 2. Claude Desktop の SSH セッション GA: 開発機・クラウド VM で Claude Code を動かしっぱなしにする
- **概要**: Claude Desktop の Code タブから SSH 接続先を追加すると、リモートマシン上で Claude Code が動き、画面は手元の Desktop に出る。初回接続時に Desktop が `~/.claude/remote/` に Claude Code とヘルパーを入れる（sudo 不要）。ノート PC を閉じてもタスクはリモートで続く（条件あり）。12/15 に beta から GA（「既定値は変更なし」）。
- **日付**: 2026-12-15（claude.com/changelog、Desktop v19.28495.1 の changelog に "Changed SSH sessions in Code from beta to generally available"）。機能自体は 11 月時点の Desktop changelog に既に登場（beta）。
- **根拠 URL（一次情報、取得済み）**:
  - https://claude.com/changelog/ssh-sessions-in-claude-desktop-are-generally-available （Pro / Max / Ultra / Team / Enterprise、リモート OS は Linux / macOS / Windows）
  - https://code.claude.com/docs/en/desktop-ssh.md
  - https://code.claude.com/docs/en/desktop-ssh-admin.md
  - https://claude.com/docs/cowork/claude-desktop-changelog.md （v19.28495.1）
- **前提・落とし穴（docs 原文から）**:
  - リモート側: x86_64 / arm64、`~` に約 1 GB の空き（`noexec` 不可）、SFTP 有効（ないと diff 表示や画像プレビューが使えない）。
  - **手元のユーザー scope の plugin・claude.ai の skill はリモートへコピーされるが、マスクされない**（plugin の `.mcp.json` の secret もコピーされる）。`~/.claude/skills`、hooks、settings、`.claude.json` の MCP、Git 認証情報はコピーされないので、リモートで自分で用意する。
  - Desktop は agent forwarding を切って接続する → リモートで `git push` するには別途認証情報が要る。
  - 長時間タスクはサインインの残り時間に依存（6 時間以内なら最後のメッセージを送って応答開始を待つ、それ以上なら Desktop を接続したまま）。止めたくないなら cloud session を勧めている。Linux の `KillUserProcesses=yes` だと切断で止まる。
  - 「信頼できるマシンにだけ接続」と警告（乗っ取られたマシンから自分として Claude を操作され得る、Auto / Bypass では手元のツールの一部も）。
  - Team の Owner トグルの記載はない。組織で制限するなら managed settings の `sshHostAllowlist`（`[]` で OFF）、`sshConfigs` で接続先を配布、など。
  - **SSH ホストは Desktop と同じ Claude Code 版（12/15 時点で 2.1.347）が要る** → 2.1.347 の TLS breaking（社内 CA）の影響を受け得る（推測）。
- **仮点**: 新しさ 4 / 実務への効き 2 / 15 分で話せるか 3 / デモ映え 3 = **12**
  - 新しさ 4: GA は 12/15 だが機能は 11 月から beta で存在。「新機能」と言わない。
  - 実務 2: 対象はインフラ・リモート開発機を使う人に限られ、Desktop 利用者も不明。
  - 15 分 3: コピーされるもの / されないもの、サインイン期限、セキュリティ警告と説明が多い。
  - デモ 3: SSH 先 VM が 1 台あれば 30 分で準備できそうだが（推測）、社用 VM に Desktop から繋いでよいかの社内確認が要る。
- **なぜ今か**: GA になり、Team でも追加トグルなしで使える（と読める）。社内で「Claude Code を開発機で回したい」需要があれば具体的な手順になる。

---

## 既出の更新（2.1.348 ほか）

### TOP1 `/code-review` + `/loop`
- 2.1.348: "Changed `/code-review` in the terminal and cloud, on Opus 5.5 and Fable below max effort, to look for missed bugs and hide minor findings; `--include-nits` or `--include-pre-existing` shows them" → 2.1.347 の非表示に加え、**"look for missed bugs"（見逃しを探す）という挙動変更が付いた**。案 A（最新版で再リハーサル）なら 2.1.348 以上で行う。指摘の件数・内容が 2.1.347 と変わり得る（推測）。
- 2.1.348: cloud session で `/code-review <number>` が PR でなく checkout 中のブランチをレビューする不具合（新しい gh 使用時）を修正。ローカルデモには無関係と推測。
- 2.1.348: **gh のトークン更新中に `gh` 呼び出しを止めると GitHub CLI からサインアウトされる不具合（gh 2.103+）を修正**。`/loop` で `gh` を使って CI を見張る構成なので、デモは 2.1.348 以上が無難（推測）。
- 2.1.348: `/loop` を含む「スケジュールタスク等が usage 上限で Claude を起こすたびに上限メッセージが繰り返される」不具合修正（デモへの影響は小）。

### TOP3 許可確認との付き合い方（想定問答向け）
- 2.1.348 Improved: **`claude -p` / `dontAsk` で、allow ルールがプログラムを許可しているが `xargs` 経由は許可していない場合、諦めずにそのプログラムを直接実行する** → 2.1.347 の `xargs` breaking の影響が緩和。
- 2.1.348 Improved: auto mode がブロックしたコマンドのプロンプトで、パイプや `&&` を含むコマンドも「セッション中は許可」を選べる。
- 2.1.348 Changed: `claude -p` と piped 実行で、skill / command の `!` シェル行が piped 引数（1 単語を超えるもの）を使う場合、事前実行せず Claude の実行に回す → skill のシェル実行の話（`PreSkillShellCommand` / `disableSkillShellExecution`）の想定問答。`PreSkillShellCommand` 自体への言及はなし。
- 2.1.348 Fixed: `/permissions` と `/config` が、設定ファイルに書けなかったのに「変更した」と表示する不具合 → `/permissions` デモは 2.1.348 以上が無難（推測）。
- 2.1.348 Added: Windows の Git Bash で直接打ったホーム `rm` を拒否（スクリプト内・`bash -c`・PowerShell は対象外）。
- 2.1.348 Fixed: auto mode で `PreToolUse` / `PermissionRequest` hook が言及しているだけで `package.json` 等への最初の編集を拒否する不具合（2.1.346 の回帰）。

### 次点 VS Code（ターミナル読み取り + Fix / Resolve）
- 2.1.348 [VSCode] Fixed: **許可確認がメッセージ欄の数字入力、チャットをクリックして入力後の Enter、Find の Enter で誤って回答される不具合（#116867）** → デモは 2.1.348 以上推奨。
- 2.1.348 [VSCode] Added: auto / bypass モードで Bash コマンドが変更したファイルも Review Session Changes に載る（Git リポジトリのみ）。
- 2.1.348 [VSCode] Changed: new look でメッセージが右側の吹き出しになり、選択コード・**ターミナル出力**・ブラウザタブがチップとして中に表示される → ターミナル読み取りのデモ画面が変わる。スクショは 2.1.348 で撮り直し。
- 2.1.348 [VSCode] Changed: サインアウトで開いているチャットの Remote Control も OFF。Python 環境の選択を無視する不具合等を修正。

### Remote Control（保留）
- 2.1.348: `claude remote-control` が起動のたびにアーカイブ済みセッションを再開する不具合、管理者が許可した後も拒否する不具合、2.1.347 回帰（期限切れ時のサインアウト）を修正。desktop / web でブランチの遅れや PR の新コミットを表示。

### cloud scheduled task（保留）
- 2.1.348: cloud session に `/memory`（読み込んだ CLAUDE.md を表示）が一部追加、Copy conversation ボタン。usage 上限メッセージ繰り返し修正。

### plugin 配布（保留）
- 2.1.348: marketplace 更新で marketplace フォルダの未 push 変更が消える不具合を修正（`~/.claude/plugins/.trash` に退避）、自動更新で npm 依存を入れられない版に置き換わる不具合、macOS の private リポジトリ `git-subdir` plugin のインストール失敗、多数の plugin skill がある場合の起動時間改善。

### Dependabot / GitHub MCP（保留）
- GitHub MCP Server は v2.3.0 のまま。2.1.348 で「一部の HTTP MCP サーバーが短いネットワーク断の後にツールを失う」2.1.347 回帰を修正 → リモート（HTTP）の GitHub MCP でリハーサルするなら 2.1.347 は避ける（推測）。

### Backlog MCP Server（保留）
- 変化なし（v0.25.0 が最新）。

### Flutter 3.50 移行（TOP2）
- 変化なし（stable 3.50.3、beta 3.52.0-0.1.pre）。

### `gh event listen`（保留）
- 変化なし（v2.107.0 が最新、preview のまま）。

### 新しい Projects / Duet（12/17 既定 ON）
- **日付の記載に変化なし**。Projects（support 18672918）: "Projects starts turning on by default December 17, 2026."（"Updated over a week ago"）。Duet（support 17631495）: "Claude Duet turns on for Team plans in supported countries on December 17, 2026."（"Updated this week"）。
- Duet の記事に "Some organizations, such as those that turned off network egress or turned on trusted devices, aren't turned on automatically" とある。backlog に記録がない記述（以前からあったか今回追加かは不明）。Owner 周知に 1 行足せる。

### 周知向け（勉強会ネタではない）
- **2.1.348 で 2.1.347 の回帰を修正: 新しい beta ヘッダーを 403 で拒否する gateway / cloud proxy の背後で、新しいモデルへのメッセージがすべて失敗**していた。社内プロキシ経由で 2.1.347 が使えなかった人は 2.1.348 へ（TLS breaking とは別件）。
- **Claude Desktop v19.28495.1（12/15）が Claude Code 2.1.347 を同梱** → TLS breaking（CA としてマークされていない証明書を拒否）は Desktop の Code セッションにも及ぶ。あわせて IPv6 / IPv4 を交互に試す（Happy Eyeballs）ようになり、IP allowlist は両方の範囲が必要。
- 2.1.348: 2.1.341〜2.1.346 で始めた会話で、覚えるよう頼んだパスワード等を auto memory から消していた不具合を修正。`MEMORY.md` は「厳密に従う指示」として扱われなくなった（厳密なルールは CLAUDE.md へ）。
- 2.1.348 Changed: VS Code と `claude -p` で、Claude プランのチャットが Console API キーで続行される前に停止。
- 2.1.348 Changed: claude.ai サインイン時の OpenTelemetry データにサードパーティ plugin / skill 名が入る（`OTEL_LOG_TOOL_DETAILS=0` で除外）。
- claude.ai/design は 12/14 に閉鎖済み（changelog に過去形で明記、アクセスすると Claude が開く）。前回の未確認事項は解消。

---

## 見送り（候補にしていない）

| 項目 | 理由 | 参考スコア |
|---|---|---|
| MCP events（beta、12/15、2.1.345+） | **対象は Pro / Max / Ultra のみで Team は列挙なし**（docs: "a claude.ai sign-in on a Pro, Max, or Ultra plan"）。`CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS=1`、protocol revision 2026-07-28 対応サーバーが必要で、対応サーバー名の記載なし。`/loop` で CI 見張り（TOP1 おまけ）の代替になりうるので、Team 対象になったら再評価 | 5/1/3/1=10 |
| Salesforce in Claude GA（12/15） | 社内ツールに Salesforce なし | - |
| `/buddy`（12/15） | Pro / Max / Ultra のみ、勉強会ネタにならない | - |
| Claude profiles on Max（12/15） | Max / Ultra のみ | - |
| 2.1.348 `UserPromptSubmit` hook の `attachments`、fullscreen の選択キー、`CLAUDE_CODE_RESTORE_CONFIG_FROM_BACKUP` | 単独では薄い。hook の話は TOP3 の想定問答程度 | - |
| Vite v8.4.4 / Gemini CLI v0.74.0（12/15） | パッチ・小粒の更新 | - |

---

## 取得できなかった URL
- https://support.claude.com/en/articles/12138966-release-notes （302 で https://claude.com/changelog へリダイレクト。リダイレクト先で確認済み）
- https://code.claude.com/docs/en/desktop-changelog.md （Desktop の Code タブのリファレンス本文が返り、changelog は得られなかった。代わりに https://claude.com/docs/cowork/claude-desktop-changelog.md で確認）
- workspaceupdates.googleblog.com / workspace.google.com / blog.google / github.blog / docs.github.com / dart.dev / docs.cloud.google.com は、前回まで ENOTFOUND が続いていたため今回は試していない（Gemini agent / minis の一次情報は未確認のまま）。

## 一部だけ確認したもの・未確認
- code.claude.com/docs/en/changelog は先頭 100,000 文字のみ確認（先頭は 2.1.347、2.1.348 なし）。2.1.348 は GitHub Releases のタグページで全文を確認した。
- GitHub Releases 一覧の 2.1.348 は途中で切れていたので、タグページ（/releases/tag/v2.1.348）で後半を確認。年表記はページにない（12/15 は 2026 と推定）。
- Voice call の対応言語（日本語可否）、最低バージョン、Owner トグルの有無。
- SSH セッションの「30 日サインイン」が Team に付与されるか（docs: "Not every plan and organization gets this sign-in"）。
- Desktop changelog は先頭 100,000 文字のみ（Voice call の言及は見つからず）。
- 今回もすべてのツール呼び出しで PostToolUse hook のエラー（`/root/.claude/hooks/wf-collector.py` が見つからない、`base64: invalid input`）が出た。調査には影響していない。
