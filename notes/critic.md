# critic レビュー（2026-12-23 JST 実行）

- 対象: notes/trend-scout.md（新規 0 件、周知候補 1 件、既出更新、見送り）、notes/practitioner.md（新規 1 件、既出更新、見送り）
- 照合元: CLAUDE.md、backlog.md、reports/2026-12-22.md、下記の一次情報（原文を取得して照合）
- **結論**
  - 新規候補（advisor → サブエージェント）は**却下**。参考点は 3/2/3/3 = 11。周知 1 投稿で足りる。
  - 周知候補（advisor の 1/5 既定 OFF）は**採用可**。日付・環境変数名・最低版 2.1.353 は原文と一致した。ただし周知文には「Team も対象」と明記すること（trend-scout のメモには書かれていない）。
  - 既出更新は 4 件とも原文と一致。直すのは次の 2 点だけ。
    - #15566 は構成に足さない（backlog のメモ 1 行だけにする）
    - Projects messaging の「Team は不明」を訂正する。docs に「Pro / Max / Ultra のみ」と明記されている。

---

## 1. 新規候補（practitioner）: Claude Code の advisor が 1/5 に止まる → 強いモデルのセカンドオピニオンをサブエージェントで置き換える

**判定: 却下**（参考点: 新しさ 3 / 実務 2 / 15分 3 / デモ 3 = **11**。practitioner の自己採点 13 から 2 点下げた）

### 既出チェック
- 過去テーマ 3 件とは被らない。
- backlog とは 2 件と重なる。
  - **TOP2 `/code-review`（16）と目的が重なる。**
    - TOP2 は「PR を出す前のセルフレビュー」。本案のデモ（完了前に Opus に読み取り専用で指摘させる）は、利用者から見ると同じ「出す前に強いモデルに見てもらう」になる。
    - `/code-review` の方が専用コマンドで、重要度ラベルと `--fix` が付く。同じ回に並べると、本案が劣化版に見える。
    - 重なりは「同じ回ならどちらかに寄せる」程度ではない。主目的がほぼ同じ。
  - 構成 3（`.claude/agents/` にコミットしてチームに配る）は、保留 10 点の「チームの Claude Code の道具をリポジトリで配る」と重なる。

### 根拠チェック（原文確認済み）
- changelog（12/21、Deprecated）
  - 本文: 1/5 に CLI / Desktop / VS Code で止まる。"Anthropic's own API and apps, except Claude Enterprise in AWS Marketplace" が対象。
  - アカウント種別のタグ: Individual / Team / Enterprise / API。
  - 代替として "you can ask Claude to use a subagent with that model" と書かれている。`/model` には触れていない。
  - 環境変数名と最低版は、changelog には書かれていない（docs にある）。
- docs/advisor
  - 推奨は「`/model` で強いモデル 1 つ」。
  - 比較表（advisor / opusplan / subagents / `/model`）、`/advisor off`、`CLAUDE_CODE_DISABLE_ADVISOR_TOOL`、feature flag の要件は、practitioner の記述どおり。
- docs/sub-agents
  - モデルの優先順位（呼び出し時の `model` → frontmatter → `CLAUDE_CODE_SUBAGENT_MODEL` → メイン）、`effort` / `tools` の frontmatter、`@agent-<name>`、`.claude/agents/` は、practitioner の記述どおり。
- **practitioner の「Team を含む」**: 本文に Team の文字はない。タグに Team があり、docs の対象が "Claude subscriptions" なので、Team は対象と読める。結論は正しいが、根拠は「タグと docs」と書くこと。

### 却下理由（具体的に）
1. **新しいのは「機能が終わる」告知だけで、話の中身は既存機能。**
   - サブエージェントの `model` 指定は前からある。practitioner 自身もそう書いている。
   - 新しさ 5 の根拠は「終わる告知」だけなので 3 とした。backlog の `/doctor prompt-audit`（新しいのは changelog 2 行だけ → 新しさ 3〜4）と同じ扱い。
