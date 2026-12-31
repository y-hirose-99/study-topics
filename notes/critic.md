# critic 判定メモ（2026-12-31 JST 実行、対象 12/30〜12/31）

- 入力: notes/trend-scout.md（新規 0 件）、notes/practitioner.md（新規 0 件、既出の更新 4 件 + 変化なし確認）
- 参照: CLAUDE.md、backlog.md、reports/2026-12-30.md、reports/2026-12-18.md（auto mode 2/16 の扱いが過去に出ていたかの確認用）
- 原文確認: 抜き取り 15 か所（下の表）。2 ホストは ENOTFOUND

## 結論の要約

| 項目 | 判定 |
|---|---|
| 新規 0 件 | **妥当**。抜き取り 11 か所に 12/25 以降の stable リリースや新しい告知はない |
| advisor.md の停止日の内訳 | **正しい**（原文と一致）。社内（Team = Claude subscriptions）は 1/5 UTC のままで、周知文案は変えない |
| 「telemetry OFF なら、すでに動いていない可能性」 | **周知には足さない**。根拠は docs に書いてあり推測ではないが、その人たちは 1/5 で何も変わらず、取る行動もない（想定問答 1 行まで） |
| auto mode 2/16 | **内容は正しい**（原文と一致）。backlog 却下欄（12/08）の「終了日なし」は**訂正すべき**。**候補にはしない**（却下のまま）。**周知には回す**（期限 2/16、急ぎではない） |
| #15552 の "timing may vary by image and environment" | **原文どおり**。解釈も妥当。ただし practitioner の「1/4（日）」は**曜日の誤り**（2027-01-04 は月曜日） |
| Backlog 料金改定 | 二次情報のみ（backlog.com と atmarkit は critic からも ENOTFOUND）。**候補にしない、点にも使わない**。契約担当への 1 行確認のまま。具体的な数字は「二次情報」と付けない限りレポートに書かない |
| #15315 の 12/29 コメント数の食い違い | 今回 critic が取得しても **12/29 は 2 件**。「Windows コンテナが壊れる」という趣旨の報告は **12/2 の thaJeztah のコメント**にある。**前回（12/30）の backlog メモの「3 件」を 2 件に訂正すべき** |
| TOP3 と次点の点（12/31 時点） | **変わらない**（17 / 16 / 16、次点 15 / 15） |

---

## 1. 「新規 0 件」は妥当か → 妥当

抜き取りで確認した一次情報（12/31 取得）:

| 確認先 | 最新 | 12/25〜12/31 の動き |
|---|---|---|
| https://github.com/anthropics/claude-code/releases | v2.1.358（12/24 Latest）、v2.1.357（12/23）、v2.1.356（12/22） | なし |
| https://registry.npmjs.org/-/package/@anthropic-ai/claude-code/dist-tags | `{"stable":"2.1.352","latest":"2.1.358","next":"2.1.358"}` | 変化なし |
| https://claude.com/changelog | 12/22「Projects can now message each other」 | 12/23〜12/31 の項目なし |
| https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json | stable 3.50.4（2026-12-21T22:22:01Z）、beta 3.52.0-0.2.pre（12/19） | なし（先頭 10 万字のみ読んだが、配列は新しい順なので足りる） |
| https://github.com/actions/runner-images/issues?q=is%3Aissue+label%3AAnnouncement+sort%3Acreated-desc | #15606（12/28 作成）が最新 | Announcement の新しい issue なし |
| https://github.com/anthropics/claude-code-action/releases | v1.0.298（12/12） | なし |
| https://github.com/nulab/backlog-mcp-server/releases | v0.26.1（12/24） | なし |
| https://github.com/microsoft/vscode/releases | 1.151.1（12/19） | なし |
| https://github.com/cli/cli/releases | v2.108.0（2026-12-16） | なし |

- 2 人の報告と食い違う点はない。
- 年末で動きがないのは自然で、無理に埋めなかった判断も正しい。
- Dart の dev タグ、Next.js canary、Node.js alpha を候補にしなかったのも妥当（critic は dart-lang/sdk のタグ一覧を再取得していない）。
- 補足: https://github.com/flutter/flutter/releases は 2023〜2024 年の beta しか出てこず、確認先として使えない。Flutter の確認は今後も releases_linux.json で行う（trend-scout・practitioner はすでにそうしている）。

## 2. practitioner の既出の更新

### 2-1. advisor の停止日の内訳 → 正しい。周知文案は変えない

https://code.claude.com/docs/en/advisor.md の WARNING の原文（12/31 取得）:

