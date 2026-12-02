# critic レビュー 2026-12-02（JST）

- レビュー対象: notes/trend-scout.md（N1・既出の更新）、notes/practitioner.md（P1・P2・既出の更新）
- 前提として読んだもの: CLAUDE.md / backlog.md / reports/2026-12-01.md
- 一次情報は今回すべて取得し直して確認した（末尾の URL 一覧を参照）。

## 判定サマリ

| 対象 | 判定 | 推奨点（新/実/15/デ） | 合計 | 担当の自己採点 |
|---|---|---|---|---|
| 1. cloud scheduled task（N1 + P2 を統合） | **保留**（条件付きで 15） | 3 / 3 / 3 / 4 | **13** | 15 / 15 |
| 2. Flutter アプリの SwiftPM 移行（P1、CocoaPods 候補の組み直し） | **組み直しは採用（旧エントリと置き換える）。状態は保留** | 3 / 3 / 4 / 3 | **13** | 15 |
| 3a. TOP1 `/code-review` + `/loop` | 据え置き | 5 / 4 / 4 / 5 | 18 | 変更なし |
| 3b. VS Code 拡張（次点） | 据え置き | 変更なし | 16 | 変更なし |
| 3c. TOP3 許可確認 | 据え置き | 5 / 3 / 4 / 4 | 16 | 変更なし |

---

## 1. cloud scheduled task の One-time / Custom(cron) と失敗表示（trend-scout N1 = practitioner P2）

### 判定: 保留（13 点）。条件を満たせば 15 点

両担当とも 15 点をつけているが、高すぎる。今回の更新は UI の小さな改善で、ネタの本体は 8 か月ほど前からある機能の紹介になる。社内でデモできるかどうかも確認できていない。

### 一次情報で確認した事実

- **changelog 2.1.334（December 1, 2026）の原文**（取得して確認）
  - "Added One-time and Custom to the frequency menu in the New scheduled task dialog, so a cloud Claude Code task can run once or on a cron schedule"
  - "Improved scheduled task status: the list can say a cloud task's last run failed, didn't run or needs input, and History can say why a run failed"
  - "Improved adding a GitHub event to a cloud scheduled task: Claude now knows the request's fields and events, so fewer attempts fail"
  - "Added a confirmation before regenerating or deleting a scheduled task's API token"
  - **両担当とも書いていない項目が 3 つある**
    - "Fixed a one-time scheduled task's time resetting to 9:00 AM when you edit it to repeat daily or weekly"
    - "Fixed a scheduled task losing the GitHub trigger you had just added when saved with a blank filter condition; Save now stops at the blank condition"
    - "Changed cloud scheduled tasks you set up manually on claude.ai/code without a repository: most new ones are now Claude Code tasks that open there, not Chat tasks"
    - 3 つ目は、デモで作成画面を開いたときの挙動に関わる。リハーサルの確認項目に入れること。
- **docs と changelog の食い違い**（routines.md を確認。web-scheduled-tasks.md も同じ本文を返す）
  - docs の原文は "Custom intervals: for a cadence the presets lack, create the task and select **Custom** in its edit dialog"。2.1.334 の「作成ダイアログで選べる」とは食い違っている。両担当の指摘は正しい。
  - **ただし One-time は新機能ではない。** docs には、編集ダイアログで "select **One-time** or **Once**, whichever label your dialog shows" とある。CLI の `/schedule tomorrow at 9am, ...` による一回限りの実行も、以前から docs に載っている。新しいのは「作成ダイアログのメニューにも出るようになった」ことだけ。
  - 「History で失敗の理由が見える」について。docs には既に "Warnings under History" の表（"The last run failed." など 8 行）がある。docs のほうは更新済みとみられる（推測）。この点は食い違いではない。
- **Team の前提**（docs で確認）
  - 原文: "one scheduled tasks toggle at Organization settings > Capabilities > Remote sessions must be on"。トグル名は "Scheduled tasks (Was Routines)" または "Routines"。
  - Cloud sessions が組織のポリシーで OFF なら、`/schedule` は "Cloud sessions are disabled by your organization's policy" を返す。
  - 両担当の記述は正しい。
- **個人所有・auto mode・cron の規則**（docs で確認）
  - タスクは個人アカウントに属し、共有されない。実行は自分の使用量を消費する。commit や PR は自分の GitHub ユーザーで作られる。
  - auto mode が使えない場合は、起動時の permission mode のまま動く。
  - cron 式を 5 フィールドだけで書くと UTC になる。`CRON_TZ=` を付ければそのタイムゾーンになる。1 時間に 1 回より細かい間隔は拒否される。プリセットの時刻はローカル時刻。
  - `matches regex` はフィールド全体に一致させる。
  - 正時ちょうどの実行は数分遅れることがある（9:07 の例）。
  - いずれも両担当の記述どおり。

