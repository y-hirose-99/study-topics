# practitioner 調査メモ 2026-12-18（JST）

- 対象期間: 前回レポート reports/2026-12-17.md 以降〜12/18
- 一次情報で動いたもの:
  - Claude Code **2.1.352**（GitHub Releases 表示 12/17、Latest）。追加・変更・修正が多い版。docs は一部未追従（下記 候補 1 の食い違い）
  - GitHub MCP Server **v2.4.1**（12/17）。v2.3.0 の次で、v2.4.0 は Releases 一覧に見当たらない
  - Firebase CLI **v16.0.1**（12/17）
  - actions/runner-images **#15552**（12/17 起票、.NET 9 SDK 削除、2027-01-04 開始予定）
  - claude.com/changelog の 12/17 付けエントリ（Claude Sheets GA ほか）
- 変化なし: gh v2.108.0、Backlog MCP Server v0.25.0、Flutter stable 3.50.3 / beta 3.52.0-0.1.pre
- 新規候補は 3 件（5 件には埋めていない）

---

## 候補 1: MCP ツールを「引数単位」で止める — GitHub MCP の書き込み系を特定リポジトリだけ確認制にする（Claude Code 2.1.352）

- **概要**: 2.1.352（12/17）で、settings ファイルに MCP ツールの 1 つの引数に対する deny / ask ルールを書けるようになった（changelog の例: `mcp__github__create_pull_request(repo:acme*)`）。これまでは「ツールごと止める / 通す」しかなく、「社外 OSS リポジトリへの PR 作成だけ確認する」といった絞り方ができなかった。同日の GitHub MCP Server v2.4.1 で PR の auto-merge ツール（`enable_pull_request_auto_merge`、`pull_requests_granular` フラグ有効時のみ）が入り、書き込み系を引数で縛る動機が増えた。
- **持ち帰れるもの**: チームの `.claude/settings.json` にそのまま貼れる「MCP 書き込み系の ask / deny ルール 3 行」
- **15 分構成案**:
  1. （4 分）MCP のルールの粒度の変化: サーバー単位 `mcp__github` → ツール単位 `mcp__github__create_issue` → 引数単位 `mcp__github__create_pull_request(repo:...)`。allow は引数単位にならない（docs: allow は各ツールの書式のまま、deny / ask のみ）。値は完全一致、`*` だけワイルドカード、モデルが省略した引数には当たらない
  2. （7 分）デモ: 練習用 org の 2 リポジトリで、`mcp__github__create_issue(repo:practice-prod*)` を ask、`mcp__github__merge_pull_request(...)` 系を deny → Claude に両方のリポジトリへ Issue を立てさせ、片方だけ確認が出ることを見せる。`/mcp` で `.mcp.json` の承認待ちサーバーが一覧に出る（2.1.352）ことも合わせて見せる
  3. （4 分）落とし穴と配り方: 引数名はツールの入力スキーマどおり（GitHub MCP は snake_case、`owner` と `repo` が分かれている可能性 = 推測、リハーサルで `/mcp` から確認）。Bash の `command` など主要フィールドには使えない。security boundary ではない（TOP3 と同じ 1 行）
- **前提条件**: Claude Code 2.1.352 以上。GitHub MCP Server をローカルまたはリモートで接続済み（社内での利用可否は未確認）。デモは練習用 org・リポジトリ必須（本番リポジトリに Issue を立てない）。auto-merge ツールは `pull_requests_granular` 有効時のみなのでデモに使わない
- **要注意（docs と changelog の食い違い）**: docs permissions の "Match by input parameter" 節は現時点で「MCP ツールの引数で一致させるには `--disallowedTools` に deny を渡す。**settings ファイル読み込み時は括弧付きの `mcp__` ルールを読み飛ばす**」のまま。changelog 2.1.352 は "Added support in settings files for deny and ask rules on one parameter of an MCP tool"。→ 「以前から `--disallowedTools` ではできた、2.1.352 で settings ファイルにも書けるようになった（changelog）」と話すのが正確。リハーサルで settings ファイルのルールが実際に効くか、`claude doctor` に skipped と出ないかを必ず確認
- **既存候補との関係**: TOP3「許可確認との付き合い方」構成 3 の「MCP deny 書式と落とし穴（括弧付き `mcp__` ルールは読み飛ばし）」と直接重なる。単独枠にせず TOP3 構成 3 を差し替える案も有力（下の「既存候補の更新」参照）。Backlog MCP / Dependabot 保留枠の「書き込み抑止はクライアント側 deny」の解像度も上がる
- **根拠 URL**:
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.352
  - https://code.claude.com/docs/en/permissions#match-by-input-parameter （docs 側は未更新の記述）
  - https://github.com/github/github-mcp-server/releases/tag/v2.4.1
  - https://github.com/github/github-mcp-server/pull/3986
