# critic 判定メモ 2026-12-25（JST 朝）

- 対象: notes/trend-scout.md、notes/practitioner.md（どちらも新規候補 0 件）
- 突き合わせ: CLAUDE.md、backlog.md、reports/2026-12-24.md
- 照合した原文: 下の各項目の URL（すべて今回 WebFetch で取得した）

## 結論（要約）

| 論点 | 判定 |
|---|---|
| (1) 「新規なし」の判断 | **妥当**。挙げるべき見落としは見つからなかった |
| (2-1) 2.1.358 → TOP3「許可確認」の想定問答 1 行 | **条件付き**。原文は一致。ただし practitioner の言い回し「止まっていたのが**通るようになった**」は誤り。正しくは「確認・拒否ではなく、auto mode が**中身を審査する**ようになった」（通るとは限らない）。本日 TOP3 から外れるので backlog メモのみ |
| (2-2) Backlog MCP v0.26.1 → 保留メモ | **採用可**（16 据え置き）。PR #321 で「Only title fields changed」→ ツール名不変、deny 書式はそのまま |
| (2-3) runner-images #15456 の Closed | **報告は正しいが理由の補足が必要**。12/22 に **completed** として Close（not planned ではない）。同じ日に #13518・#15226・#14748 もまとめて completed で Close。日程の撤回は書かれていない。1 行補足は残してよいが、書き方を直す（下記） |
| (2-4) Next.js canary 対象外 | **妥当** |
| (3) TOP3 入れ替え（許可確認 15 → VS Code 16） | **妥当（条件付き）**。デモに `flutter analyze` を使う案は**やめる**（過去テーマ・TOP1 と重なる）。デモの版を 1 つに固定し、拡張の自動更新を止める |
| (3) Backlog MCP（16）を TOP3 に入れない | **妥当**。社内許可が取れていないので、デモも発表もできない |
| (4) TOP1 の期限 | **1/5 の回から新しさ 4（16）**。3.50.3 / 3.50.4 には gen-l10n の修正がなく、延長の根拠にならない |
| (4) TOP2 の期限 | CLAUDE.md に 4 点の目安がない。前例に合わせて「中核から 2 か月 = **1/19 の回から 3（15）**」をリードが決めておくことを勧める（推測による提案） |

---

## (1) 「新規なし」の判断 — 妥当

critic が確認した結果（どれも 12/24 レポートの時点から変化なし、または 2 人の報告と一致）:
- claude.com/changelog: 最新は 12/22「Projects can now message each other」。12/23〜12/25 付けの項目はない。
  - https://claude.com/changelog
- Claude Code: 2.1.358（24 Dec 03:55）が Latest。それより新しい版はない。
  - https://github.com/anthropics/claude-code/releases
- claude-code-action: 最新は v1.0.298（12 Dec）。対象期間の更新はない。
  - https://github.com/anthropics/claude-code-action/releases
- Flutter: stable 3.50.4（2026-12-21、Dart 3.14.4）、beta 3.52.0-0.2.pre（2026-12-19）。
  - https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json
- gh v2.108.0（16 Dec）、GitHub MCP Server v2.4.2（22 Dec）、Firebase CLI v16.0.1（17 Dec）、VS Code 1.151.1（19 Dec）、Backlog MCP v0.26.1（24 Dec）。どれも Latest のまま。
  - https://github.com/cli/cli/releases
  - https://github.com/github/github-mcp-server/releases
  - https://github.com/firebase/firebase-tools/releases
  - https://github.com/microsoft/vscode/releases
  - https://github.com/nulab/backlog-mcp-server/releases

見落としの可能性（推測）:
- Xcode / Android Studio は今回も誰も見ていない。年末で、判断は変わらないと見る。
- 一次情報のホストで ENOTFOUND が続いている件は前回と同じ。

## (2) 既出の更新

### (2-1) Claude Code 2.1.358 → TOP3「許可確認」— 条件付き（言い回しを直す。backlog メモのみ）

- 原文（GitHub Releases と docs changelog で一致。docs の日付は December 24, 2026）:
  - "Windows: Improved auto mode to check an `rm` in Git Bash whose target isn't written out, such as `cd out && rm -rf *`, instead of asking or refusing"
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.358
  - https://code.claude.com/docs/en/changelog
