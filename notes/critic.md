# critic 判定メモ 2026-12-24（JST）

- 対象: notes/trend-scout.md、notes/practitioner.md（どちらも新規候補 0 件）
- 突き合わせ: CLAUDE.md、backlog.md、reports/2026-12-23.md（あわせて reports/2026-12-22.md の見送り欄）
- 照合した原文: 下の各項目の URL（すべて今回 WebFetch で取得した）

## 結論（要約）

| 論点 | 判定 |
|---|---|
| (1) 「新規なし」の判断 | **妥当**。見落としとして挙げるべき一次情報は見つからなかった |
| (2-a) Backlog MCP v0.26.0 `get_pull_request_diff` を保留 16 のメモに足す | **採用可**（メモに足すだけ。**点は 16 のまま**）。practitioner の「引数名と上限は確認できなかった」は README で埋まる（下記） |
| (2-b) Claude Code 2.1.357 は中身なし | **妥当**（GitHub Releases・docs changelog とも 1 行だけ。2.1.358 以降はない） |
| (2-c) その他変化なし | **妥当**（gh v2.108.0、GitHub MCP Server v2.4.2 は critic も確認。Flutter・Firebase・ランナーイメージは未照合） |
| (3) 見送り: Better time estimates | **妥当**。そもそも 12/22 レポートで見送り済み。今回は重複して見送り欄に載せない |
| (3) 見送り: Backlog 料金改定 | **妥当**（勉強会ネタとしては却下）。ただし保留「Backlog MCP」の社内許可確認のついでに 1 行足すとよい（下記） |
| (4) TOP3 17 / 16 / 16 | **12/24 は据え置きでよい**。許可確認は今日まで新しさ 5。backlog は「12/25 以降は 15」、レポートは「12/25 を過ぎると」で書き方が食い違うので、どちらかに揃える |

---

## (1) 「新規なし」の判断 — 妥当

- claude.com/changelog の最新は 12/22「Projects can now message each other」。12/23・12/24 付けの項目はない（critic 確認）。
  - https://claude.com/changelog
- 12/21 付けの項目は次のとおり。どれも 12/22・12/23 のレポートで扱い済みか見送り済み。
  - Better time estimates、Opus 5.6 data retention、Sonnet 5.6 thinking、Structured outputs、Thinking summaries、3D Builds、Duet のモデル選択
  - 3D Builds はタグが "Individual" で、Team の機能ではない。12/22 に見送り済み。
- Claude Code は 2.1.357 が最新。中身は "Bug fixes and reliability improvements" の 1 行だけ（下記 (2-b)）。
- 12/23〜12/24 は年末で、リリースそのものが少ない時期。2 人とも無理に候補を作っていない。その点はよい。
- 見落としの可能性（推測。大規模な再調査はしていない）:
  - Flutter と一緒に動くことが多い Xcode / Android Studio の安定版は、2 人とも見ていない。ただし今回の判断は変わらないと見る。モバイル向けの候補は TOP1 で足りている。
  - workspace 系・github.blog などは ENOTFOUND が続いていて、Gemini agent の一次情報は今回も空いたまま。これは 2 人の落ち度ではない。運用上の課題として継続する。

## (2) 既出の更新

### (2-a) Backlog MCP Server v0.26.0 → 保留「Backlog MCP 最小構成」（16）— 採用可（メモ追記のみ、点は 16 のまま）

原文での照合結果:
- リリース: "released this 23 Dec 04:04"。中身は次の 3 項目で、2 人の報告と一致する。
  - "feat(git): add get_pull_request_diff for Backlog pull requests"（#320）
  - "bump backlog-js to 1.2.1"（#319）
  - 依存の更新（#317）
  - https://github.com/nulab/backlog-mcp-server/releases/tag/v0.26.0
- PR #320: 12/23 merge、commit f800588。説明文に次の記載がある。2 人の報告と一致する。
  - "Add a read-only Git tool to retrieve changed files and unified text patches by pull request number."
  - "Keep file boundaries when the response budget shortens a page and flag an individually oversized patch with `patchOmitted`."
  - https://github.com/nulab/backlog-mcp-server/pull/320
- README:
  - toolset の既定は all（"If all is specified, all available toolsets will be enabled. This is also the default behavior."）。
  - git toolset は 11 ツールで、`add_pull_request` / `update_pull_request` / `add_pull_request_comment` / `update_pull_request_comment` も含む。
  - read-only モードの記載はない。
  - https://github.com/nulab/backlog-mcp-server/blob/main/README.md

