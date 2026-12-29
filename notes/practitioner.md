# practitioner 調査メモ（2026-12-29 JST 実行）

- 対象期間: reports/2026-12-28.md の後（12/28〜12/29）
- 観点: 社内（Flutter 中心のモバイル / Web / インフラ、Google Workspace + Gemini、Backlog、GitHub、Claude Team）で明日から試せるか
- 読んだもの: CLAUDE.md、backlog.md、reports/2026-12-28.md

## 結論: 新規 0 件

12/28 以降、主な確認先に新しいリリース・告知はなかった（年末で止まっている）。無理に埋めない。
唯一の新しい一次情報は runner-images #15606（12/28 起票）で、これは既出候補「ランナーイメージ」の更新として下に書く。

## 既出の更新

### 1. 次点「GitHub Actions ランナーイメージの変更と `-latest` ラベルの棚卸し」（15 点、条件付き）: #15606 が出た
- 内容（原文取得済み）: Windows Server 2022 イメージの PostgreSQL 14 を 17 に置き換える。**イメージ展開は 2027-01-25 開始、2〜3 日かかる**。
  - 変わる値: サービス名 `postgresql-x64-14` → `postgresql-x64-17`、`C:\Program Files\PostgreSQL\14` → `\17`、`PGBIN`、`PGDATA`（`C:\PostgreSQL\14\data` → `\17\data`）
  - サービスは既定で停止・無効のまま、ユーザー名・パスワードは変わらない
  - 影響: サービス名や `\14\` を含むパスを直書きしているワークフローは失敗する
  - 回避策: `PGBIN` / `PGROOT` / `PGDATA` 環境変数を使う、`Get-Service -Name postgresql*` で動的に探す、14 が必須ならワークフロー内でインストールするか `postgres:14` コンテナ
  - 理由: PostgreSQL 14 は 2026-11-12 に EOL、WS2025 と揃える。要望は #15377（11/21 起票、Open・In progress）
- backlog との関係: 12/23 に「#15566（WS2022 の PostgreSQL 14→17、1/26 予定）は Closed as not planned、理由不明 → 追跡しない」としていた。**#15606 は同じ内容を日付だけ 1/25 に変えて出し直したものと読める（推測。#15606 本文は #15566 に触れていない）**。「not planned＝取りやめ」ではなかった可能性が高い。
- 注意: 本文の「対象イメージ」一覧に Ubuntu・macOS まで載っていて、タイトル（Windows Server 2022）と食い違う。#15314・#15456 と同じテンプレートの書き損じと推測。スライドではタイトルの範囲（WS2022）だけ書く。
- 判断材料: 1 月の主役は依然 #15552（.NET 9 削除）と #15557（MSYS2 既定 UCRT64、1/4 開始、12/20 以降コメントなし・Open のまま）。#15606 は「1 月の変更 3 つ目」として 1 行追加が妥当。社内 CI が Windows ランナーで PostgreSQL を使っていなければ影響なし（Flutter 中心の社内では使っている人は少ないと推測）→ **点は 15 据え置き**。棚卸しデモ（`grep -r "postgresql-x64-14\|PostgreSQL\\\\14" .github/`）は 1 行で見せられるので、出す場合のデモ素材にはなる。
- 根拠: https://github.com/actions/runner-images/issues/15606 （公開 2026-12-28）、https://github.com/actions/runner-images/issues/15377 、https://github.com/actions/runner-images/issues/15557

### 2. TOP1〜3・その他保留: 変化なし（確認結果）
- TOP1 Flutter: stable 3.50.4（12/21）/ beta 3.52.0-0.2.pre（12/19）のまま（releases_linux.json）
- TOP2 `/code-review` / TOP3 VS Code: Claude Code v2.1.358（12/24）が最新のまま（GitHub Releases、npm `latest` も 2.1.358）。デモの版や前提に影響する変更なし
- claude.com/changelog: 12/22「Projects can now message each other」が最新のまま
- code.claude.com/docs/en/whats-new: 取得できた一覧は Week 37（2026-09）までしか載っておらず、12 月の週次まとめはこのページからは確認できなかった（ページのキャッシュか一覧の切り詰めと推測）。点には影響なし
- gh v2.108.0（12/16）、GitHub MCP Server v2.4.2、Backlog MCP Server v0.26.1（12/24）、Firebase CLI v16.0.1（12/17）、VS Code 1.151.1（12/19）、Gemini CLI stable v0.74.1（12/17、以降は nightly のみ）、claude-code-action v1.0.298（12/12）: いずれも新リリースなし

## 候補にしなかったもの
- 検索要約で出た「`sandbox.allowNewRepositories`（macOS、12/11）」「VS Code の新 look の吹き出し表示（12/15〜16）」は対象期間外で、どちらも既出（許可確認枠 / TOP3 のスクショ撮り直しメモ）の範囲。本文未確認のため採らない

## 取得できなかった URL
- https://github.blog/changelog/ → ENOTFOUND（セッションのネットワーク許可外。前回レポートの人間への確認 4 と同じ）
- 一部だけ取得: https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json （先頭 10 万字、必要な部分は取得済み）
- 前回まで ENOTFOUND が続いているため今回は試していないホスト: workspaceupdates.googleblog.com、blog.google、workspace.google.com、docs.github.com、firebase.google.com、dart.dev、code.visualstudio.com、devblogs.microsoft.com、nulab.com

## 確認した URL（取得成功）
- https://github.com/anthropics/claude-code/releases
- https://registry.npmjs.org/@anthropic-ai/claude-code/latest
- https://claude.com/changelog
- https://code.claude.com/docs/en/whats-new.md
- https://github.com/cli/cli/releases 、https://github.com/cli/cli/releases/latest
- https://github.com/github/github-mcp-server/releases
- https://github.com/nulab/backlog-mcp-server/releases
- https://github.com/firebase/firebase-tools/releases
- https://github.com/google-gemini/gemini-cli/releases
- https://github.com/microsoft/vscode/releases
- https://github.com/anthropics/claude-code-action/releases
- https://github.com/actions/runner-images/issues?q=is%3Aissue+label%3Aannouncement+sort%3Acreated-desc
- https://github.com/actions/runner-images/issues/15606 、/15377 、/15557
- https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json

## 運用メモ
- ツール呼び出しごとに PostToolUse フックのエラー（`/root/.claude/hooks/wf-collector.py` が見つからない、`base64: invalid input`）が出た。調査には影響なし