- 2 人の引用は原文と一致する。
- **practitioner の想定問答案は誤り**。「以前は止まっていたのが通るようになった」と書いているが、原文は「確認・拒否する代わりに **check（審査）** する」で、通すとは書いていない。審査の結果、ブロックされることもあり得る。
  - trend-scout の書き方（「2.1.357 以前なら確認か拒否、2.1.358 以降は auto mode が中身を審査する」）が正しい。こちらを使う。
- 本日の回で TOP3 から外れるので、レポートの構成には入れない。backlog のメモ 1 行だけでよい。
  - 案: `12/25: 2.1.358（Windows + Git Bash + auto mode のみ）で対象が書かれていない rm（cd out && rm -rf *）を確認・拒否でなく審査する → 想定問答。「通るようになった」と言わない。15`
- 点は動かない。

### (2-2) Backlog MCP Server v0.26.1 → 保留「Backlog MCP」— 採用可（16 据え置き）

- Releases: v0.26.1（24 Dec、Latest）の中身は "feat: add display titles to all built-in MCP tools by @katayama8000 in #321" の 1 件だけ。
  - https://github.com/nulab/backlog-mcp-server/releases
- PR #321（Dec 24 merge、merge commit 7167ebe）:
  - "Define a human-readable title alongside each of the 70 built-in tool names and pass it through to the MCP SDK."
  - "Compared tools/list before and after in single-organization (69 tools) and multi-organization (70 tools)" → "Only title fields changed."
  - https://github.com/nulab/backlog-mcp-server/pull/321
- ツール名が変わらないことは、上の「Only title fields changed」から読める（直接の明記ではない）。`mcp__backlog__...` の deny ルールはそのまま使える。
- 補足: 「70 ツール」は複数組織の構成での数。単一組織では 69。メモに「70」と書くなら、この注記を付ける。
- タイトルの文字列の例と、Claude Code の画面に出るかどうかは、PR に書かれていない（2 人の報告どおり）。
- 点は動かない。保留の理由（社内許可待ち）は解消していない。

### (2-3) runner-images #15456 → 次点「ランナーイメージ」— 理由を補足して書き方を直す

照合の結果:
- issue 本体のページでは、状態の表示と Close のイベントが読めなかった。ページの構成のせいで、取得した内容に出てこない。API（api.github.com）は 403 で取得できなかった。
  - https://github.com/actions/runner-images/issues/15456
- 一覧の検索で、Close の理由を絞り込んで確認した:
  - `reason:completed` の結果に **#15456（Dec 22, 2026）が入っている**。同じ日に #13518（macOS 14 退役）、#15226（ADO の macOS 14 Intel 延長）、#14748（`ubuntu-latest` → 26.04）も completed で Close されている。
    - https://github.com/actions/runner-images/issues?q=is%3Aissue+label%3AAnnouncement+is%3Aclosed+reason%3Acompleted+sort%3Aupdated-desc
  - `reason:not-planned` の結果には #15456 は入っていない（#15566 は入っている。12/23 に「追跡しない」と決めたとおり）。
    - https://github.com/actions/runner-images/issues?q=is%3Aissue+label%3AAnnouncement+is%3Aclosed+reason%3Anot-planned+sort%3Aupdated-desc
- 本文とタイトルは今も「deprecation August 2, 2027 / retirement November 29, 2027」のまま。日程を変えたという記載はない。12/4 のコメント 1 件のあとに返信はない。
- 読み方（推測）: 同じ日に 4 件をまとめて completed で閉じているので、告知 issue の片付けと見るのが自然。予定の撤回ではない。
- 次点への影響:
  - #15456 の 1 行補足は残してよい。ただし「告知 issue は 12/22 に completed で Close。日程は本文のまま（撤回の記載なし）」と書く。「Open の告知」として引用しない。
  - **追加で気付いた点**: 本候補の中核の #14748（`ubuntu-latest` → 26.04）も 12/22 に completed で Close された。11 月の変更は「告知中」ではなく「済んだ話」になった。新しさは今後さらに不利になる。点は 15 のままでよいが、出すなら「1 月に来るもの」（#15552 の .NET 9 削除と #15557 の MSYS2 UCRT64、どちらも 2027-01-04 開始予定）を主役に組み直すことを勧める。

