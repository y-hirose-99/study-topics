# critic レビュー 2026-12-16（JST）

- 対象: notes/trend-scout.md、notes/practitioner.md（新規 Voice call / SSH GA / MCP events、既出 TOP3・次点への 2.1.348 の影響、事実主張）
- 照合した一次情報（今回取得して原文を確認）:
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.348 （"Released 15 Dec 20:07"、年表示なし。全文）
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.347 （`/code-review`・effort・memory・beta header の行のみ）
  - https://claude.com/changelog （12/14〜12/15 の一覧。12/16 付けはなし）
  - https://claude.com/changelog/voice-conversations-in-claude-code
  - https://claude.com/changelog/ssh-sessions-in-claude-desktop-are-generally-available
  - https://claude.com/changelog/mcp-event-subscriptions-in-claude-code
  - https://claude.com/changelog/claude-design-built-into-claude
  - https://code.claude.com/docs/en/desktop.md （先頭 100,000 文字）
  - https://code.claude.com/docs/en/desktop-ssh.md （全文）
  - https://code.claude.com/docs/en/desktop-ssh-admin.md （全文）
  - https://claude.com/docs/cowork/claude-desktop-changelog.md （0〜約 330,000 文字。v19.28495.1 から v1.25927.0（2026-08-04）付近まで）
  - https://code.claude.com/docs/en/mcp.md （先頭 100,000 文字。MCP events 節）
  - https://code.claude.com/docs/en/code-review-local.md （全文）
  - https://code.claude.com/docs/en/memory.md （auto memory 節まで）
  - https://support.claude.com/en/articles/17631495-get-started-with-claude-duet
  - reports/2026-12-11.md（ローカル）
- 結論の要約:
  - **Voice call は保留（5/2/4/2 = 13）。SSH GA は却下（3/2/3/3 = 11）。MCP events は見送りで妥当。**
  - **TOP1 は 17 のまま（15 分は今は戻せない）。案 A は「2.1.348 以上」に改め、案 B はもう勧めない。** TOP2 17、TOP3 16、次点 VS Code 16 は据え置き。TOP3 の顔ぶれは変えない。
  - **前回（12/15）の記述にも誤りが 1 つある**: 「2.1.347 で Opus 5.5 / Fable の max 未満は Nit / Pre-existing が既定で隠れる」は、2.1.347 の changelog に該当行がない。ターミナルでの非表示が changelog に出るのは 2.1.348 が初めて。

---

## 1. 新規候補

### 1-1. Claude Code の Voice call（Desktop の Code タブ・claude.ai/code、public beta、12/15）: **保留（5/2/4/2 = 13）**

#### 原文照合
| 主張 | 照合結果 |
|---|---|
| 12/15、"Beta on Pro, Max, Ultra, and Team plans"、Web とデスクトップ | **一致**。changelog は "in beta on Pro, Max, Ultra, and Team plans"。docs desktop.md は "Voice calls are in public beta on Pro, Max, Ultra, and Team plans." |
| CLI と VS Code では使えない | **一次情報に明記はない**。changelog・docs とも Web とデスクトップしか書いていない。「使えない」ではなく「CLI / VS Code の記載なし」と書く |
| 許可確認・プラン承認・選択式の質問は画面で答える | **一致**（"Answer permission prompts, plan approvals, and multiple-choice questions on screen."） |
| ローカルと cloud の両方で使える | **一致**。ただし docs は "If you see the same button in a cloud session at claude.ai/code, it starts a call there too"。**ボタンは "if you see it in the prompt box" という書き方で、全員に出る保証はない**（順次展開か条件付きかは不明、推測） |
| 対応言語の記載なし | **一致**（changelog・docs とも記載なし） |
| Owner トグルの記載なし、Enterprise は列挙なし、最低版の記載なし | **一致** |
| practitioner「cloud で使うなら Cloud sessions のトグルが要る」 | **推測扱いにする**。Voice 固有の記述はない。cloud session 自体に Admin console の Cloud sessions トグルがある（desktop.md）ことからの推論。Desktop 側も Admin console の "Desktop" トグルが前提 |
| Desktop changelog（v19.28495.1）に Voice の言及なし | **一致**（Mac のディクテーション終了時のクラッシュ修正があるだけ） |

