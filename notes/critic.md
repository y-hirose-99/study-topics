# critic レビュー 2026-12-03（JST）

- 対象: notes/trend-scout.md（新規なし、更新 U1〜U5 と周知）、notes/practitioner.md（新規なし、Backlog MCP の更新と事実確認）
- 前提として読んだもの: CLAUDE.md / backlog.md / reports/2026-12-02.md
- 両担当とも新規候補を無理に出さなかった。この判断は妥当。

## 判定サマリ

| # | 対象 | 判定 | 推奨スコア（新しさ/実務/15分/デモ） | 一言 |
|---|---|---|---|---|
| 1 | TOP2 Flutter 3.50 移行 × gen-l10n 不具合（#191072） | **据え置き 17（構成は変更が必須）** | 5 / 4 / 4 / 4 = 17 | 案 (c) を採用。3 つ目の落とし穴を gen-l10n にし、ja ロケールで再現させて回避策を見せる。3.50.1 に固定する |
| 2 | Backlog MCP Server × v0.24.1 `get_issue_context` | **条件付き（保留のまま 16 に上げる）** | 3 / 5 / 4 / 4 = 16 | 既定で issue toolset に入る（コードで確認）。practitioner の構成案 3 番目の「read-only 運用」は事実誤認なので直す |
| 3a | Next.js v16.5.0 stable | **却下（据え置き）** | 参考 2 / 2 / 3 / 3 = 10 | stable にはなったが、社内で使っているか未確認。軸になる機能もない |
| 3b | CocoaPods trunk read-only | **据え置き（未確認のまま）** | SwiftPM 移行候補は 13 のまま | 12/2 付けの `[Add]` が残っている。12/3 付けのコミットはない。切り替わったとは書かない |
| 3c | flutter_tools #197400（git remote URL の認証情報） | **候補にしない（周知のみ）** | — | stable のリリースはまだ。アドバイザリもない。「脆弱性」と書かない |

---

## 1. TOP2「Flutter 3.50 に上げるときに踏むもの」と flutter/flutter#191072

### 一次情報で確認した事実
- #191072「gen-l10n should support Standalone UI packages」は、**11/23 に #194500 でクローズ（completed）**。3.47.0 で起票され、P1。メンバーの mbcorona が "The gen-l10n template hardcodes the flutter_localizations import and a fixed delegate list" と、ソースから確認している。
- **英語以外のロケールで失敗する件は、コメント欄の報告だけではない。公式の breaking-changes ドキュメント（TOP2 の根拠 URL そのもの）に「Apps that use gen-l10n」の節があり、明記されている。**
  - 3.50 の `flutter gen-l10n` は、まだ `flutter_localizations` を import する。`flutter analyze` で `deprecated_member_use` が出る。
  - 非推奨の delegate は `material_ui` の `MaterialLocalizations` を提供しない。英語は既定値にフォールバックするので動くが、"non-English locales fail at runtime if you use `AppLocalizations.localizationsDelegates`"。
  - 回避策は 2 つ。(1) `AppLocalizations.delegate` と `GlobalMaterialLocalizations.delegates`（material_ui 側）で delegate リストを組む。(2) `l10n.yaml` の `header` で `deprecated_member_use` を無視して再生成する（修正版に上げたら外す）。
  - "Until Issue 191072 (PR 194500) lands in a stable release" とあり、修正の入る版数は書かれていない。
  - → trend-scout の「メンテナの再現確認までは読めていない」は、公式ドキュメントで裏付けが取れた。**前回までのレビュー（critic を含む）は、TOP2 の根拠 URL にこの節があることを見落としていた。**
- 修正の取り込み状況
  - beta: #197318 が 11/24 にマージされ、**3.51.0-0.3.pre に収録**（compare で確認。3 コミットのうちの 1 件）。
  - stable: #197319 が `flutter-3.50-candidate.0` に 11/24 にマージ（200ca52）。**stable ブランチの先頭は今も "[3.50] Changelog for 3.50.1"（11/19、ae9b586）で、3.50.2 は出ていない。**
  - candidate ブランチには 12/2 にも cherry-pick が 5 件入っている（Dart DEPS 更新、認証情報の除去 f09877c、Xcode の一時ディレクトリでのクラッシュ修正 c8466c6 など）。3.50.2 は近いと推測する。ただし日付の根拠はない。

