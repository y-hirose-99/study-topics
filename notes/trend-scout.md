# trend-scout 調査メモ 2026-12-14（JST）

- 対象期間: 前回レポート（reports/2026-12-11.md、12/11 朝 JST）以降、おおむね 2026-12-10T23:00Z〜2026-12-14T00:11Z
- 結論: **新規候補 0 件**。期間中の一次情報の動きは次の 3 つだけで、どれも単独の勉強会ネタにならない。
  - Claude Code 2.1.346（2026-12-11、GitHub Releases 上は 12/11 19:54）
  - claude.com/changelog の 12/11 付け 3 件（Dispatch 退役、status page の稼働率算出変更、週まとめ）
  - Flutter beta 3.52.0-0.1.pre（2026-12-12T01:12Z、Dart 3.15.0-235.1.beta、リリースノートなし）
- 週末（12/12〜12/14）は claude.com/changelog・Claude Code とも更新なし（changelog の最新エントリは 12/11、Claude Code の最新は 2.1.346）。
- 重複確認: backlog.md の候補・却下欄・過去テーマと照合済み。

---

## 新規候補

**なし。** 見送ったものと理由は下の「見送り」に書く。

---

## 既出の更新

### Claude Code 2.1.346（2026-12-11。GitHub Releases は 12/11 19:54 表示、年表示なし）
根拠: https://code.claude.com/docs/en/changelog 、 https://github.com/anthropics/claude-code/releases （tag v2.1.346）。以下の原文は WebFetch で取得した changelog の文面。

- **TOP1 `/code-review` + `/loop`**
  - "Fixed `/code-review` of a branch in a shallow clone reporting changes that the branch never made" → shallow clone（CI の `fetch-depth: 1` など）では 2.1.345 以前だと身に覚えのない変更が指摘される。デモ用リポジトリは通常の clone にする（リハーサルメモ。2.1.332 固定のデモにも当てはまると推測）。
  - "Fixed cloud and self-hosted sessions sometimes running an old message again after you press Stop, and Stop not ending a `/loop` that sets its own pace" → cloud / self-hosted が対象。ローカルのデモには関係ないと推測。メモのみ。
- **TOP3 許可確認との付き合い方**
  - "Changed auto mode to check Claude's edits to scripts that your `PreToolUse` and `PermissionRequest` hooks run" → auto mode では、hook が呼ぶスクリプトを Claude が書き換えるときも審査される。構成 3（hook を配る）に 1 行足せる。`PreSkillShellCommand` は列挙されていないので、対象かは不明（断定しない）。
  - "Fixed `cp` and `sed` asking for permission to edit files in skill, agent, command and `--plugin-dir` folders when they only read them" → skill フォルダのデモで、読み取りだけなのに確認が出る件が直った。デモは 2.1.346 以上が無難（推測）。
  - "Changed the sandbox on macOS and Linux to keep Claude Code's own program read-only" と、Linux の sandbox が `PATH` の先頭ではなくシステムの `bwrap` / `socat` を使う変更（"Changed (breaking)"）は、sandbox の 1 枚に入れるほどではない。周知か口頭補足まで。
  - "Changed `claude mcp get` to hide secret header and environment values, such as `Authorization` tokens; scripts that read them now get `[REDACTED]`" → MCP の 1 枚の脚注までに留める。
- **次点 VS Code（ターミナル読み取り + Fix / Resolve）**
  - "Windows: Fixed MCP servers added in a terminal missing in VS Code for the same folder, and the other way round"
  - "[VSCode] Changed a turn that a window reload interrupts to go on in the mode you sent it in, instead of in Manual"
  - "[VSCode] Fixed changes you make in VS Code's diff being dropped when you answer Yes in the terminal"、"[VSCode] Fixed Claude's edit missing from an open file, or lost at your next save, when you type in the file at the same time"
  - "[VSCode] Fixed session search not finding two-character Chinese, Japanese and Korean words in messages"
  - → デモは 2.1.346 以上が無難（推測）。点は変わらない。
