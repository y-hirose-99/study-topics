# critic レビュー（2026-12-22 JST 実行）

- 対象: notes/trend-scout.md（新規 1 件 = A）、notes/practitioner.md（新規 2 件 = B / C）、既出候補の更新、周知事項
- 照合元: CLAUDE.md、backlog.md、reports/2026-12-21.md、下記の一次情報（原文で取得）
- **結論**:
  - **A / B は単独ではどちらも TOP3 に届かない。** 中身の大半は「各自が 1 回設定を見直せば済む話」で、15 分の勉強会より **今すぐの周知（Slack 1 投稿）** の方が効く。モデルの差はデモで見せられない。
  - **最良の組み方は「C を主役にし、A/B は冒頭 3 分の導入に縮める」**（参考 4/4/4/3 = **15**、条件付き）。「5.6 に変わった日にやること 3 つ」を均等に並べる案（A+B+C）は各パートが薄く、14 止まり。
  - **事実の誤り 3 点**（下の「訂正」）:
    1. trend-scout の「料金が一次情報同士で食い違う」は誤り。食い違いはない。
    2. 「全員の effort が黙って変わった」は言い過ぎ。
    3. 「Sonnet 5.6 は thinking 常時 ON」は、Claude Code の画面上は 5.5 から既にオフにできない。
  - 既出の更新: TOP1 は「上げるなら 3.50.4」に更新してよい。TOP2 は **2.1.352 固定のままがよい**（`--base` はデモで使っておらず docs にもない）。TOP3・VS Code は想定問答とリハーサルメモ止まり。点はどれも変わらない。

---

## 1. 新規候補

### 一次情報の照合結果（A・B・C 共通）

| 主張 | 原文 | 判定 |
|---|---|---|
| Team の既定モデルは Opus 5.6 | model-config の表: "Pro, Max, Ultra, Team, and Anthropic API \| Opus 5.6"。Enterprise は "Opus 5.5. To select Opus 5.6, your organization must allow it"。v2.1.354: "now the default Opus model on most plans and providers"。GA 記事は "paid plans" とだけ書き、Team を名指ししていない | **一致**（根拠は docs の表。両者の書き方は正しい） |
| 保存済みの 5.5 の選択は 5.6 に移る。settings のモデル ID はそのまま | v2.1.354: "Changed Opus 5.5 and Sonnet 5.5 picks saved to your account to move to 5.6 (on Enterprise, once an admin allows it); model IDs in settings stay. To go back, use `/model claude-opus-5-5`" | **一致** |
| effort / auto-compact は引き継がれない | v2.1.354: "Changed effort to start at medium on Opus 5.6 and Sonnet 5.6: a level or auto-compact window you saved for Opus 5.5 or Sonnet 5.5 doesn't carry over. Set it again with `/effort` or `/autocompact`"。docs: effort も auto-compact も `modelSettings` にモデル単位で保存される | **一致。ただし影響範囲は狭い**（下の訂正 2） |
| `Shift+Up/Down` | docs: subscription / API キーは "v2.1.311 or later in a session that fetches feature flags"（`Ctrl+X` は v2.1.323〜）、Cloud providers が "v2.1.354 or later"、gateway は不可。v2.1.354 の行も "(on clouds, newest models only)" | trend-scout の「新しいのはクラウド向けだけ」が正しい。**B がタイトルに入れているのは不適切** |
| Sonnet 5.6 thinking 常時 ON の breaking | v2.1.354: "Changed (breaking) `sonnet`: Sonnet 5.6 gives an error if `CLAUDE_CODE_EXTRA_BODY` sets thinking to `disabled` or `between_tools`; drop that setting, or pin Sonnet 5.5, which accepts `between_tools`"。claude-sonnet-5-6-thinking-always-on（12/21）は API 向けのタグで、`between_tools` は 400、Claude Code への言及なし。model-config: "You can't turn thinking off on Opus 5.5 and later, Sonnet 5.5 and later…" | **一致。ただし Claude Code の対話利用には影響なし**（訂正 3） |
| 料金表記の食い違い | v2.1.354: Opus 5.6 "$4/$20 per Mtok"、Sonnet 5.6 "$2/$10"。GA 記事: "at the same input and output token prices as the 5.5 models"。**platform.claude.com の pricing: Opus 5.5 も $4/$20、Sonnet 5.5 も $2/$10** | **食い違いはない**（訂正 1） |
| Opus 5.6 の data retention | claude-opus-5-6-data-retention（12/21）: "requires data retention by default"、API では ZDR で対象外の組織に "return an error until you turn retention on"。Team / Claude Code への言及なし。v2.1.354: "Changed the default Opus to one that requires data retention, unless your organization is confirmed for zero data retention with it; to stay on Opus 5.5, set `ANTHROPIC_DEFAULT_OPUS_MODEL`" | 一致。社内 Team は ZDR 契約でなければ影響しないと読める（**推測**） |
| fast mode | v2.1.354: "new sessions with fast mode on … stay on Opus 5.5 where Opus 5.6 can't run fast" | 一致 |
| `/doctor prompt-audit` の範囲 | memory.md: 既定の対象は "CLAUDE.md, CLAUDE.local.md, and AGENTS.md files, plus the rules, skills, commands, subagents, and output styles under `.claude/` and `~/.claude/`"、承認するまでファイルは変わらない、`/claude-api` skill を切ると使えない、v2.1.283 以上。v2.1.354: "Improved `/doctor prompt-audit` to check saved memories and find writing-style rules, such as "sacrifice grammar"…" | 一致。ただし **「保存済み memory も点検」は changelog にだけあり、docs の対象一覧は未更新** |
| `MEMORY.md` の 200 行 / 25KB | memory.md: "the first 200 lines or 25KB of `MEMORY.md`, whichever comes first, load at session start"。上限を超えた書き込みには、以前から Claude 向けのエラーが返っていた。v2.1.354 で追加されたのは "a start-up warning and a `/status` line" だけ | **上限は既存。新しいのは人間向けの警告だけ**（新しさを盛らない） |

