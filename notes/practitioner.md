# practitioner 調査メモ（2026-12-15 JST 09 時台 実行）

- 対象期間: reports/2026-12-14.md の後から今回まで（2026-12-14 朝〜2026-12-15 09:xx JST）
- 観点: 社内の実務で明日から試せるか。30 分以内に準備できるデモがあるか。参加者の半数以上が触る技術か
- 結論: **新規候補は 1 件（`/eval-builder`、仮 14 点）。TOP3 は入れ替えなし。** 一方で、Claude Code 2.1.347（GitHub の表示で 14 Dec 19:55）が大きいリリースで、TOP1・TOP3・次点 VS Code のすべてに影響がある。特に TOP1 は **「Important」ラベル廃止**と **docs の REVIEW.md の記述更新**で、スライドの文言を見直す必要がある
- 確認した一次情報: Claude Code v2.1.347 のリリースページ（全文）、code.claude.com の docs（code-review-local / code-review-customize / eval-builder / vs-code-guide / permissions）、claude.com/changelog（12/11〜12/14 の項目）、Flutter releases_linux.json、gh / Backlog MCP Server / GitHub MCP Server の Releases、runner-images の Announcement

---

## 新規候補

### 1. `/eval-builder` で「自分のリポジトリの過去バグ」に `/code-review` を当てて採点し、REVIEW.md のルールを試してから入れる

- **概要**: Claude Code 2.1.347 で `/eval-builder`（public beta、有料プラン）が追加された。git の履歴から「後で直したバグを入れた PR」と「問題のない PR」を Claude が探してテストセットにする。`/code-review` をその PR ごとに当て（既定は high で各 3 回）、Recall（既知のバグを何件捕まえたか）と Noise（問題のない PR へのコメント数）を出す。見逃したバグに対して REVIEW.md のルールを足し、再実行で「偶然以上に変わったか」を判定する。テストセットは `.claude/code-review/eval/` に保存され、コミットすればチームで共有できる。
- **参加者が持ち帰れるもの**: 「AI レビューはうちのコードで本当に効くのか」を、自分のリポジトリの過去バグで数字にする手順。ルール（REVIEW.md）を入れる前に効果を確かめるという運用
- **一次情報 URL**:
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.347 （"Added `/eval-builder` (beta on paid Claude plans) to test `/code-review` on your past pull requests and see if a `REVIEW.md` change helps"）
  - https://code.claude.com/docs/en/eval-builder.md （手順・要件・スコアの読み方）
  - https://code.claude.com/docs/en/code-review-local.md （"Measure reviews with `/eval-builder`" 節）
- **公開日**: 2026-12-14（v2.1.347、GitHub 表示 14 Dec 19:55。タイムゾーンは表示なし）
- **要件（docs 原文から）**:
  - Claude のサブスクリプション。API キーは不可（`ANTHROPIC_API_KEY` を外してから起動）
  - Claude Code v2.1.346 以上（docs の記載。changelog では 2.1.347 で追加。食い違いあり、スライドは「2.1.347 で追加」）
  - telemetry を切っていないこと（`DISABLE_TELEMETRY` / `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` 等で無効）
  - 履歴にバグ修正や revert を含む **full clone**（shallow 不可）
  - セッションのモデルが Claude Opus 5 以外（例: Opus 5.5）
  - ネイティブ Windows では Git Bash
  - HIPAA 有効の組織は不可
- **仮スコア**: 新しさ 5 / 実務 3 / 15分 3 / デモ 3 = **14**
  - 新しさ 5: 12/14 の追加で対象期間内。
  - 実務 3: GitHub で PR を出す人全員に関係はあるが、TOP1（`/code-review`）を使っていることが前提。社内でまだ `/code-review` が定着していない段階では「次の一歩」の話になる。
  - 15分 3: `/code-review` の説明（TOP1 の内容）と REVIEW.md の説明が前提になる。単独では前提説明が重い。
  - デモ 3: 初回は Claude が最大 3 件のバグ PR と同数程度の健全 PR を探すので、テストセット作りは小さく済む。ただし eval は「PR 数 × 3 回 × high」のレビューを回すので、時間と使用量がかかる（推測。docs は「実行前に回数と上限コストを表示、超えることもある」と記載）。本番でライブ実行はせず、事前に回した結果を見せる構成になる。安定した比較には「バグ PR 20 件以上 + 同数の健全 PR」が要る（docs）ので、REVIEW.md の効果比較まではデモできない。
