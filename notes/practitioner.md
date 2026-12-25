# practitioner 調査メモ 2026-12-25（JST）

- 対象: 前回レポート（reports/2026-12-24.md、12/24 JST 朝）の後に出た、または気付いたもの
- 方針: 「明日から業務で試せるか」を優先した。backlog の候補・却下欄と過去テーマには重ねない
- **結論: 新規候補はなし。** 無理に埋めていない。一次情報で動いたのは次の 2 つだけで、どちらも既出候補の更新として扱う（どちらも点は動かさない）。
  - Claude Code 2.1.358（12/24）。Windows の auto mode で、Git Bash の対象が書かれていない `rm` を審査するようになった 1 行だけ
  - Backlog MCP Server v0.26.1（12/24）。組み込みの全ツールに表示用タイトルが付いた（PR #321）
- 変化なし（今回取得して確認）: claude.com/changelog（最新は 12/22 の Projects 間メッセージ）、Flutter stable 3.50.4 / beta 3.52.0-0.2.pre、gh v2.108.0、GitHub MCP Server v2.4.2、Firebase CLI v16.0.1、runner-images の Announcement（最新は 12/18 の #15557。#15456 macOS 15 非推奨は 12/22 に Closed、理由は未確認）

---

## 新規候補

なし。

---

## 既出候補の更新

### TOP3（12/25 の回から 15）許可確認との付き合い方 — 2.1.358（12/24）
- 原文: "Windows: Improved auto mode to check an `rm` in Git Bash whose target isn't written out, such as `cd out && rm -rf *`, instead of asking or refusing"（GitHub Releases と docs changelog の両方で同じ文言、docs の日付は December 24, 2026）。
- 影響: Windows + Git Bash + auto mode の組み合わせだけ。以前は確認を求めるか拒否していたものを、auto mode が中身を審査して判断するようになった。
- 構成には足さない。想定問答 1 行にとどめる（「Windows で `cd out && rm -rf *` が以前は止まっていたのが通るようになったのは 2.1.358 から」）。auto mode の審査で通ることと deny ルールは別物なので、deny のデモには影響しない（推測）。
- 既存メモどおり、deny デモに `rm -rf` 系は使わない。点は動かさない。
- 根拠:
  - https://github.com/anthropics/claude-code/releases （v2.1.358）
  - https://code.claude.com/docs/en/changelog （2.1.358 / 2.1.357 の節を取得）

### TOP2 `/code-review` / 次点 VS Code — 変化なし
- 2.1.358 は Windows の auto mode の 1 行だけで、`/code-review`・`/loop`・VS Code 拡張には触れていない。デモの版（TOP2 は 2.1.352 固定、VS Code は 2.1.354 以上推奨）は変えない。

### Backlog MCP Server を Claude に繋ぐ最小構成（保留 16、社内許可待ち）— v0.26.1（12/24）
- PR #321（12/24 merge、commit 7167ebe）: 組み込み 70 ツールすべてに、人が読むための `title` を付けた。PR では変更前後の `tools/list` を比べて「title フィールドだけが変わった」と書かれている。
- ツール名は変わっていない → 既存メモの deny ルール（`mcp__backlog__add_pull_request_comment` など）はそのまま使える。
- Claude Code の許可確認画面やツール一覧にこのタイトルが出るかは PR に書かれていない（推測: 出るなら、デモで許可確認の画面が読みやすくなる程度）。スクショを撮るなら v0.26.1 以上で撮る、だけのメモ。
- タイトルの具体的な文字列（日本語か英語か）は PR ページから確認できなかった。
- 点は動かさない（保留の理由は社内許可待ちのまま）。
- 根拠:
  - https://github.com/nulab/backlog-mcp-server/releases （v0.26.1、12/24）
  - https://github.com/nulab/backlog-mcp-server/pull/321

### TOP1 Flutter 3.50 — 変化なし
- stable は 3.50.4（2026-12-21T22:22Z）、beta は 3.52.0-0.2.pre（2026-12-19）のまま。
- 根拠: https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json

### その他の保留 — 変化なし
- gh v2.108.0（12/16）が最新。`gh event listen` は preview のまま、期限付きトークンの保留も動きなし。
- GitHub MCP Server v2.4.2（12/22）が最新。
- Firebase CLI v16.0.1（12/17）が最新。
- runner-images: 新しい Announcement なし。#15456（macOS 15 非推奨 2027-08-02 / 廃止 2027-11-29）が 12/22 に Closed になっている。Close の理由（予定撤回か、単に告知完了か）は一覧ページからは読めていない。次点「ランナーイメージ」の 12/4 メモ（1 行補足）を使う前に issue 本体の確認が必要。
- 根拠: https://github.com/cli/cli/releases 、 https://github.com/github/github-mcp-server/releases 、 https://github.com/firebase/firebase-tools/releases 、 https://github.com/actions/runner-images/issues?q=is%3Aissue+label%3AAnnouncement+sort%3Acreated-desc

---

## 見送り（候補にしない）

- **Claude Code 2.1.358 単独**: Windows + Git Bash + auto mode に限った 1 行で、15 分にならない。
- **Backlog MCP v0.26.1 単独**: 表示用タイトルの追加だけで、使い方は変わらない。
- 検索（Android Studio / Gemini in Android Studio / Flutter 周辺）で 12/24 以降の一次情報は見つからなかった。出てきたのは 2025〜2026 年前半の記事だけ。

---

## 取得できなかった URL / 一部だけ取得
- 一部だけ取得（必要な部分は取得済み）: https://code.claude.com/docs/en/changelog （先頭 100,000 文字）、 https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json （先頭 100,000 文字）
- 今回は試していない（以前から ENOTFOUND が続いているため）: workspaceupdates.googleblog.com、blog.google、github.blog、code.visualstudio.com、devblogs.microsoft.com、docs.github.com、firebase.google.com、nulab.com の個別記事
- 未確認: runner-images #15456 が Close になった理由（issue 本体は開いていない）
- 補足: 毎回のツール呼び出しで PostToolUse フックのエラーが出た（`/root/.claude/hooks/wf-collector.py` が見つからない、`base64: invalid input`）。調査には影響していない。
