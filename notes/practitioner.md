# practitioner 調査メモ（2026-12-14 JST 09:11 実行）

- 対象期間: reports/2026-12-11.md の後から今回まで（概ね 2026-12-10T23:00Z〜2026-12-14）
- 観点: 社内の実務で明日から試せるか。30 分以内に準備できるデモがあるか。参加者の半数以上が触る技術か
- 結論: **新規候補は 1 件だけで、点も低め（15）。「明日から使える」新ネタはなかった。** 既出の更新は Claude Code 2.1.346（12/11）の分を中心に 7 件
- 確認した一次情報: Claude Code v2.1.346 のリリースページと docs changelog（最新は 2.1.346。12/12〜12/14 の新版はなし）、claude.com/changelog（最新は 12/11。12/12〜12/14 の項目はなし）、Flutter releases_linux.json、dart-lang/sdk の CHANGELOG とタグ、gh / Backlog MCP / GitHub MCP Server の Releases、runner-images の Announcement

---

## 新規候補

### 1. Flutter 3.52 beta（Dart 3.15）を先に触る: `this` の型昇格と `dart fix` で回避コードを消す

- **概要**: Flutter beta 3.52.0-0.1.pre が 2026-12-12T01:12Z に出た（Dart 3.15.0-235.1.beta）。Dart 3.15 の CHANGELOG（Unreleased）に載っている主な変更は次の 3 つ。
  - `this`（暗黙の `this` も含む）が `is` チェックで型昇格するようになった。
  - `if` の両方の分岐で共通する昇格が、合流した後も残るようになった。
  - 新しい lint `unnecessary_this_alias` が、古い挙動を避けるためだけの `var self = this;` を検出する。`dart fix` で消せる。
  
  あわせて、言語バージョン 3.15 以上では 1 つの import / export に `show` / `hide` を 2 つ以上書くとコンパイルエラーになる。次の stable に上げる前に、beta で「消せる回避コード」と「壊れる書き方」を洗い出す回にする。
- **参加者が持ち帰れるもの**: 自分のリポジトリで `show` / `hide` の重ね書きと `self = this` の回避コードを grep し、次の stable での作業量を見積もる手順
- **一次情報 URL**:
  - https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json （3.52.0-0.1.pre、beta、2026-12-12T01:12:35Z、Dart 3.15.0 build 3.15.0-235.1.beta）
  - https://raw.githubusercontent.com/dart-lang/sdk/3.15.0-235.0.dev/CHANGELOG.md （`this` の昇格、合流時の昇格、`unnecessary_this_alias`、`show` / `hide` の制限。"Released on: Unreleased"）
  - https://raw.githubusercontent.com/dart-lang/sdk/main/CHANGELOG.md
- **日付**: 2026-12-12（beta 公開）。Dart 3.15 stable は未リリース
- **仮スコア**: 新しさ 5 / 実務 2 / 15分 4 / デモ 4 = **15**
  - 新しさ 5: beta 公開は 12/12 で対象期間内。
  - 実務 2: 触るのは Flutter のモバイル担当だけ。しかも beta なので、本番のアプリには入れられない。「次の stable への準備」としての価値に限られる。
  - 15分 4: 要点は 3 つ（`this` の昇格 / 合流時の昇格 + lint / 壊れる書き方）に収まる。
  - デモ 4: 小さなサンプルなら 30 分で準備できる。beta の SDK を別の場所に入れる時間がかかる。
- **15 分構成案**:
  1. （3 分）3.52 beta の位置付け。beta であり、stable の時期は未発表。TOP2（3.50 移行）の続きとして話す
  2. （8 分）デモ: `if (this is Circle) print(radius);` が 3.50.3 ではエラー、3.52 beta では通る → `var self = this;` を使った古い書き方に `unnecessary_this_alias` が出る → `dart fix --apply` で消える
  3. （4 分）壊れる書き方（`show` / `hide` の重ね書き、`Function.toJS` で `Future` を返す関数〔Web〕、Windows の証明書検証が CryptoAPI に変わる）と、自分のリポジトリを grep する方法
