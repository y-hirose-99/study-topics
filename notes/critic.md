# critic レビュー 2026-12-07（JST）

- 読んだもの: CLAUDE.md / backlog.md / reports/2026-12-04.md / notes/trend-scout.md / notes/practitioner.md
- critic が今回自分で取得した一次情報（下の「参照した URL」に全件）: Flutter の stable CHANGELOG・tags・releases_linux.json・PR #197319・Issue #191072・breaking-changes ページ、Claude Code changelog（2.1.337 全文）、code-review-local.md、plugins 関連 docs 4 ページ（discover-plugins.md / plugins/cli-reference.md / plugins/loading.md / settings.md）、terraform-provider-anthropic README、claude.com/changelog と個別エントリ 3 件、CocoaPods/Specs commits
- 結論の要約
  - **新規 2 件はどちらも TOP3 に入らない。** Terraform provider は **却下**（参考 11）。plugin 配布は **保留**（参考 11。主張の柱「`/plugin install <git アドレス>`」は、現行の docs に**逆のこと**が書かれている）
  - **TOP3 は 18 / 17 / 16 のまま据え置き。** TOP2 の構成変更（3.50.1 で失敗 → 3.50.2 で直る）は**条件付きで可**
  - **Flutter 3.50.2 の日付は両方正しい。** 指しているものが違う: **タグは 12/4**（GitHub tags）、**stable の公開は 2026-12-05T00:07Z = JST 12/5 09:07**（releases_linux.json）
  - **周知の訂正: Sonnet 4.6 が model selector から外れる件は、Team プランは対象外と原文に明記されている。** 社内向けの周知は不要

---

## 1. 新規候補の判定

### N1（trend-scout）Anthropic Terraform provider（beta、12/3）— **却下**

| チェック | 結果 |
|---|---|
| 既出 | 過去テーマや backlog とは重ならない |
| 根拠 | 一次情報で確認できた。claude.com/changelog/manage-claude-platform-with-terraform（Dec 3、beta、"Resource types and arguments can change during the beta."）。対象リソースは、組織（workspaces / service accounts / WIF issuers と rules）と Managed Agents（agents / environments / vaults / skills）。README には "Set `ANTHROPIC_API_KEY` to an Admin API key" とあり、`organization_id`（Claude Console の組織 ID）も必須。Releases・タグはなく、コミットは 1 件だけ。エントリのタグは「API」アカウント種別と Engineering 部門。**claude.ai の Team プラン（メンバー・コネクタ）の管理については、README にも changelog にも記述がない** |
| 時間 | Terraform を知らないモバイル・Web 勢に、provider / state / Admin API key / Console 組織の説明をすると 5 分以上かかる。`terraform apply` は 1 行で終わるので、見せ場もない |
| 対象 | ごく狭い。社内の Claude は Team プラン（claude.ai）。Console の組織と Admin API key を持つ人がいるかは不明で、Managed Agents の利用も確認されていない。モバイル（Flutter）勢には関係しない |

- 参考スコア: 新しさ 5 / 実務への効き 1 / 15 分で話せるか 3 / デモ映え 2 = **11**（trend-scout の 12 から、デモを 1 点下げた）
  - デモを 2 にした理由: Admin API key は組織全体を操作できる鍵。勉強会のために実組織で workspace を作って消すデモは、権限面でも副作用の面でも勧められない。beta なので、`~> 0.1.0` の書き方が当日までに変わる可能性もある
- 再評価の条件: 社内のインフラ担当が API の組織を Terraform で管理したいと言い出したら、インフラ分科会向けとして出し直す。全体の勉強会向けには戻さない

### practitioner: チームの Claude Code の道具を plugin にまとめ、リポジトリ単位で配る — **保留**（このままの形では却下相当）

| チェック | 結果 |
|---|---|
| 既出 | 過去テーマとは重ならない。ただし **TOP3「許可確認」の構成 3「チームでの配り方」と、題材（hook をチームに配る）が正面から重なる**。backlog の cloud scheduled task 枠のメモ（2.1.335 で cloud session が repo の `.claude/skills` の plugin を読む）とも接している |
| 根拠 | 下の 3 点。**一番の問題は、きっかけとして挙げた機能が docs と矛盾していること** |
| 時間 | 3 つのスコープ、marketplace、workspace trust、clone ごとの install を説明するだけで 6〜7 分かかる。デモには private の marketplace リポジトリと clone 2 つが要る。15 分に収めるのは厳しい |
| 対象 | Claude Code を使う人全員が対象になり得る。ただ、「社内で配りたい skill / hook がもうある」が前提で、それが確認できていない |