### (2-4) Next.js canary — 妥当

- pre-release で、11/30 の却下理由（RC・社内利用は未確認）がそのまま当てはまる。

## (3) TOP3 の入れ替え — 妥当（条件付き）

### 点の確認
- 許可確認: 中核は v2.1.332（11/25 01:32）。前回 critic が決めたルール（期限日の当日から落とす）で、**12/25 の回から新しさ 4 → 15**。正しい。
- VS Code（ターミナル読み取り + Fix / Resolve）: 5/3/4/4 = 16。新しさ 5 の根拠を原文で確認した。
  - v2.1.345（GitHub の表示は "10 Dec, 22:04"、JST では 12/11 と推測）: "[VSCode] Added tools that let Claude see your recent terminal commands with their output, and list your open tabs; permission rules can make each ask, or turn it off"
    - https://github.com/anthropics/claude-code/releases/tag/v2.1.345
  - 公式告知（Dec 13, 2026）「Ask about your VS Code terminal」
    - https://claude.com/changelog/vs-code-reads-terminal-and-tabs
  - **新しさ 5 の期限**: 根拠を 2.1.345 に置けば 1/11 の回から 4、公式告知に置けば 1/13 の回から 4。backlog の書き方（「中核から 1 か月で 4」）に合わせ、**2.1.345 を根拠にして「1/11 の回から 15」と今のうちにメモする**ことを勧める。
- 同じ 16 の Backlog MCP を TOP3 に入れない扱い: **妥当**。API キーと外部 MCP の社内許可がないので、デモも発表もできない。点が同じでも、出せない候補を TOP3 に置くべきではない。

### VS Code 候補を TOP3 に載せるときの直し（条件）
1. **デモに `flutter analyze` を使わない**。backlog の 12/11 メモは「統合ターミナルで `flutter analyze` を失敗させる」だが、11/24 のメモは「Flutter 以外のリポジトリでデモ」で、食い違っている。過去テーマ「Claude を使った Flutter モバイル開発の実践」とも TOP1 とも重なるので、11/24 の方針に戻す。Web やインフラの人にも届くように、`npm run build` / `tsc` の型エラーなどを使う。
2. **デモの版を 1 つに固定する**。backlog には「2.1.345 以上 → 2.1.346 → … → 2.1.354 以上推奨（推測）」と下限が積み重なっているだけで、固定した版がない。
   - 現時点では **2.1.354 以上の 1 版（例: 最新の 2.1.358）に固定**し、その版でリハーサルとスクショ（new look のチップ表示）を揃えることを勧める。2.1.358 の変更は Windows の auto mode 1 行だけで、VS Code には影響しない。
   - VS Code 拡張は自動で更新されるので、発表日まで**拡張の自動更新を止める**（推測ではなく一般的な注意）。
   - TOP2 は 2.1.352 固定（Opus 5.5）。同じ回に両方出すなら、版とモデルが違うことを発表者にはっきり伝える。2.1.354 以上は既定が Opus 5.6 になるので、デモ前に `/status` でモデルを確認する。
3. **注意点のスライドは、公式告知の文言に合わせる**:
   - Auto / Plan / Bypass では「確認せずに読むことがある」（"might not ask before a lookup"）。Manual / Accept edits では先に確認する。
   - permission rules で毎回 ask にできる。最近のコマンド、開いているタブ、またはその両方へのアクセスを切れる。
   - Read の deny や hook、sandbox ではターミナル出力は隠れない（backlog の既存メモ）。
   - 公式告知（12/13）は「telemetry OFF では使えない」としている。一方 2.1.353 の changelog では、telemetry OFF でも動くようになった（backlog 12/21 メモ）。スライドは 2.1.353 以降の動きで書き、告知記事の古い一文をそのまま引用しない。
