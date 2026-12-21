# critic レビュー（2026-12-21 JST 実行）

- 対象: notes/trend-scout.md、notes/practitioner.md（新規 3 件、既存候補の更新、TOP3・次点への影響、周知事項）
- 照合元: CLAUDE.md、backlog.md、reports/2026-12-18.md、下記の一次情報（原文で取得）
- **結論**:
  - 新規 3 件はどれも TOP3 に届かない。
  - TypeScript 7.1 と `/run-skill-generator` は単独枠としては**却下**。フルスクリーンは**条件付き**（14）。
  - Skills over MCP は「1/21 に備える」に組み替えても 13。社内 Team ではデモできず、勉強会ネタより **Owner への周知（期限 1/21）が本体**。
  - **新しい事実 2 点**:
    - Team でも server-managed settings（claude.ai の管理画面、Owner 権限）が使える。このため `disableDirectMcpSkills: true` は MDM がなくても配れる。
    - auto mode は v2.1.283 以降、全プランで「既定の開始モード」になっている。そのため 2/16 の変更は Team の利用者にも及ぶ。

---

## A. 新規候補

### A-1. TypeScript 7.1 stable（trend-scout 13）→ **却下**（参考 4 / 2 / 3 / 2 = 11）

- **既出チェック**: 過去テーマ・backlog とは被らない。ただし Web 限定のフロントエンドツール更新は、これまで同じ理由で却下してきた（Vite v8.4.0、Next.js v16.5.0 ほか）。採るなら、その判断と矛盾しない理由が要る。
- **根拠チェック（一次情報）**:
  - github.com/microsoft/TypeScript/releases/tag/v7.1.2: 「17 Dec 21:13」に公開、Latest。本文は "Downloads are available on npm." だけで、機能の記載はない（原文確認）。
  - registry.npmjs.org/typescript/latest: version は 7.1.2（確認済み）。
  - devblogs.microsoft.com の告知記事は今回も ENOTFOUND で読めなかった。
  - つまり「7.1 に何が入ったか」という**ネタの中身が、一次情報で 1 行も確認できていない**。一次情報で言えるのは「7.1.2 が出た」ことだけ。
  - 性能の数値（NestJS で 4.95 秒 → 2.76 秒）は、beta 時点の InfoQ の記事（二次情報）しか根拠がない。デモで「速くなった」と言う根拠にならない。
- **時間チェック**:
  - 「TS 7 系（Go 製のネイティブ版）とは何か」「7.0 と 5.x のどちらから来るかの分岐」の説明だけで、モバイル（Flutter）中心の参加者には前提説明が重くなる。15 分 4 は甘いので 3 とした。
  - 中身が未確認のまま構成 3（確認点 3 つ）を組むと、推測でスライドを書くことになる。
- **対象チェック**: Web 担当だけが対象。社内の Web が TS 7.0 以上かも不明（実務 2）。
- **デモ**: `time tsc` の比較は 30 分で準備できる。ただし中小規模のリポジトリでは差が見えにくい（trend-scout 自身の推測）。デモ映えは 2。
- **却下理由（具体的に）**:
  1. 機能の中身が二次情報だけ。
  2. Web 限定で、社内の TS 7 利用も未確認。
  3. デモの見せ場が速度差だけで、その数値も二次情報。
- **出し直し条件**: devblogs が読めて、かつ社内の Web が TS 7.0 以上と確認できたら、「7.0 → 7.1 に上げるときの確認点」として 14 程度（推測）。

### A-2. Claude Code フルスクリーン表示の使いこなし（practitioner 15）→ **条件付き**（参考 3 / 3 / 4 / 4 = 14）

- **既出チェック**: 過去テーマ・backlog とは被らない。
- **根拠チェック（一次情報、原文で確認）**:
  - claude.com/changelog/also-shipped-december-14-2026（ページの日付は Dec 19, 2026）: "In Claude Code's fullscreen mode, press `Shift+Left` at an empty prompt to get a cursor you can select text from"、`Ctrl+]` でリンクを開く。ここに版の記載はない。
  - keybindings.md:
    - `selection:extendLeft` = Shift+Left。"The cursor requires v2.1.348 or later"
    - `selection:openLink` = Ctrl+]。"Requires v2.1.348 or later"
    - practitioner の記載と一致する。
  - v2.1.353 のリリースノート（12/18 20:34）: サムネイル（Ghostty / kitty、third-party provider を除く）、リンクのツールチップ、ハンドポインタ（Ghostty / kitty / foot）、ダイアログ表示中に背景を暗くする変更が入った。一致する。
  - fullscreen.md: `Ctrl+o` → `/`・`n`/`N`、`[`（ネイティブのスクロールバックへ書き出し）、`v`（`$VISUAL`/`$EDITOR` で開く）、`/focus`、`CLAUDE_CODE_DISABLE_MOUSE(_CLICKS)`、`/tui default`、`tmux -CC` 非対応、iTerm2 の mouse reporting が要る点、VS Code 統合ターミナルではリンクを端末側のハンドラに任せる点。いずれも一致する。research preview であることも一致。
