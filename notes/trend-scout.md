# trend-scout 調査メモ（2026-12-22 JST）

- 対象期間: 前回レポート（reports/2026-12-21.md、12/21 JST 朝）以降。概ね 12/19〜12/22
- 動いた一次情報:
  - Claude Code v2.1.354（GitHub Releases に「21 Dec 19:35」と表示。年とタイムゾーンは表示なし）
  - claude.com/changelog の 12/21 付けエントリ 9 件（Opus 5.6 / Sonnet 5.6 GA ほか）
  - Flutter stable 3.50.4（releases_linux.json で release_date 2026-12-21、Dart 3.14.4）
- 変化なし: gh v2.108.0、GitHub MCP Server v2.4.1、Backlog MCP Server v0.25.0、Firebase CLI v16.0.1、Next.js stable v16.5.3（12/18 以降の stable なし）、Flutter beta 3.52.0-0.2.pre
- **新規候補は 1 件だけ。** 年末で更新が少なかった。無理に 5 件埋めていない。

---

## 候補 1: Claude Code が Opus 5.6 / Sonnet 5.6 に切り替わった: 何が勝手に変わり、何を設定し直すか（v2.1.354）

- **概要**:
  - 12/21 に Claude Opus 5.6 / Sonnet 5.6 が GA になった。Claude Code v2.1.354 から、Pro / Max / Ultra / Team と Anthropic API の既定モデルは Opus 5.6（model-config docs の表）。Enterprise は既定 OFF で、Owner が有効化する。
  - アカウントに保存していた Opus 5.5 / Sonnet 5.5 の選択は 5.6 に移る。settings に書いたモデル ID はそのまま残る。effort は 5.6 では medium から始まり、5.5 用に保存した effort / auto-compact の値は引き継がれない（`/effort`・`/autocompact` で設定し直す）。戻すなら `/model claude-opus-5-5`、または `ANTHROPIC_DEFAULT_OPUS_MODEL`。
  - Sonnet 5.6 は thinking が常に ON。`CLAUDE_CODE_EXTRA_BODY` で thinking を `disabled` / `between_tools` にしているとエラーになる（breaking）。fast mode を ON にした新しいセッションは、Opus 5.6 で fast が使えない環境では Opus 5.5 に留まる。
- **なぜ今話す価値があるか**: 社内の Claude（Team）利用者全員の既定モデルと effort が 12/21 に黙って変わった。「遅くなった / 浅くなった」と感じた人に何を確認すればよいかを、年明けすぐに共有する価値がある。
- **15 分構成案（たたき台）**:
  1. （4 分）何が自動で変わったか: 既定モデル、保存済み 5.5 の選択の移行、effort が medium に戻る、Sonnet 5.6 は thinking 常時 ON
  2. （6 分）デモ: `/status`・`/model` で今のモデルを確認 → `/effort` で戻す → 同じ小タスクを `/model claude-opus-5-5` と 5.6 で比べる（比べるのは所要時間と指摘内容。採点のような比較はしない）
  3. （5 分）チームの設定の見直し: `CLAUDE_CODE_EXTRA_BODY` の thinking 設定、settings でのモデル固定、skill / command の `model: opus` の扱い
- **注意点**:
  - 料金は一次情報同士で食い違う。リリースノートは「Opus 5.6 $4/$20、Sonnet 5.6 $2/$10 per Mtok」。changelog 記事は "match the 5.5 models"。スライドには載せない。
  - 性能の主張（"work for hours with little steering" 等）は公式の言い回しとして引用するにとどめる。社内での体感差は推測扱い。
  - `Shift+Up/Down` での effort 変更は、subscription / API キー利用者には v2.1.311 からある（docs）。新しいのはクラウド事業者向けの対応だけなので「新機能」と言わない。
  - 「Better time estimates」は "on for the Claude API and cloud platforms" とだけ書かれている。Claude Code に効くかは記載なしで、紹介しない。
  - API 側の移行事項（Structured Outputs v2 で `schema_enforcement_failed` が新設され、スキーマ一致が保証されなくなった（breaking）／thinking summary はストリームされない／Opus 5.6 は既定で data retention が必要で、ZDR の組織は要確認）は、社内の API 利用が確認できないので本枠では 1 行まで。単独枠にすると、12/10 の Async tools 却下と同じ理由で通らない見込み（推測）。
  - Team の既定が Opus 5.6 という点は docs の表が根拠。changelog 記事は "paid plans" とだけ書き、Team を名指ししていない。
  - TOP2 `/code-review` と同じ回に並べるなら、「effort を明示する」の 1 行と重なる。
