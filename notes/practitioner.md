# practitioner 調査メモ（2026-12-31 JST 実行）

- 対象期間: reports/2026-12-30.md の後（2026-12-30〜12-31 JST）
- 観点: 社内（Flutter 中心のモバイル / Web / インフラ、Google Workspace + Gemini、Backlog、GitHub、Claude Team）で明日から試せる・デモできるか
- 読んだもの: CLAUDE.md、backlog.md、reports/2026-12-30.md、前回の notes/practitioner.md

## 結論: 新規 0 件

12/30〜12/31 に、主な確認先で新しい stable 系のリリースや告知はなかった。動いていたのは Dart の dev タグだけ。無理に埋めない。
そのため「タイトル / 概要 / 持ち帰れるもの / 15 分構成 / 根拠 URL」の候補欄はない。

## 既出の更新

### 1. 次点「ランナーイメージ」: #15552・#15557 は 1/4 開始予定のまま。#15315 は一覧の更新日が 12/30 だが新しい発言は見えない
- #15552（.NET 9 SDK 削除）: Open、12/22 以降コメントなし。開始日 2027-01-04。タイミングの原文は "The change will reach runners as updated images deploy; timing may vary by image and environment." → 「1/4 に一斉に消える」とは言わない。1/4 当日に動かなくても、その後に順次反映される可能性がある。
- #15557（MSYS2 の既定を UCRT64 へ）: Open（Backlog）、12/18 以降コメントなし。原文 "Image deployment will start on January 4, 2027 and will take 2-3 days."。一時回避の原文 "To keep the old environment for now, set `MSYSTEM: MINGW64` in the workflow's `env`."
- 実務上の注意（新情報ではなく、年明け最初の回に向けた整理）: 1/4（日）〜1/6 ごろにイメージが入れ替わる。年明け最初の CI が落ちたら、まず `windows-*` で MSYS2 を使っていないか、.NET 9 SDK を前提にしていないかを疑う。#15552 はイメージによって時期がずれるので、1/6 を過ぎても「もう全部変わった」と断定しない。
- #15315（D: を ReFS へ）: 一覧の更新日が 2026-12-30 になっている。ただし取得したページには 12/30 付けのコメントがなく、12/29 のユーザーコメント（Swift のリンク失敗、opt-in イメージの提案）しか見えない。更新日が動いた理由は分からない（リアクションか編集か、取得できなかったコメントか）。Open のまま。12/2 の revert の後、メンテナの発言は見えない → 前回の扱い（触れるなら「12/2 に revert、再開の予定なし」の 1 行）を変えない。
- #15606（WS2022 の PostgreSQL 17、2027-01-25 開始）: 一覧の更新日は 12/28 のままで変化なし。
- 根拠（一次）: https://github.com/actions/runner-images/issues/15552 、 https://github.com/actions/runner-images/issues/15557 、 https://github.com/actions/runner-images/issues/15315 、 https://github.com/actions/runner-images/issues?q=is%3Aissue+label%3Aannouncement+sort%3Aupdated-desc

### 2. 1/5 の advisor 停止: docs に日付の内訳がある（社内の Team には影響しない差分）
- 一次情報 docs（code.claude.com/docs/en/advisor.md）の警告:
  - Claude subscriptions と Anthropic Console アカウント: 2027-01-05 UTC（AWS Marketplace 経由の Enterprise は 2027-01-20 UTC）
  - Claude Platform on AWS / Claude Models on Google Cloud（Anthropic managed）: 2027-01-20 UTC（v2.1.353 以上）
  - 使い続けるには `CLAUDE_CODE_ENABLE_DEPRECATED_ADVISOR=1` を設定して再起動する。v2.1.353 以上が必要
