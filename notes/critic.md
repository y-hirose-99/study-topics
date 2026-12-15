# critic レビュー 2026-12-15（JST）

- 対象: notes/trend-scout.md、notes/practitioner.md（新規はどちらも `/eval-builder` の 1 件、既出の更新）
- 照合した一次情報（すべて今回取得して原文を確認）:
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.347 （"released this 14 Dec 19:55"、年表示なし）
  - https://code.claude.com/docs/en/changelog （2.1.347 = December 14, 2026。先頭 100,000 文字のみ）
  - https://code.claude.com/docs/en/eval-builder.md （全文）
  - https://code.claude.com/docs/en/code-review-local.md （全文）
  - https://code.claude.com/docs/en/code-review-customize.md （全文）
  - https://code.claude.com/docs/en/feature-availability.md （全文）
  - https://code.claude.com/docs/en/permissions.md （Bash の節まで）
  - https://claude.com/changelog/vs-code-reads-terminal-and-tabs
- 結論の要約: **新規 `/eval-builder` は保留（critic 5/2/3/2 = 12）。TOP1 は 2.1.332 固定のままだと 17 に下げる（15 分 4→3）。最新版に切り替えて再リハーサルが通れば 18 を維持できる。TOP3 は 16 で据え置き、次点の VS Code も 16 で据え置き。TOP3 の顔ぶれは変えない。** 周知の TLS の記述は trend-scout の分を直す必要がある

---

## 1. 新規候補: `/eval-builder` で `/code-review` を自社の過去バグで採点し、REVIEW.md のルールを試してから入れる — **保留（TOP1 の続編として出し直す）**

### 原文照合
| 主張（両者共通） | 照合結果 |
|---|---|
| 2.1.347 で追加、"beta on paid Claude plans" | **一致**（Releases、docs changelog とも）。docs は "public beta" |
| docs の要件は「v2.1.346 以上」で changelog と食い違う | **一致**。docs changelog の 2.1.346 には `/eval-builder` の記載がない。スライドは「2.1.347 で追加」でよい |
| API キー不可（`ANTHROPIC_API_KEY` を外す）、telemetry ON、full clone、バグ修正か revert を含む履歴、Opus 5 以外（例 Opus 5.5）、ネイティブ Windows は Git Bash、HIPAA 有効の組織は不可 | **一致**。telemetry は「`DISABLE_TELEMETRY`、`CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` と a few other settings（feature flag fetching が要る機能）」で無効になる |
| 初回は「バグを入れた PR 最大 3 件 + 似た健全な PR」、`.claude/code-review/eval/` に保存、コミットで共有 | **一致** |
| 既定で PR ごとに 3 回、`high` effort。test set 作りも eval も使用量にカウント、実行前に回数と cost limit を表示、"your total can be higher than that limit" | **一致** |
| 比較にはバグ PR 20 件以上 + 同数の健全な PR、約 1/3 を最終確認用に伏せる | **ほぼ一致。軽微な誤り**: trend-scout の「20 件を**超える**と」は誤り。原文は "Once your test set **has 20** pull requests that introduced a bug"（20 件に**達したら**） |
| Recall / Noise の定義、"more than chance" の判定 | **一致**。caught の定義は "more than half of its pull request's reviews give it a severity of important" |
| Team プランで使えるか（両者とも「明記なし、含まれると推測」） | **両者の見立てより強い根拠がある**。feature-availability.md の "Features that require a Claude subscription" に `/eval-builder` が列挙され、Claude subscription は "Pro, Max, Ultra, Team, or Enterprise"。プラン別の表には `/eval-builder` の行がなく、"Admin-enabled" / "Owner-enabled" の印もない。→ **Team で使え、Owner のトグルは不要と読むのが自然**（表に行がないので最後の点は推測） |
| trend-scout「自社のバグで数値にできる**初めての**公式手段」 | **一次情報にない言い方**。「初めて」は docs にも changelog にもない。スライドでは言わない |
| trend-scout「REVIEW.md の docs の記載も今回揃った」 | docs が揃ったこと自体は正しい（下記 2）。ただし更新日は不明なので「今回」とは言えない |

