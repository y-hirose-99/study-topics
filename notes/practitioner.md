# practitioner 調査メモ（2026-12-16 JST 09 時台 実行）

- 対象期間: reports/2026-12-15.md の後から今回まで（2026-12-15 朝〜2026-12-16 09:xx JST）
- 観点: 社内の実務で明日から試せるか。30 分以内に準備できるデモがあるか。参加者の半数以上が触る技術か
- **結論: 新規候補は 1 件（Claude Desktop の SSH セッション、仮 12 点。TOP3 入りなし）。** 一次情報で大きく動いたのは Claude Code v2.1.348（GitHub 表示 15 Dec 20:07）と、claude.com/changelog の 12/15 付けのエントリ 6 件。2.1.348 は TOP1・TOP3・次点 VS Code のリハーサル手順に効く修正を含む（下の「既出の更新」）
- 確認した一次情報: Claude Code v2.1.348 のリリースページ（全文）、code.claude.com の docs（changelog / mcp / desktop / desktop-ssh / desktop-ssh-admin / code-review-local）、claude.com/changelog（12/14〜12/15）、support 記事 18672918、Flutter releases_linux.json、gh / Backlog MCP Server / GitHub MCP Server / firebase-tools の Releases、runner-images の Announcement

---

## 新規候補

### 1. Claude Desktop の SSH セッションで、開発機やクラウド VM 上の Claude Code を手元の画面から動かす（12/15 に GA）

- **概要**: Claude Desktop の Code タブで「Add SSH connection」から接続先を足すと、Claude Code がリモート機（Linux / macOS / Windows）の上で動き、手元の Desktop が操作画面になる。初回接続時に Desktop がリモートの `~/.claude/remote/` へ Claude Code と helper を入れる（sudo 不要）。`~/.ssh/config` の Host 名・鍵・ProxyJump をそのまま使える。ノート PC を閉じても、リモート側でタスクを続けられる（条件付き）。12/15 に GA が告知され、対象プランに Team が含まれる。
- **参加者が持ち帰れるもの**: 「社内の検証サーバー / クラウド VM 上のリポジトリを、手元の Desktop から Claude Code で触る」接続手順と、持っていかれるもの・持っていかれないもの（skills / hooks / MCP / git の認証情報）のチェックリスト
- **デモ案**: 社外秘でない練習用の Linux VM（または自宅サーバー）に、`~/.ssh/config` の Host 名で接続する → Test connection とホスト鍵指紋の確認 → フォルダを選んで「この README を直して」程度のタスク → リモートで `ls ~/.claude/remote/` を見せて、何が置かれたかを確認する。ノート PC を閉じてもタスクが続くかは、時間が読めないので話だけにする。
- **15 分構成案**:
  1. （3 分）ローカル / cloud / SSH の 3 つの実行場所の違い。データはローカルと同じく Anthropic API に送られる（docs の Data handling）。「信頼できる機械にだけつなぐ」警告
  2. （7 分）デモ: 接続 → ホスト鍵指紋の照合（`ssh-keygen -lf`）→ タスク実行 → `~/.claude/remote/` の中身
  3. （5 分）落とし穴 3 つ: (a) 手元の `~/.claude/skills`・hooks・`~/.claude.json` の MCP はコピーされず、リモートに自分で置く（user-scope plugin と claude.ai の skills はコピーされ、secret もマスクされずに入る）。(b) agent forwarding は常に OFF なので、`git push` 用の認証情報をリモートに用意する。(c) 放置実行は sign-in の残り時間次第（6 時間以下なら最後のメッセージを送ってから閉じる）。Linux で systemd-logind の `KillUserProcesses=yes` だと、切断時に止まる
- **前提（社内で必要な許可など）**:
  - Claude Desktop を使っていること（社内の利用率は不明）。Team の admin console に「Desktop」トグル（組織で Code in Desktop を使えるか）がある。Team での既定値は docs に記載なし（HIPAA の Enterprise だけ既定 OFF と明記）→ Owner に確認
  - 接続先の機械に、各自の個人アカウントがあること（docs は「共有ログインにすると sign-in の credential を読まれる」と警告）
  - 接続先から Claude Code に必要なドメインへ出られること（社内プロキシ / 社内 CA なら別途設定。2.1.347 の TLS 変更と同じ論点）
  - SFTP 有効、ホームに約 1 GB、`noexec` でないこと
  - 管理側で接続先を絞るなら `sshHostAllowlist`（managed settings）。CLI や Bash の `ssh` は絞れない