#### 厳しめの評価
1. **デモが成立するか分からない要素が 3 つ重なる。** 日本語で会話できるか（一次情報なし）、社内の Team アカウントでボタンが出るか（"if you see it"）、会場のマイクとスピーカー。どれか 1 つ外れるとデモが「声が通じない画面」になる。デモ 3 は甘い。**2**。
2. **実務は 2 が上限。** 対象は Desktop の Code タブと claude.ai/code だけ。社内の主な利用面は CLI / VS Code と推測される。執務室で声を出す場面も限られる。許可確認は画面で答えるので「手が空く」わけでもない。
3. **15 分は 4 でよい。** 要点は「どこで使えるか」「声で頼めること・画面で答えること」「制約」の 3 つで収まる。
4. **重複**: 過去テーマ・backlog と重ならない。Remote Control（保留 12）とは別物。束ねても「どちらも Desktop 前提」で実務は上がらないので、束ねる案は勧めない。

#### 4 軸（critic）
| 軸 | trend-scout | practitioner（参考） | critic | 理由 |
|---|---|---|---|---|
| 新しさ | 5 | 5 | **5** | 12/15。一次情報あり |
| 実務への効き | 2 | 2 | **2** | Desktop Code タブ / Web 限定。CLI / VS Code の記載なし |
| 15 分で話せるか | 4 | 3 | **4** | 要点 3 つ |
| デモ映え | 3 | 3 | **2** | 日本語未確認、ボタンが出る保証なし、会場の音響 |
| 合計 | 14 | 13 | **13** | |

- **出し直し条件**: (1) 社内の Team アカウントの Desktop Code タブでボタンが出ることを確認、(2) 日本語で依頼が通ることを実機で確認、(3) 会場で音声を流せる。3 つとも満たせばデモ 4 で 15（推測）。それでも TOP3 には届かない。

### 1-2. Claude Desktop の SSH セッション GA（12/15）: **却下（3/2/3/3 = 11）**

#### 原文照合
| 主張 | 照合結果 |
|---|---|
| 12/15 GA、対象 Pro / Max / Ultra / Team / Enterprise、リモート OS は Linux / macOS / Windows | **一致**（claude.com/changelog） |
| Desktop v19.28495.1 に "Changed SSH sessions in Code from beta to generally available" | **一致。ただし 3P 節の行**。続きは "Defaults are unchanged: for installs that you manage, they stay off until you list hosts in `sshHostAllowlist`. Removing a host from the list now also ends the work running there, within minutes." → **trend-scout の「既定値は変更なし」は 3P（Bedrock / gateway などの管理されたインストール）向けの文で、Claude アカウントで使う社内の Team には当てはまらない**。「Team でも既定値は変わらない」とは書けない |
| **trend-scout「機能自体は 11 月時点の Desktop changelog に既に登場（beta）」** | **誤り（過小評価）**。Desktop changelog では、**遅くとも v1.34493.0（2026-08-20）に SSH セッションの修正が並んでいる**（"Fixed archiving an SSH session discarding uncommitted or unmerged work…"、"Fixed SSH connections on slow or unstable networks failing on the first attempt…"）。v1.37937.0（08-25）には "Improved SSH session reliability…"。3P 向けの `sshHostAllowlist` (beta) は 08-20〜08-27 の間の版で追加（版番号は取得範囲の境目で特定できず）。**初出（beta 開始日）は、取得できた範囲（〜2026-08-04 付近）では特定できなかった**。少なくとも GA の 4 か月前から存在する |
| practitioner「docs に Desktop v1.x 台の SSH 関連設定の記載」 | **一致**。desktop-ssh-admin.md に `disableDesktopLocalSessions` が "requires Claude Desktop v1.37937.0 or later"（v1.37937.0 = 2026-08-25）。SSH links は v2.110.0（2026-09-15）以上 |
| リモート要件（x86_64 / arm64、ホームに約 1 GB、`noexec` 不可、SFTP） | **一致** |
| user scope の plugin と claude.ai の plugin / skill はコピーされ、マスクされない | **一致**（"Desktop doesn't redact the plugins and skills that it copies, so a secret in a copied file, such as a plugin's `.mcp.json`, is copied too."）。さらに **`claude_desktop_config.json` の MCP 引数と `MCP_` で始まる環境変数もそのまま送られる**（両者とも落としている） |
| `~/.claude/skills`、hooks、settings、`~/.claude.json` の MCP、Git 認証情報はコピーされない | **一致** |
| agent forwarding は常に OFF | **一致**（agent / port / X11 forwarding を OFF。`ProxyCommand` 経由などで残る例外あり） |
| 6 時間ルール、`KillUserProcesses=yes` で停止、止めたくないなら cloud session | **一致** |
| 30 日サインインが Team に付くか | **未確認のまま正しい**（"Not every plan and organization gets this sign-in"、admin docs も "you can't list which members have it"） |
| 信頼できるマシンだけ（Auto / Bypass では手元のツールの一部も使われ得る） | **一致** |
| trend-scout「Team の Owner トグルの記載はない」 | **半分誤り**。SSH 専用のトグルはないが、desktop.md の Admin console controls に **"Desktop"**（組織で Desktop の Claude Code を使えるか）がある。practitioner の記述が正しい |
| trend-scout「SSH ホストは Desktop と同じ Claude Code 版（2.1.347）が要る」 | **言い過ぎ**。changelog の文は "If you install these on SSH hosts yourself, or serve them from your own mirror…" で、自前で入れる管理者向け。既定では Desktop が `~/.claude/remote/` に入れる。自前ランチャーなら "up to ten releases older … but not older than 2.1.341" |
| 2.1.347 の TLS breaking の影響を受け得る（推測） | **一次情報で裏付けあり**。v19.28495.1 の General 節に同じ breaking（"If your proxy or gateway depends on one, every message fails, though Test connection passes."）。推測ではなく事実として書ける |

