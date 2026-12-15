# trend-scout 調査メモ 2026-12-15（JST）

- 対象期間: 前回レポート（reports/2026-12-14.md、12/14 朝 JST）以降、おおむね 2026-12-13〜2026-12-15 UTC
- 結論: **新規候補 1 件**（`/eval-builder`）。そのほかの動きは既出候補の更新か周知事項。
- 期間中に一次情報で動きがあったもの:
  - Claude Code **2.1.347**（docs changelog では 2026-12-14、GitHub Releases では "14 Dec 19:55"）。2.1.346 の次。12/15 時点でこれより新しい版はない
  - claude.com/changelog: 12/13 に 1 件、12/14 に 5 件（12/15 付けはない）
  - Backlog MCP Server **v0.25.0**（12/14）
- 変化なし: Flutter stable 3.50.3 / beta 3.52.0-0.1.pre（releases_linux.json）、gh v2.107.0、GitHub MCP Server v2.3.0、runner-images の Announcement 最新は #15456
- 重複確認: backlog.md の候補・却下欄、CLAUDE.md の過去テーマと照合済み。

---

## 新規候補

### 1. `/eval-builder`（public beta）で `/code-review` を自分のリポジトリの過去のバグで採点し、REVIEW.md のルールを効くかどうか確かめてから入れる
- **概要**: Claude Code 2.1.347 で `/eval-builder` が追加された（changelog: "beta on paid Claude plans"）。Git 履歴から「後でバグ修正された PR」と「健全な PR」を集めて test set を作り（`.claude/code-review/eval/` に保存し、コミットすればチームで共有できる）、当時の状態で `/code-review` を走らせて、Recall（既知のバグを何件捕まえたか）と Noise（健全な PR へのコメント数）を出す。見逃したバグについては REVIEW.md にルールを足して再実行し、"more than chance" の差があるかを Claude が判定する。Approvals classifier の評価にも使える。
- **公開日**: 2026-12-14（2.1.347 の changelog）。docs には「v2.1.346 以上」と書かれている（changelog の追加版と食い違う。2.1.347 以上で揃えるのが無難）。
- **一次情報 URL（取得済み）**:
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.347 （"Added `/eval-builder` (beta on paid Claude plans) to test `/code-review` on your past pull requests and see if a `REVIEW.md` change helps"）
  - https://code.claude.com/docs/en/eval-builder.md
  - https://code.claude.com/docs/en/code-review-local.md （"Measure reviews with `/eval-builder`" 節）
- **前提・制約（docs 原文から）**:
  - Claude subscription が必要で、API キーは不可（`ANTHROPIC_API_KEY` は外す）。telemetry ON が必要（`DISABLE_TELEMETRY` 等で無効になる）。full clone が必要（shallow は不可）。履歴にバグ修正か revert があること。
  - 採点するセッションのモデルは Claude Opus 5 以外（例: Opus 5.5）。ネイティブ Windows は Git Bash が必要。HIPAA 有効の組織では使えない。
  - 既定では PR ごとに `/code-review` を **3 回、`high` effort** で走らせる。test set 作りも eval も使用量にカウントされる。実行前に cost limit が表示されるが、"your total can be higher than that limit"。
  - 安定した比較には、バグ PR 20 件以上と同数の健全な PR が目安。20 件を超えると約 1/3 を最終確認用に伏せる。比較中は auto-update を止め、モデルと test set を固定する。
  - 初回は Claude が「バグを入れた PR を最大 3 件 + 似た健全な PR」を探してくる。
- **仮点**: 新しさ 5 / 実務への効き 3 / 15 分で話せるか 3 / デモ映え 3 = **14**
  - 実務 3: PR を出す全員が関係しうるが、効くのは REVIEW.md を運用するチームだけ。Team プランの "paid Claude plans" に含まれるかは明記がない（含まれると推測）。
  - 15 分 3: Recall / Noise、偶然の差、hold-out と、説明する概念が多い。
  - デモ 3: 初回の 3 件程度なら 30 分で準備できそうだが（推測）、1 回の eval で 3 回 × PR 数のレビューが走り、時間と使用量がかかる。本番では事前に回した結果を見せる形が現実的（推測）。