### 誤り・誇張の指摘

1. **新しさを高く見積もりすぎている。**
   - API の beta ヘッダーは `experimental-cc-routine-2026-04-01` で、機能自体は 2026 年 4 月ごろからあると推測できる。
   - 12/1 の変更は「作成ダイアログに 2 項目が増えた」「状態表示が増えた」という UI の改善。
   - trend-scout の新しさ 4 は過大。3 が妥当。practitioner の 3 は妥当。
2. **practitioner の実務への効き 4（「GitHub で PR を出す人ほぼ全員」）は誇張。** 実際に使うには、次の 3 つがすべて要る。
   - Owner の Scheduled tasks トグル
   - Cloud sessions
   - GitHub トリガーを使うなら、対象リポジトリへの Claude GitHub App のインストール（GitHub org の管理者の承認が要る可能性がある。推測）

   さらに、タスクは個人所有でチームで共有できず、実行は自分の利用枠を消費する。前提が確認できていない今は 3。
3. **「このリポジトリが cloud scheduled task で動いているから、社内で ON の可能性が高い」（P2）は、根拠として弱い。**
   - CLAUDE.md には「Cloud のスケジュールタスクから無人で実行される前提」としか書かれていない。
   - 社内 Team 組織のアカウントで動いているのか、個人の Pro / Max アカウントで動いているのかは不明。
   - 「推測」と書いてあるので捏造ではない。ただし、採点の根拠にはしないこと。
4. **15 分の構成が詰め込みすぎ（P2）。**
   - 3 パート目の「実務の注意点」が 7 項目あり、4 分では終わらない。
   - 1 パート目でも 3 方式を比べるので、前提の説明が重い。
   - 自己採点の 4 は過大で、3 が妥当。注意点を 3 つ（UTC の cron、個人所有、Succeeded は「完了」の意味ではない）に絞れば 4。
5. **デモの画面が人によって違う可能性がある。**
   - docs 自体が、作成画面の分岐を 4 通り書いている（ボタンが "New routine"、Desktop の Local / Cloud メニュー、Create with Claude / Set up manually のメニュー、全画面のフォーム）。
   - 発表者のアカウントで「New scheduled task ダイアログ + One-time / Custom」が出ることを、リハーサルで必ず確認する。
   - trend-scout の「デモが 1 画面で完結する」は、確認できるまで言わないこと。
6. **trend-scout の構成 (3)、GitHub トリガーのデモはリスクが高い。**
   - App のインストール、実際の PR 作成、1 時間あたりの上限が絡む。
   - 15 分の中でライブで見せるものではない。録画か、事前に実行した History で見せる。

### 重複の確認

- **TOP1（`/code-review` + `/loop`）**: TOP1 はおまけの 3 分で `/loop` に触れ、「cloud scheduled task と混同しない」と注記している。本候補とは実質的に別物。ただし、同じ回で両方を採ると、比較表（scheduled-tasks.md の Compare scheduling options）を 2 回出すことになる。どちらか一方にだけ載せる。
- **新しい Projects（保留）**: 別機能。ただし docs には「Projects から作った scheduled task は Projects の Scheduled tasks ビューに出る」「Projects 内のタスクは `.mcp.json` を読まない」「スレッドの permission mode を引き継ぐ」とある。束ねないという trend-scout の判断は妥当。
- **過去テーマ・却下済みとの重複**: なし。

### 対象チェック

- 「AI 活用の具体例」「無人実行」は、好まれる傾向に合う。
- インフラ担当には、GitHub トリガーよりも **API トリガー（CD パイプラインからの `/fire`）** のほうが刺さる（推測）。構成の 3 パート目を API トリガーに差し替えれば、モバイル / Web / インフラ混在の参加者に広く当たる。

### 推奨点

- 現時点: 新しさ 3 / 実務への効き 3 / 15 分 3 / デモ映え 4 = **13（保留）**
- 次の 2 つを満たせば、実務への効き 4・15 分 4 で **15**
  - (a) 社内 Team 組織で Scheduled tasks トグルと Cloud sessions が ON だと確認できる
  - (b) 注意点を 3 つに絞る
- **15 を超える根拠はない。** 新しさは 3 が上限。今回の変更は UI の改善なので。
- (a) が OFF なら、デモ映えは 1〜2 に落ちる。却下相当になる。

---

## 2. Flutter アプリの SwiftPM 移行（P1、CocoaPods 候補の組み直し）

