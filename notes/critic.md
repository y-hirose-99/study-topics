# critic レビュー 2026-12-17（JST）

- 対象: notes/trend-scout.md、notes/practitioner.md（新規: Sign in with Claude / gh v2.108.0 の期限付きトークン / Firebase CLI 16。既出: Claude Code 2.1.349〜2.1.351 の TOP1・TOP3・次点・plugin 配布への影響）
- 照合した一次情報（今回取得して原文を確認）:
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.349 （"released this 16 Dec 18:15"、年・TZ 表示なし。全文）
  - https://github.com/anthropics/claude-code/releases （v2.1.350 19:45 / v2.1.351 23:15 の本文。先頭 100,000 / 105,313 文字）
  - https://code.claude.com/docs/en/changelog （先頭が 2.1.348 のまま。2.1.349 未掲載）
  - https://code.claude.com/docs/en/permissions.md （Permission system 表、Read-only commands 節）
  - https://github.com/cli/cli/releases/tag/v2.108.0
  - https://github.com/cli/cli/issues/15361
  - https://github.com/cli/cli/releases/tag/v2.103.0
  - https://github.com/firebase/firebase-tools/releases/tag/v16.0.0
  - https://github.com/firebase/firebase-tools/releases （v15.34.1〜v16.0.0 の一覧）
  - https://claude.com/changelog/sign-in-with-claude-is-now-available
  - https://platform.claude.com/docs/en/manage-claude/oauth-apps/sign-in-with-claude
  - https://claude.com/resources/articles/connect-plugins-with-claude-account
- 結論の要約:
  - **Sign in with Claude は却下（5/1/3/1 = 10）。gh 期限付きトークンは条件付き（4/4/4/2 = 14、勉強会枠より周知優先）。Firebase CLI 16 は保留（5/2/4/3 = 14、社内 Firebase 利用の確認待ち）。**
  - **TOP3（17 / 17 / 16）の入れ替えはなし。** 新規 3 件はどれも 16 に届かない。
  - **2.1.349 の git 行は「リポジトリ内のサブフォルダだけを信頼している場合に確認が出る（auto mode は除く）」と読むのが自然**（理由は 2-1）。リポジトリのトップで起動するデモには影響しない見込み（推測、リハーサルで確認）。
  - 2.1.350 / 2.1.351 は "Bug fixes and reliability improvements" のみで中身は不明。

---

## 1. 新規候補

### 1-1. 自社 Web アプリに「Sign in with Claude」を付ける（beta、12/16）: **却下（5/1/3/1 = 10）**

#### 原文照合
| 主張 | 照合結果 |
|---|---|
| 12/16 公開、beta、Free / Pro / Max / Ultra / Team | **一致**（changelog "Signing in with Claude is in beta on Free, Pro, Max, Ultra, and Team plans."）。ただしこれは**サインインする利用者側**の対象プラン |
| OIDC authorization code flow + PKCE、受け取るのは承認された名前・メール（と ID トークン）、代理利用・課金はできない | **一致**（"Approving the sign-in doesn't let your app use Claude on the user's behalf or bill them."） |
| 開発側は first-party API の Claude Console organization が必要 | **一致**（"You need a Claude Console organization on the first-party Claude API (`api.anthropic.com`)."）。changelog 本文には書いてなく docs の Considerations にある |
| testing 状態ではテストユーザーのみ、公開には Anthropic の審査 | **一致** |
| "might not be suitable for production use" | **一致**（Beta Service の警告） |
| Enterprise の一部ユーザーはサインインできない | **一致**。加えて Enterprise とモバイルアプリ利用者は connector の dialog を見ないケースあり |
| 対応 plugin 22 件（Vercel、Netlify、Supabase、Sentry など） | **一致**（resources 記事。HubSpot / Plaud は coming soon で数に入らない） |
| practitioner「対応 plugin の一覧がなく」 | **誤り**。resources 記事に 22 件の一覧がある（changelog 本文に一覧がないだけ） |

#### 却下理由（具体的に）
1. **作る側の前提が社内にない可能性が高い。** Console organization（API 契約）が必要で、社内は Team プランで API 利用未確認。12/10 に却下した Async tools と同じ理由で、参加者のほぼ誰も手元で試せない。**実務 1**。
2. **使う側の話は 15 分にならない。** 利用者として Vercel や Sentry に Claude アカウントでサインインできる、は 1 行の周知で終わる。開発のワークフローも変わらない。
3. **デモが組めない。** Console organization がなければ OAuth app を登録できない。あっても OIDC の説明（PKCE、ID トークン検証、testing / 審査）で時間を食う。**デモ 1、15 分 3**。
4. 本番利用不可の beta で、社内に「Claude ログインを付けたいプロダクト」がある証拠もない（trend-scout 自身も「ない可能性が高い」と推測）。
- 出し直し条件: 社内に Console organization があり、かつ Claude 連携の自社 connector / Web サービスを作る計画がある場合のみ。保留枠に置く価値はない。

