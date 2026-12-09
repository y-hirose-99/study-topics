# critic 判定メモ（2026-12-09 JST 実行分）

- 対象: notes/trend-scout.md（新規 1 件 + 既出の更新）、notes/practitioner.md（新規なし + 既出の更新 5 件）
- critic が今回、原文を取得して確認した一次情報:
  - https://support.claude.com/en/articles/18672918
  - https://claude.com/changelog （一覧）
  - https://claude.com/changelog/claude-projects-beta-team-enterprise
  - https://claude.com/blog/claude-projects-beta-on-team-and-enterprise
  - https://claude.com/changelog/claude-tag-in-slack-is-generally-available
  - https://claude.com/changelog/claude-tag-read-only-github-access
  - https://claude.com/docs/claude-tag/admins/setup-overview
  - https://code.claude.com/docs/en/changelog （2.1.340 の節は全文）
  - https://code.claude.com/docs/en/permission-modes.md （全文。2 回に分けて取得）
  - https://code.claude.com/docs/en/headless.md
  - https://code.claude.com/docs/en/routines.md
- 結論の要約: **新規の Claude Tag は却下。Projects の既定 ON は「12/17 から順次」が現時点の公式情報（周知を差し替える）。2.1.340 の `mv` 変更は TOP3 に 1 行だけ足す。点の変更はなし。TOP3 は 18 / 17 / 16 で据え置き。**

---

## 1. 新規候補「Claude Tag in Slack（12/8 GA）」→ **却下**

| チェック | 判定 | 内容 |
|---|---|---|
| 既出 | OK | 過去テーマ・backlog とは重ならない |
| 根拠 | OK（一次情報） | changelog の個別ページで "Available on Team and Enterprise plans." を確認した。Owner がセットアップする必要がある（"Once a Claude organization Owner sets it up"）。既定で ON かどうかは書かれていない |
| 時間 | NG | 前提の説明が重い（下表）。15 分のうち半分以上がセットアップ条件の説明になる |
| 対象 | NG | CLAUDE.md の社内ツールに Slack がない。参加者の大半が使っていない |

却下の具体的な理由（setup-overview.md の原文で確認した前提条件）:
1. **Slack ワークスペースが必要で、さらに Slack のワークスペース管理者が要る。** "Running `@Claude connect` requires a Slack workspace admin; installing the app usually does too." とある。社内に Slack がなければ、デモ環境を作ること自体ができない。
2. **Claude 組織の Owner がセットアップする必要がある。** さらに **Routines（= cloud scheduled task のトグル）を ON にする必要がある**（"Until it is, Claude answers every mention and DM with a reply that it's unavailable"）。
3. **Team プランでは、チャンネルでの作業は組織の使用量残高（usage credits）から引かれる。** "on a Team plan nothing runs until credits are loaded" とある。月額の上限は `$2,500` があらかじめ選ばれている。つまり、試すだけでも課金の判断が要る。
4. 12/7 に追加された GitHub の読み取り専用アクセスも、Admin が Organization settings > Claude Tag で設定するもの。一般の参加者は持ち帰って試せない。

- 参考スコア: 新しさ 5 / 実務 1 / 15 分 2 / デモ 1 = **9**（trend-scout の 11 から、15 分とデモを 1 ずつ下げた）
- 出し直しの条件: 社内に Slack を使う部署や客先との共有チャンネルが実在し、Owner が Routines と usage credits を了承した場合に限る。その場合でも、対象者が一部に限られるので 12 程度の見込み（推測）。
- Owner への確認事項に入れる必要もない（Slack がない前提なら、聞くことがない）。

---

## 2a. 【最重要】新しい Projects の Team での既定 ON 日 → **現時点の公式情報は「2026-12-17 から順次」**

原文の確認結果（12/9 に critic が取得）:

