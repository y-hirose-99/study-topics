# critic レビュー 2026-12-01（JST）

- 対象: notes/trend-scout.md（N1 + 既出の更新）、notes/practitioner.md（P1 + 既出の更新）
- 前提として読んだもの: CLAUDE.md / backlog.md / reports/2026-11-30.md / reports/2026-11-25.md（Backlog MCP の元の点の内訳を確認するため）
- 方針: 根拠 URL は自分で取得し直して確かめた。推測は「推測」と書く。

## 判定の要約

| 対象 | 判定 | 点（新/実/15/デ = 計） | 一言 |
|---|---|---|---|
| N1 = P1 新 Projects（beta） | **保留** | 5 / 3 / 3 / 2 = **13**（両担当の自己採点は 14） | 中身は一次情報で裏付けられた。ただし Owner が有効化しないとデモが成り立たない。勉強会ネタより先に、Owner への周知（12/9 より前に判断が要る）が本題 |
| TOP1 `/code-review`（2.1.333 の REVIEW.md） | 18 で**据え置き**。ただしデモと構成の条件を直す | 5 / 4 / 4 / 5 = 18 | practitioner の「実務 5 で 19」は不採用。15 分の 1 パート目（ローカル版とマネージド版の違い）は書き直しが必要 |
| 2.1.333 `--allowedTools` / `--tools` | 周知事項（候補ではない）。TOP3 に 1 行足すのは可 | TOP3 は 16 で据え置き | 影響する書き方は changelog からは特定できない。CLI リファレンスの例が、まさに影響しそうな書き方のまま |
| managed `extraKnownMarketplaces` 自動更新 | 主張は**妥当**（2.1.333 に入っていない） | ― | 周知は継続 |
| Chat and Cowork unified が Team で 12/1 から既定 ON | **裏付けが弱い**。断定しない | ― | 一次情報だが記事 1 本にしか書かれていない。リリースノート・ブログ・関連記事には記載がない |
| Backlog MCP v0.24.0 | **保留（14 で据え置き）** | 元の 1 / 5 / 4 / 4 = 14 を維持 | practitioner の「409 とフォールバックが PR に書かれている」は言い過ぎ。点の内訳を黙って組み替えている |

---

## 1. 新規候補 N1 / P1: Claude の新 Projects（beta、11/30） — 保留、13 点

両担当とも同じ候補なので、1 件として判定した。

### 既出チェック: 問題なし
- 過去テーマ（Flutter 実践 / Copilot 比較 / Markdown→PPTX）とは重ならない。
- backlog の Computer use（保留）・Send files（却下）・Skills over MCP（保留）とも中身は別。ただし、どれも「Owner が有効化しないと使えない」という同じ壁がある。束ねて 1 枠にはしない。Owner への確認だけをまとめる、という両担当の判断は妥当。

### 根拠チェック: 一次情報で裏付けられた。ただし直すべき記述が 5 つある
取得して確認したもの:
- support.claude.com リリースノート（11/30）: "The new version of projects is now in beta on Team and Enterprise plans." / "For eligible Team organizations, it starts turning on by default December 9 unless an owner selects "Keep disabled.""
- support 記事 18672918: "On Team plans, Projects starts turning on by default December 9, 2026." / "Every Team seat works with Projects." / Remote Control は "off by default on Team and Enterprise plans"
- code.claude.com/docs/en/claude-projects.md（全文を確認）
- claude.com/blog/projects-redesigned（9/17。Pro / Max 向けの最初の告知）

直すべき点:
1. **「12/9 に既定で ON になる」は言い過ぎ。** 原文は "**starts turning on** by default December 9"（12/9 から順次）。対象も "**eligible** Team organizations"。スライドと周知文は「12/9 から順次、対象の Team 組織で既定 ON」にする。
2. **「Team / Enterprise 向け」だけでは不正確。** docs は "public beta on Pro, Max, Ultra, Team, and Enterprise plans"。Pro / Max は 9/17 から段階的に提供されている（blog）。11/30 は Team / Enterprise への拡大なので、新しさ 5 は変わらない。ただし「新製品」と紹介しない。
3. **有効化に必要な設定は 3 つあり、順番も決まっている。** docs の "Turn Projects on" には「Cloud sessions → Chat and Cowork unified → Project coordinator の順に Owner が ON にする」とある。12/9 の既定 ON は Project coordinator の話。**社内で Cloud sessions が OFF なら、12/9 を過ぎても使えない可能性がある（推測）。** practitioner は「推測」と書いており、この点は適切。
4. **OFF に戻したときの挙動。** trend-scout は「read-only」と書いている。docs の記述は次のとおり。
   - メンバーはプロジェクトを開く・読む・pause・archive・delete はできる。メッセージの送信とスレッドの開始ができない。
   - **"threads that are already running aren't interrupted"**（実行中のスレッドは止まらない）
   - Owner 向けの説明では、この最後の点を落とさない。