### 訂正

1. **料金の食い違いはない**（trend-scout の誤り）。5.5 も同じ $4/$20・$2/$10 なので、リリースノートと GA 記事は矛盾しない。注意点から削除する。「スライドに載せない」は結果として変わらないが、理由が誤っている。
2. **「全員の effort が黙って変わった」は言い過ぎ**（trend-scout の「なぜ今」）。docs では Opus 5.5 / Sonnet 5.5 の既定も `medium`。effort を一度も保存していない人は medium → medium で変化がない。変わるのは「5.5 で high などを保存していた人」と「auto-compact を 1M にしていた人（400K 打診で Keep を選んだ人を含む）」だけ。後者は 5.6 では保存値がないので `auto`（約 400K で compact）になる。後者の方が気付きにくい実害なので、言うならこちらを先に言う。
3. **「Sonnet 5.6 は thinking 常時 ON」を「勝手に変わったこと」に入れない。** Claude Code の画面上は 5.5 から既にオフにできない（docs）。影響があるのは `CLAUDE_CODE_EXTRA_BODY` で thinking を `disabled` / `between_tools` にしている CI・スクリプトと、API を直接使う人だけ。
4. **B の `Shift+Up/Down` は新機能ではない**（subscription は v2.1.311〜）。タイトルから外す。
5. `/doctor prompt-audit` が memory を点検する件は docs 未掲載。スライドでは「2.1.354 の changelog による」と出典を書く。

### 既出チェック（A・B・C 共通）