practitioner の報告の補足・訂正:
- 「具体的な引数名と上限サイズは確認できなかった」とあるが、README に次の記載がある（PR ページではなく README）。
  - `ignoreWhitespace` で空白の差分を無視できる。
  - `count` は 1〜20 で、既定は 10。
  - "While `hasMore` is true, advance `offset` by the number of files returned, not the requested `count`"
  - "If one patch exceeds the response token limit, its file metadata includes `patchOmitted: true`."
  - README の Token Limiting 節には "Default limit: 50,000 tokens" とあり、`MAX_TOKENS` 環境変数で変えられる。ここでいう "response token limit" はこの値のことと読めるが、README には同じものとは書かれていない（推測）。
- trend-scout の「数値の上限は書かれていない」も、上と同じく README で一部埋まる（`count` 1〜20、Token Limiting 50,000）。
- デモ案の注意: 「`offset` は要求した `count` ではなく、返ってきたファイル数だけ進める」。これは README がわざわざ書いている落とし穴なので、想定問答に入れる。

点を変えない理由:
- 保留の理由は「API キー発行と外部 MCP 利用の社内許可が取れていない」で、今回の更新では解消しない。
- 社内のコードは主に GitHub にあり、Backlog Git の利用者は不明。実務 +1 は利用者がいると確認できた時だけ（推測のまま）。
- 内訳は 3/5/4/4 = 16 のまま。新しさ 3 の根拠は v0.24.1（12/2）の `get_issue_context` だが、v0.26.0（12/23）が新しい根拠になり得る。ただ、本枠の主役は git ではないので、新しさは上げない。
- TOP2 `/code-review` と目的が重なる点（practitioner の懸念）は妥当。同じ回に出すなら「Backlog Git の人向けの補足 1 枚」まで、という扱いでよい。
- backlog へ足すメモの案:
  > 12/24: v0.26.0（12/23、PR #320）で git toolset に `get_pull_request_diff`（PR 番号から変更ファイルと unified diff、read-only、`ignoreWhitespace`、`count` 1〜20 既定 10、`hasMore` の間は返ったファイル数だけ `offset` を進める、大きすぎる patch は `patchOmitted: true`）。git toolset には PR 作成・コメントの書き込み系もあり既定 all。Backlog Git 利用者がいれば「PR の diff を読ませてコメントは deny」のデモ 1 本（`/code-review` と同じ回なら補足 1 枚）。16 据え置き

### (2-b) Claude Code 2.1.357 — 妥当（中身なし、影響なし）

- GitHub Releases: v2.1.357（23 Dec、Latest）の中身は "Bug fixes and reliability improvements" の 1 行だけ。2.1.358 以降はない。
  - https://github.com/anthropics/claude-code/releases
- docs changelog: 先頭が 2.1.357（December 23, 2026）で、中身は同じ 1 行。
  - https://code.claude.com/docs/en/changelog
- TOP2（2.1.352 固定）、TOP3、次点 VS Code、Remote Control、prompt-audit のどれにも影響しない。メモにも足さない。

### (2-c) その他「変化なし」— 妥当（一部だけ照合）

- gh: v2.108.0（16 December 2026）が Latest で、pre-release はない。
  - https://github.com/cli/cli/releases
- GitHub MCP Server: v2.4.2（22 Dec）が最新。
  - https://github.com/github/github-mcp-server/releases
- 次は critic が照合していない。2 人の報告が一致しているので、そのまま採用してよい。
  - Flutter stable 3.50.4 / beta 3.52.0-0.2.pre
  - Firebase CLI v16.0.1
  - ランナーイメージに新しい Announcement がない件
  - VS Code 1.151.1
- 細かい点: ランナーイメージについて、practitioner は「12/21〜12/23 に作成され Announcement ラベルの付いた issue は #15566 だけ」と書き、trend-scout は「12/22〜12/24 は Announcement なし」と書いている。期間が違うだけで矛盾はしていない。#15566 は 12/23 に「追跡しない」と決めたとおり。

## (3) 見送り

### Better time estimates in Opus 5.6 / Sonnet 5.6 — 見送りは妥当（ただし今回の見送り欄には載せない）

- 原文（https://claude.com/changelog/better-time-estimates）:
  - "The API now adds a short note to the system prompt ..."
  - "It's on for the Claude API and cloud platforms."
  - タグは Claude Platform / Engineering / API（Account type）。Claude Code、アプリ、設定項目への言及はない。