- **TOP1 との関係（重要）**: TOP1 は「REVIEW.md に触れない」「2.1.332 固定」で組んでいる。本件は REVIEW.md が主役で、2.1.346 以上が必要。TOP1 に足すと構成が崩れるので、別枠（TOP1 の続編）にするのが自然（推測）。TOP1 と同じ回なら後ろに置く。
- **なぜ今か**: 「AI レビューは本当に効いているのか」を自社のバグで数値にできる初めての公式手段で、REVIEW.md の docs の記載も今回揃った（下記）。

---

## 既出の更新

### TOP1 `/code-review` + `/loop`（2.1.347 と docs の変化。スライドに影響あり）
- **重要度ラベルが変わった**: changelog 原文 "Changed `/code-review`'s findings: ones about security or your `REVIEW.md` are labeled, and "Important" is gone, because any finding with no label is important"。TOP1 の構成 1 は「Important / Pre-existing / Nit」が前提。**2.1.347 以上では "Important" ラベルは表示されない**。ただし code-review-local.md の severity 表には今も Important / Pre-existing / Nit が載っていて、changelog と docs が食い違っている。2.1.332 固定でデモするなら画面はこれまでどおりだが、スライドで「最新版では Important の表示はない（ラベルなし＝重要）」と 1 行断るのが無難。
- **docs の REVIEW.md の記載が更新された**: code-review-local.md は "the review follows the root REVIEW.md from your origin remote's default branch ... Requires Claude Code v2.1.333 or later" と、サブディレクトリの REVIEW.md（v2.1.334 以上）を記載。backlog に「docs は依然『読まない』」とあった食い違いは解消した。2.1.332 固定・REVIEW.md 不使用の方針はそのままで問題ない。
- **ターゲットなしの対象**: "Changed `/code-review` with no target to review only the current branch of a Graphite or git-town stack"。Graphite / git-town を使っていなければ影響なし（推測）。
- **nit / pre-existing は既定で隠れる（docs、2.1.347 とは別件。backlog に記載なし）**: "On Claude Opus 5.5 and Fable models below `max` effort, `/code-review` hides pre-existing bugs and minor issues called nits by default." 表示するには `--include-nits --include-pre-existing`（v2.1.339 以上）。**2.1.332 固定のデモで Pre-existing / Nit を見せるつもりなら、リハーサルで実際に出るか確認が必要**（2.1.332 での挙動は未確認）。
- `/rewind` で、消したメッセージが起動した agent が残る不具合などの修正（2.1.347）。やり直しは git で統一しているので影響は小さい。
- `/eval-builder` は上の新規候補を参照。

### TOP3 許可確認との付き合い方（2.1.347。想定問答向け、ただし 1 件は breaking）
- **Changed (breaking)**: "Bash allow rules such as `Bash(rm *)` and `Bash(sed *)` to no longer cover those commands when `xargs` runs them: they now ask, or are refused in `claude -p`"。allow ルールのデモや例に `xargs` 経由を使わない。
- **Changed (breaking)**: Agent SDK アプリと Claude Code GitHub Actions で、`$` や括弧などのシェル構文を含む read-only の Bash コマンドに、アプリの許可か `Bash` allow ルールが必要になった。
- **Added**: macOS / Linux / WSL で、ホームフォルダ・ディスク全体・トップレベルのシステムフォルダへの `rm` を（スクリプト内でも）拒否するチェック。self-hosted runner と一時 config フォルダでは対象外。permission rules とは別の安全装置なので、混同させない（想定問答）。
- **Added**: auto mode がブロックした操作を、Claude が止まったときに許可するプロンプト（ターミナルでは `ctrl+x y` で常に許可、`ctrl+x o` で 1 回だけ許可）。
- **Fixed**: `WebFetch` の allow ルールがサブエージェント経由の取得をカバーしない不具合。auto mode がユーザーの返答を無視して判断する不具合。
- スライドへの追記は前回の方針どおり止め、`xargs` の 1 件だけはリハーサル時に注意する。

