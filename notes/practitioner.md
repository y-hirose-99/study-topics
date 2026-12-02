# practitioner メモ 2026-12-02（JST）

- 対象: reports/2026-12-01.md（12/1 朝）以降
- 結論: 新規は 1 件（P2）。P1 は backlog 既出「CocoaPods trunk read-only と Flutter の SwiftPM 対応」の**組み直し案**（新規扱いではない）。
- Gemini / Google Workspace、GitHub 本体、Backlog 本体は一次情報が取得できず「新規なし」（末尾参照）。gh / GitHub MCP Server / Backlog MCP Server は前回から新リリースなし（gh v2.106.0、GitHub MCP v2.3.0、Backlog MCP v0.24.0 のまま）。

---

## P1（組み直し）Flutter アプリの SwiftPM 移行（実務手順）: CocoaPods trunk が read-only になった日にやること

- **概要**: CocoaPods trunk は今日 12/2 に新しい Podspec を受け付けなくなる（CocoaPods 公式ブログの記事。commit 7185b3b でも日付は 12/2 のまま）。「既存のビルドは壊れない」が、「trunk 経由の依存は今後更新されない」。Flutter は 3.44 から SwiftPM が既定で、SwiftPM 非対応のプラグインがあると、その依存だけ CocoaPods にフォールバックする。15 分で扱う範囲は 3 つ。手持ちアプリの「どのプラグインがまだ CocoaPods か」を確認すること、Podfile を外す手順、戻し方。
- **参加者が持ち帰れるもの**: 自分の iOS / macOS アプリで、CocoaPods 依存が残っているかを確かめる方法と、Podfile を外すまでのチェックリスト。
- **15 分構成案**:
  1. （3 分）12/2 で何が変わり、何が変わらないか。新規 Pod と新バージョンは公開されなくなるが、既存のビルドは動く。Flutter は 3.44 から SwiftPM が既定。「今日ビルドが壊れる」とは言わない
  2. （7 分）デモ: プラグインを入れたサンプルアプリで iOS ビルドを実行する
     - SwiftPM 非対応のプラグインがあると、flutter_tools が `The following plugins do not support Swift Package Manager for ios:` に続けてプラグイン名を一覧で出す。続けて `This will become an error in a future version of Flutter.` と出る
     - 全プラグインが SwiftPM 対応なら、Podfile を外すよう勧める別のメッセージが出る（ビルド時間が短くなる、という趣旨）
     - docs の手順で外す: `pod deintegrate` → `ios/Podfile`・`Podfile.lock`・`Pods/`・`.symlinks/` を削除 → `ios/Flutter/{Debug,Release}.xcconfig` から Pods を読む `#include` 行を消す → `flutter clean && flutter pub get && flutter run`
     - Xcode で確認する: Pre-action に「Run Prepare Flutter Framework Script」があり、`FlutterGeneratedPluginSwiftPackage` が target の依存に入っている
  3. （5 分）落とし穴と戻し方
     - プラグインが要求する最低 OS が高い場合は、Xcode の Minimum Deployments を上げてから `flutter build ios --config-only` を実行する
     - Podfile を手で書き換えている場合（Flutter プラグイン以外の Pod を入れているなど）は、その分を先に移しておく
     - 一時的な無効化には 2 通りある。`pubspec.yaml` の `flutter: config: enable-swift-package-manager: false` はプロジェクトの全員に効く。`flutter config --no-enable-swift-package-manager` はそのユーザーだけに効く。docs は無効化を "generally discouraged" としている
     - 3.44.x / 3.47.x で SwiftPM 周りの修正が多い（並行ビルドでのクラッシュ、リモート依存のダウンロード失敗など）。3.50.1 に上げてから移行する
- **デモ可否**: 可。ただし条件が 3 つある。
  - macOS と Xcode が必要
  - 一覧の警告を見せるには、SwiftPM 非対応のプラグインを 1 つ用意する必要がある。flutterfire の issue #18315（2026-05、Flutter 3.44.0）では、`firebase_crashlytics` と `firebase_analytics` が一覧に出ていた。**現在も非対応かは未確認**。リハーサルで差し替えが要るかもしれない
  - 警告が `flutter build ios --config-only` でも出るか、`flutter run` / `flutter build ios` が必要かは、ソースからは特定できなかった（推測では、ビルド系コマンドなら出る）
  - 準備は 30 分以内に収まると見込む（推測。Mac とプラグイン入りのサンプルがある前提）
- **backlog 上の扱いの提案**:
  - backlog メモの「フォールバック一覧化コマンドは docs になく、デモは手作業」は修正が必要。一覧を出すコマンドはないが、ビルド時に flutter_tools が自動で一覧の警告を出す（flutter_tools のソースで確認）。この警告がデモの見せ場になる。
  - Flutter 3.50 の枠（TOP2）とは分けて単独の枠にする。「CocoaPods は同じ枠に入れない」という既存の条件と矛盾しない。
  - 社内アプリが既に SwiftPM 化済みで警告も出ないなら、効きは小さい。却下でよい。
