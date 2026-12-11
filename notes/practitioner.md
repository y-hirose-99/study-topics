# practitioner 調査メモ（2026-12-11 JST 09:10 実行）

- 対象期間: reports/2026-12-10.md の後から今回まで（12/10〜12/11）
- 観点: 社内の実務で明日から試せるか。30 分以内に準備できるデモがあるか。参加者の半数以上が触る技術か
- 結論: **新規 2 件、既出の更新は 9 件。前回未照合の「2.1.341 の Remote Control 関連」は原文で確認できた（下記）。**
  - **Claude Code 2.1.345 が出ている**（2.1.342〜2.1.344 は欠番）。GitHub Releases の更新日時は 2026-12-10T22:04:55Z（JST 12/11 07:04）。docs の changelog にも 2.1.345（December 10, 2026）が載っている。2.1.345 の本文はリリースページで全文を取得した
  - **Flutter 3.50.3（stable）が出ている**。リリース JSON 上は 2026-12-10T23:52:27Z（JST 12/11 08:52）、Dart 3.14.3。gen-l10n 関連の追加修正はない
  - **gh v2.107.0**（2026-12-10T22:13:49Z）。`event listen` の言及はない
  - claude.com/changelog の 12/10 は「Claude Duet is out of research preview」（Team 対象）の 1 件だけ。12/11 付けの項目はない
  - Backlog MCP Server v0.24.3（12/10、依存更新と MCPB manifest 同期のみ）、GitHub MCP Server 2.3.0（変化なし）、runner-images（#15456 以降に新しいお知らせなし）

---

## 新規候補

### 1. VS Code で「なんでビルド失敗した？」と聞くだけ: Claude がターミナルの履歴と開いているタブを読む（2.1.345）

- **概要**: 2.1.345 で、VS Code 拡張のチャットから、統合ターミナルで最近実行したコマンド（終了コードと出力の末尾つき）と、開いているエディタタブの一覧を Claude が読めるツールが追加された。出力を貼らずに「なんでビルドが失敗した？」と聞ける。ツールは `mcp__claude-vscode__getTerminalCommands` と `mcp__claude-vscode__getOpenEditors`。permission ルールの `ask` / `deny` で、毎回聞かせる・使わせないを選べる。
- **参加者が持ち帰れるもの**: `flutter build` / `npm test` が失敗したら貼らずに聞く習慣と、`~/.claude/settings.json` に書く ask / deny の 2 行。
- **15 分構成案**:
  1. （3 分）何が読まれるか: getTerminalCommands は「ワークスペース内で開始し、まだ開いているターミナル」のコマンド・終了コード・出力の末尾。getOpenEditors はタブのファイルパス・表示中の行番号・未保存かどうか。従来の `@terminal:<タイトル>` との違い（自分で指定しなくてよい）
  2. （7 分）デモ: Flutter（または Web）のサンプルで、統合ターミナルでわざと `flutter analyze` / ビルドを失敗させる → チャットで「さっきのビルドはなぜ失敗した？」と聞く → Manual モードで「Allow reading this terminal text?」が出て、渡すテキストが見えることを確認 → 直させる。最後に ask / deny ルールを入れて挙動が変わるのを見せる
  3. （5 分）気を付けること 3 つ: (a) ターミナル出力には秘密が混じり得る。拡張は「それらしい秘密」をマスクするが漏れ得ると docs に明記 (b) **`Read` の deny ルール、`Read` の hook、sandbox はターミナルのテキストを絞らない**。Auto / Plan / Bypass では聞かずに読むことがある（`Read` の deny があれば聞く）→ 隠したいなら `ask` ルール (c) 使えない条件: シェル統合がない端末（コマンドプロンプト、既定の実行ポリシーの Windows PowerShell）、Bedrock や telemetry OFF などの feature flag を取らないセッション、`claudeProcessWrapper` 設定時。タブ一覧は Attach Open File が OFF だと不可
- **想定スコア内訳（仮）**: 新しさ 5 / 実務 4 / 15分 4 / デモ 4 = **17**
  - 実務 4: VS Code で Claude Code 拡張を使う人には直結。モバイル担当が Android Studio 中心なら効きは下がる（社内の比率は未確認、推測）
  - デモ 4: 準備は 30 分以内で可能（失敗させるコマンドを 1 つ用意するだけ）。5 にしない理由は、docs は「拡張 2.1.339 以上」、changelog は 2.1.345 で Added と食い違っていて、どの版で出るかをリハーサルで確かめる必要があるため