### 次点 VS Code（ターミナル読み取り + Fix / Resolve）
- **claude.com/changelog に 12/13 付けで公式エントリが出た**: "Ask about your VS Code terminal"（https://claude.com/changelog/vs-code-reads-terminal-and-tabs ）。統合ターミナルで最近実行したコマンドとその出力、開いているタブを Claude が読める。Auto（既定）/ Plan / Bypass では確認なしで読むことがあり、Manual / Accept edits では先に確認する。permission rules で毎回の確認を求めたり、読み取りを止めたりできる。"Not available in some setups, including third-party providers or with telemetry turned off."。対象プランと最低バージョンは書かれていない。→ 公式の告知日は 12/13 なので、新しさの根拠として使える。backlog の記載（2.1.345 / 既定 Auto / telemetry OFF 不可）と矛盾はない。
- 2.1.347 の VS Code 修正: 提案 diff の編集が即保存や accept 前のファイル変更で消える不具合、@-mention したファイルの未保存の変更を Claude が読まない不具合、rewind で未保存の入力が消える不具合など。`claudeCode.transcriptWidth` の追加。→ デモは 2.1.347 以上が無難（推測）。

### Backlog MCP Server（保留）
- **v0.25.0（12/14）**: `get_statuses` ツール（プロジェクトのステータス一覧を取得）の追加、Backlog のトークン要求が止まったときにハングせずタイムアウトで失敗するように、リリースの MCPB パッケージングを revert（manifest とアイコンを削除）。根拠: https://github.com/nulab/backlog-mcp-server/releases 。デモで「状態名でフィルタ」がやりやすくなる程度で、点は変わらないと推測。MCPB で配る想定があった場合は、v0.25.0 から配布物がなくなる点に注意（推測）。

### Remote Control（保留）
- 2.1.347: `/remote-control <message>` で Remote Control を ON にしてメッセージを送るようになった（セッション名は `/rename` で付ける）。`/remote-control off` で OFF。Stop を押したのにメッセージが実行される不具合、auto mode のプロンプト待ちが idle に見える不具合などを修正。backlog の「QR は `/remote-control` 再実行で出す」は引数なしの場合の話で、引数付きの挙動は変わった。デモ手順の確認が必要。

### plugin 配布（保留）
- 2.1.347: "Fixed plugins in your own `enabledPlugins` settings not loading when they weren't on your computer yet (#76759)"。"your own" が user 設定だけを指すのか、project 設定も含むのかは不明（断定しない）。marketplace 削除や `claude plugin prune` で secret を消せないときに警告するようになった。

### cloud scheduled task（保留）
- 2.1.347: 実行が Claude からの質問で終わったのに completed と表示される不具合を修正。Team / Enterprise の Owner が personal cloud environment を禁止する設定（共有環境でだけ起動できる）が追加された → Owner 確認事項に足せる。

### Skills over MCP（保留）
- 2.1.347: Bedrock / Vertex / Foundry 向けの話（`disableDirectMcpSkills`）で、Team の claude.ai 認証には関係しないと推測。MCP tasks（長時間のツール呼び出し）の対応先が広がり、`CLAUDE_CODE_DISABLE_MCP_TASKS=1` で OFF にできる。

### 新しい Projects / Duet（12/17 既定 ON）
- **変化なし**。Projects（support 18672918）は "the new version starts turning on by default December 17, 2026"、表示は "Updated over a week ago"。Duet（support 17631495）は "If an owner doesn't make a selection, Claude Duet turns on for your organization on December 17."、表示は "Updated this week"。
- 関連: 12/14 の "Move chats into projects"（自分のチャットを private project に移す、取り消し不可）は **Pro / Max / Ultra の beta のみで、Team は列挙されていない**。Team 向けに話さない。
- 関連: 12/14 の "Home is now available in Organization settings"（Team / Enterprise の admin 向けに「次にやること」をまとめた Home ページ、12/14 から順次）。12/17 の既定 ON への言及はない。Owner が確認するときの入口になるかは不明（推測）。

