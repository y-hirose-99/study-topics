# critic 判定メモ 2026-12-29（JST）

- 対象: notes/trend-scout.md、notes/practitioner.md（どちらも新規候補 0 件、既出の更新は runner-images #15606 の 1 件）
- 突き合わせ: CLAUDE.md、backlog.md、reports/2026-12-28.md
- 照合した原文: 下の各項目の URL（今回 WebFetch / WebSearch で確認したもの。WebFetch は要約を返すので、引用は要約経由）

## 結論（要約）

| 論点 | 判定 |
|---|---|
| (1) 「新規候補 0 件」 | **妥当**。抜き取り 10 か所で 12/28 以降の新しい一次情報は #15606 だけ |
| (2a) #15606 の内容 | **2 人の報告と原文は一致**。ただし「#15566 の出し直し」は推測のまま（どちらの issue も相手に触れていない） |
| (2b) backlog #15566「追跡しない」 | **撤回して直す**（文案は下）。12/23 の行は消さず「12/29 撤回」を付ける |
| (2c) 次点ランナーイメージ 15 点 | **据え置きで妥当**。上げる材料なし。タイトル「11 月の変更」は中身と合わなくなったので、出すなら改題 |
| (3) TOP3（17 / 16 / 16） | **据え置きで妥当**。12/29 に期限が来る候補はない。次は 1/5 の回で TOP1 → 16 |
| (4a) Firebase Flutter BoM 5.3.0 | **候補にしない判断は妥当** |
| (4b) Copilot の Gemini Helium GA | **候補にしない判断は妥当。ただし理由の一部（Workspace 12/18 の Helium と「同じ話」）は裏付けなし**なので、レポートでは書かない |

---

## (1) 「新規候補 0 件」— 妥当

critic が今回取得して確かめた結果（2 人の報告とすべて一致）:

| 確認先 | 最新 | 12/28 以降 |
|---|---|---|
| https://github.com/anthropics/claude-code/releases | v2.1.358（24 Dec）、次が v2.1.357（23 Dec） | なし |
| https://claude.com/changelog | Dec 22「Projects can now message each other」 | なし |
| https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json | stable 3.50.4（2026-12-21T22:22Z）、beta 3.52.0-0.2.pre（12/19） | なし（先頭 10 万字） |
| https://github.com/dart-lang/sdk/tags | 3.15.0-306.0.dev（12/29）まで dev のみ | stable / beta タグなし（dev は対象外） |
| https://github.com/cli/cli/releases | v2.108.0（16 Dec） | なし |
| https://github.com/github/github-mcp-server/releases | v2.4.2（22 Dec） | なし |
| https://github.com/firebase/firebase-tools/releases | v16.0.1（17 Dec） | なし |
| https://github.com/microsoft/vscode/releases | 1.151.1（19 Dec） | なし |
| runner-images の Announcement 一覧（created-desc） | #15606（12/28） | **12/27 以降の起票は #15606 だけ** |
| WebSearch「Claude Code release December 29 2026」 | 2.1.358 より新しい版の情報なし（まとめサイトのみ） | なし |

見落としの可能性（推測）:
- Xcode / Android Studio / Gradle 系は今回も誰も見ていない。年末で判断は変わらないと見るが、3 回続けて未確認なので、年明け最初の回には誰かが見るべき。
- workspaceupdates.googleblog.com・github.blog・firebase.google.com は今回も ENOTFOUND。Workspace / GitHub 公式 / Firebase 公式の一次情報は確かめられないまま（前回の人間への確認 4 を継続）。

## (2) runner-images #15606 と次点「ランナーイメージ」

### (2a) 原文照合 — 報告と一致

https://github.com/actions/runner-images/issues/15606 の原文（要約経由）:
- タイトル: "[Windows] PostgreSQL 14 will be replaced with PostgreSQL 17 on Windows Server 2022 starting January 25, 2027"
- 12/28 起票、Open、ラベル Announcement / Area: Databases / OS: Windows、起票者・担当 v-dovchar、コメントなし
- 展開は 2027-01-25 開始、2〜3 日。PostgreSQL 14 は 2026-11-12 に EOL、WS2025 と揃える、要望は #15377
- 変わる値: サービス名 `postgresql-x64-14` → `-17`、PGROOT `C:\Program Files\PostgreSQL\14` → `\17`、PGBIN、PGDATA `C:\PostgreSQL\14\data` → `\17\data`。サービスは既定で停止・無効、ユーザー名とパスワードは不変
- 回避策: `PGBIN` / `PGROOT` / `PGDATA` を使う、`Get-Service -Name postgresql*`、14 が要るならワークフローで入れるか `postgres:14` コンテナ
- 本文の「影響を受けるイメージ」に Ubuntu 22.04/24.04/26.04、macOS 15/26、Xcode 27 Arm64、WS2025、Windows 11 Desktop まで並ぶ → タイトル（WS2022）と食い違う。2 人の「タイトルの範囲だけ書く」は妥当