| 一次情報 | 既定 ON 日の記載 |
|---|---|
| support.claude.com/en/articles/18672918（"Updated this week"、正確な日付は表示なし） | **"In eligible Team organizations, the new version starts turning on by default December 17, 2026"**、"unless an Owner or Primary Owner keeps it off before then"、"Keep disabled" も "before December 17, 2026"。Chat and Cowork unified は "December 1, 2026" のまま |
| claude.com/changelog の 11/30 の項目（個別ページ） | **日付の記載なし。** "is now in beta on Team and Enterprise plans." と "An Owner can turn on Projects in Organization settings > Projects." だけ |
| claude.com/blog/claude-projects-beta-on-team-and-enterprise（11/30 公開） | **現在の本文には日付の記載なし。** "Keep disabled" という語もない。"As the Project coordinator setting rolls out, Owners can turn on projects in Organization settings > Projects." とある |

判定:
- **日付を書いている一次情報は support 記事だけで、そこには「12/17」とある。** changelog と blog は日付に触れておらず、矛盾もしない。したがって、現時点の公式情報は「12/17 から順次」と判断する。trend-scout の報告は正しい。
- 前回までの「12/9」の出どころについて: 検索エンジンの要約には、同じ blog の文として "projects start turning on by default December 9 unless an Owner selects Keep disabled" が残っている。しかし現在の blog 本文にはこの文がない。**blog から 12/9 の文が削除され、support 記事は 12/17 に書き換えられた**と見るのが自然（推測。どちらのページにも変更履歴は書かれていない。検索要約は古いキャッシュの可能性があり、根拠には使わない）。
- 注意: 2.1.340 の changelog にある「Claude Desktop が December 17, 2026 に 4 つの設定を受け付けなくなる」（Gateway 向け）は、日付が同じだけの別件。混同しない。

リードへの提案:
- 周知の「【今日中】12/9 から既定 ON」は、**「Team の既定 ON は 12/17 から順次に延期された模様（support 記事による）。止めるなら 12/17 より前に Owner が Keep disabled」** に差し替える。
- 「延期された」と言い切らず、「support 記事の現在の記載では 12/17」と書く。日付がまた動く可能性があるので、12/16 にもう一度確認する。
- 前回の周知を受けて Owner が既に操作している可能性がある。社内の管理画面で、現在の状態（ON / Keep disabled）を Owner に見てもらう。外からは確認できない。
- backlog の Projects 行（保留 13）にある「対象 Team 組織で 12/9 から順次既定 ON」「『12/9 に一斉 ON』と言わない」を「12/17」に書き換える。点は 13 のまま（勉強会ネタとしての条件は変わらない）。Computer use の行にある「新 Projects（12/9 既定 ON）」も同様に直す。

---

## 2b. 2.1.340 の「Accept edits で `mv` を毎回確認」と docs の食い違い → **構成に 1 行足す。点は 16 のまま**

原文の確認結果:
- changelog の 2.1.340（2026-12-08）の Changed: "Changed accept edits mode to ask before every `mv`; headless, background and scheduled runs in that mode now need an allow rule such as `Bash(mv *)`"（原文どおり）
- permission-modes.md: "`acceptEdits` mode auto-approves common filesystem Bash commands: `mkdir`, `touch`, `rm`, `rmdir`, `mv`, `cp`, and `sed`."（未更新）
- **headless.md も未更新**（trend-scout と practitioner はどちらも見落としている）: "**`acceptEdits`**: ... auto-approves common filesystem commands such as `mkdir`, `touch`, `mv`, and `cp`" とあり、例として `claude -p "Apply the lint fixes" --permission-mode acceptEdits` が載っている。→ **docs 2 ページと changelog が食い違っている。**

