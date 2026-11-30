# trend-scout 調査メモ 2026-11-30（JST）

- 対象期間: 前回レポート（2026-11-27 JST）以降〜2026-11-30
- 前提として読んだもの: CLAUDE.md / backlog.md / reports/2026-11-27.md

## 結論: 新ネタなし

対象期間（11/27〜11/30）に、一次情報で確認できて 1 枠（15〜20 分）を任せられる新しいリリースはなかった。無理に候補を埋めず、既出候補の更新と参考情報だけを書く。

- 期間内の一次情報リリースで見つかったのは次の 2 つだけ（どちらも候補にしない。理由は「参考」欄）
  - Next.js v16.5.0-rc.0（11/28、pre-release）
  - Dart SDK 3.15.0-xxx.dev の dev タグ（11/27〜11/30、毎日出ているもの）
- Claude Code / Flutter / gh / Claude アプリのリリースノート / Anthropic news / claude-code-action / Gemini CLI / Vite / firebase-tools には、11/27 以降の新しいリリースがない

---

## 既出の更新

| 対象 | 確認結果（2026-11-30 時点） | 根拠 URL（取得できたか） |
|---|---|---|
| Claude Code changelog | **2.1.332（11/25）が最新のまま。** 2.1.333 以降はまだない（changelog の先頭 10 万字を確認。最新版は先頭にあるので見落としはないと判断） | https://code.claude.com/docs/en/changelog （取得できた） |
| managed `extraKnownMarketplaces` の自動更新 | **まだ入っていない。** 載っているのは 2.1.331 の告知「on or after November 30, 2026 のリリースで既定で自動更新になる。外すには `"autoUpdate": false`」だけ。11/30 以降の新バージョンが出ていないので、変更はまだ反映されていない。次のリリースで入る可能性がある（推測）。周知の扱いは前回のまま（急ぎ）でよい | 同上 |
| Flutter stable / beta | **新しいタグなし。** stable 3.50.1（11/19）、beta 3.51.0-0.2.pre（11/18）のまま | https://github.com/flutter/flutter/tags （取得できた） |
| gh CLI | **新しいリリースなし。** v2.106.0（11/25）が最新のまま。`gh event` は v2.105.0 と同じく preview | https://github.com/cli/cli/releases （取得できた） |
| CocoaPods trunk read-only（12/2） | **新しい告知なし。** blog.cocoapods.org は ENOTFOUND。代わりに GitHub 上のブログリポジトリを確認した。最新コミットは 11/2 の "Update dates"（7185b3b）で、試験停止の期間を「11/1-7」から「11/2-6」に変えただけ。**本番の read-only 化の日付 December 2nd 2026 は変わっていない。** 12/2 まであと 2 日 | https://github.com/CocoaPods/blog.cocoapods.org/commits/master （取得できた）<br>https://github.com/CocoaPods/blog.cocoapods.org/commit/7185b3b （取得できた） |
| Skills over MCP（GitHub MCP Server） | 前回は v2.2.0（11/16）までを確認していた。**v2.3.0（11/24）** が出ているが、skills の変更はない。中身は、セキュリティアラート（Dependabot / code scanning / secret scanning）を更新するツールの追加、Swift の advisory 対応、実験的な PR artifact ツール。点数を変える材料にはならない | https://github.com/github/github-mcp-server/releases （取得できた。ページに年の表示なし） |
| claude-code-action | v1.0.290（11/25）が最新のまま | https://github.com/anthropics/claude-code-action/releases （取得できた） |
| Vite | v8.4.0（11/26）が最新のまま（11/27 に却下済み） | https://github.com/vitejs/vite/releases （取得できた） |
| Firebase CLI | v15.37.0（11/19）が最新のまま（11/25 に却下済み） | https://github.com/firebase/firebase-tools/releases （取得できた） |
| Claude アプリのリリースノート | 11/21〜11/30 の範囲は 11/24 の 3 件だけ（11/27 以降は 0 件）。下の「参考」を参照 | https://support.claude.com/en/articles/12138966-release-notes.md （取得できた） |

---

## 参考（候補にしないもの）

### R1. Next.js v16.5.0-rc.0（11/28、pre-release）
- 概要: Turbopack の `turbopackMinifyBeforeChunking` が既定で有効になる。`next upgrade --ci` で CI 上のアップグレードを準備する作業が入っている（リリースノートに「model と effort を尋ねる」「CI 用のシークレットを登録する」「handoff ファイルを書く」とあり、AI エージェントでアップグレードする仕組みらしい。推測）。`@next/mcp` は private 扱いになった。
- 根拠: https://github.com/vercel/next.js/releases?q=rc&expanded=true （取得できた。ページに年の表示なし）
- 見送る理由: RC で stable ではない。`next upgrade --ci` は公式ドキュメントでの説明を確認していない。Web だけの話で、社内で Next.js を使っているかもわからない。stable が出て docs が揃い、社内 Web で Next.js を使っているなら再評価できる。
- 仮の採点: 新しさ 5 / 実務への効き 2 / 15 分 2 / デモ映え 2 = 11

### R2. Claude「Send files to connected apps and save files from them」（beta、11/24）
- 概要: Claude から接続済みアプリにファイルを送ったり、アプリからファイルを保存したりできる。Pro / Max / Ultra に順次展開。Team / Enterprise は Owner が有効にした場合だけ使える。
- 根拠: https://support.claude.com/en/articles/12138966-release-notes.md （取得できた。11/24 の項目）
- 見送る理由: 公開日は対象期間の前（11/24）。中身はリリースノートの 1 行しか確認できておらず、どのアプリに対応しているか（Google Workspace 系が入るか）も未確認。Computer use と同じく Owner 次第の機能。前回のレポートは同じ日の Monthly recap と artifact のアプリ化には触れていたが、この項目には触れていなかったので記録しておく。
- 仮の採点: 新しさ 4 / 実務への効き 2 / 15 分 2 / デモ映え 2 = 10（Owner が有効にし、対応アプリに Google Drive が入れば上がる。推測）

### R3. Dart SDK 3.15.0-xxx.dev タグ（11/27〜11/30）
- dev チャンネルの毎日のタグ。リリースノートがなく、勉強会ネタにならない。
- 根拠: https://github.com/dart-lang/sdk/tags （取得できた）

### R4. Gemini CLI v0.71.0 / v0.71.1（11/24）
- 対象期間の前。中身は PowerShell の解析を非同期にしたことと、a2a-server の認証修正。小さな更新で、Gemini CLI は 11/24 に却下済み。
- 根拠: https://github.com/google-gemini/gemini-cli/releases （取得できた）

---

## 取得できなかった URL

DNS 解決エラー（ENOTFOUND）。セッションのネットワーク許可リストに入っていないためと推測。
- https://blog.cocoapods.org/ （代わりに GitHub の CocoaPods/blog.cocoapods.org リポジトリで確認した）
- https://docs.cloud.google.com/release-notes （https://cloud.google.com/release-notes は 301 でここへ転送される。GCP の 11/27〜11/30 のリリースノートは確認できていない）

前回までに ENOTFOUND で、今回は試していないもの: github.blog / nulab.com / modelcontextprotocol.io / workspaceupdates.googleblog.com / workspace.google.com / support.google.com

## 調査上の注意
- 検索結果に出た 2 次情報（まとめサイト、AI ランキング記事など）は根拠にしていない。
- PostToolUse フックのエラー（`/root/.claude/hooks/wf-collector.py` が見つからない、`base64: invalid input`）が毎回出たが、調査には影響していない。