- **過去テーマ「Copilot → Claude 乗り換え比較」とは実質的には被らない**（ツール比較ではない）。ただし A の構成 2「同じ小タスクを 5.5 と 5.6 で比べる」は、モデル比較という同じ系統に寄る。結果もぶれるので外すべき。
- backlog のフィードバック欄は空。「AI ツール比較系はもう飽和気味」はコメントの記入例で、実際のフィードバックではない。とはいえ、比較デモを避ける方向は変わらない。
- **C は TOP2 と TOP3 の両方に一部重なる。**
  - TOP2 構成 3「チームのルールの書き方（CLAUDE.md）」と重なる。
  - TOP3「強制したいものは hook / deny」とも重なる。
  - 同じ回に並べるなら、C の構成 3 にある「CLAUDE.md は強制ではない」は 1 行に削る。
- 過去テーマ「Claude × Flutter 実践」で CLAUDE.md の書き方に触れた可能性がある（**推測**。発表資料は未確認）。C は Flutter 以外のリポジトリでデモする（practitioner の注意どおり）。

### A. trend-scout「Claude Code が Opus 5.6 / Sonnet 5.6 に切り替わった（v2.1.354）」→ **却下（単独枠として）**（参考 5 / 3 / 3 / 2 = 13）

- **根拠チェック**: 一次情報は揃っている（上の表）。ただし訂正 1〜3 の誤り・言い過ぎを含む。
- **時間チェック**:
  - 説明すべき条件分岐が多い。プラン（Enterprise は別）、プロバイダ（Bedrock / Vertex / Foundry / gateway の行が多数）、fast mode、`CLAUDE_CODE_EXTRA_BODY`、`model: opus` の skill（直ったのは Bedrock / Vertex / Foundry と `availableModels` の制限下のみ）。
  - 社内向けに絞ると中身が 3 分で尽き、絞らないと 15 分を超える。15 分 3。
- **対象チェック**:
  - 既定モデルの切り替わりは全員に関係するが、**何もしなくていい人が大半**。
  - 手を動かす必要があるのは、effort / auto-compact を保存していた人と、`CLAUDE_CODE_EXTRA_BODY` を設定した CI の担当だけ。実務 3。
- **デモ**: 構成 2 の 5.5 / 5.6 比較は結果がぶれて、何も示せない。`/status`・`/model`・`/effort` は設定画面を見せるだけ。デモ映え 2。
- **却下理由**:
  1. 中身が「設定の見直し 1 回」で 15 分の勉強会にならない。
  2. モデル差はデモで見せられない。
  3. 料金の誤りを含む。
  4. 発表が年明けなら「変わった日にやること」は時期を逃す。
- **扱い**:
  - B・C との統合案（下の「組み方」）の導入部に吸収する。
  - 時期に効く部分は今すぐ周知に回す（下の 3. 周知事項の 1）。

### B. practitioner「既定モデルが Opus 5.6 に変わった日にやること」→ **条件付き（単独なら 14、推奨は統合案に吸収）**（参考 5 / 3 / 4 / 2 = 14）

- **根拠チェック**: practitioner の記述はほぼ正確。誤りは訂正 4（`Shift+Up/Down` を新機能扱い）だけ。「Team は Owner 操作なしで 5.6」も docs の表と v2.1.354 の Enterprise 行から正しく読めている。
- **時間チェック**: 要点 3 つ（確認・再設定・戻し方）に収まる。ただしデモ 7 分の中身は `/effort` スライダーと `/autocompact` の操作で、実質 2〜3 分。水増しになる。
- **対象チェック**: A と同じ（実務 3）。
- **デモ**: 設定画面を見せるだけ。デモ映え 2（practitioner の自己評価 3 は甘い）。
- **条件（単独で出すなら）**:
  1. タイトルから `Shift+Up/Down` を外す。
  2. 訂正 2 を反映し、「保存していた人だけ」「auto-compact の 400K 戻り」を主にする。
  3. 5〜10 分の LT に縮める。
  - それでも、周知 1 投稿で代替できる内容である点は変わらない。

### C. practitioner「モデルが変わったら指示ファイルを棚卸し: `/doctor prompt-audit` と `MEMORY.md` 上限」→ **条件付き**（参考 3 / 4 / 4 / 3 = 14）

