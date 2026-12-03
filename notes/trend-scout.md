# trend-scout 調査メモ 2026-12-03（JST）

- 対象期間: 前回レポート（reports/2026-12-02.md、12/2 朝 JST）以降〜2026-12-03
- 前提として読んだもの: CLAUDE.md / backlog.md / reports/2026-12-02.md / 前回の notes/trend-scout.md
- 結論: **新規候補はなし。** 新しく出た一次情報は既出候補の更新と、却下済み候補の再評価条件に当たるものだけだった。無理に枠は埋めていない。
  - いちばん重要なのは **TOP2（Flutter 3.50 移行）のデモに直接効く gen-l10n の不具合**（下記 U1）。
  - Claude Code は 2.1.334（12/1）が最新のまま。support.claude.com も 12/2・12/3 付けの項目はない。

---

## 新規候補

なし。

（検討して新規にしなかったもの）
- Flutter 3.51.0-0.3.pre（12/2）: cherry-pick 3 件だけ。中身は U1 と周知 1 件に回した。
- Next.js v16.5.0 stable（12/2）: 却下済み候補なので新規には数えない。U3 に書いた。
- Vite v8.4.1（12/2）: 依存更新と小さな修正。`server.fs.strict: 'extended'` の関連 PR #24206 は入っていない。却下理由は変わらない。

---

## 既出の更新

### U1. 【TOP2 Flutter 3.50 移行】`material_ui` に移行したアプリで gen-l10n の生成コードが壊れる。stable の修正はまだ出ていない

- **事実（一次情報）**
  - flutter/flutter#191072「gen-l10n should support Standalone UI packages」。`material_ui` / `cupertino_ui` に移行しても、`flutter gen-l10n` が生成する `app_localizations.dart` は `flutter_localizations` を import し、固定の delegate リストを使う。
    - 3.47.0 で "No MaterialLocalizations found." のクラッシュが報告された。
    - 3.50 では `GlobalMaterialLocalizations` / `GlobalCupertinoLocalizations` が非推奨になったので、生成ファイルに `flutter analyze` の警告が出る。
    - 3.50.0 + `material_ui` 1.11.0 で、英語以外のロケールがウィジェットテストで失敗するという報告がある（"a migrated app breaks for every locale except English"）。これはコメント欄の報告で、メンテナの再現確認までは読めていない。
  - 修正は master で #194500（11/23 マージ）。cherry-pick は 2 本。
    - beta 向け #197318（11/24 マージ）は **3.51.0-0.3.pre（12/2 タグ）に入った**（compare 0.2.pre...0.3.pre で確認）。
    - stable 向け #197319 は `flutter-3.50-candidate.0` に 11/24 マージ済み。ただし **stable ブランチの最新コミットは 3.50.1 の changelog（11/19）のままで、3.50.2 は出ていない。** 3.50.1 にこの修正は入っていない。
  - 回避策（#197318 の本文）: アプリ側で `...GlobalMaterialLocalizations.delegates` などを手で追加し、生成された `app_localizations.dart` を静的解析の対象から外す。
- **TOP2 への影響**
  - 構成案のデモは「l10n 入りのサンプルアプリで `dart fix` → `flutter pub add material_ui` → ビルド」。**3.50.1 のままだと、この流れで生成コードの警告と、英語以外のロケールでの不具合を踏む可能性が高い**（推測。リハーサルで要確認）。
  - 対応案は 3 つ。
    - (a) デモを l10n なしのアプリに変える
    - (b) 3.50.2 が出てからデモを作る
    - (c) あえて「踏むもの」の 3 つ目としてこの不具合と回避策を見せる（候補タイトルの趣旨に合う）
  - (c) なら落とし穴 3 つ（`ambiguous_import`、共通パッケージの major bump、gen-l10n）で要点 3 つに収まる。ただし 3.50.2 が出たら「3.50.2 に上げる」の 1 行で済む話になる。
  - 自己採点の変化（推測）: 据え置き 17。(c) で見せ場が増える一方、3.50.2 の時期が読めず、デモの準備が不安定になる。
