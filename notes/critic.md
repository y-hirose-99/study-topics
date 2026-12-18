# critic レビュー 2026-12-18（JST）

- 対象: notes/trend-scout.md、notes/practitioner.md の新規候補 4 件（MCP 引数ルールは両メモ共通なので 1 件にまとめた）と、既存の TOP3・次点への影響 5 点
- 今回取得して原文を確認した一次情報:
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.352 （"17 Dec 18:35"、年・TZ の表示なし。本文全文。ページに "7 commits to main since this release" とある）
  - https://code.claude.com/docs/en/permissions#match-by-input-parameter （docs 検索 API で節全文）
  - https://code.claude.com/docs/en/code-review-local （全文）
  - https://code.claude.com/docs/en/large-codebases （全文）
  - https://code.claude.com/docs/en/interactive-mode#diff-dialog （docs 検索 API で節全文）
  - https://github.com/github/github-mcp-server/releases/tag/v2.4.1 、https://github.com/github/github-mcp-server/pull/3986 、README.md（raw）、docs/feature-flags.md（raw）
  - https://claude.com/changelog/claude-whiteboards-is-now-generally-available 、https://support.claude.com/en/articles/18324319
  - https://claude.com/changelog/claude-sheets-is-generally-available 、https://support.claude.com/en/articles/18324300
  - https://cloud.google.com/blog/products/ai-machine-learning/whats-new-gemini-agent
  - https://github.com/firebase/firebase-tools/releases/tag/v16.0.1 、https://github.com/actions/runner-images/issues/15552 、https://github.com/vercel/next.js/releases
- **結論の要約**
  - MCP 引数ルール: **単独枠は却下寄りの条件付き（5/2/3/3 = 13）。推奨は TOP3 構成 3 への吸収（1 枚）。** practitioner のデモ案の `mcp__github__create_issue` は、現行の GitHub MCP にそのツール名がないので、ルールが何にも当たらない（2-1）。
  - Whiteboards: **却下（4/1/4/3 = 12）**
  - `--add-dir` + `/diff` タブ: **条件付き（3/3/4/3 = 13）**。Flutter を前面に出すと過去テーマと重なる。
  - Claude Sheets: **却下（4/2/4/3 = 13）**
  - TOP3 の入れ替えはなし。新規で 16 に届くものもない。

---

## 1. 新規候補

### 1-1. MCP ツールの引数単位の deny / ask（2.1.352）で GitHub MCP の書き込み先を絞る（trend-scout / practitioner 共通）

**判定: 単独枠は条件付き（5/2/3/3 = 13）。推奨は TOP3 構成 3 への吸収。**