### 厳しめの評価（なぜ 14 ではなく 12 か）
1. **話の主役（「REVIEW.md を試してから入れる」）がデモできない。** docs 自身が「比較するならバグ PR 20 件以上 + 同数の健全な PR」「比較前に同じ条件で 2 回回してばらつきを見る」「auto-update を止める」と言っている。初回の 3 件程度で REVIEW.md の前後比較を見せると、"more than chance" の判定の意味がなく、聞き手に誤った使い方を教えることになる。デモで見せられるのは「初回の Recall / Noise が出るところ」まで。
2. **使用量と所要時間が読めない。** 初回でも（バグ 3 + 健全 3 と仮定して）6 PR × 3 回 × `high` = 18 回のレビュー、さらに test set 作りも別に使用量にカウントされる（回数の掛け算は docs の既定値からの推測）。cost limit を超えることがあると docs に明記。Team の利用枠で「30 分で準備」できる保証はない。practitioner の「前日に回す」は妥当だが、それは「30 分以内に準備できるデモ」ではない。
3. **前提が多く、社内で満たせるか未確認。**
   - telemetry ON: 組織や個人で telemetry / nonessential traffic を切っていると使えない。社内の設定は未確認（次点 VS Code のターミナル読み取りも同じ条件なので、まとめて確認できる）。
   - バグ修正の PR 履歴がある full clone: 社外秘でない練習用リポジトリを用意するなら、「バグを入れて後で直した PR」が複数ある公開リポジトリを探す手間がかかる。社内リポジトリを使うなら、発表で社内のバグを画面に出してよいかの判断が要る。
   - モデルは Opus 5 不可（Opus 5.5 は可）。
4. **社内では REVIEW.md をまだ誰も運用していない（推測）。** TOP1 は「REVIEW.md に触れない」方針で組んでおり、社内の `/code-review` 定着もこれから。`/eval-builder` が効くのは「`/code-review` を使い、REVIEW.md をチューニングしたいチーム」で、今の参加者の半数以上には届かない。
5. **用語の食い違いで聞き手が混乱する。** Recall の定義は「重要度が important」だが、2.1.347 で画面から "Important" のラベルが消えた（ラベルなし = 重要）。practitioner の指摘は正しい。eval の画面と `/code-review` の画面で用語が噛み合わない説明が 1 枚要る。
6. **TOP1 とのバージョン衝突。** `/eval-builder` は 2.1.346 以上（実際は 2.1.347）、TOP1 のデモは 2.1.332 固定。同じ回に並べると、発表者が 2 つの版を切り替えることになる。

### 4 軸の点（critic）
| 軸 | 仮点 | critic | 理由 |
|---|---|---|---|
| 新しさ | 5 | **5** | 12/14 の追加。一次情報あり |
| 実務への効き | 3 | **2** | 前提が「`/code-review` を使っている + REVIEW.md を書く」で、社内ではどちらも定着前（TOP1 の後でないと意味がない）。telemetry の社内設定も未確認 |
| 15 分で話せるか | 3 | **3** | `/code-review` の復習 + Recall / Noise + 偶然の差 + hold-out。TOP1 の後なら 3 で収まる |
| デモ映え | 3 | **2** | 主役の REVIEW.md 比較はデモ不可（20 件以上が必要）。初回の Recall / Noise も所要時間と使用量が未確認で、事前実行の結果を見せる形になる。ライブで見せられるのは test set 作りの対話の冒頭だけ |
| 合計 | 14 | **12** | |

