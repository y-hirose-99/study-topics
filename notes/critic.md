# critic 判定メモ 2026-12-11（JST）

- 対象: notes/trend-scout.md と notes/practitioner.md の新規候補 2 件（2 人とも同じ 2 件を出している）と、既出候補の更新
- 結論: **採用可 0 / 条件付き（次点と統合）1（A: VS Code のターミナル・タブ読み取り）/ 却下 1（B: Claude Duet。勉強会ではなく Owner への周知に回す）**
- TOP3（18 / 17 / 16）の点は変えない。A を単独で TOP3 に入れることはしない（16 で TOP3 の 16 と同点。新しさ以外で上回らない）。A を VS Code 次点と統合したうえで、社内の VS Code 利用者が半数以上だと確認できれば 17 になり、TOP3 と入れ替える価値がある（条件は下に書く）
- 確認方法: WebFetch で原文を取得した（1 回に引用できるのは 125 字まで）。原文で確認したものと、要約経由のものは分けて書く

---

## 0. 一次情報で確認した事実

### Claude Code 2.1.345
- リリースページ（github.com/anthropics/claude-code/releases/tag/v2.1.345）の表示は「10 Dec 22:04」（年の表示はない）。trend-scout・practitioner の 2026-12-10T22:04:55Z（JST 12/11 07:04）と矛盾しない
- docs の changelog（code.claude.com/docs/en/changelog）の先頭は **2.1.345（December 10, 2026）**。前回は先頭が 2.1.340 だったが、2.1.341 も docs に載った
- 新規 A の原文: "[VSCode] Added tools that let Claude see your recent terminal commands with their output, and list your open tabs; permission rules can make each ask, or turn it off"（リリースページと docs の changelog で一致）。**ツール名 `getTerminalCommands` はリリースノートにはない。** ツール名の根拠は vs-code-guide.md だけ
- **docs の changelog の 2.1.339 節には、ターミナル・タブ・ツール名に触れた bullet がない。** docs の「Requires extension version 2.1.339 or later」は、changelog と食い違ったまま。理由は不明（推測: 2.1.339 に入ったコードを feature flag で止めていて、2.1.345 で公表した。troubleshooting に「feature flag を取らないセッションでは使えない」とあることとは合う。ただし確認できていない）

### vs-code-guide.md の「Let Claude read your terminal commands and open tabs」（原文で確認）
- 対象は chat panel だけ（"In the chat panel, Claude can look up what you ran in VS Code's integrated terminal and which files you have open."）
- 確認の出方: Manual / Accept edits のときは既定で聞く（"The **Allow reading this terminal text?** prompt shows the text Claude would receive."）。Auto / Plan / Bypass では "Claude might not ask." ただし `Read` の deny ルールがあれば、ターミナルを読む前に聞く
- WARNING: "The VS Code extension masks likely secrets in the output Claude looks up but can miss some." / "`Read` rules, hooks on the `Read` tool, and the sandbox don't filter terminal text."
- getTerminalCommands が返すもの: "Recent commands started in a workspace folder, in terminals that are still open, with their exit codes and the end of their output"
- getOpenEditors が返すもの: ワークスペース内のファイルのパス、表示中の行番号、未保存かどうか
- ask / deny の JSON 例（ask に getTerminalCommands、deny に getOpenEditors）は 2 人の報告どおり。開いているファイルと選択範囲は、これらのツールとは別経路で Claude に渡る（止めるには Attach Open File / Attach Selection を OFF にする）
- **permission-modes.md（原文）: "auto mode is the built-in starting permission mode for interactive terminal and VS Code sessions"（v2.1.283 以上）。** 拡張は `claudeCode.initialPermissionMode` → 前回選んだモード → `permissions.defaultMode` → 組み込み既定 の順で開始モードを決める。プロジェクトの `.claude/settings.json` は開始モードに使わない。Team では Auto が既定で ON（管理者は `permissions.disableAutoMode` で止められる）
  - → **何も設定していない VS Code 利用者の多くは Auto で始まる。つまり、ターミナルの出力が確認なしで読まれる可能性がある。** trend-scout の読みは docs と合っている。デモで確認画面を出すには、Manual に切り替える必要がある

