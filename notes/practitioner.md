# practitioner 調査メモ（2026-12-21 JST 実行）

- 対象期間: reports/2026-12-18.md の後（12/18〜12/21）
- 方針: 「明日から業務で試せるか」を重視。backlog の候補・却下・過去テーマとの重複は除外した。
- **今回、新規候補は 2 件だけ。** 新しい一次情報は主に次の 3 つで、ほとんどが既存候補の更新か周知事項だった。
  - Claude Code 2.1.353（12/18）
  - claude.com/changelog の 12/18 付けエントリ群と 12/19 の「Also shipped this week」
  - runner-images #15557（12/18）
- 変化がなかったもの: gh（v2.108.0）、GitHub MCP Server（v2.4.1）、Backlog MCP Server（v0.25.0）、Flutter stable（3.50.3）。beta だけ 3.52.0-0.2.pre（12/19）が出た。

---

## 新規候補

### 1. Claude Code のフルスクリーン表示を使いこなす: 会話の検索・コピー・エディタで開く、キーボードだけで選択してリンクを開く

- **概要**:
  - Claude Code は、2026-05-06 以降に使い始めた人（feature flag を取得する環境）なら既定でフルスクリーン表示になる。そのため「`Cmd+F` で会話を検索できない」「ドラッグで選択できない」と感じている人が多いと推測する。
  - 12/15 の 2.1.348 で、空のプロンプトで `Shift+Left` を押すと会話内にカーソルが出るようになった。キーボードだけで選択でき、`Ctrl+]` でカーソル下のリンクを開ける。
  - 12/18 の 2.1.353 では、画像サムネイル（Ghostty / kitty）とリンク先 URL のツールチップが入った。
  - 12/19 に claude.com の週次まとめでも公式に告知された。
- **実務での使いどころ**:
  - 長いセッションで「さっき Claude が出したエラー文やコマンドを探してコピーしたい」場面。
  - `Ctrl+o` → `/` で検索、`n` / `N` で移動、`[` で端末のスクロールバックに書き出して `Cmd+F` / tmux で検索、`v` で `$EDITOR` に開いて保存・共有できる。
  - `/focus` で直近のプロンプトと最終回答だけ表示する。
- **参加者が持ち帰れるもの**: 「フルスクリーンで不便」を解消するキー 5 つ（`Ctrl+o` `/`、`[`、`v`、`Shift+Left` → `Ctrl+]`、`/focus`）と、どうしても合わない人向けの逃げ道（`CLAUDE_CODE_DISABLE_MOUSE=1`、`/tui default`）。
- **15 分構成案**:
  1. （3 分）なぜ既定でフルスクリーンなのか（ちらつきなし、長い会話でもメモリが一定）と、何が変わったか（端末の `Cmd+F` が効かない、選択はアプリ内）。`/tui` で今の表示モードを確認する。
  2. （8 分）ライブデモ:
     - 長めのセッションで `Ctrl+o` → `/error` で検索し、`n` で次の一致へ移動する。
     - `[` で端末のスクロールバックに書き出し、`Cmd+F` で検索する。
     - `v` でエディタに開く。
     - プロンプトを空にして `Shift+Left` → 矢印でリンクへ → `Ctrl+]` で開く。
     - `/focus` の ON / OFF。
  3. （4 分）合わない人向けの設定（`CLAUDE_CODE_DISABLE_MOUSE=1`、`CLAUDE_CODE_DISABLE_MOUSE_CLICKS=1`、`/tui default`）と、tmux / iTerm2 / VS Code 統合ターミナルでの注意（`tmux -CC` 非対応、iTerm2 は mouse reporting の設定が必要、VS Code 統合ターミナルではリンクのクリックは VS Code 側のハンドラに任される）。
- **30 分以内で準備できるデモ手順**:
  1. Claude Code を 2.1.353 に揃える（キーボードカーソルは 2.1.348 以上）。
  2. 練習用リポジトリで 10 往復ほど会話し、わざと失敗するコマンド（例: 存在しないスクリプトの実行）とリンク入りの回答を作っておく。
  3. 会場の端末で `/tui` を実行し、fullscreen になっていることを確認する。
  4. `$EDITOR` を設定しておく。
  5. 外部ディスプレイで文字が小さくならないよう、端末のフォントを大きくしておく。
- **注意点**:
  - フルスクリーンは research preview。
  - VS Code の chat panel 利用者には関係ない（CLI / 統合ターミナルだけ）。
  - Bedrock / telemetry OFF の環境では既定 classic のことがある。
  - `Ctrl+]` が VS Code 統合ターミナルや社内で多い端末で届くかは未確認（リハーサルで確認、推測）。
  - 画像サムネイルは Ghostty / kitty 限定なので、デモで目玉にしない。