### 判定: 据え置き 17。ただし構成の変更は必須
- **案 (c) を採る。(a) と (b) は採らない。**
  - (a) l10n なしのアプリにすると、社内アプリにいちばん効く落とし穴を隠すことになる。社内アプリは日本語ロケールのはずなので、英語以外で失敗するのは「ほぼ全員が踏む」話になる（推測。社内アプリが gen-l10n を使っているかは未確認）。
  - (b) 3.50.2 の時期は読めない。待つ理由もない。3.50.2 が出たら「上げれば直る」を最後に 1 行足すだけで済む。
- **構成案（修正版）**
  1. （3 分）3.44 → 3.47 → 3.50 の経緯。「今は非推奨の警告だけでビルドは壊れない。**ただし l10n を使うアプリは別**」まで言う
  2. （8 分）デモ: **3.50.1 に固定**した、l10n 入り（ja / en）のサンプルアプリで `dart fix` → `flutter pub add material_ui` → `flutter gen-l10n` → ビルド。英語では動き、ja では Material のローカライズで失敗する様子を見せる。その後、公式の回避策 (1) で直す
  3. （4 分）落とし穴 3 つ: `ambiguous_import` / 共通パッケージの major bump / gen-l10n（修正は 3.50.2 以降の予定。版数は出てから書く）
- **削るもの**: 3.50.1 の Android ビルド修正 2 件は、「3.50.0 は使わず 3.50.1 以上にする」の 1 行にまとめる。要点を 3 つに収めるためで、残すと 15 分を超える。
- **必ずやること・言わないこと**
  - ja ロケールで何が起きるか（例外、警告ログ、表示の崩れのどれになるか）は**リハーサルで確認する**。ドキュメントは "fail at runtime" としか書いていない。issue の Hebrew の例は warning ログ。「クラッシュする」とは断定しない。
  - 発表日までに 3.50.2 が出ていたら、デモは 3.50.1 で見せたうえで「3.50.2 に上げて回避策を外す」を最後の 1 枚にする。3.50.2 に修正が入ったかは、そのリリースノートで確かめてから書く（candidate ブランチに入っていても、リリースへの収録は確定ではない）。
  - 回避策 (2)（lint を黙らせる header）だけで済ませない。警告は消えても、ロケールの失敗は直らない（issue で BiAksoy も指摘している）。
- **スコア**: 新しさ 5 / 実務 4 / 15 分 4 / デモ 4 = **17**
  - 実務は 4 のまま。参加者全体ではモバイルは一部なので 5 にはしない。
  - デモ映えは「失敗して直す」が見せ場になるのでプラス要素はある。ただ、再現の仕方がまだリハーサル前なので 4 に留める。

### 根拠 URL
- https://github.com/flutter/flutter/issues/191072
- https://raw.githubusercontent.com/flutter/website/main/sites/docs/src/content/release/breaking-changes/material-ui-and-cupertino-ui.md （「Apps that use gen-l10n」の節）
- https://github.com/flutter/flutter/pull/197318
- https://github.com/flutter/flutter/pull/197319
- https://github.com/flutter/flutter/compare/3.51.0-0.2.pre...3.51.0-0.3.pre
- https://github.com/flutter/flutter/commits/stable
- https://github.com/flutter/flutter/commits/flutter-3.50-candidate.0

---

## 2. Backlog MCP Server v0.24.1 `get_issue_context`