- **15 分構成案**:
  1. （3 分）`/code-review` の指摘は「うちのコードで当たっているのか」問題。Recall と Noise の 2 つで測る、という考え方
  2. （8 分）デモ: 事前に回しておいたリポジトリで、テストセット（`.claude/code-review/eval/`）の中身 → スコア（`Recall 3 of 4` のような表示）→ 「見逃したバグはなぜ？」と Claude に聞く。ライブでは `/eval-builder` を起動してテストセット作りの対話の冒頭だけ見せる
  3. （4 分）REVIEW.md のルールを足して再評価する流れ（自動更新を止める・同じモデルとテストセットで 2 回回してばらつきを見る・default branch にマージしないと `/code-review` は従わない）。テストセットのコミットでチーム共有
- **30 分デモ準備**:
  1. 社外秘でない、バグ修正の履歴がある練習用リポジトリを `--depth` なしで clone（社内リポジトリを使うなら、使用量と社外送信の扱いを確認）
  2. telemetry が有効、モデルが Opus 5.5 であることを確認し、`/eval-builder` を実行。テストセットを確認して保存
  3. 提示された上限コストを見て eval を承認し、結果を画面に残しておく（所要時間は未確認。30 分に収まらない可能性あり → 前日に回す）
- **社内前提**: Team プランは有料プランなので対象と推測（Owner 側のトグルの要否は docs に記載なし）。telemetry を組織で切っている場合は使えない。使用量（Team の利用枠）を消費する。
- **懸念点**:
  - **TOP1 と強く重なる。** TOP1 は「REVIEW.md には触れない（ルールは CLAUDE.md の 1 行）」方針なので、そのままでは同じ回に入れにくい。TOP1 を発表した後の続編（「TOP1 で入れた `/code-review` を自分のリポジトリで採点する」）として出すのが自然。単独で先に出すのは勧めない。
  - eval の所要時間・使用量は未確認。リハーサル必須。
  - スコアの「caught」は「レビュー 3 回の過半数で severity が important」と定義されている。2.1.347 で「Important」ラベルは表示から消えた（下の TOP1 の更新参照）ので、画面の表示と docs の用語が食い違って見える可能性がある。
  - Approvals classifier の評価（`/eval-builder classifier <name>`）は社内で Claude Approvals を使っていないと推測し、触れない。

---

## 既出の更新

### TOP1 `/code-review` + `/loop`（影響大。スライドの文言を見直す）

1. **「Important」ラベルが廃止された（2.1.347、changelog 原文）**: "Changed `/code-review`'s findings: ones about security or your `REVIEW.md` are labeled, and "Important" is gone, because any finding with no label is important"。
   - ただし docs（code-review-local.md）の severity 表は **Important / Pre-existing / Nit のまま**（changelog と食い違い）。
   - 2.1.332 固定デモでは従来どおり Important が出ると推測。**スライドの「Important / Pre-existing / Nit」は「2.1.332 時点の表示。2.1.347 から Important は表示されず、ラベルなし＝重要」の 1 行を添える**か、最新版でデモするなら表示に合わせて書き換える。
2. **docs が「ローカル `/code-review` は REVIEW.md に従う」に更新された**: code-review-local.md に "Root `REVIEW.md`: the review follows the root REVIEW.md from your origin remote's default branch, as of your last fetch. Requires Claude Code v2.1.333 or later"、サブディレクトリは v2.1.334 以上。code-review-customize.md にも同じ注記がある。
   - backlog に 12/1 から書いてきた「docs は依然『読まない』」は、**もう当てはまらない**（いつ更新されたかは未確認）。changelog と docs の食い違いは解消した。
   - 2.1.332 固定・REVIEW.md 不使用の方針は、そのままで問題ない。発表の想定問答で「REVIEW.md は？」と聞かれたら「2.1.333 以上なら default branch の REVIEW.md に従う」と答えられる。
