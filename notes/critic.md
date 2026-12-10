# critic 判定メモ 2026-12-10（JST）

- 対象: notes/trend-scout.md（新規 2）、notes/practitioner.md（新規 2、うち 1 件は trend-scout と同じ）→ 新規候補は 3 件
- 結論: **採用可 0 / 条件付き 2（Explore、sandbox は TOP3 に吸収）/ 却下 1（Async tools）**。TOP3（18 / 17 / 16）と次点の点は変えない。新規候補で TOP3 を入れ替える必要はない
- 確認方法: WebFetch で原文を取得した。ツールの制約で、1 回に引用できるのは 125 字まで。長い bullet は 125 字未満の断片に分けて、原文どおり引用させた
- **WebFetch の揺れ（practitioner の報告どおり）**: 同じ CHANGELOG を 2 回取得したところ、1 回目は「VS Code の信頼済みフォルダの bullet はない」と返し、2 回目は `[VSCode] Changed chats to start only in folders that you trust...` を原文で返した。2 回目のほうが具体的な原文を返しているので、2 回目を採る。「該当なし」という返答は信用しないこと

---

## A. Claude Code 2.1.341 の事実確認

### 存在・公開日時
- GitHub Releases の Atom フィードで確認した。**v2.1.341 は `2026-12-09T20:25:55Z`（JST 2026-12-10 05:25:55）に公開**。公開者は `claude-code-publisher`（GitHub App）。参考までに、v2.1.340 は `2026-12-08T22:05:51Z`（JST 12/9 07:05）
  - practitioner の「09 Dec 20:25、UTC なら JST 05:25（推測）」は正しかった。推測ではなく確定として扱ってよい
- raw の CHANGELOG.md（main）には `## 2.1.341` の節があり、その次は `## 2.1.340`
- code.claude.com/docs/en/changelog の先頭は、今も **2.1.340（December 8, 2026）**。2.1.341 は載っていない（今回取得した先頭 10 万字の範囲）
- sandboxing.md には "Requires Claude Code v2.1.341 or later." がすでに入っている（docs のほうが changelog ページより先に更新されている）

### 主要な記述（原文と practitioner の要旨の照合）
| 項目 | 原文（CHANGELOG.md 2.1.341、断片をつないだもの） | practitioner の要旨との違い |
|---|---|---|
| sandbox の認証情報 | "Changed sandboxed commands to no longer read saved SSH, cloud and similar logins by default; allow one with `sandbox.filesystem.allowRead`, or all with `sandbox.credentials.preset` set to `"none"`" | **changelog はパスを挙げていない**。`~/.ssh` などの一覧は sandboxing.md にある。docs の一覧は `~/.ssh`（`known_hosts`、`allowed_signers`、`*.pub` 最大 100 個を除く）、`~/.aws`、`~/.config/gcloud`、`~/.azure`、`~/.okta`、`~/.vault-token`、`~/.terraform.d/credentials.tfrc.json` / `~/.terraformrc`、`~/.gnupg`、Claude Code のサインイン用トークンファイル。practitioner の「など」は、この一覧の一部を挙げたもの |
| 誤った permission rule | "Fixed Claude Code sometimes undoing another program's edit to `settings.json`, and deleting mistyped permission rules before it could warn you about them" | 一致する。原文は "invalid" ではなく **"mistyped"**。1 つの bullet に 2 つの修正が入っている点も practitioner の記述どおり |
| `"defaultMode": "default"` | "Fixed sessions starting in auto mode when `"defaultMode": "default"` is at the top level of your managed or user settings; they now start in manual mode" | 一致する。原文の末尾にある「**manual mode で始まるようになった**」が practitioner のメモにはない |
| VS Code の信頼済みフォルダ | "[VSCode] Changed chats to start only in folders that you trust, including your home folder" | 一致する。Windows の二重確認は別の bullet（"Windows: Fixed folders that you trusted in VS Code being asked about again in a terminal, and the other way round"） |
| `claude -p` のアカウント切り替え | "Changed `claude -p` to stop before continuing another account's or API key's session (rolling out). `--allow-account-switch` or `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1` lets it continue" | 一致する。**(rolling out)** で、全員に一度に適用されるわけではない |
| キーヒントの小文字化 | "Changed key hints in dialogs to lower case, such as `enter to confirm`; update any scripts that look for the old text" | 一致する |
| cloud の定期タスク | "[Claude Code on the web] Fixed recurring scheduled tasks sometimes being skipped when their session couldn't start" | 一致する。これとは別に、ローカル向けの bullet がある: "Fixed scheduled tasks sometimes running in several sessions at once, or not running in a background session that was restarted"（`/loop` が対象かは不明。practitioner の慎重な扱いは妥当） |
| Xcode / Gradle のテスト | "Fixed failed Xcode, Swift and Android Gradle test runs not being marked as failed when their output was piped through another command" | 一致する。**`flutter test` は挙げられていない**。Flutter の Dart テストが対象になるかは不明（推測では、ネイティブ側のテストを直接実行した場合だけ） |

