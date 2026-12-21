# trend-scout 調査メモ（2026-12-21 JST 実行）

- 対象期間: 前回レポート reports/2026-12-18.md の後（概ね 2026-12-18〜12-21）
- 前提: CLAUDE.md の評価基準・過去テーマ、backlog.md の候補・却下欄と照合して重複を除いた
- **結論: 新ネタは少ない。新規候補は 1 件（13 点）だけ。** 今回一番大きい動きは既存の保留候補「Skills over MCP」の GA と Team の既定 ON 予告（1/21）で、これは「既存候補の更新」に回した
- 一次情報で動いたもの:
  - Claude Code v2.1.353（GitHub Releases 上 12/18 20:34。タイムゾーン表記なし）
  - claude.com/changelog の 12/18 付け（Skills from MCP servers GA、Auto mode changes on February 16, 2027、Transfer files with connectors GA、self-hosted Agent Proxy beta ほか）と 12/19 付けの週まとめ
  - TypeScript 7.1.2（12/17、Latest。npm の latest も 7.1.2）
  - Flutter beta 3.52.0-0.2.pre（12/19、Dart 3.15.0-235.1.beta。stable は 3.50.3 のまま）
  - actions/runner-images #15557（12/18、Windows の MSYS2 既定が 2027-01-04 に UCRT64 へ）
- 変化なし: gh v2.108.0、GitHub MCP Server v2.4.1、Backlog MCP Server v0.25.0、Firebase CLI v16.0.1、Flutter stable 3.50.3

---

## 新規候補

### 1. TypeScript 7.1 が stable に: 7.0 から上げるときに見るもの（12/17）

- **概要**: Go 製ネイティブコンパイラの TypeScript 7 系で、7.1 が 12/17 に stable（GitHub Releases で v7.1.2 が Latest、npm の `latest` も 7.1.2。7.1.1 は 12/4 の RC）。二次情報によると、API の entry point 分割（`typescript/sync` / `async` / `fs` / `ast`）、Vue / Svelte などを扱う「content mappers」、`es2026` の target / lib 安定化、import attributes 付きの ambient module 宣言、`--disableDynamicImportExtensionRewriting`、実験的な WebAssembly パッケージが入った。
  - **注意**: 機能の中身は一次情報（devblogs.microsoft.com の "Announcing TypeScript 7.1"）を取得できず（ENOTFOUND）、検索結果の要約と InfoQ などの二次情報だけで確認した。GitHub のリリースページ本文は "Downloads are available on npm." だけ。
  - 性能: InfoQ は beta 時点の NestJS 35.3 万行のチェックで 7.0 が 4.95 秒、7.1 beta が 2.76 秒と報じている（二次情報。Microsoft 自身の代表値は未確認）。
- **なぜ今か**: 12/17 に stable になったばかりで、Web 担当がいつ上げるかを決める時期。
- **15 分構成案の骨子**:
  1. （3 分）TS 7 系（ネイティブ版）の現状と 7.1 の位置づけ。7.0 で上げた人／まだ 5.x の人の分岐
  2. （7 分）デモ: 社内の Web リポジトリ（または公開 OSS）で 7.0 → 7.1.2 に上げ、`tsc --noEmit` の時間と新しく出るエラーを比べる
  3. （5 分）上げるときの確認点 3 つ（`es2026` target、API を直接使うツールの entry point 変更、Vue / Svelte を使うなら content mappers の対応状況）
- **デモ案**: `npx tsc@7.0 --noEmit` と `npx tsc@7.1.2 --noEmit` を `time` で比較。差が小さければ「速くなった」と言わない（推測: 中小規模では差が見えにくい）
- **根拠 URL**:
  - https://github.com/microsoft/TypeScript/releases/tag/v7.1.2 （12/17 21:13 表示、Latest。一次）
  - https://github.com/microsoft/TypeScript/releases （7.1.1 RC が 12/4。一次）
  - https://registry.npmjs.org/typescript/latest （version 7.1.2。一次）
  - https://devblogs.microsoft.com/typescript/announcing-typescript-7-1/ （一次だが取得できず。タイトルは検索結果で確認のみ）
  - https://infoq.com/news/2026/11/typescript-7-1-beta （二次、未取得・検索要約のみ）
