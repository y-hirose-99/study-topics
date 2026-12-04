# critic レビュー 2026-12-04（JST）

- 読んだもの: CLAUDE.md / backlog.md / reports/2026-12-03.md / notes/trend-scout.md / notes/practitioner.md
- 今回 critic が自分で取得した一次情報: code.claude.com の changelog（先頭 10 万字、2.1.335 / 2.1.336）、code-review-local.md、checkpointing.md、permissions.md、hooks.md（先頭 10 万字）、claude.com/changelog、claude.com/docs/connectors/custom/add-unlisted.md、runner-images #15456、CocoaPods/Specs commits
- 結論の要約
  - 新規候補 `claude mcp add --web` は **却下**（参考 10 点）。Team プランでは custom connector を追加できるのは Owner だけ、と公式 docs にある。一般メンバーはデモできない
  - **TOP3 は 18 / 17 / 16 のまま据え置き。入れ替えは不要**
  - 更新内容の誤りや言い過ぎ: **(a) VS Code の日本語 IME「2 件修正」は言い過ぎ**（1 件は「最大 20 秒待てば戻る」という変更で、直ったわけではない。new look 向けの修正は 2.1.336 にもう 1 件ある）。**(b) TOP1 の「ターミナルでは `/rewind` で戻らない」は、バックグラウンドで動いたときに限る**（フォアグラウンドなら戻る）。**(c) TOP3 の MCP deny には、docs に書かれた落とし穴が 2 つある**（括弧付きのルールは読み飛ばされる / ツール名の打ち間違いに警告が出ない）

---

## 1. 新規候補の判定

### N1. `claude mcp add --web` — **却下**

| チェック | 結果 |
|---|---|
| 既出 | 過去テーマとは重ならない。ただし保留中の Backlog MCP（16）、Skills over MCP（14）、Projects（13）と話題が近い |
| 根拠 | changelog 2.1.335（12/3）に 1 行だけある: "Added `claude mcp add --web` to add a remote MCP server as a claude.ai connector from your terminal, on paid plans"。critic も原文を確認した。docs（mcp.md / cli-reference.md）での説明は、担当 2 人とも見つけられていない。critic の Web 検索でも `--web` の docs は出てこなかった |
| 時間 | 前提（MCP の置き場所 3 種、claude.ai のコネクタ、Team の権限）の説明に 4〜5 分かかる。肝心のデモが Owner 次第になる |
| 対象 | 狭い。**決め手になったのは、claude.com の公式 docs（add-unlisted.md）の次の記述**: "On Team and Enterprise plans, an Owner adds the connector for the organization" / "If you're a member without one of those roles, you can't add a custom connector yourself, so ask an Owner to add it." 社内は Team プランなので、Owner 以外の発表者は、Web UI ではまずデモできない。`--web` がこの制限を迂回できるとは考えにくい（推測）。さらに、コネクタは Anthropic のインフラから port 443 で到達できる必要がある。ローカル（stdio）で動かす Backlog MCP はそのままでは載らない |

- 参考スコア: 新しさ 5 / 実務への効き 1 / 15 分で話せるか 3 / デモ映え 1 = **10**
  - 実務を 1 にした理由: 一般メンバーには使えない機能で、社内に公開リモート MCP の需要があるかも確認できていない
  - デモを 1 にした理由: Owner でなければ実演できない。Owner が実演しても、追加したコネクタは組織全員に表示される副作用がある（docs: "makes it appear in members' lists of connectors"）
- trend-scout の 13、practitioner の 12 はどちらも甘い。実務 2・デモ 2〜3 は、Team の制限が docs に明記されている時点で成り立たない
- 再評価の条件: (1) Owner が勉強会のために組織コネクタを 1 つ追加してよいと了承する、(2) docs に `--web` の Team での挙動が載る。両方そろえば、Backlog MCP 枠の補足スライド 1 枚としてなら可。単独枠にはしない

---

## 2. 既出の更新の裏取り（優先 1・2・9 から）

### 更新 1: TOP1 `/code-review` — 概ね正しい。ただし条件を省いている

- **確認できたこと（code-review-local.md, "What the review reads and edits"）**: "a background review applies its `--fix` edits outside your session's checkpoints. After one, `/rewind` restores only the files Claude had already edited in your conversation. The review's edits to other files stay, so use git to revert them. **When the review runs in the foreground, it edits your working tree during your own turn, so `/rewind` restores its edits as usual.**"
  - checkpointing.md の「Subagent edits not restored」にも、同じことが書かれている（"a background `/code-review --fix` run"）。