- **根拠 URL**:
  - https://claude.com/changelog/also-shipped-december-14-2026 （2026-12-19、"Keyboard text selection and link opening in Claude Code fullscreen mode"）
  - https://github.com/anthropics/claude-code/releases （v2.1.353 = 12/18、サムネイル・ツールチップ・ハンドポインタ）
  - https://code.claude.com/docs/en/fullscreen （有効化の方法、既定の判定表、transcript mode のキー、`[` / `v`、マウスを無効にする方法）
  - https://code.claude.com/docs/en/keybindings#scroll-actions （`selection:extendLeft` のカーソルと `selection:openLink` = `Ctrl+]` は v2.1.348 以上）
- **自己採点**: 新しさ 3 / 実務 3 / 15分 5 / デモ 4 = **15**
  - 新しさ: 新しいのはキーボードカーソル（12/15）とサムネイル類（12/18）だけで、検索・`[`・`v` は以前からある。
  - 実務: 社内の CLI 利用率と VS Code chat panel 利用率がわからない。CLI 派が半数以上なら 4。
  - 前提知識がほぼ不要で、要点 3 つに収まる。
  - デモ: 準備は会話を作るだけで済む。地味なので 4。

### 2. `/run-skill-generator` でアプリの起動手順を repo に残し、`/verify` で「動かして確かめる」までを Claude に任せる

- **概要**:
  - Claude Code 同梱の skill（bundled skill）として、次の 3 つがある。
    - `/run`: アプリを起動して操作する
    - `/verify`: ビルドして実行し、変更が効いているか確かめる。テストや型チェックで代用しない
    - `/run-skill-generator`: クリーンな環境から起動できるまでの手順（install・環境変数・起動スクリプト）を `.claude/skills/run-<name>/` に記録してコミットする
  - 一度記録すれば、`/run`・`/verify`・他のエージェントがその手順に従う。
  - `/verify` は記録がなくても、うまくいった手順を `.claude/skills/verify/SKILL.md` に自分で書き残す。
- **実務での使いどころ**:
  - DB・`.env`・多段ビルドが要る Web / API のリポジトリ。新メンバーのオンボーディングで「README どおりに起動しない」問題を、Claude が実際に起動して手順を書き残す形で解消する。
  - PR を出す前に `/verify`、続けて `/code-review`（TOP1）とつなげられる。
- **参加者が持ち帰れるもの**: 自分のリポジトリで `/run-skill-generator` を 1 回実行し、`.claude/skills/run-<name>/` を PR にする。それだけでチーム全員とエージェントが同じ起動手順を使える。
- **15 分構成案**:
  1. （3 分）`/run` / `/verify` / `/run-skill-generator` の役割分担。
     - 推測で起動できるのは CLI・サーバー・TUI・ブラウザ操作系まで。DB・env・GUI・多段ビルドは推測が不安定になる（docs の記述）。
     - `/verify` は 2.1.215（2026-07-19）から Claude が勝手に実行しない。自分で打つ。
  2. （8 分）デモ:
     - `.env` と SQLite / Docker の DB が要る小さな Web API で `/run-skill-generator` を実行する。
     - 生成された `.claude/skills/run-<name>/SKILL.md` を見せる。
     - 1 行変更して `/verify` を実行し、記録した手順で起動・確認されることを見せる。
  3. （4 分）チーム運用。
     - 記録ファイルは「Claude が手順を誤ったときだけ」更新されるので、毎セッション diff が出ずコミットしやすい。
     - ビルド手順が変わったら再実行する。
     - repo ルートに `verify` skill を置くとコミット直前に実行されるようになる。ただし条件がある（2.1.286 以上、Claude が呼べる skill であること）。
- **30 分以内で準備できるデモ手順**:
  1. Express か FastAPI の最小 API に、`.env` 必須の設定と DB 初期化スクリプトを足した練習用リポジトリを用意する（Flutter のリポジトリは使わない）。
  2. 事前に 1 回 `/run-skill-generator` を実行して、所要時間と生成物を確認する。時間がかかる場合は、本番は生成済みのブランチから `/verify` だけを見せる。
  3. 本番用に、生成前の状態をブランチで残しておく。