- **デモ案**: Linux / macOS か、Windows なら PowerShell 7（pwsh）か Git Bash の統合ターミナルで行う。モードは Manual にして、許可確認の「渡すテキスト」を画面に映す。ダミーの `API_KEY=...` を echo して、マスクされるかも見せられる（マスクされなかった場合のスライドも用意。マスクは保証ではないため）
- **懸念点**:
  - 既出の次点「VS Code 拡張 Fix with Claude Code / Resolve Merge Conflicts」（16）と同じ VS Code 枠。**同じ回に出すなら統合を推奨**（次点の構成のうち Resolve をこの機能に差し替えるか、1 パートとして足す）。単独枠でもよいが、その場合は次点を後ろに回す
  - TOP3（許可確認）の「MCP ツールの deny 書式」の具体例として 1 行使える（`mcp__claude-vscode__getTerminalCommands` を ask）。TOP3 と同じ回なら、ルールの話は TOP3 に寄せ、本候補はデモ中心にする
  - 秘密の扱いが主題になりすぎると「怖い機能」に見える。結論は「Manual か ask ルールで、渡す前に見る」にする
  - 2.1.345 のリリース直後で、docs の版表記に食い違いがある（上記）
- **根拠 URL**:
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.345 （"[VSCode] Added tools that let Claude see your recent terminal commands with their output, and list your open tabs; permission rules can make each ask, or turn it off"）
  - https://code.claude.com/docs/en/vs-code-guide.md （"Let Claude read your terminal commands and open tabs" / ツール名 / ask・deny の例 / 秘密のマスクと Read ルール・hook・sandbox が効かない旨の WARNING / 「Requires extension version 2.1.339 or later」）
  - https://code.claude.com/docs/en/vs-code-troubleshooting.md （"Claude can't see your terminal commands or open tabs": シェル統合・Attach Open File・third-party provider / telemetry OFF・process wrapper）

### 2. Claude Duet（Team は 12/17 に既定 ON）: Gmail / カレンダーの定型作業を任せる

- **概要**: 12/10 に Claude Duet（メールやカレンダーなど接続済みのアプリを見て、先回りで作業する agent）が research preview を終えた。Pro / Max / Ultra / Team が対象、iOS / Android / Mac / web（claude.ai/duet）。**Team プランでは 2026-12-17 に既定で ON**（対応国のみ、EEA・英国・スイスは対象外）。Owner は Organization settings > Products > Claude Duet で「Enable now」か「Keep disabled」を選べる。
- **参加者が持ち帰れるもの**: Gmail / Google Calendar / Drive を Claude に接続して、「明日の予定と関連メールの下書き」を Duet に頼む手順と、勝手に動く範囲の把握。
- **15 分構成案**:
  1. （3 分）Duet とは何か。チャットの Claude との違い（先回りで動く、定期実行がある）。使うのは Claude に接続済みのアプリ（Gmail、Google Calendar、Google Drive など）で、接続は本人が始める
  2. （7 分）デモ: デモ用アカウントで Gmail / Calendar を接続 → 「明日の会議の準備メールを下書きして」と頼む → 送信前に承認を求められることを見せる
  3. （5 分）勝手に動く範囲: 重要な操作（メール送信・支払い）は承認を待つ設計。ただし routine（定期実行）は毎回は聞かず auto mode が重要な操作を確認する。**下書き保存やゲストなしの予定追加は聞かずに行われ得る**。データ削除・一時停止の方法
- **想定スコア内訳（仮）**: 新しさ 5 / 実務 2 / 15分 4 / デモ 2 = **13**
  - 実務 2: 社内の公式 AI は Gemini で、Claude に Google Workspace を接続しているか不明。Google 側の管理者が外部アプリの OAuth を制限している可能性もある（推測）
  - デモ 2: 12/17 前は Owner の「Enable now」が必要。実業務のメール・予定を画面に出せないので、デモ用 Google アカウントの準備が要る