- **事実誤り・注意**:
  1. **「Bedrock / telemetry OFF の環境では既定が classic のことがある」は不正確。** docs の判定表では、feature flag を取得しない環境でも「このマシンで最初に起動した版が v2.1.239 以上」なら Fullscreen になる。classic になるのは、それより古い初回起動で、かつ起動時ダイアログが出なくなった場合など。
  2. **前提が崩れるおそれがある。** feature flag を取得する環境でも、既定で fullscreen になるのは「2026-05-06 以降に使い始めた人」だけ。それより前から使っている人は、ダイアログで切り替えていなければ classic のままのはず。社内の古参ユーザーは classic が多い可能性がある（推測）。「みんな不便を感じている」は確認が要る。
  3. **`Ctrl+]` の衝突に注意。** keybindings.md では、Global コンテキストの `app:openArtifact` も既定が Ctrl+]（"Reopen the session's most recent artifact"）。Scroll コンテキストのカーソル表示中は `selection:openLink` が優先されると読めるが、docs に優先順位の明記はない。セッションに artifact があるとどうなるかをリハーサルで確かめる（推測）。
  4. 「新しい」と言えるのは、12/15〜12/18 のキーボードカーソル・サムネイル・ツールチップだけ。検索・`[`・`v`・`/focus` は以前からある機能なので、「新機能」と紹介しない。
- **時間チェック**: 要点 3 つ（探す / 選ぶ・開く / 合わない人の逃げ道）に収まる。ただし端末ごとの注意（tmux、iTerm2、VS Code、Windows Terminal）を入れると膨らむので、15 分 5 ではなく 4。
- **対象チェック**: CLI のフルスクリーン利用者だけが対象。VS Code の chat panel 利用者には関係しない。社内の利用比率は未確認なので実務 3。
- **条件**:
  1. 社内の CLI 利用者が `/tui` で fullscreen になっているかを数人で確認する。classic が多いなら、軸を「fullscreen に切り替えると何が変わるか」に変える。
  2. 社内で多い端末と VS Code 統合ターミナルで、`Shift+Left` と `Ctrl+]` が届くか、`app:openArtifact` と衝突しないかをリハーサルで確かめる。
  3. サムネイルは触れない（Ghostty / kitty 限定のため）。
  4. 上の事実誤り 1 を直す。
  - 条件を満たしても 14〜15。TOP3 の下に置く 5〜10 分の LT 向き。

### A-3. `/run-skill-generator` + `/verify`（practitioner 12）→ **却下（単独枠として）**（参考 2 / 3 / 3 / 2 = 10）

- **既出チェック**:
  - TOP1「PR を出す前のセルフレビュー」と目的が重なる（PR 前の確認）。practitioner 自身も「TOP1 構成 3 に 1 枚」案を出している。
  - Flutter を主役にすると過去テーマ（Claude × Flutter 実践）と被る。それを避けて Web / API に寄せると、対象者が狭まる。
- **根拠チェック（一次情報、原文で確認）**:
  - skills.md「Run and verify your app」: 3 つの skill の役割、記録先 `.claude/skills/run-<name>/`、`/verify` が自分で手順を書き残す先 `.claude/skills/verify/SKILL.md`（repo ルート、monorepo では変更したパッケージのディレクトリ）、ルートに置いた記録が同梱の `/verify` を置き換える点、「手順を誤ったときだけ編集」する点。すべて一致。
  - 推測で起動できる種類の原文は "CLI, server, TUI, browser-driven"。DB / env / graphical session / multi-step build は不安定と書かれている。一致。
  - skills.md「Run your checks before each commit」: v2.1.286 以上。対象は enterprise / personal / project に置いた skill（同梱・plugin・claude.ai 由来は対象外）。`disable-model-invocation: true` だと対象外。`includeGitInstructions` を OFF にすると消える。一致。
  - changelog 2.1.215（July 19, 2026）: "Claude no longer runs the `/verify` and `/code-review` skills on its own" 一致。
  - v2.1.353: "Fixed `/run-skill-generator` missing an app's existing run skill when started from the root of a monorepo (#81842)" 一致。
  - docs には 3 つの skill の追加時期の記載がない。