#### 原文照合
| 主張 | 照合結果 |
|---|---|
| 2.1.352 で settings の deny / ask が MCP ツールの引数 1 つにマッチ | **一致**。"Added support in settings files for deny and ask rules on one parameter of an MCP tool, such as `mcp__github__create_pull_request(repo:acme*)`" |
| docs は「settings 読み込み時は括弧付き `mcp__` ルールを読み飛ばす」のまま | **一致**（12/18 時点）。"To match a parameter on an MCP tool, pass a deny rule with `--disallowedTools`. When Claude Code loads a settings file, it skips any `mcp__` rule that has parentheses." 続けて "Claude Code lists the skipped rule in the invalid-settings dialog when an interactive session starts, and in `claude doctor` output" とある → リハーサルでの確認方法は具体的に決まる |
| 制約（トップレベルのスカラー引数のみ、1 ルール 1 引数、`*`、省略された引数には当たらない） | **一致**。ただし節の冒頭は "Deny and ask rules can match a top-level input parameter on **any built-in tool**"。MCP にも同じ制約が当てはまるかは docs に書かれていない（両メモの「未確認」は正しい） |
| allow には使えない | **一致**。"allow rules continue to use each tool's own specifier syntax" |
| practitioner「以前から `--disallowedTools` ではできた」 | **deny だけ一致**。docs が CLI で書けると言っているのは deny だけ。ask を CLI で書けるとは書いていない。「deny / ask が以前から CLI でできた」とは言わない |
| GitHub MCP v2.4.1（12/17 13:32）、v2.3.0 からの比較 | **一致**（"Full Changelog: v2.3.0...v2.4.1"） |
| auto-merge ツール `enable_pull_request_auto_merge`、`pull_requests_granular` 配下 | **一致**（#3986 "The new write tool is available only when `pull_requests_granular` is enabled"。feature-flags.md の同フラグの一覧にも載っている）。PR のマージは **12/1**（commit 9b7b200）。リリースが 12/17 |
| planning status、Copilot task status、`list_code_quality_findings`、#4126 | **一致**（#3958 / #4074、#3859、#3564、#4126） |
| practitioner のデモ `mcp__github__create_issue(repo:practice-prod*)` | **成り立たない**。README に `create_issue` はなく、Issue 作成は `issue_write`（`method` が `'create'` / `'update'`）。このルールはどの呼び出しにも当たらない。しかもツール名に `_` を含むので、誤ルール検査の対象外になり警告も出ない（12/4 に確認した落とし穴そのもの）。デモが「確認が出ない」で終わる |
| practitioner「GitHub MCP は snake_case」 | **不正確**。`merge_pull_request` は `pullNumber` / `expectedHeadSha`、`update_dependabot_alert` は `alertNumber` で camelCase が混在している。#3986 の新ツールは `pull_number` / `expected_head_sha` |
| trend-scout「`repo:acme*` が owner か repo 名かはスキーマ次第」 | `create_pull_request` の引数は `owner` / `repo` / `base` / `head` / `title`（README）。`repo` はリポジトリ名で、owner（org）は別の引数。`repo:prod-*` は「どの org でも、名前が prod- で始まるリポジトリ」に当たる。org 単位で絞るなら `owner:` のルールを別に書く（推測。MCP での挙動は未確認） |

#### 厳しめの評価
1. **単独 15 分には前提知識が重すぎる。** 「MCP とは / GitHub MCP の繋ぎ方 / permission rule の書式」を説明しないと本題に入れない。参加者のうち、Claude Code に GitHub MCP を繋いでいる人の割合は未確認。社内では gh で済ませている人が多い可能性が高い（推測。TOP1 も gh 前提）。実務は 2。
2. **デモ準備のリスクが大きい。** 練習用 org、`pull_requests_granular` を使わない書き込みツール選び、docs と changelog の食い違いの確認、ツール名・引数名の実機確認が必要。両メモの「10 分で準備」は楽観的すぎる。デモは 3。
3. **security boundary ではない。** 省略された引数には当たらない。同じことができる別のツールもある（`issue_write` と `update_pull_request_*` など）。どちらも当たらない経路になり得る（推測）。「リポジトリ単位で縛れる」と言い切ると誤解を招く。
4. **TOP3 構成 3 とほぼ同じ内容。** 単独枠にすると TOP3 から 1 枚を抜いて 15 分に引き延ばすことになる。

#### 単独枠か TOP3 吸収か → **TOP3 構成 3 に吸収（1 枚）**
- 2.1.352 で、settings に書いたルールが効くこと、`claude doctor` に skipped と出ないことをリハーサルで確かめられた場合だけ、構成 3 の落とし穴「括弧付き `mcp__` は読み飛ばし」を次の 1 枚に差し替える（2 も参照）。
  - 2.1.351 以前: 読み飛ばされる（docs どおり）
  - 2.1.352 以上: deny / ask で引数 1 つまで書ける（changelog。docs は未更新）。allow には書けない
- 落とし穴として最も伝える価値があるのは「**ツール名を間違えても無警告で何にも当たらない**」（`create_issue` の実例）。これは 12/4 からある落とし穴の具体例として使える。
- TOP3 の新しさ: 中核は 2.1.332 のまま。1 枚足しただけで 12/25 以降も 5 を保つ、という practitioner の推測は採らない（12/25 以降は 15 のまま）。
- Backlog MCP / Dependabot の保留枠には「書き込み抑止を引数で書ける可能性」として 1 行だけ足す。点は変えない（引数名が未確認のため）。