- 社内（Claude Team）は 1/5 UTC（= 1/5 9:00 JST）のまま。周知文案（reports/2026-12-23.md）は変えなくてよい。
- 補足（docs の Requirements 節）: `DISABLE_TELEMETRY` などで feature flag の取得を止めたセッションには advisor のフラグが届かない。docs はこの場合も同じ環境変数を案内している。周知に足すなら「telemetry を切っている人は、すでに advisor が動いていない可能性がある」の 1 行まで（推測を含む）。
- 1/20 の日付がいつ docs に入ったかは分からない（12/30 より前からあった可能性もある）。
- changelog（12/21）に変化なし。時刻は書かれておらず、環境変数の名前もない（名前は docs で確認した）。
- 根拠（一次）: https://code.claude.com/docs/en/advisor.md 、 https://claude.com/changelog/claude-code-advisor-turns-off-by-default

### 3. Backlog の 2027-01-01 料金プラン改定: 公式ページがあることは確認したが、本文は読めない（ENOTFOUND）
- 検索結果に出た公式ページ（タイトルと URL だけ確認、本文は未読）:
  - 公式ブログ「【重要】2027年1月1日からBacklogのプランが新しくなります」 https://backlog.com/ja/blog/new-plans-2027/
  - 公式ブログ「【重要】新しいプランの予約ができるようになりました」 https://backlog.com/ja/blog/new-plans-2027-reservation/
  - ヘルプセンター「現在のプランと新しいプランの機能比較」と、プラン別の「適用開始日までに対応すべきこと」
  - nulab.com「Backlog プラン改定に関するお知らせ」
- 検索の要約から分かったこと（二次情報扱い、本文は未確認）:
  - 発表は 2026-06-17。現行プランの新規契約は 12/31 で終わり、1/1 から 3 プラン（エコノミー / ビジネス / プロフェッショナル）になる
  - 既存の契約は「1/1 以降、最初の契約更新日」に切り替わる。スペースごとに時期が違う
  - 自動で移る先: スタンダード（15 名以下・30 プロジェクト以下）→ エコノミー、それを超えるか Nulab Pass 契約あり → ビジネス、プレミアム → ビジネス、プラチナ → プロフェッショナル。スターターは自動では移らず、予約が必要
  - フリープランは 1/1 からユーザー上限が 10 → 5 名になる（12/31 までに追加した人は使い続けられる）
  - 公式 PDF の比較表に Git / Subversion の行はあるが、どのプランで使えるかは要約からは分からない。API は記載が見つからない
- 実務上の判断: 社内のスペースが変わるのは「1/1」ではなく「1/1 以降の最初の更新日」。Backlog MCP（保留枠）が使う API キーと Backlog Git が新プランで使えるかは、まだ確認できていない → backlog の 12/24 のメモ（契約担当に 1 行確認）のままでよい。勉強会ネタにはならない（発表は 6 月で新しくない、開発作業に直結しない）。
- 根拠（いずれも本文は未読、タイトルと URL だけ確認）: https://backlog.com/ja/blog/new-plans-2027/ 、 https://nulab.com/ja/info/backlog-plan-renewal/ 、 https://backlog.com/ja/service-document/new-plans-2027.pdf
- 参考（二次）: https://atmarkit.itmedia.co.jp/ait/articles/2607/24/news048.html 、 https://codezine.jp/news/detail/28801

### 4. 参考（対象期間外。backlog の却下欄の記述が古い）: auto mode のクライアント側チェックが 2027-02-16 に止まる
- 一次情報 claude.com/changelog/auto-mode-changes-february-16（12/18 掲載）の内容:
  - 2027-02-16 から auto mode はサーバー側の安全チェックが必須になり、クライアント側のチェックは動かなくなる
  - 必要な版: Claude Code 2.1.345 以上、Desktop 19.9903.1 以上、Agent SDK（TS 0.3.345 以上 / Python 0.2.192 以上）、GitHub Actions は `@v1` か v1.0.298 以上
  - self-hosted runner は 2.1.345 以上に上げ、`CLAUDE_CODE_AUTO_MODE_SERVER=0` を外す（外さないと操作が止められることがある）
  - 対象プランと時刻は書かれていない
