# practitioner 調査メモ 2026-11-30（JST）

- 対象期間: reports/2026-11-27.md 以降〜11/30
- 観点: 明日から業務で試せるか（新しさより持ち帰れるか）
- **結論: 対象期間（11/27〜11/30）に出た一次情報の新リリースはなし。** Claude Code（2.1.332）、gh（v2.106.0）、Flutter（3.50.1 / 3.51.0-0.2.pre）、Backlog MCP Server（v0.23.4）、claude-code-action（v1.0.290）、Firebase CLI（v15.37.0）、runner-images の Announcement（最新 #15397）は、どれも前回と同じ。
- その代わり、期間の直前（11/24）に出ていて backlog で未検討だった GitHub MCP Server v2.3.0 を、新規候補として 1 件だけ出す。期間外であることは明記する。
- 重複確認: backlog.md の候補・却下と、CLAUDE.md の過去テーマを確認済み。Skills over MCP（保留）の追記で触れられているのは GitHub MCP Server v2.2.0 だけで、v2.3.0 の alert 更新ツールとは別の話。

---

## 新規候補

### P1. Dependabot / code scanning のアラート棚卸しを Claude に任せる（GitHub MCP Server v2.3.0 の alert 更新ツール）

- **概要**: GitHub MCP Server v2.3.0（11/24）で、Dependabot / code scanning / secret scanning のアラートを**更新**するツールが入った（#3887 / #3888 / #3889）。これまでは一覧・取得だけだった。Claude Code から「アラートを一覧 → 影響を調べる → 担当者を付ける / 理由付きで dismiss する」までを会話で進められる。溜まりがちな Dependabot アラートの棚卸しに使える。
- **参加者が持ち帰れるもの**: GitHub MCP の `dependabot` toolset を有効にする設定 1 行と、棚卸し用のプロンプト 1 本
- **確認できた事実**
  - ツール名: `update_dependabot_alert`（PR #3887、11/19 にマージ）。必須は `owner` / `repo` / `alertNumber`、加えて `state` か `assignees`。dismiss の場合は理由が必須で、コメントは 280 文字まで。パラメータ名（`dismissed_reason` など）は PR 本文で確認できなかった。
  - code scanning 側は `update_code_scanning_alert`（README で確認）。secret scanning 側のツール名は、README の取得範囲で確認できなかった。
  - **既定では無効**。既定の toolset は `context` / `repos` / `issues` / `pull_requests` / `users` だけで、`dependabot` / `code_security` / `secret_protection` は opt-in。
  - 書き込み系ツールなので read-only モードでは除外される。権限は classic OAuth の `security_events` scope、または fine-grained token の Dependabot alerts 書き込み権限が必要。
  - 有効化の方法
    - リモート: `https://api.githubcopilot.com/mcp/x/dependabot`（読み取りだけなら `/readonly` を付ける）。複数の toolset を使うなら、ヘッダー `X-MCP-Toolsets: "dependabot,repos"`。
    - ローカル: `--toolsets` または `GITHUB_TOOLSETS="default,dependabot"`。
- **推測・未確認**
  - リモートの `api.githubcopilot.com/mcp` に v2.3.0 のツールが既に出ているかは確認していない。デモはローカルの v2.3.0 で行うのが安全（推測）。
  - 社内リポジトリで Dependabot alerts が有効か、アラートが溜まっているかは不明。
- **根拠 URL**（すべて取得済み）
  - https://github.com/github/github-mcp-server/releases/tag/v2.3.0 （公開日: 11/24。ページに年の表示はないが、前後の版から 2026 年と判断）
  - https://github.com/github/github-mcp-server/pull/3887 （11/19 マージ）
  - https://raw.githubusercontent.com/github/github-mcp-server/main/README.md （toolset の既定値、ツール一覧）
  - https://raw.githubusercontent.com/github/github-mcp-server/main/docs/remote-server.md （`/x/dependabot`、`X-MCP-Toolsets`、`X-MCP-Readonly`）
- **公開日**: 2026-11-24（対象期間の 3 日前。backlog で未検討のため出す）
- **15 分構成案**
  1. （3 分）Dependabot アラートが溜まる理由と、MCP の toolset が既定では無効なこと
  2. （8 分）デモ: Claude Code で「critical / high のアラートを一覧 → lockfile を見て実際に使われているか調べる → 使っていないものは理由付きで dismiss、残りは担当者を付ける」
  3. （4 分）安全に使う設定。まず `/readonly` で一覧だけ試す → 書き込みを有効にする。dismiss は Claude Code の許可確認（ask）を通す