**根拠チェックの詳細**

1. **`/plugin install <git アドレス>`（2.1.337）は、現行の docs が否定している。**
   - changelog 2.1.337（原文で確認）: "Added `/plugin install <git address>` in the terminal: type or paste a `git@`, `https://` or `owner/repo` address to install a plugin and use it right away"
   - ところが plugins/cli-reference.md の「/plugin in a session」の表には、こう書かれている: "`/plugin install <source>` … Reports a marketplace not found error and installs nothing when the target is a path, URL, or `owner/repo`, even a source you've already added."
   - つまり docs は 2.1.337 より前の挙動のまま。git アドレスを直接 install したとき、plugin 単体として入るのか、marketplace として登録されるのか、scope を選ぶ画面が出るのかは、**どの一次情報にも書かれていない**。practitioner の「docs 未記載」という報告は、実際には「**docs には逆のことが書かれている**」が正しい。trend-scout が却下側に置いた判断のほうが妥当
2. **`--scope project` の落とし穴は docs で裏が取れた。ただし practitioner のデモ手順には、さらに穴がある。**
   - discover-plugins.md: "Committing that entry turns the plugin on for your collaborators but doesn't download it to their machines. Each collaborator also runs `claude plugin install <name>@<marketplace> --scope project` once per clone"（裏付けあり）
   - **見落とし（デモ手順 4）**: 同じページに、`--marketplace` で marketplace をその場で追加して install する場合について、こう書かれている: "is declared in your user settings even when you pass `--scope project`"。practitioner の手順（`claude plugin install team-helper --marketplace <org>/<repo> --scope project`）では、marketplace がリポジトリの `.claude/settings.json` に入らない。チームメイトの手元には marketplace の情報が届かないので、各自が marketplace を探して追加する羽目になる。リポジトリで配るなら、`claude plugin marketplace add <src> --scope project` を別に実行して、`extraKnownMarketplaces` もコミットする必要がある（plugins/cli-reference.md の例）
   - settings.md: `extraKnownMarketplaces` は、各自がフォルダを trust するまで効かない（"apply only after each teammate trusts the folder"）
   - loading.md: "Claude Code fetches a plugin with an external source only when one of these sources sets the plugin to `true`"（user settings / git 管理外の local / `--settings` / managed）。**project の `.claude/settings.json` で `true` にしても、外部ソースの plugin は取得されない**
3. **もっと単純な配り方が見落とされている。** loading.md には "To share a plugin through a repository, list it under `enabledPlugins` in `.claude/settings.json` or place it under `.claude/skills/`" とある。リポジトリの `.claude/skills/<name>/`（`.claude-plugin/plugin.json` 付き）に置けば、trust した後に install なしで読み込まれる（`@skills-dir`）。ただし制約がある。MCP bundle（`.mcpb`）は読み飛ばされ、background monitor は読み込まれず、MCP サーバーには `.mcp.json` と同じ承認が要る。さらに、managed settings の `strictKnownMarketplaces` / `strictPluginOnlyCustomization` があると、エラーを出さずに読み飛ばされる
   - なお `claude plugin init` の雛形は、リポジトリではなく `~/.claude/skills/<name>/` に作られる（cli-reference.md: "The command has no flag for another location"）。デモ手順 2 の「init で作ってリポジトリで配る」は、そのままではつながらない

- 参考スコア: 新しさ 2 / 実務への効き 3 / 15 分で話せるか 3 / デモ映え 3 = **11**（practitioner の 14 は甘い）
  - 新しさを 2 にした理由: 新しい要素は、docs と矛盾する changelog の 1 行だけ。仕組みの大半は既存。根拠のルール上、一次情報同士が食い違っている要素を加点には使えない
  - 15 分を 3 にした理由: 上の落とし穴（marketplace の宣言先、trust、clone ごとの install、外部ソースの取得条件）を正しく話すと、前提の説明が厚くなる
  - デモを 3 にした理由: 一番の見せ場（git アドレスを貼るだけで入る）の挙動が docs で保証されていない。リハーサルで動いたとしても、「docs と違う挙動」をデモすることになる