### claude.ai/design の閉鎖（12/14）
- **実際に閉じたかは確認できなかった**。https://claude.ai/design は WebFetch で HTTP 403（ボット遮断の可能性があり、閉鎖の証拠にはならない）。changelog のエントリ（https://claude.com/changelog/claude-design-has-moved-into-claude ）は 12/14 閉鎖の記載のままで、延期にも閉鎖済みにも触れていない。

### 周知向け（勉強会ネタではない。2.1.347）
- **Changed (breaking)** `CLAUDE_CONFIG_DIR` を設定していると、`~/.claude` の指示（CLAUDE.md / rules）が読まれなくなった。続けて使うには、そのフォルダの `CLAUDE.md` に `@~/.claude/CLAUDE.md` を書き、`rules` をリンクする。
- **Changed (breaking)** TLS: CA としてマークされていない、または別用途に限定された root / 中間証明書を拒否するようになった。**社内プロキシの自前 CA を使っている環境は、2.1.347 で接続できなくなる可能性がある**（推測）。証明書の再発行が必要。
- `rm` の安全チェック（上記）。Bazel 8 以前で `PATH` の調整が必要になる場合がある。
- サブエージェントが report / summary / findings / analysis で始まる名前の `.md` を書けない不具合が修正された（#44657 / #81475）。
- `/compact` の後、Claude が質問せずに前のタスクを続けてしまう不具合が修正された。
- 403 のときに `/login` を促す誤表示が修正された（プロキシ環境向け）。

---

## 見送り（候補にしていない）

| 項目 | 理由 | 参考スコア |
|---|---|---|
| Home Screen widget を Claude に作らせる（12/14、beta） | Pro / Max / Ultra のみで Team の列挙なし。iOS 26.4+ / Android 12+ | 5/1/4/3=13 だが Team で使えないので対象外 |
| Move chats into projects（12/14、beta） | Pro / Max / Ultra のみ。Projects 保留枠の関連事項として記録 | - |
| Model router "Auto"（12/14、beta） | Enterprise admin 向け | - |
| Plugins API GA（12/14） | Enterprise admin 向け | - |
| Home in Organization settings（12/14） | admin 向けの画面追加で、勉強会ネタにならない | - |
| Claude Code `/desktop`（API キー / Console 利用者向け）、company sign-in（`inferenceIdpOidc`） | 社内は Team プランの claude.ai 認証で対象外 | - |
| `rm` 安全チェック単独 | 周知 1 行で済む。デモは危険 | - |

---

## 取得できなかった URL
- https://claude.ai/design （HTTP 403）
- https://workspaceupdates.googleblog.com/ （ENOTFOUND。前回から継続。セッションのネットワーク許可に入れる必要がある）
- Google 系（workspace.google.com、blog.google、docs.cloud.google.com）と github.blog、dart.dev は、ENOTFOUND が続いていて、上記のエラーメッセージも「同じ失敗が出たらほかのサイトも試さない」と指示しているため、今回は試していない。**Gemini agent / minis（保留）の一次情報は、今回も確認できていない。**

## 一部だけ確認したもの・未確認
- GitHub Releases の一覧ページは v2.1.347 の途中で切れていたので、tag ページ（/releases/tag/v2.1.347）で全文を確認した。docs の changelog は先頭の見出しと日付だけを確認した。
- code.claude.com/docs/en/changelog の 2.1.347 の本文と GitHub Releases の文面が同じかは照合していない。
- `/eval-builder` の docs の日本語版・韓国語版は、検索結果の要約しか見ていない（英語版は全文を取得）。
- `/eval-builder` が Team プランで使えるか（"paid Claude plans" / "Claude subscription" とだけ書かれている）。
- 2.1.332 で nit / pre-existing が既定で隠れるか。
- releases_linux.json は先頭 100,000 文字だけ読んだ（最新 5 件はこの範囲にある）。
- 今回も、すべてのツール呼び出しで PostToolUse hook のエラーが出た（`/root/.claude/hooks/wf-collector.py` が見つからない、`base64: invalid input`）。調査には影響していない。
