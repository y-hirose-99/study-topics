# trend-scout メモ 2026-12-18（JST）

- 対象期間: reports/2026-12-17.md（12/17 朝）以降、おおむね 2026-12-17〜12-18
- 一次情報で動いたもの:
  - Claude Code **v2.1.352**（GitHub Releases 上 12/17 18:35、年・TZ 表示なし）。2.1.351 より新しいのはこの 1 版のみ
  - GitHub MCP Server **v2.4.1**（12/17 13:32、v2.3.0 からの比較。v2.4.0 の存在は確認できず）
  - claude.com/changelog の 12/17 付けエントリ 7 件
- 変化なし:
  - Flutter stable 3.50.3（Dart 3.14.3）/ beta 3.52.0-0.1.pre（Dart 3.15.0-235.1.beta）
  - gh v2.108.0 が Latest のまま
  - Backlog MCP Server v0.25.0 が Latest のまま
- Web: Next.js v16.5.3（12/17、バックポート）と v16.5.2 / v15.5.31（12/15 UTC、セキュリティ）。Vite は v8.4.4（12/15）のまま。Gemini CLI は v0.74.1（12/17、パッチ）

---

## 新規候補

新規は 2 件。どちらも強くはない。

### 1. MCP ツールの「引数」で止める: Claude Code 2.1.352 のパラメータ単位 deny / ask で、GitHub MCP の書き込み先リポジトリを絞る

- **概要**:
  - 2.1.352 で、settings ファイルの deny / ask ルールが MCP ツールの引数 1 つにマッチできるようになった。原文: "Added support in settings files for deny and ask rules on one parameter of an MCP tool, such as `mcp__github__create_pull_request(repo:acme*)`"
  - 同じ 12/17 に GitHub MCP Server v2.4.1 が出て、書き込み系ツールが増えた。PR の auto-merge（`enable_pull_request_auto_merge`、`pull_requests_granular` feature flag 配下）、Issue の planning status、Copilot task status など。読み取り専用の `list_code_quality_findings` も追加されている。
  - 「サーバーごと / ツールごと」ではなく「どのリポジトリなら書いてよいか」で ask / deny を分けられる。例: 本番リポジトリへの `create_pull_request` は ask、練習リポジトリはそのまま通す。
- **なぜ今話す価値があるか**: 12/17 に出たばかり。MCP で書き込み系を渡すときの不安（社内で Backlog MCP が保留になっている理由の 1 つ）に、設定ファイルで答えられる。
- **注意（要確認・推測を含む）**:
  - **docs と changelog が食い違っている。** permissions の「Match by input parameter」節には今も "To match a parameter on an MCP tool, pass a deny rule with `--disallowedTools`. When Claude Code loads a settings file, it skips any `mcp__` rule that has parentheses." とある（12/18 時点の docs 検索結果）。2.1.352 で settings 側が対応したが docs が未更新、と読むのが自然（推測）。リハーサルで settings に書いて効くか、`claude doctor` に skipped と出ないかを確認する。
  - docs 上のパラメータマッチの制約: 対象はトップレベルのスカラー引数のみ（ネストした値は不可）。1 ルールに 1 引数。`*` ワイルドカード。モデルが省略した引数にはマッチしない。allow ルールには使えない（deny / ask のみ）。いずれも組み込みツール向けの記述で、MCP にもそのまま当てはまるかは未確認。
  - GitHub MCP の引数名は `owner` / `repo` に分かれるツールが多い（`list_code_quality_findings` は owner と repo が必須）。changelog の例 `repo:acme*` が owner なのか repo 名なのかは、ツールのスキーマ次第。デモ前に実際の引数名を確認する（推測）。
  - TOP3「許可確認との付き合い方」の構成 3（MCP deny 書式）と重なる。単独枠にするか、TOP3 の 1 枚に吸収するかはリードの判断に任せる。Backlog MCP 保留枠（書き込み抑止）・Dependabot 枠の前提にも効く。
- **デモ案（推測）**: GitHub MCP を繋いだ状態で `"ask": ["mcp__github__create_pull_request(repo:prod-*)"]` を書き、練習リポジトリ宛ては素通り、`prod-` 宛ては確認が出るのを見せる。10 分程度で準備できそう。
- **根拠 URL**:
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.352
  - https://code.claude.com/docs/en/permissions#match-by-input-parameter
  - https://github.com/github/github-mcp-server/releases/tag/v2.4.1
  - https://github.com/github/github-mcp-server/pull/3986
  - https://github.com/github/github-mcp-server/pull/3564