- **根拠チェック**: memory.md と v2.1.354 で確認済み（上の表）。`/context all`、`/memory`、`autoMemoryEnabled: false`（プロジェクト単位）、`CLAUDE_CODE_DISABLE_AUTO_MEMORY=1`、「CLAUDE.md は強制ではない → hook」もすべて docs と一致する。
- **新しさ 3**:
  - `/doctor prompt-audit` 本体は v2.1.283 からある（追加日は未確認）。`MEMORY.md` の上限も既存。
  - 直近の変化は、memory の点検（docs 未掲載）と起動時警告の 2 行だけ。
  - practitioner の 4 は甘い。ただし「モデルが変わった直後」というきっかけは本物。docs 自身が "instructions written for older models" を点検対象に挙げている。
- **実務 4**: CLAUDE.md / rules / skills を書いている人全員が対象。モバイル / Web / インフラを問わない。
- **15 分 4**: 要点 3 つ（何が読まれているか / audit / 置き場所の使い分け）に収まる。
- **デモ 3**:
  - 仕込んだ矛盾を audit が指摘するデモは成立しそう（**推測**）。
  - ただし所要時間とトークン消費が不明。出力は毎回変わる。自分の auto memory を映すと個人情報が出る。
  - `MEMORY.md` の上限超えの実演は、Claude が管理する index を手で 200 行超にする必要があり、勧めない（スクショで十分）。
- **条件**:
  1. リハーサルで `/doctor prompt-audit CLAUDE.md`（対象を絞る形）の所要時間を測る。5 分を超えるなら事前に実行した結果を見せる。
  2. 練習用アカウント・練習用リポジトリ（Flutter 以外）で行う。
  3. 「memory も点検」は「2.1.354 の changelog による」と書き、docs の対象一覧と混ぜない。
  4. `/claude-api` skill を `skillOverrides` / `disableBundledSkills` で切っていないか、社内の managed 設定を確認する。
  5. TOP2・TOP3 と同じ回なら、構成 3 の「CLAUDE.md は強制ではない」は 1 行にする。

### 組み方の比較（最良案）

| 案 | 中身 | 参考点 | 判定 |
|---|---|---|---|
| A 単独 | 5.6 で何が変わったか | 5/3/3/2 = 13 | 却下 |
| A+B 統合 | 5.6 に変わったら設定を見直す | 5/3/4/2 = 14 | 条件付き。ただし周知で足りる |
| A+B+C 均等（「やること 3 つ」） | effort 再設定 / 5.5 に戻す / 指示ファイル棚卸し | 5/4/3/3 = 15 | 3 パートとも薄い。デモが 2 種類になり 7 分に収まらない。15 分 3 |
| **C 主役 + A/B は導入 3 分（推奨）** | 「モデルが変わったら指示ファイルを見直す」。冒頭 3 分で「5.6 で変わった設定は 2 つだけ（保存していた effort、auto-compact の 400K 戻り）と戻し方 1 行」、残りを `/context all` → `/doctor prompt-audit` のデモと置き場所の使い分けに | **4 / 4 / 4 / 3 = 15** | **条件付き**（C の条件 1〜5 + 訂正 1〜4 を反映） |

- 推奨案の新しさは、5.6 という直近 1 か月の話題をきっかけにしているので 4 とした（C 単独の 3 から +1）。実務は C の対象の広さで 4。
- それでも TOP3（16〜17）には届かない。TOP3（許可確認）が 12/25 に 15 へ下がった後の、次点の 15 点群に並ぶ位置。
- **時期のずれ**: 「5.6 に変わったらやること」は今週の方が価値が高い。発表が年明けになるなら、A/B 部分は先に周知で済ませる。勉強会では「済ませましたか？」の 1 枚に縮めるのが妥当。

---

## 2. 既出候補の更新（原文照合）

### TOP1 Flutter 3.50 移行（17）→ **採用可:「3.50.2 以上、上げるなら 3.50.4」への更新は妥当**（参考 5 / 4 / 4 / 4 = 17、不変）

