# practitioner メモ（2026-12-22 JST）

対象期間: 前回レポート（2026-12-21）以降。軸は「明日から業務で試せるか」。

## 総評
- 一次情報で動いたのは次の 3 つ。
  - **Claude Code 2.1.354（12/21）**: Opus 5.6 / Sonnet 5.6 が既定モデルになった
  - **claude.com/changelog の 12/21 付けエントリ群**: Opus 5.6 / Sonnet 5.6 GA ほか
  - **Flutter stable 3.50.4（12/21 22:22Z、Dart 3.14.4）**
- **新規候補は 2 件。** どちらも「既定モデルが 5.6 に切り替わった直後に、各自が手元でやること」で、明日から試せる。1 枠にまとめる案も書いた（候補 2 の末尾）。
- 次のものは変化なし: gh v2.108.0、GitHub MCP Server v2.4.1、Backlog MCP Server v0.25.0。
- 年末で、ほかに目立った新ネタはない。

---

## 候補 1: 既定モデルが Opus 5.6 に変わった日にやること: effort の再設定、`Shift+Up/Down`、5.5 への戻し方

- **概要**:
  - Claude Code 2.1.354（12/21）で、Opus 5.6 / Sonnet 5.6 が既定モデルになった。docs の model-config では、Team も既定 Opus 5.6。
  - アカウントに保存していた 5.5 の選択は自動で 5.6 に移る。一方、**5.5 用に保存した effort と auto-compact の設定は引き継がれず、medium から始まる**。
  - 「急に浅くなった / 遅くなった」と感じる人が出る前に、確認・再設定・固定の手順を 15 分で配る。
- **持ち帰れるもの**: 自分の effort を 5.6 向けに設定し直す手順。`Shift+Up/Down` でその場で上げ下げする操作。必要なときに 5.5 に固定する 1 行。
- **15 分構成案**:
  1. （4 分）何が変わったか: 既定が 5.6 になる、5.5 の選択は自動移行、effort / auto-compact は引き継がれず medium から。`claude update` で 2.1.354 以上にする（docs に「Opus 5.6 / Sonnet 5.6 は v2.1.354 以上」とある）。
  2. （7 分）デモ（ターミナル）:
     - `/model` と `/status` で現在のモデルを確認する。
     - `/effort` のスライダーで設定し、`/effort high` で直接指定する。`/effort auto` で保存値を消せる。
     - 入力欄で `Shift+Up/Down` を押し、そのセッションだけ effort を上げ下げする（Apple Terminal は `Ctrl+X =` / `-`）。
     - `/autocompact` を設定し直す。
  3. （4 分）戻し方と固定:
     - `/model claude-opus-5-5`、または `ANTHROPIC_DEFAULT_OPUS_MODEL` で 5.5 に固定できる。エイリアスは時間とともに新しいモデルを指すように変わる。
     - fast mode を ON にした新規セッションは、Opus 5.6 が fast で動けない環境では 5.5 のまま始まる。
     - `/code-review` などで effort を明示している運用があれば見直す（TOP2 と接続する。推測）。
- **前提条件**:
  - Claude Code 2.1.354 以上。
  - Team は Owner の操作なしで 5.6 になると読める（docs の既定モデル表に Team があり、changelog に Owner による有効化が要るとあるのは Enterprise のみ）。ただし GA 告知本文は Team を名指ししていない → 社内アカウントで `/model` の表示を確認する。
  - 「既定の Opus は data retention が必要（ZDR 確認済みの組織を除く）」との記載がある。社内 Team が ZDR 契約でなければ影響なしと推測。法務・情シスに 1 行確認。
  - `Shift+Up/Down` は Apple Terminal / Git Bash / Konsole では届かないことがある（docs）。Claude apps gateway や、telemetry OFF の Claude API では使えない（changelog）。
- **注意（推測を含む）**:
  - 「5.6 は性能が上」と比較デモはしない（ベンチ比較は 15 分に収まらず、根拠も告知文のみ）。
  - Sonnet 5.6 は thinking が常時 ON で、`CLAUDE_CODE_EXTRA_BODY` で thinking を `disabled` / `between_tools` にしているとエラーになる（breaking）。該当者は少ないと推測し、口頭 1 行にとどめる。
  - Bedrock / Vertex / Foundry 向けの変更行は多いが、社内は Team の `/login` 利用が中心と想定（推測）。スライドに載せない。
- **想定スコア（参考・推測）**: 新しさ 5 / 実務 4 / 15 分 4 / デモ 3 = 16
  - デモが「設定画面を見せる」中心なので 3。
