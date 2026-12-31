# trend-scout 調査メモ（2026-12-31 JST 実行）

- 対象期間: 前回レポート（reports/2026-12-30.md、12/30 9 時 JST ごろ）以降〜今回（12/30〜12/31 JST）
- 参照: CLAUDE.md、backlog.md、reports/2026-12-30.md、前回の notes/trend-scout.md

## 結論: 新規 0 件

年末で、主な確認先にはどれも 12/30〜12/31 の stable リリース・新規告知がなかった。新規候補は出さない（無理に埋めない）。
期間内に動いたのは dev / canary / alpha の版だけ（Dart 3.15.0-310〜314.0.dev、Next.js v16.6.0-canary.41、Node.js v27.0.0-alpha.0.6.0）。どれも本番では使わない版で、勉強会の軸にならない。

## 既出の更新

- **実質なし。** backlog の各候補に関わる一次情報で、12/30 以降に点やメモが変わるものは見つからなかった。
- runner-images（次点「ランナーイメージ」）:
  - #15552（.NET 9 削除、"The rollout is planned to start on January 4, 2027."）、#15557（MSYS2 の既定が UCRT64、"Image deployment will start on January 4, 2027 and will take 2-3 days."）、#15606（WS2022 の PostgreSQL 17、"Image deployment will start on January 25, 2027 and will take 2-3 days."）は 3 件とも Open、コメントなし、日程の変更なし。Announcement ラベルの新しい issue もない（最新は #15606）。**1/4 期限は変わらない。**
  - #15315（ReFS）: Open のまま。メンテナの最新の発言は 12/2 の "We reverted the change."（paveliak、Contributor）で変わらない。12/29 のユーザーコメントへのメンテナの返答もない。
    - 注: 今回の取得では 12/29 のコメントが 2 件（Swift のリンク失敗、opt-in イメージの提案）しか見えなかった。前回レポートの「3 件（Windows コンテナが壊れる、を含む）」と食い違う。3 件目が削除・非表示になったのか、取得ツールが読み落としたのかは不明（推測もしない）。構成には入れない方針なので影響はない。

## Android Studio Rabbit 3 の stable リリース日（依頼事項）

- **リリース日は一次情報で取れなかった。**
- 確認できたこと（一次情報）:
  - https://developer.android.com/studio/preview/features の「Current versions」表: Rabbit 3 = Stable、AGP 9.5.0 = Stable、Stingray 1 = RC、Stingray 2 = Canary
  - https://developer.android.com/studio/releases: "the latest version in the stable channel, Android Studio Rabbit 3"、ダウンロード見出しは「Rabbit 3 | 2026.2.3 Patch 1」（ビルド 2026.2.3.7）。日付の記載はない（ページ内の "April 28, 2026" は利用規約の日付）
  - https://developer.android.com/studio/releases/past-releases: Rabbit 3 は載っていない。新しい順に Rabbit 2（October 2026）、Patch 3 + AGP 9.5.3（November 2026）など。最終更新は 2026-12-07 UTC
- 前回レポートの推測（12/7 前後に stable）は、今回の情報では裏付けも否定もできない。Stable が「Patch 1」まで進んでいるので、stable 化は期間（12/30〜31）より前と推測する。
- 検索（WebSearch）の要約は「Rabbit 3 は RC 2 で、stable は Rabbit 2」と答えたが、developer.android.com の一次情報と食い違い、古いページをもとにした要約と判断して採らない。
- リリース日は androidstudio.googleblog.com（ENOTFOUND）に載っている可能性が高い。このホストがセッションのネットワーク設定で許可されないと確認できない。
- 参考（候補にしない）: Stingray 1（RC）に「Publish to Google Play for testing」「Phased Sync / Resilient Sync」など、Stingray 2（Canary）に Model Assignment がある。どれもプレビュー版で、Flutter 中心の社内には直結しにくい。Stingray 1 が stable になったら再確認してもよい。

## 変化なしを確認した確認先（一次情報、実際に取得したもの）