- releases_linux.json: 3.50.4 は stable、dart_sdk_version "3.14.4"、release_date "2026-12-21T22:22:01Z"（**JST では 12/22 07:22**）。3.50.3 は "2026-12-10T23:52:27Z"、Dart 3.14.3。一致する。
- CHANGELOG の 3.50.4 節: #194406（HCPP + Impeller Vulkan で GPU メモリが毎フレーム増える）、#197031（対話式の `flutter pub` が止まる）、#198472（`dwds` / `dds` / `devtools_shared` / `sse` が `Host` / `Origin` / `Sec-Fetch-Site` を検証しない）、#198772（Dart 3.14.4）。**gen-l10n / material_ui の記載はない**（3.50.2 節の #191072 のみ）。一致する。
- #198472 は **issue ではなく PR**（"[flutter_tools] Roll `dwds`, `dds`, `devtools_shared`, and `sse`"、12/12 に master へマージ）。
  - 「403 Forbidden」「`originCheck` / `allowedOrigins`」「`--disable-service-origin-check`（where supported）」は、CHANGELOG ではなく stable への cherry-pick **#198901 の説明文**にある。同じ文で "standard local workflows and `chrome-extension://` DWDS clients keep working" とも書いている。
  - CVE・アドバイザリ・深刻度の記載はない。trend-scout の記述と一致する。
  - #198901 は `unified_analytics` 8.0.18 → 8.4.0 も含む。
- **デモへの影響**: ローカル（ループバック）でのデバッグは対象外と読めるので、デモの「直った版」を 3.50.4 にしてよい。ただし 3.50.4 で ja が直るかはリハーサルで確認する。だめなら 3.50.3 → 3.50.2 → 3.50.1 + 回避策 (1) の順で戻す。
- スライドの「3.50.4 で何が直ったか」は 1 行まで。#198472 は周知側に回す（下の 3. 周知事項の 4）。

### TOP2 `/code-review`（16）→ **固定版は 2.1.352 のままを推奨。`--base` は使わない**（参考 4 / 4 / 3 / 5 = 16、不変）

- v2.1.354 の原文: "Fixed `/code-review --base <branch>` often reviewing that branch instead of your own changes (regression in 2.1.349)"。一致する。2.1.352 はこの回帰の範囲内。
- **案 A への影響は実質ない。**
  - デモ構成（`/code-review high` → `--fix`、必要なら `--include-nits --include-pre-existing`）は `--base` を使っていない。
  - docs の code-review-local（Choose what to review）にも `--base` は**載っていない**。比較対象を変える方法として docs にあるのは `/code-review main...my-feature` のような位置引数（`ultra` だけは `/code-review ultra develop`）。
  - リハーサルメモに「比較対象を変えるときは `--base` ではなく `main...<branch>`」を 1 行足せば足りる。
- **2.1.354 に上げない方がよい理由**:
  1. 2.1.354 では既定モデルが Opus 5.6 に変わる。2.1.348 の「Opus 5.5 / Fable で max 未満は小さな指摘を隠す」が Opus 5.6 にも適用されるかは記載がない。指摘の出方が変わり得るので、リハーサルを全部やり直すことになる。
  2. 2.1.352 + Opus 5.5 は、docs の "Use Claude Code v2.1.354 or later with Opus 5.6" の範囲外。逆に言えば、2.1.352 では `opus` が 5.5 のままで再現性が保てる。
  - effort の保存値が引き継がれない件は、デモが `/code-review high` で effort を明示しているので影響しない（既存方針が効く）。
- **リハーサルメモ（推測を含む）**:
  - アカウントに保存した 5.5 の選択は 5.6 に移る（v2.1.354）。2.1.352 のクライアントがアカウント側の 5.6 指定をどう扱うかは未記載。デモ前に `/status` でモデルが Opus 5.5 であることを確かめ、違えば `/model claude-opus-5-5`。
  - 2.1.354 で「同じセッションを 2 つの窓で開くと `/loop` が二重実行」が修正された。2.1.352 ではセッションを 2 窓で開かない。