### vs-code-troubleshooting.md の「Claude can't see your terminal commands or open tabs」（原文で確認）
- シェル統合が必要。"isn't available in Command Prompt or in Windows PowerShell under its default execution policy"
- Attach Open File が OFF だとタブの一覧は取れない
- "terminal and tab access is unavailable on Amazon Bedrock and in other sessions that skip feature flags"（telemetry OFF もここに入る）
- `claudeProcessWrapper` を設定していると使えない
- practitioner の記述は全部原文と一致した

### 2.1.345 のその他の bullet（リリースページで確認したもの）
- `/code-review`: "Fixed `/code-review` asking for permission at every read when the branch or commit isn't checked out"
- scheduled task: "Fixed subagents in a scheduled task getting the whole task and sometimes doing all of it (#115578)"。cloud: "Improved one-time, Run now and API-triggered scheduled task runs: most that hit a temporary problem while starting are now retried instead of failing"
- auto mode: "Changed auto mode to ignore approvals from hooks of skills, commands and agents; hooks in your settings and plugins can still approve"。"Changed auto mode to check sandboxed Bash commands like any other: `sandbox.autoAllowBashIfSandboxed` no longer approves them, and an ask rule on all of `Bash` asks for them too"
- sandbox: `sandbox.allowManagedExcludedCommandsOnly` を追加。"Changed (breaking, since 2.1.283) managed `sandbox` settings that hold an invalid value: they're no longer ignored, and can restrict commands or stop startup. `claude doctor` lists most such values"。ほかに、sandbox が PATH 上の `@anthropic-ai/sandbox-runtime` を探すようになった（Java のツールがネットワークを失った場合の案内あり）、Desktop の `allowedWorkspaceFolders` だけで sandbox を ON にしている場合は SSH / クラウドのログインが再び読める、の 2 件
- hooks: "Fixed background hooks failing silently: you now see when one fails, and Claude gets the message of an `async` hook that exits with code 2"
- VS Code: "Fixed pressing Enter twice, after typing a message under a permission prompt, approving the request"、"Fixed a chat taking the keyboard from the file or chat you type in when its permission prompt closes by itself"、"Improved permission prompts and questions in a short chat panel: No and Submit are less often out of view"
- Remote Control: 「許可確認で永遠に待つ / モデル切り替えを無視する / 選んだ permission mode を置き換える」の修正（cloud と共通）、「時計が進んだ PC で 1 回拒否するとセッションが終わる」と「`claude remote-control` がログに画面制御コードを書く」の修正、「閉じている間に名前を変えると古い名前のまま」の修正、Fast mode スイッチ（2.1.340 以上が必要）、実行中サブエージェントのパネルのメッセージ欄（Remote Control は 2.1.339 以上が必要）
- plugin: 「marketplace が読めないと名前変更で uninstall される」修正、「Claude Code を一度も開いていない PC で公式 plugin の `claude plugin install` が失敗する」修正、Bitbucket の SSH 移行への対応
- その他: Node.js 18 / 20 の `npm install` で 2.1.197 が入る件の修正、Windows で日本語・中国語・韓国語のコマンド出力が文字化けする件の修正、`claude login` / `claude logout` が `claude auth login` / `claude auth logout` に誘導するだけになった件
- **critic が確認していないもの**（リリースページから抜き出す質問に入れていない。「ない」とは言っていない）: managed の `permissions.webFetchAllowRulesSkipAsk`、VS Code の「セッション一覧が MCP サーバーとセッションの hook を起動する」修正、cloud の「See how to fix」カード、plan mode の変更、`/release-notes` → `/changelog` の改名

### 2.1.341 の Remote Control（前回は未照合。今回、docs の changelog の原文で確認）
- "Remote Control: Fixed the connection ending after one refused request, and Claude starting again by itself after you press Stop all tasks"
- "Remote Control: Fixed session titles changing after a reconnect, and new names not reaching VS Code or the Claude apps"
- "Remote Control: Fixed phones and the web not telling you when a safeguard switched the conversation to another model"
- → practitioner の報告と一致する。「Remote Control: Fixed」で始まる行は 3 つで、1 行目には修正が 2 つ入っている（数え方の違いなので、どちらの数え方でもよい）。cloud の "showing as finished while subagents were still working" は practitioner がリリースページの原文を引用している。critic は今回、再照合していない