3. **nit と pre-existing が既定で隠れる（docs 原文）**: "On Claude Opus 5.5 and Fable models below `max` effort, `/code-review` hides pre-existing bugs and minor issues called nits by default"。表示には `--include-nits --include-pre-existing`（v2.1.339 以上）。
   - 最新版でデモすると、「3 種類のラベルを見せる」場面で Pre-existing / Nit が出ない可能性がある。2.1.332 でも隠れるかは未確認（いつからの挙動かは docs に記載なし）→ リハーサルで確認。
4. **effort の再利用（docs 原文、2.1.347 とは別）**: effort を指定しないと「前回指定した level」を、前のセッションのものでも再利用する。リハーサルで `max` を試した後に本番で別の結果になり得るので、**デモでは `/code-review high` のように明示する**（リハーサルメモ）。
5. 2.1.347 で、引数なしの `/code-review` は Graphite / git-town のスタックでは今のブランチだけを見るようになった。社内で使っていないと推測、メモのみ。
6. **`/eval-builder` の追加**（上の新規候補）。TOP1 の構成 3（チームのルールの書き方）に「効き目は `/eval-builder` で測れる（beta）」を 1 行入れる程度なら重ならない。
7. `/loop`: 2.1.347 に言及なし。`/rewind` が削除したメッセージで始めた agent を動かしたままにする不具合が直ったが、`/loop` との関係は不明（メモのみ）。

### TOP2 Flutter 3.50 移行

- 変化なし。stable は 3.50.3（2026-12-10T23:52Z）のまま、beta は 3.52.0-0.1.pre（12/12）のまま（releases_linux.json）。結論「3.50.2 以上、上げるなら 3.50.3」も変わらない。

### TOP3 許可確認との付き合い方（スライドには足さず、想定問答へ）

2.1.347 の関連項目（リリースページ原文）:
1. **（breaking）`xargs` 経由では Bash の allow ルールが効かなくなった**: "Bash allow rules such as `Bash(rm *)` and `Bash(sed *)` to no longer cover those commands when `xargs` runs them: they now ask, or are refused in `claude -p`"。
   - permissions.md は「`xargs` にフラグがなければ `Bash(grep *)` は `xargs grep pattern` に一致」の記述のまま。書き込み系（rm / sed）だけ外れたのか、全部なのかは読み切れない（推測で書き込み系のみ）。無人実行（`claude -p`）で `xargs rm` 等を使っている人は止まる → 想定問答。
2. **組み込みの `rm` ガード**: macOS / Linux / WSL で、ホームフォルダ・ディスク全体・トップレベルのシステムフォルダの `rm` を、スクリプト内でも拒否する。self-hosted runner と一時的な config フォルダでは対象外。ネイティブ Windows は列挙なし。
   - 想定問答「deny を書かなくても `rm -rf ~` は止まる？」→「2.1.347 以上なら組み込みで止まるが、対象は限られる。deny と sandbox の代わりにはならない」。デモはしない。
   - Bazel 8 以前を使う人は PATH 設定が要る（changelog）。社内で該当者がいれば周知。
3. **auto mode がブロックした操作を、その場で許可できるプロンプト**（ターミナルでは `ctrl+x y` で常に許可、`ctrl+x o` で 1 回だけ）。auto mode は社内で有効な場合のみの話なので想定問答。
4. auto mode が、実行中のサブエージェントへの指示や、プロンプト / プランを断ったときの発言を無視していた不具合が直った。
5. `WebFetch` の allow ルールがサブエージェント経由の取得に効かなかった不具合が直った。
6. macOS: ワイルドカードの `Read` deny と sandbox を併用すると、ネットワーク / クラウドドライブでコマンド起動に数分かかる回帰（2.1.346）が直った → **sandbox + Read deny を macOS で見せるなら 2.1.346 は避ける**（ただし TOP3 は sandbox のデモをしない方針）。
7. （breaking）Agent SDK と Claude Code GitHub Actions で、`$` や括弧を含む読み取り専用の Bash に許可が要るようになった。claude-code-action を使っている人への周知事項。
- `PreSkillShellCommand` への言及は 2.1.347 になし。TOP3 の中核デモへの影響はないと見る。