- **デモ案**: Owner が「Enable now」済み、またはデモ日が 12/17 以降で ON のまま、の場合のみ。社用ではないデモ用 Google アカウントで、予定 2 件とメール 3 通を仕込んでおく
- **懸念点**:
  - **勉強会ネタより Owner への周知が先**。12/17 は新しい Projects の既定 ON と同じ日。Explore / Projects / Remote Control / Computer use と一緒に Owner 確認事項に入れるのがよい
  - support 記事には「auto mode が重要な操作を確認する」とあるが、Claude Code の auto mode と同じ仕組みかは書かれていない。混同させない
  - Google Calendar コネクタは「読み取りのみ（予定の作成・変更・招待はできない）」とする検索結果の要約があり、support 記事の「ゲストなしの予定追加は聞かずに行われ得る」と食い違って見える。コネクタの docs 本文は未取得で、どちらが正しいかは未確認
  - Explore（保留 15）と同じく、内容の大半は Owner 向け。単独枠にするのは Owner が ON にすると決めた後
- **根拠 URL**:
  - https://claude.com/changelog/claude-duet-out-of-research-preview （12/10。Team は 12/17 に ON、Owner は前倒し・停止が可）
  - https://support.claude.com/en/articles/17631495-get-started-with-claude-duet （対象プラン・国、Owner の設定場所、接続アプリ、聞かずに行う操作の範囲）

---

## 既出候補への更新

### 前回未照合: 2.1.341 の Remote Control 関連（原文で確認、GitHub リリースページ）
- "Remote Control: Fixed the connection ending after one refused request, and Claude starting again by itself after you press Stop all tasks"
- "Remote Control: Fixed session titles changing after a reconnect, and new names not reaching VS Code or the Claude apps"
- "Remote Control: Fixed phones and the web not telling you when a safeguard switched the conversation to another model"
- "[Remote Control] Added "Compare against" to a session's Changes pane at claude.ai/code, to compare its pushed commits with another GitHub branch"
- "[Remote Control] Improved choosing where a new session starts at claude.ai/code: you now pick a computer first, then one of its folders"
- 前回の practitioner 報告（修正 3 件 + Compare against + フォルダ選択）と一致。**修正は 3 件で合っている**（1 件目の行に 2 つの修正が入っている）。cloud の「サブエージェントが動いているのに完了と表示」も原文で確認（"[Claude Code on the web] Fixed recurring scheduled tasks sometimes being skipped when their session couldn't start, and showing as finished while subagents were still working"）

### Remote Control（保留 12）: 2.1.345 の追加
- cloud と Remote Control のセッションが許可確認で永久に待つ・モデル切り替えを無視する・選んだ permission mode を置き換える、の不具合を修正
- 時計が進んでいる PC で 1 回拒否するとセッションが終わる不具合、`claude remote-control` がログに画面制御コードを書く不具合、ターミナル / VS Code を閉じている間に名前を変えると古い名前のまま、の修正
- 実行中のサブエージェントのパネルにメッセージ欄（Remote Control は 2.1.339 以上が必要）、claude.ai/code のモデルメニューに Fast mode スイッチ（2.1.340 以上）
- 出し直し条件（Owner ON）は変わらず、点は据え置き。デモするなら 2.1.345 以上（許可確認の永久待ちの修正があるため）

### TOP1 `/code-review` + `/loop`
- 2.1.345 で「ブランチやコミットを checkout していないと `/code-review` が読むたびに許可を求める」不具合が修正された。**2.1.332 固定のデモでは、レビュー対象のブランチを checkout してから実行する**（リハーサルメモ）
- 2.1.345 で「scheduled task のサブエージェントがタスク全体を受け取り、全部やってしまうことがある」不具合（#115578）を修正。`/loop` のセッション内タスクが対象かは書かれていない。メモのみ
- 2.1.345 で plan mode と「Claude が質問した後の動き（同じ返答で予定していた操作は実行されず、答えを見て決め直す）」が変わった。最新版でデモする場合は手触りが変わる。2.1.332 固定なら影響なし
- 参考: gh v2.107.0 で `gh pr review --attach`（画像・動画をレビューに添付、PR #15238）。TOP1 には入れない（想定問答まで）