- **根拠 URL（一次情報）**:
  - https://claude.com/changelog/ssh-sessions-in-claude-desktop-are-generally-available （12/15、対象 Pro / Max / Ultra / Team / Enterprise）
  - https://code.claude.com/docs/en/desktop-ssh
  - https://code.claude.com/docs/en/desktop-ssh-admin
  - https://code.claude.com/docs/en/desktop （Admin console controls、SSH sessions、Data handling）
- **日付**: 2026-12-15（GA 告知）。機能自体はそれ以前からある（docs に Desktop v1.x 台の SSH 関連設定の記載があり、日本語の解説記事もある。beta の開始日は一次情報で確認できなかった）
- **想定スコア**: 新しさ 3 / 実務 2 / 15 分 4 / デモ 3 = **12**
  - 新しさ 3: GA は 12/15 で対象期間内だが、機能は以前からある。「新機能」とは言えない。
  - 実務 2: 参加者の中心は Flutter（iOS シミュレーター・実機が手元に要る）で、リモート開発機を使うのはインフラと一部の Web だけと推測。Desktop の社内利用率も不明。
  - 15 分 4: 要点 3 つに収まる。
  - デモ 3: 接続先の VM を用意する手間がある。社内サーバーはデモに出しにくい。
  - 出し直しの条件（推測）: 社内に共用の開発機 / 検証 VM の運用があり、Desktop の Code タブを使える → 実務 3〜4 で 13〜14 程度
- **既存の候補との関係**: 「Remote Control」（保留 12）とは「席を離れても作業を止めない」の点で重なる。束ねるなら「離席中の作業継続: Remote Control（手元の機械）と SSH セッション（リモートの機械）」の比較 1 枚。cloud scheduled task（保留 13）とは別物で、混同させない。

---

## 既出の更新（v2.1.348 ほか。原文は https://github.com/anthropics/claude-code/releases/tag/v2.1.348 ）

### TOP1 `/code-review` + `/loop`

1. **2.1.348 の変更**: "Changed `/code-review` in the terminal and cloud, on Opus 5.5 and Fable below max effort, to look for missed bugs and hide minor findings; `--include-nits` or `--include-pre-existing` shows them"。
   - Nit / Pre-existing を隠すのは、docs では 2.1.347 以前からターミナルの既定（`claude -p` / SDK は 2.1.347〜）。2.1.348 の新しい点は「見逃したバグを探す」挙動と、cloud への拡大（と読める。どこまでが新しいかは原文から断定しない）。
   - docs（code-review-local.md）の重要度の表は、今も Important / Pre-existing / Nit のまま（12/16 確認）。
   - → **案 A（最新版で再リハーサル）なら 2.1.348 以上で**。結果の件数や内容が 2.1.347 と変わる可能性がある（推測）。
2. **`gh` からのサインアウト不具合の修正**: "Fixed Claude Code signing you out of the GitHub CLI (`gh` 2.103+) by stopping a `gh` call while it renewed your token"。`--comment` や `/loop` の CI 見張りは `gh` を使う。**2.1.332 固定でデモするなら、`gh` の実行中に Esc で止めない**（リハーサルメモ。スライドには載せない）。
3. cloud セッションで `/code-review <番号>` が PR ではなく checkout 中のブランチを見ていた不具合の修正（新しい `gh` 使用時）。ローカルのデモには関係しない。
4. 使用上限で、定期タスクなどが Claude を起こすたびに上限メッセージが繰り返される不具合の修正（`/loop` も含まれるかは不明、メモのみ）。

### TOP2 Flutter 3.50 移行

- 変化なし。stable 3.50.3（2026-12-10T23:52Z）、beta 3.52.0-0.1.pre（12/12）のまま。

### TOP3 許可確認との付き合い方（今回も想定問答。スライドには足さない）