### 2. Claude Whiteboards GA（12/17、Team は既定 ON）: 設計レビューやふりかえりのボードを Claude と共有し、doc / deck に起こす

- **概要**:
  - Whiteboards が 11 月の beta から GA になった（12/17）。チームでボードを共有して Claude とブレストし、Claude が付箋をテーマ別にまとめたり計画を書き出したりする。ボードは doc / deck に変換できる。
  - 対象は Free〜Enterprise。Team は「Enabled by default」。Enterprise は 1/6 から既定 ON（設定未選択の組織のみ）。Free はリンク・招待で共有できない。
  - 同日に Claude Sheets も GA（全プラン。Connected sheets、Dynamic sheets、ピボットなど。Google Sheets / Excel 連携には触れていない）。
- **なぜ今話す価値があるか**: Team 契約の社内では、GA と同時にもう使える状態のはず（推測）。新しい Projects / Explore と違い、Owner の操作は要らない。
- **弱いところ**: 開発に直結しない（実務への効きは 2 程度、推測）。社内公式 AI は Gemini なので、Google Workspace の共有ドキュメントとの棲み分けの話になりやすい。ふりかえり・設計レビューの進め方として 5 分の LT が妥当（推測）。過去テーマ「Markdown → PPTX」と同じく資料作成の話に寄ると重なるので、deck 変換を主役にしない。
- **根拠 URL**:
  - https://claude.com/changelog/claude-whiteboards-is-now-generally-available
  - https://support.claude.com/en/articles/18324319-get-started-with-claude-whiteboards
  - https://claude.com/changelog/claude-sheets-is-generally-available

### 見送ったもの（候補にしていない）

- **Quick write（Claude Desktop で、カーソル位置に音声入力、beta、12/17）**: 対象が Free / Pro / Max / Ultra で、Team の記載がない。device policy のある端末は管理者が有効化するまで OFF。日本語対応の記載もない。根拠: https://claude.com/changelog/dictate-with-quick-write
- **Connect multiple Google accounts（12/16）**: Free / Pro / Max の beta で、Team は対象外。
- **Motion GA / Claude Data / Smart Reports MCP / Enterprise Frontier Safeguards / MCP tunnels GA / Security center / PowerPoint・Word**: Enterprise・API・3P 向けか、開発に関係しない。
- **Claude Code 2.1.352 のその他**: `/diff` のリポジトリ別タブ（`/add-dir` や複数リポジトリのフォルダ）、macOS sandbox の `sandbox.network.allowLocalPorts`、Google Cloud（Anthropic managed）での `/fast`、`/claude-api` skill の Rust 対応、`OTEL_LOG_TOOL_NAMES`、`pluginRedirects`（managed）。どれも単独では薄い。
- **Next.js v16.5.2 / v15.5.31（12/15 UTC、セキュリティ）**: High の修正を含む（Server Action のリダイレクト連鎖での認証情報漏えい、`distDir` の扱い、HEAD での DoS など）。勉強会ネタではなく、社内に Next.js があれば即時周知。v16.5.3（12/17）は `@next/mcp` の再公開などのバックポートのみ。根拠: https://github.com/vercel/next.js/releases
- **Gemini CLI v0.74.1、Vite v8.4.4**: 小さな更新。

---

## 既存候補の更新

### TOP1 `/code-review` + `/loop`
- **2.1.352 で `/code-review --stack` を追加。** 原文: "Added `/code-review --stack` to review a branch and those it is stacked on in one run, with findings grouped by branch. With `--comment`, each finding goes to its own branch's pull request"。docs（code-review-local.md）には 12/18 時点で `--stack` の記載なし。docs にあるのは「Graphite / git-town の stack を検出すると親ブランチと比べる（v2.1.347〜）」のみ。デモには入れず、想定問答向き（推測）。
- **2.1.349 の git 確認の回帰を修正。** 原文: "Fixed git commands asking every time below a home folder that is a git repository: the prompt now names a command that lets you trust that repository and end the questions (regression in 2.1.349)"。ホームフォルダ自体が git リポジトリの環境だけの話。リハーサルメモ「トップフォルダで起動」は維持でよい（推測）。
- **`claude -p` と VS Code でも、Opus 5.5 / Fable の max 未満が小さな指摘を隠す。** 原文: "Changed `/code-review` in `claude -p` and VS Code, on Opus 5.5 and Fable below max effort, to look for missed bugs and hide minor findings; `--include-nits` or `--include-pre-existing` shows them"。docs は「VS Code は v2.1.348 から」と書いており、changelog と版がずれている。
- `X=1; ls` のような変数代入付きコマンドが、セッション序盤に一瞬確認を求める（`-p` では拒否される）回帰を修正（2.1.333 からの回帰）。
- 自分で予約した wake-up が、誰も始めていない `/loop` として走ることが多かった不具合を修正。原文: "Fixed wake-ups that Claude schedules for itself often running as a `/loop` that nobody started"。
- 案 A の固定版の候補が 2.1.352 に増えた。修正量が多い版なので、固定するならリハーサルをこの版でやり直す（推測）。
- docs 上で、effort を指定しないと前回指定した値（前のセッションの値も含む）を使い、`Reusing high effort, the level you typed last time` と表示される。既存メモ「effort 明示」の根拠になる。