> * **Claude subscriptions and Anthropic Console accounts**: January 5, 2027 UTC, or January 20, 2027 UTC for Enterprise organizations billed through AWS Marketplace
> * **Claude Platform on AWS and Claude Models on Google Cloud (Anthropic managed)**: January 20, 2027 UTC with Claude Code v2.1.353 or later. To stop using the advisor on an earlier version, turn it off yourself.
>
> To keep using the advisor after it turns off, set the `CLAUDE_CODE_ENABLE_DEPRECATED_ADVISOR` environment variable to `1`, then restart Claude Code. The variable requires Claude Code v2.1.353 or later.

- practitioner の要約は原文と一致する。
- 細かい点: 1/20 の行の「v2.1.353 以上」は、「1/20 に自動で止まるのは 2.1.353 以上の場合だけ。それより古い版では自分で止める」という意味。practitioner は「（v2.1.353 以上）」とだけ書いていて、この意味が抜けている。社内には当てはまらないので、レポートに書くなら 1/20 の行ごと省いてよい。
- 社内は Team で「Claude subscriptions」に入る（Team が名指しされているわけではないが、そう読むのが自然）。したがって **2027-01-05 UTC = 1/5 9:00 JST** のまま。reports/2026-12-23.md の周知文案（継続は 2.1.353 以上で `CLAUDE_CODE_ENABLE_DEPRECATED_ADVISOR=1`）は docs と一致していて、直す必要はない。

#### 「telemetry OFF なら、すでに動いていない可能性」を周知に足すか → 足さない

Requirements 節の原文:

> **Feature-flag fetching**: unless you're on Claude Platform on AWS or Claude Models on Google Cloud (Anthropic managed), the advisor needs a feature flag fetched from Anthropic. A session with a variable that turns fetching off, such as `DISABLE_TELEMETRY`, doesn't have that flag. ... To use the advisor on the Anthropic API without the flag, set `CLAUDE_CODE_ENABLE_DEPRECATED_ADVISOR=1`.

- 推測かどうか: 「`DISABLE_TELEMETRY` などのセッションでは advisor が使えない」は docs に書いてある事実で、推測ではない。推測なのは「その人がこれまで advisor を使えていたか（いつからこの要件があったか）」の部分だけ。
- 足さない理由:
  1. telemetry OFF の人には、1/5 の前後で何も変わらない。とるべき行動（続けたいなら環境変数を設定する）も、周知の本文と同じ。
  2. advisor は明示的に有効にする実験機能で、使っている人自体が少ないと推測している（12/23 の却下理由）。そこからさらに条件を絞った 1 行は、周知の焦点をぼかすだけ。
  3. 「すでに動いていない」と書くと、「では今動いているか確かめよう」という作業を増やしてしまう。
- 扱い: 想定問答 1 行にとどめる（「telemetry を切っている環境では、もともと advisor のフラグが届かない。続けたいなら同じ環境変数を設定する」）。この 1 行は docs の事実として書けるので、「推測」と付ける必要はない。

### 2-2. auto mode の 2/16 変更 → 内容は正しい。却下欄を訂正し、周知に回す。候補にはしない

https://claude.com/changelog/auto-mode-changes-february-16 の確認結果（12/31 取得。取得ツールの要約で、引用符内だけが原文）:

- 掲載日 2026-12-18、タイトル "Auto mode changes on February 16, 2027"
- 原文: "Starting February 16, 2027, auto mode will require server-side safety checks."
- 必要な版: Claude Code 2.1.345 以上、Desktop 19.9903.1 以上、Agent SDK（TypeScript 0.3.345 以上 / Python 0.2.192 以上）、GitHub Actions は `@v1` か v1.0.298 以上
- self-hosted runner: 2.1.345 以上に上げ、原文 "remove `CLAUDE_CODE_AUTO_MODE_SERVER=0` so that actions aren't blocked."
- 対象のプランと時刻は書かれていない（practitioner の報告と一致）
- 取得ツールの要約では、2/16 以降は 2.1.345 以上でサーバー側チェックを止める設定が効かなくなる、とも書かれている。原文の文言は未確認なので、レポートには載せない

判定:

1. **backlog 却下欄（2026-12-08）の「終了日なし」は訂正すべき。** reports/2026-12-18.md を見ても、この 12/18 の告知は取り上げられていない（取りこぼし）。却下欄の行末に次を追記する案。
   - 「12/31 訂正: 12/18 の claude.com/changelog で、2027-02-16 から auto mode はサーバー側の安全チェックが必須と告知された（2.1.345 以上 / claude-code-action v1.0.298 以上、`CLAUDE_CODE_AUTO_MODE_SERVER=0` を外す）。『終了日なし』は古い。却下は維持」
