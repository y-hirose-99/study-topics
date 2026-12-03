# practitioner メモ 2026-12-03（JST）

- 対象: reports/2026-12-02.md（12/2 朝）以降
- 結論: **新規候補はなし**。既出の更新は 1 件（Backlog MCP Server v0.24.1）と周知向けの事実確認 2 件。
- 確認した範囲（12/2 朝以降の新リリースの有無）
  - Claude Code changelog: 最新は 2.1.334（12/1）のまま。2.1.335 以降なし（先頭 10 万字で確認）
  - Claude support リリースノート: 最新は 12/1（Apple Watch / monthly recap）のまま
  - gh: v2.106.0（11/25）のまま / GitHub MCP Server: v2.3.0（11/24）のまま
  - claude-code-action: v1.0.292（12/1、ノート空）のまま
  - **Backlog MCP Server: v0.24.1（12/2）が出た** → 既出の更新へ
  - Flutter: stable は 3.50.1 のまま。beta タグ 3.51.0-0.3.pre（12/2）が追加
  - actions/runner-images: 12/1〜12/2 に起票された issue は #15441 / #15448 の 2 件で、どちらも Announcement ではない
  - Gemini / Google Workspace: 検索では 12 月の発表は見つからない（最新は 11/10 の Gemini in Gmail 拡大）。公式ブログは ENOTFOUND

---

## 新規候補

なし。

（実務寄りの定番 Tips を埋め合わせで出すことも考えたが、新しさ 1〜2 で 13 点を超えない見込み。backlog に既に予備枠〔Backlog MCP 最小構成〕があるので、新規は出さない。）

---

## 既出の更新

### U1. Backlog MCP Server を Claude に繋ぐ最小構成と toolset の絞り方（backlog 14 点・保留）— v0.24.1（12/2）で `get_issue_context` 追加

- **一次情報で確認できた事実**
  - v0.24.1 が 12/2 に公開（Releases で "Latest"）。中身は PR #304 と #305 の 2 件だけ。
  - PR #304（12/2 マージ）: `get_issue_context` を追加した。説明は "a read-only tool for questions about an issue's status or blockers"。課題本体、最新のコメント 5 件、関連課題を最大 10 件、ソースへのリンクを 1 回で返す。本文のないコメントは、短い変更履歴として残る。情報の付け足しに失敗した場合は、「関連が 0 件」とは区別して報告する。当初は `EXPERIMENTAL_ISSUE_CONTEXT=true` と issue toolset の両方が必要だった。
  - PR #305（12/2 マージ）: "Remove the experimental environment variable for get_issue_context"。コミットのタイトルは "feat: include get_issue_context in the default issue toolset"。issue toolset を外していれば、このツールも出ない。
- **食い違い・未確認**
  - Releases の本文は #304 を "opt-in" と書いているが、同じリリースに入った #305 で環境変数のフラグは消えている。**v0.24.1 では issue toolset を有効にしていれば使える**と読める。ただし、実機では未確認。
  - main の README には、12/3 の時点で `get_issue_context` が載っていない（issue toolset の一覧にない）。docs の更新が追いついていない。