#### 4 軸（単独枠の場合の参考点）
| 軸 | trend-scout / practitioner | critic | 理由 |
|---|---|---|---|
| 新しさ | 5 | **5** | 12/17 |
| 実務への効き | 3 | **2** | GitHub MCP を Claude Code に繋いでいる人に限られる。社内での利用は未確認 |
| 15 分で話せるか | 4 | **3** | MCP と permission の前提説明が重い |
| デモ映え | 3 | **3** | 練習用 org が必要。docs と食い違っているのでリハーサル必須 |
| 合計 | 15 | **13** | |

### 1-2. Claude Whiteboards GA（12/17、Team は既定 ON）（trend-scout）

**判定: 却下（4/1/4/3 = 12）**

#### 原文照合
| 主張 | 照合結果 |
|---|---|
| 12/17 GA、11 月に beta | **一致**（changelog の日付は December 17, 2026） |
| Free〜Enterprise。Team は既定 ON、Enterprise は 1/6 から既定 ON（設定未選択の組織のみ） | **一致**（support "It's on by default on Team plans."。Enterprise は "January 6, 2027"） |
| Free はリンク・招待で共有できない | **一致** |
| doc / deck に変換できる | **一致**（"ask Claude to turn the board into a doc or deck"） |
| （メモにない点） | 使用量はプランの上限に数えられる。上限は 3,000 アイテム / 約 3.5 MB。社外の招待は Owner が "Email invitations outside your organization" を ON にする必要がある |

#### 却下理由
1. **開発業務に直結しない。** ふりかえり・ブレストの道具で、モバイル / Web / インフラの誰の技術とも結び付かない。実務は 1。
2. **過去テーマと重なる。** 一番の見せ場の「ボードを deck に」は、資料作成のワークフローという点で過去テーマ「Markdown → PPTX」と同じ領域。外すと見せ場がなくなる。
3. **社内の公式 AI は Gemini。** Workspace の共有資料との棲み分けの話になり、Duet を却下したときと同じく、社内の合意の問題に寄っていく。
4. 新しさは 4。GA というラベルの変化だけで、beta は 11 月からある。
- 扱い: 「Team で既定 ON になった」の周知 1 行（Explore と同じ Owner 設定画面）。勉強会枠には出し直さない。

### 1-3. `--add-dir` と `/diff` のリポジトリタブ（2.1.352）で Flutter アプリと共通パッケージを 1 セッションで直す（practitioner）

**判定: 条件付き（3/3/4/3 = 13）**

#### 原文照合
| 主張 | 照合結果 |
|---|---|
| 2.1.352 で `/diff` にリポジトリ別のタブ、複数リポジトリを含むフォルダでも `/diff` が使える | **一致**。"Added tabs to `/diff` for your session's repositories, such as one added with `/add-dir`, and `/diff` support for sessions started in a folder that holds several repositories" |
| docs の Diff dialog 節にタブの記載なし | **一致**。この節にあるのは `source` picker（`T1`, `T2`…/`Current`）と、"against whatever you last chose in the diff panel **for this repository**" だけ |
| `additionalDirectories` は CLAUDE.md を読まない。`--add-dir` / `/add-dir` は skills を読み、CLAUDE.md は env が `1` のときだけ | **一致**（large-codebases の表）。ただし practitioner は、`additionalDirectories` の skills の扱いを落としている。表では "When you set it in `.claude/settings.local.json`, in v2.1.349 or later" に読む。早見表を作るならこの行も入れる |
| 足したフォルダの信頼確認（2.1.326〜）、ネットワークパスは不可 | 今回は照合していない（未確認） |
| self-hosted runner の `EnterWorktree` の breaking | **一致**（"Self-hosted runner: Changed (breaking) `EnterWorktree`…"）。ただし参加者には無関係なので、スライドから外す |