### 次点 VS Code（ターミナル読み取り + Fix / Resolve）

1. **claude.com/changelog に 12/13 付けで公式の告知が出た**（"Ask about your VS Code terminal"）。
   - 本文: Manual / Accept edits では先に聞く。Auto / Plan / Bypass permissions では聞かずに見ることがある。permission ルールで毎回確認にしたり、ターミナル・タブの片方または両方を切ったりできる。サードパーティのプロバイダーや telemetry OFF などでは使えない。
   - 対象プランの記載なし。リンク先は changelog の `#2-1-345`。
   - 新しさ 5 の根拠を「12/13 の公式告知」で補強できる（中核の 2.1.345 は 12/10）。
   - vs-code-guide の「extension 2.1.339 以上」の記述は残ったまま（食い違いは継続）。スライドは「2.1.345 で追加」のまま。
2. **2.1.347 の VS Code 修正**（リリースページ原文）:
   - 提案 diff を保存した直後や、承認前にファイルが変わると、diff への手修正が消える不具合が直った（Fix デモに関係）。
   - @ で指定したファイルの未保存の変更を Claude が見落とす不具合が直った。
   - Kill Terminal の後などに、ターミナルでのターンがパネルに戻ると消える不具合が直った。
   - 会話が別のアカウント / 組織で続く前に確認が出るようになった（順次展開）。
   - **デモは 2.1.347 以上を推奨**（前回の「2.1.346 以上」から引き上げ）。

### 保留中の Gemini agent / minis

- **一次情報は今回も取得できず。** workspaceupdates.googleblog.com は ENOTFOUND。セッションの案内に従い、他の Google 系ホストは試していない。
- 検索結果（二次情報のみ）の新しい論点: 「管理者が Anthropic の Claude モデルを有効にできる」とする記事がある。社内は Claude Team も使っているので気になる点だが、**二次情報だけで未確認**。対象エディションの食い違いも続いている。
- 判定は変えない（保留 11、一次情報待ち）。

### その他の保留候補への影響（短く）

- **Backlog MCP Server**: v0.25.0（12/14）。`get_statuses` ツール（プロジェクトの状態一覧）、Backlog トークン要求のタイムアウト追加、MCPB パッケージ化を撤回。点は動かない（新しさ 3 は維持できる程度）。
- **Remote Control**: 2.1.347 で `/remote-control <message>` が「ON にしてメッセージを送る」に変わり（名前付けは `/rename`）、`/remote-control off` で OFF にできるようになった。Stop を押したのにメッセージが実行される不具合、auto mode の確認待ちが idle に見える不具合も直った。backlog の「QR は `/remote-control` 再実行で出す」のメモと矛盾しないかは未確認。デモするなら 2.1.347 以上。
- **cloud scheduled task**: 2.1.347 で、Claude の質問で終わった実行が「完了」と表示される不具合が直った。Team / Enterprise の Owner が個人の cloud 環境を禁止できる設定が追加された（組織共有の環境でだけセッションを始められる）。
- **plugin 配布**: marketplace 削除 / `claude plugin prune` で secret を消せないときの警告。自分の `enabledPlugins` にある plugin が未インストールだと読み込まれない不具合が直った（#76759）。
- **Skills over MCP**: 2.1.347 で Bedrock / Vertex / Foundry 向けの話のみ（`disableDirectMcpSkills`）。社内（Team）には関係しないと推測。
- **Claude の新しい Projects**: 12/14 の「Move chats into projects」は Pro / Max / Ultra のみで Team は対象外。12/17 の既定 ON の記述は今回確認していない。
- gh: v2.107.0（12/10）のまま。`gh event listen` に変化なし。
- GitHub MCP Server: v2.3.0（11/24）のまま。
- runner-images: Announcement の最新は #15456（12/3）のまま。