### 判定: 組み直しは採用する（旧エントリ「CocoaPods trunk read-only（12/2）と Flutter の SwiftPM 対応」と置き換える）。状態は保留、13 点

- backlog の決定事項は「12/2 以降は、組み直すか却下するかを必ず決める」。今回決めるべき。
- trend-scout の「12/3 に Specs を見てから決める」には反対する。read-only になったかどうかは、冒頭の 1 枚の言い方を変えるだけで、移行手順という中身には影響しない。決定を先送りする理由にならない。

### 一次情報で確認した事実

- **警告文は実在する**（flutter_tools stable の darwin_dependency_management.dart を確認）
  - `_printCocoapodOnlyPluginsWarning` に、`'The following plugins do not support Swift Package Manager for ${platform.name}:\n'` と `'This will become an error in a future version of Flutter. Please contact the plugin '` がある。
  - `_printRemoveCocoapodIntegrationMessage` に、`'All plugins found for ${platform.name} are Swift Packages, but your project still has CocoaPods integration. ...'` と `"Removing CocoaPods integration will improve the project's build time."` がある。
  - practitioner の主張は裏付けられた。
  - **ただし「ビルド時に自動で出る」は確認できていない。** 2 つの関数は `validatePluginSupport` から呼ばれる。どのコマンドの流れでこれが呼ばれるかは、このファイルからはわからない（`setUp` からは呼ばれない）。practitioner 自身も「推測」と書いており、正直ではある。しかし、backlog の「デモは手作業」を「自動で一覧が出る」に書き換える根拠としては不十分。
  - Podfile 削除の勧めが出る条件は 3 つすべて。プロジェクトが SwiftPM を使っている、CocoaPods のみのプラグインがない、Podfile が残っている。
- **Flutter docs**（for-app-developers.md を確認）
  - "As of the 3.44 release, Flutter's Swift Package Manager (SwiftPM) support is on by default."
  - "the CocoaPods registry permanently becomes read-only on December 2, 2026"
  - 削除の手順は、`pod deintegrate`、Podfile・Podfile.lock・Pods/・.symlinks/ の削除、`Pods/Target Support Files` を参照する `#include` 行の削除。Pre-action（Run Prepare Flutter Framework Script）と `FlutterGeneratedPluginSwiftPackage` の確認、Minimum Deployments → `flutter build ios --config-only` の記述もある。どれも practitioner の記述どおり。
  - **docs にはプラグインを一覧で出す警告の記述はない**（"Flutter falls back to CocoaPods if any of your project dependencies do not support Swift Package Manager." のみ）。
- **CocoaPods の 12/2 read-only**
  - ブログの投稿（raw）は "December 2nd 2026: I will switch trunk to not accept new Podspecs permanently." で、日付は変わっていない。最新コミットは 7185b3b（11/2 "Update dates"）。
  - "Making the switch will not break builds" / "This will keep all existing builds working" / "no new versions or pods will be added to trunk" も確認した。
  - **同じ投稿に "These dates are not set in stone." とある。** 両担当とも触れていない。
  - CocoaPods/Specs の master は、上位 15 件がすべて "Commits on Dec 1, 2026" で、12/2 付けのコミットはまだない。read-only になったかは、一次情報では**確認できない**。

### 誤り・誇張の指摘

1. **flutterfire #18315 は、デモ用の「非対応プラグインの実例」として不適切（重大）。**
   - この issue は Closed で、ラベルは "resolution: invalid"。メンテナは "The FlutterFire plugins mentioned already include SPM support." と書いている。原因は Flutter 側とされ、flutter/flutter#162196 に移された。
   - つまり、firebase_crashlytics / firebase_analytics が一覧に出たのは、プラグインが非対応だったからではない可能性が高い。
   - practitioner の「**現在も非対応かは未確認**」は、確認すればわかることを確認していない。この例をスライドに出すと、誤った情報を広めることになる。
   - 根拠 URL から外すか、「誤検知の例」として扱うこと。
2. **flutter/flutter#162196 は、むしろ「落とし穴」の一次情報として使える。**
   - タイトルは "[SwiftPM] Xcode build does not update the generated package's supported platforms"。Open で、11/30 に #162072 の重複とされた。
   - Minimum Deployments を上げても、生成された Package.swift に反映されない。回避策は `flutter build ios --config-only`。
   - P1 の 3 パート目「最低 OS を上げたら `--config-only`」の裏付けになる。こちらを根拠に入れる。
