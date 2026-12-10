# practitioner 調査メモ（2026-12-10 JST 実行）

- 対象期間: reports/2026-12-09.md の後から今回まで（12/9〜12/10）
- 観点: 社内の実務で明日から試せるか。デモを 30 分で準備できるか。参加者の半数以上が触る技術か
- 結論: **新規 2 件、既出の更新は 7 件。**
  - Claude Code **2.1.341** が出ている。GitHub Releases の公開日時は「09 Dec 20:25」（タイムゾーンの表示なし。UTC なら JST 12/10 05:25 だが推測）。GitHub の CHANGELOG.md には載っているが、code.claude.com/docs/en/changelog の先頭は 2.1.340 のまま（今回の取得時点）。sandboxing.md には「v2.1.341 or later」の注記がすでに入っている
  - claude.com/changelog の 12/9 の項目のうち、Team の参加者に直接効くのは「Explore（beta）」だけ。12/10 付けの項目はない
  - Flutter（stable 3.50.2 / beta 3.51.0-0.3.pre）、gh（v2.106.1）、Backlog MCP Server（v0.24.2）、GitHub MCP Server（2.3.0）は前回から変化なし
- 注意: 2.1.341 の changelog の引用は WebFetch の要約経由。2 回取得して言い回しが少し違ったので、「原文どおり」とはせず要旨として書く。スライドに載せる前に原文を確認すること

---

## 新規候補

### 1. Claude の Explore（beta）で、同僚が作った artifact を探して「自分用に作り直す」

- **概要**: 12/9 に Explore（beta）が Team / Enterprise 向けに公開された（web と desktop）。社内で共有された artifact（ダッシュボードや計算ツールなど）を claude.ai/explore で探し、そのまま使うか、「Make your own」で自分用の非公開コピーを作って Claude に手直しさせる。**Team では既定で ON**（Enterprise は既定 OFF）。
- **参加者が持ち帰れるもの**: 自分が作った artifact を「Show on Explore」で社内に出す手順と、他人の artifact を Make your own で手元に取り込んで直す手順。
- **15 分構成案**:
  1. （3 分）Explore とは何か。「Your org」に出るのは、組織全体・グループ・公開リンクで共有した artifact だけ。Explore は公開範囲もアクセス権も変えない
  2. （7 分）デモ: 自分の artifact を Share で「Show on Explore」ON にする → 別のメンバーの画面で見つける → Make your own で自分用コピーを作り、Claude に 1 か所直させる
  3. （5 分）気を付けること 3 つ: (a) Team の既定の掲載範囲は「All artifacts」なので、すでに組織に共有していた artifact も本人に通知なく並ぶ (b) Make your own したコピーには、元の artifact のファイルや、コピーした人が見られる保存データが含まれることがある (c) ラベルは artifact のタイトル・説明・本文の冒頭から生成され、保存データが入り得る
- **想定対象者**: Claude（Team）を使う全員。特に artifact で社内ツールを作っている人
- **前提・未確認**:
  - 使えるのは、Owner が Artifacts と Organization-wide sharing を ON にしている場合だけ（support 記事 18944548）。社内でこの 2 つが ON かは未確認
  - 社内に「組織に共有済みの artifact」がどれくらいあるかは不明。ほぼなければデモ用に 1 つ作る（30 分以内で可能、推測）
  - **勉強会とは別に、Owner への周知が必要**: 既定の掲載範囲「All artifacts」のままだと、組織共有済みの artifact が通知なく Explore に並ぶ。Owner は Organization settings > Artifacts で既定を「Only what members add」などに変えられる。Owner への確認事項（Computer use / Projects / Remote Control など）にまとめて聞くのがよい
  - Projects（保留中）とは別機能。束ねない
- **仮採点**: 新しさ 5 / 実務 3 / 15分 4 / デモ 4 = **16**
  - 実務を 3 にした理由: Claude は全員が使うが、artifact を業務で作って共有している人が半数以上かは不明
  - デモは Owner の設定が ON なら 4、OFF ならデモ不可で 1（その場合は合計 13）
- **根拠 URL**:
  - https://claude.com/changelog/explore-is-now-in-beta
  - https://support.claude.com/en/articles/18944548

### 2. Claude Code の sandbox を ON にして使う: 2.1.341 から SSH 鍵やクラウドの認証情報を既定で隠す

