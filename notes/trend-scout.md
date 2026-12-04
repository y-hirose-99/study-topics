# trend-scout 調査メモ 2026-12-04（JST）

- 対象期間: 前回レポート（reports/2026-12-03.md、12/3 朝 JST）以降〜2026-12-04
- 前提として読んだもの: CLAUDE.md / backlog.md / reports/2026-12-03.md / 前回の notes/trend-scout.md
- 結論: **新規候補は 1 件（13 点、弱い）。** 12/3 に Claude Code が 2.1.335 と 2.1.336 の 2 本を出しており、一次情報の更新はほぼこれに集中している。大半は既出候補の更新として下に書いた。
  - Flutter 3.50.2 は**まだ出ていない**。gh / GitHub MCP Server も前回から変化なし。
  - Backlog MCP Server は v0.24.2（12/3）が出たが、内部向けの export 追加だけ。
  - CocoaPods/Specs の 12/3 付けは `[Delete]` 1 件だけで、`[Add]` はない（read-only 化の傍証にはなるが、断定はできない）。
  - Gemini / Google Workspace は今回もドメインに届かず、確認できていない。

---

## 新規候補

### N1. `claude mcp add --web`: ターミナルからリモート MCP サーバーを claude.ai のコネクタとして登録する

- **概要**: Claude Code 2.1.335（2026-12-03）で `claude mcp add --web` が入った。リモート MCP サーバーを「その端末のローカル設定」ではなく claude.ai のコネクタとして追加する（changelog 原文: "Added `claude mcp add --web` to add a remote MCP server as a claude.ai connector from your terminal, on paid plans"）。一度登録すれば、claude.ai の Web・モバイル・cloud セッションからも同じサーバーを使える、という使い分けの話になる（推測。changelog には登録先しか書かれていない）。
- **一次情報 URL**:
  - https://code.claude.com/docs/en/changelog （2.1.335 の Added）
- **日付**: 2026-12-03（2.1.335）
- **想定 15 分構成**:
  1. （4 分）MCP サーバーの置き場所 3 種（ローカル `claude mcp add` / project の `.mcp.json` / claude.ai コネクタ）と、それぞれがどこで使えるか
  2. （6 分）デモ: 公開のリモート MCP サーバーを `--web` で登録し、claude.ai（ブラウザ）とターミナルの両方から呼ぶ
  3. （5 分）チームで使うときの注意（誰の権限で登録されるか、Owner の許可、API キーを持つサーバーは載せない）
- **デモ案**: 認証不要の公開リモート MCP サーバー 1 つを `claude mcp add --web` で登録 → claude.ai のコネクタ一覧に出ることを確認 → Web 版で 1 回呼ぶ。所要 30 分以内（ただし Team 組織での可否を先に確認すること）。
- **自己採点**: 新しさ 5 / 実務への効き 2 / 15 分で話せるか 3 / デモ映え 3 = **13**
- **懸念点**:
  - **docs に記載が見つからない**。mcp.md（全 19 万字のうち読めたのは先頭 10 万字と、後半の一部）・llms.txt・cli-reference.md を確認したが、`--web` の記述は見つけられなかった。根拠は changelog の 1 行だけ。
  - Team プランで、メンバーがカスタムコネクタを追加できるのか、Owner の操作が必要なのかが未確認（推測: 組織のコネクタは Owner が管理する設計なら、一般メンバーの `--web` は失敗するか個人用になる）。
  - 社内で使いたい MCP（Backlog MCP Server）は主にローカル（stdio）で動かすもので、リモート MCP の実需があるかは不明。Backlog MCP 候補（保留、16 点）や Skills over MCP（保留、14 点）と話題が近い。単独枠にするより、そちらの補足 1 枚に回す方が自然（提案）。
  - Projects / cloud scheduled task（いずれも保留）の「cloud 側で MCP を使う」話と混ざりやすい。

### 検討して新規にしなかったもの

