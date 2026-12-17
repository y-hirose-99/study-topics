# practitioner 調査メモ 2026-12-17（JST 09:xx）

- 対象期間: 前回レポート reports/2026-12-16.md（12/16 朝）以降〜12/17 朝
- 一次情報で動いたもの:
  - Claude Code 2.1.349 / 2.1.350 / 2.1.351（GitHub Releases の表示は 12/16 18:15 / 19:45 / 23:15。年・タイムゾーンは表示されず）。2.1.350 と 2.1.351 の本文は "Bug fixes and reliability improvements" のみ。docs の changelog ページは 12/17 朝の時点で先頭が 2.1.348 のまま（2.1.349 未掲載）
  - GitHub CLI v2.108.0（Releases の表示は 12/16 21:45）と、告知 issue cli/cli#15361（12/15 起票・pin 済み）
  - firebase-tools v16.0.0（Releases の表示は 12/16 22:22。major、breaking 多数）
  - claude.com/changelog の 12/16 付けエントリ 8 件（12/17 付けはなし）
- 変化なし: Flutter stable 3.50.3 / beta 3.52.0-0.1.pre、GitHub MCP Server v2.3.0、Backlog MCP Server v0.25.0、runner-images の Announcement は #15456 が最新、Gemini CLI v0.74.0（12/15、前回見送り済み）

---

## 新規候補（2 件）

### 1. gh 2.108 で `gh auth login` が「期限付きトークン」になる: 再ログインの手順と、スクリプト・Claude Code での落とし穴

- **概要**: GitHub CLI v2.108.0（12/16）から、`gh auth login` は既定で期限付きのトークンを取得し、自動で更新するようになった（2.103.0 からは opt-in だった）。対象は新しくブラウザ / device flow でサインインした場合だけで、既存のログインは期限なしのまま動き続ける。Releases は「アップデートして `gh auth logout` → `gh auth login` し直す」ことを推奨している。リフレッシュトークンは更新のたびに入れ替わるため、トークンのコピーや「途中で止める」操作で壊れやすい。
- **参加者が持ち帰れるもの**: 自分の gh を期限付きに切り替える 3 コマンドと、「壊れる 4 パターン」（トークンのコピー保存 / 複数マシン共有 / 更新中の強制終了 / sandbox で設定・keyring に書けない）のチェックリスト
- **15 分構成案**:
  1. （4 分）何が変わったか: 期限付き＝短命のアクセストークン＋リフレッシュトークンの組。影響を受けないもの（`GH_TOKEN` / `GITHUB_TOKEN` / `--with-token` の環境変数トークン → CI の `GH_TOKEN` 運用は変化なし）と、受けるもの（ブラウザ / device flow のログイン）を分ける
  2. （6 分）デモ: `gh auth status`（現状は期限なし）→ `gh auth logout`（旧トークンは失効）→ `gh auth login` → `gh auth status` に "Expiring token that gh refreshes automatically" と期限が出る → `gh auth setup-git` で git の認証を gh 経由に。opt-out（`--no-expiring` / `gh config set expiring_credentials disabled`）は 1 枚で見せるだけ
  3. （5 分）落とし穴: (a) `gh auth token` の出力を一度だけ保存する自作スクリプト・他ツールは数時間で失敗 → 毎回 `gh auth token` を呼ぶ (b) 同じ認証情報を複数マシン / コンテナにコピーすると、どれかが更新した時点で他が壊れる → マシンごとにログイン (c) 更新中に `gh` を kill するとリフレッシュトークンが無効になり得る → Claude Code では 2.1.348 で「`gh` を止めるとサインアウトされる」不具合が修正済み、古い版なら上げる (d) Git 2.46 以上推奨、Git Credential Manager / macOS キーチェーンに古いトークンが残ったら `git credential reject`
