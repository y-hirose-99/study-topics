# trend-scout 調査メモ（2026-12-30 JST 実行）

- 対象期間: 前回レポート（2026-12-29 JST）以降〜今回（12/29〜12/30）
- 参照: CLAUDE.md、backlog.md、reports/2026-12-29.md

## 結論: 新規 0 件

年末で、主な確認先にはどれも 12/29 以降のリリース・告知がなかった。新規候補は出さない（無理に埋めない）。
前回の critic 指摘で確認した Xcode は、最新版が 12/14 で期間外。Android Studio は一次情報を取得できず未確認（下記）。

## 既出の更新

- **なし。** backlog の各候補に関わる一次情報で、12/29 以降に変わったものは見つからなかった。
- 参考（変化なしの確認）: runner-images の #15552（.NET 9 削除、1/4 開始予定）・#15557（MSYS2 の既定が UCRT64、1/4）・#15606（WS2022 の PostgreSQL 17、1/25）は 3 件とも Open のまま。12/29 以降に作られた Announcement はない。次点「ランナーイメージ」の 1/4 期限は変わらず。

## 変化なしを確認した確認先（一次情報、実際に取得したもの）

| 確認先 | 最新 | 12/29 以降の変化 |
|---|---|---|
| https://github.com/anthropics/claude-code/releases | v2.1.358（12/24） | なし |
| https://code.claude.com/docs/en/changelog | 2.1.358（December 24, 2026） | なし（先頭 10 万字のみ取得） |
| https://claude.com/changelog | 12/22「Projects can now message each other」 | なし |
| https://github.com/anthropics/claude-code-action/releases | v1.0.298（12/12） | なし |
| https://github.com/cli/cli/releases | v2.108.0（12/16） | なし |
| https://github.com/github/github-mcp-server/releases | v2.4.2（12/22） | なし |
| https://github.com/nulab/backlog-mcp-server/releases | v0.26.1（12/24） | なし |
| https://github.com/firebase/firebase-tools/releases | v16.0.1（12/17） | なし |
| https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json | stable 3.50.4（2026-12-21T22:22Z）/ beta 3.52.0-0.2.pre（12/19） | なし（先頭 10 万字のみ取得） |
| https://raw.githubusercontent.com/flutter/flutter/stable/CHANGELOG.md | 3.50.4 が先頭 | なし（先頭 10 万字のみ取得） |
| https://github.com/dart-lang/sdk/tags | 3.15.0-309.0.dev（12/30） | dev タグのみ（12/29〜30 は 306〜309 の dev）。stable / beta のタグは 1 ページ目になし |
| https://github.com/microsoft/vscode/releases | 1.151.1（12/19） | なし |
| https://github.com/google-gemini/gemini-cli/releases | stable v0.74.1（12/17）、preview v0.75.0-preview.1（12/17）、最新の nightly は 12/18 | なし |
| https://github.com/actions/runner-images/issues?q=is%3Aissue+label%3AAnnouncement+sort%3Acreated-desc | #15606（12/28 作成）が最新 | なし |
| https://developer.apple.com/news/releases/ | Xcode 27.3（27C47）が 12/14。12/15〜12/22 は iOS / macOS など 27.4 beta 1（12/15、v2 が 12/22）と 27.3.1（12/21）だけ | Xcode の新版なし（下記） |

## 前回 critic 指摘: Xcode / Android Studio

- **Xcode**（一次情報で確認）: 最新は Xcode 27.3（27C47、2026-12-14 リリース。RC は 12/7）。12/15 以降に Xcode の新版はない。iOS 27.3.1（12/21）と 27.4 beta 1 v2（12/22）はあるが、Xcode 27.4 beta の掲載は見つからなかった（掲載の 1 ページ目だけ見た）。
  - 候補にしない理由: 期間外（12/14）。単に版が上がっただけで 15 分の軸がない。Flutter の iOS ビルドへの影響（最低版・警告）も一次情報では未確認。
  - 関連: runner-images #15397「Xcode 27 is now generally available」（11/23、Open）。次点「ランナーイメージ」の範囲。
- **Android Studio**（未確認）: androidstudio.googleblog.com が ENOTFOUND。検索結果（developer.android.com の各ページのスニペット）でわかったのは次の 2 点だけで、12 月のリリースは確認できなかった。
  - 最新の stable 系は Rabbit 2（2026-10 付けのリリースノート）
  - 11 月に Rabbit 2 | 2026.2.2 Patch 3 + AGP 9.5.3（JetBrains Runtime のセキュリティ修正）が出たと読める
  - どちらも検索の要約で、本文は読んでいない（二次情報扱い）。ほかのホストも ENOTFOUND が続いたため、ツールの指示に従い developer.android.com/studio/releases の取得はやめた。年明けにホストの許可を見直してから確認する。

## 参考: 検索で見たが候補にしないもの

- 12/29〜12/30 付けの Claude Code / Flutter / Gemini の告知は、検索でも見つからなかった（出てきたのはまとめサイトと、すでに backlog にある 12 月中旬の話だけ）。

## 取得できなかった URL

- https://workspaceupdates.googleblog.com/ → ENOTFOUND（今回 1 回だけ試した）
- https://github.blog/changelog/ → ENOTFOUND（今回 1 回だけ試した）
- https://androidstudio.googleblog.com/ → ENOTFOUND（今回が初めて）
- ENOTFOUND が続いたので試していないホスト: developer.android.com、firebase.google.com、blog.google、workspace.google.com、vercel.com、docs.cloud.google.com、code.visualstudio.com、devblogs.microsoft.com、docs.github.com、dart.dev、nulab.com
  - workspaceupdates.googleblog.com・github.blog・androidstudio.googleblog.com（または developer.android.com）がセッションのネットワーク設定で許可されない限り、Workspace・GitHub 公式・Android Studio の一次情報は確認できない
- 一部だけ取得（必要な部分は取得済み）: https://code.claude.com/docs/en/changelog 、 https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json 、 https://raw.githubusercontent.com/flutter/flutter/stable/CHANGELOG.md 、 https://github.com/dart-lang/sdk/tags （1 ページ目のみ）

## 運用メモ

- 今回も、ツールを呼ぶたびに PostToolUse フックのエラーが出た（`/root/.claude/hooks/wf-collector.py` が見つからない、`base64: invalid input`）。調査には影響していない。