- スライドに足すなら「デモは Opus 5.5。手元の 5.6 では指摘の出方が違い得る」の 1 行（**推測**として）。
- 発表日が 1/21 以降になり、参加者の大半が 5.6 になっている場合は、2.1.354 以上で再リハーサルするか改めて決める。

### TOP3 許可確認（16、12/25 以降 15）→ **すべて想定問答 + リハーサルメモ。スライドは増やさない**（点は不変）

- `sandbox.filesystem.ask`: v2.1.354 の原文 "Added `sandbox.filesystem.ask`: paths that sandboxed commands can't open until you allow them on a prompt"。
  - **settings-reference の `sandbox.filesystem` は今も "`allowWrite`, `denyWrite`, `denyRead`, and `allowRead` arrays" だけで、`ask` が載っていない**（docs 検索でも出ない）。sandboxing の概要ページにもない。
  - practitioner の「構成 1 の sandbox の 1 枚に 1 行」は**採らない**。docs 未掲載のものはスライドに載せないという、これまでの方針（`ctrl+x d` ほか）に合わせて想定問答にする。
- `/permissions` の不具合: 原文 "Fixed `/permissions` sometimes showing none of a project's saved rules in an open session"。
  - デモで project 設定に保存したルールを `/permissions` で見せるなら、2.1.354 以上でリハーサルする。
  - user 設定だけで見せるなら、2.1.348 以上のままでよい（**推測**）。
- MCP の警告: 原文 "Fixed a missing warning for MCP deny and ask rules with a `C:/` path and no parameter name, and Claude not being told when a rule it saves, such as a `Write(path)` deny rule, won't work"。Windows パスの話なので想定問答。
- managed `PostToolUse` の変更は本枠の外。
- 新しさの期限（12/25）は延長しない。

### 次点 VS Code（16）→ **デモは 2.1.354 以上を推奨（推測）。`systemNotifications` は 1 行まで**（点は不変）

- 原文:
  - "[VSCode] Added optional system notifications to the new look … (turn on `claudeCode.systemNotifications`)"
  - "[VSCode] Fixed number keys not answering permission prompts from the message box: type the number, then press Enter to confirm (#117825, #118211)"
  - どちらも一致する。
- `claudeCode.systemNotifications` は **docs 検索で見つからない**（changelog のみ）。紹介するなら 1 行で、デモはしない。
- 本枠のデモに効くのは、practitioner が拾っていない次の行: "[VSCode] Fixed a case where saving a terminal diff to accept it lost Claude's edit or unsaved text you had typed in the file"。Fix with Claude / 提案 diff を保存で受け入れる流れに当たる。数字キーの修正と合わせて、デモは 2.1.354 以上を推奨（**推測**）。

### Remote Control（保留 12）→ **点は不変。周知は条件付き**

- 原文: "Remote Control: Fixed a failed start deleting a returning session's worktree and unpushed commits. Folders from a `WorktreeCreate` hook stay too; if that hook then fails, back up and remove the folder"。一致する。ほかに修正が 6 件（モバイルでファイルが開けない、スリープ明けの終了、`ALL_PROXY` ほか）。
- **周知の要否**:
  - データが消える不具合なので、使っている人には知らせる価値がある。
  - ただし Team では Remote Control は既定 OFF で、Owner のトグルが要る（backlog）。社内で有効でなければ対象者はいない。
  - 「Remote Control を使っている人は 2.1.354 以上へ。それまでは worktree の未 push コミットを先に push」の条件付き 1 行が妥当。Owner 確認リストにある Remote Control トグルの状態がわかってから出す。

### Gemini agent（保留 13）→ **点は不変（一次情報未確認）**