### 判定: **保留**（却下ではない。理由は TOP1 の続編として筋がよく、一次情報もそろっているため）
- **TOP1 に入れない。** TOP1 の構成 3 に「効き目は `/eval-builder` で測れる（beta）」の 1 行を足す案（practitioner）も勧めない。TOP1 は REVIEW.md に触れない方針で、`/eval-builder` を紹介すると「REVIEW.md とは？」の説明が必ず要る。**TOP1 では想定問答 1 つに留める**（「レビューが効いているか測れる？」→「2.1.347 の `/eval-builder`（beta）で自社の過去バグに当てて測れる。REVIEW.md の調整用」）。
- **出し直し条件**（満たせば 5/3/3/3 = 14〜15 程度、推測）:
  1. TOP1 を発表した後（または同じ回の後ろで、TOP1 が最新版デモに切り替わった場合）
  2. 社内で telemetry / nonessential traffic を切っていないことの確認
  3. 練習用リポジトリで初回の eval を実際に回し、所要時間と使用量（Team の利用枠への影響）を記録する
  4. 構成を「REVIEW.md の効果比較」ではなく「自社の過去バグで `/code-review` の Recall / Noise を出す」を主役に変え、REVIEW.md の比較は「20 件以上集めてから」の注意 1 枚にする
- **過去テーマとの重複**: なし（Flutter 実践、Copilot → Claude 比較、Markdown → PPTX のどれとも重ならない）。backlog の却下欄にも類似なし。

---

## 2. 既出の更新の照合: TOP1 への影響（**影響大。点を動かす**）

### 原文照合
| 主張 | 照合結果 |
|---|---|
| 2.1.347: "Changed `/code-review`'s findings: ones about security or your `REVIEW.md` are labeled, and "Important" is gone, because any finding with no label is important" | **一致**（Releases、docs changelog とも） |
| code-review-local.md の severity 表は今も Important / Pre-existing / Nit | **一致**。表は残っている（重要度の概念は残り、表示ラベルが消えたと読める。食い違いと言うより「概念と表示の差」） |
| docs の REVIEW.md: root は v2.1.333 以上、サブディレクトリは v2.1.334 以上で従う | **一致**。code-review-local.md の "What the review reads and edits" に root（"from your `origin` remote's default branch, as of your last fetch. Requires Claude Code v2.1.333 or later"）とサブディレクトリ（"when you pass a commit range or omit the target … Requires Claude Code v2.1.334 or later"）。code-review-customize.md にも "The local `/code-review` command also follows your root `REVIEW.md`, in Claude Code v2.1.333 or later" の注記。**backlog の「docs は依然『読まない』」（12/1〜12/7）は撤回する** |
| Opus 5.5 と Fable で `max` 未満だと nit / pre-existing が既定で隠れる、`--include-nits` / `--include-pre-existing` は v2.1.339 以上 | **一致**。**両者とも落としている続き**: "This default applies in the terminal, and **from Claude Code v2.1.347 with `claude -p` and the Agent SDK**." と "A nit or pre-existing bug still appears if Claude marks it as a security problem or a `REVIEW.md` violation." → `claude -p` で `/code-review` を回しているスクリプトは 2.1.347 から nit / pre-existing が出なくなる（周知候補）。いつからターミナルで隠れるようになったかは docs にも changelog（2.1.339 の節）にも書かれていない |
| effort の引き継ぎ（practitioner） | **一致**。"When you don't type a level, the review reuses the last level from `low` through `max` you typed, even in an earlier session"。`-p` で渡した level は記憶されない、`ultra` は使わず更新もしない、一度も打っていなければセッションの effort。**2.1.332 にこの挙動があるかは不明**（推測） |
| Graphite / git-town のスタック（引数なしは今のブランチだけ） | **一致**。全体は `/code-review origin/main...HEAD plus uncommitted changes`。社内で使っていなければ影響なし（推測） |
| `/rewind` で消したメッセージが起動した agent が残る不具合 | **一致**（あわせて `--rewind-files` が何も戻せなかったとき status 1）。やり直しは git 統一なので影響なし |