- **根拠 URL（取得確認済み）**:
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.354
  - https://code.claude.com/docs/en/model-config
  - https://claude.com/changelog/claude-opus-5-6-and-sonnet-5-6
  - https://claude.com/changelog/claude-opus-5-6-data-retention

## 候補 2: モデルが変わったら指示ファイルを棚卸し: `/doctor prompt-audit` と auto memory の `MEMORY.md` 上限

- **概要**:
  - `/doctor prompt-audit`（v2.1.283 以上）は、CLAUDE.md / rules / skills などを点検する。古いモデル向けに書いた指示、存在しないファイル・コマンドへの参照、ファイル間の矛盾を探し、修正案を出す。承認するまでファイルは変わらない。
  - 2.1.354 で点検範囲が広がり、**保存済みの memory** と、文章を悪くする書き方のルール（例 "sacrifice grammar"）も調べるようになった。
  - 同じ版で、auto memory の `MEMORY.md` が読み込み上限（200 行または 25KB）を超えると、起動時の警告と `/status` の行が出るようになった。上限を超えた部分は次回読み込まれない。
  - 5.6 への切り替えに合わせて、「Claude に覚えさせたつもりのもの」を年末に掃除する。
- **持ち帰れるもの**: `/context all` → `/memory` → `/doctor prompt-audit` の順で、自分とチームの指示ファイルを 10 分で点検する手順。
- **15 分構成案**:
  1. （4 分）CLAUDE.md と auto memory の違い（誰が書くか、どこに置かれるか、`MEMORY.md` は先頭 200 行 / 25KB だけ読まれる）。`/context all` で実際に読まれているファイルを見る。
  2. （7 分）デモ:
     - 練習用リポジトリで、古いモデル向けの指示と矛盾する 2 行を CLAUDE.md に仕込む。
     - `/doctor prompt-audit` で指摘と修正案を出す（承認するまでファイルは変わらない）。
     - `/memory` で auto memory のフォルダを開き、中身を見せる。
  3. （4 分）チームの運用:
     - 何度も言っている訂正は CLAUDE.md へ、手順は skill へ、一部のファイルだけに効くものは path-scoped rules へ。
     - 強制したいものは hook / deny へ（CLAUDE.md は強制ではない。TOP3 と接続）。
     - auto memory はプロジェクト単位で `autoMemoryEnabled: false` にできる。
- **前提条件**:
  - Claude Code 2.1.354 以上（memory の点検と `MEMORY.md` の警告）。`/doctor prompt-audit` 自体は v2.1.283 以上。
  - bundled の `/claude-api` skill を `skillOverrides` / `disableBundledSkills` で切っていると使えない。
  - Owner の設定は不要と読める（docs に記載なし。推測）。
- **注意（推測を含む）**:
  - audit にかかる時間とトークン消費は未確認 → リハーサルで測る。7 分に収まらなければ対象を絞る（例: `/doctor prompt-audit CLAUDE.md`）。
  - 自分の auto memory を画面に映すと、個人の好みや社内情報が出ることがある → 練習用アカウント・練習用リポジトリで行う。
  - `MEMORY.md` の上限超えを実演するには 200 行超のファイルを用意する必要があり、Claude が書き換える前提の index を手で触ることになる。デモは任意（スクショで代替）。
  - 過去テーマ（Claude × Flutter 実践）と被らないよう、Flutter 以外のリポジトリで行う。
- **想定スコア（参考・推測）**: 新しさ 4 / 実務 4 / 15 分 4 / デモ 3 = 15
  - `/doctor prompt-audit` 本体は既存で、新しいのは 2.1.354 の点検範囲の拡大と警告なので新しさは 4。
- **候補 1 との統合案**: 「5.6 に変わった日にやること 3 つ（effort の再設定 / 必要なら 5.5 に固定 / 指示ファイルの棚卸し）」として 1 枠にまとめると、各パートは薄くなるがデモの流れは自然になる。16 前後になると推測。
- **根拠 URL（取得確認済み）**:
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.354
  - https://code.claude.com/docs/en/memory （"Audit your instruction files"、"How it works"、"Enable or disable auto memory" の各節）

---

## 既出候補の更新