### TOP2 Flutter 3.50 移行
- **3.50.3（2026-12-10T23:52Z、Dart 3.14.3）が出た。** gen-l10n の追加修正はなく、TOP2 の主題（material_ui 移行と gen-l10n）は変わらない
- 3.50.3 の主な修正（CHANGELOG、WebFetch の要約経由）: Gradle 配布 URL にハイフンがあると Java/Gradle 非互換の誤エラーが出る（#197706）、Windows の `flutter test` が `PathExistsException` で落ちる（#195905）、macOS の AppleDouble（`._*_test.dart`）で `flutter test` が落ちる（#196120）、iOS 27 以降の VoiceOver でスクロールできない（#192774）、Impeller 関連 2 件、オーバーレイ内 Slider のアクセシビリティ（#190357）
- 提案: 結論を「3.50.2 以上。これから上げるなら 3.50.3」に変える。デモの版は、3.50.2 でリハーサル済みならそのまま、3.50.3 にするなら ja の確認をやり直す（どちらにするかはリードが決める）
- breaking-changes ページは今回は再確認していない

### TOP3 許可確認との付き合い方
- 2.1.345 で、auto mode は skill / command / agent の hook による承認を無視するようになった（settings と plugin の hook は承認できる）。auto mode 前提のデモはしていないので構成は変えない。想定問答に 1 行
- 2.1.345 で、auto mode は sandbox 内の Bash も他と同じく審査する（`sandbox.autoAllowBashIfSandboxed` で承認されなくなり、`Bash` 全体への ask ルールも効く）。sandbox の 1 枚の口頭補足まで
- 2.1.345 で、バックグラウンドの hook の失敗が表示されるようになり、`async` hook が exit 2 で終わったときのメッセージが Claude に渡るようになった。hook のデモで失敗が見えるようになった点だけメモ
- 新規候補 1 の docs に、MCP ツールの ask / deny の公式の例（`mcp__claude-vscode__getTerminalCommands` を ask、`mcp__claude-vscode__getOpenEditors` を deny）がある。構成 3 の「MCP ツールの deny 書式」の例として使える。同じ docs の「`Read` ルール・hook・sandbox はターミナルのテキストを絞らない」は、構成 1 の「deny は security boundary ではない」の補強になる

### 次点 VS Code 拡張「Fix with Claude Code」「Resolve Merge Conflicts」
- 2.1.345 の修正: 許可確認の下にメッセージを打った後に Enter を 2 回押すと承認してしまう不具合、許可確認が自動で閉じたときにチャットが入力中のファイルやチャットからキーボードを奪う不具合、ウィンドウを開くたびにセッション一覧が MCP サーバーとセッションの hook を起動する不具合
- **デモは 2.1.345 以上を推奨**（Enter 2 回で承認の誤爆はデモ中に起きると致命的）
- 新規候補 1 と統合するかどうかを決める（上記）

### cloud scheduled task の One-time / Custom（保留 13）
- 2.1.345: One-time・Run now・API 起点の実行が、起動時の一時的な問題で失敗せず再試行されるように。repo にアクセスできないときのカードが repo 名を出し、「See how to fix」で GitHub のアクセス確認を開くように。GitHub のメールが未確認だと repo / ブランチが読めない件のメッセージに GitHub の設定へのリンク
- 点は据え置き

### plugin 配布（保留 11）
- 2.1.345: marketplace が読めないときに名前変更で plugin がアンインストールされる不具合、一度も Claude Code を開いていない PC で公式 plugin の `claude plugin install` が失敗する不具合などを修正
- 参考（既存機能、新規ではない）: workflows.md によると、保存した workflow を `.claude/workflows/` に置くと repo を clone した全員が使え、plugin の `workflows/` でも配れる。「配る道具」の例として使える可能性がある（推測。社内に配る workflow があるかは未確認）

### Backlog MCP Server（保留 16）
- v0.24.3（2026-12-10T03:12Z）: 依存更新 2 件と「Keep MCPB manifest in sync with releases」（#313）。ツールの変化なし。MCPB が Claude Desktop 用の配布形式を指すか、リリースに .mcpb が添付されているかは未確認（アセット一覧の読み込みに失敗）

### Owner への確認事項（Computer use / Projects / Explore など保留枠）
- **Claude Duet を追加**（新規候補 2）。Team は 12/17 に既定 ON で、新しい Projects と同じ日。Explore の次、Projects と同時に聞く