2. **候補にはしない（却下を維持）。**
   - 新しさ: 掲載は 12/18 で 2 週間たっている。12/08 の中核（サーバー審査は v2.1.271 から既存）も変わらない。
   - 実務への効き: 影響が出るのは、2.1.345 より古い版で auto mode を使う CI か、この環境変数を設定した self-hosted だけ。社内にどれだけあるかは不明。
   - 15 分で話せるか: 「版を上げて環境変数を外す」で終わる話で、15 分にならない。
   - デモ映え: 2/16 より前は再現できない。
   - 参考点 3/2/2/1 = 8。12/08 の 7 から 1 点上がるだけで、評価は変わらない。
3. **周知には回す（急ぎではない。期限は 2/16）。**
   - 宛先: インフラ / CI 担当
   - 確認すること: `anthropics/claude-code-action` を v1.0.298 未満のタグや SHA で固定していないか、`claude -p` に 2.1.345 未満の版を固定していないか、`CLAUDE_CODE_AUTO_MODE_SERVER=0` をどこかに設定していないか
   - 対象プランは書かれていないので、「Team も対象」とは断定しない。ただし auto mode は v2.1.283 以降すべてのプランで既定の開始モード（backlog の 12/21 のメモ）なので、確認自体はしておく価値がある。
   - 年明けの周知リストの 1 月後半〜2 月の欄に入れる。1/5 の advisor と同じ投稿にまとめてもよい（どちらも「版と環境変数」の話）。
4. TOP3 への影響: なし。
   - TOP2 のデモは 2.1.352 固定、TOP3 は 2.1.358 などで、どちらも 2.1.345 以上。
   - 次点「許可確認」の想定問答に「2/16 以降、auto mode はサーバー側の審査が必須（2.1.345 以上）」の 1 行を足してよい。点は変わらない。

### 2-3. runner-images #15552・#15557 → 原文どおり。ただし曜日の誤りがある

- #15552（https://github.com/actions/runner-images/issues/15552 、12/31 取得）: Open、コメントなし、作成 12/17。原文:
  - "The rollout is planned to start on January 4, 2027."
  - "The change will reach runners as updated images deploy; timing may vary by image and environment."
  - practitioner の解釈（「1/4 に一斉に消える」とは言わない、1/6 を過ぎても全部変わったと断定しない）は妥当。
- #15557（12/31 取得）: Open、コメントなし。原文 "Image deployment will start on January 4, 2027 and will take 2-3 days." と "To keep the old environment for now, set `MSYSTEM: MINGW64` in the workflow's `env`." は一致する。
  - **practitioner の報告から抜けている原文**: "This is a temporary option, because MSYS2 is phasing `MINGW64` out." スライドで一時回避を紹介するなら、「一時的な回避で、MINGW64 自体がなくなっていく」の 1 行を必ず添える。添えないと恒久策のように聞こえる。
- **誤り**: practitioner の「1/4（日）〜1/6 ごろ」。2027-01-01 は金曜日なので、**2027-01-04 は月曜日**。年明け最初の平日に CI が動き出すタイミングと重なるので、周知としてはむしろ重要になる。「1/4（月）〜1/6（水）ごろ」に直す。
- 次点の点: 15 のまま。1/4 を過ぎたら #15606（1/25）を主役にするか、点を見直す（前回の critic の指摘を維持）。

### 2-4. Backlog の料金改定（二次情報のみ）→ 扱いはこのままでよい。ただし書き方に条件を付ける

- critic も https://backlog.com/ja/blog/new-plans-2027/ と https://atmarkit.itmedia.co.jp/ait/articles/2607/24/news048.html を試したが、どちらも ENOTFOUND。本文は誰も読めていない。
- 判定:
  - 勉強会の候補にしない（発表は 6 月で新しくない、開発に直結しない）。practitioner の判断は妥当。
  - 点やメモの事実欄に、具体的な数字（フリープランの上限 10 → 5 名、自動で移る先の対応表など）を書かない。どうしても書くなら、1 文ずつ「二次情報・検索の要約」と付ける。practitioner は検索結果のタイトルと URL を「公式ページがある」根拠にしているが、本文を読めていない以上、中身の根拠にはならない。
  - レポートで触れるなら次の 1 行まで:「Backlog は 2027-01-01 から新プランになる（公式ブログのタイトルで確認、本文は未読）。既存の契約がいつ切り替わるかは二次情報しかない。契約担当に、社内スペースの切り替え日と、API キー / Backlog Git が新プランでも使えるかを確認」
  - 12/31 で現行プランの新規契約が終わる、という部分も二次情報。社内はすでに契約済みと推測されるので、急ぐ理由にはならない。
