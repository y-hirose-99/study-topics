# trend-scout 調査メモ 2026-12-24（JST）

- 対象期間: 前回レポート（reports/2026-12-23.md、12/23 JST 朝）の後、概ね 12/23〜12/24
- 結論: **目立った新ネタなし（新規候補 0 件）**。一次情報で新しく出たのは次のとおり。
  - Claude Code 2.1.357（12/23、ノートは "Bug fixes and reliability improvements" の 1 行だけ）
  - Backlog MCP Server v0.26.0（12/23、`get_pull_request_diff` 追加）
  - Next.js v16.6.0-canary.32〜34（12/23、すべて pre-release）
- claude.com/changelog と anthropic.com/news は、12/22 の「Projects can now message each other」より新しい項目がない（前回レポートで見送り済み）。

---

## 新規候補

なし。

検討したが候補にしなかったもの:
- **Next.js v16.6.0-canary.32〜34（12/23）**: canary（pre-release）。前回と同じく対象外。
  - https://github.com/vercel/next.js/releases
- **Vite v8.4.5（12/21）/ plugin-legacy 8.2.7 ほか（12/22）**: パッチ版。Vite 8.4 は 11/27 に却下済み（社内 Web が Vite 8 なら「8.4 へ上げるときの確認点」で出し直し可、の条件は変わらない）。中身は読んでいない。
  - https://github.com/vitejs/vite/releases
- **Gemini CLI**: 最新の stable は v0.74.1（12/17）、12/18 以降は nightly のみ。新しい告知なし。却下済み（11/24）の状況も変わらない。
  - https://github.com/google-gemini/gemini-cli/releases
- **GitHub Actions ランナーイメージ**: 12/22〜12/24 に作成された Announcement ラベルの issue はない（最新の告知は #15557 12/18、#15552 12/17 のまま）。
  - https://github.com/actions/runner-images/issues
- **VS Code**: 1.151.1（12/19）のまま。
  - https://github.com/microsoft/vscode/releases
- **GCP**: Web 検索で見つかったリリースノートは 12/15 付けが最新のまま（docs.cloud.google.com は直接取得していない。前回 ENOTFOUND）。

---

## 既出候補の更新

- **Claude Code 2.1.357（12/23）**: GitHub Releases・docs changelog どちらもノートは "Bug fixes and reliability improvements" の 1 行だけ。2.1.358 以降はまだない。TOP2（`/code-review`、2.1.352 固定）、TOP3（許可確認）、次点（VS Code）、Remote Control、`/doctor prompt-audit` の候補に影響する記載はない。
  - https://github.com/anthropics/claude-code/releases
  - https://code.claude.com/docs/en/changelog
- **Flutter**: stable 3.50.4（2026-12-21T22:22Z、Dart 3.14.4）、beta 3.52.0-0.2.pre（12/19）のまま。TOP1 に変化なし。
  - https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json
- **Backlog MCP Server v0.26.0（12/23）** — 保留「Backlog MCP Server を Claude に繋ぐ最小構成と toolset の絞り方」（16）に関係:
  - `get_pull_request_diff` 追加（PR #320、12/23 merge、commit f800588）。Backlog の Git プルリクエスト番号を指定して、変更ファイルと unified diff を返す。PR 説明に "read-only Git tool" とある。
  - `git` toolset に属する（README に記載）。toolset の既定は `all` なので、絞っていなければ有効になる。
  - 応答サイズに上限（response budget）があり、超えたらページ送り（offset）。1 ファイルが大きすぎるとパッチを省き `patchOmitted` を付ける。数値の上限は書かれていない。
  - そのほか backlog-js 1.2.1 への更新（#319）、依存更新（#317）。
  - 点への影響: 社内のコードは GitHub にあるので、Backlog Git を使っている人は少ないと推測する。点は変わらない見込み。Backlog Git を使うチームがあれば「Backlog の PR を Claude にレビューさせる」デモが 1 本増える（推測）。toolset を絞る話（`--enable-toolsets` で `git` を外す／入れる）の具体例にも使える。
  - https://github.com/nulab/backlog-mcp-server/releases/tag/v0.26.0
  - https://github.com/nulab/backlog-mcp-server/pull/320
  - https://github.com/nulab/backlog-mcp-server
- **GitHub MCP Server**: v2.4.2（12/22）のまま。新しいリリースなし。
  - https://github.com/github/github-mcp-server/releases
- **gh CLI**: v2.108.0（12/16）のまま。`gh event listen` は preview のまま。
  - https://github.com/cli/cli/releases
- **Firebase CLI**: v16.0.1（12/17）のまま。
  - https://github.com/firebase/firebase-tools/releases
- **Gemini agent と minis**: 一次情報の新しい取得はなし（workspace 系は試していない。前回まで ENOTFOUND）。点は変わらない。

---

## 取得できなかった URL

- リダイレクト（本文は取得せず）:
  - https://support.claude.com/en/articles/12138966-release-notes → https://claude.com/changelog に 302（リダイレクト先は取得済み）
- 一部だけ取得（該当部分は取得済み）:
  - https://code.claude.com/docs/en/changelog （先頭 100,000 文字。2.1.356・2.1.357 の節は取得済み）
  - https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json （先頭 100,000 文字。最新の版は取得済み）
- 参考にならなかったもの: https://raw.githubusercontent.com/dart-lang/sdk/main/CHANGELOG.md （main ブランチは 3.14.0 / 3.15.0 が "Unreleased" のままで、3.14.x のパッチは載っていない）
- 前回まで ENOTFOUND が続いているため今回は試していない: workspaceupdates.googleblog.com、blog.google、vercel.com、docs.cloud.google.com、github.blog、code.visualstudio.com、devblogs.microsoft.com、docs.github.com、dart.dev、firebase.google.com