### Flutter
- releases_linux.json: **3.50.3 stable（2026-12-10T23:52:27Z、Dart 3.14.3）**、3.50.2（2026-12-05T00:07:12Z、Dart 3.14.2）、beta は 3.51.0-0.3.pre（12/2）のまま
- CHANGELOG の 3.50.3 節: Gradle の `distributionUrl` にハイフン、`OverlayPortal`（Material `Slider` など）を push したルートや dialog の中で使ったときの問題、Impeller の `toImageSync` / `Picture.toImage`、Windows の `flutter test` が `PathExistsException`、Linux Wayland のスケーリング、macOS の AppleDouble（`._*_test.dart`）、iOS 27 以降の VoiceOver、Dart 3.14.3。**gen-l10n・localizations・AppLocalizations・#191072・material_ui / cupertino_ui への言及はない**（WebFetch で明示的に確認）。gen-l10n の修正は 3.50.2 節にだけある
- trend-scout は Wayland と AppleDouble を、practitioner は Wayland を挙げていない。どちらも TOP2 の主題には関係しない

### Claude Duet
- changelog（Dec 10, 2026）: "Available on Pro, Max, Ultra, and Team plans."、"On Team plans, it turns on December 17, 2026, and owners can turn it on sooner or keep it off."、"but it won't always ask first, for example when it runs a task you've scheduled."、EEA・UK・スイスでは使えない。**changelog は Gmail や Calendar などのアプリ名を挙げていない**（"connected tools like your email and calendar" だけ）。アプリ名の根拠は support 記事。research preview の開始日は書かれていない
- support 17631495:
  - 「You can access Claude Duet in the following locations:」の一覧に **Japan がある**（WebFetch によると Jamaica と Jordan の間）。一覧全体を原文で引用はしていない
  - "Some organizations, such as those that turned off network egress or turned on trusted devices, aren't turned on automatically."
  - "Claude Duet may make small changes without asking, like saving an email draft or adding a calendar event with no guests."
  - 接続は本人が 1 つずつ始める。すでに Claude に接続しているアプリは、そのまま使われる
  - Team のデータ削除: Owner が Duet を OFF にしてから、Organization settings > Data and privacy で行う。削除は 7 日後に始まり、取り消せない
- **Google Calendar の書き込みは、Anthropic の一次情報どうしで食い違っている（practitioner の懸念は正しかった）**:
  - claude.com/docs/connectors/google/calendar.md: "Claude reads your calendar only; it can't create or change events or send invitations." / "The connector is read-only"
  - claude.com/marketplace/connectors/google-calendar: 「create and update events, respond to invitations」とあり、ツール一覧に `create_event` / `update_event` / `delete_event` がある
  - support の Duet 記事: 「ゲストなしの予定を確認なしで追加し得る」
  - → どれが現状かは判断できない。**「予定を勝手に作る / 作れない」のどちらも断定しない**
  - さらに docs には "On Team and Enterprise plans, an Owner or Primary Owner enables it for the organization before members can connect." とある。**Team では、Google Calendar コネクタ自体を Owner が有効にしないと接続できない**（Gmail / Drive も同じかは今回確認していない）
- claude-duet-safety-privacy-and-security: 定期実行は "won't always ask first"。会話履歴と memory は、削除するかリセットするまで残る。アプリの接続を切っても、すでに覚えた内容は memory をリセットするまで残る。Team の管理者向けの記述はない。確認の頻度は書かれていない（trend-scout の「数時間おき」は、今回の取得範囲では裏付けが取れていない）

---

## 1. 新規候補 A: VS Code で Claude がターミナルのコマンドと出力・開いているタブを読む（2.1.345）

**判定: 条件付き（単独では出さない。次点「VS Code 拡張 Fix / Resolve」と統合し、こちらを主軸にする）**
**critic の採点（単独）: 新しさ 5 / 実務 3 / 15分 4 / デモ 4 = 16**（trend-scout の 16 に同意。practitioner の 17 は採らない）

### 既出チェック
- 過去テーマ（Claude × Flutter の実践、Copilot → Claude、Markdown → PPTX）とは重ならない
- **次点「VS Code 拡張 Fix with Claude Code / Resolve Merge Conflicts」（16）と、対象者（VS Code の chat panel を使う人）が完全に同じ。** 別の枠で出すと、同じ人に向けて VS Code 拡張の話を 2 回することになる → 統合する
- TOP3（許可確認）とも一部重なる（MCP ツールの ask / deny の書式、「Read deny では隠れない」）。同じ回に出すなら、ルールの説明は TOP3 に寄せる