### practitioner のその他の記述（原文で確認できたもの）
- "Fixed `/code-review` not following a repository's REVIEW.md in cloud sessions"（確認済み）
- "Fixed "Always allow" rules being asked for again after you accept a plan in the desktop app or an IDE"（確認済み）
- "[VSCode] Changed permission prompts and questions to leave the keyboard in the message box, so you can keep typing when one appears"（確認済み）
- "[VSCode] Fixed pasted text over 50,000 characters being refused: up to about 150 KB is now attached"、"[VSCode] Fixed `@terminal` mentions sending another terminal's output, or none"、"[VSCode] Fixed Claude in the terminal not knowing which file is open until you click in it"（確認済み）
- telemetry: "Fixed plugins and skills from your claude.ai account not syncing when `DISABLE_TELEMETRY` or `DO_NOT_TRACK` is set or when your editor's telemetry is off in VS Code"（確認済み）
- "[Claude Code on the web] Added automatic resuming of subagents after a cloud session restarts"（確認済み）
- "[Remote Control] Added "Compare against" to a session's Changes pane at claude.ai/code"、"[Remote Control] Improved choosing where a new session starts at claude.ai/code"（確認済み）
- **critic が確認していないもの**: Remote Control の修正 3 件（1 回拒否すると切断 / Stop all tasks 後の再開 / 再接続でタイトルが変わる）と、cloud の「サブエージェントが動いているのに完了と表示される」。照合の質問に入れなかったので、確認できていない。「ない」とは言っていない

### practitioner が拾っていない、注意すべき bullet（原文）
- "Changed demo mode (`IS_DEMO`) and background sessions to ask for folder trust"（設定 `projects["<path>"].hasTrustDialogAccepted` を `true` にする旨の断片あり）→ 無人のバックグラウンド実行が信頼確認で止まる可能性がある。TOP1 の「バックグラウンド実行（ターミナル既定）」と同じ意味の "background sessions" かどうかは不明（推測）
- "Changed claude.ai connectors that your organization limits: tools without a setting of their own now ask before every use" → TOP3 に関係する（許可確認の話）
- "Changed Claude to ask before it uses a worktree of another repository, such as a submodule, that you haven't trusted"

---

## B. 新規候補の判定

### 1. Claude の Explore（beta、12/9）— **条件付き**（参考 5 / 3 / 4 / 3 = 15）

**既出チェック**: 過去テーマとも backlog とも重ならない。backlog の Computer use 行にある「artifact アプリ化と束ねない」は別の話。Projects とも束ねない（practitioner の判断どおり）。

**根拠チェック（一次情報。原文で確認済み）**:
- changelog（Dec 9, 2026）: Team は既定で ON、Enterprise は Owner が有効にするまで OFF。web と desktop の beta。公開ページは EU / UK にない（ここは changelog だけが根拠。support 記事は "It isn't available in some regions." として地域を挙げていない）
- support 18944548 の原文:
  - 既定: "It's on by default for Team plans and off by default for Enterprise plans."
  - 掲載範囲: "Team plans start on "All artifacts."" 選択肢は "What shows on Explore" の 3 つ（"Only what members add" / "New artifacts" / "All artifacts"）
  - 過去の artifact: 「All artifacts なら過去に組織で共有した artifact も載る」と直接書いた文はない。"New artifacts" に戻すと "Earlier artifacts stop showing unless someone added or featured them." とあるので、そう読むのが自然（**読み取りであって、明記はされていない**）。trend-scout の「過去に組織共有した artifact も自動で載る」は、太字の断定から「と読める」に弱めること
  - 前提: "Artifacts and Organization-wide sharing must be on." 設定できるのは "Owner or Primary Owner"
  - Owner の設定: Organization settings > Artifacts の "Organization artifacts in Explore" / "Public artifacts in Explore"（"Leave it off to show only your organization's artifacts."）。Team での Public の既定値は明記がない（trend-scout の記述どおり）
  - "People aren't notified when their artifacts start showing."
  - Your org に出る範囲: "Only artifacts shared with your whole organization, with a group, or by public link can appear in" Your org。**公開リンクで共有した artifact も対象**。グループ共有の artifact はそのグループにだけ出る
  - "Explore doesn't make anything public or change who can open your artifacts."
  - Make your own: "The original's files and, for your organization's artifacts, any saved data they can see." コピーは非公開で始まり、元の artifact の共有が止まっても残る
  - ラベル: "Claude reads each artifact's title and description and, for many artifacts, the start of its content."（saved data を含み得る）。組織ごとの一覧は Explore に 6 件以上の artifact が必要で、"can take a day or more to appear"
  - 既定で ON のものはほかにもある（Team）: Personalized recommendations、Achievements
