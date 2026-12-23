# trend-scout 調査メモ 2026-12-23（JST）

- 対象期間: 前回レポート（reports/2026-12-22.md、12/21〜12/22）の後、概ね 12/22〜12/23
- 結論: **目立った新ネタなし**。一次情報で新しく出たのは次のとおり。
  - Claude Code 2.1.355 / 2.1.356（どちらも 12/22、ノートは "Bug fixes and reliability improvements" の 1 行だけ）
  - GitHub MCP Server v2.4.2（12/22）
  - claude.com/changelog の「Projects can now message each other」（12/22、beta、Pro / Max / Ultra）
  - 前回の候補・見送りリストに入っていなかった 12/21 付けの告知: 「Claude Code の experimental advisor が 1 月に止まる」
- 新規候補は 0 件とした。勉強会の 15 分枠に足る新ネタはなかった。advisor の件は周知の候補として下に書く。

---

## 新規候補

なし（目立った新ネタなし）。

検討したが候補にしなかったもの:
- **Projects can now message each other**（12/22、beta）: 対象は Pro / Max / Ultra で、Team は記載なし。社内は Team プランなので使えないと読める（ページに Team 除外の明記はない）。Claude Code タグと docs へのリンクは付いているが、本文は「in the Claude apps」だけ。既出の保留「新しい Projects」（13）の Owner 確認事項に 1 行足す程度。
  - https://claude.com/changelog/projects-can-message-each-other
- **Structured outputs の変更 / thinking summary がストリームしなくなる（Opus 5.6 / Sonnet 5.6、12/21）**: API を直接使う人向け。社内で API の利用が確認できていない点は、Async tools を却下した理由と同じ。
  - https://claude.com/changelog/structured-outputs-v2
  - https://claude.com/changelog/thinking-summaries-no-longer-stream
- **Next.js v16.6.0-canary.31（12/22）**: canary（pre-release）。stable は v16.5.3（12/17）のままで変化なし。
- **TypeScript**: 7.1.2（12/17）のまま。新しいリリースなし。

## 周知の候補（勉強会ネタではない）

### Claude Code の advisor が 2027-01-05 UTC に止まる（12/21 告知、Deprecated）
- **内容（docs で確認）**:
  - Claude サブスクリプションと Anthropic Console のアカウントでは、2027-01-05 UTC に advisor が止まる。AWS Marketplace 課金の Enterprise は 1/20。
  - 止まった後も使い続けたい場合は、`CLAUDE_CODE_ENABLE_DEPRECATED_ADVISOR=1` を設定して再起動する。この変数は 2.1.353 以上が必要。
  - docs の推奨は「`/model` で強いモデル 1 つを選ぶ」。
  - 自分で止めるなら `/advisor off`。advisor ごと無効にするなら `CLAUDE_CODE_DISABLE_ADVISOR_TOOL=1`。
  - 再び有効にした場合の advisor の使用分は、プランの使用量上限に数えられる。
- **影響を受ける人**: `/advisor`・`advisorModel`・`--advisor` を設定している人だけ。設定していない人には影響しない（推測。docs の説明は「設定した人だけが使う機能」として読める）。
- **勉強会ネタにしない理由**: 機能が終わる話で、デモの見せ場がない。1 投稿で周知すれば足りる。
- **根拠**:
  - https://claude.com/changelog/claude-code-advisor-turns-off-by-default
  - https://code.claude.com/docs/en/advisor

---

## 既出候補の更新

- **Claude Code 2.1.355 / 2.1.356（12/22）**: GitHub Releases と docs changelog のどちらも、ノートは "Bug fixes and reliability improvements" の 1 行だけ。TOP2（`/code-review`、2.1.352 固定）、TOP3（許可確認）、次点（VS Code）、Remote Control、`/doctor prompt-audit` の候補に影響する記載はない。最新は 2.1.356。
  - https://github.com/anthropics/claude-code/releases
  - https://code.claude.com/docs/en/changelog
- **Flutter**: stable は 3.50.4（2026-12-21T22:22Z、Dart 3.14.4）のまま。beta も 3.52.0-0.2.pre（12/19）のまま。TOP1 に変化なし。
  - https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json
  - https://raw.githubusercontent.com/flutter/flutter/stable/CHANGELOG.md
- **GitHub MCP Server v2.4.2（12/22）**: 関係する保留は「Dependabot アラート棚卸し」（14）。
  - Dependabot / code scanning / secret scanning のアラート一覧ツールで、返すフィールドを選べるようになった（#4201）。棚卸しデモで出力を絞るのに使える可能性がある（推測）。`update_dependabot_alert` 自体の変更はない。
  - そのほか:
    - `get_file_blame` が Insiders mode なしで使えるようになった（#3914）
    - Copilot を issue に割り当てる前に承認が必要になった（#4163）
    - opt-in で使えるようになったもの: 引数と応答を記録しないツール呼び出しログ（#4153）、実験的な File Downloads Extension（#4186）、PR ファイルの raw patch（#4165）
  - フラグ名はリリースページに記載がなく、未確認。点は変わらない見込み（推測）。
  - https://github.com/github/github-mcp-server/releases/tag/v2.4.2
- **gh CLI**: v2.108.0（12/16）のまま。`gh event listen` は preview のまま。
  - https://github.com/cli/cli/releases
- **Backlog MCP Server**: v0.25.0（12/14）のまま。
  - https://github.com/nulab/backlog-mcp-server/releases
- **Firebase CLI**: v16.0.1（12/17）のまま。v16.0.1 の内容は、12/18 に記録した ADC の修正に加え、16.0.0 で消えた `crashlytics:connect` のプロンプトを一時的に戻したもの（今後の v16 で再び削除予定）。
  - https://github.com/firebase/firebase-tools/releases
- **Gemini agent と minis**: 一次情報は今回も取得できなかった（workspaceupdates.googleblog.com が ENOTFOUND）。点は変わらない。
- **新しい Projects（保留 13）**: 上記の「Projects can now message each other」は Pro / Max / Ultra 向け。Team が対象かは記載がなく不明。Owner への確認事項に「Team に来たか」を 1 行足す程度。

---

## 取得できなかった URL

- ENOTFOUND:
  - https://workspaceupdates.googleblog.com/ （許可リストへの追加が必要）
  - https://vercel.com/changelog （許可リストへの追加が必要）
  - https://docs.cloud.google.com/release-notes （許可リストへの追加が必要。Web 検索で見つかった最新の GCP リリースノートは 12/15 付けまでで、アプリ開発に関係するものはなかった）
- 取得できたが一部だけ:
  - https://code.claude.com/docs/en/changelog （先頭 100,000 文字。2.1.354〜2.1.356 の節は取得済み）
  - https://raw.githubusercontent.com/flutter/flutter/stable/CHANGELOG.md 、 https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json （先頭部分。最新の節は取得済み）
- 参考にならなかったもの: https://github.com/flutter/flutter/releases （2024 年の beta しか表示されない。releases_linux.json で代わりに確認した）
- 前回と同じく、devblogs.microsoft.com・github.blog・dart.dev・firebase.google.com は試していない