- **却下理由（具体的に）**:
  1. **新しさ 2 は甘い寄り。** 中核は遅くとも 2026-07 からある機能で、今回の新情報は monorepo の不具合修正 1 行だけ（直近 1 か月の話題ではない）。
  2. **デモが成立しにくい。** 練習用に `.env` と DB が要る API を自作し、`/run-skill-generator` が「クリーンな環境から起動」するのを待つ必要がある。所要時間は不明で、Docker 前提なら会場のネットワークにも左右される。15 分の中の 8 分では収まらない可能性が高い（デモ 2）。
  3. **TOP1 との重複。** 「PR 前に `/verify` → `/code-review`」は TOP1 の文脈そのもの。
- **出し直し条件**: 単独枠にしない。TOP1 の構成 3 に「`/verify` は 2.1.215 から自分で打つ。repo ルートに記録された `verify` skill はコミット前の確認に使われ得る（条件付き）」の 1 枚を足すかどうかは、リードの判断。backlog に保留で残すなら 10。

---

## B. 既存候補の更新: Skills over MCP（保留 14）→「1/21 に備える」案は**条件付き（実態は周知）**（参考 5 / 3 / 3 / 2 = 13）

### 一次情報の照合

- **claude.com/changelog/skills-from-mcp-servers-are-generally-available（Dec 18, 2026）**:
  - Pro / Max / Ultra は ON（"no switch to set"）。
  - Team / Enterprise は OFF から始まり、2027-01-21 に "eligible Team and Enterprise members" で既定 ON。
  - 止めるには "changing two settings" とあるが、**設定の名前はこのページにない**（docs へのリンクだけ）。`disableDirectMcpSkills` の語はこのページにはなく、docs 側の記述。
- **v2.1.353**: "Skills from MCP servers are now generally available"（確認済み）。
- **docs mcp#mcp-skills-default-change（原文）**:
  - "On January 21, 2027, MCP skills turn on by default for Team and Enterprise members who sign in with `/login`."
  - HIPAA / ZDR / CMEK の組織は OFF のまま。
  - 止める方法は 2 つ:
    - (1) Owner が Organization settings > Connectors の Skills over MCP で **Keep disabled** を選ぶ。
    - (2) "set `disableDirectMcpSkills` to `true` in a managed settings source you already use"。
    - (2) を未設定のままにすると、v2.1.347 以上の terminal / VS Code / ローカル Desktop で、他のサーバーの skills が ON になる。
  - trend-scout・practitioner の記載と一致する。
  - **追加の注意点（両者とも書いていない）**:
    - "If the Owner doesn't see the **Keep disabled** button, connector skills don't change on January 21."
    - "If you turn on the **Plugins and skills** setting after January 21, the **Skills over MCP** setting can turn on too, so confirm that it's still off."
- **settings-reference#disabledirectmcpskills**: Scope は Managed のみ。"Anthropic doesn't scan these skills."
- **feature-availability**:
  - Server-managed settings は **Team で ✓**。
  - server-managed-settings#requirements: "Claude for Teams or Claude for Enterprise plan" と "The Owner or Primary Owner role"。
  - → **(2) は MDM がなくても、Owner が claude.ai の管理画面（server-managed settings）から配れる**。
  - practitioner は見送り欄で「`requiredMinimumVersion` は managed settings 専用なので MDM がないと配れない」と書いている。これは server-managed settings を見落としている（訂正候補）。
- **docs mcp#requirements-for-skills-from-mcp-servers**: "They're also on with a long-lived token from a Pro, Max, Ultra, Team, or Enterprise plan." Team でも long-lived token でサインインすれば、今の時点で MCP skills が ON になる（claude.ai コネクタは読まれない）。

### 判定

- **新しさ 5**: 12/18 に GA、1/21 に既定 ON という日付つきの変化。
- **実務 3**:
  - 影響は「Claude Code に MCP サーバーを足している人」に限られる。その人数は社内で未確認。
  - しかも止めるかどうかを決めるのは Owner で、参加者の大半は行動しようがない。