critic の指摘（報告に欠けている前提）:
1. **影響を受ける範囲は狭い。** permission-modes.md / headless.md によれば、v2.1.302 以降の `claude -p` は、モードを指定しなければ Manual（`default`）で始まる。影響を受けるのは「`--permission-mode acceptEdits` などで Accept edits を明示している無人実行」だけ。「無人実行は全部 `Bash(mv *)` が必要」と読める書き方はしない。
2. **cloud scheduled task は基本的に対象外**（2c を参照）。changelog の "scheduled runs" は、Desktop の scheduled tasks など、ローカルで Accept edits のまま動く実行を指すと読むのが自然（推測）。
3. **`Bash(mv *)` を allow に入れるよう勧めすぎない。** Accept edits の自動承認は "applies only to paths inside your working directory or `additionalDirectories`" と範囲が限られている。一方、`Bash(mv *)` の allow ルールに同じ範囲の制限がかかるかは docs で確認できていない。作業ディレクトリの外への `mv` まで通る可能性がある（未確認）。スライドでは「必要なら、範囲を絞った allow を書く」までにして、リハーサルで挙動を確かめる。

TOP3「許可確認との付き合い方」の構成への反映:
- **構成 1（4 分）に 1 行だけ足す**: 「2.1.340 から、Accept edits でも `mv` は毎回確認される（changelog による。permission-modes.md と headless.md はまだ自動承認と書いている）。Accept edits を明示して無人で回しているなら、allow ルールが要る」。これは「docs と挙動がずれることがある → 版を固定してリハーサルする」という教訓の実例にもなる。
- **デモは増やさない。** 7 分のデモ 2 本（`/permissions` の誤ルール、`PreSkillShellCommand`）は変えない。`mv` のデモを足すと時間が足りなくなる。
- **デモの版を決める。** 2.1.340 以上でリハーサルするなら、Accept edits のデモで `mv` の確認が出ても慌てないよう、シナリオから `mv` を外すか、出ることを前提にする。スクリーンショットとデモの版を揃える方針（12/7〜）を続ける。
- スライドに Accept edits の自動承認一覧を載せるなら、`mv` に「2.1.340〜確認あり」と注記する。docs の一覧をそのまま貼らない。
- auto mode の Playwright ブロックと "Fixed auto mode refusing many actions that one of your hooks had changed" は、想定問答だけにする。12/8 の auto mode 却下は維持する。

点数: **16 のまま（5 / 3 / 4 / 4）。**
- 実務 3 → 4 にしない理由: `mv` の変更で影響を受けるのは、Accept edits を明示して無人で回している人だけ。参加者の半数以上には効かない。
- 15 分 4 は維持: 1 行の追加で済み、要点の数は変わらない。
- 下げない理由: docs の食い違いは 1 行の注記で処理でき、デモの成否には直接効かない。

---

## 2c. 保留・次点候補への 2.1.340 の影響 → **どれも点は変えない**

| 候補 | 現在 | 判定 | 理由 |
|---|---|---|---|
| cloud scheduled task の One-time / Custom | 保留 13 | **13 のまま** | routines.md の原文: "When a run starts a new session on Anthropic's cloud, that session begins in auto mode unless auto mode is unavailable." "You don't choose a permission mode when you create the task"。**したがって、`mv` の変更は cloud scheduled task には基本的に効かない。trend-scout の「acceptEdits で動かす定期タスクは `Bash(mv *)` の allow が必要」は、cloud については誤解を招く。** backlog に書くなら「auto mode が使えない組織で、Accept edits になった場合だけ関係する可能性（推測）」まで。draft PR 起点の不具合と One-time が一覧に出ない不具合の修正は、デモの失敗要因が減るだけで、新しい中身ではない。routines.md は今も「Custom は作成後に編集ダイアログで選ぶ」のまま（前回の食い違いが継続）。Owner トグルなどの保留条件も変わらない |
| Remote Control | 保留 12 | **12 のまま** | 修正 4 件と変更 1 件。"Changed Remote Control to stop when the computer signs in to a different account" は、個人と Team を切り替える人には新しい制約になる。デモでは同じアカウントのまま操作する。起動直後に何も打たない（2.1.339 でリハーサルする場合）。出し直し条件は変わらない |
| plugin 配布（`.claude/skills` / project scope） | 保留 11 | **11 のまま（むしろ不利）** | "Fixed some plugins being turned off by an update (regression in 2.1.339)" は、2.1.339 に plugin が無効になる回帰があったということ。第三者 marketplace の掲載内容の変更は、新しい版か再インストールまで届かない。frontmatter が 64 KB を超えると読み込まれない。`insteadOf` が適用できないとダウンロードが失敗する。どれも「リポジトリで配れば楽」という主張の逆風で、落とし穴が増えただけ。2.1.339 でリハーサルした結果は使わない |
| VS Code 拡張 Fix / Resolve | 次点 16 | **16 のまま・次点のまま** | 機能は変わっていない。"[VSCode] Fixed typed text being lost and clicks being ignored in the chat panel, and keyboard shortcuts acting on the open file after you answer a prompt" は、デモ中の誤操作の要因を減らすので、デモは 2.1.340 以上を推奨（Resolve は 2.1.339 以上が必須のまま）。new look のスタート画面の改善はスライド 1 枚まで |
| （参考）Computer use | 保留 13 | 13 のまま | 2.1.340 の "Changed computer use on macOS 15 or later to work in the background" は Claude Code 側の話。claude.ai の Team 向け beta とは別物の可能性があるので、混同しない方針を続ける |