#15566 との関係（https://github.com/actions/runner-images/issues/15566 ）:
- タイトルは同じで日付だけ "January 26, 2027"。12/21 起票、"Not planned"。本文は「展開は 1/26 開始、"several days"」（#15606 は「2〜3 日」）
- Announcement 一覧の表示では Close も 12/21（起票と同じ日）。Close した人・理由・コメントは表示なし
- #15606 は #15566 に触れておらず、#15566 にも #15606 への参照はない。#15377（11/21 起票、Open・In progress、11/24 に担当者が "PR prepared."）にもどちらへの参照もない（https://github.com/actions/runner-images/issues/15377 ）
- → 「日程を直すための出し直し」は筋が通るが**推測**。「not planned は取りやめではなかった」と断定もしない（言えるのは「同じ担当者が同じ内容を 1/25 開始で再告知した」まで）

### (2b) backlog の直し方

12/23 の「#15566 … Closed as not planned で理由不明 → 構成に足さず追跡しない」は**撤回**。12/23 の行は消さず、末尾に「（12/29 撤回）」を付け、次の 1 行を足す:

> 12/29: #15606（12/28 起票、Open）で WS2022 の PostgreSQL 14→17 が 2027-01-25 開始（2〜3 日）として再告知。#15566（12/21 起票・同日 not planned、1/26 開始）とは担当者・内容が同じだが相互参照なし、Close 理由も不明のまま（出し直しは推測）→ 12/23 の「追跡しない」を撤回し #15606 を追う。書くのはタイトルの範囲（WS2022）だけ（本文のイメージ一覧は食い違い）。1 月の変更 3 件目として構成に 1 行。15 据え置き

### (2c) 次点の点 15 — 据え置きで妥当

- 上げない理由: #15606 は WS2022 で PostgreSQL のサービスを使うワークフローだけの話。Flutter 中心の社内で当てはまる人は少ないと見る（推測、2 人と同じ）。「実務への効き」は社内 CI 次第という既存の条件から動かない。15 分構成の要点も増えない（1 行追加）。
- 下げない理由: 1 月の告知が #15552（12/17）・#15557（12/18）・#15606（12/28）と揃い、新しさはむしろ保たれている。
- 厳しめの指摘:
  1. タイトル「11 月の変更と `-latest` ラベルの棚卸し」は、12/25 に「1 月の #15552・#15557 を主役に組み直す」と決めた時点で中身と合っていない。出すなら「1 月にランナーイメージで壊れるもの（.NET 9 削除・MSYS2 UCRT64・WS2022 の PostgreSQL 17）」のように改題する。改題しないなら 15 は付けられない（11 月の話は期限切れ）。
  2. #15552・#15557 は今回も Open・12/20 以降コメントなし、開始予定 1/4 のまま（https://github.com/actions/runner-images/issues/15552 、 https://github.com/actions/runner-images/issues/15557 ）。人間の返事が 1/4 を過ぎると「これから壊れる」ではなく「もう変わった」話になり、デモの組み方が変わる。次の発表の回が 1/5 なので、1/4 までに返事がなければ #15606（1/25）を主役に回すか、点を見直す（提案）。
  3. 棚卸しデモの grep（practitioner 案）は、サービス名とパスを直書きしていない社内リポジトリでは何も出ない。出すなら事前に社内の `.github/` で当たりがあるか確かめる（リハーサル条件）。

## (3) TOP3 の点と順位（12/29 時点）— 据え置きで妥当

| 順位 | 候補 | 今回 | 根拠と期限 |
|---|---|---|---|
| 1 | Flutter 3.50 移行 | 17（5/4/4/4） | 新しさ 5 の根拠は 3.50.2（公開 12/5 00:07Z）。1/5 の回から 4 → 16（確定済み）。12/29 時点では 1 か月以内 |
| 2 | `/code-review` + `/loop` | 16（4/4/3/5） | 新しさはすでに 4。1/19 の回から 15 は提案のまま未確定 |
| 3 | VS Code ターミナル読み取り | 16（5/3/4/4） | 根拠 2.1.345（12/10）。1/11 の回から 15 |