5. **practitioner の「コネクタを使えるかは記事に書かれていない（未確認）」は解消できる。** docs に "Cloud threads get their MCP tools from the connectors on your claude.ai account" とあり、Google Drive フォルダも Context に追加できる。

追加の注意（docs から）:
- cloud スレッドは、リポジトリの `.claude/settings.json` の **permission rules と hooks を適用しない**。また "Threads run in auto mode when it's available" とある。TOP3「許可確認との付き合い方」で「deny を repo に書けば守られる」と話すなら、Projects の cloud スレッドでは効かないことを必ず添える。同じ回に両方をやるなら、ここが一番誤解を招く。
- Projects は claude.ai/code、デスクトップアプリ、モバイルアプリで使う。**ターミナルの CLI、VS Code 拡張、JetBrains では使えない**（Limitations）。CLI 中心の参加者には「いつもの環境では出てこない」ことを最初に言う。
- 最初のプロジェクトを作ると、Claude が自分で 1 ターン動いて利用枠を使う。利用上限に当たったスレッドは、既定で上限リセット後に自動で再開する（"Continue threads automatically when usage limits reset"、既定 ON）。デモ用のプロジェクトでは OFF にしておく。
- practitioner の「Mobile からは移行を始められない」「課金はどこで作ったかで決まる」は、今回は自分では確認していない（18672918 の記事内の記述と思われるが、取得結果には出てこなかった）。

### 時間チェック: 15 分 3 は妥当。これ以上は上がらない
- 前提が多い（設定 3 つ、GitHub App と push 権限、cloud environment、classic との違い、利用枠）。practitioner の構成案（3 分 / 8 分 / 4 分）は、条件の説明を 1 枚に押し込んでも 3 分では収まらない恐れがある。
- 絞るなら、「classic と何が違うか」と「何をスレッドに任せ、何を任せないか（ローカルが要る作業、permission rules が効かない点）」の 2 点にする。それができれば 4。

### 対象チェック: 実務 3 は妥当
- Team の全席が対象なので、潜在的な対象は広い。
- ただしコードの作業は github.com に限られ、cloud environment で Flutter SDK が使えるかは未確認（setup script で入れられる可能性はある。推測）。モバイル班にとっての即効性は弱い。
- コード以外の使い方（仕様メモの要約、Backlog 課題文の下書き）はリポジトリなしでも動く、と docs にある（"A project doesn't need a repository at all"）。practitioner のデモ案は、この点で全員に関係する方向に寄せていて良い。

### デモ: 3 → 2 に下げる
- 今日（12/1）の時点で、社内の Owner が有効化するかどうかは決まっていない。Computer use（保留、13）と同じで、有効化が確認できるまではスクリーンショットか録画にしかならない。
- 有効化しても、cloud スレッドは起動や環境の準備に時間がかかる。本番は事前に走らせた結果を見せる形になる（trend-scout の推測に同意）。

### 結論: 保留、13 点（5 / 3 / 3 / 2）
- **再評価の条件**: 次の 3 つがそろえば 16 相当（推測）。
  - Owner が有効化する（12/9 の既定 ON を受け入れる場合も含む）。
  - Cloud sessions が ON だと確認できる。
  - 非コードのデモ（3 タスクの並列）を 1 回リハーサルする。
- **勉強会とは別に、今回のレポートで周知する**（こちらが本題）:
  - Owner は、12/9 より前に「Keep disabled」を選ぶかどうかを決める。
  - 有効にする場合の注意: 利用枠の消費が速い。cloud スレッドには repo の permission rules と hooks が効かない。HIPAA / ZDR などの組織は対象外。

---

## 2. TOP1 `/code-review`: 2.1.333 の REVIEW.md 対応 — 18 で据え置き。デモと構成の条件を直す

