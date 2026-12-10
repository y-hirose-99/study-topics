# trend-scout 調査メモ 2026-12-10（JST）

- 対象期間: 前回レポート（reports/2026-12-09.md、12/9 朝 JST）以降、おおむね 12/9〜12/10
- 結論: **新規候補 2 件**（Claude の Explore、Messages API の Async tools）。Claude Code・Flutter・gh・GitHub MCP・Backlog MCP・runner-images は前回から変化なし。
- 重複確認: backlog.md の候補・却下欄・過去テーマと重複なし（Claude Tag in Slack / QuickBooks は 12/9 却下・見送り済みなので出さない）

---

## 新規候補

### 1. Claude の Explore（beta、12/9）: 社内で共有された artifact を探して「Make your own」で自分用に作り替える

- **概要**: 12/9 に Team / Enterprise 向けに Explore（beta、web / Desktop）が公開された。組織全体・グループ・公開リンクで共有された artifact が「Your org」に並び、「Make your own」で非公開のコピーを作って Claude に手直しさせられる。**Team は既定で ON**、しかも既定の掲載設定は「All artifacts」で、**過去に組織共有した artifact も自動で載る**（Enterprise は既定 OFF・新規のみ）。
- **なぜ今話す価値があるか**: 社内（Claude Team）では何もしなくても既に有効になっている可能性が高く、「何が載るか・どう止めるか」と「同僚のツールを流用する使い方」を同時に周知できるため。
- **15 分の骨子（案）**: (1) Explore とは・何が載るか（組織共有 / グループ / 公開リンクのみ、作成者の「Show on Explore」、Owner のロック） (2) デモ: 社内の artifact を探す → Make your own → Claude に項目を足させる (3) Owner 設定（Organization settings > Artifacts の「Organization artifacts in Explore」OFF、「Only what members add」への切替、公開側「Everyone」は別トグル）
- **注意点**:
  - Make your own のコピーには、社内 artifact の場合「本人が見られる保存データ」も含まれる（support 記事）。共有範囲の説明を誤らない。
  - 公開側の「Everyone」コレクションは Anthropic が選ぶもので、Owner が「Public artifacts in Explore」で別途有効化（Team での既定値は記事から読み取れず未確認）。EU / UK では公開ページなし。
  - 既定 ON の前提は「Artifacts」と「Organization-wide sharing」が ON であること。社内で組織共有を OFF にしていれば Explore は出ない（推測ではなく前提条件として記事に記載。社内の設定状態は未確認）。
  - 新しい Projects / Computer use / Remote Control と同じく Owner 確認事項。backlog の Computer use 行の「Owner 確認時にまとめて聞く」に乗せられるが、本件は**既に既定 ON**なので確認の急ぎ度は高い。
- **仮採点**: 新しさ 5 / 実務 3 / 15分 4 / デモ 3 = **15**
  - 実務 3: 社内エンジニアが artifact を組織共有しているかは不明（推測）。デモ 3: 社内に共有 artifact が無ければ自作して共有するところから始める必要があり、Owner 設定画面は一般メンバーには見せられない。
- **根拠 URL**:
  - https://claude.com/changelog/explore-is-now-in-beta
  - https://support.claude.com/en/articles/18944548
  - https://claude.com/resources/articles/explore-artifacts

### 2. Messages API の Async tools（GA、12/9）: 遅いツール（テスト・ビルド）を待たずに Claude を働かせ続ける

- **概要**: Messages API で、ツール呼び出しに `status: "running"` の tool_result を返すと呼び出しを開いたままにでき、Claude は他のツールを呼んだりユーザーに答えたりを続けられる。結果は後のメッセージで送る。何もすることがないときのために wait ツール（changelog 記載は `wait_20261101`）を `tools` に宣言する。Claude Opus 4.8 以降が対象、Claude Models on Google Cloud でも stable。Managed Agents では public beta。
- **なぜ今話す価値があるか**: 「テストやビルドを待つ間エージェントが止まる」という自前エージェント・社内ツールの定番の不満を API 側で解消する GA 機能で、Vertex 経由（GCP）でも使えるため。
- **15 分の骨子（案）**: (1) 通常のツール呼び出しとの違い（first / late / running / final result） (2) デモ: 30 秒かかる疑似ビルドツールを async にし、待つ間に別の質問へ答えさせる (3) 安全面（"Handle async tool output safely"、デプロイなど危険な操作）とアプリ側が状態を持つ責任（API は接続を保持せずタイムアウトも測らない）
- **注意点**:
  - **API 専用**。claude.ai（Team プラン）や Claude Code で直接使う機能ではない（docs の対象は `/v1/messages` と Managed Agents。Claude Code で使えるかの記載は無く、使えないと推測）。
  - 社内に Claude API キー / Vertex AI での Claude 利用があるかは未確認。無ければデモ不可。
  - batch リクエストでは使えない、HIPAA 非対象。