- **Remote Control（保留）**: "Remote Control: Fixed messages that you type in a terminal being lost when the Claude app opens the same conversation again"、"Fixed each notification starting a turn that fails after your stored sign-in expires" → デモするなら 2.1.346 以上。
- **plugin 配布（保留）**: `claude plugin uninstall` / `/plugin` で、保存済みのオプションや秘密が消えていない可能性があるときに警告するようになった。`claude plugin validate --strict` が `bin/` のファイルで失敗しなくなった。
- **Skills over MCP（保留）**: "Fixed Claude not seeing changes to an MCP server's tools until it reconnects, when the server doesn't declare `tools.listChanged`"（skills と直接の関係は不明）。
- **周知向け（勉強会ネタではない）**
  - npm 12 で install script が飛ばされたとき、直し方のコマンドを表示し、`claude` が status 126 で終わるようになった。
  - `claude -p` の text / JSON 出力で、skill やカスタムコマンドのプロンプトを組み立てられないとき（シェルコマンドの失敗など）、終了コードが 0 ではなく 1 になった → 無人実行のスクリプトで終了コードを見ている人は挙動が変わる。
  - OpenTelemetry の span で、失敗したターンの status が error になった（"check dashboards and alerts that count it"）。
  - 長い会話で大きな `CLAUDE.md` を変えた後に "Prompt is too long" で失敗する不具合が直った。
  - `/cd` した先のフォルダの `AGENTS.md` を読まない不具合が直った。

### claude.com/changelog（12/11）
- **Dispatch in Claude Cowork が退役**（2026-12-11、https://claude.com/changelog/dispatch-is-now-retired ）。Dispatch のメッセージ送信はできなくなった。Dispatch で作った scheduled task も手元の PC では動かなくなった。メモリ・チャット・タスク一覧は、組織が許可していれば Claude Desktop の Settings > Desktop app からダウンロードできる。Pro / Max / Ultra なら private project にコピーもできる。原文は "The options stay for at least 30 days after your retirement notice appeared."。正確な期限は書かれていない（12/11 から 30 日なら 2027-01-10 ごろ。推測）。代わりとして、Cowork の cloud 版か Projects（beta）が案内されている。→ 社内で Dispatch を使っていた人への周知事項。勉強会ネタにはならない。
- **Claude status page の稼働率を成功リクエストの割合で出すようになった**（12/11、https://claude.com/changelog/status-page-uptime-from-requests 。本文は未取得、changelog 一覧の要約のみ）。API のモデル区分、claude.ai、Claude Code ごとに出す。ネタにならない。
- **Also shipped this week: December 7–11**（https://claude.com/changelog/also-shipped-december-7-2026 ）。Claude Code の新しい中身はない（`/workflows` の `p` での再開は前回レポートで見送り済み）。Desktop のコーディング会話でクリアした会話を戻せるようになった。管理者が sandbox の外で動くコマンドの追加を禁止できるようになった。そのほかは 3P デプロイ向け。

### 12/17 既定 ON と claude.ai/design の閉鎖（変化なし）
- **新しい Projects**: support 記事 18672918 は今も "starts turning on by default December 17, 2026"、"unless an Owner or Primary Owner keeps it off before then"。表示は "Updated over a week ago"。変化なし。
- **Claude Duet**: support 記事 17631495 は今も "If an owner doesn't make a selection, Claude Duet turns on for your organization on December 17."。network egress OFF の組織と trusted devices ON の組織は自動 ON の対象外。表示は "Updated this week"。変化なし。
- **claude.ai/design**: changelog の 12/1 付けエントリ（https://claude.com/changelog/claude-design-has-moved-into-claude ）は今も "The standalone site at claude.ai/design closes on December 14, 2026."。延期の記載はない。チャットとコメントは移行の対象外で、移せないものは所有者が 12/14 までに ZIP で落とす必要がある（"A move can't be undone, and the original becomes read-only."）。**今日が閉鎖日。** 閉鎖が実際に行われたかは確認していない。

### Flutter / Dart
- **beta 3.52.0-0.1.pre**（releases_linux.json で 2026-12-12T01:12:35Z、Dart 3.15.0（build 3.15.0-235.1.beta）。GitHub のタグは "11 Dec" 作成）。タグの説明は "[flutter-3.52-candidate.0] Sync engine.version ..." だけで、リリースノートはない。beta ブランチの CHANGELOG に 3.52 の節はない。breaking-changes の一覧にも 3.52 の項目はない（"Not yet released to stable" はコメントアウト）。3.51 は beta のまま stable にならず、beta が 3.52 に進んだ（3.51.0-0.3.pre の次）。→ 中身が出るまで候補にしない。TOP2 に影響なし。
- **stable は 3.50.3 のまま**（2026-12-10T23:52Z、Dart 3.14.3）。前回から変化なし。