- claude.com/resources/articles/explore-artifacts（12/9、Anthropic の記事）: 既定値の記述は changelog と同じ。過去分が載るかは書いていない

**時間チェック**: 3 部構成で収まる。ただし Owner 設定の説明まで入れると、一般メンバー向けの話と管理者向けの話が混ざる。

**対象チェック**: Claude Team は全員が使っている。ただ、artifact を作って組織に共有しているエンジニアが半数以上いるかは不明で、モバイル / Web / インフラのどの業務にも直接は効かない。

**厳しめの指摘**:
- 中身の重心は「勉強会ネタ」より「Owner への周知」にある。周知の部分は勉強会を待たずに今すぐ出すべきもの（下の C）で、発表に残る部分は薄くなる
- デモ 3 にとどめた理由: 社内で Organization-wide sharing が ON かは不明。他のメンバーの画面で見せるにはアカウントが 2 つ要る。ラベルは 6 件以上・1 日以上かかるのでデモに使えない。Owner 設定の画面は一般メンバーにはデモできない。practitioner のデモ 4 は高すぎる
- 実務 3 は妥当（practitioner・trend-scout と同じ）

**直し方（条件）**:
1. Owner に「Artifacts / Organization-wide sharing / Organization artifacts in Explore」の現在の状態を確認してから出す。OFF ならデモができないので 12 程度（推測）
2. 構成を「artifact で社内向けの小さな道具を作り、Explore で配って、同僚が Make your own で流用する」という AI 活用の具体例 1 本にする。注意点は 3 つに絞る（通知なしで並ぶ / Make your own のコピーに saved data が入る / 公開リンクで共有したものも Your org に出る）。Owner の設定は 1 枚にまとめる
3. 「既に既定で ON」とは言わない。言ってよいのは「Team の既定は ON。ただし Artifacts と Organization-wide sharing が ON の場合」まで
4. 社内で共有済みの artifact を実際に見せるなら、作成者の了承を取る（本人に通知が届かないため）

### 2. Messages API の Async tools（GA、12/9）— **却下**（参考 5 / 1 / 2 / 2 = 10）

**根拠チェック**: changelog（Dec 9）の原文は "Async tools are generally available on the Messages API, and in public beta on Claude Managed Agents."、"with Claude Opus 4.8 and newer models"、wait ツールは `wait_20261101`、"They aren't available in batch requests, or to some organizations and platforms." Claude Code への言及はない。docs（async-tools）の frontmatter は `status: stable`。対応プラットフォームは Claude API、Bedrock、Claude Platform on AWS、Claude Models on Google Cloud（Anthropic managed / Google managed）、Microsoft Foundry。HIPAA は "Not eligible"、ZDR は eligible（Covered Models を除く）。trend-scout の記述はおおむね正しい。ただし「Google Cloud でも stable」の根拠は changelog ではなく docs。

**却下理由**:
- 社内の Claude は Team プラン（claude.ai と Claude Code）。CLAUDE.md の社内ツールに API や Vertex の記載はなく、API キーや Vertex で Claude を使っている事実も確認されていない。参加者が明日から試せない（対象チェック不合格）
- 価値を伝えるには、tool use のループ（tool_use / tool_result）と、アプリ側で状態を持つこと（"The API keeps no connection open during a wait, measures no timeout"）を先に説明する必要がある。15 分では前提の説明で終わる
- デモには API キーと自前のツールループのコードが要る。30 分で用意するのは難しい
- 出し直せる条件: 社内で API を使って自前のエージェントや社内ボットを作っているチームが実在する場合。その場合も 13 程度（推測）

### 3. Claude Code の sandbox と 2.1.341 の認証情報の非表示 — **条件付き（単独では却下寄り。TOP3 に 1 行で吸収）**（単独の参考 4 / 2 / 3 / 4 = 13）

