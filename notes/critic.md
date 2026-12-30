# critic 判定メモ 2026-12-30（JST）

- 対象: notes/trend-scout.md、notes/practitioner.md（どちらも新規候補 0 件。既出の更新は runner-images #15315 / #15552 / #15557 / #15606 / #14254、Gemini agent の二次情報、Xcode / Android Studio の確認）
- 突き合わせ: CLAUDE.md、backlog.md、reports/2026-12-29.md
- 照合した原文: 下の各項目の URL（今回 WebFetch / WebSearch で確認したもの。WebFetch は要約を返すので、引用は要約経由）

## 結論（要約）

| 論点 | 判定 |
|---|---|
| (1) 「新規候補 0 件」 | **妥当（条件付き）**。抜き取り 15 か所で 12/29〜12/30 の新しい stable 系リリースは見つからない。ただし **trend-scout の Android Studio の記述は誤り**: developer.android.com は ENOTFOUND ではなく取得でき、現在の stable は **Rabbit 3**（Rabbit 2 ではない）。Rabbit 3 のリリース日は取れず、期間内かは不明（期間外と推測） |
| (2a) #15315 のコメント 3 件 | **報告と原文は一致**。点は変えない。ただし **backlog に「12/2 に revert 済み」が書かれていない**のが問題 → 1 行足す（文案は下） |
| (2b) #15552 の Ubuntu Slim 矛盾 | **原文で確認、報告どおり**。backlog に 1 行足す（スライドに Slim を載せない）。点は変えない |
| (2c) #15557 / #15606 | 変化なし（原文確認）。メモ追加不要 |
| (2d) #14254 | 日程は原文と一致。**backlog に足さない**（1 月の話と混ぜない）。入れるなら想定問答 1 行 |
| (3) TOP3（17 / 16 / 16）と次点 | **12/30 時点で変化なし**。12/30 に期限が来る点の変化はない。次の変化は 1/4（次点ランナーイメージ）と 1/5 の回（TOP1 → 16） |
| (4) Gemini agent の「2027 年 1 月にかけて」 | **点に反映しない判断は妥当**。本文は今回も ENOTFOUND。backlog に足すなら「検索要約のみ」と明記、足さなくてもよい |

---

## (1) 「新規候補 0 件」— 妥当（Android Studio の記述は直す）

critic が今回取得して確かめた結果:

| 確認先 | 最新 | 12/29 以降 |
|---|---|---|
| https://github.com/anthropics/claude-code/releases | v2.1.358（24 Dec）→ v2.1.357（23 Dec）→ v2.1.356（22 Dec） | なし |
| https://registry.npmjs.org/-/package/@anthropic-ai/claude-code/dist-tags | `{"stable":"2.1.352","latest":"2.1.358","next":"2.1.358"}` | なし（practitioner と一致） |
| https://claude.com/changelog | Dec 22, 2026「Projects can now message each other」 | なし |
| https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json | stable 3.50.4（2026-12-21T22:22Z）、beta 3.52.0-0.2.pre（12/19） | なし（先頭 10 万字） |
| https://github.com/dart-lang/sdk/tags | 3.15.0-309.0.dev（12/30）まで dev のみ（300〜309） | stable / beta タグなし |
| https://github.com/cli/cli/releases | v2.108.0（16 Dec） | なし |
| https://github.com/nulab/backlog-mcp-server/releases | v0.26.1（24 Dec） | なし |
| https://github.com/firebase/firebase-tools/releases | v16.0.1（17 Dec） | なし |
| https://github.com/microsoft/vscode/releases | 1.151.1（19 Dec） | なし |
| https://github.com/google-gemini/gemini-cli/releases | stable v0.74.1（17 Dec）、nightly 最新 12/18 | なし |
| runner-images Announcement 一覧（created-desc） | #15606（12/28）が最新 | なし |
| https://developer.android.com/studio/preview/features | 表: **Rabbit 3 = Stable**、AGP 9.5.0 = Stable、Stingray 1 = RC、Stingray 2 = Canary | 日付の記載なし |
| https://developer.android.com/studio/releases | 「Download Android Studio Rabbit 3 \| 2026.2.3 Patch 1」 | リリース日の記載なし（ある日付はライセンス文の April 28, 2026 だけ） |
| https://developer.android.com/studio/releases/past-releases | Rabbit 2（October 2026）、Patch 1〜3 + AGP 9.5.1〜9.5.3（November 2026）。ページ最終更新 2026-12-07 UTC | Rabbit 3 の項目なし |