3. **タイトルと概要の「今日 12/2 に受け付けなくなる」「read-only になった日」は、断定しすぎ。** 投稿自体が "not set in stone" と書いている。Specs にも、切り替えを示す痕跡はまだない。タイトルは「CocoaPods trunk の read-only 化（12/2 予定）に備える」くらいにする。
4. **docs の引用が違う。** practitioner は「docs は無効化を "generally discouraged" としている」と書いたが、docs の原文は "In general, don't do this."。スライドに引用符付きで書くなら、原文に合わせる。
5. **新しさ 4 は過大。**
   - 移行手順の中身は、3.44（2026 年 5 月ごろ。flutterfire #18315 が 2026-05-26 に 3.44.0 で起票されていることから推測）以来のもの。
   - 新しいのは read-only の日付だけで、それも未確認。3 が妥当。
6. **実務への効き 4 は過大。**
   - 対象は「Flutter で iOS / macOS アプリをビルドする人」で、参加者（モバイル / Web / インフラ混在）の半数以上にはならない。
   - TOP2（Flutter 3.50）の実務への効き 4 は「Flutter の全員」が対象だった。本候補はその一部なので 3。
   - 社内アプリに Podfile が残っていることが確認できれば、モバイル担当には強く効く。ただし、それでも半数以上にはならない。
7. **デモ映え 3 は妥当か、やや甘い。**
   - Mac と Xcode が必要。
   - 現在 SwiftPM に非対応のプラグインを、一次情報で 1 つも特定できていない。
   - 警告が出るコマンドも特定できていない。

### デモ条件の妥当性と、直し方

- 「非対応プラグインの一覧の警告」を見せ場にする案は、成立が不確か（上記 1・7）。
- **代わりに「Podfile 削除の勧め」（`_printRemoveCocoapodIntegrationMessage`）を見せ場にする。**
  - 3.44 より前に作られ、Podfile が残っていて、全プラグインが SwiftPM 対応のアプリを用意する。
  - その状態でビルドすると「All plugins found for ios are Swift Packages, but your project still has CocoaPods integration」が出るはず（推測。出るコマンドはリハーサルで特定する）。
  - そこから docs の手順で Podfile を外す。
  - これは社内アプリの実際の移行手順そのものなので、持ち帰れるものも大きい。
- 準備に 30 分以内という見込みは、Mac と Podfile 入りの古いサンプルがある前提でのみ成り立つ（推測）。

### Flutter 3.50 枠（TOP2）との重複

- 内容は重複しない（TOP2 は material_ui / cupertino_ui と Android のビルド修正。本候補は iOS の依存管理）。
- backlog の「CocoaPods は同じ枠に入れない」とも矛盾しない。
- ただし、次の 2 点に注意する。
  - P1 は「3.50.1 に上げてから移行する」を前提にしている。TOP2 と同じ回に出すなら、TOP2 → P1 の順にする。
  - 1 回の勉強会に Flutter の枠が 2 つあると、参加者が偏る。同じ回に並べるのは避けたほうがよい（推奨）。

### 推奨点

- 新しさ 3 / 実務への効き 3 / 15 分 4 / デモ映え 3 = **13（保留）**
- 次の 2 つを満たせば、デモ映え 4 で **14**
  - (a) 社内の Flutter アプリに Podfile が残っている
  - (b) Podfile 削除の勧めが出るコマンドをリハーサルで特定できる
- 旧エントリ（14）より下がるが、旧エントリの点は「12/2 の直前」という新しさに支えられていた。その根拠は今日で切れる。

---

## 3. 既出候補の更新

### 3a. TOP1 `/code-review`: 2.1.334 のフォルダ単位の REVIEW.md 対応

- **changelog の原文**: "Added folder-level REVIEW.md support to `/code-review`: local reviews also follow REVIEW.md files in folders above a committed change"
- **docs は 2 ページとも古いまま**（今日取得して確認）
  - code-review-local.md: "the review follows your `CLAUDE.md` ... It doesn't read `REVIEW.md`."
  - code-review-customize.md: "The `/code-review` command ... reads your `CLAUDE.md` files and not `REVIEW.md`."
  - 食い違いは確かに広がっている。両担当の指摘は正しい。
- **誤り・誇張の指摘**
  - practitioner の「変更があったファイルより上の階層にある REVIEW.md に従う」は、原文の **"committed change"** を落としている。コミット前の作業ツリーの変更に、フォルダ単位の REVIEW.md が効くかどうかは原文からはわからない。スライドやメモで「変更」と一般化しないこと。
  - trend-scout の「VS Code で `/code-review` の指摘が 1 件 1 行・ファイルリンク付き」について。原文は "`/code-review` findings get a row each with a file link"（new look のみ）。「1 行」ではなく「1 件ずつ行（row）になる」。誇張というほどではないが、表現を直すこと。
