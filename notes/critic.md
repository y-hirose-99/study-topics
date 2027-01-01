# critic 判定メモ（2027-01-01 09:10 JST 実行、対象 12/31〜1/1）

- 入力: notes/trend-scout.md（新規 0 件）、notes/practitioner.md（新規 0 件、既出の更新 4 件）
- 参照: CLAUDE.md、backlog.md、reports/2026-12-31.md
- 原文確認: 抜き取りで 15 か所（下の表）。取得に失敗した URL はない（一部だけ読んだものは末尾に列挙）

## 結論（先に）

| 項目 | 判定 |
|---|---|
| 新規 0 件（両者） | **妥当**。抜き取り 7 か所すべてで stable の新リリース・新告知なし |
| 2.1.353 の 3 行（practitioner 既出の更新 1） | **引用は原文と一致**。解釈 2 点を直す（下記 2-1） |
| 2.1.353 を勉強会候補にするか | **却下**（周知・メモ行き）。参考 5/1/1/1=8 |
| TOP2 `/code-review` への反映 | 固定方針は変えない。リハーサルメモ 1 行だけ直す（practitioner 案の文面はそのまま使わない） |
| 保留「cloud scheduled task」への反映 | メモ 1 行の追加で可。点は変えない（13） |
| #14254 を次点「ランナーイメージ」の脚注に | **条件付き可**（日程の書き方を直す） |
| TOP3・次点の点（1/1 時点） | **変化なし**（Flutter 17 / `/code-review` 16 / VS Code 16、次点 15 / 15） |
| #15552 / #15557 / #15606 | **変化なし**（3 件とも Open・コメントなし・日程は本文のまま） |

---

## 1. 新規 0 件の妥当性 — 妥当

抜き取り結果（いずれも 1/1 取得）:

| 確認先 | 結果 | notes との一致 |
|---|---|---|
| github.com/anthropics/claude-code/releases | 最新 v2.1.358（12/24、Latest）。その前は 2.1.357（12/23）、2.1.356・2.1.355（12/22）、2.1.354（12/21） | 一致 |
| registry.npmjs.org dist-tags | `{"stable":"2.1.352","latest":"2.1.358","next":"2.1.358"}` | 一致 |
| code.claude.com/docs/en/changelog | 先頭 2.1.358（December 24, 2026） | 一致 |
| claude.com/changelog | 最新「Projects can now message each other」（Dec 22, 2026）。12/23 以降の項目なし | 一致 |
| releases_linux.json | stable 3.50.4（2026-12-21T22:22:01Z）、beta 3.52.0-0.2.pre（12/19）。先頭 6 件に新しい版なし | 一致 |
| gemini-cli releases | Latest は v0.74.1（12/17）。その後は nightly（12/31 00:15 公開の v0.76.0-nightly.20261230）と preview だけ | 一致 |
| microsoft/vscode releases | 1.151.1（12/19）が最新 | 一致 |

- 「dev / nightly / canary だけ」という判断は抜き取りの範囲で裏付けられた。無理に埋めなかったのは正しい。
- Dart tags と Next.js releases は今回は抜き取っていない（両者の報告をそのまま採用。1 ページ目に stable がないという報告と矛盾する情報もない）。

## 2. practitioner「既出の更新」の原文照合

### 2-1. Claude Code 2.1.353 の期限付き 3 行

原文（github.com/anthropics/claude-code/releases/tag/v2.1.353、12/18 20:34 公開。docs changelog の 2.1.353 節 = December 18, 2026 と同じ文言）:

- "[Claude Code on the web] Deprecated connections from cloud sessions to servers that support only DSA or the original Diffie-Hellman: they end on or after January 4, 2027; update such servers by then"
- "Changed native installs, from January 6, 2027, to stay on their version when a release channel moves back to a release before 2.1.353; `claude install <version>` still installs it"
- "Added retirement warnings for Claude Opus 4.1, which retires on Bedrock on January 8, 2027 and was retired on Vertex on September 14, 2026; use `/model` to switch"（Added 節）

**引用は 3 行とも原文と一致。** Opus 4.1 の行は practitioner が "..." で省いた後半に「Vertex では 2026-09-14 に提供終了済み」「`/model` で切り替え」がある。

解釈の判定:

- (a) DSA / original Diffie-Hellman
  - 「servers」が何のサーバーかは原文にない。docs の claude-code-on-the-web.md にも DSA / Diffie-Hellman / SSH の鍵交換の記述はない（全文を確認した）。
  - **「SSH を想定」は推測のまま扱う**（practitioner も推測と明記しており問題ない）。DSA と古い DH は SSH でも TLS でも出てくる言葉なので、原文だけからは決められない。
  - 「GitHub.com だけなら影響なし」も推測。補強材料として、同じ docs に「Anthropic 管理環境では GitHub の操作は GitHub proxy 経由」「clone は GitHub 必須（GHES は Team/Enterprise で可）」とある。社内で影響し得るのは、cloud 環境のネットワーク許可を広げて社内サーバーや古い GHES に直接つないでいる場合だけ（推測）。
  - 「on or after January 4」: 1/4 から**順次**か**以降のどこか**で切れる、という書き方。「1/4 に一斉に切れる」とは書かない。タイムゾーンも書かれていない。
  - 周知の急ぎ度: 1/4（月）が期限で、次の回では間に合わない可能性がある。周知するなら**今回のレポートで出す**。文面は practitioner 案（「繋がらなくなる可能性」）で妥当。「SSH サーバー」とは書かず「サーバー」のままにする。