### 「opt-in」の食い違いへの結論: 既定で有効になる（コードで確認）
- Releases の本文の "Add opt-in get_issue_context tool" は、**#304 の PR タイトルを自動で並べたもの**にすぎない。同じリリースに入った #305 で opt-in は撤廃されている。
- #305 のコミット 5d474ca の変更内容（10 ファイル、+68 / −55）を確認した。
  - `src/index.ts` から `EXPERIMENTAL_ISSUE_CONTEXT` のチェックを削除
  - `src/utils/toolsetUtils.ts` で、`issue` toolset が常に `getIssueContextTool` を含むようになった
  - テストでは `issue` と `all` に登録され、`wiki` には登録されない
  - `.env.example`、`README.md`、`README.ja.md` から「Experimental issue context tool」の節を削除
- `ENABLE_TOOLSETS` の既定は `all`（v0.24.1 の README）。**何も設定しなければ `get_issue_context` は有効**になる。
- README（v0.24.1 タグ）の issue toolset 一覧には `get_issue_context` がない。#304 で足した Experimental の節を #305 で消し、一覧への追加はしなかった。担当 2 人の「docs が追いついていない」は正しい。発表で「README を見て」とは言えない。

### practitioner の構成案の誤り（直すこと）
- 3 番目の「read-only のツールだけで使う運用」は、**toolset だけでは実現できない**。v0.24.1 の README の issue toolset には `add_issue` / `update_issue` / `delete_issue` / `add_issue_comment` などの書き込み系が入っている。README に read-only モードの記載もない。`ENABLE_TOOLSETS=issue` で絞っても、課題の削除はできてしまう。
  - 直し方（提案）: 「toolset で絞っても書き込み系は残る。クライアント側（Claude Code の permissions の deny）で `delete_issue` などを止める」と言う。Claude Code の MCP ツールの deny 書式は今回確認していないので、リハーサル前に docs で確かめる（推測）。
  - TOP3（許可確認の付き合い方）と同じ回にやるなら、deny の説明は TOP3 側に寄せる。
- 「v0.24.0 の document 本文置換は toolset で外す」は、document が別の toolset なので成り立つ（README の toolset の区分による）。

### スコア判定
- **新しさ 3**: 両担当とも 3 で一致していて、妥当。12/2 の新ツールだが、製品は 2025-04 からある定番で、追加は 1 ツールだけ。
- **実務 5（practitioner の 4 は採らない）**: 下げた理由の「API キー前提」は前回 5 を付けたときにも既にあった条件で、新しい事実ではない。Backlog は社内の主要ツール。実施できるかどうかは状態（保留）の側で管理する。
- **15 分 4 / デモ 4**: 1 回の呼び出しで課題・コメント・関連課題・出典リンクが返るので、見せ場ははっきりした。ただ README に載っていないので、リハーサルで最初にツール一覧を確かめる前提になる。5 にはしない。
- **合計 16（trend-scout の 16 と同じ、practitioner の 15 より 1 点高い）。状態は保留のまま**
  - 理由: API キー発行と外部 MCP 利用の社内許可が未確認。TOP3 と同点だが、条件が未解決なので TOP3 には入れない。
  - Dependabot 候補（GitHub MCP の toolset の話）とはどちらかに寄せる、という方針は継続する。

### 根拠 URL
- https://github.com/nulab/backlog-mcp-server/releases/tag/v0.24.1
- https://github.com/nulab/backlog-mcp-server/pull/304
- https://github.com/nulab/backlog-mcp-server/pull/305
- https://github.com/nulab/backlog-mcp-server/commit/5d474ca
- https://github.com/nulab/backlog-mcp-server/compare/v0.24.0...v0.24.1
- https://raw.githubusercontent.com/nulab/backlog-mcp-server/v0.24.1/README.md

---

## 3. その他

### 3a. Next.js v16.5.0 stable — 却下（据え置き）
- 確認できたこと: 12/2 公開で "Latest"。見出しになる機能紹介はない。
  - 変更: custom webpack の再導入（experimental、#99234）、`turbopackGc` を無効にできる（#100067。既定は ON、#101591）、Request Insights（#96924 / #97795）、route handler の自動圧縮（#101220）
  - 削除・挙動の変更: `--no-lint` 削除の移行ガイド（#102190）、`NODE_ENV=development` で build が早期に失敗（#102671）