- **注意点**:
  - **新しさは低い。** `/verify` は遅くとも 2026-07 にはある。今回の新情報は 2.1.353 の不具合修正（monorepo のルートから実行すると既存の run skill を見落とす件、#81842）だけ。
  - `/run-skill-generator` がいつ追加されたかは確認できていない。
  - Flutter のモバイルアプリ（エミュレータ・GUI が要る）で使えるかは docs に記載がない。過去テーマ「Claude × Flutter 実践」とも被るので、主役は Web / API にする。
  - 「記録された `verify` skill がコミット直前に自動で走る」かどうかは、記録された skill の frontmatter による（`disable-model-invocation` が付くか不明）。リハーサルで確認してから話す。断定しない（推測）。
  - TOP1（`/code-review`）の構成 3 に 1 枚で足す形もありうる。
- **根拠 URL**:
  - https://code.claude.com/docs/en/skills#run-and-verify-your-app （3 つの skill の役割、記録先）
  - https://code.claude.com/docs/en/skills#run-your-checks-before-each-commit （`verify` skill をコミット前に実行、v2.1.286 以上）
  - https://code.claude.com/docs/en/changelog#2-1-215 （2026-07-19、`/verify`・`/code-review` を Claude が勝手に実行しなくなった）
  - https://github.com/anthropics/claude-code/releases （v2.1.353 = 2026-12-18、`/run-skill-generator` の monorepo 修正）
- **自己採点**: 新しさ 2 / 実務 3 / 15分 4 / デモ 3 = **12**
  - 実務: Web / API 担当には直結するが、Flutter モバイル担当には効くかわからない。
  - デモ: 生成にかかる時間が読めないので 3。

---

## 既存候補の更新（短く）

- **Skills over MCP（保留 14）: 大きな更新。**
  - 12/18 に GA（2.1.353 と claude.com/changelog）。
  - **Team / Enterprise では 2027-01-21 に、`/login` で入るメンバーに対して既定 ON になる。**
  - 止めたい場合は 1/21 より前に次の 2 つを両方設定する。
    - Owner が Organization settings > Connectors で「Skills over MCP」を Keep disabled にする。
    - claude.ai の connector 以外（plugin のサーバーを含む）は、managed settings の `disableDirectMcpSkills: true`。
  - これを設定しないと、v2.1.347 以上のターミナル / VS Code / ローカル Desktop で、ローカルサーバーの skill も ON になる（docs mcp#mcp-skills-default-change）。
  - 前提条件として、feature flag の取得（telemetry）が要る。
  - 案: 軸を「1/21 に何が増えるか → `/skills` で確認 → 要らなければ止める。`/skill-doctor`（v2.1.252〜）で使われていない skill のコストを見る」に組み替えると、実務 3〜4 で 15〜16 程度（推測）。
  - Owner への周知は勉強会と別に急ぐ（1/21 期限）。
  - 根拠:
    - https://claude.com/changelog/skills-from-mcp-servers-are-generally-available （12/18）
    - https://code.claude.com/docs/en/mcp#mcp-skills-default-change
- **TOP1 `/code-review`**:
  - `--stack` が 12/19 の claude.com 週次まとめで公式に告知された（"With --comment, each finding goes to its branch's pull request"）。
  - docs の code-review-local には、`--stack` フラグの記載が見当たらない。docs にあるのは「Graphite / git-town のスタックを検出すると親ブランチと比較（2.1.347〜）」だけ。想定問答のままでよい。
  - 現在の最新は 2.1.353（12/18）。案 A の 2.1.352 固定に影響する修正は見当たらない。2.1.353 の `/rewind` 修正は resume 後の話で、デモ方針（resume しない、git でやり直す）とは別。
- **TOP3 許可確認**:
  - 2.1.353 で `ctrl+x d`（ブロックされたサイト / コマンドを拒否して次の確認へ進む）が入った。
  - `find` で `-prune` と `-delete` を併用するコマンドは拒否されるようになった。
  - auto mode の確認画面に理由が出るよう修正された。
  - どれも想定問答で十分。
- **次点 VS Code**: 12/19 の週次まとめに「Show older messages」（compact 後や長いセッションで以前のメッセージを復元）がある。1 行で足りる。
- **`--add-dir` + `/diff` タブ（保留 13）**:
  - 12/19 の claude.com 週次まとめで公式に告知された。"works in folders holding several repos" とあり、repo を複数含むフォルダでも動く。
  - changelog 1 行だけだった根拠が、少しだけ補強された。点は動かないと推測。
- **cloud scheduled task（保留 13）**:
  - 2.1.353 で、21 件目以降の cloud scheduled task を Claude が見落とす不具合が修正された。
  - 12/19 の週次まとめで「Owner が personal cloud environment を OFF にできる」と公式に告知された（Team / Enterprise）。
- **plugin 配布（保留 10）**:
  - `pluginRedirects` が 12/19 の週次まとめで公式に告知された（managed setting）。
  - 2.1.353 で、`pluginRedirects` 実行前に設定・secret が消える不具合が修正された。点は不変。