---

## 3. TOP3（18 / 17 / 16）は据え置いてよいか → **据え置きでよい**

- **TOP1 `/code-review` + `/loop`（18）**: 2.1.340 に `/code-review` と `/loop` を名指しした項目はない。"Fixed Claude Code hanging when git doesn't respond, such as when you quit, resume a session or use a worktree" はリハーサルのメモだけにする（2.1.332 固定の方針は変えない）。
- **TOP2 Flutter 3.50（17）**: 3.50.3 は出ていないという両エージェントの報告に矛盾はない。Dart 3.14.3 は `dart migrate` の 1 件だけで無関係。この部分（releases_linux.json と Dart の CHANGELOG）は critic が再取得しておらず、trend-scout の報告に基づく。ja で直るかが社内で未確認という条件は継続。
- **TOP3 許可確認（16）**: 2b のとおり、1 行を足して 16 のまま。VS Code 拡張も 16 で並ぶが、今回も機能は変わっていない（修正だけ）ので、入れ替える理由はない。TOP3 は docs の食い違いが 1 つ増えたが、構成 1 の 1 行で吸収できる。
- 新規候補は Claude Tag（却下）の 1 件だけ。**「今回は目立った新ネタなし」と書くのが妥当。**

---

## 周知について（勉強会ネタではない）

- 最優先: **Projects の既定 ON 日を「12/17 から順次」に差し替える**（2a）。前回の「今日中」を取り消す。
- 2.1.340 の "Changed Claude Code to usually stop when a Team or Enterprise login expires, instead of continuing on a saved Console sign-in" は、Team と個人の Console を併用している人向け。周知するなら 1 行で足りる。
- Windows のバックスラッシュの扱いの変更は、Windows で skill を配っている人だけに関係する。

---

## 取得できなかった URL / 根拠に使わなかったもの

- 取得に失敗した URL: なし（今回 critic が試した URL はすべて取得できた）
- 試していない URL: https://support.claude.com/ja/articles/18672918 （trend-scout によるとリダイレクトループ）
- 一部だけ確認したもの: https://code.claude.com/docs/en/changelog （先頭 10 万字。2.1.340 の節は全文を確認。2.1.338 はこの範囲になく、2.1.339 の次が 2.1.337）
- 根拠に使わなかったもの: Web 検索の要約に出た blog の旧文 "projects start turning on by default December 9 …"。現在の blog 本文にはこの文がない
- critic が再検証していないもの: Flutter の releases_linux.json、Dart 3.14.3 の CHANGELOG、CocoaPods/Specs、gh / Backlog MCP / GitHub MCP / runner-images の「変化なし」（どれも trend-scout と practitioner の報告に基づく）