1. **`xargs` の breaking（2.1.347）の緩和**: "Improved `claude -p` and `dontAsk` mode: when a permission rule allows a program but not through `xargs`, Claude now runs the program directly instead of giving up"。想定問答「`xargs rm` が止まるようになった件は？」→「2.1.348 から、`claude -p` ではプログラムを直接実行するよう回り込む」。
2. **skill の `!` シェル行の変更（`claude -p` とパイプ実行）**: "`!` shell lines in skills and commands that use piped arguments, beyond one plain word, are left for Claude to run; pass arguments you trust in the prompt instead"。構成 3（skill のシェル実行）に関わる。対話モードのデモには関係しないと読める。`PreSkillShellCommand` への言及はない。想定問答の 1 行に。
3. **auto mode + hook の回帰の修正**: hook（`PreToolUse` / `PermissionRequest`）が `package.json` などに触れていると、auto mode が最初の編集を拒否していた（2.1.346 の回帰）。auto mode で hook を見せるなら 2.1.346〜2.1.347 は避ける（TOP3 は auto mode のデモをしない方針なので、メモのみ）。
4. auto mode がブロックした後の確認で、パイプや `&&` を含むコマンドもセッション中ずっと許可できるようになった。auto mode で何も消さない Bash を危険な削除と誤判定する不具合も直った。
5. Windows: Git Bash で直接打ったホームフォルダの `rm` を拒否するチェックを追加（スクリプト・`bash -c`・PowerShell は対象外）。2.1.347 の組み込み `rm` ガードの Windows 版で、限定的。想定問答のみ。
6. `/permissions` と `/config` が、設定ファイルに書けなかったのに「変更した」と表示する不具合の修正。**誤ったルールのデモで設定ファイルが読み取り専用だと誤解を招く**ので、デモは 2.1.348 以上が無難（推測）。

### 次点 VS Code（ターミナル読み取り + Fix / Resolve）

1. **許可確認の誤爆の修正（#116867）**: メッセージ欄に打った数字・チャットをクリックした後の Enter・Find での Enter で、許可確認に答えてしまっていた。ターミナル読み取りの確認（Manual / Accept edits）を見せるデモに直結 → **デモは 2.1.348 以上を推奨**（前回の「2.1.347 以上」から引き上げ）。
2. **new look の見た目の変更**: 自分のメッセージは右側の吹き出しになり、選択コード・**ターミナル出力**・ブラウザのタブが吹き出しの中にチップで表示される。スクリーンショットはデモで使う版に揃える。
3. auto / bypass で Bash が変えたファイルも「Review Session Changes」に出るようになった（Git リポジトリのみ）。
4. 提案 diff を Save で閉じると変更が消える不具合、Claude が編集した後も古い選択範囲を扱う不具合などの修正（Fix デモに関係）。
5. サインアウトすると、開いているチャットの Remote Control も OFF になる。

### 保留中の候補への影響（短く）

- **Remote Control**: `claude remote-control` が起動のたびにアーカイブ済みのセッションを開き直す不具合、管理者が許可した後も起動を拒む不具合、ログイン期限切れで background セッションを消すとサインアウトされる回帰（2.1.347）を修正。デスクトップで既読にしてもスマホで未読のままの不具合も修正。デモするなら 2.1.348 以上。SSH セッション（新規 1）と束ねる案あり。
- **cloud scheduled task / 新しい Projects**: 一部の cloud セッションで `/memory` が使え、読み込んだ `CLAUDE.md` を表示する。Projects の「cloud スレッドは CLAUDE.md は読むが permission rules / hooks は読まない」を、デモで目に見える形で示せる可能性がある（推測、「一部の」セッションのみ）。cloud / Remote Control のセッションで、ブランチがベースからどれだけ遅れているかが表示されるようになった。
- **新しい Projects / Duet**: support 記事 18672918 は今も「12/17 から既定 ON」（12/16 確認）。**明日**。
- **plugin 配布**: marketplace の更新が、自分の未 push の変更を消していた不具合を修正（`~/.claude/plugins/.trash` に退避）。private リポジトリの `git-subdir` plugin が macOS で入らない不具合も修正。plugin skill が多いセッションの起動が速くなった。
- **Skills over MCP**: 変化なし。
- **`gh event listen`**: gh は v2.107.0（12/10）のまま。参考: 12/15 に Claude Code の「MCP events」（beta、`CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS=1`、「build.finished」のようなイベントで Claude が動き出す）が出たが、**対象は Pro / Max / Ultra で Team は含まれない**（docs 原文 "a claude.ai sign-in on a Pro, Max, or Ultra plan"）。Team が対象になれば、TOP1 の `/loop` による CI 見張りの代わりになり得る（推測）。
- **Backlog MCP Server**: v0.25.0（12/14）のまま。
- **GitHub MCP Server**: v2.3.0（11/24）のまま。
- **runner-images**: Announcement の最新は #15456（12/3）のまま。
- **Firebase CLI（却下済み、11/25）**: v15.39.0（12/10）で Crashlytics の issues / events / reports のコマンドが追加。v15.40.0（12/14）で Crashlytics MCP の `list_events` に `filter.issueId` が必須になった。却下時の出し直し条件（firebase.google.com が読める + 社内の Crashlytics 利用の確認）は満たしていないので、出し直さない。