厳しめの指摘:
1. **trend-scout の「最新の stable 系は Rabbit 2」は誤り**。根拠は検索要約で、一次情報（preview/features の表、releases のダウンロード見出し）では Rabbit 3 が stable、Patch 1 まで出ている。検索要約（今回の WebSearch でも「Rabbit 3 は Canary」と出た）は古いキャッシュとみられ、使わない。
2. **trend-scout は developer.android.com を「ENOTFOUND が続いたホスト」として試していないが、今回は普通に取得できた**。ENOTFOUND だったのは androidstudio.googleblog.com だけ。ホストを推測でまとめて諦めない。
3. Rabbit 3 のリリース日は一次情報で取れなかった。past-releases が 12/7 更新で Rabbit 2 を「過去版」にしていることから、12/7 前後に stable になったと**推測**（期間外の可能性が高い）。そのため今回の「新規 0 件」は覆さない。
4. 候補にするかは別問題: IDE の版上げだけでは 15 分の軸にならない。Flutter 中心のモバイル勢は Android Studio を使う人が多いので「実務への効き」は出得るが、Rabbit 3 の新機能ページを読んでいない（Rabbit 3 の release notes ページの場所も未特定）。**年明け最初の回で、Rabbit 3 のリリース日と新機能を一次情報で確認する**（宿題、点なし）。参考: Rabbit 2（10 月）の BYOA（外部エージェントを IDE に追加）は past-releases に載るが、10 月で古く、今回の判定には使わない。
5. Xcode 27.3（12/14）は期間外、という 2 人の判断は妥当（Apple のページは今回 critic は再取得していない）。

## (2) 既出の更新（すべて次点「ランナーイメージ」）

### (2a) #15315（D: を ReFS へ）— 報告と一致。backlog に revert を書く

原文（https://github.com/actions/runner-images/issues/15315 、要約経由）:
- Open。12/29 のコメント 3 件はすべて関連ラベルなし（0xfeeddeadbeef: Server 2022 の ReFS 3.7 で Swift のリンク失敗 / OranguTech: opt-in イメージで試して NTFS に戻せる道を残す提案 / BattleAnnie: ReFS で Windows コンテナが壊れる、以前の Docker デーモン失敗のコメントを参照）。
- ラベル付きの最新コメントは paveliak（Contributor、12/2）の "We reverted the change."。再適用の日程なし。

判定:
- 点は変えない（ユーザーの要望・報告で、メンテナの方針は出ていない）。practitioner の「1 月の 3 件に足さない」「『1 月に ReFS になる』とは言わない」は妥当。
- **問題は backlog 側**: 11/30 のメモは「#15315/#15314 は 11/30 展開開始・2〜3 日」のままで、**12/2 の revert が書かれていない**。これだと発表で「D: は ReFS になった」と言いかねない。次の 1 行を足す:

> 12/30: #15315 は 12/2 にメンテナ（Contributor 表示）が "We reverted the change." と書いたまま Open、再適用の日程なし。12/29 のユーザーコメント 3 件（Server 2022 で Swift のリンク失敗、opt-in イメージの提案、Windows コンテナが壊れる）はメンテナの返答なし → 構成に入れない。言うなら「ReFS 化は 12/2 に revert、再開の予定は出ていない」の 1 行まで。15 据え置き

- 注意: #15314（Arm64 の workspace が D:）も revert されたかは今回確認していない。「#15314 も revert」とは書かない。

### (2b) #15552 の Ubuntu Slim 矛盾 — 原文で確認