### 1-2. gh v2.108.0 で `gh auth login` が期限付きトークンになる: 再ログイン手順と落とし穴: **条件付き（4/4/4/2 = 14）**

#### 原文照合
| 主張 | 照合結果 |
|---|---|
| v2.108.0（12/16）から `gh auth login` が既定で期限付き・自動更新 | **一致**（"`gh auth login` now uses expiring credentials by default and refreshes them automatically."、Releases 表示 16 Dec） |
| 2.103.0 からは opt-in だった | **一致**。#15361 "Expiring tokens have been available as an opt-in since v2.103.0."。v2.103.0 は **10/21** 公開（"`gh` can now sign in with expiring OAuth credentials…"、`gh auth login --expiring` / `expiring_credentials enabled`）。→ **仕組み自体は約 2 か月前からある。新しいのは既定化だけ** |
| 対象は新しいブラウザ / device flow のログインのみ、既存ログインは動き続ける | **一致**（#15361） |
| `GH_TOKEN` / `GITHUB_TOKEN` / `--with-token` は影響なし | **一致**（`GH_ENTERPRISE_TOKEN` / `GITHUB_ENTERPRISE_TOKEN` も対象外） |
| Releases は logout → login を推奨 | **一致**（"We recommend upgrading, logging out with `gh auth logout`, then logging back in with `gh auth login`"） |
| opt-out は `--no-expiring` / `expiring_credentials disabled` | **一致**。補足: 旧 `--expiring` フラグは非推奨で効果なし、既存の期限付きを戻すのは `gh auth refresh --expiring=false` |
| 壊れる 4 パターン（コピー保存 / 複数マシン共有 / 更新中の kill / sandbox で書けない） | **一致**（#15361 の Common failure modes。sandbox は "Could not refresh or store the token" 警告） |
| Git 2.46 以上推奨、`git credential reject` | **一致** |
| GHES は 3.23 以上のみ、古いと警告して従来どおり | **一致** |
| `gh auth status` に "Expiring token that gh refreshes automatically" と期限が出る | **文言は未確認**。#15361 は「refreshed automatically とラベルされる」程度で、引用符付きの文言と「期限が出る」は確認できなかった。スライドには実機のスクショを使い、引用しない |
| `gh auth logout` は現在のトークンを失効させ、HTTPS 資格情報も消す | **一致**（"Signing out with `gh auth logout` also revokes your current token, so it can no longer be used."。scripts / secrets / cloud agents にコピーしたものも止まる） |
| 脆弱性 2 件（GHSA-jxhj-jfw3-9f2v、GHSA-pm92-hqc9-6v6p）、早く上げるよう求める | **一致**。深刻度の記載なし |
| `/web-setup` が期限付きトークンをアップロードしなくなった（2.1.349） | **一致**（"Fixed `/web-setup` uploading an expiring GitHub CLI token that cloud sessions can't renew. It now opens the web page for connecting GitHub instead"） |
| #15361 の起票者 babakks、pin 済み | **一致**（12/15 起票、labels enhancement / gh-auth）。メンテナのコメントはなし（bot のみ） |