- **15 分 3**:
  - MCP、skills、`<server>:<skill>`、Connectors と managed settings の 2 系統、`Skill(mcp__*)` ルールを全部説明する必要がある。
  - TOP3 の構成 3（MCP の deny 書式）と重なる。
  - さらに TOP3 には「MCP skill の防御としては紹介しない」という既存の注意があり、混ぜると矛盾する。
- **デモ 2（社内 Team では事実上できない）**:
  - 今の時点で Team の `/login` では OFF。ON にするには、Owner が Connectors のスイッチか server-managed の `disableDirectMcpSkills: false` を変える必要がある。どちらも**組織全体に効く**ので、デモのために変えるべきではない。
  - long-lived token なら ON になる（docs）。ただし組織の既定を迂回する使い方なので、Owner の了承なしに勧めない。
  - 1/21 以降なら（止めていなければ）デモできる。ただしそのときには「備える」という軸が過去形になる。
- **条件**:
  - 勉強会ネタとしては 13 で保留のまま。
  - **周知は今すぐ（Owner へ、1/21 期限）**: 「Keep disabled と、server-managed settings の `disableDirectMcpSkills: true` の両方」。あわせて「Keep disabled ボタンが見えなければ、コネクタ側は変わらない」「1/21 以降に Plugins and skills を ON にしたら、再確認する」も伝える。
  - 発表が 1/21 以降で、社内で ON のままになった場合は、「`/skills` で何が増えたか見る → `Skill(mcp__<server>__*)` を ask/deny」で 14〜15 程度（推測）。
  - 未照合: trend-scout の「非対応面（`claude -p`、Actions、SDK など）」「モデル要件」、practitioner の `/skill-doctor`（v2.1.252〜）。

---

## C. TOP3 / 次点への影響（v2.1.353 と 12/19 の週まとめを原文で照合）

### TOP1 `/code-review`（17 → **16**、新しさの期限 12/19 を過ぎたため。backlog の記載どおり）

- `--stack`: 12/19 の週まとめに原文 "you can now run `/code-review --stack` to review a branch and the branches it's stacked on in one run"、"with `--comment`, each finding goes to its own branch's pull request"。版の記載はない。
  - docs の code-review-local（Choose what to review 節）には `--stack` がない。あるのは "Branch stacked with Graphite or git-town: Claude Code v2.1.347 or later compares against the parent branch"。
  - → 公式に告知はされたが docs には未掲載。**想定問答のまま**が妥当。
  - practitioner の引用 "each finding goes to its branch's pull request" は、原文では "its own branch's" で、1 語抜けている（意味は同じ）。
- v2.1.353 の "[Code Review] Changed Code Review to stop looking for errors your compiler or type checker would catch" は確認済み。同じ [Code Review] タグには cost CSV の "Pull request" 選択肢の行もあるので、**マネージド Code Review（管理画面側）の行**と読むのが妥当。
  - ローカル `/code-review` に及ぶとは書かれていない。スライドに載せない。想定問答で聞かれたら「マネージド版の変更」とだけ答える。
- v2.1.353 "Changed the folder trust dialog at launch to show only the folder or repository being trusted, one warning and a docs link" は確認済み。案 A（2.1.352 固定）ならデモに影響はない。2.1.353 以上でスクショを使うなら撮り直す。
- v2.1.353 "Changed native installs, from January 6, 2027, to stay on their version when a release channel moves back to a release before 2.1.353; `claude install <version>` still installs it" は確認済み。2.1.352 固定には `claude install 2.1.352` で引き続き対応できる。
- 点: 16（案 A のリハーサルが通れば 17）。

### TOP3 許可確認（16、12/25 以降は 15）

- 原文で確認できた行:
  - "Changed `disableAllHooks`, `disableSkillShellExecution` and `"skipWebFetchPreflight": false` in user settings to win over a project's `.claude/settings.json`, but not over `settings.local.json`"
    - → 構成 3「`disableSkillShellExecution` との使い分け」に 1 行で足すのは妥当。言うなら「2.1.353 から」と版を明記する。2.1.352 以前は project 側が勝つと読める（推測）。
  - "Added `ctrl+x d` to deny a blocked site or command and go on to the next prompt"
    - 確認済み。ただし **keybindings.md の PermissionPrompt コンテキストの一覧には、まだ `ctrl+x d` がない**（載っているのは r / ctrl+r / y / o のみ）。changelog にしかない機能なので想定問答だけにする。
  - "Changed auto mode to show Claude the block rules from your settings (`permissions.deny`, `autoMode.soft_deny`, `autoMode.hard_deny`), on every provider" → 想定問答。
  - "Fixed `find` commands ... using both `-prune` and `-delete` ... such commands are now refused" → 想定問答。