### 根拠チェック
- 一次情報（リリースページ、docs の changelog、vs-code-guide.md、vs-code-troubleshooting.md、permission-modes.md）で裏付けが取れた。2 人の記述に事実の誤りはない
- docs の「2.1.339 以上」と changelog の「2.1.345 で Added」は、実際に食い違っている（docs の changelog の 2.1.339 節に該当する bullet はない）。**スライドには「2.1.345 で追加」とだけ書き、2.1.339 という数字は出さない。** デモは 2.1.345 以上で行う

### 時間チェック
- 要点は 3 つに収まる（何が読まれるか / デモ / 止め方と使えない条件）。前提知識もほとんど要らない
- ただし、practitioner の構成 3 には「使えない条件 4 つ（シェル統合 / Attach Open File / feature flag・telemetry / process wrapper）」が入っていて詰め込みすぎ。条件は「シェル統合がない端末（コマンドプロンプト、既定の Windows PowerShell）と telemetry OFF」の 2 つに絞り、残りは想定問答に回す

### 対象チェック（実務 3 にした理由）
- 使えるのは VS Code の chat panel だけ。CLI でターミナルから使う人、Android Studio / IntelliJ / Xcode の人には関係しない。社内の VS Code の利用率は未確認
- **Flutter のデモ案に落とし穴がある（推測を含む）**: Dart / Flutter 拡張から実行した `flutter run` やデバッグ実行の出力は、統合ターミナルではなく Debug Console に出るのが普通で、このツールは読まない（ツールが読むのは「ワークスペースのフォルダで開始し、まだ開いている統合ターミナル」のコマンドだけ）。デモでは、統合ターミナルで `flutter analyze` / `flutter test` を手で打つ必要がある。「普段のデバッグ実行の失敗も聞ける」と言わない
- 秘密の扱いが絡むので、「便利」だけで終わらせられない。**既定の Auto（v2.1.283 以上の VS Code）では、確認なしでターミナルのテキストが渡る可能性がある。** これはむしろ周知の価値になる（下の 4）

### デモチェック（4 にした理由）
- 準備は 30 分以内で済む（失敗するコマンドを 1 つ用意するだけ）
- 減点した理由: 確認画面を見せるには、Auto から Manual に切り替える必要がある（既定のままでは出ないことがある）。Windows のデモ機では、pwsh か Git Bash を用意する必要がある。telemetry OFF の端末では動かない
- **practitioner の「ダミーの `API_KEY=...` を echo して、マスクされるかを見せる」は外すこと。** docs は「マスクは漏れがある」と明記している。舞台でマスクされなかった場合、「秘密が漏れる機能」に見える。マスクの話はスライド 1 枚で済ませる

### 統合案（出し直し条件）
1. タイトル案: 「VS Code の Claude にコピペをやめさせる: ターミナル読み取り（2.1.345）と Fix with Claude Code」
2. 構成: (1) 3 分: 何が読まれるか。既定の Auto では聞かずに読むことがある (2) 8 分: デモ 2 本。統合ターミナルで `flutter analyze` か `npm test` を失敗させ、「なぜ落ちた？」と聞く（Manual で確認画面を見せる）→ Fix with Claude Code で直す (3) 4 分: 止め方は ask ルール 1 行。使えない条件は 2 つ。Resolve Merge Conflicts は 1 枚の紹介にとどめる（デモはしない。2.1.339 以上が必須で、merge editor の状態に依存するため）
3. デモは 2.1.345 以上で行う（Enter 2 回で承認される不具合の修正があるため）。デモ用のリポジトリは事前に信頼済みにしておく（2.1.341 から）
4. 統合した場合の点: 新しさ 5 / 実務 3 / 15分 4 / デモ 4 = **16**。**社内の Claude Code 利用者の半数以上が VS Code の chat panel を使っていると確認できれば、実務 4 で 17 になり、TOP3（16）と入れ替える価値がある。** 確認できなければ 16 のまま。TOP3 とは同点なので、ずっと TOP3 にいる候補を新しい候補で押し出す理由にはならない。次点の筆頭にする
5. 「怖い機能」に見せない。結論は「渡す前に見たいなら Manual にするか、ask ルールを 1 行書く」