### TOP3 許可確認との付き合い方
- **MCP ツールの括弧付きルールが settings で使えるようになった（2.1.352、上の新規候補 1）。** 既存メモの落とし穴「括弧付き `mcp__` ルールは読み飛ばし」は **2.1.352 以上では当てはまらない可能性が高い**。ただし docs（permissions「Match by input parameter」）は今も "When Claude Code loads a settings file, it skips any `mcp__` rule that has parentheses." のまま。スライドで断定せず、デモ版で確認する。
- auto mode: 安全チェックに引っかかった再帰削除は、ask ルールが掛かっていてもブロックする。原文: "Changed auto mode to block a recursive delete that its safety check flags even if an ask rule covers it, where you can allow a blocked command; the rule's prompt opens once you allow a retry"。想定問答向き。
- 危険な `rm` に No と答えたあと、Claude が「なぜ止められたか」を見られない不具合を修正（Opus 5.5 以降）。
- managed settings の `PreToolUse` hook が、ツールにない項目を `updatedInput` で返すと組み込みツールが拒否される不具合を修正。
- `/mcp` で、プロジェクトの `.mcp.json` のうち承認待ち・拒否済みのサーバーと、それぞれの対処が表示されるようになった。
- **周知（社内プロキシ / 社内 CA、前回からの継続確認事項に関係）**: 原文 "Changed soon (January 5, 2027 or later): all paid subscriptions behind a proxy or custom CA will send some requests to paths under `/v1/messages/`. Proxy rules should match the `/v1/messages` prefix"。Pro / Max / Ultra でカスタム証明書・TLS 設定がある場合は 2.1.352 で先行して変わる。Team も 1/5 以降は対象になると読める。社内プロキシのルールが `/v1/messages` の完全一致なら、前方一致に直す必要がある。

### 次点 VS Code（ターミナル読み取り + Fix / Resolve）
- 2.1.352 の [VSCode] 修正: 提案 diff の後で Claude Code のターミナルタブを押し、diff タブを閉じて Save すると、自分の変更ごと却下される不具合。Search などから開いた提案 edit の残りタブに打った内容が保存で消える不具合（そのタブは read-only に）。別セッションでモードを選ぶと、リロード時に Manual mode が外れる不具合。他拡張との相性で "toUpperCase is not a function" が出る不具合（#116393）。サインイン期限 3 日前の警告も追加。
- デモの最低版を 2.1.352 に上げるかはリードの判断。Fix / Resolve のデモで diff を保存する流れがあるなら、上げた方が無難（推測）。

### Backlog MCP Server（保留）
- 新しい版はなし（v0.25.0 のまま）。
- 書き込み抑止の書き方の選択肢が増えた（2.1.352 の MCP 引数ルール）。例: `mcp__backlog__add_issue(projectId:...)` のような project 単位の ask。引数名は Backlog MCP 側のスキーマで要確認（推測）。

### Dependabot のアラート棚卸し（GitHub MCP Server、保留）
- GitHub MCP Server **v2.4.1**（12/17）。Dependabot まわりで利用者から見える変化は確認できなかった（#3997 はこのリポジトリ自身の Dependabot 設定のまとめ方の変更と推測）。
- 新ツールは `list_code_quality_findings`（読み取り専用、`code_quality` toolset、既定 toolset は変更なし）と `enable_pull_request_auto_merge`（書き込み、`pull_requests_granular` feature flag 配下）。リポジトリ識別子をツール実行前に検証するようにもなった（#4126）。
- 2.1.352 の引数ルールで `update_dependabot_alert` をリポジトリ単位で ask にできる可能性がある（推測）。