- **自己採点**: 新しさ 4 / 実務 2 / 15分 4 / デモ 3 = **13**
  - 素点は 5 / 3。機能の中身が二次情報だけなので、CLAUDE.md の規定どおり新しさ・実務を各 1 減点した
  - 実務: 参加者はモバイル（Flutter）中心で、Web 担当だけに効く。社内の Web が TS 7 系に上がっていなければ前提説明が増える（推測）
  - devblogs が読めて社内 Web が TS 7.0 以上なら 15 程度（推測）

---

## 既存候補の更新（短報）

### Skills over MCP（保留 14）: 12/18 に GA、**Team / Enterprise は 2027-01-21 に既定 ON**
- claude.com/changelog（12/18）: Pro / Max / Ultra は ON（スイッチなし）。Team / Enterprise は現在 OFF で、2027-01-21 に「eligible Team and Enterprise members」で既定 ON。v2.1.353 の先頭行も "Skills from MCP servers are now generally available"
- docs（code.claude.com/docs/en/mcp「Use skills from MCP servers」節、原文確認）:
  - 最低版: MCP skills は v2.1.331 以上、claude.ai コネクタの skills は v2.1.347 以上（backlog の「2.1.332 以上で統一」方針は維持でよいと思う。docs のトラブルシュート表に「v2.1.331 で View skills が出なければ 2.1.332 以上へ」とある）
  - 止めるには 1/21 までに **2 つとも** 変更: (1) Owner が Organization settings > Connectors の Skills over MCP で **Keep disabled**、(2) managed settings で `disableDirectMcpSkills: true`。(2) を未設定のままだと、terminal / VS Code / ローカル Desktop で v2.1.347 以上なら自分で足したサーバー・plugin サーバーの skills が ON になる
  - 名前は `<server>:<skill>`（例 `/docs:pdf`）。permission rule は `Skill(mcp__docs__*)`（deny / ask / allow）、`Skill(docs:pdf)`。allow は user / managed 設定でのみ有効、コネクタ・`.mcp.json`・plugin サーバーには効かない
  - auto mode では classifier が skill を読まずに判断。ask ルールか「Restrict to Always ask」なら auto / bypass でも毎回確認
  - Anthropic のスキャンは一部コネクタのみ、`claude mcp add` のサーバーはスキャンなし。"Skills can direct Claude to run code. Servers can change skills at any time."
  - 非対応: `claude -p`、GitHub Actions、Agent SDK、scheduled task、Projects スレッド、custom `ANTHROPIC_BASE_URL` / `apiKeyHelper`、feature flag fetching OFF（telemetry OFF の環境は使えない）
  - モデル要件: Fable、または Opus 4.8 / Sonnet 5 / Haiku 5.5 以降
- **提案（リード判断）**: 軸を「1/21 に Team で既定 ON になる MCP skills: 何が起きるか、止め方、`Skill(...)` ルールでの絞り方」に変えれば、新しさ 5 / 実務 3 / 15分 4 / デモ 2〜3 = 14〜15（推測）。デモは Owner ON か `disableDirectMcpSkills: false` が要るので社内 Team アカウントでは不可の可能性が高い。TOP3（許可確認）構成 3 と `Skill(mcp__*)` ルールの部分が重なる
- **周知（勉強会とは別、急ぎ）**: Owner / インフラへ「1/21 に MCP skills が既定 ON。止めるなら Keep disabled と `disableDirectMcpSkills: true` の両方を 1/21 まで」
- 根拠: https://claude.com/changelog/skills-from-mcp-servers-are-generally-available （12/18）、https://code.claude.com/docs/en/mcp#use-skills-from-mcp-servers 、https://github.com/anthropics/claude-code/releases/tag/v2.1.353