- **根拠 URL**:
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.354
  - https://claude.com/changelog/claude-opus-5-6-and-sonnet-5-6
  - https://code.claude.com/docs/en/model-config （「Use Claude Code v2.1.354 or later with Opus 5.6 and Sonnet 5.6」、既定モデルの表、effort の解決順）
  - https://claude.com/changelog/claude-sonnet-5-6-thinking-always-on （ページは取得していない。changelog 一覧で存在とタイトルを確認）
  - https://claude.com/changelog/structured-outputs-v2
  - https://claude.com/changelog/claude-opus-5-6-data-retention
- **参考の自己採点（critic 未照合）**: 新しさ 5 / 実務 5（Claude Code 利用者全員）/ 15 分 4 / デモ 3（モデル比較は結果がぶれやすい）= 17 前後（推測）

---

## 見送ったもの（候補にしていない）

- Claude Code v2.1.354 の「connector へのローカルファイル送信 / `connector-downloads`」: 12/21 に却下した「Transfer files with connectors」の Claude Code 版。Team は Owner の File transfers 有効化が必要という却下理由が残る。Owner 確認リストに足すのみ。
- Claude 3D Builds（beta、12/21）: 開発業務と関係ない。
- Claude Duet のモデル・effort 選択（12/21）: Duet は 12/11 に却下済み。
- Admin API の Claude Academy enrollments: Enterprise 向け。
- Better time estimates（12/21）: API とクラウド事業者向け。単独では話にならない。

---

## 既出候補の更新

- **TOP2 `/code-review`（案 A = 2.1.352 固定）**: v2.1.354 で「`/code-review --base <branch>` が自分の変更ではなくそのブランチをレビューしてしまう」不具合が修正された（regression in 2.1.349）。**2.1.352 固定のデモでは `--base` を使わない**（使うなら 2.1.354 以上）。あわせて、2.1.354 以上でデモする場合は Opus 5.6 で effort が medium から始まるので、`/code-review high` のように effort を明示する方針がより重要になる。Code Review（マネージド）に repository ごとの月額上限が追加されたが、これはローカル版とは別。
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.354
- **TOP3 許可確認との付き合い方**: v2.1.354 の変更。
  - `sandbox.filesystem.ask` を追加: sandbox 内のコマンドが、許可確認で許すまで開けないパスを指定する。sandboxing docs の概要ページには記載が見当たらない（reference は未確認）。
  - `/permissions` で project の保存済みルールが表示されないことがある不具合を修正 → `/permissions` デモは 2.1.354 以上が無難（推測）。
  - MCP の deny / ask ルールに `C:/` パスがあり引数名がないとき、警告が出ない不具合を修正。Claude が保存したルール（`Write(path)` の deny 等）が効かないときに Claude へ伝わらない不具合も修正。
  - managed の `PostToolUse` hook が出力を書き換えても、失敗した tool call は失敗のまま扱われるように変更。
  - どれも想定問答向き。スライドは増やさない。
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.354
- **TOP1 Flutter 3.50 移行**: stable 3.50.4（release_date 2026-12-21、Dart 3.14.4）。
  - gen-l10n / material_ui の追加修正はない。
  - Android: HCPP + Impeller Vulkan で platform view の上に描くと GPU メモリが毎フレーム増える件（#194406）を修正。interactive な `flutter pub`（`flutter pub cache clean` 等）が止まる件（#197031）を修正。
  - **ローカルのデバッグツール（`dwds` / `dds` / `devtools_shared` / `sse`）が `Host` / `Origin` / `Sec-Fetch-Site` を検証していなかった件（#198472）を修正**。CVE / アドバイザリ / 深刻度の記載はない。修正後は、ループバック以外からの cross-origin アクセス（`Host` を書き換えるリバースプロキシ等）が既定で 403 になる。必要なら `originCheck` / `allowedOrigins`、対応箇所では `--disable-service-origin-check` を使う。flutter コマンドのどこでこれを指定できるかは未確認。
  - 結論の文言は「3.50.2 以上、上げるなら 3.50.4」に更新を提案する。デモ（3.50.1 で ja 失敗 → 新しい版で直る）の切替先を 3.50.4 にするかは、リハーサルで決める。
  - **周知候補**: Web をリモート / リバースプロキシ越しにデバッグしている人は、3.50.4 で 403 になり得る（推測を含む）。
  - https://raw.githubusercontent.com/flutter/flutter/stable/CHANGELOG.md
  - https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json
  - https://github.com/flutter/flutter/issues/198472 （取得結果は PR の内容。beta / stable への cherry-pick #198900 / #198901 は 12/18 マージ）
  - https://raw.githubusercontent.com/dart-lang/sdk/stable/CHANGELOG.md （3.14.4 は 2026-12-15、`dart2wasm` の修正 1 件）