- **GitHub Actions ランナーイメージ（次点 15）**: #15557（12/18）で、Windows の `msys2bash.cmd` の既定環境が MINGW64 から UCRT64 に変わる。
  - 2027-01-04 から 2〜3 日かけて展開。対象は Windows Server 2022 / 2025 / 2025 with VS 2026。
  - 一時的に旧動作に戻すなら `MSYSTEM: MINGW64` を設定する。推奨は `mingw-w64-ucrt-x86_64-*` パッケージへの移行。
  - Windows ランナーで MSYS2 を使っている人だけ 1 行追加。
- **Flutter 3.50 移行（TOP2）**: stable は 3.50.3 のまま。beta 3.52.0-0.2.pre（12/19、Dart 3.15.0-235.1.beta）が出たが、本枠には無関係。

## 勉強会とは別の周知（候補にしない）

1. **auto mode を使い続けるための版の下限（2027-02-16 期限）**。
   - claude.com/changelog/auto-mode-changes-february-16（12/18）によると、2/16 から auto mode にはサーバー側の安全チェックが必須になる。必要な版は次のとおり。
     - Claude Code 2.1.345 以上
     - Desktop 19.9903.1 以上
     - Agent SDK: TS 0.3.345 以上 / Python 0.2.192 以上
     - claude-code-action: `@v1` か v1.0.298 以上
   - 2.1.345 以上では `CLAUDE_CODE_AUTO_MODE_SERVER=0` が効かない。
   - CI の `claude -p` と self-hosted runner も対象で、更新しないと「明確なエラーなしに失敗することがある」とある。
   - 12/8 に却下した「auto mode の安全チェックがサーバー側審査に移る」の続報。期限が決まったので、インフラ担当への周知が妥当。勉強会ネタとしては、却下理由（中身が薄い、デモ不可）が変わらないので出さない。
   - Team が対象かは明記されていない（製品単位の要件のみ）。
2. **【Owner へ】Skills over MCP が 2027-01-21 に Team で既定 ON。** 止める場合は Connectors の Keep disabled と `disableDirectMcpSkills` の両方を設定する（上記）。

## 見送ったもの（候補にしていない）

- Transfer files with connectors（12/18 GA）: 11/30 に却下した「Send files to connected apps」の GA 版。Team の Owner 有効化問題は変わらず、却下理由が残る。
- Self-hosted Agent Proxy（beta）、Smart Reports MCP、Project tags: self-hosted runner や Enterprise 向けで、社内に当てはまらない。
- 2 段階認証コードの自動入力・保存ログイン（browser tasks）: Computer use 系で、Owner 確認待ちの保留枠に属する。開発業務とも直結しない。
- `/ship` / PR Steward: docs にはあるが、追加時期を確認できていない。TOP1（`/code-review` + `/loop` で CI 見張り）と大きく重なるので、今回は追わなかった。PR Steward は Team で public beta、Owner の設定が要る。
- GitHub の 12 月の Copilot 関連（Copilot Automations、code review、Desktop 4.0）: 社内は Copilot から Claude に乗り換え済み（過去テーマ）で、検索結果の要約しか読めていない。
- `requiredMinimumVersion`: managed settings 専用なので、MDM がないと配れない。

## 取得できなかった URL

- ENOTFOUND（ネットワーク許可外の可能性）:
  - https://blog.github.com/changelog/
  - 前回から続いている github.blog / workspace 系は今回試していない。
- 一部だけ取得:
  - https://github.com/anthropics/claude-code/releases （107,062 文字中 100,000 文字まで。2.1.353 の末尾数行は未読）
  - https://code.claude.com/docs/en/mcp （約 197,000 文字中 100,000 文字まで。該当節は docs の検索 API で確認）
  - https://code.claude.com/docs/en/changelog （先頭 100,000 文字のみ。2.1.215 の行は検索 API で確認）
  - https://claude.com/changelog/auto-mode-changes-february-16 、 https://claude.com/changelog/skills-from-mcp-servers-are-generally-available 、 https://claude.com/changelog/also-shipped-december-14-2026 （全文の転載はできず、要約と短い引用のみ）
- 検索結果のみ（本文は未取得）:
  - GitHub の 12 月の changelog 各記事（blog.github.com）
  - fyve.co.jp の `/run-skill-generator` 解説（二次情報で、根拠には使っていない）

## メモ

- PostToolUse フックのエラー（`/root/.claude/hooks/wf-collector.py` が見つからない、`base64: invalid input`）が今回もツール実行のたびに出た。調査には影響していない。