- **30 分デモ手順**:
  1. 3.50.3 とは別の場所に beta の SDK を入れる（`git clone -b beta https://github.com/flutter/flutter.git`、または fvm で `3.52.0-0.1.pre`）。普段の SDK を `flutter channel beta` で切り替えない。
  2. `flutter create` で空のプロジェクトを作る。pubspec の `environment.sdk` を `^3.15.0-0` にする。pre-release で言語バージョン 3.15 を有効にするにはこの指定が必要と推測している。リハーサルで確認する。
  3. `lib/shape.dart` に `this is Circle` の例と、`var self = this;` の例を書く。
  4. `analysis_options.yaml` に `unnecessary_this_alias` を追加し、`dart analyze` → `dart fix --dry-run` → `dart fix --apply` の順に実行する。
  5. 同じファイルを 3.50.3 の SDK で `dart analyze` し、エラーになることを見せる（比較用）。
- **社内前提**: 許可は不要（ローカルで beta SDK を入れるだけ）。社内の Flutter アプリを開くなら、beta で `pub get` すると lockfile が変わるので、ブランチを分けるかコピーで行う。
- **懸念点**:
  - 確認できたのは、3.15.0-235.0.dev タグの CHANGELOG に 4 項目が載っていることまで。beta の 235.1 はそこから切られたと推測しているが、beta のタグそのものは見つけられなかった（raw の 3.15.0-235.1.beta は 404）。**`unnecessary_this_alias` と `dart fix` が beta で動くかは、リハーサルで必ず確かめる。**
  - lint の正確な検出条件は CHANGELOG に例がない。
  - Flutter 3.52 の release notes / breaking-changes ページは、まだ見つからない（検索でも出ない）。
  - TOP2（3.50 移行）と同じ「Flutter のバージョン」の枠になる。同じ回に入れるなら、TOP2 の後に 3 分のおまけとして置くのが妥当。単独で出すなら、stable の時期が見えてからのほうがよい。
  - `.analysis-cache` の変更は `~/.dartServer` の中の話で、`.gitignore` の作業は要らない。スライドに入れない。

---

## 既出の更新（Claude Code 2.1.346、2026-12-11 19:54。リリースページの原文で確認）

1. **TOP1 `/code-review` + `/loop`**
   - 2.1.346 で「shallow clone のブランチを `/code-review` すると、そのブランチが入れていない変更まで指摘する」不具合が直った（"Fixed `/code-review` of a branch in a shallow clone reporting changes that the branch never made"）。
   - **2.1.332 固定のデモでは、デモ用のリポジトリを `--depth` 付きで clone しない**（リハーサルメモ）。
   - 「Stop を押しても、自分で間隔を決める `/loop` が止まらない」不具合も直った。ただし、原文は cloud / self-hosted セッションの文の中にあり、ローカルの `/loop` が対象かは読み切れない。メモにとどめる。
2. **TOP3 許可確認との付き合い方**
   - "Changed auto mode to check Claude's edits to scripts that your `PreToolUse` and `PermissionRequest` hooks run" とある。auto mode では、Claude が hook のスクリプトを書き換えると、その編集が審査されるようになった。構成 3（チームで hook を配る）に 1 行足せる。
   - skill / agent / command / `--plugin-dir` のフォルダを `cp` や `sed` で読むだけなのに、編集の許可を求められていた不具合が直った。デモで skill のフォルダを触るなら 2.1.346 以上でリハーサルする。
   - `claude mcp get` が、secret のヘッダーと環境変数を `[REDACTED]` で隠すようになった。MCP 設定の 1 枚で口頭補足できる。スクリプトで値を読んでいる人には影響がある。
3. **次点 VS Code（ターミナル読み取り + Fix / Resolve）**
   - 「VS Code の diff で手を入れた変更が、ターミナルで Yes と答えると消える」不具合が直った。
   - 折りたたんだ許可確認の矢印をダブルクリックすると、回答のどれかが押されてしまう不具合が直った。
   - ウィンドウのリロードで中断されたターンは、Manual ではなく、送ったときのモードで続くようになった。Manual モードで見せるデモには影響しないと推測している。
   - セッション検索で、2 文字の日本語が見つからない不具合が直った。
   - **デモは 2.1.346 以上を推奨。**
   - Windows では、ターミナルで追加した MCP サーバーが、同じフォルダの VS Code に出ない（逆も同じ）不具合が直った。Backlog MCP 候補にも関係する。
4. **Remote Control**: 2 件が直った。
   - Claude アプリが同じ会話を開き直すと、ターミナルで打った内容が消える不具合。
   - サインインの期限が切れた後、通知のたびに失敗するターンが始まる不具合。
   - デモするなら 2.1.346 以上。
