# critic レビュー（2026-12-08 JST 実行分）

対象: notes/trend-scout.md / notes/practitioner.md（新規 2 件 + 既出への 2.1.339 の影響）
確認した一次情報: changelog 2.1.339 節（全文）、remote-control.md（全文）、permission-modes.md（Server-side classifier review 節）、hooks.md（「PreToolUse `updatedInput` in auto mode」節）、vs-code.md（先頭 10 万字）、discover-plugins.md（全文）

## 結論（先に）

| 候補 | 仮採点 | critic の採点 | 判定 |
|---|---|---|---|
| Remote Control + スマホへの push 通知（practitioner） | 3/3/4/5 = 15 | **2/2/4/4 = 12**（Owner が ON にしていれば 2/4/4/4 = 14、推測） | **保留（条件付き）**。TOP3 には届かない |
| auto mode の安全チェックがサーバー側の審査に移る（trend-scout） | 4/2/3/2 = 11 | **3/1/2/1 = 7** | **却下**。TOP3 に 1 行足す案も勧めない |

- 既出の点はどれも変えない。構成やリハーサルのメモだけを直す（下記）
- **TOP3（18 / 17 / 16）は据え置きを推奨する**

---

## 1. Remote Control とスマホへの push 通知 — 保留（条件付き）、2/2/4/4 = 12

### 既出チェック
- 過去テーマ・TOP3・backlog とは重ならない。ただし近いものが 3 つある
  - 却下済み「2.1.337 の skill『Run in background』」: Remote Control 上の機能だが、別の話
  - 保留「新しい Projects」: Remote Control を使って自分の PC でスレッドを動かす（remote-control.md の比較節）。同じ回に出すなら Projects には触れない（practitioner の指摘どおり）
  - TOP1 の `/loop`: 「長い作業を見張る」点で近い。practitioner の切り分け（CI を見張る / 離席中に許可確認に答える）でよい

### 根拠チェック
- remote-control.md の記述は、practitioner のメモとほぼ一致した
  - 原文: "On Team and Enterprise, an Owner must first enable the Remote Control toggle"、"Remote Control is off by default on Team and Enterprise plans"
  - push 通知は `/config` の "Push when Claude decides" / "Push when actions required" の 2 つ（原文: "there is no per-event configuration"）
  - `remoteControlAtStartup` は、project / local の設定では `false` だけが効き、`true` は無視される（原文: "It ignores a `true`"）
  - 原文: "the session transcript ... is stored on Anthropic servers"
  - API キー・Bedrock / Vertex / Foundry・`ANTHROPIC_BASE_URL` の書き換え・`CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` では使えない。Zero Data Retention / HIPAA の組織では Owner も ON にできない
  - `/plugin` と `/resume` はスマホやブラウザからは使えない
- **2.1.339 で増えた機能は docs にまだ載っていない。** remote-control.md に folder picker と View live output の記述はない。根拠は changelog だけになる
- **デモ手順に小さな誤りがある。** `claude --remote-control "demo"`（対話モード）は、起動しただけでは QR を出さない。docs には、QR を見るには `/remote-control` をもう一度実行して状態パネルを開く、とある。スペースキーで QR を出せるのはサーバーモード（`claude remote-control`）のほう。手順はどちらかに直す
- デモでの落とし穴が docs に 2 つある
  - 原文 "While you type in the connected terminal, Claude Code skips mobile push notifications"。発表者がターミナルで入力していると push が来ない
  - 2.1.339 で、入力欄に未送信の文字があると許可確認が待たされるようになった（"Changed permission prompts and questions to wait while you have an unsent message"）。席を離れる前に入力欄を空にしておかないと、許可確認がスマホに届かない可能性がある（推測。リハーサルで確認する）

### 新しさ（practitioner の 3 は甘い → 2）
- Remote Control の公開は 2026-02-25 ごろ（二次情報: Help Net Security / VentureBeat / TechRadar）。約 9.5 か月前で、評価基準の「1 年以上前から定番 = 1」に近い
- 12/7 に増えたのは、フォルダ選択・View live output・既定で ON にする前の確認、だけ。**2.1.339 の改善だけでは 15 分にならない。** 話の中身は既存の機能になる
- 点を残すとすれば「社内でまだ知られていない既存機能」という理由だけ。**2 とする**（推測を含む）