---

## 勉強会とは別に周知・確認が必要なもの（2.1.345 ほか）

1. **npm で Claude Code を入れている人へ（Node.js 18 / 20）**: 2.1.345 の修正に「Node.js 18 と 20 で `npm install` すると 2.1.197（6 月の版）が入っていた」とある。版を固定していない人は `claude --version` を確認する。2.1.345 以上なら現行版が入る
2. **Windows で Claude Code を使っている人へ**: 日本語・中国語・韓国語のコマンド出力が文字化けする不具合が 2.1.345 で修正された。PowerShell のダウンロードと zip が遅い件も修正
3. **スクリプトで `claude login` / `claude logout` を呼んでいる人へ**: 2.1.345 からセッションを始めず `claude auth login` / `claude auth logout` へ誘導するだけになった。スクリプトは書き換える
4. **auto mode + sandbox で回している人へ**: 2.1.345 から sandbox 内の Bash も auto mode の審査対象。`sandbox.autoAllowBashIfSandboxed` に頼った無人実行は止まる可能性がある（推測）
5. **Claude（Team）の Owner へ**: Claude Duet が 12/17 に既定 ON（Owner は Enable now / Keep disabled を選べる）。新しい Projects も同じ 12/17
6. 参考: `/release-notes` は `/changelog` に名前が変わった（旧名も動く）。前回の更新からの変更を検索できる。fast mode を ON にしている加入者には「usage credits を消費する」通知が出るようになった

---

## 見送ったもの（候補にしていない）

- dynamic workflows（`/workflows` で `p` による再開、2.1.345）: 機能自体は以前からある（docs に v2.1.248 以上の skill の記載）。新しいのは再開の操作だけ。Team の利用上限を早く消費する（ultracode の注意書きあり）ので、勉強会で勧めるなら別途検討。単独なら新しさ 2 程度（推測）
- gh v2.107.0 の `gh pr review --attach` / SHA-256 リポジトリ（public preview）: 15 分にならない。`--attach` は TOP1 の想定問答まで
- Google Workspace の December Drops（AI Inbox in Gmail など）: 公開は 12/2 で対象期間外。workspaceupdates.googleblog.com は取得できず、検索結果だけでは根拠不足
- 2.1.345 の Workforce Identity / Entra ID の `/login`、Bedrock / Vertex 向けの警告、self-hosted runner の変更、OpenTelemetry の追加: 社内（Claude Team プラン）に当てはまらない可能性が高い（推測）
- claude.com/changelog の 12/9 の項目: 前回のレポートで処理済み

---

## 取得できなかった URL

- https://github.blog/changelog/ （ENOTFOUND。セッションのネットワーク許可外。12/10〜12/11 の GitHub の changelog は一次情報で未確認）
- https://workspaceupdates.googleblog.com/ （ENOTFOUND。同上。Workspace / Gemini の更新は今回も未確認）
- https://support.claude.com/en/articles/12138966-release-notes （claude.com/changelog へ 302。リダイレクト先で確認した）

## 一部だけ確認したもの

- https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md （先頭 10 万字。2.1.345 の本文は WebFetch が要約しか返さなかったため、リリースページで全文を取得）
- https://code.claude.com/docs/en/changelog （先頭 10 万字。先頭が 2.1.345 であることのみ確認）
- https://raw.githubusercontent.com/flutter/flutter/stable/CHANGELOG.md （3.50.3 / 3.50.2 の節は WebFetch の要約経由。issue 番号は要約から転記、文言はスライド前に原文確認を）
- https://github.com/cli/cli/releases/tag/v2.107.0 （WebFetch の要約経由）
- https://github.com/nulab/backlog-mcp-server/releases/tag/v0.24.3 （アセット一覧の読み込みに失敗）

## 注意

- 2.1.345 の CHANGELOG.md は WebFetch が「引用制限」で要約に切り替えた。全文はリリースページ（https://github.com/anthropics/claude-code/releases/tag/v2.1.345）から取得できた。今後もリリースページを優先するとよい
- Claude Duet の Google Calendar コネクタの書き込み可否は、検索結果の要約と support 記事で食い違って見える。コネクタ docs 本文は未取得