- **根拠 URL**
  - https://github.com/flutter/flutter/issues/191072
  - https://github.com/flutter/flutter/pull/197318
  - https://github.com/flutter/flutter/pull/197319
  - https://github.com/flutter/flutter/compare/3.51.0-0.2.pre...3.51.0-0.3.pre
  - https://github.com/flutter/flutter/commits/stable
  - https://github.com/flutter/flutter/tags

### U2. 【保留 Backlog MCP Server】v0.24.1（12/2）で `get_issue_context` が既定の issue toolset に入った

- **事実（一次情報）**
  - v0.24.1 のリリースノートは 2 行。"Add opt-in get_issue_context tool"（#304）と "Remove the get_issue_context feature flag"（#305）。どちらも 12/2 にマージ。
  - #304: 状況やブロッカーを聞かれたとき用の read-only ツール。課題本体・最新コメント 5 件・関連課題（最大 10 件）・出典リンクを 1 回でまとめて返す。本文のないコメントは変更履歴として短く残す。最初は `EXPERIMENTAL_ISSUE_CONTEXT=true` で有効化する opt-in だった。
  - #305: 実験用の環境変数を削除して、既定の issue toolset に入れた（"feat: include get_issue_context in the default issue toolset"）。issue toolset を外すと出てこない。
  - README（main）にはまだ `get_issue_context` の記載がない。
- **候補への影響**
  - 「Claude に Backlog 課題の状況を聞く」デモが、ツール 1 回の呼び出しで済むようになった。デモ映えは少し上がる。
  - 新しさは「12/2 の追加」で 1 → 3 程度に上げられる（推測。ただしサーバー自体は 2025-04 からある定番）。
  - 自己採点（推測）: 新しさ 3 / 実務への効き 5 / 15 分 4 / デモ映え 4 = **16**（現行 14）。条件は従来どおり、API キー発行と外部 MCP 利用の社内許可。
  - 「toolset の絞り方」と組み合わせるなら、「issue toolset だけ有効にして `get_issue_context` を使う」が最小構成になる（`ENABLE_TOOLSETS` / `--enable-toolsets`）。
  - Dependabot 候補（GitHub MCP の toolset 話）と重なる点は変わらない。
- **根拠 URL**
  - https://github.com/nulab/backlog-mcp-server/releases/tag/v0.24.1
  - https://github.com/nulab/backlog-mcp-server/pull/304
  - https://github.com/nulab/backlog-mcp-server/pull/305
  - https://raw.githubusercontent.com/nulab/backlog-mcp-server/main/README.md

### U3. 【却下済み Next.js v16.5.0-rc.0】stable の v16.5.0 が 12/2 に出た（再評価条件の半分を満たした）

- **事実（一次情報）**
  - v16.5.0（12/2、"Latest"）。リリースノートは細かい変更の列挙だけで、見出しの機能紹介はない。目に付くものは次のとおり。
    - 実験的な custom webpack 対応の再導入
    - Turbopack GC を無効にできる
    - Request Insights（フィルタ・一時停止・セッション履歴）
    - route handler のレスポンス自動圧縮
    - lazy dynamic import（同じリリース内で有効化して revert）
  - 削除: `experimental.lockDistDir` の opt-out、`staticInfo.rsc`、`--no-lint` フラグ（移行ガイドあり）。`NODE_ENV=development` だと build が早期に失敗する。
  - 公式ブログ（nextjs.org）は ENOTFOUND で、16.5 の記事があるか確認できていない。
- **判断（提案）**: 却下のまま。再評価の条件は「stable が出て、**社内で使っていれば**」で、後半が未確認。リリースノートに軸になる機能がなく、15 分の構成が組めない。社内で Next.js を使っているなら、「16.5 に上げるときの確認点（`--no-lint` 削除、`NODE_ENV` チェック）」として 13 程度（推測）。
- **根拠 URL**
  - https://github.com/vercel/next.js/releases/tag/v16.5.0
  - https://github.com/vercel/next.js/releases