- **指摘（言い過ぎ）**: practitioner の「ターミナルでは checkpoint 外」は、正確には「**バックグラウンドで動いたとき（ターミナルの既定）**は checkpoint 外」。`-p`、`CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1`、レビュー中にもう一度実行した場合はフォアグラウンドで動くので、`/rewind` で戻る。スライドに「ターミナルでは戻らない」と断定して書かない。
- **さらに注意**: `/rewind` は「会話の中で Claude が既に編集したファイル」は戻す。デモの前に、仕込んだバグを Claude に書かせていると、戻るファイルと戻らないファイルが混ざって混乱する。**デモでは `/rewind` を一切使わず、やり直しは `git stash` / `git checkout .` に統一する**ことを推奨する。VS Code で `/rewind` すると `/loop` が止まる、という既存の注意とも矛盾しない。
- この記述が docs にいつ入ったかは不明。デモで固定している 2.1.332 でも同じ挙動かは未確認（同じだろうという推測）。リハーサルで `--fix` の後に `git status` を見て確かめる。
- 2.1.336 の "[VSCode] Fixed the result of `/code-review` and other skills that run in a sub-agent disappearing after a reload" は、原文どおりで確認した。2.1.332 に固定するなら、**デモはターミナルで行う**（VS Code ならリロード禁止）。
- 2.1.335 の REVIEW.md 誤メッセージ修正も原文どおり（"Fixed `/code-review` with no target printing "REVIEW.md wasn't followed" …"）。docs は 12/4 時点でも "It doesn't read `REVIEW.md`." のまま。食い違いは続いている。
- 担当 2 人とも挙げていない関連項目:
  - 2.1.335 "Fixed `/rewind` leaving out the row of a stopped `context: fork` skill …"（`/code-review` は forked subagent で動く）
  - 2.1.336 "[VSCode] Fixed Rewind saying the code had not changed after commands or agents changed it"
  - どちらも「デモで `/rewind` を使わない」方針をさらに支える材料。スライドには載せなくてよい。
- **点: 18 据え置き。** 構成 3 パート目の「チームのルールの書き方」に「`--fix` の後は git で戻す」を 1 行足すのは可。足すなら、そのぶん何かを削る。

### 更新 2: TOP3 許可確認 — 正しい。ただし docs にある落とし穴を 2 つ見落としている

- **確認できたこと（permissions.md "Tool name wildcards"）**
  - "Deny and ask rules also accept glob patterns in the tool-name position … `"mcp__*"` matches every MCP tool across all servers"
  - "Allow rules accept tool-name globs only after a literal `mcp__<server>__` prefix … `mcp__github__get_*` matches its `get_` tools. An unanchored allow glob such as `"*"`, `"B*"`, or `"mcp__*"` is skipped and doesn't auto-approve anything."
  - practitioner の要約は正確。
- **確認できたこと（"What a Bash rule doesn't match"）**: "a deny or ask rule covers the invocation Claude usually produces and **isn't a security boundary around the program**"。表は `Bash(curl *)` / `Bash(rm *)` / `Bash(git push *)` の 3 行。強制力が必要なら sandbox、コマンド全文を検査するなら PreToolUse hook、という案内。
  - 「Bash deny は security boundary ではない」という表現は、ほぼ原文どおり。ただし原文の主語は「Bash の deny / ask ルール」で、「deny 全般」ではない。Read / Edit の deny にも別の限界の記述がある（`grep -r` やスクリプト経由で読める）。
- **見落とし 1（重要）**: 同じページの "Match by input parameter" に、"When Claude Code loads a settings file, **it skips any `mcp__` rule that has parentheses**." とある。MCP ツールに括弧付きのルール（`mcp__x__y(...)`）を settings に書いても効かない。デモの例では、括弧付きの MCP ルールを使わない。
- **見落とし 2（重要）**: "A deny or ask rule whose tool name matches no known tool produces a startup warning … **Tool names containing `_` or `*` are exempt from the check**"。つまり `mcp__backlog__delet_*` のような打ち間違いをしても、**警告が出ないまま何も止めない**。practitioner の Backlog の例（`mcp__backlog__add_*` など）を使うなら、リハーサルで「実際に拒否されること」を確かめる。`/mcp` でツール名を見るだけでは足りない。
- **構成への影響**: 構成 1 パート目の「無人実行で deny を書く理由」は、上の原文に照らすと「deny を書けば安全」と聞こえかねない。「deny は Claude がふつうに書くコマンドの形を止めるもので、境界ではない。境界が必要なら sandbox」を 1 枚入れるべき。**ただし時間は増やせないので、2.1.333 の `--allowedTools` の 1 行と入れ替える**（あの 1 行は CI 担当以外には響かない）。
- 2.1.336 "Changed auto mode to review more Bash and PowerShell commands" は原文どおり。どれだけ増えたかは書かれていない。数字や具体的なコマンドを言わない。auto mode は社内で有効なときだけ触れる方針のまま。
- 2.1.335 の `Interrupt` hook は changelog で確認した。hooks.md の event 表（33 件）には無い（critic が確認できたのは先頭 10 万字まで）。**紹介しない**という担当の判断は妥当。
- 2.1.336 の VS Code「allow all edits は削除も許す」という文言変更は原文どおり。VS Code でデモする場合だけ使える。
- **点: 16 据え置き。** 落とし穴 2 つを反映すると話は厚くなるが、15 分の枠は厳しくなる。プラスマイナスゼロ。