- **候補への効き（推測を含む）**
  - 「最小構成と toolset の絞り方」の話と相性がよい。issue toolset だけを有効にして、「この課題、何で止まってる？」と聞くと、1 回のツール呼び出しで課題・コメント・関連課題がまとまって返る。デモの見せ場になる（推測）。
  - 新しさは 1 → 3 に上げてよいと考える（12/2 の新ツール。ただし製品の初版は 2025-04 で、追加は 1 ツールだけ）。
  - **15 分構成案（更新版）**
    1. （4 分）Backlog MCP Server の最小構成（API キー、`ENABLE_TOOLSETS` で toolset を絞る理由。既定は all）
    2. （7 分）デモ: `ENABLE_TOOLSETS=issue` だけで起動し、Claude に「課題 XXX-123 が止まっている理由を、コメントと関連課題から要約して」と聞く。`get_issue_context` が 1 回で呼ばれる様子と、出典リンク付きの回答を見せる
    3. （4 分）注意点: API キーの権限と社内許可、read-only のツールだけで使う運用、v0.24.0 の document 本文置換（`update_document_content`）は書き込み系なので toolset で外す
  - **30 分以内のデモ準備**: 可（推測）。前提は 2 つ。Backlog の API キー発行が社内で許可されていること、デモ用の課題にコメントと関連課題が数件あること。v0.24.1 を `npx` か Docker で起動し、Claude Code（または Claude Desktop）に登録する。リハーサルで `get_issue_context` がツール一覧に出るかを最初に確認する（README に載っていないため）。
  - **自己採点（参考）**: 新しさ 3 / 実務への効き 4（Backlog は社内の主要ツール）/ 15 分 4 / デモ映え 4 = **15**（前回 14 = 1/5/4/4。実務への効きは、使う人が限られる API キー前提を考えて 4 に下げた）
- **根拠 URL**
  - https://github.com/nulab/backlog-mcp-server/releases （v0.24.1、12/2）
  - https://github.com/nulab/backlog-mcp-server/pull/304
  - https://github.com/nulab/backlog-mcp-server/pull/305
  - https://github.com/nulab/backlog-mcp-server/compare/v0.24.0...v0.24.1 （4 コミット。diff は表示がタイムアウトし、ファイル単位では未確認）
  - https://raw.githubusercontent.com/nulab/backlog-mcp-server/main/README.md （`get_issue_context` の記載なし、`ENABLE_TOOLSETS` / `--enable-toolsets`、既定は all）

### その他（候補の点は変わらない）

- **Flutter 3.50 移行（TOP2）/ SwiftPM 移行（保留）**: 3.51.0-0.3.pre のタグが 12/2 に付いた。beta ブランチの CHANGELOG に 3.51 の項目はなく、中身は確認できない。stable は 3.50.1 のまま。点への影響なし。
- **CocoaPods trunk の read-only（周知事項）**: CocoaPods/Specs の master には、**12/2 付けで新しい Pod の追加コミット（"[Add] HyperSDK 2.2.10.1" など）が少なくとも 4 件**ある。12/2 の時点では、まだ read-only に切り替わっていないように見える（タイムゾーンの差の可能性もある。推測）。12/2 のレポートの「切り替わったことはまだ確認できていない」を継続する。SwiftPM 移行候補の冒頭 1 枚で「12/2 に止まった」と断定しない。
- `/code-review`・許可確認・VS Code 拡張・cloud scheduled task: 2.1.334 以降のリリースがないので更新なし。
- GitHub Actions ランナーイメージ: 新しい Announcement なし。
- Skills over MCP / Dependabot（GitHub MCP v2.3.0）/ `gh event listen`（gh v2.106.0）/ Computer use / Projects: 更新なし。

---

## 取得できなかった URL

- https://workspaceupdates.googleblog.com/ — ENOTFOUND（許可リスト外と推測）。Gemini / Workspace の 12 月の更新は確認できない
- 前回までに ENOTFOUND で、今回は試していないもの: github.blog / docs.github.com、docs.cloud.google.com、blog.cocoapods.org、nulab.com / developer.nulab.com、modelcontextprotocol.io、flutter.dev、firebase.google.com、workspace.google.com / support.google.com
- 部分取得:
  - https://code.claude.com/docs/en/changelog （先頭 10 万字。2.1.334 より新しい版はこの範囲になかった）
  - https://raw.githubusercontent.com/flutter/flutter/stable/CHANGELOG.md / beta/CHANGELOG.md （先頭 10 万字）
  - https://github.com/nulab/backlog-mcp-server/compare/v0.24.0...v0.24.1 （diff の表示がタイムアウト）
- 備考: 今回も PostToolUse フックのエラー（`/root/.claude/hooks/wf-collector.py` がない、`base64: invalid input`）が毎回出た。調査には影響していない。