### Skills over MCP（保留）
- GitHub MCP Server v2.4.1 のノートに skills の変更は見当たらない。

### plugin 配布（保留 10）
- 2.1.352 の `pluginRedirects`（managed setting）。原文: "organizations can move users from a plugin to a vetted copy in a marketplace they manage, keeping its enabled state and non-secret options"。管理者向けで本案の軸（`.claude/skills` 配置）には直接効かない。
- server-managed settings で有効にした plugin が、VS Code / Desktop で MCP・skills・agents なしで読み込まれる不具合を修正。

### Remote Control（保留）
- 2.1.352 で、`/remote-control` ダイアログを開いている間はメッセージに返事しない不具合と、サブフォルダ移動後にファイルリンクが開かない不具合を修正。`claude remote-control` のフォルダ信頼の質問が、No から始まるメニューに変わった。MCP events の購読が、Remote Control / VS Code / Desktop で 30 分で切れなくなった。

### cloud scheduled task（保留）
- 2.1.352 [Claude Code on the web]: 組織が止めたモデルを使う定期タスクは、Opus に切り替わらず、許可された最新の同系統モデル（例: Sonnet）で動くことが多くなった。Stop 直後に通知のせいでターンが勝手に始まる不具合、idle で止まった cloud セッションで編集・Rewind が失敗する不具合を修正。GitHub 接続なしで進める「Skip for now」（一部の Team / Enterprise メンバー向け）を追加。

### Gemini agent と minis（保留・一次情報待ち）
- **一次情報が初めて読めた**: cloud.google.com のブログ（2026-12-09）。workspace.google.com は今回も ENOTFOUND。
  - "Starting December 9, the Gemini agent begins a phased global rollout across web and mobile, with a native desktop app coming soon."
  - "existing customers will begin seeing it roll out in their accounts over the coming weeks"（既存の Workspace 顧客）。既存組織は Gemini Beta program で先行利用できる。
  - "Personal and team minis are in preview now and will be rolling out over the next 10 days."（12/9 から 10 日、つまり 12/19 ごろまで、と読める）
  - 新しい管理コンソールで、agent・connector・skill・plugin の確認・ブロック、モデルの利用可否、利用量の監視ができる。管理者は Claude Opus 5.5 / Sonnet 5.5 を opt-in できる。
  - 「New Google Workspace Business customers get the Gemini agent built right into Workspace apps」。既存エディションごとの対象は、この記事でも明記されていない（断定しない）。
- 二次情報の「12/9」は一次情報で裏付けが取れた。減点（二次情報のみ）は外せる可能性がある（リード判断）。社内テナントで有効かは未確認のまま。
- 根拠: https://cloud.google.com/blog/products/ai-machine-learning/whats-new-gemini-agent

### gh / `gh event listen`（保留）
- gh は v2.108.0 のまま。変化なし。

### Flutter 3.50 移行（TOP2）/ SwiftPM / Flutter 3.52 beta
- 変化なし（stable 3.50.3、beta 3.52.0-0.1.pre は 12/12 01:12Z のまま）。

### Claude の Projects / Duet / Explore（保留・却下）
- claude.com/changelog の 12/17 付けに、これらの既定 ON の変更・延期の告知はない（変化の新情報なし）。

---

## 取得できなかった URL

- ENOTFOUND: https://workspace.google.com/blog/ja/ai-and-machine-learning/gemini-agent-comes-standard-with-google-workspace
- 一部だけ読めたもの:
  - https://github.com/anthropics/claude-code/releases （100,000 / 105,615 文字まで。v2.1.352 はタグページで全文確認済み）
  - https://code.claude.com/docs/en/permissions.md （出力が大きすぎ、直接は確認していない。該当節は docs 検索 https://code.claude.com/docs/.well-known/search?q=MCP%20tool%20parameter%20deny%20rule で原文確認）
  - https://github.com/github/github-mcp-server/releases/tag/v2.4.1 （要約のみ、逐語は取れていない）
  - https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json （先頭 100,000 文字。最新版の確認には十分）
- 今回は試していない（ENOTFOUND が続いているため）: github.blog、docs.github.com、dart.dev、cli.github.com、firebase.google.com、code.visualstudio.com、workspaceupdates.googleblog.com
- 補足: cloud.google.com は今回取得できた（これまでの「Google 系は ENOTFOUND」の例外）。
