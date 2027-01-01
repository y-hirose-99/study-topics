# practitioner 調査メモ（2027-01-01 09:10 JST 実行）

- 対象期間: reports/2026-12-31.md（12/31 朝 JST）の後から今回まで（実質 12/31〜1/1）
- 観点: 社内（Flutter 中心のモバイル / Web / インフラ、Google Workspace + Gemini、Backlog、GitHub、Claude Team）で明日から試せる・デモできるか
- 読んだもの: CLAUDE.md、backlog.md、reports/2026-12-31.md、前回の notes/practitioner.md

## 結論: 新規 0 件

12/31〜1/1 に、主な確認先で新しい stable 系のリリースや告知はなかった。動いていたのは Dart の dev タグと Gemini CLI の nightly だけ。無理に埋めない。
そのため「タイトル / 概要 / 社内でどう試せるか / 根拠 URL / 公開日 / 仮スコア / 注意点」の候補欄はない。

## 既出の更新

### 1. 【取りこぼし・期限あり】Claude Code 2.1.353（12/18）に 1 月の期限付き変更が 2 行あった（対象期間外、backlog 未記載）
サードパーティの要約（claudekit）で見つけ、一次情報（GitHub Releases と docs changelog）で原文を確認した。12/21 の回で 2.1.353 を読んだときに拾えていなかったとみられる（推測）。

- (a) cloud セッションの古い鍵交換の打ち切り（**1/4 以降**）
  - 原文（docs changelog、2.1.353 の Changed 節）: "[Claude Code on the web] Deprecated connections from cloud sessions to servers that support only DSA or the original Diffie-Hellman: they end on or after January 4, 2027; update such servers by then"
  - 影響しうる既出候補: 保留「cloud scheduled task」、保留「新しい Projects」（cloud スレッド）。このリポジトリ自体も cloud scheduled task で動いている。
  - 「servers」が何を指すか（SSH の git サーバーか、HTTPS の接続先か）は書かれていない。SSH を想定した話だと推測するが断定しない。社内の自前 git / 社内サーバーに cloud セッションから繋いでいる場合だけ関係する。GitHub.com だけなら影響はないと推測。
  - 扱い: 勉強会ネタにはしない。インフラ担当への周知 1 行（「cloud セッションから繋ぐ社内サーバーが DSA 鍵か古い Diffie-Hellman しか受け付けない場合、1/4 以降つながらなくなる可能性」）。
- (b) release channel が巻き戻っても native install は版を下げない（**1/6 から**）
  - 原文: "Changed native installs, from January 6, 2027, to stay on their version when a release channel moves back to a release before 2.1.353; `claude install <version>` still installs it"
  - TOP2 `/code-review` への影響: デモ版の固定方法は「`install.sh | bash -s 2.1.352` + `DISABLE_AUTOUPDATER=1`」（12/28 メモ）。明示的に版を指定して入れる方法は残る（`claude install <version>` は引き続き可）ので、固定方針は変えなくてよい。ただし「stable チャネルが 2.1.352 に戻ったら自動で下がる」ことは 1/6 以降は期待できない。リハーサルメモ 1 行で十分。
  - 補足: 同じ 2.1.353 に "Added retirement warnings for Claude Opus 4.1, which retires on Bedrock on January 8, 2027 ..." もある。社内は Team で Bedrock 利用は未確認のため影響は小さいと推測。
- 根拠（一次）: https://github.com/anthropics/claude-code/releases/tag/v2.1.353 、 https://code.claude.com/docs/en/changelog
- 参考（二次、発見のきっかけ）: https://claudekit.io/en/updates/claude-code-2-1-353/

### 2. 次点「ランナーイメージ」: 変化なし（1/4 開始予定のまま）
- #15552（.NET 9 削除）: 担当者付き・Todo、12/22 以降コメントなし、編集表示なし。開始 2027-01-04。
- #15557（MSYS2 既定を UCRT64）: Backlog 状態、12/18 以降コメントなし（リアクション 1 件のみ）。"Image deployment will start on January 4, 2027 and will take 2-3 days."
- #15315（ReFS）: Open、最新は 12/29 のコメント 2 件のまま（一覧の更新日 12/30 の理由は引き続き不明）。
- #15606（WS2022 PostgreSQL 17、1/25）: 12/28 から変化なし。
- 参考（対象期間外・既知の告知）: announcement 一覧で #14254（ubuntu-22.04 非推奨）の更新日が 12/27 と出たが、取得したページでは 12/27 付けの発言・編集は見えない。本文の日程は brownout が 2027-03-23 / 3-30 / 4-6 / 4-13（各 14:00〜翌 00:00 UTC）、完全廃止 2027-04-17。6 月告知で新しさはないが、ランナーイメージ枠を出すなら「春にもう 1 つ」として脚注 1 行に使える（判断はリード）。
- 根拠（一次）: https://github.com/actions/runner-images/issues/15552 、 /15557 、 /15315 、 /14254 、 https://github.com/actions/runner-images/issues?q=is%3Aissue+label%3Aannouncement+sort%3Aupdated-desc