---

## 勉強会とは別に周知したほうがよいもの（2.1.347 の breaking、推測を含む）

1. **TLS の扱いが厳しくなった（breaking）**: CA として印の付いていないルート / 中間証明書、または別の用途に限定された証明書を拒否する。**社内のプロキシや社内 CA を経由して Claude Code を使っている人は、更新後に接続できなくなる可能性がある**（推測。該当する証明書かは情シス確認）。あわせて「IP アドレスを限定した会社の証明書の背後で接続に失敗する」不具合は直った。
2. **`CLAUDE_CONFIG_DIR` を設定していると `~/.claude` の指示が読まれなくなった（breaking）**: 続けて使うなら、その `CLAUDE.md` に `@~/.claude/CLAUDE.md` を足し、`rules` を `~/.claude/rules` にリンクする。
3. **claude-code-action（GitHub Actions）/ Agent SDK**: `$` や括弧を含む読み取り専用の Bash に許可が要るようになった（breaking）。社内のワークフローで使っていれば止まる可能性がある。
4. 無人実行で `xargs rm` / `xargs sed` を使うスクリプトは、`claude -p` で拒否されるようになった（TOP3 の 1）。
5. 参考: 2.1.347 で「サブエージェントが report / summary / findings / analysis で始まる名前の `.md` を書けない」不具合が修正された（#44657、#81475）。本リポジトリの `notes/<エージェント名>.md` の運用には影響しないと推測。

---

## 候補にしなかったもの

- **組み込みの `rm` ガード + `xargs` の allow ルール変更（2.1.347）を単独枠にする案**: TOP3 と重なるので想定問答に吸収。参考 5/3/2/2 = 12
- **claude.com/changelog の 12/14 付け 5 件**（Organization settings の Home、Plugins API GA、Move chats into projects、ホーム画面ウィジェット、Model router）: Enterprise 限定か、Pro / Max / Ultra 限定で Team は対象外。勉強会ネタにならない
- **12/12 の "Also shipped this week"**（Desktop で消した会話の復元、`/workflows` の再開、管理者向け sandbox 例外の禁止、3P 向け管理設定）: 再開は前回見送り済み。ほかは管理者向けか 3P 向けで、社内の参加者が触らない
- **12/11 の Microsoft 365 ファイル取得 / Enterprise の tags**: 社内は Google Workspace で、Team は対象外
- **VS Code の new look の小改善**（`claudeCode.transcriptWidth`、Delete ボタン、プロンプトキャッシュの残り時間表示）: 次点 VS Code の 1 行補足どまり

---

## 取得できなかった URL

| URL | 状態 |
|---|---|
| https://workspaceupdates.googleblog.com/ | ENOTFOUND（前回から継続。セッションのネットワーク許可リストへの追加が必要） |
| https://github.com/anthropics/claude-code/releases | 取得できたが 125,875 文字で途中まで（v2.1.347 のノートが途中で切れた）。タグのページ（/releases/tag/v2.1.347）で残りを確認した |

- workspace.google.com / blog.google / github.blog / docs.github.com / dart.dev は、前回 ENOTFOUND で、セッションの案内（同じ失敗が出たら他のサイトは試さない）に従い今回は試していない。
- 未確認の事項: `/eval-builder` の所要時間と使用量、Team で Owner 側の設定が要るか、2.1.332 で nit / pre-existing が既定で隠れるか、docs の REVIEW.md 記述がいつ更新されたか、2.1.347 の `xargs` 変更が読み取り系（grep 等）にも及ぶか、リリースの時刻のタイムゾーン。
- 運用メモ: 今回も PostToolUse フックのエラー（`/root/.claude/hooks/wf-collector.py` がない、`base64: invalid input`）が毎回出た。調査には影響していない。