### GitHub / Backlog / その他
- **gh**: 最新は v2.107.0（12/10）のまま。期間中のリリースはない。`gh event listen` の状況は変わらず。
- **GitHub MCP Server**: 最新は v2.3.0（11/24）のまま。
- **Backlog MCP Server**: 最新は v0.24.3（12/10）のまま（依存更新と MCPB manifest の同期のみ）。
- **runner-images**: Announcement の最新は #15456（12/3）のまま。
- **Gemini CLI**: stable の最新は v0.73.0（12/8）。期間中は v0.75.0 の nightly だけ。

---

## 見送り（候補にしていない）

| 項目 | 理由 | 参考スコア |
|---|---|---|
| Claude Code の OpenTelemetry 監視（2.1.346 で span に `error.type`・ツール名、`OTEL_LOG_SYSTEM_PROMPTS` 追加） | 監視の機能自体は既存。参加者の大半は collector もダッシュボードも持っておらず、前提の説明で時間が切れる。追加点も細かい | 4/1/2/2=9 |
| `sandbox.allowNewRepositories`（macOS） | macOS の sandbox 利用者だけが対象。sandbox は既定 OFF。TOP3 の sandbox の 1 枚とも重なる | 4/1/3/2=10 |
| Dispatch の退役 | 終了告知でネタにならない。周知事項に回す | - |
| Flutter beta 3.52.0-0.1.pre | リリースノートも breaking changes もなく、話せる中身がない | - |
| **Gemini agent と minis（Google Workspace）** | **対象期間外**（12/9 の発表。前回までは Google 系のホストに届かず拾えていなかった）。一次情報（workspace.google.com の blog）は ENOTFOUND で取れず、根拠は検索結果の要約と二次情報だけ。検索要約によると、最初は新規のセルフサービスの Business Standard / Plus 顧客から始まり、既存の対象プランには "over the coming weeks" で広がる。対象プランは情報源によって食い違う。社内の公式 AI は Gemini なので、一次情報が読めて社内のテナントに届いていれば、次回以降に候補として出し直す価値がある（推測。一次情報が取れれば 15 前後、二次情報だけだと減点ルールで 12 前後） | 二次情報だけ: 4/3/3/2=12（減点済み） |

- Gemini agent の根拠（未検証）:
  - 一次情報。取得失敗: https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace
  - 未取得: https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion
  - 二次情報: https://9to5google.com/2026/12/09/gemini-agent-google-workspace/ 、 https://helentech.jp/news-google-workspace-adds-gemini-agent-minis-94641/

---

## 取得できなかった URL
- https://workspaceupdates.googleblog.com/ （ENOTFOUND。前回から継続）
- https://github.blog/changelog/ （ENOTFOUND。前回から継続。GitHub の 12/11〜12/14 の changelog は未確認）
- https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace （ENOTFOUND）
- 次の 2 つは、ENOTFOUND が続いたので試していない: https://blog.google/ 系、https://docs.cloud.google.com/release-notes （前回 ENOTFOUND）

## 一部だけ確認したもの・未確認
- code.claude.com/docs/en/changelog は先頭 100,000 文字だけ読んだ（2.1.346 の全文はこの範囲に収まっている）。GitHub Releases の一覧は v2.1.346 の途中で "Read more" で切れていた。原文は docs の changelog 側で確認した。
- Flutter 3.50.3 の CHANGELOG の箇条は WebFetch の要約で、途中で切れていた（前回確認分と同じ内容）。
- status page の稼働率変更のエントリは本文を開いていない。
- 2.1.346 の auto mode の hook スクリプト審査が `PreSkillShellCommand` にも及ぶか（列挙されていないので不明）。
- claude.ai/design が 12/14 に実際に閉じたか。
- support.claude.com のリリースノートは、前回 claude.com/changelog へ 302 で転送されていたので、今回は claude.com/changelog だけで確認した。
- 今回も、すべての Read / WebFetch / WebSearch で PostToolUse hook のエラーが出た（`/root/.claude/hooks/wf-collector.py` が見つからない、`base64: invalid input`）。調査には影響していない。