### 事実確認（3 つとも取得して確認した）
- changelog 2.1.333（November 30, 2026、Added）: "Added REVIEW.md support to `/code-review`: local reviews now follow the root REVIEW.md on your repository's default branch"
- code-review-local.md（"What the review reads and edits"）: "the review follows your `CLAUDE.md`, including in a non-interactive `-p` run. **It doesn't read `REVIEW.md`.**"
- code-review-customize.md（NOTE）: "The `/code-review` command ... reads your `CLAUDE.md` files **and not `REVIEW.md`**."
- **食い違いは事実。** 両担当の指摘は正しい。どちらが正しいかは、2.1.333 で実際に動かすまでわからない。changelog の方が新しいので、docs が追いついていない可能性が高い（推測）。

### 点: 18 のまま。practitioner の「実務 4 → 5 で 19」は採らない
- 「実務への効き」の基準は、参加者の何割が業務で触るか。REVIEW.md に対応しても、`/code-review` を使う人の数は変わらない。
- REVIEW.md を足すと、説明することが増える（ローカルとマネージドの差、default branch から読むこと、マネージド版の protected branch / subdirectory / `@` include の規則がローカルにも当てはまるのか不明）。むしろ「15 分」を 4 → 3 に下げる要因になる。足すとしても 1 枚まで。
- リハーサルで効くことが確認できても、点は上げない。持ち帰れるものは増えるので、構成の質は上がる。

### 直すべきデモと構成の条件（重要）
1. **構成の 1 パート目（4 分）「ローカル版とマネージド版の違い」を書き直す。** これまでは「ローカルは CLAUDE.md だけ、マネージドは REVIEW.md も読む」という docs の記述を前提にしていたはず。2.1.333 の changelog とは逆になる。12/1 時点では「ローカルは REVIEW.md を読まない」と断定してはいけない。言うなら「2.1.333 の changelog では読むと書かれ、docs はまだ読まないと書いている」まで。
2. **デモの版を固定する。** backlog の「デモは 2.1.332 推奨」は、そのままでは危ない。自動更新で 2.1.333 以上になったときに、**デモ用リポジトリの default branch のルートに REVIEW.md があると（マネージド版のために置いてある場合も含む）、ローカルの結果が変わり得る**（changelog の文言からの推測）。次のどちらかにする。
   - (a) 版を固定する（`claude install 2.1.332` など）。REVIEW.md は使わない。
   - (b) 2.1.333 以上でリハーサルし直す。REVIEW.md の有無で結果が変わるかを確認する。
3. REVIEW.md のデモを足す場合は、**default branch に merge してから**実行する（changelog: "on your repository's default branch"）。作業ブランチで REVIEW.md を変えても効かない、と読める（推測）。リハーサル前にスライドへ書かない。
4. 根拠 URL の code-review-local.md には、12/1 時点で古い記述（"It doesn't read REVIEW.md"）が載っている。根拠として示すなら、その旨を注記する。

---

## 3. 2.1.333 の `--allowedTools` / `--tools` 変更 — 周知事項。影響する書き方は特定できない

### 事実確認
- changelog 2.1.333（Changed）: "Changed `--allowedTools` and `--tools` to stop the launch on some lists given as several values; put the list in one value, such as `--allowedTools "Read,Edit,Write"`"
- 前段の変更（2.1.326、changelog）: "Added a startup warning when an `--allowedTools`, `--disallowedTools` or `--tools` value has an entry that doesn't look like a complete rule"
- **cli-reference.md の `--allowedTools` の例は、今も複数の値に分けた書き方**: `"Bash(git log *)" "Bash(git diff *)" "Read"`。`--disallowedTools` の例も同じ形。
- headless.md の例は、すべて 1 つの値にカンマ区切りで書く形（`--allowedTools "Read,Edit,Bash"`、`"Bash(git diff *),Bash(git log *),..."`）。
- errors.md の先頭 10 万字には、該当するエラーの記載がなかった（全体は約 65 万字で、残りは未確認）。

### 判断
- **どの書き方で起動が止まるのかは、一次情報からは特定できない**（"some lists"）。practitioner の「未確認」という書き方は正しい。ただし、例に挙げた `claude -p --allowedTools Read Edit` が止まるかどうかも推測にすぎない。断定しない。
- 推測を 2 つ挙げておく（どちらも未確認）。
  - 2.1.326 で警告の対象になった「完全なルールに見えない要素」を含む、複数の値のリストが、警告から起動停止に格上げされた。例えば、引用符なしで `Bash(git log *)` を渡すと、シェルで分割されて `Bash(git` / `log` / `*)` になる。
  - 可変長の引数がプロンプトを飲み込むケースへの対策。