### U4. 【保留 SwiftPM 移行】CocoaPods trunk の read-only は、12/2 付けではまだ確認できない

- CocoaPods/Specs の master には、**12/2 付けで CocoaPodsBot の `[Add]` コミットがまだある**（HyperSDK 2.2.10.1、HyperUPI 2.2.10.1、BjcaSignSDK 4.2.2、BonreeRUM 8.35.2 など）。PrimerSDK の `[Deprecate]` も多数。12/3 付けのコミットはまだない。
- ブログリポジトリの最新は今も 7185b3b（11/2 "Update dates"）。切り替えの告知記事はない。
- GitHub の表示に時刻がないので、「12/2 のどこかで止まった」のか「まだ受け付けている」のかは区別できない（推測: 米国時間の 12/2 中に切り替える予定なら、JST 12/3 の今はまだ作業中か直後）。
- **次回の確認方法（提案）**: Specs の master に 12/3 以降の `[Add]` があるか。なければ「止まった」とみなしてよい。あれば延期の可能性がある。
- 候補の点（13）は変わらない（前回の判断どおり、read-only の有無で変わるのは冒頭 1 枚だけ）。
- **根拠 URL**
  - https://github.com/CocoaPods/Specs/commits/master
  - https://github.com/CocoaPods/blog.cocoapods.org/commits/master

### U5. 【TOP1 `/code-review`】docs は今日も「REVIEW.md を読まない」のまま

- code-review-local.md は 12/3 取得時点でも "It doesn't read `REVIEW.md`." のまま。changelog（2.1.333 / 2.1.334）との食い違いは解消していない。2.1.334 より新しい版もない。
- 「デモは 2.1.332 固定・REVIEW.md 不使用」の推奨は変わらない。点も 18 のまま。
- **根拠 URL**
  - https://code.claude.com/docs/en/code-review-local.md
  - https://code.claude.com/docs/en/changelog

### 変化なし（確認済み）

| 対象 | 最新 | 前回からの変化 |
|---|---|---|
| Claude Code | 2.1.334（12/1） | なし（先頭 10 万字を確認） |
| support.claude.com リリースノート | 12/1 の 2 項目 | 12/2・12/3 の項目なし |
| Flutter stable | 3.50.1（11/19） | なし。3.50.2 の stable コミットもまだない |
| Flutter beta | **3.51.0-0.3.pre（12/2）** | cherry-pick 3 件（U1 と下の周知） |
| Dart | stable 3.14.2（12/1） | stable はなし。dev は 3.15.0-206.0.dev（12/3）まで |
| GitHub MCP Server | v2.3.0（11/24） | なし（skills の変更もなし） |
| gh CLI | v2.106.0（11/25） | なし（`gh event` は preview のまま） |
| runner-images | Announcement は #15397（11/23）が最新 | 11/30 以降に Announcement ラベルの issue はない |
| claude-code-action | v1.0.292（12/1） | なし |

---

## 周知向け（勉強会ネタではない）

- **flutter_tools が git remote URL に埋め込まれた認証情報をそのまま保持する問題**（flutter/flutter#197400、"Found to occur in 3.50"）。
  - `git remote get-url` の出力・`bin/cache/flutter.version.json`・`VersionUpstreamValidator` / `FlutterValidator` が整形する URL に、`https://user:token@...` のような userInfo が残る。`flutter doctor` の出力に出る可能性がある（推測。issue は明言していない）。
  - 修正は master（#197219）→ beta（3.51.0-0.3.pre に収録）→ stable 向け cherry-pick（f09877c、12/2）。**stable のリリース（3.50.2）はまだ。** セキュリティアドバイザリの記載はない。
  - 社内で Flutter SDK を「認証情報入りの URL で clone した fork」から使っている場合や、`FLUTTER_GIT_URL` にトークンを入れている場合は、`flutter doctor` の出力を Issue や Slack に貼るときに注意する、という周知で足りる（推測）。
  - 根拠: https://github.com/flutter/flutter/issues/197400 / https://github.com/flutter/flutter/compare/3.51.0-0.2.pre...3.51.0-0.3.pre