- **30 分以内で準備できるデモ手順**
  1. 検証用の private リポジトリを作り、古いバージョンを固定した `package.json` と lockfile（既知の脆弱性がある版）を push する。Settings で Dependabot alerts を有効にする（アラートが出るまでの時間は要リハーサル）。
  2. fine-grained token を発行する（対象リポジトリだけ、Dependabot alerts: Read and write）。
  3. ローカルで github-mcp-server v2.3.0 を `GITHUB_TOOLSETS="default,dependabot"` 付きで起動し、`claude mcp add` で登録する。
  4. 最初は `X-MCP-Readonly` 相当（または `/readonly`）で一覧だけ見せ、次に書き込みを有効にして dismiss を 1 件実行。GitHub の画面で状態と理由が変わったことを確認する。
- **注意点**
  - Copilot との比較はしない（過去テーマと重複）。GitHub MCP Server 自体の紹介に時間を使わない。
  - Skills over MCP（保留中）とは混ぜない。v2.2.0 の skills 機能はこの枠では扱わない。
  - 本番リポジトリで dismiss を自動化する話にしない。人が確認してから更新する流れにする。
- **自己採点案**: 新しさ 4（11/24、約 1 週間前）/ 実務への効き 3（GitHub は全員使うが、Dependabot alerts の社内利用は未確認。有効なら 4）/ 15 分で話せるか 4 / デモ映え 4 = **15**

---

## 既出の更新

- **Claude Code**: 最新は 2.1.332（11/25）のまま（changelog の先頭 10 万字を確認）。2.1.331 で告知された「11/30 以降のリリースで managed `extraKnownMarketplaces` を既定で自動更新にする」変更は、11/30 時点ではまだリリースされていない。周知事項として引き続き有効。
- **Claude（Team）**: support.claude.com のリリースノート 11/24 に「Send files to connected apps and save files from them (beta)」がある。対象は Pro / Max / Ultra と、Owner が有効にした Team / Enterprise。段階的に展開中。
  - Connectors のヘルプには「Team / Enterprise では、Owner または Primary Owner が Organization settings > Connectors > File transfers で有効にするまで OFF」とある。アップロードとダウンロードを別々に有効にできる。
  - 対応しているコネクタ（Google Drive が対象か）はページに書かれていない。期間外（11/24）でもある。候補にはせず、Computer use（保留）と同じく「Owner の有効化待ち」の参考情報とする。Google Drive に対応しているなら、Workspace 利用者向けの小ネタになり得る（推測）。
  - 根拠: https://support.claude.com/en/articles/12138966-release-notes.md （取得済み） / https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities （取得済み、更新日は「Updated this week」とだけ表示）
- **GitHub Actions ランナーイメージ（次点・条件付き）**: 新しい Announcement はない。既出の #15315（Windows の D: ドライブが ReFS に変わる）と #15314（Windows 11 Arm64 の workspace が D: に移る）は、**今日 11/30 から適用**。社内で Windows ランナーを使っているなら、来週の CI 失敗の確認ポイントとして 1 行足せる。
- **Skills over MCP（保留）**: GitHub MCP Server は v2.3.0（11/24）が出ている。リリースノートにある skills 関連の変更は「Gemini plugin manifest added」（#3910）だけ。Claude Code で受け取れるかについての新情報はない。
- **変化なし**: gh v2.106.0（`gh event` は preview のまま）、Flutter 3.50.1 / 3.51.0-0.2.pre、Backlog MCP Server v0.23.4、claude-code-action v1.0.290、Firebase CLI v15.37.0。

---

## 取得できなかった URL

- https://github.blog/changelog/ （ENOTFOUND。セッションのネットワーク許可リストの外と推測。GitHub Actions / Copilot 以外の GitHub 新機能を一次情報で確認できていない）
- 前回 ENOTFOUND だった workspaceupdates.googleblog.com / workspace.google.com / support.google.com / nulab.com / modelcontextprotocol.io は今回は試していない。Google Workspace / Gemini と Backlog 本体の新機能は未確認。

## 補足

- Web 検索（11/28 付近の Flutter / Dart / Actions / Workspace）では、期間内の一次情報は見つからなかった。
- PostToolUse hook のエラー（`/root/.claude/hooks/wf-collector.py` が見つからない、`base64: invalid input`）は今回も出た。調査には影響なし。