- **デモ案（30 分以内に準備できるか）**: できる。手元の gh を 2.108.0 に上げ、ログインし直すだけ。失敗の再現（数時間後の期限切れ・リフレッシュトークン無効化）はデモしない（スライドで説明）。**注意**: `gh auth logout` は現在のトークンを失効させ、そのホストの HTTPS 資格情報も消すので、発表用 PC で本番作業中のアカウントを使う場合は事前に影響を確認する。
- **前提条件**: gh 2.108.0。GitHub Enterprise Server を使っている場合、期限付きトークンは GHES 3.23 以上のみ（古い GHES では警告を出して期限なしに戻る）。社内は github.com と推測。Owner トグル等は不要。
- **Claude Code との接点（推測を含む）**:
  - 2.1.349 で「`/web-setup` が、cloud セッションでは更新できない期限付き gh トークンをアップロードしていた」不具合が修正され、代わりに GitHub 接続の Web ページを開くようになった（確認済み）。cloud scheduled task / cloud セッションを使う人に関係する。
  - #15361 は「sandbox が config / state / keyring への書き込みを止めると更新トークンを保存できない」を失敗原因に挙げている。Claude Code の sandbox 内で `gh` を動かすとこれに当たるかは未確認（推測、リハーサルで確認）。
- **重複確認**: backlog の `gh event listen`（保留）、却下欄の gh v2.106.0（脆弱性修正、周知扱い）とは別の話題。TOP1 の「`gh` サインアウト不具合（2.1.348 修正）」とは構成 3 の 1 行で接点がある。
- **周知事項（勉強会とは別）**: v2.108.0 は脆弱性 2 件（`gh codespace cp` で `-` 始まりのファイル名が scp オプション扱い、script extension のマニフェストで `gh extension upgrade` が別の拡張にリダイレクト）も修正し、「できるだけ早く上げる」よう求めている。
- **仮点**: 新しさ 5（12/16） / 実務への効き 4（GitHub は全員、Claude Code も gh を使う。ただし gh を手で使う人の割合は未確認） / 15 分で話せるか 4（要点 3 つ） / デモ映え 3（状態表示の変化は見せられるが、失敗はスライドのみ） = **16**
- **根拠 URL（読んだもの）**:
  - https://github.com/cli/cli/releases/tag/v2.108.0
  - https://github.com/cli/cli/releases （2.108.0 / 2.107.0 / 2.106.1 の要約）
  - https://github.com/cli/cli/issues/15361 （起票者 babakks、pin 済み。メンテナ表記はページ上で確認できず）
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.349 （`/web-setup` の修正）

### 2. Firebase CLI 16 に上げるときに踏むもの（Emulator は Java 25 必須、Node 20 終了）

- **概要**: firebase-tools v16.0.0（12/16）は major で breaking が多い。開発に直結するのは「Emulator が Java 25 未満を非サポート」「Node.js 20 のサポート終了」「Dart SDK 3.13.3 未満の非サポート」「`firebase.json` の非推奨トップレベルキー `firebase` / `rules` と `emulators.apphosting.startCommandOverride` の削除」。ほかに `firebase init` から Extensions が消え `ext` コマンドは非推奨、Firebase MCP server の canned prompts が削除され agent skills が代替とされた。
- **参加者が持ち帰れるもの**: 「ローカル・CI で `npm i -g firebase-tools` が 16 になった瞬間に Emulator が起動しなくなる」前に確認する 3 点（Java / Node / `firebase.json`）
- **15 分構成案**:
  1. （4 分）v16 の breaking を 3 つに絞る（Java 25 / Node 20 終了 / `firebase.json` の削除キー）。Flutter 3.50 は Dart 3.14 系なので Dart 3.13.3 の下限は通常問題なし、と 1 行
  2. （7 分）デモ: Java 21 の環境で 16.0.0 の `firebase emulators:start` → 失敗の表示 → Java 25 に切り替えて起動。CI（GitHub Actions）で `setup-java` の版を上げる diff を 1 枚
  3. （4 分）チームでの上げ方: CI の firebase-tools はバージョン固定（`firebase-tools@15` などで当面留める案も）、MCP の canned prompts を使っていた人は skills へ