### TOP1 への影響（厳しめに）
1. **「2.1.332 固定」の理由はもう消えた。** 固定にしたのは「changelog は REVIEW.md に従う、docs は読まない」の食い違いのため（12/1〜12/2）。docs が changelog に追いついたので、固定を続ける根拠はない。
2. **2.1.332 固定のままだと、スライドと参加者の手元が食い違う。** 勉強会の価値は「実務ですぐ試せる」こと。参加者が帰って入れるのは最新版（2.1.347 以降）で、そこでは
   - "Important" のラベルは出ない（ラベルなし = 重要）
   - security と REVIEW.md 違反にだけラベルが付く
   - Opus 5.5 で `max` 未満なら nit / pre-existing は既定で出ない
   
   構成 1 の「Important / Pre-existing / Nit の 3 つのラベル」は、**最新版ではほぼそのままでは見えない**。「2.1.332 ではこう、最新版ではこう」の対比を挟むと、要点が 3 つに収まらない。
3. **2.1.332 固定でも Pre-existing / Nit が出るかは未確認。** デモのモデルが Opus 5.5 で `high` だと隠れる可能性がある（フラグ自体は 2.1.339 からで、2.1.332 で隠す挙動があるかは不明。推測）。隠れていてもフラグで出せない（2.1.332 にはフラグがない）。リハーサルで確認必須。
4. **最新版に切り替えると、積み上がったリハーサルメモの多くが不要になる**（checkout してから実行 = 2.1.345 修正、shallow clone = 2.1.346 修正、VS Code リロード = 2.1.336 修正、fork 後の二重実行 = 2.1.337 修正）。デモの手順が単純になる。

### 推奨（リード判断）
- **案 A（推奨）: デモを 2.1.347 以上に切り替えて再リハーサル。** 構成 1 は「ラベルなし = 重要、security / REVIEW.md 違反にラベル、nit / pre-existing は既定で隠れ `--include-nits --include-pre-existing` で出る」に書き直す。REVIEW.md はデモリポジトリに置かない（置かなければ影響なし）。effort は `/code-review high` のように**明示**する（前のセッションの level を引き継ぐため）。点は 5/4/4/5 = **18 を維持**。
  - 新しさの期限について: 発表の中身を 2.1.347 の表示（12/14）で組み直すなら、新しさ 5 の根拠を 12/14 に移せる余地はある。ただし中核の `/code-review` + `--fix` は 11/19 からなので、**12/19 以降は 4 のままとするのが無難**（criticの意見。延ばすかはリード判断）。
- **案 B: 2.1.332 固定を続ける。** スライドに「最新版では Important の表示はなく、nit / pre-existing は既定で隠れる」を必ず入れる必要があり、要点が増える。**15 分 4 → 3、合計 17（12/19 以降は 16）**。
- どちらの案でも、backlog の「docs は依然『読まない』」の記述は撤回、TOP1 の概要の「Important / Pre-existing / Nit の重要度ラベルが付く」は「2.1.328 で重要度ラベルが付いた（2.1.347 で Important の表示は廃止、ラベルなし = 重要）」に直す。
- TOP1 の点: **案 A 未実施の現時点では 17 を提案**（12/19 以降 16）。案 A でリハーサルが通った時点で 18 に戻す。

---

## 3. TOP3 と次点 VS Code への 2.1.347 の影響