#### 厳しめの評価
1. **新しいのは changelog の 1 行だけ。** 中核の `--add-dir` は既存で、`/diff` のタブは docs に記載がない。新しさは 3（practitioner の 4 は甘い）。
2. **過去テーマと重なる。** タイトルの「Flutter アプリと共通パッケージを Claude Code で直す」は、過去テーマ「Claude を使った Flutter モバイル開発の実践」と実質的に被る。TOP1 の「Flutter デモは避ける」方針とも衝突する。
3. **デモの不安要素。** 2.1.349 の git の確認の変更（12/17 の TOP1 メモ）と、docs の「別リポジトリの `git status` は確認が出ることがある（v2.1.325〜）」がある。足したリポジトリ側で git の確認が連発して、7 分に収まらない恐れがある（推測）。タブの操作キーは docs になく、画面を見ないと書けない。
4. 15 分は 4。要点 3 つ（足し方 3 種と読み込まれるもの / 横断の修正と `/diff` / 落とし穴）で収まる。

#### 条件（どう直せば通るか）
- 主役を Flutter から外し、「**複数リポジトリにまたがる変更を 1 セッションでやる**（Web フロント + API）」にする。Flutter は「共通パッケージを持つ構成にも同じ」と 1 行だけ触れる。
- 「新機能」は `/diff` のタブだけ、と明言する。早見表には、`additionalDirectories` の skills の行（`settings.local.json`、2.1.349 以上）を入れる。
- 2.1.352 で、足したリポジトリの git が確認を求めるかどうかをリハーサルで確かめる。求めるなら、対処（信頼のコマンド）を 1 枚にする。
- これでも 3/3/4/3 = 13。保留枠の上位（14〜16）にも届かないので、**保留**が妥当。

### 1-4. Claude Sheets GA（12/17）で Backlog 課題 CSV から進捗トラッカー（practitioner）

**判定: 却下（4/2/4/3 = 13）**

#### 原文照合
| 主張 | 照合結果 |
|---|---|
| 12/17 GA、全プラン | **一致**（"rolling out on all plans, including Free"） |
| Team は既定 ON、Owner が Organization settings > Artifacts で OFF | **support で一致**（"on by default on Team plans"。設定は Templates の下）。changelog の本文には Team の記載がなく、書かれているのは Enterprise の 1/6 だけ |
| CSV / Google Sheets / Excel のインポート、.xlsx / CSV の書き出し、"Send to" で Google Sheets へ | **一致**。ただし原文は "You may be asked to connect the tool first."（practitioner の引用 "You may need to connect that tool first" は文言が違う。意味は同じ） |
| 最初は非公開、"Anyone with the link" はサインインした Claude ユーザーのみ閲覧 | **一致** |
| GA で増えた機能の範囲は不明 | changelog は Connected sheets / Dynamic sheets / Custom visuals / Walkthroughs / ピボット・フィルタビューを列挙している。どれが GA で増えたかは、beta のエントリと突き合わせないとわからない（未照合） |
| trend-scout「Google Sheets / Excel 連携には触れていない」 | changelog についてだけ正しい。support 記事には、インポートと Send to の記述がある |

#### 却下理由
1. **エンジニア向けの勉強会で、実務に効く人が少ない。** 進捗の集計はチームリード・PM の仕事で、開発作業そのものではない。実務は 2（practitioner も 2）。
2. **社内の正本へ持っていく経路が詰まっている。** 見せ場の「Send to Google Sheets」には、コネクタの接続が要ることがある。そうなると、Google Workspace のデータを Claude とやりとりする社内合意が必要になる。Duet を却下したのと同じ論点で、未解決。
3. **社内の公式 AI（Gemini）と真正面から重なる。** Google Sheets で同じことを Gemini でやる、で済む話になりやすい。比較をしないと決めても、質疑で必ず聞かれる。
4. **データの問題。** 実際の Backlog 課題 CSV は使えない。ダミーでは見せ場が弱い。
- 扱い: Whiteboards とまとめて「Team で既定 ON になった artifact 系（Sheets / Whiteboards）」として Owner 周知の 1 行にする。勉強会枠には出さない。

---

## 2. 既存の TOP3・次点への影響（両メモの主張の原文照合）