- **概要**: Claude Code の sandbox（macOS / Linux / WSL2。既定 OFF、`/sandbox` か `sandbox.enabled: true` で ON）は、2.1.341 から、sandbox 内で実行するコマンドに `~/.ssh`（`known_hosts` などを除く）、`~/.aws`、`~/.config/gcloud`、`~/.azure`、`~/.gnupg` などを既定で見せなくなった。必要な場所だけ `sandbox.filesystem.allowRead` で戻し、全部戻すなら `sandbox.credentials.preset: "none"`。
- **参加者が持ち帰れるもの**: 「`/sandbox` で ON → 認証情報が読めないことを確認 → 必要な場所だけ allowRead で戻す」という、自分の PC で 10 分で試せる手順。
- **15 分構成案**:
  1. （4 分）sandbox とは何か（Bash コマンドのファイル・ネットワークを OS レベルで制限する）。2.1.341 で隠れるようになった場所の一覧。**隠れるのは sandbox 内のコマンドだけ。Claude の Read ツール、sandbox 外での再実行、sandbox 外で動くものは今まで通り読める**（sandboxing.md に明記）
  2. （7 分）デモ: `/sandbox` で ON → Claude に `cat ~/.aws/config` などを Bash で実行させて読めないことを見せる → ユーザー設定に `"allowRead": ["~/.aws"]` を足して読めるようになることを見せる（実際の秘密ではなくダミーのファイルで）
  3. （4 分）実務での注意: `preset` と認証情報の場所への `allowRead` は、ユーザー設定・managed settings・`--settings` からしか効かない（リポジトリの `.claude/settings.json` に書いても効かない）。sandbox が使えない環境（ネイティブ Windows など）では既定で sandbox なしで動く。止めたいなら `sandbox.failIfUnavailable: true`
- **想定対象者**: Claude Code を使う全員。特に AWS / GCP の認証情報を手元に置いているインフラ担当
- **前提・未確認**:
  - **TOP3（許可確認との付き合い方）と重なる。** TOP3 の構成 1 には「Bash の deny / ask は security boundary ではない。強制したいなら sandbox」の 1 枚がある。本候補はその先の話だが、同じ回なら TOP3 の 1 枚に吸収するのが自然。単独で出すなら TOP3 とは別の回にする
  - sandbox 自体は以前からある機能。新しいのは認証情報を既定で隠す部分だけ。「sandbox が新しく出た」とは言わない
  - SSH 鍵が隠れるので、sandbox 内での SSH 経由の `git push` などが失敗するようになる可能性がある（推測。リハーサルで確認する）
  - 社内で sandbox を使っている人がどれだけいるかは不明。ネイティブ Windows の人は WSL2 が必要
- **仮採点**: 新しさ 4 / 実務 3 / 15分 4 / デモ 4 = **15**
  - 新しさを 5 にしない理由: 機能の土台は既存で、2.1.341 の変更は 1 点だけ
- **根拠 URL**:
  - https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md （2.1.341 の節）
  - https://code.claude.com/docs/en/sandboxing.md （認証情報の一覧、`credentials.preset`、`allowRead`、`failIfUnavailable`、「v2.1.341 or later」の注記）
  - https://github.com/anthropics/claude-code/releases （v2.1.341 の公開日時）

---

## 既出候補への更新

### TOP1 `/code-review` + `/loop`
- 2.1.341 で「cloud セッションで `/code-review` が REVIEW.md に従わない不具合」が修正された。**ローカルのデモ（2.1.332 固定・REVIEW.md 不使用）には影響しない。** スライドは変えない
- 2.1.341 で「scheduled tasks が複数のセッションで同時に動く、または再起動したバックグラウンドセッションで動かない」不具合が修正された。これが `/loop` のセッション内タスクも含むかは changelog からは判断できない（推測で断定しない）。リハーサルメモにだけ残す
- [Code Review]（マネージド版）の修正（URL パスの ID など、山括弧のプレースホルダー名がレビューコメントから抜ける）は TOP1 のローカル版とは無関係

### TOP3 許可確認との付き合い方
- 2.1.341 で「`settings.json` の誤ったルールが、警告の前に削除されてしまうことがある」不具合が修正された（他のプログラムが `settings.json` に加えた変更を Claude Code が戻してしまう不具合と同じ行）。**誤った deny ルールで警告を見せるデモは、2.1.341 以上でリハーサルするのが安全**（古い版で警告が出ずにルールが消えたら、それはこの不具合の可能性がある。推測）
- 2.1.341 で「managed 設定かユーザー設定のトップレベルに `"defaultMode": "default"` があると、auto mode で始まってしまう」不具合が修正された。デモ機の設定にこの書き方がないか確認する（メモのみ）
- 2.1.341 で「desktop アプリや IDE でプランを承認した後に、Always allow のルールをもう一度聞かれる」不具合が修正された
- sandbox の 1 枚に「2.1.341 から、sandbox 内のコマンドには SSH 鍵やクラウドの認証情報が既定で見えない（Read ツールからは見える）」を 1 行足せる。新規候補 2 を単独で出さない場合はここに吸収する