- 3.51.0-0.3.pre のもう 1 件は `flutter test --platform=chrome` がスイートごとにテスト用アセットを再ダウンロードする問題の修正（#196896、#195700）。Web テストを回しているチーム向けの 1 行情報。

---

## 取得できなかった URL

- https://workspaceupdates.googleblog.com/search/label/Gemini （ENOTFOUND。ネットワークの許可リストにないためと推測）
- https://nextjs.org/blog （ENOTFOUND。同上）
- 以下は、前回までに ENOTFOUND だったので今回は試していない: github.blog / docs.github.com / docs.cloud.google.com（GCP リリースノート）/ blog.cocoapods.org / nulab.com / developer.nulab.com / modelcontextprotocol.io / firebase.google.com / flutter.dev
- Gemini / Google Workspace の 12 月の更新は、一次情報で確認できていない。Web 検索でも 2026 年 12 月付けの告知は見つからなかった（検索結果は 2025 年以前や 2026 年 4 月などの記事のみ）。

## 一部だけ確認したもの

- https://code.claude.com/docs/en/changelog （先頭 10 万字。先頭が 2.1.334 であることを確認）
- https://raw.githubusercontent.com/flutter/flutter/beta/CHANGELOG.md （先頭 10 万字。3.51 の項目はなく、先頭は 3.47 系。3.51 beta の中身は compare で確認した）
- https://github.com/vercel/next.js/releases/tag/v16.5.0 （先頭 10 万字）
- PR #197319 / #197318 / #305 は本文を確認したが、diff は表示されていない。要約はコミットメッセージと PR 本文に基づく

## 参照した一次情報 URL

- https://code.claude.com/docs/en/changelog
- https://code.claude.com/docs/en/code-review-local.md
- https://support.claude.com/en/articles/12138966-release-notes.md
- https://github.com/flutter/flutter/tags
- https://github.com/flutter/flutter/commits/stable
- https://github.com/flutter/flutter/compare/3.51.0-0.2.pre...3.51.0-0.3.pre
- https://raw.githubusercontent.com/flutter/flutter/beta/CHANGELOG.md
- https://github.com/flutter/flutter/issues/191072
- https://github.com/flutter/flutter/pull/197318
- https://github.com/flutter/flutter/pull/197319
- https://github.com/flutter/flutter/issues/197400
- https://github.com/dart-lang/sdk/tags
- https://github.com/CocoaPods/Specs/commits/master
- https://github.com/CocoaPods/blog.cocoapods.org/commits/master
- https://github.com/cli/cli/releases
- https://github.com/github/github-mcp-server/releases
- https://github.com/nulab/backlog-mcp-server/releases
- https://github.com/nulab/backlog-mcp-server/releases/tag/v0.24.1
- https://github.com/nulab/backlog-mcp-server/pull/304
- https://github.com/nulab/backlog-mcp-server/pull/305
- https://raw.githubusercontent.com/nulab/backlog-mcp-server/main/README.md
- https://github.com/actions/runner-images/issues
- https://github.com/anthropics/claude-code-action/releases
- https://github.com/vercel/next.js/releases
- https://github.com/vercel/next.js/releases/tag/v16.5.0
- https://github.com/vitejs/vite/releases
- https://github.com/vitejs/vite/releases/tag/v8.4.1

## 運用メモ

- 今回も、ツール実行のたびに PostToolUse フックのエラーが出た（`/root/.claude/hooks/wf-collector.py` が見つからない、`base64: invalid input`）。調査には影響していない。