- **デモ案（30 分以内に準備できるか）**: 可能と推測。Java 21 / 25 の切り替え（sdkman 等）と Emulator の初回ダウンロードが要る。Java 25 未満でどういうエラーが出るか（起動拒否か警告か）は未確認 → リハーサルで確認、ダメならスライドのみ（デモ 2）。
- **前提条件**: 社内で Firebase（特に Emulator Suite / Cloud Functions / CI からの deploy）を使っていること（未確認）。使っていなければ却下でよい。Owner トグル等は不要。
- **重複確認**: 却下欄の「Firebase CLI v15.37.0 / Crashlytics MCP」（11/25）とは軸が別（あちらは Crashlytics MCP の新機能、こちらは major 移行の確認点）。11/25 の出し直し条件（firebase.google.com が読める・Crashlytics 利用確認）は満たしていない点に注意。TOP2（Flutter 3.50 移行）と同じ回に並べるなら「移行もの」が 2 本になるので後ろに。
- **仮点**: 新しさ 5（12/16） / 実務への効き 3（Flutter 中心なので Firebase 利用の可能性は高いと推測、未確認。利用がなければ 1） / 15 分で話せるか 4 / デモ映え 3 = **15**（社内利用が確認できなければ 13 以下）。根拠は GitHub Releases（一次情報）のみで減点なし。firebase.google.com のリリースノートは取得できず
- **根拠 URL（読んだもの）**:
  - https://github.com/firebase/firebase-tools/releases/tag/v16.0.0
  - https://github.com/firebase/firebase-tools/releases （v16.0.0 / v15.40.0 の要約）

---

## 既出候補の更新（デモ手順・最低版に影響するものだけ）

出典はすべて https://github.com/anthropics/claude-code/releases/tag/v2.1.349 （docs の changelog には未掲載）。2.1.350 / 2.1.351 は "Bug fixes and reliability improvements" のみで中身不明。

- **TOP1 `/code-review`**:
  - 2.1.349 で `/code-review --fixx` のような打ち間違えたフラグを黙って無視していた不具合を修正（フラグ名と有効な一覧を出す）。`--include-nits` 等を打つデモで打ち間違えると 2.1.348 では無言 → 案 A の固定版を 2.1.349 以上にする理由が 1 つ増えた（固定版は 2.1.351 が無難と推測）。
  - **2.1.349 で「Claude の `git status` / `diff` / `log` を、まず確認するように変更。auto mode では例外で、リポジトリ内のフォルダだけを信頼している場合は、トップフォルダを信頼するか、ホームなら `--add-dir ~` を使う」**（原文: "Changed Claude's `git status`, `diff` and `log` to ask first, except in auto mode, where you trust only a folder inside the repository; trust its top folder, or use `--add-dir ~` if it's your home"）。文の係り方が曖昧で、「常に確認」か「リポジトリのサブフォルダだけを信頼しているときに確認」かは断定できない（後者と読むのが自然と推測）。permissions.md の Read-only commands は今も「read-only forms of `git`」を確認なしとしている（未更新）。→ デモ用リポジトリはトップフォルダで起動・信頼し、リハーサルで `git diff` に確認が出ないかを見る。`/code-review` 自体が内部で git を呼ぶときに確認が出るかは不明。