#### 厳しめの評価
1. **新しさは 5 ではなく 4。** 「期限付きトークン」は 10/21（v2.103.0）からある機能で、12/16 は既定化。CLAUDE.md の「直近 1 か月以内のリリース」には形式上当たるが、話す中身の半分（仕組み・壊れ方）は 2 か月前から読める情報。「新機能」とは言わない。
2. **急ぐ理由が弱い。** 既存ログインは期限なしのまま動き続け、上げただけでは何も壊れない。壊れるのは「ログインし直した人」と「ログインし直した後にトークンをコピーしているツール」。15 分枠より、**周知 3 行（上げる / ログインし直すなら壊れ方を知っておく / Claude Code は 2.1.348 以上）**の方が費用対効果が高い。
3. **デモ映えは 2。** 見せられるのは `gh auth status` の表示が変わるところだけ。失敗（数時間後の期限切れ、リフレッシュトークン無効化）はスライド。しかも壇上で `gh auth logout` すると発表者のトークンが失効し、HTTPS 資格情報も消える（practitioner も注意済み）。練習用アカウントを用意しないと危ない。
4. **実務 4 は妥当。** GitHub は全員、Claude Code も `gh` を使う（TOP1 の `--comment` / `/loop`）。CI の `GH_TOKEN` 運用は影響なしと言えるのも安心材料。ただし gh を手で使う人の割合は未確認。
5. **15 分は 4。** 要点 3 つ（何が変わったか / 再ログイン手順 / 壊れ方）で収まる。
6. **重複**: 却下済みの gh v2.106.0（11/26、`gh auth logout` のトークン失効）と「logout で失効」が重なる。TOP1 の「gh サインアウト不具合（2.1.348 修正）」とも接点。過去テーマとは重ならない。
7. **推測の扱い**: 「Claude Code の sandbox 内で gh を動かすと更新トークンを保存できない」は、#15361 の一般論からの推測。Claude Code の sandbox の書き込み範囲（作業ディレクトリ中心）を考えると当たりそうだが（推測）、確認するまでスライドに書かない。
8. **周知として重要な点（両メモとも弱い）**: 既定化で「Claude Code が更新中の `gh` を止めるとサインアウトされる」不具合（2.1.348 で修正、"gh 2.103+"）の影響範囲が、opt-in した人だけから「2.108.0 でログインし直した全員」に広がる。**Claude Code 2.1.347 以下を使っている人が gh 2.108.0 で再ログインするとこれを踏み得る**（推測、論理的帰結）。周知では「先に Claude Code を 2.1.348 以上に上げてから gh を再ログイン」の順を書く。

#### 条件（どう直せば採用可か）
- 主役を「`gh auth login` が変わった」ではなく「**AI エージェント / スクリプトから gh を使うときのトークンの扱い**」に寄せる（毎回 `gh auth token`、マシンごとにログイン、更新中に止めない、Claude Code は 2.1.348 以上、`/web-setup` は 2.1.349 以上）。
- デモは練習用 GitHub アカウントで行う。
- 「新機能」ではなく「10/21 から opt-in、12/16 に既定化」と書く。
- これで 4/4/4/2 = 14。デモ映えが上がる要素はなく、TOP3 には届かない。**勉強会枠は 5 分の LT か、TOP1 の構成 3 に 1 枚。周知は今回すぐ出す。**

#### 4 軸
| 軸 | practitioner | critic | 理由 |
|---|---|---|---|
| 新しさ | 5 | **4** | 既定化は 12/16 だが機能は 10/21 から |
| 実務への効き | 4 | **4** | GitHub 全員、Claude Code も gh を使う |
| 15 分で話せるか | 4 | **4** | 要点 3 つ |
| デモ映え | 3 | **2** | 表示の変化だけ、logout は発表者のトークンを失効 |
| 合計 | 16 | **14** | |

### 1-3. Firebase CLI 16 に上げるときに踏むもの: **保留（5/2/4/3 = 14、社内 Firebase 利用の確認待ち）**

#### 原文照合
| 主張 | 照合結果 |
|---|---|
| v16.0.0（12/16 22:22）、major | **一致** |
| Emulator は Java 25 未満を非サポート | **一致**（"[BREAKING] Removed support for running emulators with Java versions prior to 25."、Firestore emulator も最低 JRE 25） |
| Node.js 20 サポート終了 | **一致**（"Dropped support for Node.js 20"） |
| Dart SDK 3.13.3 未満を非サポート | **一致**（Dart functions のデプロイとエミュレーション。`dart build cli` で常にクロスコンパイル） |
| `firebase.json` のトップレベル `firebase` / `rules`、`emulators.apphosting.startCommandOverride` を削除 | **一致**（移行先は `.firebaserc`、`database.rules`、`startCommand`） |
| `firebase init` から Extensions 削除、`ext` 非推奨 | **一致** |
| MCP server の canned prompts 削除、agent skills が代替 | **一致**（`npx skills add firebase/agent-skills`） |
| （両メモが落としている点）Java の件は予告済み | **v15.39.0（12/10）で "Deprecated Java versions below 25. Support will be dropped in Firebase CLI v16."** と警告済み。Node 20 の予告は v15.x になし |
| 「Flutter 3.50 は Dart 3.14 系なので Dart 3.13.3 の下限は通常問題なし」 | 妥当。ただし Dart の下限は **Dart で書いた Cloud Functions** だけの話。Flutter アプリ側には関係しないので、スライドでは「Dart functions を使っていなければ無関係」と書く |
| Java 25 未満で起動拒否か警告か | **未確認**（v16 のノートは "Removed support" のみ）。デモの成否がここにかかる |