| 対象 | 理由 |
|---|---|
| Claude Code 2.1.335 の `Interrupt` hook event | changelog に 1 行（"fires when a turn is interrupted and says whether a person, another session or the system stopped it"）。hooks.md の event 一覧（33 件）に未掲載で、入力項目もブロック可否も不明。単独では 15 分にならない。TOP3 の補足候補として下の U3 に回した |
| `/claude-api harness-audit`（2.1.335） | 古いモデル向けに書いたエージェントのハーネスコードを探して diff で直す。社内でエージェントのハーネスを書いている人がいるか不明で、対象者が狭い |
| 2.1.335/2.1.336 の小改善まとめ（Tab 補完、ファイルパスのクリック表示、`/help` の検索、Glob の高速化、WebFetch の 30 秒タイムアウト） | 寄せ集めで軸がない。却下済みの「`/usage` 改善」と同じ理由で弱い |
| 2.1.335 の `/desktop`（Linux） | Linux デスクトップ利用者が社内にいるか不明。中身が薄い |
| claude.com changelog の 12/1〜12/2 の項目（下の U8） | どれも管理者向けの設定や、製品の置き場所の変更。勉強会の 15 分にはならない |
| Gemini CLI v0.72.0（12/2） | 細かい修正のみ。Gemini CLI は 11/24 に却下済みで、却下理由（軸が定まらない）は変わらない |
| firebase-tools v15.38.0 / v15.38.1（GitHub Releases 上は 12/3） | Cloud Functions の Python 3.15 対応、`deploy --only` の修正、Secret Manager の値がデバッグログに出なくなった、など。Firebase CLI は 11/25 に却下済み。「Secret Manager の値がデバッグログに出ていた」は社内で Firebase を使っていれば周知候補（ページの年表示は取得結果で "2025" となっており、v15.37.0 との並びから 2026 年と推測、要確認） |
| Vite / TypeScript | Vite は v8.4.1（12/2）が最新のまま（前回確認済み）。TypeScript は 11/6 以降リリースなし |

---

## 既出の更新

### U1. 【TOP1 `/code-review`】2.1.335 で REVIEW.md まわりの誤表示を修正。docs は今日も「REVIEW.md を読まない」のまま

- **事実（一次情報）**
  - 2.1.335（12/3）: "Fixed `/code-review` with no target printing "REVIEW.md wasn't followed" in repos where only folders untouched by the committed changes have a REVIEW.md"。2.1.334 のフォルダ単位 REVIEW.md 対応の後始末。
  - 2.1.336（12/3）: "[VSCode] Fixed the result of `/code-review` and other skills that run in a sub-agent disappearing after a reload"。
  - code-review-local.md は 12/4 取得時点でも "It doesn't read `REVIEW.md`." のまま。changelog との食い違いは続いている。
- **影響**: 「デモは 2.1.332 固定・REVIEW.md 不使用」の推奨は変わらない。むしろ 2.1.333〜2.1.335 で REVIEW.md の挙動が毎回変わっており、固定の判断は妥当。点は 18 のまま（提案）。
- VS Code でデモする場合は、2.1.336 未満だとウィンドウのリロードでレビュー結果が消える。リハーサル中にリロードしないこと。
- **根拠 URL**: https://code.claude.com/docs/en/changelog / https://code.claude.com/docs/en/code-review-local.md

### U2. 【TOP3 許可確認との付き合い方】auto mode の審査範囲拡大、VS Code の許可文言、sandbox まわりの修正

- **事実（一次情報、すべて changelog）**
  - 2.1.336: "Changed auto mode to review more Bash and PowerShell commands"
  - 2.1.336: "[VSCode] Changed the "allow all edits" answer on permission prompts to say that it also allows deletes"
  - 2.1.336: "Fixed Claude often asking you to approve commands such as `npm install` that could not work because managed settings give the sandbox no network access"
  - 2.1.336: "Fixed a plugin's hooks sometimes being dropped after `/reload-plugins`"
  - 2.1.335: `Interrupt` hook event を追加（turn が中断されたときに発火し、誰が止めたかを渡す）。**hooks.md には未掲載**
  - 2.1.335: VS Code のモードメニューで "Edit automatically" が "Accept edits" に改名