- 未照合: trend-scout の「相対パスの `rm -rf build` で実行フォルダを表示」と `mcp_tool` hooks の `onFailure`、practitioner の「auto mode の確認画面に理由が出る修正」。今回の取得範囲には出てこなかった。
- 新しさの期限（12/25）は延長しない。

### 次点 VS Code ターミナル読み取り（16）

- 原文: "[VSCode] Changed Claude's tools for listing your open tabs and reading recent terminal commands to also work with telemetry off, and the first one also on Bedrock, Vertex and Foundry"
  - → backlog の制約「telemetry OFF / Bedrock では使えない」のうち、**telemetry OFF は両方のツールで解消**した。Bedrock / Vertex / Foundry で使えるようになったのは**タブ一覧だけ**で、ターミナル読み取りは対象外のまま。trend-scout の読みは正しい。
  - 社内が telemetry OFF なら、実務 4 の余地が少し広がる。ただし chat panel の利用率は未確認のままで、点は据え置く。
- 「Show older messages」: 12/19 の週まとめに原文 "you can now bring back earlier messages with Show older messages" がある（compact したセッションや長いセッションで以前のメッセージを戻せる）。
  - **v2.1.353 のリリースノートには該当行がない**。docs でも見つからず、版は不明。スライドに載せるなら「公式告知あり、版は未確認」の 1 行にとどめる。

---

## D. 周知事項

### D-1. auto mode が 2027-02-16 からサーバー側チェック必須 → **周知は妥当。Team も実質的に対象**

- claude.com/changelog/auto-mode-changes-february-16（Dec 18, 2026）を原文で確認:
  - "Starting February 16, 2027, auto mode will require server-side safety checks, and client-side checks will stop working."
  - 必要な版: Claude Code 2.1.345 以上、Desktop 19.9903.1 以上、Agent SDK TS 0.3.345 / Py 0.2.192 以上、GitHub Actions は `@v1` か v1.0.298 以上。
  - gateway は "pass requests and responses through unchanged and route them to a Claude model"。
  - `claude -p` を使っている場所はすべて更新が必要。更新しないと "scripts, CI jobs, and runners may fail, in some cases without a clear error"。
  - self-hosted runner では `CLAUDE_CODE_AUTO_MODE_SERVER=0` を外す必要がある。
  - 両者の記載と一致する。**プランの記載はない。**
- **Team が対象か（critic の追加照合）**:
  - permission-modes.md: "With Claude Code v2.1.283 or later, auto mode is the built-in starting permission mode for interactive terminal and VS Code sessions on every plan and provider"
  - 同じページの要件: "on Team and Enterprise, auto mode is available by default"
  - → 社内の Team 利用者も、既定で auto mode から始まっている。**影響は Claude Code の利用者全員**にあり、インフラ担当だけの話ではない。
  - backlog の TOP3 メモ「auto mode は社内で有効な場合のみ」は、この前提を踏まえて読み直すべき。
- 影響の中身（docs の Note）: 2.1.345 以上に上げていないと "you can see a permission prompt or a denial for actions auto mode would check"。対話セッションなら確認が増える程度で、CI は黙って失敗し得る。
- 周知文の案:
  - 「Claude Code を 2.1.345 以上に（TOP1 で 2.1.352 固定なら満たす）。
  - claude-code-action は `@v1` か v1.0.298 以上。
  - self-hosted runner の `CLAUDE_CODE_AUTO_MODE_SERVER=0` を削除。
  - 社内プロキシは本文を改変しないこと」
  - 勉強会ネタにしない判断（12/8 却下の続報）は妥当。
- 補足（推測）: Team なら server-managed settings で `requiredMinimumVersion` を配れる可能性がある。この key が server-managed で効くかは未確認。

### D-2. `ANTHROPIC_AUTH_TOKEN` + custom `ANTHROPIC_BASE_URL` で `x-api-key` が付かない → **周知は条件付き（対象は限られる）**