### TOP3（許可確認）への波及（1 行まで）
- 構成 1 の sandbox の 1 枚に「VS Code のターミナル読み取りは、`Read` の deny・hook・sandbox では隠れない（docs の WARNING）」を 1 行足してよい
- 構成 3 の MCP の deny 書式の例として、`mcp__claude-vscode__getTerminalCommands` を ask にする例を使ってよい。**ただし注意: backlog に記録済みのとおり、`_` を含むツール名は誤ったルールの検査対象外。このツール名を打ち間違えても警告が出ない。** デモでこのルールを打つなら、コピペで入れる

---

## 2. 新規候補 B: Claude Duet の Team 提供（12/17 に既定 ON）

**判定: 却下（勉強会ネタとしては。中身は Owner への周知と、backlog の Owner 確認事項に統合する）**
**critic の参考採点: 新しさ 4 / 実務 2 / 15分 3 / デモ 1 = 10**（trend-scout 14、practitioner 13 から下げた）

### 却下の理由
1. **参加者が勉強会の後に試せない。** 前提が 4 つ重なる。(a) Owner が「Enable now」を選ぶか、12/17 まで待つ。(b) Team では Google Calendar コネクタを Owner が組織で有効にしないと、メンバーは接続できない（connectors docs）。(c) Google Workspace 側で外部アプリの OAuth が制限されていれば接続できない（推測）。(d) 社内の公式 AI は Gemini で、Claude に Workspace のデータを渡してよいという社内の合意が確認できていない
2. **デモが作れない（デモ 1）。** 社用のメールや予定は画面に出せない。デモ用の Google アカウントを、会社の Claude Team に接続してよいかどうかも社内ルール次第。提案が出るまでの時間は公式に書かれていない（trend-scout の「数時間おき」は、今回の取得範囲では裏付けがない）。録画で済ませるならスライドだけと同じ
3. **エンジニア向けの技術共有にならない（実務 2）。** 業務メールとカレンダーの話で、モバイル / Web / インフラのどの開発作業にも直結しない
4. **「何を勝手にやるか」の中核に、一次情報どうしの食い違いがある。** Google Calendar コネクタの docs は「読み取りのみ」、marketplace は `create_event` あり、Duet の support 記事は「ゲストなしの予定を確認なしで追加し得る」。発表者がどれを言っても、誤りになる可能性がある
5. 新しさは 5 ではなく 4 にした。research preview は 2026-10 下旬から（二次情報のみ）なので、機能自体は約 2 か月前からある。新しいのは Team への提供と既定 ON だけ

### 2 人の記述の誤り・補足
- **日本は対象国の一覧に入っている**（support 記事で確認）。trend-scout の「推測では含まれる」は確定に変えてよい
- trend-scout の「接続例は Gmail / Google Calendar / Google Drive / Slack」の根拠は changelog ではなく、support 記事
- practitioner の構成 3 の「下書き保存やゲストなしの予定追加は聞かずに行われ得る」は、support 記事の原文どおり。ただし上の食い違いがあるので、言うなら「support 記事にはそう書いてある」まで
- 「重要な操作は必ず確認する」とは言わない（changelog: "it won't always ask first, for example when it runs a task you've scheduled"）。2 人ともこの点は守れている
- support 記事の "auto mode checks important actions" は、Claude Code の auto mode と同じ仕組みだとは書かれていない（practitioner の注意どおり）

### 出し直し条件
- Owner が Duet を ON にし、Google のコネクタも組織で有効にしていること。社内で Claude に Workspace のデータを渡してよいと合意されていること。Google Calendar の書き込みの可否を実機で確認したこと。そのうえで「エンジニアの定型作業（例: 障害対応の予定とメールの下書き）」を軸にするなら 13 程度（推測）。それでもデモは 2 にとどまる

### Owner への周知（勉強会とは別、急ぎ）
- 「Claude Duet は Team で 12/17 に既定で ON（Japan は対象国）。止めるなら Organization settings > Products > Claude Duet で Keep disabled を選ぶ。network egress を OFF にしているか、trusted devices を ON にしている組織は自動では ON にならない。メールの下書き保存などの小さな変更は確認なしで行われ得る。予約したタスクは毎回は聞かない。Google Calendar の書き込みの可否は、Anthropic の docs と marketplace で記述が食い違っている」
- 新しい Projects と同じ 12/17。Explore の次に、Projects と一緒に聞く（2 人の提案に同意）

