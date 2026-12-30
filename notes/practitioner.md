# practitioner 調査メモ（2026-12-30 JST 実行）

- 対象期間: reports/2026-12-29.md の後（12/29〜12/30）
- 観点: 社内（Flutter 中心のモバイル / Web / インフラ、Google Workspace + Gemini、Backlog、GitHub、Claude Team）で明日から試せる・デモできるか
- 読んだもの: CLAUDE.md、backlog.md、reports/2026-12-29.md、前回の notes/practitioner.md

## 結論: 新規 0 件

12/29 以降、主な確認先（Claude Code、claude.com/changelog、Flutter / Dart、gh、GitHub MCP、Backlog MCP、Firebase CLI、Gemini CLI、VS Code、claude-code-action、runner-images、Apple Developer）に新しいリリース・告知はなかった（年末で止まっている）。無理に埋めない。

そのため「候補ごとのタイトル / 概要 / デモ案 / 根拠 / 仮スコア / 注意点」の欄はない。

## 既出の更新

### 1. 次点「ランナーイメージ」: #15315（D: ドライブを ReFS へ）に 12/29 のコメント 3 件。点・構成は変えない
- 中身（原文取得済み）: 12/29 にユーザー 3 人がコメントした。
  - Server 2022（ReFS 3.7）で Swift プロジェクトのリンクが失敗する報告
  - ReFS をまず opt-in のイメージで試し、NTFS に戻せる道（例 `windows-2025-NTFS`）を残す提案
  - ReFS では Windows コンテナが壊れる（12/2 の thaJeztah のコメントを引いたもの）
- 3 件ともメンテナのラベルはない。メンテナ側の状態は、12/2 の paveliak（Contributor 表示）の「変更は revert した」が最後のまま。本文は revert 後も直っておらず、issue は Open のまま。
- 判断: 再適用の日程は出ていない。1 月の 3 件（#15552・#15557・#15606）には足さない。出すとしても「ReFS 化は 12/2 に revert 済みで、再開の予定は出ていない」の 1 行まで。「1 月に ReFS になる」とは言わない。
- 根拠（一次）: https://github.com/actions/runner-images/issues/15315

### 2. 次点「ランナーイメージ」: #15552・#15557 は 1/4 開始予定のまま
- #15552（.NET 9 SDK 削除、2027-01-04 開始予定、イメージによって時期がずれる可能性あり）: コメントなし、Open。本文の Ubuntu Slim は「影響あり」と「影響なし（.NET 9 SDK をプリインストールしていない）」の両方に書かれていて矛盾する → スライドに Slim は載せない。
- #15557（Windows の MSYS2 既定を UCRT64 へ、2027-01-04 開始で 2〜3 日）: コメントなし、Open（Status: Backlog）。対象外: `msys2/setup-msys2`、`MSYSTEM` を自分で指定しているワークフロー、Windows 11 Arm64。
- #15606（WS2022 の PostgreSQL 17、2027-01-25 開始）: 12/28 から更新なし。
- 次回（1/4 を過ぎた回）に「もう変わった」話へ切り替えるか点を見直す、という前回の critic 条件はそのまま。
- 根拠（一次）: https://github.com/actions/runner-images/issues/15552 、 https://github.com/actions/runner-images/issues/15557 、 https://github.com/actions/runner-images/issues/15606

### 3. #14254（Ubuntu 22.04 廃止）: 一覧の更新日は 12/27 だが、本文の変更・新しいコメントは見えない
- 日程は本文のまま: 2026-09-17 に非推奨化を開始、2027-04-17 に廃止。brownout は 2027-03-23 / 03-30 / 04-06 / 04-13（14:00〜24:00 UTC）。
- 候補にしていない。ランナーイメージ枠に入れるなら「春に止まるもの」として想定問答 1 行まで（1 月の話と混ぜない）。
- 根拠（一次）: https://github.com/actions/runner-images/issues/14254