### 実務への効き（3 → 2）
- Team プランでは既定で OFF。社内の Owner が ON にしているかは未確認。この状態では、参加者のほとんどが手元で試せない
- 会話の記録が Anthropic のサーバーに保存されることを、社内の情報管理ルール上で許せるか、の確認も要る
- 12/2 の「Control mobile app access」で、Owner がモバイルアプリの利用を制限している可能性もある
- 判断は、同じく Owner の判断待ちの Computer use（13）や新しい Projects（13）と揃えて保留にする。Owner が ON にすれば 4（Claude Code を使う全員）

### 15 分で話せるか（4 のまま）
- 要点は「どこで動くか / つなぎ方 / 通知と安全設定」の 3 つに収まる。前提の説明も短い

### デモ映え（5 → 4）
- QR を読んでスマホから操作する場面は見栄えがする
- ただし、スマホ画面の投影、通知の遅れ（iOS の集中モード、Android の電池最適化）、入力中は push が来ないこと、Owner のトグル、と失敗の要因が多い。5 は付けない

### 出し直しの条件
1. Owner が Remote Control のトグルを ON にしている（または ON にしてよいと判断する）。データの保存先についても了承を得る
2. 「新機能」としてではなく「既存の機能を実務で使う」形で話す。2.1.339 の folder picker と View live output はスライド 1 枚まで（docs に載っていないことも書く）
3. 2.1.339 の「既定で ON にする前に確認する」を「もうすぐ自動で ON になる」と言わない（practitioner の注意どおり）
4. QR の出し方の手順を直し、「入力中は push が来ない」「入力欄を空にしてから離席する」をリハーサルで確認する

条件がそろっても 14 程度（推測）で、TOP3 の 16 には届かない。新ネタが少ない回の予備にする。Owner への確認は、保留中の Computer use / Projects / mobile app access と一緒に行うのが効率的。

---

## 2. auto mode の安全チェックがサーバー側の審査に移る — 却下、3/1/2/1 = 7

### 却下の理由（具体的に）
1. **ほとんどの人は何もしなくてよい、と一次情報に書いてある。** hooks.md「PreToolUse `updatedInput` in auto mode」の原文: "You don't need to change your hook for this denial unless Claude tells you in its reply that auto mode couldn't check the call." さらに "a `command` hook in settings or a plugin's hooks file can change Bash, PowerShell, Monitor, Edit, Write, and NotebookEdit calls without this denial" とある。影響があるのは、それ以外の hook や mod、同じ応答の中で前の呼び出しが書き換えられた場合などに限られる。社内でこれに当たる人はほぼいないと見る（推測。社内で auto mode を使っているかも未確認）
2. **想定デモが成り立たない可能性が高い。** trend-scout の案「`updatedInput` を返す PreToolUse hook で拒否の文言を見せる」は、settings の command hook で Bash などを書き換えても上の理由で拒否されない。デモに使える再現手順は docs から組めない（trend-scout 自身も hooks.md の該当節を読んでいない）
3. **新しい部分は changelog の警告 2 行だけ。** サーバー側の審査は v2.1.271 から始まっている（permission-modes.md: 端末の Pro/Max/Ultra/Team は v2.1.271 以上）。内蔵チェックが「いつ終わるか」は docs にも changelog にも書かれていない。新しさは 4 ではなく 3
4. **gateway の話は社内では当てはまらない可能性が高い。** 社内は claude.ai のログイン（Team）で使っていると見られる（practitioner の推測と同じ）。gateway や proxy を使っていなければ、運用者に依頼する話は不要
5. **TOP3 と重なる。** TOP3（許可確認との付き合い方）に 1 行足す案も勧めない。TOP3 は「auto mode は社内で有効な場合のみ」という条件付きで、上の 1 の理由から参加者が行動を変える必要もない。足すなら Q&A の想定問答にとどめる