- **採点への影響: なし（18 のまま）。**
  - 版ごとに挙動が 3 通りある（2.1.332 は読まない、2.1.333 は default branch のルート、2.1.334 はコミット済みの変更より上のフォルダ）。docs も食い違っている。発表で説明すれば「15 分」に響く。
  - そこで、**発表では REVIEW.md に触れず、「ルールは CLAUDE.md に書く」の 1 行で済ませる**ことを条件に、15 分は 4 のまま据え置く。
  - デモの版の固定（2.1.332、または 2.1.334 以上でどの階層にも REVIEW.md がないことを確認）は前回の条件のまま。
  - VS Code で表示が良くなった点は、デモ映え 5 をさらに上げるものではない（上限が 5）。

### 3b. VS Code 拡張（次点）

- 2.1.334 の各項目は、changelog の原文で確認した。
  - Mermaid
  - "Review Session Changes"
  - キュー中のメッセージの Remove / Edit / Send now
  - Try again
  - Quote / Side question
  - "Turn off new look…"
  - 許可カードの理由表示
- **new look が既定かどうかは、changelog に記述がない**（確認した）。trend-scout の「既定 ON の環境がある、と推測」は推測として扱うのが妥当。
- **採点への影響: なし（16 のまま）。**
  - どれも new look 限定で、本題（Fix with Claude Code / Resolve Merge Conflicts）とは別の機能。
  - 足すなら 1 枚まで。たくさん足すと、15 分が下がる。

### 3c. TOP3 許可確認: `Cd(...)` deny の誤警告の修正

- **原文**: "Fixed a false "matches no known tool" warning for `Cd(...)` deny rules (anthropics/claude-code#104546)"
- 次の項目も原文で確認した。
  - managed `PostToolUse` hooks の変更（"when a tool can't use a rewrite, Claude gets an error that says so"）
  - VS Code の許可カードの改善
- managed `extraKnownMarketplaces` の自動更新は、2.1.334 にも**見当たらない**（changelog の先頭 10 万字の範囲で確認）。
- **採点への影響: なし（16 のまま）。**
- **デモへの注意**: TOP3 のデモは「`/permissions` に誤った deny ルールを入れて、拒否と理由の表示を見せる」。誤ったルールの例に `Cd(...)` を使うと、2.1.334 以上では警告が出なくなる。例は別のものにすること（推奨）。

### その他（両担当の周知向けの項目）

- 原文で確認したもの: auto-compact が約 400K になる（rolling out）、Git providers 設定（既定 OFF）、Code Mode の "Agent stalled" の修正、macOS sandbox の git と社内 CA の修正。どれも記述どおり。勉強会ネタにしない判断も妥当。
- Dart 3.14.2、Node.js、Next.js などの記述は、今回の critic では確認していない（レビュー対象外）。

---

## 取得できなかった URL / 試していない URL

- 今回の critic の取得で失敗したものはない。
- 部分取得: https://code.claude.com/docs/en/changelog （先頭 10 万字。2.1.334 の項目はすべてこの範囲に入っていた）
- 試していない
  - https://flutter.dev/blog/saying-goodbye-to-cocoapods-swift-package-manager-is-soon-the-default-in-flutter （practitioner で ENOTFOUND）
  - blog.cocoapods.org（代わりに GitHub のブログリポジトリを使った）

## 参照した一次情報 URL

- https://code.claude.com/docs/en/changelog
- https://code.claude.com/docs/en/routines.md
- https://code.claude.com/docs/en/web-scheduled-tasks.md （routines.md と同じ本文）
- https://code.claude.com/docs/en/scheduled-tasks.md
- https://code.claude.com/docs/en/code-review-local.md
- https://code.claude.com/docs/en/code-review-customize.md
- https://raw.githubusercontent.com/flutter/flutter/stable/packages/flutter_tools/lib/src/macos/darwin_dependency_management.dart
- https://raw.githubusercontent.com/flutter/website/main/sites/docs/src/content/packages-and-plugins/swift-package-manager/for-app-developers.md
- https://raw.githubusercontent.com/CocoaPods/blog.cocoapods.org/master/_posts/2024-11-30-CocoaPods-Specs-Repo.markdown
- https://github.com/CocoaPods/blog.cocoapods.org/commits/master
- https://github.com/CocoaPods/Specs/commits/master
- https://github.com/firebase/flutterfire/issues/18315 （二次的な根拠。結論は "resolution: invalid"）
- https://github.com/flutter/flutter/issues/162196