#### 厳しめの評価
1. **最大の問題は社内利用が未確認なこと。** 11/25 にも Firebase CLI（Crashlytics MCP）を「社内利用未確認」で却下している。前提が同じまま点を付けると実務を水増しすることになる。「Flutter 中心だから Firebase を使っているはず」は推測にすぎない。確認できるまで**実務 2**。
2. **影響を受ける人はさらに絞られる。** 破壊的なのは Emulator Suite と CI からの deploy を使う人。アプリに Firebase SDK を入れているだけの人（クライアント SDK）は firebase-tools を触らない。Web / インフラには関係が薄い。
3. **15 分は 4。** 3 点（Java 25 / Node 20 / `firebase.json`）に絞れる。TOP2 と同じ「移行もの」なので同じ回なら後ろ。
4. **デモは 3。** Java 21 → 25 の切り替えと Emulator の初回ダウンロードで 30 分には収まる見込みだが、失敗時の表示が未確認。v15.39.0 以降では警告が出るはずなので、「v15.40 で警告 → v16 で失敗 → Java 25 で起動」の流れは作れる可能性がある（推測、リハーサル要）。
5. **根拠**: GitHub Releases（一次情報）だけで減点は不要。firebase.google.com は今回も読めず。
- **出し直し条件**: 社内で Firebase Emulator Suite か firebase-tools の CI deploy を使っているチームがあると確認できれば実務 4 → 5/4/4/3 = 16（TOP3 と同点、デモ 3 なので入れ替えまではしない）。Emulator で Java 21 環境の失敗表示をリハーサルで確認できればデモ 4 → 17 の可能性（推測）。
- **周知（勉強会と別）**: Firebase を使うチームがあれば「CI の `npm i -g firebase-tools` を版固定。上げる前に Java 25 / Node 22 以上」を 1 行で。

#### 4 軸
| 軸 | practitioner | critic | 理由 |
|---|---|---|---|
| 新しさ | 5 | **5** | 12/16、major |
| 実務への効き | 3 | **2** | 社内 Firebase 利用未確認。Emulator / CI deploy 利用者に限られる |
| 15 分で話せるか | 4 | **4** | 要点 3 つ |
| デモ映え | 3 | **3** | 失敗表示が未確認 |
| 合計 | 15 | **14** | |

---

## 2. 既出候補への影響（Claude Code 2.1.349〜2.1.351）

### 2-1. 2.1.349 の git 行の原文と係り方
- **原文（"Changed" 節の 1 行。全文確認）**:
  > Changed Claude's `git status`, `diff` and `log` to ask first, except in auto mode, where you trust only a folder inside the repository; trust its top folder, or use `--add-dir ~` if it's your home
- 両メモの引用は原文と一致。
- **係り方の判断（critic）**: 「**リポジトリ内のサブフォルダだけを信頼している（作業ディレクトリにしている）場合に、`git status` / `diff` / `log` が確認を求めるようになった。auto mode は除く**」と読むのが自然。trend-scout の「auto mode 以外では毎回確認になる」読みは採らない。理由:
  1. 対処法が「そのトップフォルダを信頼する」「（リポジトリが）ホームなら `--add-dir ~`」になっている。「常に確認」なら、トップフォルダを信頼しても解消しないはずで、対処法として意味をなさない。
  2. permissions.md の Read-only commands は「read-only なコマンドは作業ディレクトリ内のパスでのみ確認なし」「作業ディレクトリ外のパスはほとんど確認が出る」と書いている。`git status` / `diff` / `log` はリポジトリ全体を読むので、サブフォルダ起動では作業ディレクトリの外を読むことになる。今回の変更はこの原則に git を揃えたものと読める（推測）。
  3. 同じ節に既に「`git` in another repository: … `git status` can prompt（v2.1.325〜）」の項があり、git の読み取りに条件付きで確認が出るのは既存の考え方。
- ただし **docs は未更新**（permissions.md は今も "read-only forms of `git`" を確認なしの一覧に入れ、サブフォルダの条件は書いていない。docs の changelog も先頭 2.1.348）。読み方は推測の域を出ないので、**断定せずリハーサルで確認**。