**既出チェック**: **TOP3「許可確認との付き合い方」と実質的に重なる。** TOP3 の構成 1 には「Bash の deny / ask は security boundary ではない。強制したいなら sandbox」の 1 枚がある。この候補はその 1 枚を広げたもので、同じ回に出すと 2 枠で同じ話をすることになる。

**根拠チェック（sandboxing.md の原文で確認済み）**:
- "The sandbox is off by default."、"The sandbox runs on macOS, Linux, and WSL2. On native Windows, Claude Code runs commands unsandboxed."
- "The list applies only to sandboxed commands." / "Claude's Read tool, unsandboxed retries, ... can still read these locations." Read ツールを止める例として `Read(~/.aws/**)` の deny を挙げている
- 有効になる設定: "Claude Code honors `preset`, and an `allowRead` entry for one of these locations, only from user settings, managed settings, and the `--settings` flag."（プロジェクト設定では効かない。practitioner の記述どおり）
- managed では `preset: "standard"` も使える
- `failIfUnavailable`: 既定では、sandbox が使えない環境だと sandbox なしで動く。`true` にすると起動時に終了する

**厳しめの指摘**:
- 実務 3 → 2: sandbox は既定で OFF。社内で sandbox を ON にしている人がどれだけいるかは不明で、ネイティブ Windows の人は対象外。「半数以上が触る」には遠い
- 15 分 4 → 3: sandbox とは何かを説明し、隠れる範囲と隠れない範囲（Read ツールや sandbox 外での再実行は読める）、設定がどのスコープで効くかまで話すと、要点が 3 つを超える
- **デモの落とし穴**: practitioner の「Bash で `cat ~/.aws/config` させて読めないことを見せる」は、Claude が Read ツールに切り替えたり、sandbox 外で再実行を求めたりすると、読めてしまう。「隠れたはずなのに読めた」と見える危険がある。見せるなら `Read(~/.aws/**)` の deny と組み合わせ、sandbox 外での再実行は拒否する、と台本を決めておく
- 「SSH 鍵が隠れるので、sandbox 内の `git push` が失敗する可能性」は推測のまま。`known_hosts` は除外されて見える（docs）が、ssh-agent 経由の扱いは未確認

**直し方（条件）**: 単独の枠にはしない。TOP3 の構成 1 の sandbox の 1 枚に、次の 1 行を足す。
「2.1.341 から、sandbox 内のコマンドは SSH やクラウドの保存済みログイン（`~/.ssh`・`~/.aws`・`~/.config/gcloud` など）を既定で読めない。ただし Read ツールは読めるので、`Read(~/.aws/**)` の deny と併用する」
TOP3 とは別の回で単独で出すなら、sandbox を実際に使っている人が社内にいることを確認したうえで、13 程度。

---

## C. 既出候補への影響（点の変更はなし）

| 候補 | 現在 | 判定 | 理由・対応 |
|---|---|---|---|
| TOP1 `/code-review` + `/loop` | 18 | 据え置き | 2.1.341 の REVIEW.md の修正は cloud セッションのもの（ローカルの 2.1.332 固定デモには関係しない）。ローカルの scheduled tasks の修正が `/loop` に関係するかは不明なので、リハーサルメモにだけ残す。**"background sessions to ask for folder trust" については、デモを最新版でやるなら、バックグラウンドの `/code-review` が信頼確認で止まらないかをリハーサルで確かめる（推測。2.1.332 固定なら関係しない）** |
| TOP2 Flutter 3.50 移行 | 17 | 据え置き | 変化なし（trend-scout・practitioner とも同じ報告。critic は再取得していない）。Xcode / Gradle の修正は TOP2 のスライドに入れない（practitioner の判断が妥当）。`flutter test` は対象として挙げられていない |
| TOP3 許可確認との付き合い方 | 16 | 据え置き（構成 1 に 1 行追加） | (1) sandbox の 1 枚に、上記 B-3 の 1 行を足す。(2) **誤ったルールのデモは 2.1.341 以上でリハーサルする**。原文は "deleting mistyped permission rules before it could warn you about them"。settings.json を直接編集する見せ方の場合、古い版では警告が出る前にルールが消える可能性がある（`/permissions` で追加する方法も対象になるかは不明、推測）。(3) `"defaultMode": "default"` の修正は、デモ機の設定を確認するだけで、スライドには入れない。(4) "claude.ai connectors that your organization limits ... now ask before every use" は想定問答に回す。実務 3 は据え置く（sandbox の 1 行を足しても、参加者の半数以上には効かない） |
| 次点 VS Code 拡張 | 16 | 据え置き | "[VSCode] Changed chats to start only in folders that you trust, including your home folder" → デモ用のリポジトリを事前に信頼済みにする。permission prompts の表示中もフォーカスがメッセージ欄に残る変更で手触りが変わるので、デモの版は 2.1.341 以上に揃えるのを推奨（practitioner の提案に同意）。機能の追加ではないので点は上げない |
| cloud scheduled task | 13 | 据え置き | 定期タスクが飛ばされる不具合の修正と、サブエージェントの自動再開は確認済み。機能の追加ではない |
| Remote Control | 12 | 据え置き | Compare against、開始場所の選び方の改善は確認済み。Owner の条件は変わらない |
| Skills over MCP / plugin 配布 | 14 / 11 | 据え置き | telemetry を OFF にしていると同期されない不具合の修正は確認済み。周知 1 行の候補 |
| Computer use / Projects（Owner 確認事項） | 13 / 13 | 据え置き | Owner への確認事項に Explore を足す。**Explore は Team で既に既定 ON（前提を満たしていれば）なので、Projects の 12/17 より急ぐ** |