- **影響**: 構成は変えなくてよい（提案）。VS Code でデモするなら、「allow all edits は削除も許す」という 2.1.336 の文言変更は、deny を書く理由の補強として 1 行使える。モード名は "Accept edits" に揃える。`Interrupt` hook は docs 未掲載なので紹介しない。点は 16 のまま。
- **根拠 URL**: https://code.claude.com/docs/en/changelog / https://code.claude.com/docs/en/hooks.md （`Interrupt` が載っていないことの確認）

### U3. 【次点 VS Code 拡張】2.1.335/2.1.336 で VS Code 関連の変更が大量

- 2.1.336 の Added: MCP ツール行に "Request"（Claude がサーバーに何を送ったかを見る）、画像プレビューの "Open in editor"、サインイン画面の "Try again"。Improved は 30 件中 25 件ほどが VS Code。
- 2.1.335: セッションを plan mode のままリロード後も再開、`claudeCode.newLook` がチェックボックスに、Windows のショートカットが Alt+Y / Shift+Alt+Y に変更。
- 2.1.335 で日本語 IME の不具合修正が 2 件（未確定の日本語入力で permission prompt がキーを受け付けない件、new look で最初の日本語の単語が化ける件）。**日本語環境でデモするなら 2.1.335 以上が安全。**
- 「Fix with Claude Code」「Resolve Merge Conflicts」自体への変更は見当たらない。点は 16 のまま（提案）。
- **根拠 URL**: https://code.claude.com/docs/en/changelog

### U4. 【保留 cloud scheduled task / Projects】cloud 側の修正と、`.claude/skills` の plugin 読み込み

- 2.1.336: "Fixed new cloud scheduled tasks made with `/schedule` moving an hour when daylight saving starts or ends"。"[Claude Code on the web] Improved editing a scheduled task's GitHub trigger: its repository menu now lists the task's own repositories first"。
- 2.1.335: `/schedule` が組織の self-hosted environment を一覧に出さなかった不具合の修正。
- 2.1.335: "Added support for cloud sessions loading the plugins and mods in a repository's `.claude/skills`; a hook that reaches out of its plugin's folder with `../` fails there and can block shell commands"。**Projects 候補の注意書き「cloud スレッドは permission rules / hooks を読まない」と関係しそうだが、これは plugin 同梱の hook の話で、repo の settings の hooks が読まれるようになったとは書いていない。混同しない。**
- 点は両候補とも 13 のまま（提案）。日本は夏時間がないので DST 修正の影響はない。
- **根拠 URL**: https://code.claude.com/docs/en/changelog

### U5. 【保留 Backlog MCP Server】v0.24.2（12/3）は tool factory の export だけ

- リリースノートは 1 行: "Export the get_issue_context tool factory by @katayama8000 in #306"。利用者から見える挙動の変更はない（推測。export の追加はライブラリとして組み込む人向け）。
- 点・条件は変わらない（16、社内許可待ち）。デモは v0.24.1 以上で可。
- **根拠 URL**: https://github.com/nulab/backlog-mcp-server/releases/tag/v0.24.2 / https://github.com/nulab/backlog-mcp-server/releases

### U6. 【次点・条件付き runner-images】macOS 15 イメージの廃止予告（#15456、12/3）

- **事実（一次情報）**: Announcement #15456（12/3 起票）。`macos-15` / `macos-15-xlarge` / `macos-15-intel` / `macos-15-large` が対象。**deprecation 開始は 2027-08-02、brownout は 2027-11 に数回、完全廃止は 2027-11-29。** 移行先は `macos-26` / `macos-latest`、`macos-15-xlarge` → `macos-26-xlarge`、Xcode 27 を使うなら `xcode-27` 系も。
- issue 本文の「Runner images affected」に Ubuntu / Windows / Xcode 27 も並んでおり、本文と矛盾している（#15314 と同様の書き方の乱れ）。タイトルの範囲（macOS 15）だけを書く。
- **影響**: 時期が 1 年近く先で、今すぐの作業はない。Flutter の iOS ビルドを `macos-15` で回しているなら「`macos-latest` に頼っているか、15 を固定しているか」を棚卸しする材料として 1 行足せる程度。点は 15 のまま（提案）。
- **根拠 URL**: https://github.com/actions/runner-images/issues/15456

### U7. 【保留 SwiftPM 移行】CocoaPods/Specs の 12/3 は `[Delete]` 1 件だけ