- **自己採点（参考）**: 新しさ 4（read-only の当日。ただし SwiftPM の既定化は 3.44 で数か月前）/ 実務への効き 4（Flutter の iOS ビルドを持つ人。社内アプリに CocoaPods 依存が残っていれば）/ 15 分 4 / デモ 3（Mac 必須、非対応プラグインの用意が未確認）= 15
- **根拠 URL**:
  - https://raw.githubusercontent.com/flutter/website/main/sites/docs/src/content/packages-and-plugins/swift-package-manager/for-app-developers.md （3.44 から既定、移行・削除・無効化の手順、"registry becomes read-only on December 2, 2026"）
  - https://raw.githubusercontent.com/flutter/flutter/stable/packages/flutter_tools/lib/src/macos/darwin_dependency_management.dart （`_printCocoapodOnlyPluginsWarning` と、Podfile 削除を勧める `_printRemoveCocoapodIntegrationMessage`）
  - https://raw.githubusercontent.com/CocoaPods/blog.cocoapods.org/master/_posts/2024-11-30-CocoaPods-Specs-Repo.markdown （"This will keep all existing builds working"、12/2 に permanently 停止）
  - https://github.com/CocoaPods/blog.cocoapods.org/commit/7185b3b （日付更新。12/2 は不変）
  - https://raw.githubusercontent.com/flutter/flutter/stable/CHANGELOG.md （3.44.2 / 3.44.3 / 3.47.1 / 3.47.2 / 3.47.4 の SwiftPM 関連の修正）
  - https://github.com/firebase/flutterfire/issues/18315 （警告の実例。二次的な根拠）

## P2（新規）cloud scheduled task で「毎朝の定型作業」と「PR が来たら一次チェック」を Claude に任せる

- **概要**: cloud scheduled task（旧 routines）は、プロンプトとリポジトリとコネクタをまとめて保存し、Anthropic のクラウドで無人実行する仕組み。トリガーは 3 種類ある（スケジュール、API、GitHub イベント）。2.1.334（12/1）で次の 3 点が変わった。
  - 新規作成ダイアログで頻度に One-time（1 回だけ）と Custom（cron）を選べるようになった
  - タスク一覧で「前回の実行が失敗した / 実行されなかった / 入力待ち」が見えるようになった
  - GitHub イベントの追加が失敗しにくくなった
  - Team プランで使える。PC を閉じていても動く。
- **参加者が持ち帰れるもの**: 「毎朝 9:07 に前日のマージ済み PR を要約する」「draft 以外の PR が開いたらチェックリストで一次レビューする」タスクを、自分のアカウントで 1 本作る手順。
- **15 分構成案**:
  1. （4 分）3 つの選択肢の違い: `/loop`（セッション中のみ）・Desktop scheduled tasks（自分のマシン上）・cloud scheduled task（クラウド上）。cloud のタスクは**個人アカウントに属し、チームでは共有されない**。commit や PR は自分の GitHub ユーザー名で作られる。使用量も自分の枠を消費する
  2. （7 分）デモ: claude.ai/code/routines → New task。プロンプトを書き、Repository と Environment を選び、Connectors で不要なものを外す。Run now で実行し、History から実行結果のセッションを開く
     - 時間があれば、CLI で `/schedule tomorrow at 9am, summarize yesterday's merged PRs` を実行し、1 回限りのタスクを作る
  3. （4 分）実務の注意点
     - 正時ちょうどは数分遅れることがある（9:07 のように少しずらす）
     - cron は 5 フィールドだと UTC。1 時間に 1 回より細かい間隔は拒否される
     - GitHub トリガーには Claude GitHub App が必要で、1 時間あたりの上限がある
     - PR フィルタの `matches regex` はフィールド全体に一致させる。部分一致にしたいなら `.*hotfix.*` と書く
     - 実行は auto mode で始まる
     - Status が Succeeded でも、指示した仕事を完了したとは限らない。結果はトランスクリプトで確認する
     - Default 環境は Limited ネットワーク。許可リスト外のホストは 403 / ENOTFOUND になる
- **前提（要確認）**:
  - Team では、Owner が Organization settings > Capabilities > Remote sessions の scheduled tasks のトグルを ON にしている必要がある
  - この勉強会ネタ調査自体が cloud scheduled task で動いているので、社内では ON になっている可能性が高い（推測）
  - research preview であり、仕様が変わる可能性がある
- **重複の確認**:
  - TOP1（`/code-review` + `/loop`）は「セッション内の `/loop`」の話で、用語として「cloud scheduled task と混同しない」としている。本候補はその cloud 側を正面から扱うので重複しない
  - ただし、同じ回に両方を出すなら、P2 の 1 パート目で 3 つの違いを整理する役を担わせる
  - 新しい Projects（保留）とは別機能。Projects 内で実行した場合だけ、スレッドの扱いが変わる
- **デモ可否**: 可。ブラウザだけでできる。Run now の結果が出るまで数分かかる可能性があるので、事前に 1 回実行した History も用意しておく。
- **自己採点（参考）**: 新しさ 3（機能自体は前から。One-time / Custom の UI と状態表示は 12/1）/ 実務への効き 4（GitHub で PR を出す人ほぼ全員。ただし個人単位）/ 15 分 4 / デモ 4 = 15
- **根拠 URL**:
  - https://code.claude.com/docs/en/changelog （2.1.334、2026-12-01: "Added One-time and Custom to the frequency menu in the New scheduled task dialog"、scheduled task の状態表示、GitHub イベント追加の改善）
  - https://code.claude.com/docs/en/web-scheduled-tasks.md （トリガー、cron の UTC 規則と 1 時間の下限、GitHub フィルタ、Team の Owner トグル、個人所有、auto mode）
  - 注: docs は「Custom は作成後の edit dialog で選ぶ」と書いており、2.1.334 の changelog（新規作成ダイアログでも選べる）と食い違っている。docs の更新が追いついていない可能性がある（推測）。スライドでは「作成時か編集時に Custom を選ぶ」と書けば両方に合う

---

## 既出の更新（短く）

- **`/code-review` + `/loop`（TOP1）**: 2.1.334（12/1）で、REVIEW.md に**フォルダ単位**の対応が入った。ローカルのレビューでも、変更があったファイルより上の階層にある REVIEW.md に従う。一方、docs の code-review-local.md は今日の時点でも "It doesn't read `REVIEW.md`" のままで、食い違いが広がっている。デモの版を 2.1.332 に固定する案のほうが安全度が上がった。2.1.333 以上でデモするなら、デモ用リポジトリのどの階層にも REVIEW.md が無いことを確認する。
- **VS Code 拡張「Fix with Claude Code」「Resolve Merge Conflicts」（次点）**: 2.1.334 で、chat ヘッダーに変更行数が表示され、「Review Session Changes」コマンドでセッション中に Claude が編集したファイルを 1 つの diff タブで開けるようになった。返答内の Mermaid 図の表示と、エディタタブで開くボタンも追加された。どちらも new look のみ。デモの締めに 1 分で足せる。点への影響は小さい（推測）。
- **許可確認との付き合い方（TOP3）**: 2.1.334 で、`Cd(...)` の deny ルールに出ていた誤った "matches no known tool" 警告が直った。VS Code の new look では、コマンドの許可カードに「なぜ確認できないか / 注意が必要か」が表示されるようになった。どちらも補足程度。
- **CocoaPods（次点）**: 上記 P1 のとおり、「SwiftPM 移行（実務手順）」への組み直しを提案する。12/2 の日付は不変。
- **その他、社内周知向け（勉強会ネタではない）**:
  - 2.1.334 で、macOS の sandbox 内の git が、keychain や `NODE_EXTRA_CA_CERTS` で信頼させた社内 CA で証明書エラーになる問題が直った。社内プロキシ環境の人向け。
  - 2.1.334 で、1M コンテキストのモデルの auto-compact の既定が約 400K に変わった（段階的に展開中。`-p` と SDK も対象）。長いセッションで以前より早く compact される可能性がある。`/config` の Auto-compact window で確認・変更できる。却下済みの「`/usage` 改善と idle compaction」と近いので、候補にはしない。
  - 2.1.334 の [Claude Code on the web] で、Owner が、組織にリンクできる GitHub の org と個人アカウントを制限できる「Git providers」設定が追加された（既定は OFF）。Owner 向け。

## 新規なし（確認した範囲）

- Claude（support リリースノート）: 12/1 は Apple Watch 対応と monthly recap の時間表示だけで、実務ネタにならない。11/30 の Projects は既出。
- gh（v2.106.0 のまま）、GitHub MCP Server（v2.3.0 のまま）、Backlog MCP Server（v0.24.0 のまま）: 新リリースなし。
- Flutter stable は 3.50.1 のまま（CHANGELOG 先頭）。

## 取得できなかった URL

- https://flutter.dev/blog/saying-goodbye-to-cocoapods-swift-package-manager-is-soon-the-default-in-flutter — ENOTFOUND（許可リスト外と推測）。「3.44 から警告で一覧を出す」はこの記事の検索要約でしか見ていない。代わりに flutter_tools のソースで警告文を確認した
- 前回までに ENOTFOUND で今回は試していないもの: github.blog/changelog、docs.github.com、docs.cloud.google.com、blog.cocoapods.org、nulab.com / developer.nulab.com、modelcontextprotocol.io、Google Workspace 系（workspaceupdates.googleblog.com / workspace.google.com / support.google.com）
  - Gemini / Workspace の 12 月の更新は、検索でも見つからなかった（インデックス前の可能性がある）
- 部分取得: https://code.claude.com/docs/en/changelog（先頭 10 万字。2.1.334 は全項目がこの範囲に入っていた）、https://raw.githubusercontent.com/flutter/flutter/stable/CHANGELOG.md（先頭 10 万字）