### 根拠チェック
- permission-modes.md の内容は、trend-scout のメモと一致した（版の要件、`CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1`、`CLAUDE_CODE_AUTO_MODE_SERVER=1`、verdict がなければ拒否、gateway が審査を通さなければ Manual mode に切り替える）
- practitioner の「permission-modes.md に『内蔵チェックが終わる』という記述も日付もない」も正しい。**docs が書いているのは「審査をサーバーに任せられる」ことで、「終わる」という言葉は changelog の警告文にしかない**
- 周知の扱い: auto mode を使っている人が警告を見て驚かないよう、「何もしなくてよい（hooks.md による）。日付は未発表」の 1 行を周知するかはリード判断。勉強会ネタにはしない

---

## 3. 既出候補への 2.1.339 の影響（両メモと changelog を照合）

両メモが引用している 2.1.339 の文言は、すべて changelog の原文と一致した。2.1.338 の節は、確認できた範囲（changelog の先頭 10 万字。2.1.339 の次はすぐ 2.1.337）にはない。

### TOP1 `/code-review` + `/loop` — 18 のまま。構成は変えない
- "Fixed `/code-review` showing "Invalid tool parameters" ... when one had a label that was too long" は原文と一致。2.1.332 で起きるかは書かれていない（推測）。リハーサルで出たら撮り直す。スライドには載せない
- "Fixed recurring scheduled tasks skipping a run after a resume or restart, and firing extra times on `*/11` and `*/55` minute schedules" も一致。`/loop` が対象かは文面から断定できない、という両メモの判断は正しい。「resume を挟まない」「`*/11`・`*/55` を使わない」をリハーサルのメモに入れる
- 補足（推測）: 2.1.332 に固定してから、`/code-review` と `/loop` まわりの修正が版ごとに積み上がっている（2.1.333〜2.1.339）。発表日が決まったら、その時点の最新版で REVIEW.md を使わずにリハーサルし直す、という選択肢も検討する価値がある。docs（code-review-local.md）が今も「REVIEW.md を読まない」かは今回は確認していない

### TOP3 許可確認との付き合い方 — 16 のまま。デモのメモを 1 行足す
- "Changed permission prompts and questions to wait while you have an unsent message: send, clear or stash it (Ctrl+S) to answer" は原文と一致。デモでは許可確認が出る前に入力欄を空にしておく。2.1.337 に続いて許可確認の挙動が変わったので、スクリーンショットとデモの版を揃える方針を続ける
- Windows の temp パス（8.3 形式の短い名前が長い名前に変わる）と、HTTP hooks + sandbox + 社内 proxy で `sandbox.network.allowedDomains` が必要になる件: どちらも該当する人だけの話。構成 3 に入れるなら脚注 1 行
- "Removed auto mode's one-time question before its first read outside the working directories; `permissions.blockReadsOutsideWorkingDirectories` still blocks such reads": auto mode に触れる場合だけ 1 行
- auto mode のサーバー側審査の件は入れない（上の 2 を参照）

### 次点 VS Code 拡張 Fix / Resolve — 16 のまま。デモの版の条件を強める
- "[VSCode] Fixed both sides of a merge conflict being lost from the file when Claude reads it while VS Code's merge editor is open" は原文と一致。Resolve Merge Conflicts のボタンは「競合ファイルのエディタツールバー、または Source Control の Merge Changes」にある（vs-code.md）。merge editor を開いたまま使う流れになりやすいので、**デモは 2.1.339 以上を必須にする**のが安全（「勧める」ではなく「必須」に。理由は推測を含む）
- **new look の docs との食い違いは確認した。** vs-code.md の設定表は今も `newLook` が既定 `false` で、「新規インストールでは既定」という記述はない（"Requires a window reload and Claude Code v2.1.333 or later"）。「既定で new look」と言うなら「新規インストールのみ、changelog による」と限定する、という trend-scout の書き方でよい
- suggested tasks と Find は vs-code.md に記述がない（あるのは suggested prompts / `promptSuggestions` で、別物の可能性が高い）。紹介するならスライド 1 枚まで、docs 未掲載と書く
- 提案 diff の修正と「最初の 0.5 秒のクリックを無視する」修正で、デモは安定する方向に変わった。ただし Fix / Resolve の機能自体は変わっていないので、点は上げない
- ターミナルの日本語 IME の修正（"Fixed text that you paste, dictate or type in Japanese ... at a permission prompt being lost"）には [VSCode] タグがない。VS Code の IME の周知（「最大 20 秒待てば受け付ける」）は書き換えない、という両メモの判断に同意する