2. **advisor を知らない大多数の参加者にとって、冒頭 3 分は「使ったことのない機能が終わる」話になる。**
   - advisor は実験機能で、有効にするには `/advisor`・`advisorModel`・`--advisor` のどれかで明示的に設定する必要がある（docs）。
   - feature flag の取得も必要で、telemetry OFF の環境では動かない（docs）。
   - そのため利用者は少ないと推測する。「置き換え」という切り口が、ほとんどの聴衆に響かない。実務は 2。
3. **デモの筋書きの前提が社内に合わない。**
   - デモは「Sonnet をメインに → Opus のサブエージェントで確認」。しかしこれは「安いメイン + 強い advisor」でコストを抑えたい場合の話（docs の Pairing 表）。
   - 社内の既定は Opus 5.6（12/22 レポート）で、Team は API 課金ではない。わざわざ Sonnet に下げる動機が、聴衆に伝わりにくい。
4. **「完了前に確認」の流れが docs どおりに動くか不明（デモのリスク）。**
   - sub-agents docs によると、fork mode は既定 ON（v2.1.302 以降）。fork mode が ON の間、対話セッションの Claude は `web-fetch` 以外のサブエージェントを待てない。
   - そのため、「完了宣言の前にレビュー結果を受け取って直す」という同期的な流れは、思いどおりにならない可能性がある（推測。リハーサルしないと分からない）。
   - 防ぐには `CLAUDE_CODE_FORK_SUBAGENT=0` などの説明が要り、前提説明がさらに増える。15 分は 3。
5. **「読み取り専用 `tools`」は docs の例をそのまま使えない。**
   - docs の code-reviewer の例は `tools: Read, Grep, Glob, Bash` で、"It can change files through Bash" と書かれている。
   - 読み取り専用にするなら `Read, Grep, Glob` に絞る必要がある。しかし `git diff` を見せたいなら Bash が要るので、矛盾する。

### 周知で足りるか
**足りる。** 利用者に必要な行動は 2 つだけ。
- `/advisor` で設定を確かめる。
- 続けたいなら環境変数を設定する。不要なら何もしない（`/advisor off` で明示的に切ってもよい）。

サブエージェントの雛形を配りたいなら、TOP2 の構成 3 に 1 行（「`/code-review` 以外の観点が欲しいなら `.claude/agents/` に Opus のレビュー役を置ける」）入れる程度で足りる。ただし構成 3 の時間を圧迫するなら入れない。

### 出し直し条件（参考）
- 社内に advisor 利用者が一定数いると分かった場合
- かつ、TOP2 と別の回で、主題を「`/code-review` が拾わない観点（設計判断・移行計画）のレビュー役サブエージェント」に変えた場合

この 2 つがそろえば 13 程度（推測）。

---

## 2. 周知候補（trend-scout）: advisor が 2027-01-05 UTC に既定 OFF

**判定: 採用可（周知として）。** ただし、下の訂正・補足を入れること。

| 照合項目 | trend-scout の記述 | 原文 | 判定 |
|---|---|---|---|
| 停止日 | サブスクリプション / Console は 1/5 UTC、AWS Marketplace 課金の Enterprise は 1/20 | docs の WARNING と一致 | 一致 |
| 対象（Team を含むか） | 記載なし | changelog のタグに Team あり。docs は "Claude subscriptions"。本文は「Anthropic's own API and apps（AWS Marketplace の Enterprise を除く）」 | **Team を含む。周知文に明記すること** |
| 対象の画面 | 記載なし | CLI / Claude Desktop / VS Code（changelog） | 周知文に足す |
| 続けるときの変数 | `CLAUDE_CODE_ENABLE_DEPRECATED_ADVISOR=1`、設定後に再起動 | docs と一致（"set ... to `1`, then restart Claude Code"） | 一致 |
| 最低版 | 2.1.353 以上 | docs "The variable requires Claude Code v2.1.353 or later" | 一致 |
| 自分で止める方法 | `/advisor off`。完全に無効にするなら `CLAUDE_CODE_DISABLE_ADVISOR_TOOL=1` | docs と一致。無効にすると `/advisor` が使えなくなり、`advisorModel` は無視され、`--advisor` も効かなくなる | 一致 |
| 推奨 | `/model` で強いモデル 1 つ | docs は `/model`。changelog はサブエージェントを挙げる | 一致（両方書いてよい） |
| 使用量 | 再び有効にした分はプランの上限に数えられる | changelog は "count toward your plan's usage limits or are billed"。docs では、Fable を advisor にすると usage credits 課金になるプランがある | 概ね一致。Fable の例外は省略してよい |
| 影響を受ける人 | 設定した人だけ（推測） | changelog は「設定した人だけ」とも「全員」とも書いていない。docs では、有効にする手段は `/advisor`・`advisorModel`・`--advisor` の 3 つ | **推測のまま書く。断定しない** |