- backlog の却下欄（2026-12-08「auto mode の安全チェックがサーバー側審査に移る」）には「終了日なし」とあるが、12/18 に日付が出ている。今回の対象期間外だが、却下理由の一部が古くなっているので報告する。候補にはしない（周知向き。社内 CI の `claude -p` / claude-code-action が古い版でなければ影響は小さい）。
- 根拠（一次）: https://claude.com/changelog/auto-mode-changes-february-16

### 5. その他: 変化なし（確認結果）
- Claude Code: v2.1.358（12/24）が最新のまま。npm dist-tags は stable 2.1.352 / latest 2.1.358 / next 2.1.358
- claude.com/changelog: 一覧の最新は 12/22「Projects can now message each other」のまま
- Flutter: stable 3.50.4（2026-12-21T22:22Z）/ beta 3.52.0-0.2.pre（12/19）のまま
- Dart: dev タグだけ（3.15.0-310〜314.0.dev、12/30〜12/31）
- 新しいリリースなし: gh v2.108.0（12/16）、GitHub MCP Server 2.4.2（12/22）、Backlog MCP Server v0.26.1（12/24）、Firebase CLI v16.0.1（12/17）、VS Code 1.151.1（12/19）、Gemini CLI stable v0.74.1（12/17。nightly の最新は 12/18）、claude-code-action v1.0.298（12/12）

## 候補にしなかったもの
- Backlog の料金プラン改定: 発表は 6 月で新しくなく、開発作業に直結しない。契約担当への確認事項にとどめる。
- auto mode の 2/16 変更: 12/18 掲載で対象期間外。周知向き。

## 取得できなかった URL
- https://backlog.com/ja/blog/new-plans-2027/ → ENOTFOUND
- https://backlog.com/ja/blog/new-plans-2027-reservation/ → ENOTFOUND
- https://help-center.backlog.com/現在のプランと新しいプランの機能比較-6a558184896f430cb0ff8ca6 → ENOTFOUND
- 上の失敗のため試していないホスト: nulab.com、support-ja.backlog.com（backlog.com 上の PDF も未取得）。backlog.com と help-center.backlog.com はセッションのネットワーク許可に足さないと読めない
- 一部だけ取得（必要な部分は取得済み）: https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json （先頭 10 万字）
- 前回まで ENOTFOUND が続いたため今回は試していないホスト: workspaceupdates.googleblog.com、github.blog、androidstudio.googleblog.com、blog.google、workspace.google.com、docs.github.com、firebase.google.com、dart.dev、code.visualstudio.com、devblogs.microsoft.com

## 確認した URL（取得成功）
- https://github.com/anthropics/claude-code/releases
- https://registry.npmjs.org/-/package/@anthropic-ai/claude-code/dist-tags
- https://claude.com/changelog
- https://claude.com/changelog/claude-code-advisor-turns-off-by-default
- https://claude.com/changelog/auto-mode-changes-february-16
- https://code.claude.com/docs/en/advisor.md
- https://github.com/actions/runner-images/issues?q=is%3Aissue+label%3Aannouncement+sort%3Aupdated-desc
- https://github.com/actions/runner-images/issues/15315 、/15552 、/15557
- https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json
- https://github.com/dart-lang/sdk/tags
- https://github.com/cli/cli/releases
- https://github.com/github/github-mcp-server/releases
- https://github.com/nulab/backlog-mcp-server/releases
- https://github.com/firebase/firebase-tools/releases
- https://github.com/microsoft/vscode/releases
- https://github.com/google-gemini/gemini-cli/releases
- https://github.com/anthropics/claude-code-action/releases

## 運用メモ
- 今回も、ツールを呼ぶたびに PostToolUse フックのエラーが出た（`/root/.claude/hooks/wf-collector.py` が見つからない、`base64: invalid input`）。調査には影響なし。