- **自己採点**: 新しさ 5 / 実務への効き 3（GitHub MCP を Claude Code に繋いでいる人に限られる） / 15 分 4 / デモ映え 3（練習用 org の準備が要る、docs 食い違いでリハーサル必須） = **15**
  - TOP3 に吸収するなら、TOP3 の新しさを 12/25 以降も 5 に保てる材料になる（推測）

## 候補 2: Flutter アプリと API / 共通パッケージを 1 セッションで直す — `--add-dir` と `/diff` のリポジトリタブ（2.1.352）

- **概要**: アプリ側リポジトリと API・共通パッケージ側のリポジトリをまたぐ修正（型やエンドポイントの変更）を、1 つの Claude Code セッションでやる手順。2.1.352（12/17）で `/diff` に「セッションのリポジトリごとのタブ」（`/add-dir` で足したリポジトリを含む）が付き、複数リポジトリを入れたフォルダで起動したセッションでも `/diff` が使えるようになった。両側の変更を 1 画面で見比べてからコミットできる。
- **持ち帰れるもの**: 「`--add-dir` で隣のリポジトリを足すときに CLAUDE.md / skills が読まれるかどうか」の早見表と、`/diff` タブでの確認手順
- **15 分構成案**:
  1. （4 分）足し方 3 種と読み込まれるものの違い（docs の表）: `additionalDirectories` 設定は CLAUDE.md を読まない、`--add-dir` / `/add-dir` は skills は読むが CLAUDE.md は `CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1` のときだけ。チーム共通なら `.claude/settings.json` に `additionalDirectories` をコミット、個人なら `settings.local.json` か `--add-dir`
  2. （7 分）デモ: Flutter アプリ（または Web フロント）と小さな API リポジトリを並べ、`claude --add-dir ../api` で起動 → 「レスポンスのフィールド名を変えて、アプリ側も追従して」と依頼 → `/diff` でリポジトリタブを切り替えて両方の差分を確認 → リポジトリごとにコミット
  3. （4 分）落とし穴: 足したフォルダがワークスペース信頼の外なら信頼確認が出る（2.1.326〜）、ネットワークパスは足せない、self-hosted runner では 2.1.352 から `EnterWorktree` が起動時にないリポジトリを拒否（`--add-dir` を使う）
- **前提条件**: Claude Code 2.1.352 以上（`/diff` タブ）。デモ用の 2 リポジトリ（社内コードでなくてよい）。Flutter リポジトリをデモに使うと TOP1 の「Flutter デモは避ける」方針と同じ回で衝突しうるので、同じ回なら Web + API にする
- **注意**: `--add-dir` 自体は以前からある機能で「新機能」と言わない。docs の interactive-mode「Diff dialog」節には 12/18 時点でリポジトリタブの記載なし（changelog のみ）。タブの見た目・操作キーは推測で書かず、リハーサルの画面どおりにする
- **根拠 URL**:
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.352 （"Added tabs to `/diff` for your session's repositories, such as one added with `/add-dir`, and `/diff` support for sessions started in a folder that holds several repositories"）
  - https://code.claude.com/docs/en/large-codebases#grant-access-across-packages-or-repositories
  - https://code.claude.com/docs/en/permissions#working-directories
  - https://code.claude.com/docs/en/interactive-mode#diff-dialog