- **次点 VS Code（ターミナル読み取り + Fix / Resolve）**: v2.1.354 の変更。
  - new look に任意のシステム通知（`claudeCode.systemNotifications`）を追加。
  - メッセージ欄から数字キーで許可確認に答えられない不具合を修正（#117825 / #118211）。
  - ターミナルの diff を保存して受け入れるとき、Claude の編集や手入力が消える場合がある不具合を修正。
  - Rewind / fork 周りの修正が複数。
  - デモは 2.1.354 以上を推奨（推測）。
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.354
- **Remote Control（保留 12）**: v2.1.354 で修正 4 件＋1 件。
  - 起動に失敗すると、戻ってきたセッションの worktree と未 push のコミットが消える不具合を修正。
  - `claude remote-control` から送ったファイルがモバイルアプリで開けない不具合を修正。
  - スリープ明けにセッションが終了したままになる不具合を修正。ほか。
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.354
- **Gemini agent と minis（保留 13）**: 検索結果の要約（二次）では、workspaceupdates の 12/16 の記事で、Business Starter / Standard / Plus の**既存顧客は 12/16 から管理者の opt-in で順次提供、2027-01 まで拡大**とされる。一次情報（workspaceupdates.googleblog.com）は ENOTFOUND で本文は未確認。断定しない。
- **Skills over MCP（保留 13）**: 12/19 以降に一次情報の変化は見つからなかった。

---

## 取得できなかった URL

- ENOTFOUND:
  - https://workspaceupdates.googleblog.com/2026/12/bringing-gemini-agent-and-new-admin-controls-to-Google-Workspace-Business-plans.html （ネットワーク許可リストに追加が必要。以降、Google 系は試していない）
- 取得できたが一部だけ:
  - https://github.com/anthropics/claude-code/releases （一覧は 100,000 文字まで。v2.1.354 の全文はタグのページで取得）
  - https://code.claude.com/docs/en/model-config （100,000 文字まで）
  - https://raw.githubusercontent.com/flutter/flutter/stable/CHANGELOG.md （先頭 100,000 文字。3.50.4 節は取得済み）
- リダイレクト: https://support.claude.com/en/articles/12138966-release-notes → https://claude.com/changelog（そちらで取得）
- 試していない: https://claude.com/changelog/claude-sonnet-5-6-thinking-always-on 本文、https://code.claude.com/docs/en/sandbox-reference （`sandbox.filesystem.ask` の記載確認）