---

## 3. 既出候補への影響（点の変更はなし）

| 候補 | 現在 | 判定 | 理由・対応（原文で確認できた範囲） |
|---|---|---|---|
| TOP1 `/code-review` + `/loop` | 18 | 据え置き | 2.1.345 の修正「branch or commit isn't checked out だと読むたびに許可を求める」は確認済み。2.1.332 固定のデモでは、**レビュー対象のブランチを checkout してから実行する**（リハーサルメモ。practitioner に同意）。#115578 は "subagents in a scheduled task" とあるだけで、`/loop` が対象かは書かれていない（メモのみ）。最新版でデモする場合は、plan mode と「質問した後の動き」の変更で手触りが変わる（critic は原文未照合） |
| TOP2 Flutter 3.50 移行 | 17 | 据え置き。結論の言い方を変える | 3.50.3 に gen-l10n の修正はない（確認済み）。**結論は「3.50.2 以上。これから上げるなら最新の 3.50.3」にする。** スライドの事実は「修正は 3.50.2 で入った」のまま変えない。**デモの版は、3.50.1（失敗）→ 3.50.3（直る）に変えることを推奨する。** 理由: ja が直るかのリハーサルがまだ済んでいない（backlog の人間への確認 4 が未回答）ので、どうせやり直すなら、参加者が実際に入れる版で確かめるほうがよい。3.50.3 で ja が直らなければ、3.50.2 で再確認し、それでも直らなければ前の構成（3.50.1 + 回避策 (1)）に戻す。3.50.3 のその他の修正（Gradle のハイフン、Windows / macOS の `flutter test`）は、TOP2 のスライドに入れない（入れても「3.50.0 は使わない」の行に足す 1 行まで） |
| TOP3 許可確認との付き合い方 | 16 | 据え置き。1〜2 行足す | (1) 構成 1 の sandbox の 1 枚に「VS Code のターミナル読み取りは、Read の deny・hook・sandbox では隠れない」を 1 行。(2) 構成 3 の MCP の deny 書式の例に `mcp__claude-vscode__getTerminalCommands`（打ち間違えても警告が出ないので、コピペで入れる）。(3) 2.1.345 の "auto mode to ignore approvals from hooks of skills, commands and agents"（確認済み）: **構成 3「チームでの配り方」で、skill の frontmatter に hook を入れて配る案を出すなら、auto mode ではその hook の「承認」が無視されると 1 行足す**（ブロックが効くかどうかは原文に書かれていないので、言わない）。`PreSkillShellCommand` は settings に書く hook なので、対象外と読める（推測）。(4) sandbox の `autoAllowBashIfSandboxed` の変更と、managed `sandbox` の不正値で起動が止まる（breaking）件は、口頭補足と周知まで。(5) `async` hook の exit 2 のメッセージが Claude に届く・失敗が見える件は、hook デモのリハーサルメモ。実務 3 は据え置き |
| 次点 VS Code 拡張 Fix / Resolve | 16 | **A と統合（A を主軸、Resolve は 1 枚の紹介に格下げ）** | Enter 2 回で承認される不具合の修正と、フォーカスを奪う不具合の修正は確認済み → デモは 2.1.345 以上。統合後の点と条件は 1 に書いた |
| cloud scheduled task | 13 | 据え置き | One-time / Run now / API 起点の実行が再試行される件は確認済み。機能の追加ではない |
| Remote Control | 12 | 据え置き | 2.1.345 の修正（許可確認で永遠に待つ件など）は確認済み。2.1.341 の 3 行も原文で確認した（上の 0）。Owner の条件は変わらない。デモするなら 2.1.345 以上（practitioner に同意） |
| plugin 配布 | 11 | 据え置き | 2.1.345 の plugin の修正 2 件と Bitbucket の件は確認済み。practitioner の「`.claude/workflows/` で配る」は、workflows.md を critic は今回見ていないので未確認。dynamic workflows には Team の利用上限を早く使う注意がある（practitioner の報告）ので、配る道具の例に入れるとしても慎重に |
| Backlog MCP / gh / GitHub MCP / runner-images | 16 / 14 / 14 / 15 | 据え置き | critic は今回取得していない（v0.24.3 は依存更新のみ、gh v2.107.0 に `event listen` の言及なし、という 2 人の報告に矛盾はない） |
| Computer use / Projects / Explore（Owner 確認事項） | 13 / 13 / 15 | 据え置き | Owner 確認事項に Duet を足す。急ぐ順は Explore（既定で ON）→ Duet と Projects（どちらも 12/17） |

