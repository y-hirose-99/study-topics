# trend-scout 調査メモ（2026-12-29 JST 実行）

- 対象期間: 前回レポート（2026-12-28 JST）以降〜今回（12/28〜12/29）
- 参照: CLAUDE.md、backlog.md、reports/2026-12-28.md

## 結論: 新規 0 件

年末のため、主な確認先には 12/28 以降の新しいリリースや告知がほとんどなかった。動きがあったのは runner-images の告知 1 件（#15606、12/28）だけで、backlog の次点「ランナーイメージ」に入る「既出の更新」にあたる。無理に埋めず、新規候補は出さない。

## 既出の更新

### runner-images #15606: Windows Server 2022 の PostgreSQL 14 → 17（2027-01-25 から）の告知が出し直された（12/28）

- 対象の backlog 候補: 「GitHub Actions ランナーイメージの 11 月の変更と `-latest` ラベルの棚卸し」（15、次点・条件付き）
- 内容（一次情報で確認済み）:
  - タイトルは "[Windows] PostgreSQL 14 will be replaced with PostgreSQL 17 on Windows Server 2022 starting January 25, 2027"。12/28 作成で Open。ラベルは Announcement / Area: Databases / OS: Windows
  - 展開開始は 2027-01-25 で、完了まで 2〜3 日。PostgreSQL 14 は 2026-11-12 に EOL
  - 変わるもの: サービス名 `postgresql-x64-14` → `postgresql-x64-17`、PGROOT / PGBIN / PGDATA のパスが `\14\` から `\17\` に変わる。サービスは既定で停止・無効のまま、ユーザー名とパスワードは変わらない
  - 回避策: パスを直書きせず PGBIN / PGROOT / PGDATA を使う、`Get-Service -Name postgresql*` でサービスを動的に引く、14 が必要ならワークフロー内でインストールするか `postgres:14` コンテナを使う
  - 本文が参照しているのは #15377 で、12/23 に Closed as not planned になった #15566 への言及はない
- 注意点:
  - 本文の「影響を受けるイメージ」一覧に Ubuntu / macOS まで並んでおり、タイトル（WS2022 のみ）と食い違う。#15456 や #15314 と同じく、タイトルの範囲（WS2022）だけを書く
  - 12/23 に backlog で「#15566 は構成に足さず追跡しない」としたが、日付を 1/26 → 1/25 に変えて出し直された。#15566 が not planned になった理由は今回もわからない（推測: 日程を直すための出し直し）
  - 1 月に予定された変更が #15552（.NET 9 削除）・#15557（MSYS2 UCRT64）・#15606 の 3 件になる。次点を出すなら、構成に 1 行足す程度でよい（推測）。点は変えない（社内で Windows ランナーと PostgreSQL を使っているかで効きが変わる）
- 根拠: https://github.com/actions/runner-images/issues/15606 （12/28）

## 変化なしを確認した確認先（一次情報、実際に取得したもの）

| 確認先 | 最新 | 12/28 以降の変化 |
|---|---|---|
| https://github.com/anthropics/claude-code/releases | v2.1.358（12/24） | なし |
| https://code.claude.com/docs/en/changelog | 2.1.358（December 24, 2026） | なし（先頭 10 万字のみ取得） |
| https://claude.com/changelog | 12/22「Projects can now message each other」 | なし |
| https://github.com/anthropics/claude-code-action/releases | v1.0.298（12/12） | なし |
| https://github.com/cli/cli/releases | v2.108.0（12/16） | なし |
| https://github.com/github/github-mcp-server/releases | v2.4.2（12/22） | なし |
| https://github.com/nulab/backlog-mcp-server/releases | v0.26.1（12/24） | なし |
| https://github.com/firebase/firebase-tools/releases | v16.0.1（12/17） | なし |
| https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json | stable 3.50.4（2026-12-21T22:22Z）/ beta 3.52.0-0.2.pre（12/19） | なし（先頭 10 万字のみ取得） |
| https://github.com/microsoft/vscode/releases | 1.151.1（12/19） | なし |
| https://github.com/google-gemini/gemini-cli/releases | stable v0.74.1（12/17）、preview v0.75.0-preview.1（12/17）、最新の nightly は 12/18 | なし |
| https://github.com/actions/runner-images/issues?q=is%3Aissue+label%3AAnnouncement+sort%3Acreated-desc | #15606（12/28 作成） | **あり（上記「既出の更新」）**。#15552・#15557 は Open のまま |

## 参考: 検索結果で見たが候補にしないもの

- Firebase SDK for Flutter の BoM 5.3.0（12/14 とされる）: 検索結果の要約でしか見ていない（firebase.google.com は前回まで ENOTFOUND のため試していない）。期間外で、中身は各 SDK の版をまとめたものだけ。候補にしない。
- GitHub Copilot で Gemini Helium が GA（12/18 とされる）: 見たのはまとめサイトだけで、期間外。前回の参考「Workspace 12/18 週次まとめ（Gemini Helium）」と同じ話。過去テーマ（Copilot → Claude 比較）にも近いので候補にしない。
- 12/28〜12/29 付けで Claude Code / Gemini / GitHub の告知は、検索でも見つからなかった（見つかったのはまとめサイトだけ）。

## 取得できなかった URL

- https://workspaceupdates.googleblog.com/ → ENOTFOUND（今回 1 回だけ試した。セッションのネットワーク許可外の可能性が高い）
- 前回まで ENOTFOUND が続いていたので試していないホスト: github.blog、blog.google、workspace.google.com、vercel.com、docs.cloud.google.com、code.visualstudio.com、devblogs.microsoft.com、docs.github.com、dart.dev、firebase.google.com、nulab.com
  - workspaceupdates.googleblog.com と github.blog をセッションのネットワーク設定で許可しないと、Workspace と GitHub 公式の一次情報は確認できないまま
- 一部だけ取得したもの（先頭 10 万字、必要な部分は取得済み）: https://code.claude.com/docs/en/changelog 、 https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json

## 運用メモ

- 今回も、ツールを呼ぶたびに PostToolUse フックのエラーが出た（`/root/.claude/hooks/wf-collector.py` が見つからない、`base64: invalid input`）。調査には影響していない。