- **安全な書き方**: changelog と headless docs の両方に沿う「1 つの値にカンマ区切り」。CLI リファレンスの例をそのまま写しているスクリプトは、影響を受ける側に入る可能性がある。
- changelog が名前を挙げているのは `--allowedTools` と `--tools` だけで、`--disallowedTools` は含まれていない。ただし、同じ形に揃えておくのが無難（推測）。
- **このリポジトリの無人実行（cloud scheduled task）が `--allowedTools` を複数の値で渡していないかは、リードが確認すべき。** critic は起動コマンドを見られないので未確認。
- TOP3 に 1 行足すのは可。点（16）は変えない。単独の候補にはしない。

---

## 4. managed `extraKnownMarketplaces` の自動更新が 2.1.333 に入っていない — 主張は妥当

- changelog: 2.1.333 の項目は先頭 10 万字にすべて収まっていた（10 万字以降は 2.1.329 の途中から始まり、最初の見出しは 2.1.328）。2.1.333 で marketplace に関係する項目は、Windows での再試行と、2 つのセッションが同時にダウンロードしたときの失敗の修正だけ。`extraKnownMarketplaces` と `autoUpdate` の項目はない。**practitioner の「全文は読んでいないので、黙って入った可能性は否定できない」という懸念は、changelog については解消した。**
- 2.1.331 の原文: "Changed in a future release, on or after November 30, 2026: plugin marketplaces in managed `extraKnownMarketplaces` will auto-update by default. To opt one out, set `"autoUpdate": false` on its entry"
- plugins/loading.md の既定値は「Anthropic 公式は ON、`knowledge-work-plugins` と `first-party-plugins` は OFF、claude.ai から追加したものは ON、その他は OFF」のまま。
  - 注意: 今回の REVIEW.md の件のように、docs は changelog より遅れることがある。docs が変わっていないことは、補強材料としては弱い。根拠の中心は changelog。
  - 補足: trend-scout は「Anthropic 公式は ON、その他は OFF」とまとめているが、claude.ai から追加したマーケットプレイスは既定 ON。管理者への説明では省略しない。
- 結論: 「2.1.333 にも入っていない。次のリリースより前に `"autoUpdate": false` を書く」という周知でよい。「2.1.334 で入る」とは書かない（"on or after" なので、どの版かわからない）。

---

## 5. 「Chat and Cowork unified が Team で 12/1 から既定 ON」 — 裏付けが弱い。断定しない

- 記載があるのは support 記事 18672918 の 1 か所だけ: "On Team plans, Chat and Cowork unified turns on by default on December 1, 2026 unless an admin chose "Keep disabled.""（「Updated today」の表示だけで、日付はない）
- 裏付けを探したが、見つからなかった。
  - support リリースノート: 「Chat and Cowork unified」という見出しはない。関係しそうな項目は 9/16「Claude Cowork comes to every conversation」（Pro / Max のみ、既定 ON の日付なし）と 7/7 だけ。12/1 の項目はない。
  - support 記事 16761823（Cowork and Chat are one Claude）: "On Team and Enterprise plans, it's available where Chat and Cowork unified is turned on." 日付も Keep disabled も書かれていない。
  - claude.com/blog/projects-redesigned: 記載なし。
  - claude-projects.md: Owner が ON にする設定として出てくるだけで、既定 ON の日付はない。
- 判断: 一次情報（Anthropic のヘルプ記事）ではあるが、記事 1 本だけで、ほかの公式情報と突き合わせられない。「Keep disabled を選んでいなければ」という条件も付いている。**「ヘルプ記事に、Team は 12/1 から既定 ON と書かれている。社内の状態は管理画面で確認する」と書く。** 「12/1 から ON になった」と断定しない。今日が 12/1 なので、Owner に Organization settings > Capabilities を見てもらうのが一番早い。

---

## 6. Backlog MCP Server v0.24.0（ドキュメント更新ツール） — 保留、14 で据え置き

### 事実確認
- Releases: v0.24.0 は「30 Nov」（年の表示はない）で Latest。内容は PR #303「Add document update tools」と依存の更新 2 件。
- PR #303: 11/30 にマージ済み（commit ba02bdf）。`update_document`（タイトル・絵文字）と `update_document_content`（"replacing the full Pandoc Markdown body"）。どちらも `document` toolset の書き込みツール。backlog-js 1.2.0 のエンドポイントを使う。
- README: "The update tools require the document update API to be enabled for the Backlog space." CLI オプション節の toolset 一覧には `document` がない（メイン表にはある）。`ENABLE_TOOLSETS` の既定は `all`。"read-only" という語はない。