- CocoaPods/Specs master: 12/3 付けは `[Delete] BeiZiSDK-iOS 5.6.0.2` の 1 件のみ。`[Add]` は 12/2 付け（HyperSDK 2.2.10.1 など）が最後。12/4 付けはまだない。
- 前回メモの「12/3 以降に `[Add]` がなければ止まったとみなしてよい」に照らすと、**read-only 化された可能性が高い（推測）**。ただし 1 日分しか見ておらず、`[Delete]` を誰がどの経路で出したかも確認していないので、「止まった」と断定はしない。ブログリポジトリは今も 7185b3b（11/2）が最新で、切り替えの告知記事はない。
- 点は 13 のまま（read-only の有無で変わるのは冒頭 1 枚）。
- **根拠 URL**: https://github.com/CocoaPods/Specs/commits/master / https://github.com/CocoaPods/blog.cocoapods.org/commits/master

### U8. 【保留 Computer use / Projects などの Owner 確認事項】claude.com changelog の新項目

- support.claude.com のリリースノート URL は、今回 **claude.com/changelog への 302 リダイレクト**になっていた（情報源の URL が変わった）。
- 前回以降に確認できた項目（日付は changelog 表示どおり）:
  - 12/2「Control mobile app access for your organization」: "Owners on Team and Enterprise plans can restrict or block access to their organization from the Claude mobile apps." → Owner 確認事項に 1 つ追加できる。
  - 12/2「Block files and email by sensitivity label, now generally available」（Microsoft 365 / Purview。社内は Google Workspace なので関係は薄い）
  - 12/2「Access to Claude Science is moving into Claude」（beta）
  - 12/1「Claude Design has moved into Claude」: "The standalone site at claude.ai/design will close on December 14, so move or download your projects before then." → **社内で claude.ai/design を使っている人がいれば 12/14 までに移すよう周知（勉強会ネタではない）。**
  - 12/1「Claude Managed Agents for Amazon Bedrock is now available in beta」、「Claude is now available on Apple Watch」
  - 11/30「Claude auto-connect is now generally available」（一覧の要約では 12/1 と出たが、項目本文の取得では Nov 30。日付は 11/30 と読む）
- Projects（12/9 既定 ON）に関する新しい告知はない。
- Claude Code 側でも 2.1.335/2.1.336 で「macOS の computer use の安全ルール更新」「承認は 2 時間使わないと失効」が入ったが、**これは Claude Code の computer use の話で、保留中の Claude アプリの Computer use（Team / Enterprise beta、Claude Code 非対応）とは別物**。混同しない。
- **根拠 URL**: https://claude.com/changelog （旧 https://support.claude.com/en/articles/12138966-release-notes.md からリダイレクト）/ https://code.claude.com/docs/en/changelog

### 変化なし（確認済み）

| 対象 | 最新 | 前回からの変化 |
|---|---|---|
| Claude Code | **2.1.336（12/3）**、2.1.335（12/3） | あり（U1〜U4、N1）。changelog は先頭 10 万字を確認 |
| Flutter stable | 3.50.1（11/19） | なし。stable の最新コミットは今も 3.50.1 の changelog（11/19）。**3.50.2 は未リリース** |
| Flutter beta | 3.51.0-0.3.pre（12/2） | なし |
| flutter/flutter#197400 | open、Backlog | 12/3・12/4 のコメントなし、3.50.2 の言及なし |
| Dart | dev 3.15.0-212.0.dev（12/4） | stable の新リリースなし（dev のみ） |
| gh CLI | v2.106.0（11/25） | なし（`gh event` は preview のまま） |
| GitHub MCP Server | v2.3.0（11/24） | なし（skills の変更もなし） |
| Backlog MCP Server | v0.24.2（12/3） | U5 |
| claude-code-action | v1.0.294（12/3）、v1.0.293（12/3） | リリースノートなし（compare リンクのみ）。中身は未確認 |
| runner-images | #15456（12/3） | U6 |
| Vite | v8.4.1（12/2） | なし |
| Gemini CLI | v0.72.0（12/2）、v0.73.0-preview.2（12/2） | 却下済みの範囲内 |

---

## 周知向け（勉強会ネタではない）