- workspaceupdates.googleblog.com は critic でも **ENOTFOUND**（今回 1 回だけ試した）。「Business 既存顧客に 12/16 から管理者 opt-in で順次、2027-01 まで拡大」は二次情報のみで、断定しない。
- 二次情報が正しければ、社内では**管理者が opt-in しない限り使えない**ことになる。backlog の再評価条件「社内テナントで有効」を確かめる問いを、「情シスが opt-in したか / する予定か」に具体化するとよい（**推測**）。

---

## 3. 周知事項（勉強会とは別。急ぎ順）

1. **【Claude Code 利用者全員へ・今週中】5.6 への切り替えで見直す設定は 2 つだけ**（A/B から切り出した部分）
   - 5.5 で effort を保存していた人は、5.6 では medium から始まる。`/effort` で再設定する（保存していない人は medium のままで変化なし）。
   - auto-compact を 1M にしていた人は、5.6 では `auto`（約 400K）に戻る。`/autocompact` で再設定する。
   - 5.5 に戻すなら `/model claude-opus-5-5`。
   - 出典: v2.1.354 と model-config。料金は 5.5 と同じ（pricing で確認済み）。
2. **【インフラ / CI 担当へ・条件付き】**
   - `CLAUDE_CODE_EXTRA_BODY` で thinking を `disabled` / `between_tools` にしていると、Sonnet 5.6 でエラーになる（breaking）。API を直接使っていて `thinking.type: between_tools` を送っている場合も 400 になる。
   - self-hosted runner では `ANTHROPIC_DEFAULT_OPUS_MODEL` と `ANTHROPIC_DEFAULT_SONNET_MODEL` の両方を設定する（v2.1.354: 設定しないと "sessions can fail, hang or switch model"）。
   - Claude apps gateway は管理者が `models` に載せるまで 5.5 のまま。
   - 該当者がいなければ不要。
3. **【情シスへ・1 行確認】Opus 5.6 は既定で data retention が必要。** ZDR 契約の組織だけが要確認で、社内 Team が ZDR でなければ影響はないと読める（**推測**。Team への言及は一次情報にない）。
4. **【Flutter Web をリモート / リバースプロキシ越しにデバッグしている人へ・条件付き】** 3.50.4 で、デバッグツールがループバック以外からの cross-origin 接続（`Host` を書き換えるリバースプロキシ等）を 403 で拒否するようになった（#198901 の説明文による）。
   - 通常のローカルデバッグは影響しないとされる。
   - `--disable-service-origin-check` は "where supported" で、flutter コマンドのどこで使えるかは未確認。安易に勧めない。
5. **【Remote Control 利用者へ・条件付き】** 上記のとおり。社内で有効な場合のみ。

---

## 4. 点のまとめ（critic の参考点）

| 候補 | 新しさ | 実務 | 15分 | デモ | 合計 | 判定 |
|---|---|---|---|---|---|---|
| A. 5.6 に切り替わった（trend-scout） | 5 | 3 | 3 | 2 | 13 | 却下（単独）。統合案の導入と周知へ |
| B. 5.6 に変わった日にやること（practitioner） | 5 | 3 | 4 | 2 | 14 | 条件付き。周知で代替可 |
| C. 指示ファイルの棚卸し（practitioner） | 3 | 4 | 4 | 3 | 14 | 条件付き |
| A+B+C 均等 | 5 | 4 | 3 | 3 | 15 | 非推奨（薄い） |
| **C 主役 + A/B 導入 3 分** | 4 | 4 | 4 | 3 | **15** | **条件付き（推奨の組み方）** |
| TOP1 Flutter | 5 | 4 | 4 | 4 | 17 | 採用可。「上げるなら 3.50.4」 |
| TOP2 `/code-review` | 4 | 4 | 3 | 5 | 16 | 2.1.352 固定を維持。`--base` は使わない |
| TOP3 許可確認 | 5 | 3 | 4 | 4 | 16 | 不変（12/25 で 15）。2.1.354 分は想定問答 |
| VS Code | 5 | 3 | 4 | 4 | 16 | 不変。デモ 2.1.354 以上推奨 |
| Remote Control | 2 | 2 | 4 | 4 | 12 | 不変。周知は条件付き |
| Gemini agent | 5 | 3 | 4 | 1 | 13 | 不変（一次情報未確認） |