### TOP3 許可確認との付き合い方 — **16 据え置き、想定問答扱いで妥当**
| 項目 | 照合 | 扱い |
|---|---|---|
| xargs breaking: "Bash allow rules such as `Bash(rm *)` and `Bash(sed *)` to no longer cover those commands when `xargs` runs them: they now ask, or are refused in `claude -p`" | **一致** | 想定問答で妥当。permissions.md は今も「`xargs` with no flags: an allow rule such as `Bash(grep *)` matches `xargs grep pattern`」のまま。grep などの読み取り系も外れたかは読み切れない（practitioner の「書き込み系のみ」は推測のまま、断定しない）。構成 1 で allow のワイルドカードを説明する例に `xargs` を使わないこと |
| `rm` チェック: "refuses to `rm` your home folder, the whole disk or a top-level system folder, even in a script; not on self-hosted runners or with a temporary config folder" | **一致**（macOS / Linux / WSL のみ） | 想定問答で妥当。**ただしデモの注意**: deny のデモで `rm -rf ~` のような例を使うと、deny ではなく組み込みチェックで止まり、説明が崩れる。デモの例は `rm` 以外か、作業フォルダ内のパスにする（リハーサルメモ）。「deny の代わりになる」とは言わない |
| auto mode がブロックした操作を許可するプロンプト（`ctrl+x y` 常に / `ctrl+x o` 1 回） | **一致**（"shown when Claude stops without it"） | 想定問答で妥当（auto mode は社内で有効な場合のみ） |
| Agent SDK / GitHub Actions で `$` や括弧を含む read-only Bash に許可が要る（breaking） | **一致**（"read-only Bash commands with shell syntax, such as `$` or brackets"） | 周知へ。practitioner の「括弧」は原文の "brackets" の訳として許容 |
| `WebFetch` allow のサブエージェント経由、auto mode が返答を無視 | **一致** | 想定問答にも要らない（メモのみ） |

- **スライドへの追記は凍結のまま**（前回の方針を維持）。点は 5/3/4/4 = 16。12/25 以降 15 の期限も変わらない。

### 次点 VS Code（ターミナル読み取り + Fix / Resolve）— **16 据え置き**
- claude.com/changelog（Dec 13, 2026、"Ask about your VS Code terminal"）の内容は両者の要約と一致: Auto（既定）/ Plan / Bypass では聞かずに読むことがある、Manual / Accept edits では先に聞く、permission rules で毎回確認や読み取り停止ができる、"Not available in some setups, including third-party providers or with telemetry turned off."、プランと版の記載なし（リンクは changelog の `#2-1-345`）。
- **点は変わらない。** 新しさはすでに 5（中核 2.1.345、12/10）。公式告知が出ても「chat panel を使う人が半数以上か」という実務 3 の論点は動かない。12/13 の告知を根拠に新しさの期限を延ばすのも、中核は 12/10 の 2.1.345 なので 1/9 ごろまでのままとするのが無難（推測、差は 3 日）。
- 2.1.347 の `[VSCode]` 修正（提案 diff の編集が消える、@-mention の未保存変更、Kill Terminal 後のターン消失など）は原文と一致。「デモは 2.1.347 以上」は妥当。practitioner の「会話が別のアカウント / 組織で続く前に確認が出る（順次展開）」は今回の照合範囲で確認できなかった（未確認、スライドに使うなら原文で再確認）。
- `/eval-builder` と同じく telemetry ON が前提。社内の telemetry 設定を 1 回の確認でまとめて聞ける。

### TOP3 の入れ替え: **なし**
- TOP1 を 17 に下げても、TOP2（17）と同点で TOP3（16）より上。顔ぶれは変わらない。順番は、案 A でリハーサルが通れば TOP1 = 18 のまま。通るまでは TOP1 / TOP2 が 17 で同点（12/19 以降は TOP1 16 で TOP3 と同点、VS Code も 16）。**12/19 までに案 A を決めないと、TOP1 が 3 件の 16 点に埋もれる。**

---

## 4. 周知事項の原文照合

### TLS（breaking）
- 原文: "Changed (breaking) TLS to refuse trusted root and intermediate certificates that aren't marked as a certificate authority, or that are limited to another use. **Reissue them and remove old copies**"
- **trend-scout の記述は直す**: 「社内プロキシの自前 CA を使っている環境は、2.1.347 で接続できなくなる可能性がある」は言い過ぎ。原文の対象は「信頼済みの root / 中間証明書のうち、**CA としてマークされていないもの、または別の用途に限定されたもの**」で、自前 CA 全般ではない。正しく作られた社内 CA は対象外と読める。周知では「社内プロキシ / 社内 CA の証明書が CA としてマークされているか、用途が限定されていないかを情シスに確認。該当すれば再発行し、古いコピーを削除」と書く。trend-scout は「古いコピーを削除」も落としている。
- practitioner の記述（「CA として印の付いていない、または別の用途に限定された証明書を拒否」「該当するかは情シス確認」）は原文どおり。あわせて書いている「IP アドレスを限定した会社の証明書の背後で接続に失敗する不具合の修正」も原文 "Fixed connection failures behind company certificates that limit the IP addresses they cover" と一致。
- 運用メモ（推測）: このリポジトリの定時タスク自体もプロキシ経由（CA バンドル指定）で動いている。2.1.347 以降で接続エラーが出たら、まずこの変更を疑う。

