# trend-scout 調査メモ 2026-12-17（JST 09:10 頃）

- 対象期間: reports/2026-12-16.md の後から今回まで（12/16〜12/17）
- 確認した一次情報: Claude Code GitHub Releases（v2.1.349 / v2.1.350 / v2.1.351）、claude.com/changelog（12/16 付け 8 件）、Flutter releases_linux.json、gh Releases（v2.108.0）、GitHub MCP Server Releases、Backlog MCP Server Releases、Gemini CLI Releases、Vite Releases、code.claude.com/docs（permissions.md、changelog）、platform.claude.com の Sign in with Claude docs
- **結論: TOP3 に入りそうな新ネタはなし。** 新規候補は弱いものを 1 件だけ載せる（保留〜却下相当）。主な動きは Claude Code 2.1.349（12/16）と gh v2.108.0（12/16）で、どちらも既出候補の更新と周知が中心。

---

## 新規候補

### 1. 自社 Web アプリに「Sign in with Claude」を付ける（beta、12/16）
- **概要**: 自社のアプリや Web サイト、connector のログインに Claude アカウントでのサインインを追加できるようになった（beta）。仕組みは Claude Platform OAuth で、OIDC の authorization code flow + PKCE。アプリが受け取るのはユーザーが承認した名前とメールアドレス（と ID トークン）だけ。承認しても、アプリがユーザーの代わりに Claude を使ったり課金したりはできない。新しいアプリは testing 状態で始まり、サインインできるのはテストユーザーだけ。他の人に開放するには Anthropic の審査が要る。利用者側の beta は Free / Pro / Max / Ultra / Team が対象で、対応 plugin は Vercel、Netlify、Supabase、Sentry など 22 件。
- **なぜ今話す価値があるか**: 12/16 公開の新機能で、Web 担当にとっては「OIDC のプロバイダーが 1 つ増えた」と同じ感覚で試せる。
- **懸念**: 開発側には「first-party Claude API（`api.anthropic.com`）の Claude Console organization」が必要。社内は Team プランで、API / Console の利用は未確認（12/10 に却下した Async tools と同じ問題）。docs に "might not be suitable for production use" とある。Enterprise 組織の一部ユーザーはサインインできない。社内に Claude ログインを付けたいプロダクトがあるかも不明（推測では、ない可能性が高い）。
- **仮点**: 新しさ 5 / 実務 1 / 15 分 3 / デモ 2 = **11**（Console organization があり、testing 状態のアプリでテストユーザーとしてサインインするデモが 30 分で組めればデモ 3、12 程度。推測）
- **根拠 URL（読んだもの）**:
  - https://claude.com/changelog/sign-in-with-claude-is-now-available （2026-12-16）
  - https://platform.claude.com/docs/en/manage-claude/oauth-apps/sign-in-with-claude
  - https://claude.com/resources/articles/connect-plugins-with-claude-account

### 見送ったもの（候補にしていない）
- **Claude Code 2.1.349「Claude Platform」組み込み plugin**（Claude API の docs を検索する）: 対象は Pro / Max / Ultra で、Team は入っていない。
- **MCP events**: 2.1.349 の Releases にも "opt-in beta on Pro, Max and Ultra" とあり、Team は対象外のまま（前回の見送りと同じ）。
- **claude.com/changelog の 12/16 付けのその他**: OpenTelemetry for Claude Platform GA（API 側）、Rust SDK（public beta）、MCP tunnels GA（Enterprise のみ）、Security center の Microsoft 365 対応（Enterprise）、PowerPoint の並列生成、Word の redline、Desktop 3P の managed MCP でのファイル送受信（3P のみ）。いずれも社内の前提に合わない。
- **gh v2.108.0 の `gh auth login` 期限付きトークン既定化・脆弱性 2 件**: 単独では 15 分にならない（11/26 の gh v2.106.0 却下と同じ理由）。下の周知に回す。
- **`gh skill` の高速化（v2.108.0）**: `gh skill` 自体は v2.90.0（2026-04）からあり、今回は速度改善だけ。plugin 配布の保留枠のメモに回す。
- Gemini CLI v0.74.0（12/15、stable）と Vite v8.4.4（12/15）: 前回すでに見送り済みで、12/16〜17 に新しい stable はない。

---

## 既出候補の更新（TOP3 / 次点 / 保留に影響しそうなものだけ）

