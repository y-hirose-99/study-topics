# practitioner 調査メモ（2026-12-04 JST 実行分）

- 対象期間: reports/2026-12-03.md（12/3 朝 JST）以降
- 結論: **新規候補 0 件。** 12/3 以降の一次情報は Claude Code 2.1.335 / 2.1.336（ともに 12/3）が中心で、単独で 15 分の「持ち帰れる」枠になるものはなかった。既出候補の更新が 6 件ある。
- 定番 Tips での穴埋めはしていない。

---

## 新規候補

なし。

### 見送った新情報（参考スコアと理由）

| 情報 | 日付 | 根拠 | 参考スコア（新/実/15/デモ） | 見送り理由 |
|---|---|---|---|---|
| `claude mcp add --web`（リモート MCP サーバーを claude.ai のコネクタとして端末から追加、有料プラン） | 12/3（2.1.335） | changelog | 5/2/3/2 = 12 | changelog の 1 行のみ。mcp.md 内に `--web` の説明は見つからなかった（ページが長く全文は確認しきれていない）。Team / Enterprise では custom connector の追加は Owner のみ、という記述が検索結果の要約にあったが、support の記事本文は取得していない（未確認）。Team の一般メンバーが使えるかが不明でデモ不成立の恐れ |
| `/claude-api harness-audit`（旧モデル向けに書いたエージェント実装の点検と diff 提案） | 12/3（2.1.335） | changelog | 5/1/3/3 = 12 | API で自前エージェントを書いている人だけが対象。社内にそういうコードがあるか不明 |
| 2.1.335 / 2.1.336 の操作改善（fullscreen でファイルパスをクリックして横に表示、`/help` 検索、`/model` などの Tab 補完、`src/**/*.ts` 形式の Glob 高速化、WebFetch の 30 秒無応答で打ち切り） | 12/3 | changelog | 5/3/2/3 = 13 | 小粒の寄せ集めで軸がない。定番 Tips 枠と同じ扱いで見送り |
| `Interrupt` hook event（ターン中断時に誰が止めたかを返す） | 12/3（2.1.335） | changelog | — | 単独では薄い。許可確認の枠（TOP3）とも主題が違うので入れない |
| Claude: Team / Enterprise の Owner がモバイルアプリからのアクセスを制限・ブロックできる | 12/2 | claude.com/changelog | — | 管理設定で勉強会ネタではない。Owner 確認事項に足すかはリード判断 |

---

## 既出の更新

### 1. TOP1 `/code-review` + `/loop`（デモ手順に影響あり）
- **`--fix` の後は `/rewind` で戻さない。** docs（code-review-local.md）に「ターミナルでは review はバックグラウンドの subagent で動き、`--fix` の編集は checkpoint の外で行われる。`/rewind` で戻るのは会話中に Claude が編集したファイルだけで、review が編集した他のファイルは残るので git で戻す」とある。デモのやり直しは `git checkout .` / `git stash` で行う段取りにする。いつ docs に入った記述かは未確認。
- 2.1.336（12/3）: VS Code で、`/code-review` など subagent で動く skill の結果がウィンドウのリロード後に消える不具合を修正。デモ版を 2.1.332 に固定するなら、**VS Code ではデモ中にリロードしない（またはターミナルでデモする）**。2.1.332 にこの不具合があるかは推測（修正が 2.1.336 なので残っている可能性が高い）。
- 2.1.335（12/3）: 「変更に触れていないフォルダにだけ REVIEW.md がある repo で、対象なしの `/code-review` が "REVIEW.md wasn't followed" と出す」不具合を修正。changelog 側は REVIEW.md を扱う前提の記述が続いている一方、docs は今日も「It doesn't read `REVIEW.md`.」のまま。**デモは 2.1.332 固定・REVIEW.md 不使用の方針を維持**でよい。
- 参考: docs 上、ルールは CLAUDE.md に書く、`-p` 実行でも CLAUDE.md に従う、の記述は変わらず。

### 2. TOP3 許可確認との付き合い方（MCP の deny 書式が一次情報で確認できた）
- permissions.md「Tool name wildcards」: **deny / ask ルールはツール名の位置に glob を書ける**（例: `"mcp__*"` で全 MCP ツールを拒否）。**allow の glob は `mcp__<server>__` の後ろだけ**（例: `mcp__github__get_*`）。`"*"` や `"mcp__*"` のような allow は無視され何も許可しない。
- 同ページ「What a Bash rule doesn't match」の表（`Bash(rm *)` は `/bin/rm` や `bash -c 'rm …'` を止めない、deny は security boundary ではない、厳密に止めるなら sandbox）は「deny を書く理由」パートの注意として 1 枚入れると誤解を防げる。
- 2.1.336: auto mode がより多くの Bash / PowerShell コマンドを審査するよう変更（auto mode は社内で有効な場合のみ触れる方針のまま）。VS Code の「allow all edits」の文言が「削除も許可する」と明示するよう変更。
- 2.1.335: `Interrupt` hook event 追加。本枠には入れない。