---

## 勉強会とは別に周知したほうがよいもの

1. **【Owner へ、明日】新しい Projects / Duet の 12/17 既定 ON**（日付に変化なし）。
2. **2.1.347 に上げて、社内プロキシ経由で全メッセージが 403 になった人は 2.1.348 へ**: "Fixed every message failing on newer models behind a gateway or cloud proxy that refuses a new beta header with a 403 naming it (regression in 2.1.347)"。HTTP MCP サーバーが短いネットワーク断の後にツールを失う回帰（2.1.347）も修正。社内の Backlog MCP（stdio）が該当するかは不明。
3. **auto memory の `MEMORY.md` は「必ず従う指示」として扱われなくなった（2.1.348）**: 厳密なルールは `CLAUDE.md` に書く。
4. **`claude -p` の skill で、パイプの引数を `!` シェル行に渡している人**は挙動が変わる（上の TOP3 の 2）。
5. 2.1.341〜2.1.346 で始めた会話で、覚えさせたパスワードやコードを auto memory から消していた不具合が修正された（そもそも auto memory に secret を置かないことを周知する機会）。
6. claude.ai/design は 12/14 に閉鎖済み（claude.com/changelog 12/14 "The standalone claude.ai/design site closed on this date"）。前回の未確認事項は解消。

---

## 候補にしなかったもの

- **Voice conversations in Claude Code（12/15、public beta、Team 対象）**: Desktop の Code タブと claude.ai/code の cloud セッションで「Talk to Claude」から音声で指示できる。参考 5/2/3/3 = 13。見送りの理由: 対応言語（日本語）が一次情報に記載なし。勉強会の会場や執務室で声を出して使う場面が限られる。許可確認やプラン承認は画面で答える必要があり、手を空けられるわけではない。cloud で使うなら Cloud sessions のトグルが要る。日本語で使えると確認できれば「レビュー中に声で追加指示」のデモで 14〜15 程度（推測）。根拠: https://claude.com/changelog/voice-conversations-in-claude-code 、 https://code.claude.com/docs/en/desktop （"Talk to Claude in a voice call"）
- **MCP events（12/15、beta）**: Team 対象外（上記）。参考 5/1/3/2 = 11
- **Salesforce in Claude GA**: 社内ツールに Salesforce なし
- **Claude profiles（Max）、`/buddy`**: Team 対象外、または業務に関係しない
- **Claude Design が Claude に統合（12/14）**: 勉強会の参加者（エンジニア）の業務に直結しない。対象プランの記載なし
- **2.1.348 の `UserPromptSubmit` hook の `attachments`、`CLAUDE_CODE_RESTORE_CONFIG_FROM_BACKUP`**: 単独で 15 分にならない。TOP3 の想定問答にも足さない
- **Self-hosted runner の breaking 4 件（2.1.348）**: 社内で self-hosted 環境を使っていないと推測

---

## 取得できなかった URL

| URL | 状態 |
|---|---|
| https://dev.classmethod.jp/articles/claude-code-ssh-sessions-instructions/ | ENOTFOUND（セッションのネットワーク許可リスト外。SSH セッションの提供開始時期を確かめるために試した二次情報。案内に従い、以降は他サイトを試していない） |
| https://support.claude.com/en/articles/12138966-release-notes | claude.com/changelog への 302 転送（転送先は取得済み） |
| https://code.claude.com/docs/en/desktop-changelog.md | desktop.md と同じ内容が返り、Desktop の版ごとの日付は取れなかった |
| https://code.claude.com/docs/en/changelog | 先頭は 2.1.347 のまま（2.1.348 は未掲載）。2.1.348 は GitHub のタグページで確認 |

- workspaceupdates.googleblog.com / workspace.google.com / blog.google / github.blog / docs.github.com / dart.dev は、前回までの ENOTFOUND のため今回は試していない。
- **未確認の事項**: SSH セッションの beta 開始日、Team の「Desktop」トグルの既定値、音声会話の日本語対応、2.1.348 の `/code-review` 変更のうち 2.1.347 からの差分の範囲、cloud の `/memory` がどのセッションで使えるか。
- 運用メモ: 今回も PostToolUse フックのエラー（`/root/.claude/hooks/wf-collector.py` がない、`base64: invalid input`）が毎回出た。調査には影響していない。