- **直し方（再提出の条件）**
  1. 軸を「git アドレスで入る」から「**リポジトリに skill / hook を置いてチームに配る 2 つの方法（`.claude/skills/` に置く / project scope + `extraKnownMarketplaces`）と落とし穴**」に変える。2.1.337 の git アドレスは、docs に反映されるまで触れない
  2. 社内に配りたい skill / hook が実在することを確認する（無ければ却下）
  3. TOP3 と同じ回に出すなら、TOP3 の構成 3「チームでの配り方」は「settings.json の deny / hook をコミットする」の 1 枚にとどめ、plugin の話はこちらに寄せる
  4. Owner 確認事項（Computer use 保留枠）に「managed settings で plugin / marketplace を制限しているか」「claude.ai の Plugins ページ（Team に 11/30 から順次、"rolling out to Team plans, with Enterprise plans to follow"）の方針」を加える
  - 3 つ揃えば 2/4/4/3 = 13 程度（推測）。TOP3 入りの見込みは薄い
- 補足（2.1.337 の、この候補に関係する項目で、担当が拾っていないもの）: "Improved plugins installed by `claude plugin install` in another terminal or by a SessionStart hook: an open session can now load them without `/reload-plugins`"、"[VSCode] Changed plugin installs to ask only for required options that have no default"、"Fixed removing a marketplace in `/plugin` turning off its plugins when the removal was refused …"

---

## 2. 既出の更新の検証

### 2-1. Flutter 3.50.2（TOP2）

**日付（確定）**

| 版 | タグ（GitHub tags） | stable の公開（releases_linux.json `release_date`） | Dart |
|---|---|---|---|
| 3.50.2 | **Dec 4, 2026**（commit 7ba05dd "Update CHANGELOG for 3.50.2"） | **2026-12-05T00:07:12Z**（JST 12/5 09:07） | 3.14.2 |
| 3.50.1 | Nov 19, 2026（ae9b586） | 2026-11-20T00:24:27Z | 3.14.0 |
| 3.50.0 | Nov 9, 2026（ab29120） | 2026-11-11T19:05:47Z | 3.14.0 |

- trend-scout（12/4）と practitioner（12/5）は、どちらも誤りではない。**タグ付けと公開の違い**。3.50.0 を「告知 11/11（タグ 11/9）」と書いた backlog の流儀に合わせて、**「3.50.2（12/5 公開、タグ 12/4）」と書く**ことを推奨する。`flutter upgrade` で手に入るようになったのは公開時刻から（推測。ただし releases_linux.json の current_release stable が 7ba05dd を指していることは確認した）
- 3.50.1 のタグは 11/19。backlog に 3.50.1 の日付は書かれていないので、訂正は不要

**CHANGELOG の中身（確定）**: stable の CHANGELOG.md の `### [3.50.2]` 節には 8 項目ある。**flutter/191072（gen-l10n が standalone の `material_ui` / `cupertino_ui` を使うアプリで誤った delegate を import する）と、flutter/197400（flutter_tools がリポジトリ URL に埋め込まれた認証情報を保持する）は、どちらも 3.50.2 に入っている。** 残りの 196618 / 195700 / 101591・196529 / 195495 / 195906 / 197799（Dart 3.14.2）も、担当の要約どおり。取得ツールの引用制限のため、critic も原文の一字一句ではなく要約で確認した

**公式 breaking-changes ページ（確定）**: material-ui-and-cupertino-ui.md は 12/7 時点でも "Until [Issue 191072][] ([PR 194500][]) lands in a stable release, you can work around both issues:" のまま。3.50.2 への言及はない。"non-English locales fail at runtime if you use `AppLocalizations.localizationsDelegates`" の記述も残っている。**docs はまだ「未修正」の前提で書かれている**ので、スライドで docs を引用するときは注意

**「実行時の失敗まで直る」と言えるか → 「PR の説明では確認されている。ja は未確認」まで**
- PR #197319（stable 向け、base は `flutter-3.50-candidate.0`、11/24 マージ）の説明には、"`en`/`es` `AppLocalizations` and `MaterialLocalizations` runtime resolution" を確認したこと、`gen_l10n_test.dart` に `material_ui: ^1.1.0` 向けの integration test を追加したことが書かれている。**英語以外（es）の実行時解決は、PR の説明とテストで裏付けがある。**
- 一方、Issue #191072 では、11/14 に報告された実行時失敗（he ロケールで "A MaterialLocalizations delegate that supports the he locale was not found."）について、修正後に「直った」と確認したコメントがない。3.50.2 への言及もない
- practitioner の「CHANGELOG の記述は import の誤りで、実行時の失敗が直ることは PR の説明からの推測」という書き方は、半分だけ正しい。PR の説明そのものに実行時解決の確認が書かれているので、「推測」より強い。ただし **ja で直るかは、どの一次情報にもない**
- スライドでは「3.50.2 で gen-l10n の修正が入った（PR では es の実行時解決をテストで確認）」までにとどめる。「ja も直る」はリハーサルの結果としてのみ言う