### 4. TOP1〜3・その他の保留: 変化なし（確認結果）
- TOP1 Flutter: stable 3.50.4（2026-12-21）/ beta 3.52.0-0.2.pre（12/19）のまま（releases_linux.json）。Dart は 3.15.0-300〜309.0.dev（12/26〜12/30）の dev タグだけ。
- TOP2 `/code-review` / TOP3 VS Code: Claude Code は v2.1.358（12/24）が最新のまま（GitHub Releases）。npm dist-tags は stable 2.1.352 / latest 2.1.358 / next 2.1.358。
- claude.com/changelog: 12/22「Projects can now message each other」が最新のまま。support.claude.com のリリースノート URL は claude.com/changelog に 302 で転送される。
- 年明けに確認する予定だった Xcode / Android Studio（前回 critic の指摘）:
  - Xcode: 27.3（27C47）が 12/14、27.3 RC が 12/7 で、どちらも対象期間外。12/21 に iOS 27.3.1、12/22 に iOS 27.4 beta 1 v2 が出ている（OS の版だけで候補にはならない）。根拠（一次）: https://developer.apple.com/news/releases/
  - Android Studio: androidstudio.googleblog.com が ENOTFOUND で確認できなかった
- gh v2.108.0（12/16）、GitHub MCP Server v2.4.2（12/22）、Backlog MCP Server v0.26.1（12/24）、Firebase CLI v16.0.1（12/17）、Gemini CLI stable v0.74.1（12/17、nightly の最新は 12/18）、VS Code 1.151.1（12/19）、claude-code-action v1.0.298（12/12）: いずれも新しいリリースなし。

### 5. 保留「Gemini agent と minis」: 一次情報は今回も読めない
- 検索結果の要約（二次情報扱い）に「既存の Business Starter / Standard / Plus 顧客は 12/16 から管理者 opt-in で、2027 年 1 月にかけて広げる」とあった。「1 月にかけて」は 12/28 のメモにない文言だが、本文（workspaceupdates.googleblog.com）は ENOTFOUND で未確認。点は変えない。社内の管理者に opt-in 画面が出ているか聞く、という方針は前回のまま。
- 参考（二次、本文未読）: https://workspaceupdates.googleblog.com/2026/12/bringing-gemini-agent-and-new-admin-controls-to-Google-Workspace-Business-plans.html

## 候補にしなかったもの
- Xcode 27.3（12/14）: 対象期間外。Flutter の iOS ビルドに影響する報告も見ていない。
- 第三者の版トラッカー（havoptic.com、tech-insider.org など）: 12/29 以降の Claude Code リリースは出ていない。どれも二次情報で、一次情報（GitHub Releases・npm）と一致している。

## 取得できなかった URL
- https://androidstudio.googleblog.com/ → ENOTFOUND（このセッションで許可されたネットワーク外。確認したければ許可が必要）
- 一部だけ取得（必要な部分は取得済み）:
  - https://registry.npmjs.org/@anthropic-ai/claude-code （先頭 10 万字。dist-tags は取得、`time` フィールドは読めず）
  - https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json （先頭 10 万字）
  - https://github.com/dart-lang/sdk/tags （1 ページ目のみ）
- 302 転送（転送先を取得済み）: https://support.claude.com/en/articles/12138966-release-notes → https://claude.com/changelog
- 前回まで ENOTFOUND が続いているため今回は試していないホスト: workspaceupdates.googleblog.com、github.blog、blog.google、workspace.google.com、docs.github.com、firebase.google.com、dart.dev、code.visualstudio.com、devblogs.microsoft.com、nulab.com

## 確認した URL（取得成功）
- https://github.com/anthropics/claude-code/releases
- https://registry.npmjs.org/@anthropic-ai/claude-code （dist-tags）
- https://claude.com/changelog
- https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json
- https://github.com/dart-lang/sdk/tags
- https://github.com/cli/cli/releases
- https://github.com/github/github-mcp-server/releases
- https://github.com/nulab/backlog-mcp-server/releases
- https://github.com/firebase/firebase-tools/releases
- https://github.com/google-gemini/gemini-cli/releases
- https://github.com/anthropics/claude-code-action/releases
- https://github.com/microsoft/vscode/releases
- https://developer.apple.com/news/releases/
- https://github.com/actions/runner-images/issues?q=is%3Aissue+label%3Aannouncement+sort%3Aupdated-desc
- https://github.com/actions/runner-images/issues/15315 、/15552 、/15557 、/14254

## 運用メモ
- 今回も、ツールを呼ぶたびに PostToolUse フックのエラーが出た（`/root/.claude/hooks/wf-collector.py` が見つからない、`base64: invalid input`）。調査には影響なし。