- backlog.com・help-center.backlog.com・nulab.com・atmarkit.itmedia.co.jp をネットワーク許可に足してもらうよう、継続して依頼する。

## 3. #15315 の 12/29 コメントが「2 件か 3 件か」

- critic が 12/31 に https://github.com/actions/runner-images/issues/15315 を取得した結果、コメントは全部で 10 件だった。
  - 11/19 dennisameling、11/20 lazka、12/1 vszakats、12/2 Guest0x0、12/2 thaJeztah（"ReFS volumes are not supported: windowsfilter"、Docker デーモンが ReFS 上で動かない）、12/2 paveliak（Contributor 表示、"We reverted the change."）、12/2 thaJeztah、12/2 lazka、**12/29 0xfeeddeadbeef（Swift のリンク失敗）、12/29 OranguTech（opt-in イメージの提案）**
  - 12/30 付けのコメントはない。
- trend-scout、practitioner、critic の 3 回の取得で、すべて「12/29 は 2 件」だった。
- 「Windows コンテナが壊れる」にあたる内容は、12/2 の thaJeztah のコメント（Docker の windowsfilter が ReFS 非対応）にある。前回（12/30）は、この 12/2 のコメントを 12/29 付けと取り違えた可能性が高い（推測）。削除・非表示になった可能性も否定はできないが、3 回とも見えない以上、レポートとしては「2 件」と扱うのが正しい。
- **訂正の提案**: backlog の次点「ランナーイメージ」の 12/30 のメモ「12/29 のユーザーコメント 3 件（…、Windows コンテナが壊れる）」を、「12/29 のユーザーコメント 2 件（Server 2022 で Swift のリンク失敗、opt-in イメージの提案）。Windows コンテナ（Docker）が壊れる報告は 12/2（revert と同じ日）」に直す。12/31 の訂正として残す。
- 影響: 構成には入れない方針で、「ReFS 化は 12/2 に revert、再開の予定は出ていない」の 1 行も変わらない。点への影響はない。
- 一覧の更新日が 12/30 になっている理由（リアクションか編集か）は分からない。推測もしない。

## 4. TOP3 と次点の点（12/31 時点）→ 変わらない

| 候補 | 点 | 12/31 の判断 | 次に変わる日 |
|---|---|---|---|
| Flutter 3.50 移行 | 17 | 据え置き。stable は 3.50.4 のまま（releases_linux.json で確認） | 1/5 の回から 16（確定済み） |
| `/code-review` + `/loop` | 16 | 据え置き。v2.1.358 のまま、npm の stable は 2.1.352 | 1/19 の回から 15（未確定の提案） |
| VS Code: ターミナル読み取り | 16 | 据え置き（auto mode 2/16 の影響なし） | 1/11 の回から 15 |
| 許可確認との付き合い方 | 15 | 据え置き。auto mode 2/16 は想定問答 1 行で、点は変わらない | — |
| ランナーイメージ | 15 | 据え置き（改題が条件）。#15557 の "temporary option" の 1 行と、曜日（1/4 は月曜日）を直す | 1/4 を過ぎたら見直す |

- 12/31 に期限が来る候補はない。
- auto mode 2/16 と advisor の内訳は、どの候補の軸の点も動かさない。

## 前回までの記述の訂正（まとめ）

1. backlog 却下欄 2026-12-08「auto mode…」の「終了日なし」 → 12/18 の告知で 2027-02-16 と出ている（却下は維持）
2. backlog 次点「ランナーイメージ」の 12/30 のメモ「12/29 のコメント 3 件」 → 2 件。Windows コンテナの件は 12/2
3. practitioner「1/4（日）」 → 1/4（月）

## 取得できなかった URL

- https://backlog.com/ja/blog/new-plans-2027/ → ENOTFOUND
- https://atmarkit.itmedia.co.jp/ait/articles/2607/24/news048.html → ENOTFOUND
- 一部だけ取得: https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json （先頭 10 万字。最新の版の確認には足りる）
- 確認先として使えなかった: https://github.com/flutter/flutter/releases （2023〜2024 年の beta しか出ない）
- 今回は試していない: claude.com/changelog/claude-code-advisor-turns-off-by-default（practitioner の「時刻と環境変数名が書かれていない」は未照合）、dart-lang/sdk のタグ、nulab.com、help-center.backlog.com、Google 系 / github.blog（ENOTFOUND が続いているため）