前提として、Claude Code は v2.1.349（12/16 18:15）、v2.1.350（12/16 19:45）、v2.1.351（12/16 23:15）が出た。Releases ページにタイムゾーンの表示がないので、時刻は UTC と推測。v2.1.350 / v2.1.351 のノートは "Bug fixes and reliability improvements" だけ。docs の changelog ページは、今回も先頭が 2.1.348 のまま。

- **TOP1 `/code-review` + `/loop`**
  - 2.1.349 で、`/code-review --fixx` のような打ち間違えたフラグを無視せず、フラグ名と正しいフラグの一覧を出すようになった。
  - **要注意**: 2.1.349 に "Changed Claude's `git status`, `diff` and `log` to ask first, except in auto mode, where you trust only a folder inside the repository; trust its top folder, or use `--add-dir ~` if it's your home" という変更がある。文が二通りに読める。「auto mode 以外では毎回確認になる」と読むのか、「auto mode でリポジトリ内のサブフォルダだけを信頼しているときに確認になる」と読むのか、断定できない。permissions.md の Read-only commands は今も "read-only forms of `git`" を確認なしの一覧に入れたまま。`/code-review` や `/loop` が内部で使う git に効くかは不明（推測）。
  - → 案 A（版を 1 つに固定して再リハーサル）を 2.1.349 以上で行うなら、リハーサルで git の確認画面が増えないかを見る。7 分のデモ枠に響く可能性がある。点は不変（17、12/19 以降 16）。
- **TOP3 許可確認との付き合い方**
  - 2.1.349 で、10,000 文字を超える Bash コマンドが、quoted heredoc（コミットメッセージなど）に deny / ask ルールのコマンド名が書かれているだけでブロックされたり確認されたりする不具合を修正（2.1.347 からの回帰）。
  - 同じく 2.1.349 で、sandbox のネットワーク確認が変わった。許可していないサイトへのコマンドはその場で失敗し、ターン後にカードで聞かれる（`Ctrl+X O` でそのセッション中、`Ctrl+X Y` で常に許可）。
  - 上の git status / diff / log の変更も、構成 1 の「確認なしで動く read-only コマンド」の説明に関わる。docs と changelog が食い違ったままなので、スライドに載せる前にデモで使う版で確かめる。
  - その他: `permissions.blockReadsOutsideWorkingDirectories` 有効時に auto / plan mode が普通のコマンドまで聞く不具合の修正、sandbox 内では shell の startup files を空フォルダで実行する変更。どれも想定問答で十分。点は不変（16）。
- **次点 VS Code: ターミナル読み取り + Fix / Resolve**: 2.1.349 で、チャットに貼り付けた文が許可確認の後ろに隠れ、Enter で承認されてしまう不具合を修正。ほかに、サブエージェントの許可確認に No と答えると作業が消える不具合の修正、IDE の開いているファイルや選択行が MCP の再読み込みで消える不具合の修正、`claudeCode.transcriptWidth: full` の追加、Autosave が `cat` / `head` の前にも保存するようになった。→ デモは 2.1.349 以上が無難（推測）。点は不変。
- **保留 `gh event listen`**: gh v2.108.0（12/16）で、Event Streams に `com.github.pull_request.comment.created.v1`（新しい PR コメント）が追加された。依然として preview で、有効化されたアカウントが必要。点は不変（14）。
- **保留 plugin 配布**: 2.1.349 の breaking 寄りの変更が 2 つ。対話セッションでは、project の `extraKnownMarketplaces` が設定されていると、project の `enabledPlugins` にある未インストールの plugin を読み込まなくなった（install するか `/reload-plugins` が必要）。起動時にも、marketplace を宣言しているのが project だけの場合などは、自分の `enabledPlugins` にある plugin をダウンロードしなくなった。「project scope は各自 install が必要」という既知の落とし穴がさらに強まり、本案には不利。別の配り方として `gh skill install ... --agent claude-code --scope project`（gh v2.90.0〜、preview）がある。ただし根拠は検索結果と man page の要約だけで、cli.github.com は読めていない（未確認）。
- **保留 Remote Control**: 2.1.349 で、作業中に web / mobile から送ったスラッシュコマンドがターン終了後に実行されず、ただの文として扱われる不具合を修正。
- **保留 cloud scheduled task**: 2.1.349 で、キャンセルした cloud 実行が失敗と表示される不具合を修正。`/web-setup` が、期限切れになる GitHub CLI トークンをアップロードしなくなった（GitHub 接続の Web ページを開く）。
- **保留 Claude の新しい Projects**: 2.1.349 で、cloud セッションの再起動時にバックグラウンドエージェントが止まったままになる不具合などを修正。12/17 から既定 ON の件に新しい一次情報はない（support 記事は今回再確認していない）。
- **保留 Gemini agent と minis**: 一次情報は今回も読めず（workspaceupdates.googleblog.com が ENOTFOUND）。検索結果には 12/9 の発表（workspace.google.com / blog.google の URL）しか出てこず、12/16〜17 の新しい告知は見当たらなかった。点は不変。
- **変化なし**: Flutter stable 3.50.3 / beta 3.52.0-0.1.pre（releases_linux.json、beta は 12/12 付け）、GitHub MCP Server v2.3.0、Backlog MCP Server v0.25.0。