### 2-1.（主張 1）TOP1 の案 A の固定版を 2.1.352 にすべきか → **すべき（下限は 2.1.349 のまま、固定する 1 版を 2.1.352 にする）**
| 主張 | 照合結果 |
|---|---|
| `/code-review --stack` 追加 | **一致**（Added 節）。docs（code-review-local）に `--stack` はない。あるのは "Branch stacked with Graphite or git-town: Claude Code v2.1.347 or later compares against the parent branch" だけ → **デモにもスライドにも入れない。想定問答 1 行** |
| `claude -p` / VS Code で小さな指摘を隠す | changelog は **Changed 節**。ただし docs は「`claude -p` は v2.1.347 から、VS Code は v2.1.348 から」と既に書いている。changelog の版と食い違っている（どちらが正しいかは判断できない）。TOP1 のデモはターミナルなので**影響なし**。スライドに版を書かない |
| 2.1.349 の git 毎回確認の回帰を修正 | **一致**。ただし対象は "below a home folder that is a git repository" だけ（Fixed 節）。ホームフォルダを git 管理していない人には関係がない。リハーサルメモ「トップフォルダで起動・信頼」はそのまま |
| 勝手に始まる `/loop` を修正 | **一致**。"Fixed wake-ups that Claude schedules for itself often running as a `/loop` that nobody started"。構成 3 で `/loop` を見せるので、デモ中に身に覚えのない `/loop` が出る事故を避けられる。**2.1.352 を選ぶ一番の理由** |
| Esc で「拒否された」と伝わり作業を 2 回やる不具合の修正（practitioner） | **一致**。docs の「`/loop 5m` は Esc で止まらず cancel と頼む」とは別の話。リハーサルメモは変えない |
| `Reusing high effort, the level you typed last time` | **一致**（docs）。「effort を明示する」の根拠になる |
- 結論: 案 A は「**2.1.352 に固定して再リハーサル**」。下限（2.1.349）は変えない。リリースページに "7 commits to main since this release" とあり、近いうちに 2.1.353 が出る可能性がある。それでも 12/19 の判断では追いかけず、2.1.352 で固定する。12/19 の期限と「3 条件が通れば 18」は変わらない。

### 2-2.（主張 2）TOP3 の落とし穴「括弧付き `mcp__` ルールは読み飛ばし」の扱い
- docs（現在も読み飛ばし）と changelog 2.1.352（settings で deny / ask に引数 1 つ）は**原文どおり食い違っている**。両メモの指摘は正しい。
- 扱い（1-1 と同じ）:
  - リハーサル前: 現行のまま、「2.1.351 以前は読み飛ばし。2.1.352 で変わったと changelog にある」の 1 行。断定はしない。
  - 2.1.352 のリハーサルで効いた場合: 1-1 の 1 枚に差し替える。`claude doctor` / 起動時の invalid-settings dialog に出ないことを確認する（docs が挙げている確認先）。
  - 効かなかった場合: 現行のまま。changelog の 1 行は想定問答に回す。
- TOP3 のデモ版は「2.1.348 以上」。差し替えたら、その 1 枚だけ「2.1.352 以上」と明記する。

### 2-3.（主張 3）2027-01-05 以降、プロキシ / custom CA 配下の有料サブスクリプションが `/v1/messages/` 配下へ
- 原文（Changed 節）: "Changed soon (January 5, 2027 or later): all paid subscriptions behind a proxy or custom CA will send some requests to paths under `/v1/messages/`. Proxy rules should match the `/v1/messages` prefix"
- 直前の行は "Changed Pro, Max and Ultra sessions with custom certificate or TLS settings: some model requests now use paths under `/v1/messages/`" で、こちらは 2.1.352 で既に適用されている。
- **Team が含まれるか**: プランの名前は書かれていない。直前の行がプランを列挙しているのに対して、この行は "all paid subscriptions" と書いている。この対比から、**Team も含むと読むのが自然**。ただし明記はないので、断定はしない。
- 注意点:
  - "or later" なので、1/5 ぴったりに切り替わるとは限らない。
  - Claude Code の changelog なので、対象は Claude Code。claude.ai / Desktop のチャットが含まれるかは書かれていない。
- 扱い: 勉強会のネタではなく、**インフラへの周知**。社内プロキシで、パスの完全一致で許可しているルールを前方一致にする。12/15 からの確認事項（2.1.347 の TLS の変更）と一緒に聞く。