- **TOP1 Flutter 3.50 移行**: stable 3.50.4（12/21 22:22Z、Dart 3.14.4）が出た。
  - CHANGELOG の修正内容: Android の HCPP + Impeller Vulkan で GPU メモリが増え続ける、対話式の `flutter pub` コマンド（例 `flutter pub cache clean`）が止まる、ローカルの web / VM service デバッグツールが `Host` / `Origin` / `Sec-Fetch-Site` を検証しない。
  - gen-l10n の追加修正はない。
  - 結論を「3.50.2 以上、上げるなら 3.50.4」に、デモの「直った版」を 3.50.4 に更新するのが妥当（3.50.4 で ja が直るかはリハーサルで確認）。
  - デバッグツールのヘッダー検証は、周知に 1 行回してもよい。
- **TOP2 `/code-review`**: 2.1.354 で「`/code-review --base <branch>` が自分の変更ではなくそのブランチをレビューしがち」という回帰（2.1.349 で混入）が修正された。
  - **案 A の固定版 2.1.352 はこの回帰の範囲内。** デモで `--base` を使わないか、固定版を 2.1.354 に上げる。
  - 2.1.354 では既定モデルが Opus 5.6 になり effort が medium から始まるので、`/code-review high` の effort 明示は引き続き必要。
  - 2.1.354 で、セッションを 2 つの窓で開いたときに `/loop` が二重実行される件も修正された（リハーサルメモ）。
- **TOP3 許可確認**: 2.1.354 の変更点。
  - `sandbox.filesystem.ask` を追加（sandbox 内のコマンドが、許可するまで開けないパス）。構成 1 の sandbox の 1 枚に 1 行まで。
  - `/permissions` が project の保存済みルールを表示しないことがある不具合を修正 → `/permissions` のデモは 2.1.354 以上が無難。
  - 保存しても効かないルール（例 `Write(path)` の deny）を Claude に伝えるようになった（MCP の `C:/` ルール警告とあわせて）。
  - managed の `PostToolUse` hook が、失敗したツール呼び出しを成功に書き換えられなくなった。
- **次点 VS Code**: 2.1.354 の変更点。
  - new look に `claudeCode.systemNotifications`（別ウィンドウ作業中に OS 通知）を追加。
  - 数字キーで許可確認に答えられない不具合（#117825 / #118211）を修正 → デモは 2.1.354 以上推奨。
  - `DISABLE_PROMPT_CACHING` の警告を追加。
- **フルスクリーン表示（保留 14）**: 2.1.354 の変更点。
  - 幅の広い表・コードブロックをマウスで横スクロールできるようになった（`CLAUDE_CODE_HORIZONTAL_SCROLL=0` で折り返し）。
  - サムネイルが iTerm2 3.7.9 以上でも表示されるようになった。
  - sandbox の許可確認をクリックで答えられるようになった。
- **Transfer files with connectors（却下済み）**: 2.1.354 で Claude Code（ターミナル / VS Code / Desktop）からもローカルファイルを connector に送れるようになり、`~/.claude/projects/.../connector-downloads` への保存にも対応した。Team / Enterprise は Owner の File transfers 有効化が必要で、却下理由は変わらない。Owner 確認リストに追記する程度。
- **Remote Control（保留 12）**: 2.1.354 で修正が複数入った（失敗した起動で worktree と未 push のコミットが消える件など）→ デモは 2.1.354 以上。
- **変化なし**: Backlog MCP Server v0.25.0、GitHub MCP Server v2.4.1、gh v2.108.0（`gh event listen` は preview のまま）。

## 見送ったもの（候補にしていない）
- Claude 3D Builds（beta、12/21）: 開発業務と無関係。
- Duet のモデル / effort 選択（12/21）: Duet は却下済み。
- Sonnet 5.6 の structured outputs の保証がなくなった件、thinking summaries がストリームしなくなった件: API 利用者向け。社内の API 利用は未確認（Async tools と同じ理由）。
- `/goal` の上限 8,000 文字、サブエージェントの改善: 単独では薄い。
- Code Review（マネージド）のリポジトリ単位の月次上限: マネージド側の管理設定で、社内利用は未確認。

## 取得できなかった / 一部のみの URL
- https://code.claude.com/docs/en/doctor （404。`/doctor prompt-audit` は memory ページの節で確認した）
- https://code.claude.com/docs/en/model-config （100,000 文字まで。ZDR の節は未確認）
- https://github.com/anthropics/claude-code/releases （一覧は途中まで。v2.1.354 はタグのページで全文を取得）
- https://raw.githubusercontent.com/flutter/flutter/stable/CHANGELOG.md （先頭 100,000 文字。3.50.4 の節は取得済み）
- Web 検索では Opus 5.6 の公式告知が出てこなかった（11 月のリーク記事のみ）。claude.com/changelog とリリースノートを直接取得して確認した。