## 周知の候補（勉強会とは別）
1. **gh v2.108.0（12/16）に上げる。** 脆弱性 2 件が修正された（GHSA-jxhj-jfw3-9f2v: `gh codespace cp` で `-` 始まりのファイル名が scp のオプションとして扱われる。GHSA-pm92-hqc9-6v6p: script extension に commit された manifest で `gh extension upgrade` の対象が別の extension にすり替わる）。深刻度は Releases に記載なし。
2. **gh v2.108.0 から、`gh auth login` が既定で期限付き・自動更新のトークンを使う。** やめたい場合は `--no-expiring` か、`expiring_credentials` を `disabled` にする。既存のログインを切り替えるには、ログインし直すよう案内されている。Claude Code の `/web-setup` は、2.1.349 から期限付きトークンをアップロードせず GitHub 接続ページを開く。cloud セッションを使う人は 2.1.349 以上で `/web-setup` を行う（推測）。
3. Claude Code 2.1.349 の macOS の修正: ふたを閉じた MacBook が短いスリープ解除のたびに同じ長いリクエストを送り直し、一晩で使用量を使い切っていた。夜間にセッションを開いたままにする人は 2.1.349 以上に上げる。

---

## 根拠 URL（今回実際に読んだもの）
- https://github.com/anthropics/claude-code/releases （v2.1.349〜v2.1.351）
- https://github.com/anthropics/claude-code/releases/tag/v2.1.349
- https://code.claude.com/docs/en/changelog （先頭は 2.1.348 のまま）
- https://code.claude.com/docs/en/permissions.md （Read-only commands 節）
- https://claude.com/changelog
- https://claude.com/changelog/sign-in-with-claude-is-now-available
- https://platform.claude.com/docs/en/manage-claude/oauth-apps/sign-in-with-claude
- https://claude.com/resources/articles/connect-plugins-with-claude-account
- https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json
- https://github.com/cli/cli/releases
- https://github.com/cli/cli/releases/tag/v2.108.0
- https://github.com/github/github-mcp-server/releases
- https://github.com/nulab/backlog-mcp-server/releases
- https://github.com/google-gemini/gemini-cli/releases
- https://github.com/vitejs/vite/releases
- 二次情報（検索結果の要約のみ。本文は読んでいない）: `gh skill` の導入版・`--agent claude-code` オプション（man.archlinux.org ほか）、Gemini agent / minis の 12/9 発表

## 取得できなかった URL
- https://cli.github.com/manual/gh_skill （ENOTFOUND。セッションの許可ドメイン外）
- https://workspaceupdates.googleblog.com/ （ENOTFOUND。セッションの許可ドメイン外）
- 上の 2 つが失敗したため、workspace.google.com、blog.google、support.google.com、github.blog、docs.github.com、dart.dev は今回試していない
- 一部だけ読めたもの: github.com/anthropics/claude-code/releases の一覧（105,313 文字中 100,000 文字まで。v2.1.349 はタグのページで最後まで確認済み）、code.claude.com/docs/en/changelog（先頭 100,000 文字まで）、releases_linux.json（先頭 100,000 文字まで。最新のリリースは確認済み）

## 未確認の事項
- 2.1.349 の git status / diff / log の変更が、どのモード・条件で確認を求めるのか（changelog の文が二通りに読め、docs は未更新）
- Sign in with Claude を試すための Claude Console organization が社内にあるか
- `gh skill install --agent claude-code --scope project` が実際に `.claude/skills` に入るか