### 更新 9: claude.com changelog — 正しい。ただし 11/30 の 2 項目を拾っていない

- **確認できたこと**
  - 12/1「Claude Design has moved into Claude」: "The standalone site at claude.ai/design will close on December 14, so move or download your projects before then." 対象のプランやロールは書かれていない。
  - 12/2「Control mobile app access for your organization」: "Owners on Team and Enterprise plans can restrict or block access to their organization from the Claude mobile apps."
  - support.claude.com/en/articles/12138966-release-notes は claude.com/changelog への **302** だった（critic も確認）。
- **日付の食い違い**: 「Claude auto-connect is now generally available」は、critic が取得した一覧では **Dec 1** と表示された。trend-scout は本文を見て 11/30 と読んでいる。どちらとも決められない。レポートでは日付を書かないか、「11/30〜12/1」とする。
- **拾われていない項目**（11/30 付け。前回レポートにも載っていない）
  - 「**Claude Sonnet 4.5 is now retired**」: API や CI でモデル ID を固定している人がいれば周知が要る（社内に影響があるかは推測で、未確認）。本文は未取得。
  - 「**Plugins page starts rolling out to Team plans**」: Team 向けなので、Owner 確認事項に関係する可能性がある。本文は未取得。
  - 対象期間（12/3 朝以降）からは外れる。ただ前回までに漏れているので、リードの判断で周知欄に 1 行入れることを推奨する。
- モバイルアプリのアクセス制限は Claude のモバイルアプリの話で、Flutter とは無関係。Owner 確認事項に足すだけでよい。勉強会ネタにはならない。

### 更新 3: VS Code 拡張 — **言い過ぎあり**

- 2.1.335 の「Edit automatically → Accept edits」は原文で確認した（"as in Desktop and the terminal"。ターミナルでは以前から Accept edits）。
- **日本語 IME の「2 件修正」は不正確。** 2.1.335 の原文は次の 2 件。
  1. **Changed**: "[VSCode] Changed permission prompts that wait for an unfinished Japanese or Chinese word to take keys again **once the wait of up to 20 seconds is over**" → 直ったのではなく、「最大 20 秒待てば操作を受け付ける」になった。
  2. **Fixed**: "[VSCode] Fixed a garbled first Korean, Japanese or Chinese word after picking a model or mode **in the new look** … ; click the message box to type there" → new look だけの修正。
  - さらに **2.1.336** にも "[VSCode] Fixed a word typed with an input method right after closing the mode or model menu changing the mode or model, or answering a permission request, in the new look" がある。
  - → 周知の書き方を直す。「日本語入力中に permission prompt が反応しなくなる不具合が直った」ではなく、「**2.1.335 以降は最大 20 秒待てば戻る。new look を使うなら 2.1.336 以上を推奨**」とする。trend-scout の「2.1.335 以上が安全」は「2.1.336 以上」に改める。
- 点: 16 据え置き、次点のまま。

### 更新 4: cloud scheduled task — 正しい

- 2.1.335 "Added support for cloud sessions loading the plugins and mods in a repository's `.claude/skills`; a hook that reaches out of its plugin's folder with `../` fails there and can block shell commands" は原文どおり。2.1.336 の DST 修正（"Fixed new cloud scheduled tasks made with `/schedule` moving an hour when daylight saving starts or ends"）も原文どおり。
- 「plugin 同梱の hook の話で、repo の settings の hooks が cloud で読まれるようになったわけではない」という、担当 2 人の注意は妥当。Projects 枠の注意書きは変えない。
- 13 据え置き、保留のまま。

### 更新 6: runner-images #15456 — 正しい

- 12/3 起票。deprecation 開始は 2027-08-02、brownout は 2027-11 に 8 回（UTC）、廃止は 2027-11-29。critic も確認した。
- 「Runner images affected」に Ubuntu / Windows / macOS 26 / Xcode 27 まで並んでいて、本文と矛盾している点も確認した。タイトルの範囲（macOS 15）だけを書く、という判断は妥当。
- 15 据え置き。1 年近く先の話なので、補足 1 行で十分。