5. **cloud scheduled task**
   - cloud セッションで Stop の後に古いメッセージがもう一度実行されることがある不具合が直った。
   - cloud セッションで、ネットワーク設定でブロックされたサイトの代わりに、許可されている公式ソースを使うか、許可を求めるようになった（"Improved cloud sessions"）。
   - 点は動かない。
6. **plugin 配布**: `claude plugin uninstall` / `/plugin` で、plugin の保存済みオプションや secret が消えていないかもしれないときに警告が出るようになった。点は動かない。
7. **TOP2 Flutter 3.50**: stable は 3.50.3 のまま（12/12〜12/14 に新しい stable はない）。beta は 3.51.0-0.3.pre から 3.52.0-0.1.pre に進んだ（上の新規候補 1）。結論「3.50.2 以上。上げるなら 3.50.3」は変わらない。

### 変化なし（確認済み）
- gh: v2.107.0（12/10）が最新。`gh event listen` は preview のまま
- Backlog MCP Server: v0.24.3（12/10）が最新
- GitHub MCP Server: v2.3.0（11/24）が最新
- runner-images の Announcement: #15456（12/3）が最新
- claude.com/changelog: 12/11 が最新。12/11 の 3 件（Cowork の Dispatch 終了、status page の稼働率の測り方の変更、週のまとめ）は、社内の勉強会ネタにならない。週のまとめに載っている `/workflows` の `p` キーで再開は、前回すでに見送っている。12/9 の「Microsoft 365 コネクタの書き込みツールを既定で ON」は、社内が Google Workspace なので対象外と推測している。

---

## 候補にしなかった手がかり（一次情報を取れなかったもの）

- **Gemini agent と minis が Google Workspace に入る（12/9 とされる）**: 社内の公式 AI に直結するので、本来は最有力の手がかり。ただし、workspace.google.com と blog.google は ENOTFOUND で、一次情報を読めなかった。分かっているのは検索結果の要約だけ。
  - 最初は新規のセルフサービス顧客（Business Standard / Plus）から始まる。既存顧客は今後数週間で順次、という書き方。
  - minis は、機能・役割・プロジェクトごとの専用 agent。
  - 二次情報どうしで、対象エディションの記述が食い違っている。
  - 対象期間（12/10T23Z〜）より少し前の話でもある。
  - 許可リストに入れて一次情報が読めれば、「社内の Workspace に来たら試すこと」として 15〜16 点程度の候補になり得る（推測）。社内の Workspace のエディションと、管理コンソールで ON かどうかの確認も必要。
- **GitHub の issue artifacts の GA（12/10 とされる）**: 根拠は検索結果の二次情報だけ（github.blog / docs.github.com は ENOTFOUND）。agent が作った成果物を issue に添付する機能とされるが、Claude との連携は不明。
- 2026-12-30 から、Copilot code review の課金が既定で組織に付く（検索結果の 11 月 changelog の目次から）。社内が Copilot から Claude へ移行した経緯があるので、Copilot を残している組織なら周知の対象になる（推測、未確認）。

## 取得できなかった URL

| URL | 状態 |
|---|---|
| https://github.blog/changelog/ | ENOTFOUND |
| https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace | ENOTFOUND |
| https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion | ENOTFOUND |
| https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/about-issue-artifacts | ENOTFOUND（URL は推測で組み立てたもの。存在するかも未確認） |
| https://raw.githubusercontent.com/dart-lang/sdk/3.15.0-235.1.beta/CHANGELOG.md | 404（タグ名が違うか、存在しない） |
| https://github.com/flutter/flutter/releases | 取得できたが 2024 年の beta 告知しかなく、3.52 の情報なし |
| https://raw.githubusercontent.com/flutter/flutter/beta/CHANGELOG.md | 取得できたが 3.50 系までで、3.52 の項目なし |

- 一部だけ確認したもの: Claude Code v2.1.346 のリリースノートは、リリースページから全文を確認した。ただし WebFetch 経由なので、スライドに載せる行は原文で再確認する。Dart の CHANGELOG は 3.15.0 の節だけ読んだ。
- 運用メモ: 今回も PostToolUse フックのエラー（`/root/.claude/hooks/wf-collector.py` がない、`base64: invalid input`）が毎回出た。調査には影響していない。