原文（https://github.com/actions/runner-images/issues/15552 、要約経由）:
- "[All OSs] Removal of .NET 9 from runner images"、12/17 起票、1/4 開始予定、コメントなし。
- 「Runner images affected」に Ubuntu Slim が入っている。一方 Breaking changes 節に "Ubuntu Slim is not affected because it does not preinstall the .NET 9 SDK." とある。ページ内で解消されていない。

判定: practitioner の報告どおり。本文に理由付きで「影響なし」とあるので実害はほぼないが、**どちらとも断定せずスライドに Slim を載せない**のが妥当。backlog に足す 1 行:

> 12/30: #15552 は本文で Ubuntu Slim が「影響を受けるイメージ」一覧と「影響なし（.NET 9 SDK をプリインストールしていない）」の両方に書かれ矛盾 → Slim はスライドに載せない。1/4 開始予定・コメントなしのまま。15 据え置き

- 点は変えない（矛盾は Slim 1 行で、構成にも点にも効かない）。#15606・#15456・#15314 の「本文のイメージ一覧がタイトルと食い違う」と同じ種類の雑さで、この repo の Announcement の「影響を受けるイメージ」欄はテンプレートの写しが疑われる（推測）。**この枠を出すなら、影響範囲はタイトルと Breaking changes 節から取り、一覧は信用しない**、と構成メモに 1 行入れておくとよい。

### (2c) #15557 / #15606 — 変化なし

- #15557（https://github.com/actions/runner-images/issues/15557 ）: Open（Backlog 列）、1/4 開始・2〜3 日、コメントなし。対象外は `MSYSTEM` を自分で指定しているワークフロー、`msys2/setup-msys2`、Windows 11 Arm64（CLANGARM64 のまま）。practitioner と一致。
- #15606（https://github.com/actions/runner-images/issues/15606 ）: Open、1/25 開始・2〜3 日、コメントなし。
- backlog への追加は不要。

### (2d) #14254（Ubuntu 22.04 廃止）— backlog に足さない

原文（https://github.com/actions/runner-images/issues/14254 ）: Open、非推奨開始 2026-09-17、廃止 2027-04-17、brownout は 3/23・3/30・4/6・4/13 の 14:00〜00:00 UTC（ページに年の表記なし、2027 は文脈から）。最新コメントは 12/18（ユーザー）。

- practitioner の日程は一致。「一覧の更新日 12/27」は critic は確認していない（issue ページ上は 12/18 以降のコメントなし）。
- 1 月の変更と混ぜると 15 分に収まらない。backlog には足さず、出すときに想定問答 1 行（「春に 22.04 が止まる、brownout あり」）で十分。practitioner の書き方「14:00〜24:00」は原文の表記「14:00 to 00:00」に合わせて「14:00〜翌 0:00 UTC」と書く。

## (3) TOP3 と次点の点（12/30 時点）— 変化なし

| 順位 | 候補 | 今回 | 根拠と期限 |
|---|---|---|---|
| 1 | Flutter 3.50 移行 | 17（5/4/4/4） | 新しさ 5 の根拠は 3.50.2（12/5 00:07Z 公開）。1/5 の回から 16（確定済み）。stable は 3.50.4 のまま（原文確認） |
| 2 | `/code-review` + `/loop` | 16（4/4/3/5） | Claude Code の新版なし（v2.1.358 のまま）。1/19 の回から 15 は提案のまま |
| 3 | VS Code ターミナル読み取り | 16（5/3/4/4） | 根拠 2.1.345（12/10）。1/11 の回から 15 |
| 次点 | 許可確認との付き合い方 | 15 | 変化なし |
| 次点 | ランナーイメージ | 15（改題が条件） | 1/4 開始予定の #15552・#15557 は動きなし。上の 2 行を足しても点は不変 |

