# practitioner 調査メモ（2026-12-28 JST 実行）

- 対象期間: 2026-12-25 朝のレポート以降（12/25〜12/28）
- 観点: Flutter モバイル / Web / インフラ、Google Workspace・Backlog・GitHub・Claude Team で明日から試せるか

## 新規候補: 0 件

年末で一次情報の動きがほぼなかった。下の一次情報を確認したが、12/25 以降に出たリリースや告知は見つからなかった。無理に埋めていない。

| 確認先 | 最新（今回確認） | 12/25 以降の動き |
|---|---|---|
| Claude Code（GitHub Releases / npm） | v2.1.358（12/24）。npm の dist-tags は latest/next 2.1.358、stable 2.1.352 | なし |
| claude.com/changelog | 12/22「Projects can now message each other」が最新 | なし |
| claude-code-action | v1.0.298（12/12） | なし |
| gh CLI | v2.108.0（12/16） | なし |
| GitHub MCP Server | v2.4.2（12/22） | なし |
| Backlog MCP Server | v0.26.1（12/24） | なし |
| Flutter（releases_linux.json） | stable 3.50.4（12/21 22:22Z）/ beta 3.52.0-0.2.pre（12/19） | なし |
| Dart SDK tags | 3.15.0-303.0.dev（12/27）など dev タグのみ | dev タグだけで対象外 |
| Firebase CLI | v16.0.1（12/17） | なし |
| VS Code | 1.151.1（12/19） | なし |
| Gemini CLI | stable v0.74.1（12/17）。それより新しいのは nightly / preview のみ | なし |
| actions/runner-images（Announcement） | 一番新しいのは #15566（12/21 Close）、#15557（12/18）、#15552（12/17） | 新しい告知なし |
| Google Workspace（Gemini agent） | 検索結果に 12/16 付けの Business プラン向け投稿（workspaceupdates）が出たが、本文は ENOTFOUND で取得できなかった | 12/25 以降の情報なし |

## 既出の更新（短く）

- **`/code-review` + `/loop`（TOP2）**: npm レジストリの dist-tags で `stable: 2.1.352` を確認した（latest は 2.1.358）。TOP2 のデモ版（2.1.352 固定）が npm の stable チャネルの版と一致しており、「なぜこの版か」を説明しやすくなる。stable タグがいつ 2.1.352 になったかは確認できていない。点は変わらない。根拠: https://registry.npmjs.org/@anthropic-ai/claude-code （dist-tags は取得できた。time 欄は先頭 10 万字に入っておらず未確認）
- **Gemini agent と minis（保留、一次情報待ち）**: 検索結果のタイトルとスニペットに「bringing gemini agent and new admin controls to Google Workspace Business plans」（workspaceupdates、2026/12）があった。スニペットの範囲では、新規 Business Starter / Standard / Plus 顧客には 12/11 から順次、既存顧客には 12/16 から管理者の opt-in で提供とある。ただし本文は ENOTFOUND で読めておらず、検索要約の情報にとどまる（12/22 の backlog メモと同じ扱い）。点は変わらない。
- その他の既出候補: 12/25 以降の一次情報の動きはない。

## 取得できなかった URL

- https://workspaceupdates.googleblog.com/2026/12/bringing-gemini-agent-and-new-admin-controls-to-Google-Workspace-Business-plans.html?hl=en → ENOTFOUND（セッションのネットワーク許可外。読むには許可が必要）
- https://support.google.com/a/table/7314896?hl=en → ENOTFOUND（同上）
- https://support.claude.com/en/articles/12138966-release-notes → 302 で https://claude.com/changelog へリダイレクト（リダイレクト先は取得済み）
- 一部だけ取得（先頭 10 万字）: https://registry.npmjs.org/@anthropic-ai/claude-code （time 欄は未読）、https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json （先頭の最新 5 件は取得済み）
- 前回まで ENOTFOUND が続いているので、今回は試していないホスト: blog.google、workspace.google.com、vercel.com、docs.cloud.google.com、github.blog、code.visualstudio.com、devblogs.microsoft.com、docs.github.com、dart.dev、firebase.google.com、nulab.com