**TOP2 の構成変更案（3.50.1 で ja が失敗 → 3.50.2 で再生成して直る）→ 条件付きで妥当**
- 妥当な点: 新しさが保たれる（12/5 公開）。回避策 (1) を手で組むより、デモの準備が楽になる。「上げるなら 3.50.2」という持ち帰りがはっきりする
- 条件:
  1. **ja が直ることをリハーサルで確認できなければ、元の構成（3.50.1 固定 + 回避策 (1)）に戻す。** 本番で「上げたのに直らない」は最悪の展開
  2. SDK の切り替え（FVM など）と `flutter gen-l10n` の再実行を、手順に明示する。PR の説明では `pubspec.yaml` が入力として追跡されるが、**Flutter SDK を上げただけで再生成されるかは、一次情報にない**（推測で語らない）
  3. 修正は「`pubspec.yaml` が `material_ui` / `cupertino_ui` に依存している」ことを手がかりに動く。`flutter pub add material_ui` を実行した後に生成することが前提。テストされているのは `material_ui: ^1.1.0`
  4. 「踏むもの 3 つ」のうち gen-l10n は「3.50.2 で修正済み、3.50.1 以前の人だけが踏む」に変わるので、話の山は弱くなる。そのぶん、`ambiguous_import` と共通パッケージの major bump に時間を回す
  5. 回避策 (2) の header（`// ignore_for_file: deprecated_member_use`）について、docs は "Remove this header once you upgrade to a Flutter release that includes the `gen-l10n` fix." と書いている。「3.50.2 に上げたら外す」は docs と合っている。回避策 (1) を残したまま 3.50.2 に上げたときの挙動は未確認
- 点: **17 据え置き**（新しさ 5 / 実務 4 / 15 分 4 / デモ 4）。デモが楽になるぶんと、山が弱くなるぶんで相殺される
- 周知: 「3.50 系を使っているなら 3.50.2 へ」は一次情報どおり。#197400 は 3.50.2 で修正済み（確定）。**gen-l10n は「修正が入った」とだけ書き、「ja の実行時失敗が解消」とは書かない**

### 2-2. CocoaPods/Specs（保留 SwiftPM 移行）

- 確定: master の最新は "[Add] BonreeSDK 8.35.2"（Dec 4, 2026、b72c11f、committed by CocoaPodsBot）。12/3 は "[Delete] BeiZiSDK-iOS 5.6.0.2" の 1 件。12/2 は `[Add]` 4 件と、PrimerSDK の `[Deprecate]` 約 20 件。**12/5〜12/7 のコミットはない**
- 判定: 「**12/4 時点では、trunk 経由の `[Add]` がまだ通っていた**」は事実として扱ってよい（CocoaPodsBot のコミット）。前回の「read-only の可能性」という推測は外れた。trend-scout の訂正は妥当
- ただし「**今も read-only ではない**」とは言えない。12/5 以降はコミットがないので、12/4 より後に切り替わった可能性は残る（週末なので判断できない）。冒頭の 1 枚は「12/2 予定と言われていたが、少なくとも 12/4 までは新規の公開が通っていた」と書く。告知（blog.cocoapods.org）は今回も確認していない
- 点: 13 据え置き、保留のまま

### 2-3. Claude Code 2.1.337（12/4）

changelog の原文で、5 項目すべてを確認した。2.1.338 以降の版はない（changelog の先頭）。