- **自己採点**: 新しさ 4（中核の `--add-dir` は既存、`/diff` タブが 12/17） / 実務への効き 3（モバイルと API を両方触る人、モノレポでない構成の人） / 15 分 4 / デモ映え 4 = **15**

## 候補 3: Claude Sheets（12/17 GA）で Backlog の課題 CSV から「動く進捗トラッカー」を作り、Google Sheets に送る

- **概要**: Claude Sheets が 12/17 に GA。チャットで「トラッカー / 予算表を作って」と頼むと、タブと数式付きのスプレッドシートができ、チームと Claude で共同編集できる。support 記事では CSV / Google Sheets / Excel からのインポート、.xlsx / CSV 書き出し、Google Sheets への「Send to」に対応。Team は既定 ON（Owner が Organization settings > Artifacts で OFF にできる）。Backlog の課題一覧 CSV を入れてスプリントの残件・担当者別の集計表を作り、社内の正本は Google Sheets に置く、という流れが明日から試せる。
- **持ち帰れるもの**: 「Backlog 課題 CSV → Claude Sheets で集計表 → Google Sheets に送る」の手順とプロンプト例 1 つ
- **15 分構成案**:
  1. （3 分）何ができるか（数式・ピボット・フィルタビュー・グラフ指定、共同編集、書き出し先）。社内公式 AI（Gemini）との比較はしない
  2. （8 分）デモ: ダミーの Backlog 課題 CSV（実データは使わない）をインポート → 「担当者別・状態別の残件と、期限切れの一覧タブを作って」→ 数式を 1 つたどって見せる → Send to で Google Sheets へ
  3. （4 分）共有範囲と注意: シートは最初は非公開、Share で Can edit を付ける。「Anyone with the link」は Claude にサインインした人だけ閲覧。社外秘データを入れる前に社内ルールを確認
- **前提条件**: Team 組織で Artifacts が ON（Sheets は Artifacts に依存）、Owner が Sheets を OFF にしていないこと。Send to Google Sheets はコネクタ接続が要る可能性あり（support 記事 "You may need to connect that tool first"）→ Google Workspace のデータを Claude に渡すことの社内合意が必要（Duet 却下時と同じ論点）。Backlog 課題の CSV 出力が社内で許可されていること
- **注意**: GA 告知ページは beta 開始日を書いていない（"Read the earlier entry" のみ）。GA で増えた機能と beta 時点の機能の切り分けは未確認なので「GA で全部入った」と言わない。開発作業そのものではないため、エンジニア向け勉強会での実務の効きは限定的（推測）。Explore 保留枠（artifact 共有）と同じ Owner 設定画面なので、Owner 確認時にまとめて聞ける
- **根拠 URL**:
  - https://claude.com/changelog/claude-sheets-is-generally-available
  - https://support.claude.com/en/articles/18324300
- **自己採点**: 新しさ 4（GA ラベル、beta 開始日不明） / 実務への効き 2（チームリード・PM 寄り、Workspace データ連携の合意未確認） / 15 分 4 / デモ映え 4 = **14**

---

## 見送り（候補にしていない）

- **Dictate with quick write（12/17 beta）**: 対象プランは Free / Pro / Max / Ultra と明記、Team の記載なし。対応言語の記載なし。Claude device policy のある PC では管理者が ON にするまで OFF。根拠 https://claude.com/changelog/dictate-with-quick-write （support 18981055 は未取得）
- **Connect multiple Google accounts（12/16 beta）**: Free / Pro / Max のみ、Team の記載なし
- **Claude Whiteboards / Motion GA、Claude Data、Smart Reports MCP など 12/17 の残りのエントリ**: Enterprise 向け、または開発業務に直結しない
- **2.1.352 の `pluginRedirects` managed setting**: 組織の managed settings 前提。plugin 配布保留枠の更新として下に 1 行
- **2.1.352 の `sandbox.network.allowLocalPorts`（macOS）**: sandbox はデモしない方針。TOP3 の想定問答向け

---

## 既存候補の更新