| 確認先 | 最新 | 12/30 以降の変化 |
|---|---|---|
| https://github.com/anthropics/claude-code/releases | v2.1.358（12/24） | なし |
| https://code.claude.com/docs/en/changelog | 2.1.358（December 24, 2026） | なし（先頭 10 万字のみ取得） |
| https://registry.npmjs.org/@anthropic-ai/claude-code | dist-tags: stable 2.1.352 / latest 2.1.358 / next 2.1.358 | なし（各版の公開日時は未読） |
| https://claude.com/changelog | 12/22「Projects can now message each other」 | なし |
| https://github.com/anthropics/claude-code-action/releases | v1.0.298（12/12） | なし |
| https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json | stable 3.50.4（2026-12-21T22:22Z）/ beta 3.52.0-0.2.pre（12/19） | なし（先頭 10 万字のみ取得） |
| https://github.com/dart-lang/sdk/tags | 3.15.0-314.0.dev（12/31） | dev タグのみ（12/30〜31 は 310〜314）。stable / beta のタグは 1 ページ目になし |
| https://github.com/cli/cli/releases | v2.108.0（12/16） | なし |
| https://github.com/github/github-mcp-server/releases | v2.4.2（12/22） | なし |
| https://github.com/nulab/backlog-mcp-server/releases | v0.26.1（12/24） | なし |
| https://github.com/firebase/firebase-tools/releases | v16.0.1（12/17） | なし |
| https://github.com/microsoft/vscode/releases | 1.151.1（12/19） | なし |
| https://github.com/google-gemini/gemini-cli/releases | stable v0.74.1（12/17）、preview v0.75.0-preview.1（12/17）、最新 nightly 12/18 | なし |
| https://github.com/actions/runner-images/issues?q=is%3Aissue+label%3AAnnouncement+sort%3Acreated-desc | #15606（12/28 作成）が最新 | なし |
| https://github.com/actions/runner-images/issues/15552 ・ /15557 ・ /15606 | 3 件とも Open、コメントなし | なし |

### 追加で見た Web フロントエンド系（参考）

| 確認先 | 最新 | 備考 |
|---|---|---|
| https://github.com/vitejs/vite/releases | v8.4.6（12/24、Latest）、v8.5.0-beta.0（12/24） | 期間外 |
| https://github.com/vercel/next.js/releases | v16.6.0-canary.41（12/30） | canary のみ、候補にしない |
| https://github.com/nodejs/node/releases | v27.0.0-alpha.0.6.0（2026-12-30） | alpha のみ、候補にしない |
| https://github.com/microsoft/TypeScript/releases | 7.1.2（12/17） | 期間外（12/21 に却下済み） |

## 参考: 検索で見たが候補にしないもの

- 「December 30 2026 developer release」で検索したが、12/30〜31 付けで関係する発表は見つからなかった（12 月中旬の Linux 7.4・Xojo などで、社内の技術領域と関係ない）。

## 取得できなかった URL

- https://androidstudio.googleblog.com/2026 → ENOTFOUND（Rabbit 3 のリリース日確認のため 1 回だけ試した）
- ENOTFOUND が続いているため今回は試していないホスト: workspaceupdates.googleblog.com、github.blog、firebase.google.com、blog.google、workspace.google.com、vercel.com、docs.cloud.google.com、code.visualstudio.com、devblogs.microsoft.com、docs.github.com、dart.dev、nulab.com
  - androidstudio.googleblog.com・workspaceupdates.googleblog.com・github.blog がセッションのネットワーク設定で許可されない限り、Android Studio のリリース日、Workspace と GitHub 公式の一次情報は確認できない
- 一部だけ取得（必要な部分は取得済み）: https://code.claude.com/docs/en/changelog （先頭 10 万字）、 https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json （先頭 10 万字）、 https://registry.npmjs.org/@anthropic-ai/claude-code （dist-tags のみ）、 https://developer.android.com/studio/releases （0〜20 万字、末尾約 4 千字は未読）、 https://github.com/dart-lang/sdk/tags （1 ページ目のみ）、 https://github.com/nodejs/node/releases （先頭 10 万字）

## 運用メモ

- 今回も、ツールを呼ぶたびに PostToolUse フックのエラーが出た（`/root/.claude/hooks/wf-collector.py` が見つからない、`base64: invalid input`）。調査には影響していない。
