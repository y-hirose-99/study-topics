# practitioner 調査メモ 2026-12-24（JST）

- 対象: 前回レポート（reports/2026-12-23.md、12/23 JST 朝）の後に出た、または気付いたもの
- 方針: 「明日から業務で試せるか」を優先した。backlog の候補・却下欄と過去テーマには重ねない
- **結論: 新規候補はなし。** 無理に埋めていない。一次情報で動いたのは次の 2 つだけで、どちらも既出候補の更新として扱う。
  - Claude Code 2.1.357（12/23）。ノートは "Bug fixes and reliability improvements" の 1 行だけ
  - Backlog MCP Server v0.26.0（12/23）。`get_pull_request_diff` が追加された
- 変化なし（今回取得して確認）: Flutter stable 3.50.4 / beta 3.52.0-0.2.pre、gh v2.108.0、GitHub MCP Server v2.4.2、Firebase CLI v16.0.1、claude.com/changelog（最新は 12/22 の Projects 間メッセージ）

---

## 新規候補

なし。

---

## 既出候補の更新

### Backlog MCP Server を Claude に繋ぐ最小構成（保留 16、社内許可待ち）— v0.26.0（12/23）
- PR #320（12/23 merge）で git toolset に `get_pull_request_diff` が追加された。Backlog Git のプルリクエスト番号を渡すと、変更ファイルと unified diff を返す。
  - PR の説明では read-only のツール。
  - 応答サイズの上限で 1 ページが切り詰められても、ファイルの境目は崩さない。1 ファイルだけで大きすぎる patch には `patchOmitted` が付く。続きは offset で取る（README に英語と日本語で説明あり）。
  - 具体的な引数名と上限サイズは PR ページからは確認できなかった。
- README によると、toolset は既定で全部有効（"This is also the default behavior."）。git toolset には `add_pull_request` / `update_pull_request` / `add_pull_request_comment` などの書き込み系も入っている。read-only モードの記載はない。これまでのメモ（書き込みはクライアント側の deny で抑える）を変える必要はない。
- 実務への効き: 社内のコードが Backlog Git にもあるなら、「Backlog の PR 番号を渡して Claude に diff を読ませ、レビューコメントの下書きを作らせる」1 手を構成に足せる。社内のメインは GitHub なので、Backlog Git を使っている人は少ないと推測する。社内で使っていなければ構成には足さない。
- 点は動かさない（API キーと外部 MCP の社内許可が前提のままのため）。Backlog Git の利用者がいれば実務 +1 の可能性（推測）。
- デモに入れる場合の案（推測、リハーサル未実施）: 練習用プロジェクトの Backlog Git に小さな PR を作る → Claude Code で「PR #1 の diff を読んで、気になる点を 3 つ。コメントはまだ投稿しないで」と頼む → `mcp__backlog__add_pull_request_comment` を deny にしておき、投稿しようとしたら止まるのを見せる（deny が効くかはリハーサルで確認。backlog の 12/4 メモどおり、`_` を含むツール名は打ち間違えても警告が出ない）。
- 懸念: TOP2 `/code-review`（GitHub 前提）と目的が重なる。同じ回に出すなら「Backlog Git の人向けの補足 1 枚」まで。
- 根拠:
  - https://github.com/nulab/backlog-mcp-server/releases （v0.26.0、12/23）
  - https://github.com/nulab/backlog-mcp-server/pull/320
  - https://github.com/nulab/backlog-mcp-server/blob/main/README.md （toolset 一覧、既定は all、git toolset の 11 ツール）

### TOP2 `/code-review` / TOP3 許可確認 / 次点 VS Code — 変化なし
- 2.1.357（12/23）のノートは "Bug fixes and reliability improvements" だけ（GitHub Releases と docs changelog の両方で確認）。デモの版（TOP2 は 2.1.352 固定、VS Code は 2.1.354 以上推奨）は変えない。
- 根拠: https://github.com/anthropics/claude-code/releases 、 https://code.claude.com/docs/en/changelog

### TOP1 Flutter 3.50 — 変化なし
- stable は 3.50.4（2026-12-21T22:22Z）、beta は 3.52.0-0.2.pre（12/19）のまま。
- 根拠: https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json

### GitHub Actions ランナーイメージ（次点・条件付き 15）— 新しい Announcement なし
- 12/21〜12/23 に作られた issue で Announcement ラベルが付いているのは #15566（Closed、追跡しない）だけ。ほかは不具合報告（#15583 Ubuntu 26.04 で rootless コンテナが egress proxy 越しに GitHub API に届かない、#15571 Ubuntu ジョブの開始が約 5 秒遅い、など）。どれも構成には足さない。
- 根拠: https://github.com/actions/runner-images/issues?q=is%3Aissue+sort%3Acreated-desc

### その他の保留 — 変化なし
- gh v2.108.0（12/16）が最新。`gh event listen` の保留、期限付きトークンの保留に動きはない。
- GitHub MCP Server v2.4.2（12/22）が最新。Dependabot 棚卸しのメモは前回のまま。
- Firebase CLI v16.0.1（12/17）が最新。
- 根拠: https://github.com/cli/cli/releases 、 https://github.com/github/github-mcp-server/releases 、 https://github.com/firebase/firebase-tools/releases

---

## 見送り（候補にしない）

- **Better time estimates in Opus 5.6 / Sonnet 5.6（claude.com/changelog、12/21）**: 原文は "It's on for the Claude API and cloud platforms." で、API が system prompt に短い注記を足す仕組み。Claude Code やアプリについては書かれていない。設定項目もなく、デモにならない。前回レポートの対象期間内の項目でもある。
- **Backlog の料金プラン改定（2027-01-01 から新プラン、既存ユーザーは 1/1 以降の最初の更新日に移行）**: 根拠は二次情報（@IT の記事、2026-07-24）と検索結果の要約だけで、nulab.com の一次情報は読んでいない。発表は 6/17 で新しくもなく、エンジニア向けの勉強会ネタでもない。契約担当への確認事項にとどめる（推測。社内の契約プランは不明）。
- Claude Code 2.1.357 単独: 中身が公開されていない。

---

## 取得できなかった URL / 一部だけ取得
- 期待した情報が取れなかった: https://github.com/flutter/flutter/releases （GitHub Releases は 2024-01 の 3.19 beta で止まっていて、最近の版はない。代わりに releases_linux.json で確認した）
- 一部だけ取得（必要な部分は取得済み）: https://code.claude.com/docs/en/changelog （先頭 100,000 文字。2.1.357 の節は取得済み）、 https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json （先頭 100,000 文字）
- 今回は試していない（以前から ENOTFOUND が続いているため）: workspaceupdates.googleblog.com、blog.google、github.blog、code.visualstudio.com、devblogs.microsoft.com、docs.github.com、firebase.google.com、nulab.com の個別記事
- 補足: 毎回のツール呼び出しで PostToolUse フックのエラーが出た（`/root/.claude/hooks/wf-collector.py` が見つからない、`base64: invalid input`）。調査には影響していない。