- **Claude Design の単体サイト（claude.ai/design）が 12/14 で閉鎖。** 使っている人はそれまでにプロジェクトを移すかダウンロードする（U8）。
- **日本語環境の VS Code 拡張で、IME 入力まわりの不具合が 2.1.335 で 2 件直った。** 日本語入力中に permission prompt が反応しなくなる人は更新を勧める（U3）。
- 前回からの継続: Flutter 3.50 + gen-l10n の非英語ロケール失敗（3.50.2 未リリース）、#197400（3.50.2 未リリース）。

---

## 取得できなかった URL

DNS 解決エラー（ENOTFOUND）。ネットワークの許可リストに入っていないためと推測。
- https://workspaceupdates.googleblog.com/ （Gemini / Google Workspace の 12 月の更新は今回も確認できていない。Web 検索でも 2026 年 12 月付けの一次情報は見つからなかった）
- https://support.google.com/a/table/7314896?hl=en （Workspace の「What's new」表。今回初めて試した）

前回までに ENOTFOUND だったので、今回は試していない: nextjs.org / github.blog / docs.github.com / docs.cloud.google.com / blog.cocoapods.org / nulab.com / developer.nulab.com / modelcontextprotocol.io / firebase.google.com / flutter.dev

## 一部だけ確認したもの

- https://code.claude.com/docs/en/changelog （全 156 万字のうち先頭 10 万字。2.1.336 / 2.1.335 / 2.1.334 の見出しまで）
- https://code.claude.com/docs/en/mcp.md （全 19 万字。先頭 10 万字では `--web` の記述なし。後半は取得ツールが本文をそのまま返しただけで、`--web` の有無を判定できなかった）
- https://code.claude.com/docs/en/hooks.md （全 30 万字。先頭 20 万字と event 一覧表に `Interrupt` なし。残り 10 万字は判定できなかった）
- https://code.claude.com/docs/en/cli-reference.md / https://code.claude.com/docs/en/remote-control.md （取得はできたが、取得ツールが本文をそのまま返し、`--web` の有無を判定できなかった）
- https://github.com/firebase/firebase-tools/releases （年の表示が "2025" と返ってきた。v15.37.0 との並びから 2026 年と推測）

## 参照した一次情報 URL

- https://code.claude.com/docs/en/changelog
- https://code.claude.com/docs/en/code-review-local.md
- https://code.claude.com/docs/en/mcp.md
- https://code.claude.com/docs/en/hooks.md
- https://code.claude.com/docs/llms.txt
- https://claude.com/changelog
- https://github.com/flutter/flutter/tags
- https://github.com/flutter/flutter/commits/stable
- https://github.com/flutter/flutter/issues/197400
- https://github.com/dart-lang/sdk/tags
- https://github.com/cli/cli/releases
- https://github.com/github/github-mcp-server/releases
- https://github.com/nulab/backlog-mcp-server/releases
- https://github.com/nulab/backlog-mcp-server/releases/tag/v0.24.2
- https://github.com/CocoaPods/Specs/commits/master
- https://github.com/CocoaPods/blog.cocoapods.org/commits/master
- https://github.com/actions/runner-images/issues?q=is%3Aissue+label%3AAnnouncement
- https://github.com/actions/runner-images/issues/15456
- https://github.com/anthropics/claude-code-action/releases
- https://github.com/vitejs/vite/releases
- https://github.com/google-gemini/gemini-cli/releases
- https://github.com/firebase/firebase-tools/releases
- https://github.com/microsoft/TypeScript/releases

## 運用メモ

- 今回も、ツール実行のたびに PostToolUse フックのエラーが出た（`/root/.claude/hooks/wf-collector.py` が見つからない、`base64: invalid input`）。調査には影響していない。
- support.claude.com のリリースノートが claude.com/changelog にリダイレクトされるようになった。次回からは claude.com/changelog を直接見る。
- code.claude.com の長い docs（mcp.md / hooks.md / cli-reference.md）は、取得ツールが要約せず本文を返すことがあり、特定の文字列の有無を確かめにくい。docs への新機能の反映確認は、次回 critic 側で別の方法（raw テキストの検索など）で再確認してほしい。