#### 却下の理由（具体的に）
1. **新しさの中身が「GA のラベル」だけ。** 機能は遅くとも 2026-08-20 から Desktop にあり、GA で利用者側に増えた機能は changelog 上見当たらない（GA 行は 3P 節、既定値は変えないと明記）。CLAUDE.md の基準では「直近 1 か月以内のリリース」に形式上は当たるが、話す中身は 4 か月前からのもの。**新しさ 3**（trend-scout の 4 は「11 月から」という誤った前提に基づく）。
2. **参加者の多くに関係しない。** モバイル（Flutter）中心で、iOS シミュレーターや実機は手元に要る。リモート開発機を使うのはインフラと一部の Web だけと推測。さらに Desktop の Code タブの社内利用率が不明。**実務 2**。
3. **15 分の大半が注意事項になる。** コピーされるもの / されないもの、secret がマスクされずにコピーされる、MCP の引数と `MCP_` 環境変数も送られる、サインインの残り時間、`KillUserProcesses`、「信頼できるマシンだけ」。practitioner の構成案は要点 3 つに収めているが、セキュリティ面の説明を削ると誤った使い方を勧めることになる。**15 分 3**。
4. **デモは社内確認なしにできない。** 練習用 VM が要る。社用 VM に繋ぐなら、ユーザー scope の plugin の secret がそのまま VM に置かれる点を社内で了承してもらう必要がある。**デモ 3**。
5. 合計 11。保留中の Remote Control（12）より低く、保留枠に置く価値がない。
- **出し直し条件**: 社内に共用の開発機 / 検証 VM の運用があり、インフラ担当が「Desktop から使いたい」と言った場合に、インフラ向けの短い共有（勉強会枠ではなく）として扱う。
- **重複**: 過去テーマとは重ならない。Remote Control（保留）とは「離席中も動かす」で重なるが、束ねても点は上がらない。

### 1-3. MCP events（beta、12/15）: **見送りで妥当**
- changelog: "opt-in beta on Pro, Max, and Ultra plans"、"start Claude Code v2.1.345 or later in a local terminal"、`CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS=1`。docs mcp.md: "**Account**: a claude.ai sign-in on a Pro, Max, or Ultra plan"。**Team の記載はどちらにもない**。両者の主張と一致。
- 両者が落としている条件: Code Mode OFF の対話ターミナル、**LLM gateway なし**、feature-flag fetching ON、auto mode 対応モデル、protocol revision 2026-07-28（MCP TypeScript SDK 2.0）のサーバー、claude.ai connectors は未対応。Team が対象になっても、イベントを出す MCP サーバーがなければデモできない。
- 参考 5/1/2/1 = 9。backlog に入れる必要もない（見送り欄の 1 行で足りる）。

---

## 2. 既出の TOP3 と次点への 2.1.348 の影響

### TOP1 `/code-review` + `/loop` — **17 据え置き（15 分は今は戻せない）。案 A を「2.1.348 以上」に改め、案 B は勧めない**