### TOP1 `/code-review` + `/loop`
- 2.1.352 で `/code-review --stack` 追加（スタックしたブランチをまとめてレビュー、指摘はブランチごと、`--comment` なら各ブランチの PR へ）。社内でスタック PR 運用がなければ想定問答 1 行で十分（推測）
- 2.1.352 で `claude -p` と VS Code の `/code-review` も、Opus 5.5 / Fable で max 未満なら「見逃しバグを探し小さな指摘を隠す」に変更（ターミナルは 2.1.348 から）。`--include-nits` / `--include-pre-existing` で出る
- 2.1.352 で 2.1.349 の回帰「home フォルダが git リポジトリだとその下で git が毎回確認」を修正。確認画面が「そのリポジトリを信頼して確認を止めるコマンド」を示すようになった → TOP1 リハーサルメモ「トップフォルダで起動・信頼」は維持でよい
- 2.1.352 で「Claude が自分で予定した wake-up が、誰も始めていない `/loop` として動く」不具合を修正。「コマンド開始後に Esc を押すと『拒否された』と伝わり作業を 2 回やる」不具合も修正 → デモのやり直しで Esc を使う場面に影響（推測）
- `/` メニューで日本語の skill 名を打つとメニューが閉じる不具合を修正（日本語名の skill を使う人向け）
- → 案 A の固定版候補は **2.1.352**（12/17、Latest）。下限 2.1.349 は変えなくてよいが、上記修正があるので 2.1.352 でのリハーサルを推奨（推測）
- 根拠: https://github.com/anthropics/claude-code/releases/tag/v2.1.352

### TOP3 許可確認との付き合い方
- **構成 3 の落とし穴「括弧付き `mcp__` ルールは読み飛ばし」が 2.1.352 で変わった可能性**。changelog は settings ファイルで MCP ツールの引数 1 つに deny / ask を書けるようになったと記載。docs permissions の "Match by input parameter" は「settings 読み込み時に括弧付き `mcp__` ルールを読み飛ばす、`--disallowedTools` で渡す」のまま（未追従）。→ 2.1.352 でリハーサルして効けば、落とし穴を「引数単位の deny / ask が settings に書ける（allow は不可）」に差し替え（候補 1 を吸収する形）。効かなければ現行のまま
- 2.1.352: `X=1; ls` のような変数代入付きコマンドがセッション序盤に一瞬確認を出す（`-p` では拒否）回帰（2.1.333〜）を修正。auto mode が安全チェックで止めた再帰削除は ask ルールがあってもブロックに変更。`/mcp` が `.mcp.json` の承認待ち・拒否済みサーバーと対処を表示
- 根拠: https://github.com/anthropics/claude-code/releases/tag/v2.1.352 、 https://code.claude.com/docs/en/permissions#match-by-input-parameter

### 次点 VS Code（ターミナル読み取り + Fix / Resolve）
- 2.1.352 の [VSCode] 修正: 提案 diff をターミナルタブ経由で閉じて Save すると自分の変更ごと却下される不具合、Search から開いた提案 diff の残りタブに打った内容が保存で消える不具合（残りタブは read-only に）、別セッションでモードを選ぶと Manual mode が外れる不具合、他拡張との組み合わせで "toUpperCase is not a function" で開始できない不具合（#116393）など。サインイン期限 3 日前の警告を追加 → デモは 2.1.352 以上を推奨（推測）
- 根拠: https://github.com/anthropics/claude-code/releases/tag/v2.1.352

### Backlog MCP Server
- リリースなし（v0.25.0 のまま）。2.1.352 の引数単位 deny / ask で「特定プロジェクトへの書き込みだけ確認」が書ける可能性（引数名 `projectKey` 等は未確認の推測）

### Dependabot のアラート棚卸し（GitHub MCP Server）
- v2.4.1（12/17）: `list_code_quality_findings`（code_quality toolset）、PR auto-merge ツール（`enable_pull_request_auto_merge`、`pull_requests_granular` フラグ有効時のみの書き込みツール、#3986）、ツール実行前のリポジトリ識別子の検証（#4126、検証内容は未記載）、Issue の planning status。"Group minor and patch Dependabot updates per ecosystem"（#3997）は Dependabot ツールの変更ではなくリポジトリ自身の dependabot 設定の変更と推測（未確認）。`update_dependabot_alert` 関連の変更は見当たらない
- 根拠: https://github.com/github/github-mcp-server/releases/tag/v2.4.1

