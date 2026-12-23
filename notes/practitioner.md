# practitioner 調査メモ 2026-12-23（JST）

- 対象: 前回レポート（reports/2026-12-22.md、12/21〜12/22）の後に出た、または気付いたもの
- 方針: 「明日から業務で試せるか」を優先。backlog の候補・却下欄と過去テーマには重ねない
- **結論: 目立った新ネタなし。** 新規候補は 1 件だけで、点は弱め（自己採点 13 前後、推測）。ほかは既出候補の更新。
  - Claude Code 2.1.355 / 2.1.356（どちらも 12/22）は、リリースノートが "Bug fixes and reliability improvements" の 1 行だけ。TOP2・TOP3・VS Code の構成は変えない。
  - Flutter stable は 3.50.4 のまま（beta は 3.52.0-0.2.pre のまま）。gh v2.108.0・Backlog MCP v0.25.0・Firebase CLI v16.0.1・VS Code 1.151.1（12/19）も変化なし。

---

## 新規候補

### 1. Claude Code の advisor が 1/5 に止まる: 「強いモデルのセカンドオピニオン」をサブエージェントで置き換える

- **概要**:
  - Claude Code の実験機能 advisor（作業の要所で強いモデルに相談するサーバーツール）は deprecated になった。Claude subscription（Team を含む）では **2027-01-05 UTC に既定で OFF** になる（12/21 告知）。
  - 公式の勧めは「`/model` で強いモデル 1 つを選ぶ」こと。告知では、強いモデルのサブエージェントにセカンドオピニオンを頼む方法も代替として挙げている。
  - 移行先として、`.claude/agents/` に `model: opus`・`effort: high`・読み取り専用 `tools` を指定したレビュー役サブエージェントを置き、リポジトリで共有する方法を紹介する。
- **参加者が持ち帰れるもの**: `.claude/agents/second-opinion.md` の雛形 1 枚と、「advisor を使っていたかを `/advisor` で確かめ、1/5 以降どうするか」の判断手順。
- **15 分構成案**:
  1. （3 分）advisor とは何だったか、1/5 に何が起きるか。続けたい人は `CLAUDE_CODE_ENABLE_DEPRECATED_ADVISOR=1`（2.1.353 以上）。完全に切りたい人は `/advisor off` か `CLAUDE_CODE_DISABLE_ADVISOR_TOOL=1`。docs の比較表（advisor / opusplan / サブエージェント / `/model`）で位置づけを説明する。
  2. （8 分）デモ: Sonnet をメインにして小さな修正を進める → 「完了前に `@agent-second-opinion` で確認して」と頼む → Opus のサブエージェントが読み取り専用で指摘を返す。frontmatter の `model` / `effort` / `tools` を画面で見せる。
  3. （4 分）チームで配るとき: `.claude/agents/` にコミットする。モデルの優先順位（呼び出し時の `model` 引数 → frontmatter → `CLAUDE_CODE_SUBAGENT_MODEL` → メイン）。使用量は plan の上限にかかる。
- **注意・弱み（正直な評価）**:
  - サブエージェントの `model` 指定は前からある機能。新しいのは advisor 終了の告知だけで、「新機能」とは言わない。
  - 社内で advisor を使っている人が何人いるかは不明。実験機能で、feature flag の取得が要る（telemetry OFF では動かない）ため、利用者は少ないと推測する。使っている人が少なければ、勉強会ではなく周知 1 行（「1/5 に advisor が止まる。使っていた人は `/model` かサブエージェントへ」）で足りる。
  - TOP2（`/code-review`）の「PR 前のセルフレビュー」と目的が重なる。同じ回に出すならどちらかに寄せる。
  - 自己採点（推測）: 新しさ 4 / 実務 2 / 15 分 4 / デモ 3 = 13 前後。advisor 利用者が一定数いれば実務 3 で 14。
- **根拠 URL**:
  - https://claude.com/changelog/claude-code-advisor-turns-off-by-default （12/21、Team を含む。CLI / Desktop / VS Code が対象）
  - https://code.claude.com/docs/en/advisor （終了日、`CLAUDE_CODE_ENABLE_DEPRECATED_ADVISOR`、`/advisor off`、`CLAUDE_CODE_DISABLE_ADVISOR_TOOL`、比較表）
  - https://code.claude.com/docs/en/sub-agents （`.claude/agents/`、frontmatter の `model` / `effort` / `tools`、`@agent-<name>`、モデルの優先順位）
- **周知として（勉強会と別に）**: 「1/5（UTC）に advisor が既定 OFF。`advisorModel` を保存している人は注意」を Claude Code 利用者に 1 行で流す価値はある。

---

## 既出候補の更新