### practitioner の記述の問題
1. **「PR の説明に、HTTP 409 の競合への対処と Markdown のフォールバックが書かれている」は言い過ぎ。** PR 本文には「それらを文書化した」としか読めず、中身はない。README にもない。「PR に、409 とフォールバックの記述を追加したとある。中身は未確認」に直す。
2. PR は "feature flag" の文書化にも触れているが、名前と内容は不明。README の「space で document update API が有効であること」と関係する可能性がある（推測）。スペース側で有効にする方法は、nulab.com を取得できないため未確認のまま。
3. **点の内訳を黙って組み替えている。** 元の点は 11/25 の「1 / 5 / 4 / 4 = 14」。practitioner の「5 / 3 / 3 / 3 = 14」は、新しさを +4 にする一方で、実務を 5 → 3、15 分を 4 → 3、デモを 4 → 3 に、理由を書かずに下げている。合計が同じなのは偶然。

### 判定: 保留、14 で据え置き（元の内訳 1 / 5 / 4 / 4 を維持）
- 候補のタイトルは「最小構成と toolset の絞り方」で、ドキュメント更新はその中の 1 機能。v0.24.0 だけを理由に新しさを 5 にするなら、候補を「Claude に Backlog ドキュメントを更新させる」に組み直す必要がある。組み直した場合の見込みは 5 / 4 / 3 / 2 = 14（推測）。
  - 実務 4: 社内で Backlog のドキュメント機能を使っているかが不明。
  - 15 分 3: API の有効化、本文の全置換、競合の説明が要る。
  - デモ 2: スペースで update API が有効か未確認。
- **再評価の条件**: 次の 3 つがそろえば、組み直した候補で 16 相当（推測）。
  - スペースで update API が有効だと確認できる。
  - 検証用のプロジェクトで「取得 → 差分を提示 → 置換」のリハーサルが通る。
  - API キーと外部 MCP の利用許可が出る。
- 本文を丸ごと置き換えるので、本番のドキュメントでデモをしない、という practitioner の注意は妥当。
- Dependabot（GitHub MCP）候補と「toolset の絞り方」が重なる点は変わらない。

---

## 取得できなかった URL / 未確認の範囲

- **取得していない**（前回までに ENOTFOUND。今回は試していない）: nulab.com / developer.nulab.com（document update API の有効化方法）/ github.blog / docs.github.com / docs.cloud.google.com / workspaceupdates.googleblog.com
- **一部だけ確認した**:
  - https://code.claude.com/docs/en/changelog （約 148 万字のうち先頭 20 万字。2.1.333〜2.1.328 は範囲内）
  - https://code.claude.com/docs/en/errors.md （約 65 万字のうち先頭 10 万字。`--allowedTools` 関連のエラーがあるかは未確認）
- **確認していない**:
  - support 記事 9517075（What are projects?）
  - practitioner の「Mobile からは移行を始められない」「課金はどこで作ったかで決まる」の出典の文言

### 取得して確認した URL
- https://code.claude.com/docs/en/changelog
- https://code.claude.com/docs/en/code-review-local.md
- https://code.claude.com/docs/en/code-review-customize.md
- https://code.claude.com/docs/en/cli-reference.md
- https://code.claude.com/docs/en/headless.md
- https://code.claude.com/docs/en/errors.md （一部）
- https://code.claude.com/docs/en/plugins/loading.md
- https://code.claude.com/docs/en/claude-projects.md
- https://support.claude.com/en/articles/12138966-release-notes.md
- https://support.claude.com/en/articles/18672918
- https://support.claude.com/en/articles/16761823-claude-cowork-and-chat-are-one-claude
- https://claude.com/blog/projects-redesigned
- https://github.com/nulab/backlog-mcp-server/releases
- https://github.com/nulab/backlog-mcp-server/pull/303
- https://raw.githubusercontent.com/nulab/backlog-mcp-server/main/README.md

## 補足
- PostToolUse フックのエラー（`/root/.claude/hooks/wf-collector.py` が見つからない、`base64: invalid input`）は、今回も毎回出た。調査には影響していない。