### 更新 7: CocoaPods/Specs — 正しい

- 12/3 付けは "[Delete] BeiZiSDK-iOS 5.6.0.2" の 1 件だけ。`[Add]` の最後は 12/2（HyperSDK など 4 件）。12/4 付けは無い。critic も確認した。
- 「read-only 化された可能性が高い」は推測のまま。1 日しか空いていないし、`[Delete]` が通っていることの意味（read-only でも削除は通るのか）も分からない。**断定しない、という扱いを維持する。**

### 更新 5・8: Backlog MCP v0.24.2 / Flutter 3.50.2・gh・GitHub MCP Server

- critic は今回これらを取得していない（未検証）。担当 2 人の報告は一致しており、TOP3 には影響しない。
- Backlog MCP について: practitioner は「書き込み抑止の deny 書式が解決した」と書いているが、上の見落とし 2（打ち間違いに警告が出ない）があるので、「**書式は確認できた。効いているかはリハーサルで拒否されることを見て確かめる**」に改める。社内許可が取れていないという前提は変わらないので、16 で保留のまま。

---

## 3. TOP3 の据え置き可否

| 順位 | 候補 | 点 | 判定 |
|---|---|---|---|
| 1 | `/code-review` + `/loop` | 18 | **据え置き可**。直す点: `--fix` の後は git で戻す（`/rewind` はデモで使わない）。「ターミナルでは戻らない」と断定しない（バックグラウンド時に限る）。デモはターミナルで、2.1.332 に固定 |
| 2 | Flutter 3.50 移行 | 17 | **据え置き可**（今回は変化なし。3.50.2 は未リリースと担当 2 人が報告。critic は再取得していない） |
| 3 | 許可確認との付き合い方 | 16 | **据え置き可、条件付き**。「Bash deny は境界ではない」の 1 枚を、`--allowedTools` の 1 行と入れ替えて入れる。MCP の例を出すなら、括弧付きルールは読み飛ばされること・打ち間違いに警告が出ないことに注意する。`Interrupt` hook は出さない |

- 入れ替えは不要。同じ 16 点の VS Code 拡張は、今回 IME の補足が増えただけで、機能自体は変わっていない。Backlog MCP は社内許可待ちのまま。`--web` は却下。

---

## 4. 周知欄への提案（勉強会ネタではない）

1. claude.ai/design の単体サイトが 12/14 に閉鎖（原文で確認済み）
2. VS Code 拡張の日本語入力: 「直った」ではなく「2.1.335 以降は最大 20 秒待てば戻る。new look なら 2.1.336 以上」
3. （拾われていない）Claude Sonnet 4.5 の retire（11/30）。API や CI でモデル ID を固定していないか確認する。本文は未取得で、社内への影響は推測

---

## 5. 取得できなかった URL / 未確認のこと

- https://code.claude.com/docs/en/changelog — 全 156 万字のうち、critic が読んだのは先頭 10 万字だけ（2.1.335 / 2.1.336 は全体が範囲内）
- https://code.claude.com/docs/en/hooks.md — 先頭 10 万字だけ。`Interrupt` が無いと確かめられたのは event 表の範囲まで
- https://code.claude.com/docs/en/mcp.md / cli-reference.md — critic は取得していない。`--web` の docs 記述の有無は未確認のまま
- claude.com/changelog の「Claude Sonnet 4.5 is now retired」「Plugins page starts rolling out to Team plans」「Claude auto-connect」の本文（一覧のタイトルと日付だけ確認した）
- `claude mcp add --web` を Team の一般メンバーが実行したときの実際の挙動（docs に記載なし。Owner 限定になるというのは推測）
- Backlog MCP v0.24.2、Flutter stable、gh、GitHub MCP Server — critic は今回は再取得していない
- workspaceupdates.googleblog.com など、前回までに ENOTFOUND だったドメインは試していない

## 参照した一次情報 URL

- https://code.claude.com/docs/en/changelog
- https://code.claude.com/docs/en/code-review-local.md
- https://code.claude.com/docs/en/checkpointing.md
- https://code.claude.com/docs/en/permissions.md
- https://code.claude.com/docs/en/hooks.md
- https://claude.com/changelog （https://support.claude.com/en/articles/12138966-release-notes からの 302 リダイレクト先）
- https://claude.com/docs/connectors/custom/add-unlisted.md
- https://github.com/actions/runner-images/issues/15456
- https://github.com/CocoaPods/Specs/commits/master