### Dependabot のアラート棚卸し（保留 14）— GitHub MCP Server 2.4.2（12/22）
- PR #4201（12/21 merge）で、`list_dependabot_alerts` / `list_code_scanning_alerts` / `list_secret_scanning_alerts` に任意の `fields` 引数が付いた。
  - 例: `number`、`dependency.package.name`、`security_vulnerability.first_patched_version`、`security_advisory.severity`。ドット記法で入れ子を指定する。
  - PR の説明では、一覧が「数十万文字」になり、クライアントがファイルに書き出すしかなくなる問題を避けるためのもの。Dependabot の出力に `created_at` / `updated_at` も足された。
- 実務への効き: 構成案のデモ（一覧 → 根拠集め → dismiss 下書き）で、まず `fields` で絞った一覧を出す 1 手を入れると、出力が短くなり画面で見せやすい（推測）。点は動かさない。
- 同じ版で `get_file_blame` が Insiders mode なしで使えるようになった。ただしローカルの Claude Code なら `git blame` で足りるので、単独候補にはしない。
- 根拠: https://github.com/github/github-mcp-server/releases/tag/v2.4.2 、 https://github.com/github/github-mcp-server/pull/4201

### GitHub Actions ランナーイメージの棚卸し（次点・条件付き 15）— #15566（12/21 起票）
- Windows Server 2022 イメージで、PostgreSQL 14 が 17 に置き換わる。**2027-01-26 から展開開始、完了まで数日。**
  - サービス名は `postgresql-x64-14` → `postgresql-x64-17` に変わる。`PGROOT` / `PGBIN` / `PGDATA` は `\14` → `\17` になる。
  - サービスは既定で停止・無効のまま。ユーザー名とパスワードは変わらない。
- 対処: 次の 3 つのどれか。
  - `PGBIN` / `PGROOT` / `PGDATA` の環境変数を使う。
  - サービスは `Get-Service -Name postgresql*` で探す。
  - 14 が必要ならワークフロー内でインストールするか、`postgres:14` コンテナを使う。
- ステータスは "Closed as not planned" で、告知 issue としては珍しい。撤回か整理かは不明なので、「1/26 から確定」とは断定しない。本文のチェックリストに他 OS もあるが、確かな範囲はタイトルの Windows Server 2022 だけ。
- 「`-latest` ラベルの棚卸し」構成に 1 行足す程度。社内 CI が Windows ランナー + PostgreSQL を使っていなければ無関係。
- 根拠: https://github.com/actions/runner-images/issues/15566

### TOP2 `/code-review` / TOP3 許可確認 / 次点 VS Code — 変化なし
- 2.1.355 / 2.1.356 のノートは "Bug fixes and reliability improvements" だけ。デモの版（TOP2 は 2.1.352 固定、VS Code は 2.1.354 以上推奨）は変えない。
- 根拠: https://github.com/anthropics/claude-code/releases 、 https://code.claude.com/docs/en/changelog

### TOP1 Flutter 3.50 — 変化なし
- stable は 3.50.4（2026-12-21 UTC）のまま。beta は 3.52.0-0.2.pre（12/19）のまま。
- 根拠: https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json

### Gemini agent と minis（保留 13）— 一次情報は今回も読めず
- Web 検索の結果スニペットでは、workspaceupdates の 12/16 付け記事に次の内容がある。それ以上は確かめられていない。
  - Business Starter / Standard / Plus の新規顧客に 12/11 から順次、2027-01 までに展開
  - 既存顧客は 12/16 から管理者 opt-in
- 本文はどちらも ENOTFOUND で読めなかった（workspaceupdates.googleblog.com と blog.google）。点は据え置き。

### 見送り（候補にしない）
- Projects can message each other（12/22）: 対象は Pro / Max / Ultra で Team は対象外。
- Duet のモデル・effort 選択、Structured outputs の変更、thinking summary のストリーミング停止（いずれも 12/21）: Duet は却下済み。残りは API 直利用向けで、Team プランの社内には当たらない（前回の Opus 5.6 周知で扱い済み）。
- Copilot code review の課金が 12/30 から既定で organization 負担になる件（検索スニペットのみ）: 社内ツールに Copilot はない。

---

## 取得できなかった URL
- ENOTFOUND:
  - https://workspaceupdates.googleblog.com/2026/12/bringing-gemini-agent-and-new-admin-controls-to-Google-Workspace-Business-plans.html?m=1
  - https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion
  - この 2 ホストを読むには、セッションのネットワーク許可リストへの追加が必要。
- 取得できたが一部だけ: https://code.claude.com/docs/en/changelog （先頭 100,000 文字。2.1.355 / 2.1.356 の節は取得済み）、 https://code.claude.com/docs/en/sub-agents （先頭 100,000 文字）、 releases_linux.json（先頭 100,000 文字）
- 今回は試していない（以前から ENOTFOUND が続いているため）: github.blog、code.visualstudio.com、devblogs.microsoft.com、docs.github.com、firebase.google.com