### 2-2. TOP1 `/code-review` + `/loop` — **17 据え置き（12/19 以降 16）**
- **git 行の影響**: デモ用リポジトリを**トップフォルダで起動し信頼**すれば、2-1 の読みでは確認は増えない（推測）。リハーサルで「サブフォルダで起動しない」をメモに追加。`/code-review` が内部で呼ぶ git にこの確認が掛かるかは一次情報に記載なし（不明）。
- **打ち間違えフラグ**: "Fixed `/code-review` saying nothing about a mistyped flag such as `--fixx`; it now names the flag and lists the valid ones" → 一致。**「Fixed」節の不具合修正**で、機能追加ではない。デモで `--include-nits --include-pre-existing` を打つので、2.1.348 だと打ち間違えが無言で無視される。案 A の固定版を 2.1.349 以上にする理由になる。スライドに足す価値はない（リハーサルメモ）。
- **2.1.350 / 2.1.351**: どちらも "Bug fixes and reliability improvements" のみ。中身が読めないので、案 A の固定版は「**リハーサル時点の最新（現時点で 2.1.351）を 1 つ選んで固定**」でよい。2.1.349 と 2.1.351 のどちらが良いかは一次情報から判断できない。
- 15 分を 4 に戻す条件（バグ検出 / 7 分枠 / 構成 1 書き直し）は不変。12/19 期限も不変。

### 2-3. TOP3 許可確認との付き合い方 — **16 据え置き（12/25 以降 15）**
- 構成 1 で「read-only コマンド（git の読み取りを含む）は確認なしで動く」と言う場合、**「作業ディレクトリ内なら」を必ず付ける**。git については「2.1.349 からサブフォルダで起動すると `git status` / `diff` / `log` が確認される（changelog の文の自然な読み。docs 未反映）」を想定問答に。スライドへの追記凍結の方針は維持し、断定する文を足さない。デモでサブフォルダ起動しない。
- 10,000 文字超コマンドの heredoc 誤ブロック修正（2.1.347 回帰）、sandbox のネットワーク確認変更（`Ctrl+X O` / `Ctrl+X Y`）、`blockReadsOutsideWorkingDirectories` 時の誤確認修正、sandbox の startup files を空フォルダで実行 → 原文一致。どれも想定問答で足りる。
- 補足: docs は「10,000 文字を超えるコマンドは解析範囲外なので常に確認」と書いている。2.1.349 の修正は「ブロック / deny・ask の誤適用」の話で、10,000 文字超が確認なしになるわけではない。混同しない。

### 2-4. 次点 VS Code — **16 据え置き。デモは 2.1.349 以上**
- 原文: "[VSCode] Fixed text pasted after a click in the chat being lost behind a permission prompt, where pressing Enter then approved the request" → 一致。12/16 の #116867（2.1.348）とは別の経路（貼り付け）の誤承認。デモの最低版を 2.1.349 に上げる。
- サブエージェントの No で作業が消える修正、MCP 再読み込みで開いているファイル / 選択が消える修正、`claudeCode.transcriptWidth: full`、Autosave が `cat` / `head`（と一部 `sed`）の前にも保存 → 一致。スクショは `transcriptWidth` の設定を揃える。

### 2-5. 保留 plugin 配布 — **11 → 10 に下げる案（不利な変更）**
- 原文 2 行:
  > Changed interactive sessions to stop loading uninstalled plugins from a project's `enabledPlugins` when its `extraKnownMarketplaces` are set up. Install them, or run `/reload-plugins`
  > Changed startup to stop downloading a plugin from your own `enabledPlugins` when only the project declares its marketplace or the project sets custom environment variables; run `claude plugin install`
- trend-scout の要約は 2 行目の「project が custom environment variables を設定している場合」の条件を落としている。
- 「リポジトリにコミットすれば配れる」がさらに成り立たなくなり、各自 install 前提が強まった。本案の価値（チームに配る）を直接削るので、実務 3 → 2 で **10** を提案（12/7 の出し直し条件「13 程度」も 12 程度に下方修正、推測）。
- `gh skill install ... --agent claude-code --scope project` は二次情報のみ（cli.github.com 未取得）。紹介に使わない。v2.108.0 で確認できたのは `gh skill install` の高速化（平均約 37 倍）だけ。