補足（任意）:
- docs の注記によると、Claude Platform on AWS と Claude Models on Google Cloud（Anthropic managed）は「1/20、2.1.353 以上」で止まる。社内の Team には当たらないので、周知文には入れなくてよい。
- 2.1.355 / 2.1.356 のノートには、advisor の記載がない。

周知文の案（1 投稿）:
> 【Claude Code 利用者へ】実験機能の advisor が 2027-01-05 UTC（JST 1/5 9:00）に止まります（Team も対象。CLI / Desktop / VS Code）。`/advisor` を設定していた人だけが対象です。続けたい場合は Claude Code 2.1.353 以上で `CLAUDE_CODE_ENABLE_DEPRECATED_ADVISOR=1` を設定して再起動してください。公式の推奨は `/model` で強いモデルを 1 つ選ぶこと、またはサブエージェントにセカンドオピニオンを頼むことです。

---

## 3. 既出候補の更新の照合

### 3-1. GitHub MCP Server v2.4.2（12/22）→ Dependabot 棚卸し（保留 14）
**判定: 記述は正確。点は据え置き 14。backlog のメモに 1 行足す。**
- PR #4201 は 12/21 に merge された。原文で確認した内容:
  - 対象は `list_dependabot_alerts` / `list_code_scanning_alerts` / `list_secret_scanning_alerts` の 3 つ。
  - 任意の `fields` 配列でフィールドを選べる。入れ子はドット記法で指定する。
  - PR の説明は "A modest listing can exceed hundreds of thousands of characters"。
  - Dependabot の出力に `created_at` / `updated_at` が加わった。
  - `fields` を省略すれば、従来どおり全部が返る（opt-in）。
- **trend-scout の「フラグ名は未確認」は、`fields` には当てはまらない。**
  - PR #4201 にはフラグや gating の記載がない。`fields` は引数を渡すだけで使える。
  - 名前が書かれていないのは、#4165（raw patch）・#4178・#4153・#4186 の opt-in の方。
- リリースページには、`update_dependabot_alert` と dependabot toolset の変更はない（両者とも一致）。
- backlog に足す 1 行の案: 「v2.4.2（12/22）で一覧ツールに `fields`（#4201、opt-in、フラグ不要）。デモの一覧は `fields` で絞る。デモは v2.4.2 以上で」。
  - 実際に出力が短くなるかは、リハーサルで確かめる（推測）。
- 点が動かない理由: 保留の理由（dependabot toolset が opt-in、権限、Backlog MCP との重複）は変わっていない。
- `get_file_blame` を単独候補にしない判断（practitioner）は妥当。
- Copilot を issue に割り当てる前の承認（#4163）は、社内ツールに Copilot がないので無関係。

### 3-2. runner-images #15566 → 次点 15「ランナーイメージの棚卸し」
**判定: 構成には足さない。backlog のメモに「Not planned で Close、追跡しない」の 1 行だけ書く。**
- 原文の確認結果:
  - タイトル: "[Windows] PostgreSQL 14 will be replaced with PostgreSQL 17 on Windows Server 2022 starting January 26, 2027"。12/21 に v-dovchar が起票。
  - ステータスは **Closed as not planned**。閉じた人・日時はページに表示されず、説明のコメントもない。
  - サービス名・`PGROOT` / `PGBIN` / `PGDATA`・対処 3 つは、practitioner の記述と一致。
  - チェックリストは、取得結果ではどれもチェック状態が判別できなかった。「確かな範囲はタイトルだけ」という practitioner の判断は妥当。