- 却下理由
  - 再評価の条件（stable + 社内で使っている）のうち、後半が未確認。
  - Web 限定。15 分の軸になる機能もない。
  - 社内で使っていても「上げるときの確認点 2 つ」程度で、1 枠にならない。trend-scout の「13 程度」は高すぎると見る（参考 10〜12）。
  - 社内で Next.js を使っていると確認できたら、勉強会の枠ではなく `--no-lint` / `NODE_ENV` の 2 点を周知するのが妥当。
- 根拠: https://github.com/vercel/next.js/releases/tag/v16.5.0 （先頭 10 万字のみ確認）

### 3b. CocoaPods trunk の read-only — 据え置き（未確認）
- CocoaPods/Specs master の最新は 12/2 付けで、`[Add] HyperCardScan / HyperBiometric / HyperUPI / HyperSDK 2.2.10.1` と PrimerSDK の `[Deprecate]` が多数。12/3 付けのコミットはない。
- 時刻とタイムゾーンが表示されないので、「止まった」か「その日の終わりまで受け付けていた」かは区別できない（推測）。告知の新しい記事も、ブログリポジトリでは前回と同じく見当たらない（今回は再取得していない。担当の確認に依拠）。
- SwiftPM 移行候補は 13・保留のまま。レポートでは「read-only 化は 12/2 予定、切り替えは未確認」の書き方を続ける。次回、12/3 以降の `[Add]` がなければ「止まったと見られる」と書いてよい（trend-scout の確認方法に同意）。
- 根拠: https://github.com/CocoaPods/Specs/commits/master

### 3c. flutter_tools #197400 — 候補にしない（周知のみ）
- 正式タイトルは「[flutter_tools] Strip embedded credentials from SDK repository URLs」。P1、"found in release: 3.50"。
- `FlutterVersion.repositoryUrl` を解決するときや `FLUTTER_GIT_URL` を読むときに、userInfo やクエリが残る。出どころは `git remote get-url`、`bin/cache/flutter.version.json`、`VersionUpstreamValidator` / `FlutterValidator` の整形。
- 修正は master が #197219。beta は #197401 で 3.51.0-0.3.pre に収録。stable 向けは #197402（f09877c、12/2）が candidate ブランチにあるが、**リリースはまだ**。
- `flutter doctor` の出力に出るかは issue に明記されていない。trend-scout が推測と書いている点は適切。
- 周知文は「認証情報入りの URL で SDK を clone している人だけが対象。`flutter doctor -v` の出力を貼る前に URL を確認する」にとどめる。セキュリティアドバイザリはないので、「脆弱性」とは呼ばない。
- 単独で 15 分の枠にはならない。TOP2 にも入れない。要点 3 つの枠を圧迫するため。
- 根拠: https://github.com/flutter/flutter/issues/197400 / https://github.com/flutter/flutter/commits/flutter-3.50-candidate.0

### その他の更新（U5 など）
- TOP1 の `/code-review`（docs は REVIEW.md を読まないまま）は、担当の確認に依拠して 18 で据え置く。今回は再取得していない。
- 3.51.0-0.3.pre の Web テストのアセット再ダウンロードの修正（#196896）は、1 行の周知で足りる。

---

## 取得できなかった URL / 未確認事項
- 今回の critic の取得は、すべて成功した。nextjs.org / workspaceupdates.googleblog.com などの ENOTFOUND 系は、担当が既に失敗しているので再試行していない。
- 一部だけ確認したもの: https://github.com/vercel/next.js/releases/tag/v16.5.0 （先頭 10 万字。残り約 1 万字は未読）
- 未確認のもの
  - ja ロケールでの具体的な失敗の仕方（要リハーサル）
  - 3.50.2 の公開日と収録内容
  - Claude Code の MCP ツールの deny 書式
  - CocoaPods の切り替えの実時刻
- 運用メモ: 今回も、ツール実行のたびに PostToolUse フックのエラー（`/root/.claude/hooks/wf-collector.py` がない、`base64: invalid input`）が出た。レビューには影響していない。