## 5. 訂正・指摘一覧

1. trend-scout「料金が一次情報同士で食い違う」→ **誤り**。pricing では Opus 5.5 / 5.6 とも $4/$20、Sonnet 5.5 / 5.6 とも $2/$10。
2. trend-scout「Team 利用者全員の effort が黙って変わった」→ 5.5 の既定も medium。変わるのは保存していた人だけ。auto-compact の 1M → 400K の方が気付きにくい。
3. 「Sonnet 5.6 は thinking 常時 ON」は、Claude Code の対話利用では 5.5 から変化なし。breaking は `CLAUDE_CODE_EXTRA_BODY` と API 利用のみ。
4. practitioner B のタイトルの `Shift+Up/Down` は v2.1.311 からある機能。新しいのはクラウド事業者向けだけ。
5. `/doctor prompt-audit` の memory 点検は changelog のみ（docs の対象一覧は未更新）。`MEMORY.md` の 200 行 / 25KB は既存で、新しいのは起動時警告と `/status` の行だけ。
6. Flutter #198472 は PR。403 と回避フラグの記述は CHANGELOG ではなく cherry-pick #198901 の説明文にある。3.50.4 の公開は JST では 12/22。
7. TOP2: `--base` は docs の code-review-local に載っていない。比較対象の変更は `main...<branch>`。
8. TOP3: `sandbox.filesystem.ask` は settings-reference に未掲載（4 配列のみ）。スライドに 1 行足す案は採らない。
9. VS Code: `claudeCode.systemNotifications` は docs 検索で見つからない。デモに効くのは terminal diff 保存で編集が消える件の修正。

## 照合した URL（取得できた）

- https://github.com/anthropics/claude-code/releases/tag/v2.1.354 （"21 Dec 19:35"、年・タイムゾーンの表示なし）
- https://claude.com/changelog/claude-opus-5-6-and-sonnet-5-6
- https://claude.com/changelog/claude-opus-5-6-data-retention
- https://claude.com/changelog/claude-sonnet-5-6-thinking-always-on
- https://code.claude.com/docs/en/model-config （0〜100,000 文字と 100,000 文字以降の 2 回に分けて全体を確認）
- https://code.claude.com/docs/en/memory
- https://code.claude.com/docs/en/sandboxing
- https://platform.claude.com/docs/en/about-claude/pricing
- https://raw.githubusercontent.com/flutter/flutter/stable/CHANGELOG.md （先頭 100,000 文字。3.50.4 節は取得済み）
- https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json （先頭 100,000 文字。3.50.4 / 3.50.3 は取得済み）
- https://github.com/flutter/flutter/issues/198472 （PR #198472 に転送。#198900 / #198901 の説明はこのページから）
- docs の検索 API（https://code.claude.com/docs/.well-known/search）で確認したもの:
  - `sandbox.filesystem.ask` → settings-reference#sandbox-filesystem（ask なし）
  - `code-review --base` → code-review-local#choose-what-to-review、ultrareview#review-against-a-different-base
  - `claudeCode.systemNotifications` → 該当なし

## 取得できなかった URL

- https://workspaceupdates.googleblog.com/2026/12/bringing-gemini-agent-and-new-admin-controls-to-Google-Workspace-Business-plans.html （ENOTFOUND。workspaceupdates.googleblog.com をネットワーク許可リストに入れる必要あり）
- 試していないもの: https://raw.githubusercontent.com/dart-lang/sdk/stable/CHANGELOG.md （Dart 3.14.4 の中身は trend-scout の報告のみ。本枠の判断には影響しない）、https://code.claude.com/docs/en/doctor （practitioner の報告で 404）