### TOP1 `/code-review`（17）
- v2.1.353 に `/loop` / ローカル `/code-review` / REVIEW.md の行はなし（照合済み）。`--stack` は 12/19 の週まとめにも掲載（"Review a branch and the branches it's stacked on in one run"）→ docs 掲載の有無は未確認、想定問答のまま
- "[Code Review] Changed Code Review to stop looking for errors your compiler or type checker would catch" は **マネージド Code Review** 側の行。ローカル `/code-review` に及ぶかは不明（推測で混同しない、想定問答のみ）
- 起動時のフォルダ信頼ダイアログが「信頼するフォルダ / リポジトリだけ + 警告 1 つ + docs リンク」に変更 → スクショを使うなら撮り直し
- 2.1.352 固定案には影響なし

### TOP3 許可確認（16）
- v2.1.353 の Changed 行で関係するもの（原文確認）:
  - "Changed `disableAllHooks`, `disableSkillShellExecution` and `"skipWebFetchPreflight": false` in user settings to win over a project's `.claude/settings.json`, but not over `settings.local.json`" → 構成 3「`disableSkillShellExecution` との使い分け」に 1 行で効く
  - "Changed auto mode to show Claude the block rules from your settings (`permissions.deny`, `autoMode.soft_deny`, `autoMode.hard_deny`)" → 想定問答
  - "Added `ctrl+x d` to deny a blocked site or command and go on to the next prompt" → 想定問答
  - "Changed `mcp_tool` hooks to block the action they guard in some cases when their server's connection or session is lost; set `"onFailure": "continue"`" → 想定問答
  - Bash の確認画面: 相対パスの `rm -rf build` では実行フォルダを表示（Improved）
  - "Fixed `find` commands ... using both `-prune` and `-delete` ... such commands are now refused"
- MCP 引数ルールの docs 食い違い（12/18 指摘）は今回未再確認

### 次点 VS Code ターミナル読み取り（16）
- "[VSCode] Changed Claude's tools for listing your open tabs and reading recent terminal commands to also work with telemetry off, and the first one also on Bedrock, Vertex and Foundry" → backlog の制約「telemetry OFF/Bedrock で不可」のうち、**telemetry OFF の制約が 2.1.353 で外れた**（ターミナル読み取りの Bedrock は依然対象外と読める）。デモは 2.1.353 以上を推奨（推測）
- VS Code の diff 関連修正が複数（承認直後の rejected change 書き込み、slow remote での diff 表示など）

### cloud scheduled task（保留 13）
- [Claude Code on the web] scheduled task の通知で「開始したが失敗した」も通知可能に、`with-network-secrets`（setup script で社内レジストリ等の network secrets を使う）追加、一覧で 20 件超を見落とす不具合修正
- cloud session から DSA / 旧 DH のみのサーバーへの接続は 2027-01-04 以降終了（周知 1 行）

### plugin 配布（保留 10）
- [VSCode] `/plugin install <plugin>@<marketplace>` 等で install 手順が開くように。点は動かないと思う

### GitHub Actions ランナーイメージ（15）
- #15557（12/18 Announcement）: Windows の既定 MSYS2 環境が 2027-01-04 に MINGW64 → UCRT64。社内 CI が Windows ランナーで MSYS2 を使う場合のみ 1 行
- #15554 / #15553 は Xcode 27 の不具合報告（Announcement ではない）

### 却下済み「Claude『Send files to connected apps』（beta）」の再評価メモ
- 12/18 に GA（"Transfer files with connectors"）。Claude Code（terminal / VS Code、v2.1.333 以上）でも使える（docs mcp「Send files to a connector」）が、Team / Enterprise は既定 OFF で Owner が「File uploads to connectors」を ON にする必要あり、対象は「ファイル対応を入れた Directory コネクタ」のみで具体名なし、Claude Code on the web 非対応
- 却下理由（Owner 有効化が必要）は解消していないので **却下のまま** が妥当。Owner 確認リストに追加でよい。参考 5/1/3/2=11
- 根拠: https://claude.com/changelog/files-now-work-with-connectors （12/18）

---

## 周知候補（勉強会ネタではない）