- 12/30 に期限で点が動く候補はない。
- 12/30 が期限だったのは点ではなく周知（Copilot code review の請求先が組織に既定で変わる）。**今日が当日**なので、今回のレポートで返事がなければ「確認 1」は役目を終える。次回以降のレポートに持ち越さない（残すなら「12/30 に切り替わった、契約があれば請求先を事後確認」に書き換える）。
- 次回レポートが 1/4 以降になる場合: 次点ランナーイメージは「これから壊れる」話ではなくなるので、#15606（1/25）主役に組み替えるか点を見直す（前回 critic 条件のまま）。1/5 の回は TOP3 が 16 / 16 / 16 で並び、同点ルール未定のままでは順位が付かない（前回と同じ指摘）。

## (4) Gemini agent の二次情報 — 点に反映しないのが正しい

- https://workspaceupdates.googleblog.com/2026/12/bringing-gemini-agent-and-new-admin-controls-to-Google-Workspace-Business-plans.html は今回 critic が試しても ENOTFOUND。「2027 年 1 月にかけて広げる」は検索要約の文言で、本文で確かめていない。
- 点に反映しない理由:
  1. CLAUDE.md の根拠ルールで、二次情報は加点材料にならない。
  2. 現在の 13（5/3/4/1）は 12/18 に一次情報（cloud.google.com の Google Cloud ブログ、12/9）で付け直したもので、この要約は点のどの軸も動かさない。「1 月にかけて」は社内テナントで使えるかの答えにならない（実務への効きもデモ映えも、社内管理者の opt-in 画面の有無で決まる）。
  3. 「既存顧客は 12/16〜管理者 opt-in」は 12/28 にすでに検索要約として backlog にある。今回の新しさは「1 月にかけて」だけで、情報量はほぼない。
- backlog の扱い: 足さなくてよい。足すなら「12/30: 検索要約のみ（本文 ENOTFOUND）で『2027 年 1 月にかけて広げる』。点不変」と二次情報であることを明記する。「対象エディションは不明」は撤回しない（一次情報で確かめていないため）。

## 取得状況

- 今回取得した URL:
  - https://github.com/anthropics/claude-code/releases
  - https://registry.npmjs.org/-/package/@anthropic-ai/claude-code/dist-tags
  - https://claude.com/changelog
  - https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json （先頭 10 万字）
  - https://github.com/dart-lang/sdk/tags （1 ページ目、12/26〜12/30）
  - https://github.com/cli/cli/releases
  - https://github.com/nulab/backlog-mcp-server/releases
  - https://github.com/firebase/firebase-tools/releases
  - https://github.com/microsoft/vscode/releases
  - https://github.com/google-gemini/gemini-cli/releases
  - https://github.com/actions/runner-images/issues?q=is%3Aissue+label%3AAnnouncement+sort%3Acreated-desc
  - https://github.com/actions/runner-images/issues/15315
  - https://github.com/actions/runner-images/issues/15552
  - https://github.com/actions/runner-images/issues/15557
  - https://github.com/actions/runner-images/issues/15606
  - https://github.com/actions/runner-images/issues/14254
  - https://developer.android.com/studio/preview/features
  - https://developer.android.com/studio/releases （全体 20 万字のうち 0〜20 万字、末尾 4 千字は未読）
  - https://developer.android.com/studio/releases/past-releases
- 取得できなかった URL:
  - https://workspaceupdates.googleblog.com/2026/12/bringing-gemini-agent-and-new-admin-controls-to-Google-Workspace-Business-plans.html → ENOTFOUND（読むには workspaceupdates.googleblog.com をセッションのネットワーク設定で許可する必要がある）
- 今回試していない: https://developer.apple.com/news/releases/ （2 人の報告を採用）、github.blog、androidstudio.googleblog.com（trend-scout / practitioner が ENOTFOUND を確認済み）
- 検索結果（二次情報）だけで見たもの: Android Studio の「Rabbit 3 は Canary」という要約（一次情報と矛盾、古いキャッシュと推測、使わない）
- 未確認: Android Studio Rabbit 3 の stable リリース日と新機能、#15314 が revert されたか、#14254 の一覧上の 12/27 更新の中身
- 今回も、ツールを呼ぶたびに PostToolUse フックのエラー（`/root/.claude/hooks/wf-collector.py` が見つからない、`base64: invalid input`）が出た。判定には影響していない。