- 構成に足さない理由:
  - 「Not planned」で閉じられた告知は、実施されない可能性がある。
  - 先例: #15368（起票者が自分で Close）は 11/27 に「追跡終了」とした。
  - 「1/26 から 17 になる」と 1 行でも書くと、誤情報になり得る。
  - 社内 CI が Windows ランナーと PostgreSQL を使っているかも未確認。
- 同じ内容の issue が改めて Open で起票されたら拾う。

### 3-3. Claude Code 2.1.355 / 2.1.356
**判定: 一致。TOP2 / TOP3 / VS Code に影響なし。**
- GitHub Releases: v2.1.356（12/22 18:45、Latest）と v2.1.355（12/22 05:55）は、どちらも "What's changed / Bug fixes and reliability improvements" だけ。
- docs changelog: 2.1.356 と 2.1.355 はどちらも December 22, 2026 付けで、同じ 1 行だけ。
- TOP2 の 2.1.352 固定、TOP3 の「2.1.354 以上」、VS Code の「2.1.354 以上推奨」は変えなくてよい。
- 注意（推測）: ノートが空なので、挙動が変わっていないとは言い切れない。各候補のリハーサルは、固定した版で行う方針を維持する。

### 3-4. Flutter
**判定: 一致。TOP1 に変化なし。**
- releases_linux.json の確認結果:
  - stable: 3.50.4（2026-12-21T22:22:01Z、Dart 3.14.4）
  - beta: 3.52.0-0.2.pre（2026-12-19T00:41Z、Dart 3.15.0-235.1.beta）
  - これより新しい項目はない。

---

## 4. 見送り判断の妥当性

| 見送り | 判定 | コメント |
|---|---|---|
| Projects can now message each other（12/22、beta） | **妥当。ただし trend-scout の理由を訂正する** | changelog の Account type は "Individual"、Plan は Pro / Max / Ultra。docs（claude-projects#message-another-project）にも "Messages between projects are available on Pro, Max, and Ultra plans." と**明記**されている（Projects 本体は Team / Enterprise も対象）。trend-scout の「Team 除外の明記はない」「Team が対象かは不明」は誤りで、practitioner の「Team は対象外」が正しい。**保留 13 の Owner 確認事項にも足さない**（Team の機能ではないので、Owner に聞いても答えが出ない）。Team に来たら拾う |
| Structured outputs v2 / thinking summary のストリーム停止（12/21） | 妥当（URL は未取得） | API を直接使う人向け。Async tools（12/10 却下）、Opus 5.6 周知（12/22）と同じ理由で一貫している。今回は原文を照合していない |
| Duet のモデル・effort 選択 | 妥当 | Duet は 12/11 に却下済み |
| Next.js v16.6.0-canary.31 | 妥当 | canary。11/30 に却下した RC と同じ扱い |
| Copilot code review の課金（12/30 から既定で organization 負担） | 妥当 | 社内ツールに Copilot がない。根拠も検索スニペットだけ |
| `get_file_blame` の単独候補化 | 妥当 | ローカルなら `git blame` で足りる |

---

## 取得できなかった URL / 照合していないもの
- 取得できたが一部だけ:
  - https://code.claude.com/docs/en/changelog （先頭 100,000 文字。2.1.355 / 2.1.356 の節は取得済み）
  - https://code.claude.com/docs/en/sub-agents （2 回に分けて全体を確認した）
  - https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json （先頭 100,000 文字。最新 5 件は取得済み）
  - https://code.claude.com/docs/en/env-vars の `CLAUDE_CODE_ENABLE_DEPRECATED_ADVISOR` の行（docs 検索の結果では途中で切れていた。advisor ページの記述で照合した）
- 今回取得していない（判定に影響しないため）:
  - https://claude.com/changelog/structured-outputs-v2
  - https://claude.com/changelog/thinking-summaries-no-longer-stream
  - gh / Backlog MCP / Firebase CLI / Next.js のリリースページ（「変化なし」の報告は照合していない）
  - workspaceupdates.googleblog.com（以前から ENOTFOUND）
- 一部のページは WebFetch の要約経由で読んだため、逐語の引用ではないものがある（changelog の advisor ページ、GitHub MCP のリリースページ）。日付・変数名・版番号は docs 原文で照合した。