---

## D. 勉強会とは別に周知すべき事項（急ぎ順）

1. **Claude Team の Owner へ: Explore（beta、12/9）。** Team では既定で ON（Artifacts と Organization-wide sharing が ON の場合）。既定の掲載範囲は「All artifacts」で、組織・グループ・**公開リンク**で共有された artifact が並び得る。本人には通知されない。ラベルの生成で、Claude が artifact のタイトル・説明・本文の冒頭（saved data を含み得る）を読む。Personalized recommendations と Achievements も Team では既定で ON。止める・絞るなら、Organization settings > Artifacts で「Organization artifacts in Explore」を OFF にするか、「What shows on Explore」を「Only what members add」にする
2. **`"defaultMode": "default"` を managed / user 設定のトップレベルに書いている人へ:** 2.1.341 から、意図どおり manual mode で始まる。これまで実際には auto mode で回っていた無人実行は、許可確認で止まる可能性がある（推測）
3. **`claude -p` で無人実行している人へ:** 別のアカウントや API キーのセッションを続けようとすると止まる（rolling out）。`--allow-account-switch` か `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1` を使う
4. **バックグラウンドセッションを使っている人へ:** 2.1.341 から、フォルダの信頼確認を求めるようになった（どの実行形態が含まれるかは未確認）
5. **sandbox を使っている人へ:** sandbox 内のコマンドから SSH やクラウドのログイン情報が見えなくなる。必要な場所だけ、ユーザー設定の `sandbox.filesystem.allowRead` で戻す（プロジェクト設定に書いても効かない）
6. **ダイアログの文字列をスクリプトで照合している人へ:** キーのヒントが小文字になった（`enter to confirm`）
7. **Claude Code に Xcode / Swift / Android Gradle のテストをパイプ付きで回させていた人へ:** 2.1.340 以前は、失敗しても失敗と判定されていなかった可能性がある。結果を確認し直す
8. telemetry を OFF にしている人へ: claude.ai アカウントの plugin と skill が同期されていなかった可能性がある（2.1.341 で修正）

---

## 取得できなかった URL
- https://api.github.com/repos/anthropics/claude-code/releases/tags/v2.1.341 （403。公開日時は代わりに https://github.com/anthropics/claude-code/releases.atom で確認した）

## 一部だけ確認したもの
- https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md （先頭 10 万字。2.1.341 の節は質問した項目について原文の断片で確認した。2.1.341 の全 bullet（約 54 件）を通しで照合してはいない）
- https://code.claude.com/docs/en/changelog （先頭 10 万字。先頭が 2.1.340 であることを確認）
- https://code.claude.com/docs/en/sandboxing.md （先頭 10 万字）
- https://github.com/anthropics/claude-code/releases/tag/v2.1.341 （表示上の時刻は "09 Dec 20:25" のみ）
- https://github.com/anthropics/claude-code/releases.atom （先頭 10 万字）

## 未取得（今回は試していない）
- https://platform.claude.com/docs/en/managed-agents/async-tools （却下判定には影響しない）

## 確認に使った URL
- https://claude.com/changelog/explore-is-now-in-beta
- https://support.claude.com/en/articles/18944548
- https://claude.com/resources/articles/explore-artifacts
- https://claude.com/changelog/async-tools-keep-claude-working
- https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools
