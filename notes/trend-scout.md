# trend-scout 調査メモ 2026-12-11（JST）

- 対象期間: 前回レポート（reports/2026-12-10.md、12/10 朝 JST）以降、おおむね 12/10〜12/11
- 結論: **新規候補 2 件**（VS Code でターミナル出力と開いているタブを Claude が読む、Claude Duet の Team 提供）。ほかに既出候補の更新が多数（Claude Code 2.1.345、Flutter 3.50.3、gh v2.107.0、Backlog MCP v0.24.3）。
- 重複確認: backlog.md の候補・却下欄・過去テーマと照合済み。Claude Tag in Slack（2.1.345 で GA と再掲）は 12/9 に却下済みなので出さない。`/workflows` の再開（`p` キー）は dynamic workflows 自体が v2.1.154 からある既存機能の小改善なので候補にしない。

---

## 新規候補

### 1. VS Code で「ビルドがなぜ落ちた？」をコピペなしで聞く: Claude がターミナルのコマンドと出力・開いているタブを読む（2.1.345）

- **概要**: Claude Code 2.1.345（GitHub Releases 2026-12-10T22:04:55Z）の VS Code 拡張に、統合ターミナルで最近実行したコマンド（終了コードと出力の末尾）と、開いているタブ（パス・表示中の行・未保存の有無）を Claude が調べるツールが入った。ツール名は `mcp__claude-vscode__getTerminalCommands` と `mcp__claude-vscode__getOpenEditors` で、permission rule の `ask` / `deny` で個別に止められる。
- **なぜ今話す価値があるか**: 「エラー出力を貼る」手間が消える日常的な改善で、VS Code の chat panel を使う人がすぐ試せ、同時に「ターミナルの中身が Claude に渡る」設定上の注意も周知できるため。
- **15 分の骨子（案）**: (1) 何が読まれるか（2 ツールの中身、chat panel のみ） (2) デモ: 統合ターミナルで失敗するビルド / テストを実行 → 「なぜ落ちた？」と聞く → Manual mode で「Allow reading this terminal text?」の確認画面に渡るテキストが出るのを見せる (3) 止め方: `ask` / `deny` ルールの例（docs の JSON をそのまま）と、Auto / Plan / Bypass では聞かれないことがある点
- **注意点**:
  - docs（vs-code-guide.md）は「Requires extension version 2.1.339 or later」と書いているが、changelog は 2.1.345 で「Added」としている。**食い違い。デモは 2.1.345 以上で行う**のが安全。
  - docs の警告: ターミナルの出力には秘密情報が入り得る。拡張は「それらしい秘密」をマスクするが漏れがある。**`Read` の deny ルール、`Read` ツールの hook、sandbox はターミナルのテキストを絞らない**。VS Code の新規会話は v2.1.283 以降 auto mode で始まるので、何もしなければ確認なしで読まれることがある（docs の記述からの読み。Read deny がある場合は聞く）。
  - 次点候補「VS Code 拡張 Fix with Claude Code / Resolve Merge Conflicts」と同じ VS Code 枠。統合して「VS Code 拡張の最近の便利機能」にするか、本件を主軸に組み替えるかはリード判断。TOP3「許可確認との付き合い方」にも「ターミナル出力は Read deny で隠れない」の 1 行を足せる。
  - Flutter のモバイル勢が Android Studio 中心なら実務は下がる（社内のエディタ比率は未確認）。
- **仮採点**: 新しさ 5 / 実務 3 / 15分 4 / デモ 4 = **16**
  - 実務 3: chat panel を使う VS Code ユーザー限定（ターミナルの CLI や他エディタには無関係）。デモ 4: 失敗するコマンドを 1 つ用意するだけで再現できるが、マスクの挙動など予測しにくい部分がある。
- **根拠 URL**:
  - https://github.com/anthropics/claude-code/releases.atom （v2.1.345 の本文、[VSCode] Added tools that let Claude see your recent terminal commands...）
  - https://code.claude.com/docs/en/changelog （先頭が 2.1.345、December 10, 2026）
  - https://code.claude.com/docs/en/vs-code-guide.md （"Let Claude read your terminal commands and open tabs" 節）

### 2. Claude Duet が Team プランへ（12/17 既定 ON）: Gmail / カレンダーを見て先回りで動く agent を社内でどう扱うか

- **概要**: 12/10 に Claude Duet（接続したメールやカレンダーなどを数時間おきに確認し、頼まれる前に仕事を拾う agent）が research preview を終え、Pro / Max / Ultra / **Team** で提供開始（waitlist なし、iOS / Android / Mac / web）。**Team では 2026-12-17 に自動で ON**。Owner が Organization settings > Products > Claude Duet で「Enable now」か「Keep disabled」を選べ、選ばなければ 12/17 に ON。接続例は Gmail / Google Calendar / Google Drive / Slack など。メール下書き保存やゲストなしの予定追加は確認なしで行い、メール送信や支払いなどは確認する設計。
- **なぜ今話す価値があるか**: 社内は Google Workspace + Claude Team で条件にそのまま当てはまり、1 週間後に既定 ON になるため、「何を勝手にやるか / 何は聞くか / どう止めるか」を全員が知っておく価値が高い。
- **15 分の骨子（案）**: (1) Duet とは何か（接続アプリを定期確認、提案と自動実行の境界、禁止操作） (2) デモ: 自分の Google Calendar / Gmail を接続して提案が出る様子（**数時間おきの確認なので事前に仕込んだ画面の録画が現実的**） (3) Owner 設定と個人での止め方（Pause all scheduled tasks、データ削除しても他のコネクタと memory は消えない）
- **注意点**:
  - **勉強会ネタより先に Owner への周知事項**（12/17 自動 ON）。backlog の Owner 確認事項（Explore、新しい Projects 12/17〜、Remote Control、Computer use 等）にまとめるのが本筋。Projects と同じ 12/17 なので一緒に聞ける。
  - network egress を OFF にしている組織、trusted devices を ON にしている組織は自動で ON にならない（support 記事）。社内の設定は未確認。
  - 課金国が UK / スイス / EEA の場合は対象外。日本は対象国一覧に含まれるかを本文で個別確認していない（153 か国とある、推測では含まれる）。
  - changelog 本文に「必ず先に聞くわけではない（例: ユーザーが予約したタスクは聞かずに実行し得る）」とある。「重要な操作は必ず確認する」と断定しない。
  - research preview の開始は 2026-10 下旬（二次情報のみ）。機能自体は約 2 か月前からある。
  - エンジニア向け技術ネタとしては弱い（業務メール・カレンダーの話で、開発作業には直結しない）。Google Workspace の社内ポリシー（外部アプリの OAuth 許可）次第で接続できない可能性がある（推測）。
- **仮採点**: 新しさ 5 / 実務 3 / 15分 4 / デモ 2 = **14**
  - デモ 2: Owner が有効化するか 12/17 を待つ必要があり、提案が出るまで時間がかかる。個人のメール・予定が画面に出るので録画加工が要る。
- **根拠 URL**:
  - https://claude.com/changelog/claude-duet-out-of-research-preview
  - https://support.claude.com/en/articles/17631495-get-started-with-claude-duet
  - （未取得、changelog からのリンク）https://claude.com/resources/articles/claude-duet-safety-privacy-and-security 、 https://claude.com/resources/articles/claude-duet-waitlist-lifted

---

## 候補にしなかったもの（12/10〜12/11 の一次情報）

- gh v2.107.0（2026-12-10T22:13:49Z）: `gh pr review --attach` で画像・動画を添付（#15238）、SHA-256 リポジトリの public preview（#15235）、`gh pr diff --exclude` の区切り修正、auth のトークン更新前チェック。単独では 15 分にならない（参考 4/2/2/3 = 11）。`--attach` は「PR レビューにスクショを貼る」小ネタとして他枠の 1 行なら可
- Claude Code 2.1.345 の `/workflows` で失敗・停止した workflow を `p` で再開: dynamic workflows は v2.1.154 からある既存機能、小改善
- 2.1.345 の plan mode 変更（Explore / Plan agent を Claude が判断、plan mode は方針不明時のみ提案）、`/release-notes` → `/changelog` 改名、質問後の残りアクション破棄: 単独ネタにならない。勉強会の冒頭 1 枚程度
- 2.1.345 の Workforce Identity（Vertex AI）/ Entra ID ログイン: Enterprise Admin Console 管理の組織向けで Team 対象外
- Claude Tag in Slack GA（2.1.345 changelog に再掲）: 12/9 却下済み（社内に Slack なし）
- Web フロントエンド（React / TypeScript / Vite / Angular）と Gemini CLI: 検索では 12/10〜12/11 の一次情報に当たらず。Gemini CLI v0.72.0（12/2）は第三者トラッカーのみで未確認

## 既出候補への更新

- **Claude Code**: **2.1.345**（GitHub Releases 2026-12-10T22:04:55Z、docs changelog も 12/10 で先頭）。2.1.342〜2.1.344 は changelog に存在しない（番号飛び）。
  - **TOP1 `/code-review`**: 「ブランチやコミットが checkout されていないと、読み取りのたびに許可を求める」不具合が修正。scheduled task 内のサブエージェントがタスク全体を受け取ってしまう不具合（#115578）修正。デモは 2.1.332 固定方針なので影響なし。最新版でやる場合のみ関係
  - **TOP3 許可確認**: (a) auto mode では skill / command / agent に付いた hook の「承認」を無視（settings と plugin の hook は引き続き承認可）。(b) auto mode で sandbox 内の Bash も通常どおり審査され、`sandbox.autoAllowBashIfSandboxed` では承認されなくなった、`Bash` 全体への ask ルールも効く。(c) managed settings に `permissions.webFetchAllowRulesSkipAsk`、`sandbox.allowManagedExcludedCommandsOnly` 追加。(d) managed `sandbox` 設定の不正値が無視されず起動停止し得る（breaking、`claude doctor` で確認）。(e) **新規候補 1 のターミナル読み取りは `Read` deny / sandbox で隠れない**ので、構成 1 の sandbox の 1 枚に 1 行足せる。`PreSkillShellCommand` は settings の hook なので (a) の対象外と読める（推測）
  - **VS Code 拡張 Fix / Resolve（次点）**: 許可確認の下にメッセージを打った後 Enter 2 回で承認されてしまう不具合、許可確認が自動で閉じたときにフォーカスを奪う不具合を修正 → デモは 2.1.345 以上推奨。新規候補 1 と統合を検討
  - **cloud scheduled task**: One-time / Run now / API 起点の実行が起動時の一時的な問題で失敗せず再試行されるようになった。scheduled task 内サブエージェントの不具合（#115578）修正
  - **Remote Control**: cloud / Remote Control セッションが許可確認で永遠に待つ・モデル切替無視・permission mode 置き換えの不具合修正、時計が進んだ PC で 1 回拒否されると終了する不具合修正、claude.ai/code のモデルメニューに Fast mode スイッチ（2.1.340 以上）
  - **plugin 配布**: Claude Code を一度も開いていない PC で公式 plugin の `claude plugin install` が失敗する不具合、marketplace が読めないとき改名で uninstall される不具合を修正。Bitbucket の SSH 移行対応
  - **その他周知向け**: Node.js 18 / 20 で `npm install` すると 6 月の 2.1.197 が入っていた不具合を修正（バージョン未固定で古い版を使っている人がいる可能性）。Windows で日本語のコマンド出力が文字化けする不具合を修正
- **Flutter（TOP2）**: **stable 3.50.3**（releases_linux.json の release_date 2026-12-10T23:52:27Z、Dart 3.14.3）。beta は 3.51.0-0.3.pre（12/2）のまま。3.50.3 の修正: Android ビルド失敗時に Gradle `distributionUrl` にハイフンがあると Java/Gradle 非互換と誤報告（#197706）、`OverlayPortal` 系（Material `Slider` 等）を push したルート / dialog で使うと Windows / macOS / iOS のアクセシビリティツリーが固まる（#190357）、Android Impeller の `toImageSync` / `Picture.toImage` 関連（#197137 / #196980）、Windows で `flutter test` が `PathExistsException` で落ちる（#195905）、iOS 27+ の VoiceOver スワイプ（#192774）など。gen-l10n 関連の修正はなし → **TOP2 のデモ構成（3.50.1 で ja 失敗 → 3.50.2 で直る）はそのまま使えるが、結論を「3.50.3 以上」に更新**するのが自然。3.50.2 との差を 1 行入れるかはリード判断
- **gh CLI**: v2.107.0（12/10）。`gh event listen` はリリースノートに言及なし（preview のままと推測）
- **GitHub MCP Server**: v2.3.0（11/24）のまま
- **Backlog MCP Server**: v0.24.3（2026-12-10T03:12:38Z）。依存更新と MCPB manifest をリリースに同期（#313）のみ。利用者側の機能変化なし（推測）
- **actions/runner-images**: Announcement の最新は #15456（12/3）のまま
- **Owner 確認事項（Computer use 行ほか）**: **Claude Duet の Team 自動 ON（12/17）**を追加。新しい Projects と同日なので一緒に確認

## 取得できなかった URL

- https://workspaceupdates.googleblog.com/ （ENOTFOUND。Workspace / Gemini の更新は今回も未確認。セッションのネットワーク許可に追加が必要）
- https://github.blog/changelog/ （ENOTFOUND。GitHub の 12/10〜12/11 の changelog は未確認。同上）
- https://docs.cloud.google.com/release-notes （前回 ENOTFOUND のため今回は再試行せず。GCP は未確認）
- https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md （本文が取れずナビゲーションのみ。releases.atom と docs changelog で代替）
- https://support.claude.com/en/articles/12138966-release-notes （claude.com/changelog へ 302 リダイレクト。リダイレクト先で確認）

## 一部だけ確認したもの

- https://github.com/anthropics/claude-code/releases.atom （先頭 10 万字。v2.1.345 本文は全体を確認）
- https://code.claude.com/docs/en/changelog （先頭 10 万字。先頭が 2.1.345 で 2.1.342〜2.1.344 が無いことのみ確認）
- https://raw.githubusercontent.com/flutter/flutter/stable/CHANGELOG.md （先頭 10 万字。3.50.3 / 3.50.2 節は確認。WebFetch の要約は各項目を途中で切っており、原文の完全な文言は未確認）
- Claude Duet の対象国一覧に日本が含まれるかは本文で個別確認していない