- **TOP2 Flutter 3.50 移行**: 変化なし（stable 3.50.3 / beta 3.52.0-0.1.pre）。
- **TOP3 許可確認**:
  - 上記の `git status` / `diff` / `log` の変更は構成 1 の「read-only コマンドは確認なし」の説明に直結する。スライドで「git の読み取りは確認なし」と断定しない、デモの版で実際の挙動を確認（2.1.349 以上で）。
  - 2.1.349 で、10,000 文字超の Bash コマンドの quoted heredoc（コミットメッセージ等）に deny / ask ルールのコマンド名が含まれるだけでブロック / 確認されていた回帰（2.1.347〜）を修正。deny デモで長いコミットメッセージを使う場合は 2.1.349 以上。
  - 2.1.349 で sandbox のネットワーク確認が変更（未許可サイトへのコマンドは即失敗し、ターン後にカードで確認。`Ctrl+X O` でセッション中、`Ctrl+X Y` で常に許可）。sandbox の 1 枚に書くなら この挙動に合わせる（sandbox デモはしない方針は維持）。macOS / Linux の sandbox では shell の起動ファイルを空フォルダで実行（プロジェクト専用 alias が読まれない）も 2.1.349 の変更。想定問答で可。
- **次点 VS Code ターミナル読み取り**: 2.1.349 で「チャットをクリックした後に貼り付けた文字が許可確認の裏に消え、Enter でその確認を承認してしまう」不具合を修正 → デモは 2.1.349 以上（前回の 2.1.348 から引き上げ）。Autosave が `cat` / `head` などで読む前にもファイルを保存するようになった（デモ中に未保存の編集を読ませる場面がある場合に関係）。new look で `claudeCode.transcriptWidth: "full"` が追加（スクショの見た目に影響し得る）。
- **その他（短く）**:
  - `gh event listen`（保留）: gh v2.108.0 で PR コメント作成イベント `com.github.pull_request.comment.created.v1` を追加（preview のまま）。
  - plugin 配布（保留）: 2.1.349 で、project の `enabledPlugins` にあっても未 install の plugin を（`extraKnownMarketplaces` 設定時は）読み込まなくなった。`claude plugin install` か `/reload-plugins` が必要。
  - cloud scheduled task（保留）: 2.1.349 でキャンセルした cloud 実行が失敗表示になる不具合を修正。
  - Remote Control（保留）: 2.1.349 で作業中に Web / モバイルから送ったスラッシュコマンドがターン終了後に平文扱いになる不具合を修正。
  - Firebase の Crashlytics MCP（却下欄）: v15.40.0（12/14）で `list_events` が `filter.issueId` 必須に。

## 見送ったもの（候補にしていない）

- Claude Platform 組み込み plugin（2.1.349）、MCP events（2.1.349 / 12/15）: Pro / Max / Ultra のみで Team を含まない
- Sign in with Claude（plugins、beta、12/16）: Team も対象だが、対応 plugin の一覧がなく、アカウント作成 / ログイン用途のみで開発実務に直結しない
- OpenTelemetry for the Claude Platform GA、Rust SDK、MCP tunnels（Enterprise）、Security center（Enterprise）、PowerPoint / Word、managed MCP のファイル送受信（3P 向けと推測）: 社内の前提（Team プラン、API 利用未確認）に合わない
- `CLAUDE_CODE_WEB_SEARCH_MODEL`、サブエージェント同時実行上限 20→64、Linux の file watch 枯渇修正: 単独では 15 分にならない
- Gemini CLI v0.74.0: 前回見送り済み、新規リリースなし

## 取得できなかった URL

- https://code.visualstudio.com/updates （ENOTFOUND）
- https://cli.github.com/manual/gh_auth_login （ENOTFOUND。代わりに cli/cli#15361 で確認）
- https://firebase.google.com/support/release-notes/cli （ENOTFOUND）
- https://code.claude.com/docs/en/changelog （取得はできたが先頭が 2.1.348 のままで 2.1.349 未掲載。タグのページで確認）
- 一部だけ読めたもの: https://github.com/anthropics/claude-code/releases （一覧は 100,000 文字まで。2.1.349 の後半はタグのページで補完）
- workspace.google.com / workspaceupdates.googleblog.com / blog.google / github.blog / docs.github.com は ENOTFOUND が続いているため今回は試していない