### Firebase CLI 16
- v16.0.1（12/17）: v16.0.0 で削除した `crashlytics:connect` のプロンプトを一時的に復活（後の v16 で再削除予定）、スタンドアロンバイナリが ADC で認証できない不具合（#11763）を修正 → CI で ADC を使っているなら 16.0.0 を飛ばして 16.0.1 以上
- 根拠: https://github.com/firebase/firebase-tools/releases

### GitHub Actions ランナーイメージ
- #15552（12/17）: Ubuntu / macOS / Windows の各イメージから .NET 9 SDK を削除、**2027-01-04 開始予定**（終了日なし）。.NET 10 LTS への移行か `actions/setup-dotnet` での明示インストールを推奨。Flutter 中心の社内 CI への影響は小さいと推測（.NET を使う CI があれば 1 行周知）
- 根拠: https://github.com/actions/runner-images/issues/15552

### Remote Control / cloud scheduled task / Projects
- 2.1.352: Remote Control・VS Code・Desktop で MCP サーバーのイベント購読が 30 分で切れなくなった。`/remote-control` ダイアログを開いている間メッセージが無視される不具合修正。`claude remote-control` の信頼確認が No 始まりのメニューに
- 2.1.352 [Claude Code on the web]: 組織が無効にしたモデルの scheduled task は、同系統の最新許可モデルで動く（例: Sonnet タスクが Opus に切り替わらない）。一部 Team / Enterprise メンバー向けに cloud session 設定の GitHub ステップに「Skip for now」追加。cloud session が Stop 直後に通知で自分からターンを始める不具合修正

### plugin 配布
- 2.1.352 で `pluginRedirects` managed setting（組織が plugin を管理下の marketplace の検証済みコピーへ移せる）。managed settings 前提で本案の軸（`.claude/skills` 配置）には直接効かない

### 勉強会とは別の周知候補（インフラ・全員）
- **社内プロキシ / 社内 CA 利用者向け（前回からの確認事項に直結）**: 2.1.352 で、カスタム証明書 / TLS 設定のある Pro / Max / Ultra セッションの一部リクエストが `/v1/messages/` 配下のパスへ。**2027-01-05 以降、プロキシや custom CA の裏にある全有料サブスクリプション（Team を含むと読める）が同様に**。プロキシのルールは `/v1/messages` 接頭辞で一致させる必要あり。社内プロキシがパス完全一致で許可していれば年明けに止まる可能性（推測）
- 2.1.352: Claude Desktop のセッションが `~/.claude.json` のサインイン中アカウントを上書きし、同じ PC のターミナル / VS Code が別アカウント・別組織に切り替わりうる不具合を修正（Desktop と CLI 併用者は上げる）。npm 更新でダウンロードが途中で切れると起動しない版に置き換わる不具合も修正

---

## 取得できなかった URL
- https://github.blog/changelog/ （ENOTFOUND。セッションのネットワーク許可外）
- https://workspaceupdates.googleblog.com/ （ENOTFOUND。同上）
- https://github.com/anthropics/claude-code/releases （105,615 文字中 100,000 文字まで。2.1.352 の残りはタグページで取得済み）
- https://code.claude.com/docs/en/permissions.md （全文は大きすぎて要約不可。必要箇所は docs 検索 API で取得）
- https://github.com/dart-lang/sdk/releases （Releases なし。Dart の新版は確認できていない）
- 未取得（試していない）: https://support.claude.com/en/articles/18981055 （quick write）

## 未確認の事項
- 2.1.352 で settings ファイルの MCP 引数ルールが実際に効くか（docs は「読み飛ばす」のまま）
- GitHub MCP の各ツールの引数名（`repo` / `owner` の分かれ方）
- `/diff` のリポジトリタブの操作キーと見た目（docs 未掲載）
- Claude Sheets の Send to Google Sheets に必要なコネクタと、GA で増えた機能の範囲
- 2027-01-05 のプロキシパス変更が Team プランに当たるか（原文 "all paid subscriptions" から含むと読めるが断定しない）