#### 原文照合
- 2.1.348: "Changed `/code-review` in the terminal and cloud, on Opus 5.5 and Fable below max effort, to look for missed bugs and hide minor findings; `--include-nits` or `--include-pre-existing` shows them" → **両者の引用どおり**。
- **前回（12/15）の記述の訂正**: 2.1.347 のリリースノートには `/code-review` の行が 3 つ（`/eval-builder` 追加、Graphite / git-town、Important 廃止）しかなく、**nits / pre-existing の非表示の行はない**。docs（code-review-local.md）は "This default applies in the terminal, and from Claude Code v2.1.347 with `claude -p` and the Agent SDK" で、ターミナルの開始版は書いていない。→ **ターミナルでの非表示が changelog に出るのは 2.1.348 が初めて**。12/15 の report・backlog の「2.1.347 で … max 未満は Nit / Pre-existing が既定で隠れる」は「`claude -p` / SDK は docs 上 2.1.347〜。ターミナルは版の記載なし、changelog では 2.1.348」に直す。practitioner の「docs では 2.1.347 以前からターミナルの既定」も根拠がない推測。
- docs の重要度の表は今も Important / Pre-existing / Nit のまま。「look for missed bugs」は docs に説明がない（何をどう探すのか一次情報で読めない）。
- 2.1.348 の gh サインアウト修正: "Fixed Claude Code signing you out of the GitHub CLI (`gh` 2.103+) by stopping a `gh` call while it renewed your token; with `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB` on Linux, also update to `gh` 2.104+" → 一致。`--comment` と `/loop` の CI 見張りは `gh` を使うので、デモに直結。

#### 案 A / 案 B への効き方（厳しめに）
1. **案 B（2.1.332 固定）はさらに悪くなった。** 2.1.332 と最新版の差は、ラベル表示（2.1.347）に加えて「見逃したバグを探す」挙動と、ターミナルでの nit / pre-existing 非表示（2.1.348）まで広がった。スライドの「1 行」では足りず、参加者が手元で見る結果とデモがさらに食い違う。gh のサインアウト不具合も 2.1.332 には残る。**案 B は「実務ですぐ試せる」の価値を損なうので、もう勧めない**（点は 17 のままだが、選ぶ理由がない）。
2. **案 A は 2.1.348 以上でのリハーサルが必須になった。** 2.1.347 でリハーサルしても、2.1.348 で出力が変わる。2.1.347 の時点でリハーサル済みだとしてもやり直し。
3. **15 分を 4 に戻すのはまだ早い。** 理由:
   - `/code-review` の出力が 2 日続けて変わった（2.1.347、2.1.348）。発表日までにまた変わる可能性がある（推測）。
   - 「見逃したバグを探す」が追加されたことで、**1 回のレビューの所要時間が延びる可能性がある**（推測）。デモ枠は 7 分なので、リハーサルで実測しないと構成 2 が収まるか分からない。
   - docs に説明がない挙動を、発表で説明しない構成にする必要がある（「ラベルなし = 重要、細かい指摘は既定で隠れ、`--include-nits --include-pre-existing` で出る」の 1 枚で止める。「見逃しを探す」は口頭 1 行まで）。
   - **戻す条件**: 2.1.348 以上の 1 つの版に固定してリハーサルし、(a) 仕込んだバグが出る、(b) レビューが 7 分のデモ枠に収まる、(c) 構成 1 をその版の表示どおりに書き直した、の 3 つを満たしたら 15 分 4 → **18**。
4. 新しさの期限（12/19 以降 16）は変えない。2.1.348 の変更を「中核」に入れて期限を延ばすのは勧めない（中核は 11/19 の `/code-review` + `--fix`）。

### TOP2 Flutter 3.50 移行 — **17 据え置き**
- 2.1.348 は無関係。Flutter の変化は両者とも「なし」（今回 critic は Flutter の一次情報を再取得していない）。