- 12/22〜12/29 に、TOP3 の点の根拠を変える一次情報（Claude Code の新版、Flutter stable の新版）は出ていない。
- 2 位と 3 位の並びはデモ映え 5 対 4 で TOP2 が上。前回と同じ。
- 注意: 1/5 の回は TOP1〜3 が 16 / 16 / 16 で並ぶ（TOP1 が 16 に下がるため）。同点ルール（案: 実務 → デモ映え）が決まっていないと順位が付けられない。実務は Flutter 4・`/code-review` 4・VS Code 3、デモ映えは 4・5・4 なので、案どおりなら 1/5 は `/code-review` → Flutter → VS Code の順になる（計算）。年内最後のレポートで人間に再確認すべき。

## (4) 参考扱いの 2 件

### (4a) Firebase SDK for Flutter BoM 5.3.0 — 候補にしない判断は妥当

- 検索結果の要約では BoM 5.3.0 は 2026-12-14。各プラグインの版の表（firebase_core 5.3.0、cloud_firestore 7.3.0 など、Dart ^3.12.0 / Flutter >=3.44.0）しか見えず、中身の変更点は出てこない。
- 一次情報 https://firebase.google.com/support/release-notes/flutter.md は ENOTFOUND。根拠は検索要約のみで、CLAUDE.md の減点対象。
- 12/14 で対象期間（12/28〜12/29）の外。版のまとめなので 15 分の軸にならない。
- 補足: 要約の「Flutter >=3.44.0」は TOP1（3.50 系）と矛盾しない。TOP1 に足す材料にもならない。

### (4b) GitHub Copilot の Gemini Helium GA — 候補にしない判断は妥当（理由は 1 つ直す）

- 検索で見えたのは二次情報だけ（technosports、ai-tldr.dev、alphasignal など）。そこが参照する github.blog の changelog（2026-12-18 付けとされる）は ENOTFOUND で読めない。
- 却下理由として通るもの: 二次情報のみ、12/18 で期間外、社内は Claude / Gemini 中心で Copilot の契約が残っているかも未確認（前回の人間への確認 1 と同じ問題）、モデルが 1 つ増えただけで 15 分にならない。
- **通らないもの**: trend-scout の「前回の参考『Workspace 12/18 週次まとめ（Gemini Helium）』と同じ話」。Workspace 側の Helium と Copilot のモデルピッカーの Helium が同じものか、どちらの一次情報でも確かめていない。レポートに「同じ話」とは書かない。「過去テーマ（Copilot → Claude 比較）に近い」も弱い理由（モデル追加の話で比較ではない）。主な理由は上の 4 つにする。

## 持ち越しで日付が迫っているもの（点ではなく周知）

- **12/30（明日）**: Copilot code review の請求先が組織に既定で変わる（前回の人間への確認 1、本文未読のまま）。今回のレポートでも先頭に残す。返事がなければ、明日を過ぎた時点でこの確認は意味がなくなる。
- **1/4**: #15552・#15557 の開始予定。次点を出すかの返事の期限。
- **1/5 9:00 JST**: advisor が既定で止まる（文案は reports/2026-12-23.md）。
- **1/5 の回**: TOP3 が 16 で並ぶ → 同点ルールの返事が要る。

## 取得状況

- 今回取得した URL:
  - https://github.com/actions/runner-images/issues/15606
  - https://github.com/actions/runner-images/issues/15566
  - https://github.com/actions/runner-images/issues/15377
  - https://github.com/actions/runner-images/issues/15552
  - https://github.com/actions/runner-images/issues/15557
  - https://github.com/actions/runner-images/issues?q=is%3Aissue+label%3AAnnouncement+sort%3Acreated-desc
  - https://github.com/anthropics/claude-code/releases
  - https://claude.com/changelog
  - https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json （先頭 10 万字）
  - https://github.com/dart-lang/sdk/tags （12/24〜12/29 の 1 ページ目のみ）
  - https://github.com/cli/cli/releases
  - https://github.com/github/github-mcp-server/releases
  - https://github.com/firebase/firebase-tools/releases
  - https://github.com/microsoft/vscode/releases
- 取得できなかった URL（ENOTFOUND、セッションのネットワーク許可外とみられる）:
  - https://firebase.google.com/support/release-notes/flutter.md
  - https://github.blog/changelog/2026-12-18-gemini-helium-in-github-copilot/
  - 読むには firebase.google.com と github.blog をセッションのネットワーク設定で許可する必要がある
- 検索結果（二次情報）だけで使ったもの: Firebase BoM 5.3.0 の日付と版の表、Copilot の Gemini Helium GA
- #15566 の Close 日（12/21）は issue 一覧の表示から読んだもの。issue ページ自体には Close 日・Close した人が出ていない。
- 今回も、ツールを呼ぶたびに PostToolUse フックのエラー（`wf-collector.py` が見つからない、`base64: invalid input`）が出た。判定には影響していない。