- v2.1.353 の原文: "Changed `x-api-key` on requests with `ANTHROPIC_AUTH_TOKEN` and a custom `ANTHROPIC_BASE_URL`: only `ANTHROPIC_API_KEY`, `apiKeyHelper` or a custom header sets it; set one if your proxy answers 401"。両者の記載と一致。
- Team が対象か: Team メンバーが `/login`（claude.ai の OAuth）で使う通常の形では、この 2 つの環境変数を設定しないので**影響はない**と読める（推測）。影響が出るのは、社内 LLM gateway / プロキシを `ANTHROPIC_AUTH_TOKEN` で通している環境だけ。
- → 前回からの確認事項「社内プロキシ / custom CA」と 1 つにまとめ、「該当する構成があれば」という条件つきの 1 行にする。全員向けの周知にはしない。

---

## 点のまとめ（critic の参考点）

| 候補 | 新しさ | 実務 | 15分 | デモ | 合計 | 判定 |
|---|---|---|---|---|---|---|
| TypeScript 7.1 stable | 4 | 2 | 3 | 2 | 11 | 却下（中身が二次情報のみ、Web 限定） |
| フルスクリーン表示の使いこなし | 3 | 3 | 4 | 4 | 14 | 条件付き（利用実態・`Ctrl+]` 確認、記述の訂正） |
| `/run-skill-generator` + `/verify` | 2 | 3 | 3 | 2 | 10 | 却下（単独枠。TOP1 に 1 枚なら可） |
| Skills over MCP「1/21 に備える」 | 5 | 3 | 3 | 2 | 13 | 条件付き。実態は Owner への周知 |
| TOP1 `/code-review` | 4 | 4 | 3 | 5 | 16 | 12/19 経過で 16。`--stack` は想定問答 |
| TOP3 許可確認 | 5 | 3 | 4 | 4 | 16 | 据え置き。user 優先の 1 行を足すのは可、`ctrl+x d` は想定問答 |

## 訂正・指摘一覧

1. practitioner「Bedrock / telemetry OFF の環境では既定が classic のことがある」→ docs では、初回起動が v2.1.239 以上なら fullscreen。
2. practitioner「`requiredMinimumVersion` は MDM がないと配れない」→ Team には server-managed settings（Owner）がある。server-managed で効くかは未確認。
3. フルスクリーンの `Ctrl+]` は `app:openArtifact`（Global、既定 Ctrl+]）と同じキー。リハーサルで確認する。
4. `ctrl+x d` は changelog のみで、keybindings.md には未掲載。
5. 「Show older messages」は 12/19 の週まとめにだけ載っている。v2.1.353 のリリースノートにも docs にもなく、版は不明。
6. auto mode の 2/16 変更は、v2.1.283 以降の既定の開始モードなので Team 利用者全員に及ぶ。
7. Skills over MCP の周知に「Keep disabled ボタンが見えない場合」と「1/21 以降に Plugins and skills を ON にしたら再確認」の 2 点を足す。

## 照合した URL（すべて取得できた）

- https://github.com/anthropics/claude-code/releases/tag/v2.1.353
- https://claude.com/changelog/skills-from-mcp-servers-are-generally-available
- https://claude.com/changelog/auto-mode-changes-february-16
- https://claude.com/changelog/also-shipped-december-14-2026
- https://code.claude.com/docs/en/fullscreen
- https://code.claude.com/docs/en/keybindings
- https://code.claude.com/docs/en/skills （100,000 文字まで。該当 2 節は確認済み）
- https://github.com/microsoft/TypeScript/releases/tag/v7.1.2
- https://registry.npmjs.org/typescript/latest
- docs の検索 API（https://code.claude.com/docs/.well-known/search）で確認したもの:
  - mcp#mcp-skills-default-change
  - mcp#requirements-for-skills-from-mcp-servers
  - settings-reference#disabledirectmcpskills
  - managed-settings
  - feature-availability
  - server-managed-settings#requirements
  - changelog#2-1-215
  - code-review-local#choose-what-to-review
  - permission-modes#eliminate-prompts-with-auto-mode
  - auto-mode-classifier-billing

## 取得できなかった URL

- https://devblogs.microsoft.com/typescript/announcing-typescript-7-1/ （ENOTFOUND。ネットワーク許可リストに devblogs.microsoft.com の追加が必要）
- 試していないもの: InfoQ（二次情報のため不要）