### TOP3 許可確認との付き合い方 — **16 据え置き（想定問答のみ）**
- 原文と一致: `claude -p` / `dontAsk` で `xargs` 経由が許可されていない場合にプログラムを直接実行する（2.1.347 breaking の緩和）、auto mode ブロック後にパイプや `&&` も「セッション中は許可」、`claude -p` と piped 実行で `!` シェル行が piped 引数（1 単語を超える）を使うと事前実行しない、`/permissions` と `/config` が書き込み失敗でも「変更した」と表示する不具合の修正、Windows の Git Bash 直打ちのホーム `rm` 拒否、auto mode + hook の `package.json` 回帰（2.1.346）修正。
- **デモ手順への効き**: `/permissions` の誤ルールのデモは 2.1.348 以上でリハーサル（practitioner の推奨に同意）。`!` シェル行の変更は `claude -p` / パイプ実行だけなので、対話モードの `PreSkillShellCommand` デモには影響しないと読める。`PreSkillShellCommand` への言及はない。
- スライド追記は凍結のまま。12/25 以降 15 の期限も不変。

### 次点 VS Code（ターミナル読み取り + Fix / Resolve）— **16 据え置き**
- 原文と一致: #116867（数字入力・チャットクリック後の Enter・Find の Enter で許可確認に答えてしまう）修正、new look でメッセージが右の吹き出しに・選択コード / **ターミナル出力** / ブラウザタブがチップに、auto / bypass で Bash の変更も Review Session Changes（Git のみ）、Save で閉じた diff の変更消失修正、サインアウトで Remote Control も OFF。
- デモは 2.1.348 以上、スクショは撮り直し（両者に同意）。実務 3 の論点（chat panel の社内利用率）は動かないので点は不変。

### TOP3 の入れ替え: **なし**（17 / 17 / 16、次点 16）。12/19 に TOP1 が 16 に落ちる前に案 A のリハーサルを決める必要がある点は前回から変わらない。

---

## 3. 両メモの事実主張の照合

| 主張 | 照合結果 | 扱い |
|---|---|---|
| trend-scout「Duet の記事の network egress / trusted devices の記述は backlog に記録がない（以前からあったか今回追加かは不明）」 | **誤り**。reports/2026-12-11.md の周知 1 に「network egress を OFF にしている組織と、trusted devices を ON にしている組織は、自動では ON にならない」と既に書いてある。backlog.md の Duet 却下行には書かれていないので「backlog.md にない」は文字どおりには正しいが、**12/11 時点で記事にあった記述で、新情報ではない**。support 記事の原文（"Some organizations, such as those that turned off network egress or turned on trusted devices, aren't turned on automatically."、"Updated this week"）は一致 | Owner 周知への追記は不要（12/11 で周知済み）。調査役は backlog だけでなく直近の reports も確認すること |
| claude.ai/design は 12/14 に閉鎖済み（過去形） | **一致**。changelog 12/14 "Claude Design is now built into Claude" に "we closed claude.ai/design on December 14, 2026"、"going there now opens Claude"。一覧の要約文では "so we closed the separate site at claude.ai/design on December 14, 2026"。12/14 付けのエントリが同日の出来事を過去形で書いている点は注意（Anthropic 自身の記載であり、外部から閉鎖を観測したわけではない） | 「公式 changelog に 12/14 閉鎖と記載」と書けば十分。前回の未確認事項は解消扱いでよい |
| practitioner の引用 "The standalone claude.ai/design site closed on this date" | **critic が取得した原文と文言が一致しない**（要旨は一致）。WebFetch の要約を引用符で囲んだ可能性（推測） | スライドや report で引用符付きで使わない。上の原文を使う |
| 2.1.347 の 403 回帰（2.1.348 で修正） | **一致**。"Fixed every message failing on newer models behind a gateway or cloud proxy that refuses a new beta header with a 403 naming it (regression in 2.1.347)"。原因の beta header 追加は 2.1.347 の "Changed Bedrock, Google Cloud and Claude apps gateway requests to carry one more beta header. If a proxy refuses it, let it through, or drop them all with `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1`" | 周知には「2.1.348 へ上げる。上げられない場合は `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1`（2.1.347 の記載）」を併記できる。2.1.347 の文は Bedrock / Google Cloud / gateway を名指ししている点に注意。社内の claude.ai サインイン利用者に当たるかは不明（推測） |
| `MEMORY.md` は「厳密に従う指示」として扱われなくなった（2.1.348） | **一致**。"Changed auto memory so that `MEMORY.md` is no longer presented to Claude as instructions it must follow exactly; put strict rules in `CLAUDE.md`"。docs memory.md は MEMORY.md を「インデックス、セッション開始時に先頭 200 行 / 25KB を読み込む」と説明していて、指示扱いかどうかは書いていない | 周知 1 行で妥当 |
| auto memory からパスワード等を消していた不具合の修正 | **一致**（"in conversations started on 2.1.341 through 2.1.346"） | practitioner の「auto memory に secret を置かない周知の機会」は妥当。修正後は、頼めばパスワードを auto memory に残す挙動に戻る点まで書くとよい |
| trend-scout「`/loop` を含むスケジュールタスク等が usage 上限で…」 | **言い過ぎ**。原文は "a background command, scheduled task, teammate or other notice"。`/loop` が含まれるかは書いていない（practitioner の「不明」が正しい） | メモから「`/loop` を含む」を外す |
| practitioner「Nit / Pre-existing を隠すのは docs では 2.1.347 以前からターミナルの既定」 | **根拠なし**（上の 2 の TOP1 を参照） | 訂正 |
| trend-scout SSH「機能自体は 11 月時点から」「既定値は変更なし」「Owner トグルの記載なし」「同じ Claude Code 版が要る」 | 上の 1-2 のとおり、4 つとも不正確 | 訂正 |
| Desktop v19.28495.1 が Claude Code 2.1.347 を同梱、Happy Eyeballs、IP allowlist に IPv4 / IPv6 両方 | **一致**（"Bundled Claude Code version: 2.1.347."、"they now try IPv6 and IPv4 addresses in turn (Happy Eyeballs, RFC 8305), usually IPv6 first. If you use an IP allowlist, add your IPv4 and IPv6 ranges."） | 周知で妥当 |
| Voice の Desktop changelog に言及なし | **一致** | - |