- (b) 1/6 の native install の挙動変更
  - practitioner の「固定方針は変えなくてよい」は**妥当**。
  - ただし「『stable チャネルが 2.1.352 に戻ったら自動で下がる』ことは 1/6 以降は期待できない」は**TOP2 のメモに入れない**。TOP2 の固定はもともとチャネルに頼っていない（12/28 メモ: `install.sh | bash -s 2.1.352` + `DISABLE_AUTOUPDATER=1`）。なのでこの一文は、実際には起きない問題を新しく作ってしまう。
  - 補足（推測）: 変更は 2.1.353 に入ったものなので、2.1.352 の本体にはこの処理自体がないとみられる。デモ機（2.1.352 固定）の挙動は 1/6 の前後で変わらない。
  - 代わりに、docs setup の原文に基づいて**直すべき点**が 1 つある: "`DISABLE_AUTOUPDATER` only stops the background check; `claude update` and `claude install` still work. To block all update paths, including manual updates, set `DISABLE_UPDATES` instead." → リハーサルメモは「デモ機で `claude update` / `claude install` を打たない（`DISABLE_AUTOUPDATER` は手動更新を止めない。完全に止めるなら `DISABLE_UPDATES`）」の 1 行にする。
  - docs setup には今も "If you choose the stable channel, a native installation can move down to a version that's older than yours." とあり、1/6 の変更は docs にまだ反映されていない（docs と changelog の食い違い。スライドには載せない）。
- (c) Opus 4.1 の Bedrock 提供終了（1/8）
  - 社内は Team プランで Bedrock 利用は未確認なので、影響は小さいと推測。practitioner の判断で妥当。周知も不要（Bedrock 利用者がいる場合だけ 1 行）。

**勉強会候補になるか → 却下。** CLAUDE.md の 4 軸で参考点は次のとおり。

- 新しさ 5（12/18、1 か月以内）
- 実務への効き 1: (a) は社内サーバーに cloud から直接つなぐ人だけ、(b) は版を固定した人だけ、(c) は Bedrock 利用者だけ。どれもほぼ誰も触らない
- 15 分で話せるか 1: 中身は 3 行。膨らませると SSH / TLS の鍵交換の前提説明になる
- デモ映え 1: デモできない

合計 **8**。周知（a のみ、1/4 前）とメモ（b）に回す。

「12/21 の回で拾えていなかった」の検証: backlog の 12/18 メモに「2.1.353 は 12/19 の判断で追わない」、12/21 メモには 2.1.353 の別の行（Code Review、フォルダ信頼など）がある。2.1.353 は 12/21 に読んだうえでこの 3 行を落とした取りこぼしとみるのが妥当。critic（12/21 の回）も見落としていた。

### 2-2. TOP2・保留への反映案（backlog メモの文面案）

- TOP2 `/code-review`（16 据え置き）: 「1/1: 2.1.353 の 1/6 の native install の変更は 2.1.352 固定に影響なし。デモ機で `claude update` / `claude install` を打たない（`DISABLE_AUTOUPDATER` は手動更新を止めない。止めるなら `DISABLE_UPDATES`、docs setup）」
- 保留「cloud scheduled task」（13 据え置き）: 「1/1: 2.1.353 で、cloud セッションから DSA か original Diffie-Hellman しか使えないサーバーへの接続が 2027-01-04 以降終わる（"on or after"。どの種類のサーバーかは書かれていない）。GitHub（proxy 経由）だけなら影響なしと推測。出すなら注意点に 1 行」
- 保留「新しい Projects」: 同じ 1 行を入れるかはリードの判断（cloud スレッドは github.com のみなので、影響はさらに小さいと推測）。入れなくてよい。

### 2-3. runner-images #14254（ubuntu-22.04）

原文（Open、2026-06-16 起票）:

- タイトル: "[Ubuntu] The Ubuntu 22 based runner images will begin deprecation on September 17th and will be fully unsupported by April 17th for GitHub Actions and Azure DevOps"
- 非推奨化の開始: "Deprecation will begin on September 17th, 2026"
- 完全廃止: "the images will be fully unsupported by April 17th,, 2027"（カンマが二重なのは原文どおり）
- brownout: "March 23, 14:00 UTC - March 23, 00:00 UTC" / March 30 / April 6 / April 13（4 回とも同じ書き方）

判定:

- **日付（3/23・3/30・4/6・4/13、4/17 完全廃止）は本文どおり。**
- ただし practitioner の「各 14:00〜**翌** 00:00 UTC」は**原文にない補正**。原文は終わりの時刻が同じ日の 00:00 になっていて、始まりより前になっている（本文の誤記とみられる）。brownout の行には年の記載もない（Target date の 2027 から 2027 年と読むのは妥当だが、推測の一段を含む）。
- 12/27 の更新日の理由は今回も不明。12/18 付けで無関係なユーザーの書き込み（スパムとみられる）が 1 件あるだけで、メンテナの追記は見えない。
- **脚注は条件付きで可。** 条件:
  1. 書くのは「ubuntu-22.04 は 2027-04-17 に完全終了、3〜4 月に brownout 4 回（3/23・3/30・4/6・4/13。時刻は本文の表記が不正確なので書かない）」の 1 行まで
  2. 改題後のタイトル「1 月にランナーイメージで壊れるもの」と合わないので、本文には入れず「春にもう 1 つ」の脚注にとどめる
  3. 6 月の告知なので、点には加えない（15 のまま）

## 3. TOP3・次点の点（1/1 時点）— 変化なし

| 候補 | 1/1 | 次に変わる日 | 根拠 |
|---|---|---|---|
| Flutter 3.50 移行 | 17 | 1/5 の回から 16（確定） | stable 3.50.4 のまま（1/1 確認）。新しい修正なし |
| `/code-review` | 16 | 1/19 の回から 15（提案で未確定） | 2.1.353 の件で点は動かない。npm stable 2.1.352 のまま |
| VS Code ターミナル読み取り | 16 | 1/11 の回から 15 | 新リリースなし |
| 許可確認との付き合い方 | 15 | — | 変化なし |
| ランナーイメージ | 15（改題が条件） | 1/4 以降に見直し | #14254 の脚注では点を上げない |

- 1/5 の回に 3 件が 16 で並ぶ件（同点ルール）は前回のまま、人間の回答待ち。
- 2.1.353 の件で点が上がる・下がる候補はない。

## 4. runner-images #15552 / #15557 / #15606 — 変化なし

| issue | 状態 | 原文 | 1/1 時点の変化 |
|---|---|---|---|
| #15552（.NET 9 削除、12/17 起票） | Open。ラベル Announcement / Area: .NET Core / OS: Ubuntu・Windows・macOS | "The rollout is planned to start on January 4, 2027." / "timing may vary by image and environment." | コメントなし、編集表示なし |
| #15557（MSYS2 の既定が UCRT64 に、12/18 起票） | Open とみられる（Closed 表示なし、状態は Backlog） | "Image deployment will start on January 4, 2027 and will take 2-3 days." / "This is a temporary option, because MSYS2 is phasing `MINGW64` out" | コメントなし（👍 が 1 件、日付不明） |
| #15606（WS2022 の PostgreSQL 17、12/28 起票） | Open とみられる（Closed 表示なし） | "Image deployment will start on January 25, 2027 and will take 2-3 days." | コメントなし |

- Announcement 一覧（作成日順）の最新は #15606 のまま。新しい告知はない。
- 小さな訂正: trend-scout は #15552 に「"Todo" ラベル」と書いているが、ラベルは上の 5 つ。「Todo」はプロジェクトの状態表示とみられる（practitioner の「担当者付き・Todo」も同じ意味と推測）。点には影響しない。
- **1/4（月）開始予定は変わらない。** 前回の注意（「1/4 に一斉に」と言わない、MINGW64 の一時回避には原文を添える）はそのまま有効。

## 取得した URL（一次情報）

- https://github.com/anthropics/claude-code/releases/tag/v2.1.353
- https://github.com/anthropics/claude-code/releases
- https://code.claude.com/docs/en/changelog （先頭 10 万字のみ。2.1.353 節は読めた）
- https://code.claude.com/docs/en/setup
- https://code.claude.com/docs/en/claude-code-on-the-web.md
- https://registry.npmjs.org/-/package/@anthropic-ai/claude-code/dist-tags
- https://claude.com/changelog
- https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json （先頭 10 万字のみ）
- https://github.com/google-gemini/gemini-cli/releases
- https://github.com/microsoft/vscode/releases
- https://github.com/actions/runner-images/issues/14254
- https://github.com/actions/runner-images/issues/15552
- https://github.com/actions/runner-images/issues/15557
- https://github.com/actions/runner-images/issues/15606
- https://github.com/actions/runner-images/issues?q=is%3Aissue+label%3AAnnouncement+sort%3Acreated-desc
- 補助: WebSearch「Claude Code on the web cloud sessions DSA "Diffie-Hellman" January 4 2027」→ 該当する記述は見つからなかった

## 取得できなかった URL

- なし（試した URL はすべて取得できた）
- 一部だけ読んだもの: code.claude.com/docs/en/changelog（先頭 10 万字）、releases_linux.json（先頭 10 万字）
- 今回は試していないもの: github.com/dart-lang/sdk/tags、github.com/vercel/next.js/releases、claudekit.io（二次情報）、backlog.com / nulab.com（practitioner の報告では ENOTFOUND）

## 運用メモ

- ツールを呼ぶたびに PostToolUse フックのエラーが出た（`/root/.claude/hooks/wf-collector.py` が見つからない、`base64: invalid input`）。判定には影響していない。