### `CLAUDE_CONFIG_DIR`（breaking）
- 原文: "Changed (breaking) `CLAUDE_CONFIG_DIR`: when it's set, `~/.claude` instructions stop loading. To keep them, add `@~/.claude/CLAUDE.md` to its `CLAUDE.md` and link its `rules` to `~/.claude/rules`"
- **両者とも原文どおり**。trend-scout の「指示（CLAUDE.md / rules）」は "instructions" の解釈として妥当。

### 追加で周知に入れるべきもの（両者が落としている）
- `claude -p` / Agent SDK で `/code-review` を回している人へ: **2.1.347 から、Opus 5.5 / Fable で `max` 未満だと nit / pre-existing が既定で出なくなる**（code-review-local.md）。必要なら `--include-nits --include-pre-existing`。
- 2.1.347 の breaking は 5 件（`CLAUDE_CONFIG_DIR`、TLS、xargs、Agent SDK / GitHub Actions の read-only Bash、self-hosted runner の `--nested-model-access`）。最後の 1 件は社内に self-hosted runner がなければ不要（推測）。

---

## 5. 細かい事実の修正リスト
| 箇所 | 修正 |
|---|---|
| trend-scout 新規候補「20 件を超えると約 1/3 を伏せる」 | 「20 件に達すると」 |
| trend-scout 新規候補「初めての公式手段」「docs の記載も今回揃った」 | 「初めて」を削除。docs の更新日は不明 |
| 両者「Team で使えるかは明記なし」 | feature-availability.md の Claude subscription 必須機能に `/eval-builder` が列挙、Claude subscription に Team を含む。プラン表に Admin / Owner-enabled の印なし（行自体がないので推測を含む） |
| 両者 TOP1「nit / pre-existing は既定で隠れる」 | 「ターミナルでは既定、`claude -p` / Agent SDK でも 2.1.347 から」「security / REVIEW.md 違反と判定されたものは隠れない」を追加 |
| trend-scout 周知 TLS | 上記 4 のとおり書き直し |
| backlog TOP1 メモ「docs は依然『読まない』」 | 撤回。docs は root 2.1.333 以上 / サブディレクトリ 2.1.334 以上で従うと明記 |
| TOP1 概要「Important / Pre-existing / Nit のラベル」 | 「2.1.347 で Important の表示は廃止（ラベルなし = 重要）」を併記 |

---

## 取得できなかった URL / 未確認
- 取得失敗した URL: なし（今回試したものはすべて取得できた）
- 試していない: Google 系（workspace.google.com ほか）、github.blog、dart.dev（前回まで ENOTFOUND、今回の依頼範囲外）。Backlog MCP v0.25.0、Remote Control、plugin、cloud scheduled task の 2.1.347 分は、Owner 設定（personal cloud environments の禁止）と `/remote-control <message>` の 2 行以外は照合していない
- 一部だけ確認: docs changelog は先頭 100,000 文字（2.1.347〜2.1.336 の途中）。permissions.md は Bash の Wrappers の節まで
- 未確認: `/eval-builder` の所要時間と使用量、2.1.332 で nit / pre-existing が隠れるか、effort 引き継ぎが 2.1.332 にあるか、xargs の変更が grep 等の読み取り系に及ぶか、VS Code の「別アカウント / 組織で続く前の確認」（practitioner 報告）
- 今回も PostToolUse hook のエラー（`/root/.claude/hooks/wf-collector.py` がない、`base64: invalid input`）が毎回出た。照合には影響なし