### 次点 VS Code 拡張「Fix with Claude Code」「Resolve Merge Conflicts」
- 2.1.341 で **VS Code のチャットは信頼済みのフォルダ（ホームフォルダを含む）でしか始まらなくなった。** デモ用のリポジトリを事前に信頼済みにしておく。Windows では VS Code とターミナルで信頼の確認が二重に出る不具合も直った
- 2.1.341 で、許可確認や質問が出てもキーボードのフォーカスがメッセージ欄に残るようになった（入力を続けられる）。2.1.340 の「許可確認直後のショートカット誤爆修正」と合わせ、操作の手触りが版によって違うので、**デモの版は 2.1.341 以上に揃えることを推奨**
- その他: 5 万文字を超える貼り付けが拒否される不具合（約 150 KB まで添付に）、`@terminal` が別ターミナルの出力を送る不具合、ターミナルの Claude が開いているファイルをクリックするまで認識しない不具合の修正。機能追加ではないので点は据え置き

### Remote Control（保留）
- 2.1.341 で claude.ai/code のセッションの Changes に「Compare against」（push 済みのコミットを別の GitHub ブランチと比べる）、新しいセッションの開始場所を「コンピューター → フォルダ」の順で選ぶように。修正 3 件（1 回拒否すると接続が切れる、Stop all tasks 後に勝手に再開、再接続でタイトルが変わる）。出し直し条件（Owner ON）は変わらず、点は据え置き

### cloud scheduled task の One-time / Custom（保留）
- 2.1.341 で、セッションが始められなかったときに定期タスクが飛ばされることがある不具合、サブエージェントが動いているのに完了と表示される不具合が修正された。cloud セッション再起動後にサブエージェントが自動で再開するようになった。点は据え置き

### Skills over MCP / plugin 配布（保留）
- 2.1.341 で `DISABLE_TELEMETRY` / `DO_NOT_TRACK` が設定されているか、VS Code のエディタのテレメトリが OFF だと、claude.ai アカウントの plugin と skill が同期されない不具合が修正された。社内でテレメトリを切っている人は、2.1.340 以前では同期されていなかった可能性がある（推測）。点は据え置き

### Flutter 3.50 移行（TOP2）
- Flutter は stable 3.50.2（12/5）、beta 3.51.0-0.3.pre（12/2）のまま。変化なし
- 参考: 2.1.341 で「Xcode / Swift / Android Gradle のテストの出力を別のコマンドにパイプすると、失敗しても失敗と判定されない」不具合が修正された。Flutter のモバイル開発で Claude Code にテストを回させている人向けの 1 行周知になり得る。TOP2 のスライドには入れない

---

## 勉強会とは別に周知・確認が必要なもの（2.1.341）

1. **sandbox を使っている人へ**: 2.1.341 から、sandbox 内のコマンドで `aws` / `gcloud` / SSH 鍵などが既定で読めなくなる。sandbox 内で認証が必要な作業をしている場合は、ユーザー設定の `sandbox.filesystem.allowRead` で必要な場所だけ戻す
2. **`claude -p` で無人実行している人へ**: 2.1.341 で、別のアカウントや API キーのセッションを `claude -p` が続けようとすると止まるようになった（rolling out）。続けるには `--allow-account-switch` か `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1`
3. **ダイアログの文字列をスクリプトで照合している人へ**: ダイアログのキーのヒントが小文字になった（例: `enter to confirm`）
4. **Claude（Team）の Owner へ**: Explore は Team では既定で ON、既定の掲載範囲は「All artifacts」。組織共有済みの artifact が本人に通知なく並ぶ。必要なら既定を変える（新規候補 1 参照）

---

## 見送ったもの（候補にしていない）

- Async tools（12/9、Messages API で GA）: API 開発者向けで、Claude Code / MCP への言及なし。参加者が明日から試せる形にならない
- Microsoft 365 connector の書き込みツールが既定 ON に（12/9）: 社内は Google Workspace
- Security Center GA / IP Allowlist API / Unified Claude の CMEK / Centralized management GA: Enterprise・Console 向けで Team には当てはまらない
- 2.1.341 の `customHeadersHelper`（gateway 向け）、self-hosted runner の変更: 社内に当てはまらない可能性が高い（推測）

---

## 取得できなかった URL

- https://github.blog/changelog/ （ENOTFOUND。セッションの許可ドメイン外の可能性。12/9〜12/10 の GitHub の changelog は一次情報で確認できていない）
- https://workspaceupdates.googleblog.com/ （ENOTFOUND。Google Workspace / Gemini の更新は今回も確認できていない）

## 一部だけ確認したもの

- https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md （先頭 10 万字。2.1.341 の節は全部見たが、引用は WebFetch の要約経由）
- https://code.claude.com/docs/en/changelog （先頭 10 万字。2.1.341 はまだ載っていない）
- https://code.claude.com/docs/en/sandboxing.md （先頭 10 万字）