### 3. Backlog MCP Server（保留のまま）
- v0.24.2（12/3）は「`get_issue_context` の tool factory を export（#306）」のみ。利用者から見た変化はないと推測（PR 本文は未確認）。
- **未確認だった「書き込み抑止の deny 書式」が解決**: 上記のとおり deny はツール名 glob が使える。例として `"mcp__backlog__add_*"`, `"mcp__backlog__update_*"`, `"mcp__backlog__delete_*"` を deny に入れる形になる。ただし `backlog` 部分は `claude mcp add` で付けたサーバー名、`add_` / `update_` / `delete_` は README のツール名の接頭辞に依存するので、リハーサルで `/mcp` のツール一覧と突き合わせること（ツール名の網羅は未確認）。
- 点は据え置き（社内許可が前提のまま）。

### 4. VS Code 拡張「Fix with Claude Code」「Resolve Merge Conflicts」（スクリーンショットの作り直しに注意）
- 2.1.335: new look のモードメニューで「Edit automatically」→「Accept edits」に改名。`claudeCode.newLook` がチェックボックスに。Windows のショートカットが Alt+Y / Shift+Alt+Y に変更。
- 2.1.336: 提案 diff の各変更のゴミ箱アイコンが折りたたみ（シェブロン）に変更、Claude ボタンが前回のセッションタブに戻るよう変更 ほか多数。
- 既存スライドに旧 UI のスクリーンショットや「Edit automatically」の文言があれば差し替え。機能自体の変更は見当たらない。

### 5. cloud scheduled task の One-time / Custom（保留のまま）
- 2.1.335: cloud session が repo の `.claude/skills` にある plugin / mod を読み込むようになった（`../` で plugin フォルダの外を参照する hook は失敗し、シェルコマンドをブロックし得る）。`/schedule` が組織の self-hosted 環境を一覧に出さない不具合の修正。
- 2.1.336: `/schedule` で作った cloud scheduled task が夏時間の切替で 1 時間ずれる不具合を修正（日本は夏時間なし。海外拠点のタイムゾーンで作る人がいなければ触れなくてよい）。web 版でタスクの GitHub トリガー編集時のリポジトリメニュー改善。`BASH_DEFAULT_BACKGROUND_TIMEOUT_MS` 追加。
- 「cloud スレッドには permission rules / hooks が効かない」とした backlog の記述（Projects 枠）と、「cloud session が repo の `.claude/skills` を読む」は別の話。混同させない。

### 6. GitHub Actions ランナーイメージ（次点・条件付きのまま）
- runner-images #15456（12/3 起票）: `macos-15` 系（`macos-15`, `-xlarge`, `-intel`, `-large`）の非推奨化を告知。非推奨開始 2027-08-02、ブラウンアウト 2027-11-01〜11-25 に計 8 回、廃止 2027-11-29。移行先は `macos-26` / `macos-latest`（`macos-latest` は OS が変わり得るので固定推奨の注記あり）。Flutter の iOS ビルドを `macos-15` で回している場合に関係するが、期限が遠いので 1 行の補足に留める。

### 変化なし（確認済み）
- Flutter: stable CHANGELOG の最新は 3.50.1。3.50.2 は未リリース（TOP2 の構成は 12/3 決定のまま）。
- gh: v2.106.0 のまま（`gh event` は preview のまま）。
- GitHub MCP Server: v2.3.0 のまま。
- claude-code-action: v1.0.292（12/1）、v1.0.293 / v1.0.294（12/3）が出たがリリースノートなし。中身は未確認。

---

## 根拠 URL（実際に取得できたもの）
- https://code.claude.com/docs/en/changelog （2.1.335 / 2.1.336、先頭 10 万字）
- https://code.claude.com/docs/en/code-review-local.md
- https://code.claude.com/docs/en/permissions.md （「Tool name wildcards」「What a Bash rule doesn't match」）
- https://code.claude.com/docs/en/mcp.md （一部。`--web` の記述は見つからず）
- https://claude.com/changelog （support.claude.com/en/articles/12138966-release-notes からのリダイレクト先）
- https://github.com/nulab/backlog-mcp-server/releases
- https://github.com/actions/runner-images/issues/15456
- https://github.com/actions/runner-images/issues?q=is%3Aissue+label%3AAnnouncement+sort%3Acreated-desc
- https://raw.githubusercontent.com/flutter/flutter/stable/CHANGELOG.md （先頭 10 万字）
- https://github.com/cli/cli/releases
- https://github.com/github/github-mcp-server/releases
- https://github.com/anthropics/claude-code-action/releases

## 取得できなかった URL / 確認できなかったこと
- https://github.blog/changelog/ （ENOTFOUND。ネットワーク許可リスト外と推測）
- https://github.com/flutter/flutter/releases （取得はできたが 2024 年の beta しか表示されず役に立たない。CHANGELOG で代替）
- https://github.com/dart-lang/sdk/releases （「リリースなし」と表示。Dart の更新は未確認）
- `claude mcp add --web` の docs 記述（mcp.md・cli-reference.md の取得範囲では見つからず）
- support.claude.com の custom connector 記事本文（検索結果の要約のみ。本文は未取得）
- 前回までに ENOTFOUND だったため今回試していない: workspaceupdates.googleblog.com、docs.github.com、docs.cloud.google.com、nextjs.org、blog.cocoapods.org、nulab.com / developer.nulab.com、modelcontextprotocol.io、firebase.google.com / flutter.dev（Google Workspace / Gemini の 12 月の更新は今回も確認できていない）

## 運用メモ
- 今回も全ツール呼び出しで PostToolUse フックのエラーが出た（`/root/.claude/hooks/wf-collector.py` が見つからない、`base64: invalid input`）。調査への影響はなし。