| 項目 | 原文 | 判定と影響 |
|---|---|---|
| REVIEW.md の読み飛ばし修正 | "Fixed `/code-review` skipping some REVIEW.md rules: past 150,000 bytes, in folders with brackets or parentheses in their name, and sometimes in every folder of a large repository" | 原文どおり。code-review-local.md は今日も "It doesn't read `REVIEW.md`." のままで、食い違いは 6 版目。**TOP1 の「2.1.332 固定・REVIEW.md は使わない」を維持** |
| fork 後の `/loop` 二重実行 | "Fixed `/loop` and other session-only scheduled tasks running twice after forking a session that is still open" | 原文どおり。**注意: これは「開いているセッションを fork する」話。`/code-review` 自体が "forked subagent" として動く（code-review-local.md）こととは別物。** スライドに「fork」と書くと聴衆が混同するので、**スライドには載せず、リハーサルのメモ（デモ中にセッションを fork しない）にとどめる** |
| `--allowedTools` 修正 | "Fixed launches stopping when `--allowedTools` or `--tools` held an old tool name or a bare `*`, … (regression in 2.1.333)" | 原文どおり。TOP3 からは既に外しているので影響なし。backlog の「どの書き方かは断定しない」は、「古いツール名、または `*` 単体（2.1.337 で修正）」に更新してよい |
| `-p` + auto mode で exit 1 | "Changed `claude -p` and SDK runs to end with `is_error: true` and exit 1 when auto mode could not check an action; set `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1` to opt out" | 原文どおり。auto mode を `-p` で使っている CI だけが対象。TOP3 では「auto mode が社内で有効なら」の条件付きで 1 行まで。cloud scheduled task が `-p` 相当で動くかは未確認なので、結び付けない |
| VS Code の許可リクエスト | "[VSCode] Changed permission requests to show soon after you stop using an open menu, not up to 20 seconds later, unless a screen reader is in use" | 原文どおり。**文言は「開いていたメニュー」で、IME への言及はない。** trend-scout の「IME の周知を『2.1.337 以上に上げる』に書き換える」は言い過ぎ。practitioner の「書き換えない」が正しい。周知は「2.1.335 以降は最大 20 秒待てば戻る。new look なら 2.1.336 以上。2.1.337 で関連しそうな変更あり（IME で効くかは未確認）」にとどめる |

担当が拾っていない、TOP3 に関係する項目:
- "Improved the spacing and wording of permission prompts: shorter for shell commands and plan mode, with the command set apart" → TOP3 のデモを 2.1.337 で撮るなら、**許可確認の画面の見た目が変わっている**。スクリーンショットは撮り直す。デモの版と撮影の版を揃える
- "Fixed auto mode refusing actions in VS Code, the desktop app's Code tab and background agents when its safety check can't run: Claude now asks you to approve most of them"（auto mode を使う場合だけ関係）
- "Fixed worktree sessions and subagents refusing commands that name a path or branch such as `tests/eval` or `x/source`"（trend-scout は拾っている。デモには影響しない）

影響のまとめ: **TOP1・TOP3・次点（VS Code 拡張）とも、点は変わらない。** 構成も変えない。

---

## 3. TOP3 の据え置き可否

| 順位 | 候補 | 点 | 判定 |
|---|---|---|---|
| 1 | `/code-review` + `/loop` | 18 | **据え置き可。** 2.1.337 の REVIEW.md 修正は方針に影響しない（2.1.332 固定、REVIEW.md は使わない）。「fork で `/loop` が 2 回動く」はリハーサルのメモだけにし、スライドには載せない（forked subagent と混同されるため） |
| 2 | Flutter 3.50 移行 | 17 | **据え置き可。構成変更は条件付きで可**（上の 2-1。ja が直ることをリハーサルで確認できなければ、元の構成に戻す）。「3.50.0 は使わない」を「3.50.2 を使う」に変えるのは可 |
| 3 | 許可確認との付き合い方 | 16 | **据え置き可。** 2.1.337 で許可確認の画面の見た目が変わったので、スクリーンショットとデモの版を揃える。plugin 候補と同じ回に出すなら、構成 3「チームでの配り方」は settings.json のコミット 1 枚にとどめる |

- 入れ替えは不要。新規 2 件はどちらも 11 点。同じ 16 点の VS Code 拡張は、Fix / Resolve の機能自体が変わっていない（2.1.337 でも変更なし）。Backlog MCP は社内の許可待ちのまま
- 点を変えるべき既出候補はない。参考までに、cloud scheduled task 枠（13）は、loading.md / settings.md で「Anthropic がホストする cloud session は、リポジトリの `extraKnownMarketplaces` を追加しない」と確認できた。backlog の「cloud で repo の `.claude/skills` の plugin を読む」の注記と矛盾はしない。点は据え置き