### 2-4.（主張 4）Gemini agent / minis の一次情報は、保留（11 点）の再評価条件を満たすか → **半分だけ満たす。11 → 13、保留のまま**
- cloud.google.com のブログを取得できた。2026-12-09 付け、Google Cloud CEO の署名入りの公式ブログ。引用は trend-scout のメモと一致した:
  - "Starting December 9, the Gemini agent begins a phased global rollout…"
  - "existing customers will begin seeing it roll out in their accounts over the coming weeks"
  - "Personal and team minis are in preview now and will be rolling out over the next 10 days."
- 再評価条件の 1 つ目「workspace 系の一次情報が読める」: workspace.google.com 自体は今回も読めていない。それでも Google の公式一次情報なので、**実質的に満たす**と判断する。二次情報だけの減点（新しさ・実務 各 -1）は外す。→ 5/4/3/1 = **13**
- 2 つ目「社内テナントで有効」: **満たしていない**。
  - 対象エディションとして明記されているのは「新規のセルフサービス顧客」「新規の Business 顧客」「Enterprise はアカウントチーム経由」だけ。既存組織は "over the coming weeks" か、Gemini Beta program での先行利用。
  - 社内テナントで有効になるまでデモは 1 のまま。15〜16 には届かない。
- trend-scout の補足「管理者は Claude Opus 5.5 / Sonnet 5.5 を opt-in できる」: 原文は "opt in to … on Google Cloud today"。直後の OpenAI モデルの文は "inside the Gemini agent" と書き分けている。**Gemini agent の中で Claude を使えるとは読めない**ので、スライドで言わない。
- minis の「12/19 ごろまで」は、12/9 + 10 日からの推測。社内テナントの確認は 12/19 以降に。

### 2-5.（主張 5）Firebase CLI v16.0.1、runner-images #15552、Next.js
- **Firebase CLI v16.0.1**（"17 Dec 21:31"、TZ の表示なし）: 2 行とも一致した。
  - "Temporarily restored `crashlytics:connect` prompt that was removed in 16.0.0."
  - "Fixed the standalone binary failing to authenticate with Application Default Credentials."（#11763）
  - practitioner の「CI で ADC を使っているなら 16.0.1 以上」は**範囲が広すぎる**。修正の対象は standalone binary だけ。npm で入れた CLI に関係するかは書かれていない。
  - 保留 14 は不変。
- **runner-images #15552**: 一致した。12/17 起票、.NET 9 を削除する。"planned to start on January 4, 2027"（イメージ・環境によって時期がずれる可能性あり）、終了日の記載なし。
  - 対象は Ubuntu / macOS / Windows の各イメージで、Xcode 27 Arm64 も含む。推奨は .NET 10 LTS か `actions/setup-dotnet`。
  - 次点（15）に 1 行足すだけで、点は不変。.NET を使う CI がなければ周知も不要。
- **Next.js**: v16.5.2 / v15.5.31 は "15 Dec 21:23"。8 件のアドバイザリのうち High が 5 件、Moderate が 3 件。
  - High の例: GHSA-4f2j-f7g9-g3gf "Platform credential disclosure via Server Action redirect chains"、GHSA-rq6j-fh97-5944（distDir）、GHSA-88fg-wmqf-r2vf（HEAD の DoS）。
  - trend-scout の「12/15 UTC」の UTC は、ページに TZ の表示がないので確認できない。
  - v16.5.3（12/17）の `@next/mcp` 再公開は一致した。セキュリティ修正は含まない。
  - 勉強会のネタではない。社内で Next.js を使っていれば、すぐ周知する（Next.js の却下の理由は変わらない）。

### 2-6. その他
- 次点 VS Code: 2.1.352 の [VSCode] 修正 9 行は原文と一致した（diff タブを閉じて Save すると自分の変更ごと却下される件、Search から開いたタブ、Manual mode、#116393 ほか）。Fix / Resolve のデモで diff を保存するので、**デモの最低版を 2.1.352 に上げる**のが妥当。16 は不変。
- TOP3 の想定問答に回すもの: auto mode の再帰削除の変更（"block a recursive delete that its safety check flags even if an ask rule covers it"）、`X=1; ls` の回帰修正（2.1.333 から）、`/mcp` の `.mcp.json` の承認待ちサーバーの表示。どれも原文と一致した。
- 周知（Desktop と CLI を併用している人）: "Fixed Claude Desktop sessions overwriting the signed-in account in `~/.claude.json`…" は一致した。