### 保留 plugin 配布 — 11 のまま。落とし穴を 1 つ足す
- "Changed `/plugin install <name>@<marketplace>` to install at user scope right away when you type it, instead of opening the details screen" は原文と一致
- **docs は追いついていない。** discover-plugins.md は今も "In a session, this command doesn't install right away: it opens the `/plugin` panel on that plugin's details so you can review it and choose a scope first." のまま。changelog と食い違っている
- 一方で、practitioner の「project scope で入れるなら `claude plugin install ... --scope project`」は docs（"Install from your shell": user scope が既定、`--scope project` で変えられる）と一致する
- この変更で、セッションの中から `/plugin install` すると黙って user scope に入るようになった。「リポジトリで配る」軸とは逆向きで、案にとってはむしろ不利になる。点は上げない。出し直す場合は、セッション内の `/plugin install` をデモに使わず、シェルの `--scope project` か `.claude/skills/<name>/` を軸にする（前回の条件どおり）
- "Changed open sessions to load newly installed plugins on their own" で `/reload-plugins` が要らなくなった。ただし docs の "Install from your shell" は今も「次に起動したとき、または `/reload-plugins` で読み込む」と書いている（ここも食い違い）

### その他
- cloud scheduled task（保留 13）: PR 起点の実行で PR の取得を再試行するようになった、clone 失敗時のエラーで SSO・IP 許可リスト・GitHub 接続の不足を示すようになった。どちらも原文と一致。点は変えない
- Computer use: 2.1.339 の "macOS: Changed computer use to require macOS 14 or later ..." は Claude Code 側の computer use の話。backlog の Computer use（claude.ai の Team 向け beta、「Claude Code 非対応」）とは別物の可能性が高く、混同しない、という trend-scout の注意に同意する

---

## 4. TOP3 の顔ぶれ — 据え置きを推奨（18 / 17 / 16）

- 新規の 2 件は 12 と 7。どちらも 16 に届かない
- 2.1.339 で点が動く既出候補はない。VS Code 拡張（16）はデモが安定する方向に変わったが、新しさも実務への効きも変わっていないので、TOP3（16）と同点のまま次点にする前回の判断を続ける
- TOP2（Flutter）: practitioner によると、Issue #191072 は bot が自動ロックした（今回 critic は確認していない）。ja で直るかはリハーサルでしか確かめられない、という前回の条件はそのまま

---

## 取得できなかった・一部だけ確認した URL
- https://code.claude.com/docs/en/changelog （先頭 10 万字。2.1.339 の節は全部確認。2.1.338 がないことは、その範囲内でのみ確認）
- https://code.claude.com/docs/en/permission-modes.md （先頭 10 万字。Team で auto mode を使う要件の後半は未読）
- https://code.claude.com/docs/en/vs-code.md （先頭 10 万字。merge editor の記述は見つからず。後半は未読）
- https://code.claude.com/docs/en/errors.md （先頭 10 万字のみ。"hook changed input after review" の項目本文は範囲外で未確認）
- https://code.claude.com/docs/en/hooks.md （10 万〜20 万字の範囲のみ。該当節は確認済み）
- Remote Control の公開日は二次情報のみで確認した（https://www.helpnetsecurity.com/2026/02/25/anthropic-remote-control-claude-code-feature/ 、https://venturebeat.com/orchestration/anthropic-just-released-a-mobile-version-of-claude-code-called-remote 、https://www.techradar.com/pro/anthropic-reveals-remote-control-a-mobile-version-of-claude-code-to-keep-you-productive-on-the-move 。いずれも検索結果の要約のみで、本文は開いていない）。公式の公開告知は今回は確認していない
- 今回は確認していないもの: code-review-local.md（REVIEW.md の記述が今も同じか）、flutter/flutter#191072 のロック状態

## 運用メモ
- 今回もツールを使うたびに PostToolUse フックのエラーが出た（`/root/.claude/hooks/wf-collector.py` が見つからない、`base64: invalid input`）。確認作業には影響していない