---

## 4. 修正リスト（リード向け）
| 箇所 | 修正 |
|---|---|
| reports/2026-12-15.md・backlog TOP1「2.1.347 で Opus 5.5 / Fable の max 未満は Nit / Pre-existing が既定で隠れる」 | 「`claude -p` / Agent SDK は docs 上 2.1.347〜。ターミナルは docs に版の記載なし、changelog では 2.1.348 で『見逃しを探す + 細かい指摘を隠す』（cloud も）」 |
| TOP1 案 A | 「2.1.347 以上」→「2.1.348 以上の 1 つの版に固定して再リハーサル。レビューの所要時間を実測」。案 B は勧めない |
| trend-scout SSH の新しさ | 「11 月から」→「Desktop changelog では遅くとも 2026-08-20 から存在。beta 開始日は一次情報で特定できず」 |
| trend-scout SSH「既定値は変更なし」 | 3P（管理されたインストール）向けの文。Team には当てはめない |
| trend-scout Duet の network egress | 12/11 レポートで既出。「新しい記述」扱いをやめる |
| trend-scout「`/loop` を含む」usage 上限メッセージ | 削除（原文に `/loop` の記載なし） |
| practitioner の claude.ai/design 引用 | 原文 "we closed claude.ai/design on December 14, 2026" に置き換え |
| 403 回帰の周知 | 2.1.347 の回避策 `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` を併記可（2.1.347 の文は Bedrock / Google Cloud / gateway 向け） |

---

## 取得できなかった URL / 一部のみ
- 取得に失敗した URL: なし
- 一部だけ確認:
  - https://code.claude.com/docs/en/desktop.md （先頭 100,000 / 146,809 文字）
  - https://code.claude.com/docs/en/mcp.md （先頭 100,000 / 194,420 文字。MCP events 節は含む）
  - https://claude.com/docs/cowork/claude-desktop-changelog.md （約 330,000 / 399,732 文字。v1.25927.0（2026-08-04）付近まで。それより古い版は未読 → SSH の初出は特定できず）
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.347 （該当キーワードの行のみ）
  - https://code.claude.com/docs/en/memory.md （auto memory と `/memory` の節まで）
- 試していない: https://code.claude.com/docs/en/desktop-ssh-troubleshooting.md 、Google 系・github.blog・dart.dev（前回まで ENOTFOUND）、Flutter / gh / Backlog MCP / GitHub MCP（両者とも変化なしと報告、今回は照合せず）
- 未確認: Voice の日本語対応と社内 Team でボタンが出るか、SSH の beta 開始日、30 日サインインが社内 Team に付くか、2.1.348 の「見逃しを探す」でレビュー時間がどれだけ延びるか、ターミナルの nit / pre-existing 非表示が 2.1.347 から既にあったか
- 今回もツール呼び出しごとに PostToolUse hook のエラー（`/root/.claude/hooks/wf-collector.py` がない、`base64: invalid input`）が出た。照合には影響なし