- practitioner の引用は原文と一致する。社内（Team プラン、API 利用は未確認）にとっては、デモも設定もない。
- 12/22 レポートの見送り欄で「Better time estimates（API 向け）」として見送り済み。日付も 12/21 で、今回の対象期間の外。今回のレポートで改めて書くと、新しい動きがあったように見えるので載せない（載せるなら「12/22 に見送り済み」と 1 行）。

### Backlog 料金プラン改定（2027-01-01）— 勉強会ネタとしての見送りは妥当。1 行の確認事項に回す

- 根拠は二次情報だけ（@IT 2026-07-24 ほか）。発表は 6/17 で新しくない。開発の話でもない。却下理由として十分。
  - https://atmarkit.itmedia.co.jp/ait/articles/2607/24/news048.html
  - critic もヌーラボの公式のお知らせ本文は取得していない（検索結果の要約のみ）。
- 二次情報の要点（未確認）:
  - 4 プランを 3 プランに統合する（エコノミー / ビジネス / プロフェッショナル）。スタータープランはなくなる。
  - 既存契約は 1/1 以降の最初の更新日から移行する。
- 付け足すとよい点（推測）: 保留「Backlog MCP」の前提は API キーの発行で、デモ案には Backlog Git が要る。プラン統合で、社内の契約プランで使える機能（Git・API など）が変わらないかを、社内許可の確認と一緒に契約担当へ 1 行聞くとよい。新プランの機能差は一次情報で確かめていないので、断定しない。

## (4) TOP3（17 / 16 / 16）の扱い — 12/24 は据え置きでよい

- TOP3「許可確認」の新しさ 5 の根拠は v2.1.332 の `PreSkillShellCommand` と `/permissions` の改善。リリースは "25 Nov 01:32" で、該当の 2 行は原文で確認した。
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.332
  - 「直近 1 か月以内」（CLAUDE.md）なら、12/24 は 11/25 から 1 か月以内。**今日は 5 のまま、16 で据え置き**が正しい。
- 書き方の食い違い:
  - backlog.md: 「12/25 以降は 15 で VS Code に抜かれる」「12/25 で 15」
  - reports/2026-12-23.md: 「12/25 を過ぎると 15」
  - 「過ぎると」は 12/26 からと読める。前例の TOP2 `/code-review` は「中核 11/19 → 12/19 以降は新しさ 4」と書いていて、期限日の当日から落とす書き方をしている。
  - → **「12/25 の回から 15（VS Code 16 と入れ替わり）」に統一**するのを勧める。今日のレポートは「明日（12/25）の回から 15」と書く。
- TOP1（17）、TOP2（16）は今回の更新で変わらない。
  - 先の話（今日は対応不要）: TOP1 の新しさ 5 の根拠は 3.50.2（12/5 公開）/ 3.50.3 / 3.50.4。3.50.2 だけを根拠にすると 1/5 ごろに 1 か月を過ぎる。ただ 3.50.4（12/22）も中核の結論に入っているので、急いで決めなくてよい。年明けに根拠をどの版に置くかを決める。
- 12/25 以降の 3 位候補:
  - VS Code（16、次点筆頭）が入る。
  - 同じ 16 の Backlog MCP は、社内許可待ちの保留なので TOP3 には入れない（今回の更新でも変わらない）。

## 取得状況・注意
- 今回 WebFetch で取得した URL:
  - https://github.com/nulab/backlog-mcp-server/releases/tag/v0.26.0
  - https://github.com/nulab/backlog-mcp-server/pull/320
  - https://github.com/nulab/backlog-mcp-server/blob/main/README.md
  - https://github.com/anthropics/claude-code/releases
  - https://github.com/anthropics/claude-code/releases/tag/v2.1.332
  - https://code.claude.com/docs/en/changelog （先頭 100,000 文字。2.1.355〜2.1.357 の節は取得済み）
  - https://claude.com/changelog
  - https://claude.com/changelog/better-time-estimates
  - https://github.com/cli/cli/releases
  - https://github.com/github/github-mcp-server/releases
- Web 検索だけで、本文は読んでいないもの: Backlog 料金改定（@IT ほか。ヌーラボ公式は未取得）
- WebFetch は要約を返すので、引用はその要約経由。日付・版・ツール名は複数のページで照合した。
- 今回も、ツールを呼ぶたびに PostToolUse フックのエラー（`wf-collector.py` が見つからない）が出た。判定には影響していない。