1. **auto mode は 2027-02-16 からサーバー側チェック必須**（claude.com/changelog 12/18、Deprecated）。Claude Code 2.1.345 以上、Desktop 19.9903.1 以上、Agent SDK TS 0.3.345 / Py 0.2.192 以上、GitHub Actions は `@v1` か v1.0.298 以上。`CLAUDE_CODE_AUTO_MODE_SERVER=0` は 2.1.345 以上で効かない。gateway / proxy はリクエスト・レスポンスを改変せず Claude モデルへ通す必要。Team が対象かは明記なし（全利用者向けの書きぶり）。12/8 却下「auto mode の安全チェックがサーバー側審査に移る」の続報なので勉強会ネタにはしない。根拠 https://claude.com/changelog/auto-mode-changes-february-16
2. **MCP skills の Team 既定 ON（2027-01-21）**: 上記「既存候補の更新」参照
3. v2.1.353: `ANTHROPIC_AUTH_TOKEN` + custom `ANTHROPIC_BASE_URL` のとき `x-api-key` を付けなくなった（プロキシが 401 を返すなら `ANTHROPIC_API_KEY` 等を設定）。社内プロキシ確認事項（前回 2）と一緒に
4. v2.1.353: 2027-01-06 から native install はリリースチャネルが 2.1.353 より前に戻っても版を下げない

## 見送り（候補にしていない）

- Google Antigravity の Swarm / Orchestrator（cloud.google.com ブログ 12/16）: Gemini Enterprise 経由の Antigravity が前提で、社内の Workspace の Gemini とは別契約（社内利用は未確認）。Gemini CLI → Antigravity 移行は 11/24 に却下済みで軸が近い。参考 4/1/3/2=10。根拠 https://cloud.google.com/blog/topics/developers-practitioners/run-swarm-and-orchestrator-in-antigravity-as-a-team
- self-hosted Agent Proxy（beta、12/18）: self-hosted runner と Claude Tag（Slack、12/9 却下）が前提
- Saved logins / 認証コード入力 / secure form（browser tasks、12/18）: Saved logins は Team 対象外・米国のみ。開発業務に直結しない
- Project tags GA、Smart Reports MCP、Personal Finance privacy mode: Enterprise 向けか開発に無関係
- MCP connector の画像返却（Messages API beta、12/18）: API 利用前提（Async tools と同じ理由）
- Next.js v16.5.3（12/17）: backport のみ。Vite 8.4.4（12/15）: 修正のみ
- VS Code 1.151.1（12/19）/ 1.151.0（12/15）: 本文を一次情報で確認できず（code.visualstudio.com は試していない）
- Flutter beta 3.52.0-0.2.pre（12/19）: beta の変更内容を一次情報で確認できず。stable 変化なし

---

## 取得できなかった URL

- ENOTFOUND（ネットワーク許可外とみられる）:
  - https://github.blog/changelog/
  - https://devblogs.microsoft.com/typescript/
  - https://developers.google.com/gemini-code-assist/resources/release-notes
  - https://gemini.google/release-notes/
- 403: https://www.npmjs.com/package/typescript?activeTab=versions （registry.npmjs.org で代替）
- 一部だけ取得:
  - https://github.com/anthropics/claude-code/releases （一覧は途中まで。v2.1.353 はタグページで追加取得）
  - https://code.claude.com/docs/en/mcp （約 20 万文字。offset 100000 以降を保存ファイルで読み、skills 節を確認）
  - https://raw.githubusercontent.com/flutter/flutter/beta/CHANGELOG.md （stable 系の記載のみで beta の情報なし）
  - https://raw.githubusercontent.com/dart-lang/sdk/main/CHANGELOG.md （先頭のみ。3.15.0 / 3.14.0 は Unreleased 表記）
  - https://cloud.google.com/blog/ （一覧に日付表示なし）
- 試していない: workspace.google.com、workspaceupdates.googleblog.com、docs.github.com、code.visualstudio.com、dart.dev、firebase.google.com（前回までの ENOTFOUND 継続と、今回 Google 系 2 ホストが ENOTFOUND だったため）

## 運用メモ
- 今回も PostToolUse フックのエラー（`/root/.claude/hooks/wf-collector.py` が見つからない、`base64: invalid input`）が毎回出た。調査には影響なし