---

## 4. 周知事項の事実確認

1. **Claude Sonnet 4.6 が 12/8 に model selector から外れる件 → Team は対象外（確定）。** claude.com/changelog/claude-sonnet-4-6-leaves-the-model-selector（Nov 24）は、対象を Free / Pro / Max / Ultra とし、"Claude Code, Team and Enterprise plans, and the Claude API aren't part of this change." と明記している。**社内向け（Team）の周知は不要。** 個人で Pro / Max を使っている人だけに関係する（その場合、Sonnet 4.6 の会話は Sonnet 5.5 か既定のモデルへ移り、一部の chat・task・scheduled task は自動では切り替わらない）。周知欄に入れるなら「Team は対象外」と書く
2. **Claude Sonnet 4.5 の retire（11/30）→ 本文を確認した（前回は未取得）。** 対象は Claude API で、"Calls to `claude-sonnet-4-5-20250929` or `claude-sonnet-4-5` return an error"。推奨の移行先は `claude-sonnet-5-5`。Bedrock と Claude Models on Google Cloud（Google managed）は、それぞれ独自のスケジュール。プランや Claude Code への言及はない。「API や CI でモデル ID を固定している人がいるか」という確認事項は維持し、2 つの ID を具体的に書く
3. Plugins page（11/30）: 一覧の本文によると "rolling out to Team plans, with Enterprise plans to follow"。Owner 確認事項に入れる扱いは妥当
4. claude.com/changelog に 12/5〜12/7 のエントリはない（12/4 の Inference hooks が最新）。12/9 の Projects 既定 ON について、新しい告知はない
5. Flutter 3.50.2 の周知: 「#197400 は 3.50.2 で修正（確定）」「gen-l10n の修正が 3.50.2 に入った（確定）。ja の実行時失敗が直るかはリハーサルで確認」と書き分ける

---

## 5. 取得できなかった URL / 一部だけ確認したもの

- 取得に失敗した URL: **なし**（今回 critic が試した URL は、すべて取得できた）
- 今回は試していないもの: workspaceupdates.googleblog.com、github.blog、blog.cocoapods.org など、前回までに ENOTFOUND だったドメイン。platform.claude.com のリリースノートと Terraform の docs / Registry（https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform 、https://registry.terraform.io/providers/anthropics/anthropic/latest ）
- 一部だけ確認したもの:
  - https://code.claude.com/docs/en/changelog （先頭 10 万字。2.1.337 は全文が範囲内）
  - https://raw.githubusercontent.com/flutter/flutter/stable/CHANGELOG.md （先頭 10 万字。3.50.2 節は範囲内。引用制限のため要約で受け取った）
  - https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json （先頭 10 万字。3.50.0〜3.50.2 は範囲内）
  - https://code.claude.com/docs/en/plugins/cli-reference.md （冒頭〜`plugin uninstall` と、3 万字目以降。その間の一部、`plugin enable` から `plugin details` あたりは読んでいない）
- 未確認のこと: 2.1.337 で git アドレスを直接 install したときの実際の挙動。Flutter 3.50.2 で ja ロケールが実際に動くか。CocoaPods の 12/5 以降の状態。社内に配りたい skill / hook があるか

## 参照した一次情報 URL

- https://raw.githubusercontent.com/flutter/flutter/stable/CHANGELOG.md
- https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json
- https://github.com/flutter/flutter/tags
- https://github.com/flutter/flutter/pull/197319
- https://github.com/flutter/flutter/issues/191072
- https://raw.githubusercontent.com/flutter/website/main/sites/docs/src/content/release/breaking-changes/material-ui-and-cupertino-ui.md
- https://code.claude.com/docs/en/changelog
- https://code.claude.com/docs/en/code-review-local.md
- https://code.claude.com/docs/en/discover-plugins.md
- https://code.claude.com/docs/en/plugins/cli-reference.md
- https://code.claude.com/docs/en/plugins/loading.md
- https://code.claude.com/docs/en/settings.md
- https://github.com/anthropics/terraform-provider-anthropic
- https://claude.com/changelog/manage-claude-platform-with-terraform
- https://claude.com/changelog
- https://claude.com/changelog/claude-sonnet-4-6-leaves-the-model-selector
- https://claude.com/changelog/claude-sonnet-4-5-retired
- https://github.com/CocoaPods/Specs/commits/master