### 2-6. その他（短く）
- `gh event listen`（保留 14）: v2.108.0 で `com.github.pull_request.comment.created.v1` 追加、preview のまま → 一致、点不変。
- cloud scheduled task: キャンセルした cloud 実行が失敗表示 → 一致。`/web-setup` の件は 1-2 を参照。
- Remote Control: web / mobile からのスラッシュコマンドが平文扱い → 一致。
- MCP events と Claude Platform 組み込み plugin: どちらも "Pro, Max and Ultra"（MCP events は "opt-in beta"、Claude Platform は interactive terminal のみ）→ Team 対象外。見送り妥当。
- 周知候補「MacBook のふたを閉じて一晩で使用量を使い切る」修正 → 原文一致（"sending the same long request again at each short wake, which used up usage overnight and then failed the turn"）。

### 2-7. TOP3 の入れ替え: **なし**
- 新規の最高は gh（14）と Firebase（14、保留）。TOP3（17 / 17 / 16）にも次点 VS Code（16）にも届かない。
- Firebase は社内利用が確認できれば 16 で TOP3 と同点になり得るが、デモ映え 3 で TOP3（デモ 4）を抜けない。12/19 に TOP1 が 16 に落ちた後も、16 同点の比較ではデモ映えと実務の確度で現 TOP3 を残すのが妥当。

---

## 3. 両メモの事実主張の照合（修正リスト）

| 箇所 | 照合結果 | 修正 |
|---|---|---|
| trend-scout「git 行は『auto mode 以外では毎回確認』とも読める」 | 対処法の文と矛盾するので採らない（2-1） | 「サブフォルダだけを信頼している場合（auto mode 除く）と読むのが自然。docs 未反映で断定はしない」 |
| practitioner gh「新しさ 5（12/16）」 | 機能は v2.103.0（10/21）から opt-in | 「12/16 は既定化」。新しさ 4 |
| practitioner gh「`gh auth status` に "Expiring token that gh refreshes automatically" と期限が出る」 | 文言・期限表示とも一次情報で確認できず | 引用符を外し、実機スクショで示す |
| practitioner「Sign in with Claude は対応 plugin の一覧がない」 | resources 記事に 22 件の一覧あり | 削除 |
| trend-scout plugin 配布の 2 行目要約 | 「project が custom env vars を設定」の条件が抜けている | 原文どおりに |
| practitioner Firebase の Java 25 | v15.39.0（12/10）で予告済みが抜けている | 「v15.39.0 で警告、v16 で削除」 |
| practitioner Firebase「Dart 3.13.3 下限」 | Dart で書いた Cloud Functions 限定の話 | 「Dart functions 利用時のみ」 |
| trend-scout「`gh skill` は v2.90.0（2026-04）から」 | 二次情報のみ。今回も一次情報未確認 | 推測扱いのまま、スライドに使わない |
| 周知（gh）の順序 | 両メモとも Claude Code の版との順序を書いていない | 「Claude Code を 2.1.348 以上に上げてから gh を再ログイン」（推測、2.1.348 の修正行からの帰結） |

---

## 取得できなかった URL / 一部のみ
- 取得に失敗した URL: なし（今回 critic が試したものはすべて取得できた）
- 一部だけ確認:
  - https://github.com/anthropics/claude-code/releases （100,000 / 105,313 文字。v2.1.348〜v2.1.351 は範囲内）
  - https://code.claude.com/docs/en/changelog （先頭 100,000 / 1,678,719 文字。先頭が 2.1.348 であることのみ確認）
  - https://code.claude.com/docs/en/permissions.md （先頭から Redirections 節の冒頭まで。Read-only commands 節は全文）
  - https://github.com/cli/cli/releases/tag/v2.108.0、https://github.com/cli/cli/issues/15361、https://github.com/firebase/firebase-tools/releases/tag/v16.0.0 は取得ツールの都合で要約 + 短い引用のみ（全文の逐語は未取得）
- 試していない（両メモで ENOTFOUND 報告済み）: https://cli.github.com/manual/gh_auth_login 、https://cli.github.com/manual/gh_skill 、https://firebase.google.com/support/release-notes/cli 、https://code.visualstudio.com/updates 、workspaceupdates.googleblog.com ほか Google 系、github.blog、docs.github.com
- 未確認: git 行の実際の挙動（サブフォルダ起動で確認が出るか、`/code-review` 内部の git に掛かるか）、2.1.350 / 2.1.351 の中身、`gh auth status` の表示文言、Claude Code sandbox 内で gh の更新トークンが保存できるか、Firebase v16 で Java 21 のときの失敗表示、社内の Firebase / Console organization 利用
- 今回もツール呼び出しごとに PostToolUse hook のエラー（`/root/.claude/hooks/wf-collector.py` がない、`base64: invalid input`）が出た。照合には影響なし