---

## 4. 勉強会とは別に周知すべき事項（急ぎ順。原文で確認済みのものだけ）

1. **Claude Team の Owner へ: Claude Duet が 12/17 に既定で ON**（上の 2 の周知文）。Explore の確認と一緒に
2. **VS Code で Claude Code を使っている人へ（2.1.345）**: chat panel の Claude が、統合ターミナルのコマンドと出力の末尾、開いているタブを読めるようになった。**VS Code の既定は Auto なので、確認なしで読まれることがある。** 拡張はそれらしい秘密をマスクするが、漏れることがあると docs に書いてある。Read の deny・hook・sandbox では隠れない。渡す前に見たいなら、`~/.claude/settings.json` の `permissions.ask` に `mcp__claude-vscode__getTerminalCommands` を入れるか、Manual にする
3. **npm（Node.js 18 / 20）で Claude Code を入れている人へ**: 版を固定していないと、6 月の 2.1.197 が入っていた。`claude --version` で確認する
4. **auto mode + sandbox で回している人へ**: 2.1.345 から、sandbox の中の Bash も auto mode の審査対象になった（`autoAllowBashIfSandboxed` では承認されない）。無人実行が止まる可能性がある（推測）。managed の `sandbox` 設定に不正な値があると、起動が止まり得る（`claude doctor` で確認）
5. **skill / command / agent の hook で「承認」させていた人へ**: auto mode では、その承認が無視されるようになった
6. **スクリプトで `claude login` / `claude logout` を呼んでいる人へ**: セッションは始まらず、`claude auth login` / `claude auth logout` に誘導されるだけになった
7. Windows で、日本語のコマンド出力の文字化けが直った
8. Flutter は 3.50.3 を推奨する（gen-l10n の修正は 3.50.2 から入っている）

---

## 取得できなかった URL
- なし（今回試した URL はすべて取得できた）

## 一部だけ確認したもの
- https://code.claude.com/docs/en/changelog （先頭 10 万字。2.1.345 の VS Code の bullet、2.1.339 節に該当がないこと、2.1.341 の Remote Control の 3 行を確認）
- https://github.com/anthropics/claude-code/releases/tag/v2.1.345 （質問したキーワードに関係する bullet だけ。全 bullet を通しで照合してはいない）
- https://code.claude.com/docs/en/permission-modes.md （先頭 10 万字）
- https://raw.githubusercontent.com/flutter/flutter/stable/CHANGELOG.md （先頭 10 万字。3.50.3 / 3.50.2 の節。各 bullet は途中までの断片）
- https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json （先頭 10 万字）
- https://support.claude.com/en/articles/17631495-get-started-with-claude-duet （対象国の一覧は全文を引用していない。Japan があることは確認した）

## 確認に使った URL
- https://github.com/anthropics/claude-code/releases/tag/v2.1.345
- https://code.claude.com/docs/en/changelog
- https://code.claude.com/docs/en/vs-code-guide.md
- https://code.claude.com/docs/en/vs-code-troubleshooting.md
- https://code.claude.com/docs/en/permission-modes.md
- https://claude.com/changelog/claude-duet-out-of-research-preview
- https://support.claude.com/en/articles/17631495-get-started-with-claude-duet
- https://claude.com/resources/articles/claude-duet-safety-privacy-and-security
- https://claude.com/docs/connectors/google/calendar.md
- https://claude.com/marketplace/connectors/google-calendar
- https://raw.githubusercontent.com/flutter/flutter/stable/CHANGELOG.md
- https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json

## 注意
- 前回に続き、毎回のツール呼び出しで PostToolUse フックのエラー（`/root/.claude/hooks/wf-collector.py` が見つからない、`base64: invalid input`）が出た。調査には影響していない