4. **構成案（15 分）**:
   1. （3 分）何を読むのか（最近のコマンドと出力、開いているタブ）と、モードごとの確認の有無
   2. （8 分）デモ: 統合ターミナルでビルドを失敗させる → 「なんで落ちた？」→ 修正 → Review Session Changes で差分を確認。Resolve Merge Conflicts は 1 枚か 1 分だけ
   3. （4 分）注意点: 確認なしで読まれる、ask ルールの書き方（`mcp__claude-vscode__getTerminalCommands`）、隠したいものの扱い。外れた TOP3「許可確認」の deny / ask の話は、ここに 1 枚だけ吸収できる
5. **弱点（点には反映済み、言っておく）**: 実務 3 は「VS Code のチャットパネルを使う人が半数を超えるか不明」だから。Flutter の人は Android Studio を使うことも多いと推測している。これで TOP3 のうち 2 本が Claude Code の話になり、インフラの人向けの枠がない。採点上の問題はないが、リードは人間への確認事項に入れておくとよい。

## (4) 新しさの期限

- **TOP1 Flutter（17）**: 新しさ 5 の中核は、3.50.2（2026-12-05）の gen-l10n 修正（#191072）。3.50.3 と 3.50.4 は「上げるならこの版」というだけで、gen-l10n の追加修正は入っていない（backlog の 12/11・12/22 メモ、releases_linux.json で日付を確認）。
  - よって延長の根拠にならない。期限日の当日から落とすルールで、**1/5 の回から新しさ 4 → 16** とするのが筋。「年明けに決める」と先送りせず、今の時点で決めておくことを勧める。
  - 1/5 の時点で TOP1 / TOP2 / VS Code がすべて 16 で並ぶ。同点のときの順位の決め方（デモの確実さ、対象者の広さなど）を、リードが先に決めておく必要がある。
- **TOP2 `/code-review`（16）**: 新しさ 4 は 12/19（中核 11/19 から 1 か月）から。CLAUDE.md には 5 点と 1 点の目安しかなく、3 に落ちる日の決まりがない。
  - 前例に合わせて「中核から 2 か月で 3」とすると、**1/19 の回から 15**（推測による提案）。2.1.347・2.1.348（12/15〜12/16）の表示変更は周辺の変更で、中核ではないので延長しない。
  - リードがこの規則を backlog に一度書いておけば、毎回判断しなくて済む。許可確認も同じ規則なら 1/25 に 3（14）。

## 取得状況・注意

- 今回 WebFetch で取得した URL:
  - https://github.com/anthropics/claude-code/releases
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.345
  - https://code.claude.com/docs/en/changelog （先頭 100,000 文字。2.1.356〜2.1.358 の節は取得済み）
  - https://claude.com/changelog
  - https://claude.com/changelog/vs-code-reads-terminal-and-tabs
  - https://github.com/nulab/backlog-mcp-server/releases
  - https://github.com/nulab/backlog-mcp-server/pull/321
  - https://github.com/actions/runner-images/issues/15456 （状態の表示は読めず）
  - https://github.com/actions/runner-images/issues/14748 （状態の表示は読めず）
  - https://github.com/actions/runner-images/issues?q=is%3Aissue+label%3AAnnouncement+sort%3Acreated-desc
  - https://github.com/actions/runner-images/issues?q=is%3Aissue+label%3AAnnouncement+is%3Aclosed+reason%3Acompleted+sort%3Aupdated-desc
  - https://github.com/actions/runner-images/issues?q=is%3Aissue+label%3AAnnouncement+is%3Aclosed+reason%3Anot-planned+sort%3Aupdated-desc
  - https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json （先頭 100,000 文字。最新の版は取得済み）
  - https://github.com/cli/cli/releases
  - https://github.com/github/github-mcp-server/releases
  - https://github.com/firebase/firebase-tools/releases
  - https://github.com/microsoft/vscode/releases
  - https://github.com/anthropics/claude-code-action/releases
- 取得できなかった URL: https://api.github.com/repos/actions/runner-images/issues/15456 （403）
- #15456 の Close の理由は、issue 本体ではなく、一覧の `reason:` 絞り込みで確かめた。Close を伝えるコメントは本体にない。
- WebFetch は要約を返すので、引用はその要約を通したもの。版、日付、issue 番号は複数のページで照らし合わせた。
- 今回も、ツールを呼ぶたびに PostToolUse フックのエラー（`wf-collector.py` が見つからない、`base64: invalid input`）が出た。判定には影響していない。