### 3. Backlog の 2027-01-01 料金プラン改定: 本日発効予定だが一次情報は今回も読めない
- backlog.com / nulab.com とも ENOTFOUND。検索結果（二次情報: @IT、CodeZine ほか）からは、発表 2026-06-17、1/1 から 3 プラン、既存契約は「1/1 以降の最初の契約更新日」に切替、スタンダード小規模はエコノミーへ自動、フリーは上限 10→5 名。API・Git の扱いは検索結果に記載なし。
- 前回から新しい情報なし。扱いは変えない（勉強会ネタにしない。契約担当へ「切替日と API キー / Backlog Git が新プランで使えるか」を確認）。
- 参考（二次）: https://atmarkit.itmedia.co.jp/ait/articles/2607/24/news048.html 、 https://codezine.jp/news/detail/28801

### 4. その他: 変化なし（確認結果）
- Claude Code: v2.1.358（12/24）が最新のまま。npm dist-tags は stable 2.1.352 / latest 2.1.358 / next 2.1.358
- claude.com/changelog: 最新は 12/22「Projects can now message each other」のまま（support.claude.com のリリースノートは claude.com/changelog へ 302）
- Flutter: stable 3.50.4（2026-12-21T22:22Z）/ beta 3.52.0-0.2.pre（12/19）のまま
- Dart: dev タグのみ（3.15.0-315〜317.0.dev、12/31〜1/1）
- Backlog MCP Server: v0.26.1（12/24）のまま
- gh v2.108.0（12/16）、GitHub MCP Server 2.4.2（12/22）、Firebase CLI v16.0.1（12/17）、VS Code 1.151.1（12/19）、claude-code-action v1.0.298（12/12）: 新リリースなし
- Gemini CLI: stable v0.74.1（12/17）のまま。nightly v0.76.0-nightly.20261230 が 12/31 に出たのみ（候補にしない）

## 候補にしなかったもの
- Dart 3.15.0-315〜317.0.dev / Gemini CLI nightly: dev・nightly 版で勉強会の軸にならない
- Backlog 料金プラン改定: 発表は 6 月で新しくなく、開発作業に直結しない
- 2.1.353 の期限付き 2 行: 対象期間外で、周知・リハーサルメモ向き（上記「既出の更新 1」）

## 取得できなかった URL
- https://backlog.com/ja/blog/new-plans-2027/ → ENOTFOUND
- https://nulab.com/ja/info/backlog-plan-renewal/ → ENOTFOUND
- https://support.claude.com/en/articles/12138966-release-notes → 302（claude.com/changelog へリダイレクト。リダイレクト先は取得済み）
- 一部だけ取得（必要な部分は取得済み）: https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json （先頭 10 万字）、 https://code.claude.com/docs/en/changelog （先頭 10 万字、2.1.347 まで）
- backlog.com / nulab.com の ENOTFOUND を受けて、今回は追加のホストを試していない。前回まで ENOTFOUND が続いたホスト（workspaceupdates.googleblog.com、github.blog、androidstudio.googleblog.com、blog.google、workspace.google.com、docs.github.com、firebase.google.com、dart.dev、code.visualstudio.com、devblogs.microsoft.com、help-center.backlog.com）も試していない。これらはセッションのネットワーク許可に足さないと読めない

## 確認した URL（取得成功）
- https://github.com/anthropics/claude-code/releases
- https://github.com/anthropics/claude-code/releases/tag/v2.1.353
- https://code.claude.com/docs/en/changelog
- https://registry.npmjs.org/-/package/@anthropic-ai/claude-code/dist-tags
- https://claude.com/changelog
- https://github.com/nulab/backlog-mcp-server/releases
- https://github.com/actions/runner-images/issues?q=is%3Aissue+label%3Aannouncement+sort%3Aupdated-desc
- https://github.com/actions/runner-images/issues/15315 、/15552 、/15557 、/14254
- https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json
- https://github.com/dart-lang/sdk/tags
- https://github.com/cli/cli/releases
- https://github.com/github/github-mcp-server/releases
- https://github.com/firebase/firebase-tools/releases
- https://github.com/google-gemini/gemini-cli/releases
- https://github.com/anthropics/claude-code-action/releases
- https://github.com/microsoft/vscode/releases

## 運用メモ
- 今回も、ツールを呼ぶたびに PostToolUse フックのエラーが出た（`/root/.claude/hooks/wf-collector.py` が見つからない、`base64: invalid input`）。調査には影響なし。