---

## 3. 両メモの修正リスト
| 箇所 | 照合結果 | 修正 |
|---|---|---|
| practitioner のデモ `mcp__github__create_issue(...)` | 現行の GitHub MCP に `create_issue` はない（`issue_write`） | `create_pull_request(repo:...)` などの実在するツールに変える。ツール名と引数名は `/mcp` で確認する |
| practitioner「GitHub MCP は snake_case」 | `pullNumber` / `alertNumber` / `expectedHeadSha` などの camelCase が混在している | 「ツールごとにスキーマを確認」 |
| practitioner「以前から `--disallowedTools` でできた」（deny / ask） | docs は deny だけ | 「deny は CLI で可能だった」 |
| practitioner `--add-dir` の早見表 | `additionalDirectories` の skills の行（`settings.local.json`、2.1.349 以上）が抜けている | 追加する |
| practitioner Sheets の引用文言 | 原文は "You may be asked to connect the tool first." | 原文どおりにする |
| practitioner Firebase v16.0.1「CI で ADC なら 16.0.1 以上」 | 修正の対象は standalone binary だけ | 「standalone binary を使っているなら」 |
| 両メモ「`claude -p`/VS Code は 2.1.352 から小さな指摘を隠す」 | docs は `-p` を 2.1.347、VS Code を 2.1.348 と書いている（食い違い） | 版を断定しない |
| trend-scout「管理者は Claude Opus 5.5 / Sonnet 5.5 を opt-in」（Gemini） | 原文は "on Google Cloud"。Gemini agent の中とは書いていない | 「Gemini agent の中で使える」と書かない |
| trend-scout Next.js「12/15 UTC」 | TZ の表示がない | 「12/15（TZ 表示なし）」 |
| practitioner「TOP3 吸収で新しさを 12/25 以降も 5 に保てる」 | 中核は 2.1.332 のまま | 採らない |

---

## 取得できなかった URL / 一部のみ
- 取得に失敗した URL: なし（今回 critic が試したものは、すべて何らかの形で取得できた）
- 一部だけ確認:
  - https://code.claude.com/docs/en/permissions （全文は大きすぎるので、"Match by input parameter" 節は docs 検索 API https://code.claude.com/docs/.well-known/search?q=Match%20by%20input%20parameter%20MCP%20tool%20disallowedTools%20parentheses で全文を確認した）
  - https://code.claude.com/docs/en/interactive-mode （同様に、Diff dialog 節を検索 API で確認した）
  - https://raw.githubusercontent.com/github/github-mcp-server/main/README.md （2 回に分けて取得した。`merge_pull_request` の項は冒頭が切れている。`enable_pull_request_auto_merge` は README では見つからず、feature-flags.md と #3986 で確認した）
  - https://claude.com/changelog/claude-whiteboards-is-now-generally-available （取得ツールの引用制限で、一部が要約）
  - https://github.com/github/github-mcp-server/pull/3986 （新ツールの引数の全リストは載っていない）
- 試していない（ENOTFOUND が続いているため）: https://workspace.google.com/blog/ja/ai-and-machine-learning/gemini-agent-comes-standard-with-google-workspace 、workspaceupdates.googleblog.com、github.blog、docs.github.com、firebase.google.com、cli.github.com、code.visualstudio.com
- 未照合: https://claude.com/changelog/claude-sheets-beta （GA で増えた機能の切り分け）、`--add-dir` の信頼確認（2.1.326〜）とネットワークパスの記述
- 未確認（実機が必要）: 2.1.352 で settings の MCP 引数ルールが効くか、足したリポジトリで git が確認を求めるか、`/diff` タブの操作、社内テナントの Gemini agent / minis
- 今回もツール呼び出しのたびに PostToolUse hook のエラー（`/root/.claude/hooks/wf-collector.py` がない、`base64: invalid input`）が出た。照合には影響していない