- **仮採点**: 新しさ 5 / 実務 2 / 15分 3 / デモ 3 = **13**
  - 実務 2: API で自前エージェントを作っている人は少ないと推測。15分 3: tool use の前提説明が要る。
- **根拠 URL**:
  - https://claude.com/changelog/async-tools-keep-claude-working
  - https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools
  - https://platform.claude.com/docs/en/managed-agents/async-tools （未取得、changelog からのリンク）

---

## 候補にしなかったもの（12/9〜12/10 の一次情報）

- claude.com/changelog 12/9:
  - Microsoft 365 connector の書き込みツールが 12/9 から順次既定 ON: 社内は Google Workspace なので対象外（推測。M365 コネクタを個人で追加している人がいれば影響あり）
  - Security Center GA / IP Allowlist API beta / Unified Claude の CMEK 対応: Enterprise・Console 向けで Team には関係しない（記事の対象記述による）
- Vite v8.4.2（12/8）: 小規模な修正・依存更新のみ。8.4.0 は 11/27 に却下済み
- Next.js v16.6.0-canary.8〜11（12/7〜12/9）: canary のみ。stable 16.5.0 は 12/3 に却下済み

## 既出候補への更新

- **Claude Code**: changelog の最新は **2.1.340（12/8）のまま**。12/9〜12/10 の新版なし → TOP1 / TOP3 / VS Code 拡張 / cloud scheduled task / Remote Control / plugin 配布の各行に追記事項なし
- **Flutter**: releases_linux.json の stable は **3.50.2（12/5 公開、Dart 3.14.2）**、beta は **3.51.0-0.3.pre（12/2）** のまま。stable CHANGELOG の先頭も 3.50.2 で 3.50.3 の記載なし → TOP2 の構成は据え置き
  - 参考: dart-lang/sdk main の CHANGELOG.md は 3.14.0 を「Unreleased」のままにしており（3.13.7 が最新の日付付き）、パッチ版の記載は main 側では追えない。Dart 3.14.3 の確認は今回できていない
- **gh CLI**: 最新は v2.106.1（12/4）のまま。`gh event listen` は preview のまま
- **GitHub MCP Server**: 最新は v2.3.0（11/24）のまま（Skills over MCP / Dependabot 行に変化なし）
- **Backlog MCP Server**: 最新は v0.24.2（12/3）のまま
- **actions/runner-images**: Announcement の最新は #15456（12/3）のまま
- **Claude の Computer use / 新しい Projects 行（Owner 確認事項）**: 新規候補 1 の Explore は Team で**既に既定 ON**（"All artifacts" で過去の組織共有 artifact も掲載）。Owner への確認事項に「Explore（Organization artifacts in Explore / Public artifacts in Explore）の扱い」を加えることを提案。Projects の 12/17 より先に確認が必要

## 取得できなかった URL

- https://docs.cloud.google.com/release-notes （ENOTFOUND。https://cloud.google.com/release-notes からの 301 先。GCP の直近リリースは一次情報で確認できていない。セッションのネットワーク許可に docs.cloud.google.com の追加が必要）
- https://github.com/dart-lang/sdk/blob/main/CHANGELOG.md （本文が切れて取得できず。raw 版は取得できたが上記のとおり main ブランチではパッチ版を追えない）

## 一部だけ確認したもの

- https://code.claude.com/docs/en/changelog （先頭 10 万字。先頭が 2.1.340 であることのみ確認）
- Web 検索（12/9 前後の Web / GCP リリース）は有用な一次情報に当たらなかった
