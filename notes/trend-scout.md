# trend-scout 調査メモ 2026-12-02（JST）

- 対象期間: 前回レポート（reports/2026-12-01.md、12/1 朝 JST）以降〜2026-12-02
- 前提として読んだもの: CLAUDE.md / backlog.md / reports/2026-12-01.md
- 結論: **新規候補は 1 件だけ**（Claude Code 2.1.334 の cloud scheduled task 改善）。残りは既出候補の更新。無理に 5 件は埋めていない。

---

## 新規候補

### N1. Claude Code の cloud scheduled task で「一度だけ」「cron」「PR / Issue 起点」の無人ジョブを作る

- **概要**: Claude Code 2.1.334（12/1）で、web の「New scheduled task」ダイアログの頻度メニューに One-time と Custom（cron）が入った。これまで Custom は「作成後の編集ダイアログ」からしか選べなかった（docs の記述。docs はまだ更新されていない）。同じ版で次の改善も入っている。
  - GitHub イベントを trigger に追加するときの失敗が減った
  - 一覧で「最後の実行が失敗した / 実行されなかった / 入力待ち」が見えるようになった。History で失敗の理由が見える
  - API トークンを作り直す・削除する前に確認が出る
  - 構成案: (1) `/loop`・Desktop・cloud の使い分け（docs の比較表がそのまま使える）(2) デモ: `/schedule tomorrow at 9am, ...` で一度だけ動くジョブを作り、web で cron（UTC で書く、1 時間未満の間隔は拒否）に変える (3) GitHub trigger（`pull_request.opened` + 「Is draft = false」フィルタ）と注意点
- **なぜ今話す価値があるか**: 作成時から cron と一度だけの実行を選べるようになり、デモが 1 画面で完結する。このリポジトリ自体も cloud scheduled task で無人実行しているので、実例として見せられる。
- **注意点・前提**
  - research preview。Team では Owner が **Organization settings > Capabilities > Remote sessions** の「Scheduled tasks (Was Routines)」を ON にしている必要がある。Cloud sessions も要る。
  - タスクは個人アカウントに属し、チームでは共有されない。PR やコミットは本人の GitHub ユーザーで作られる。
  - run は既定で auto mode で始まる。Team で auto mode が OFF なら、起動時の permission mode のまま動く。
  - cron 式は 5 フィールドだけで書くと **UTC**（`CRON_TZ=` を付ければそのタイムゾーン）。プリセットはローカル時刻。ここは混同しやすい。
  - TOP1（`/code-review` + `/loop`）のおまけの `/loop` とは別物（セッションの中で動くか、クラウドで動くか）。同じ回に出すなら比較表 1 枚にまとめる。
  - 新 Projects（保留中）のスレッドから作った scheduled task は挙動が違う（`.mcp.json` を読まない、スレッドの permission mode を引き継ぐ）。Projects とは束ねない。
  - 機能自体は以前から routines としてあった。新しいのは UI の改善。「新機能」とは言わない。
- **自己採点（推測）**: 新しさ 4（機能は既存、12/1 の改善）/ 実務への効き 3（Owner の設定と Cloud sessions が前提）/ 15 分 4 / デモ映え 4 = **15**。社内 Team 組織で scheduled tasks が ON だと確認できれば、実務への効き 4 で 16。
- **根拠 URL**
  - https://code.claude.com/docs/en/changelog （2.1.334。"[Claude Code on the web] Added One-time and Custom to the frequency menu in the New scheduled task dialog, so a cloud Claude Code task can run once or on a cron schedule" ほか）
  - https://code.claude.com/docs/en/routines.md （Custom は作成後の編集ダイアログから選ぶ、という旧記述のまま。cron は UTC、1 時間未満は拒否、hourly limit の表）
  - https://code.claude.com/docs/en/scheduled-tasks.md （`/loop`・Desktop・cloud の比較表）

---

## 既出の更新

### Claude Code 2.1.334（2026-12-01）: 2.1.333 より新しい版あり

changelog の先頭は 2.1.334（12/1）→ 2.1.333（11/30）→ 2.1.332（11/25）。2.1.334 の中で、既出候補に関係するものは次のとおり。

1. **TOP1 `/code-review`**: "Added folder-level REVIEW.md support to `/code-review`: local reviews also follow REVIEW.md files in folders above a committed change"。
   - 2.1.333 の「default branch ルートの REVIEW.md」に続いて、**フォルダごとの REVIEW.md** にも従うようになった。
   - 一方、code-review-local.md は今日（12/2）取得した時点でも "It doesn't read `REVIEW.md`" のまま。changelog と docs の食い違いが広がっている。
   - デモの版の固定（2.1.332 固定か、2.1.334 以上で再リハーサル）はいっそう重要になった。2.1.334 以上で行うなら、デモ用リポジトリのサブフォルダにも REVIEW.md がないかを確かめる。
   - あわせて VS Code の new look で、`/code-review` の指摘が 1 件 1 行・ファイルリンク付きで表示されるようになった（VS Code でデモするなら見せ場になる）。
2. **VS Code 拡張（次点）**: new look に機能がまとめて入った。
   - Mermaid 図の表示
   - 「Review Session Changes」（セッションで Claude が編集したファイルを 1 つの diff タブで開く）
   - キュー中のメッセージの編集・削除・Send now
   - エラー後の Try again、Quote / Side question
   - 1 枚スライドに追記できる程度。new look が既定かどうかは changelog からはわからない（"Turn off new look…" が追加されたので、既定 ON の環境がある、と推測）。
3. **許可確認（TOP3）**: 直接の変更なし。関連するのは次の 2 つ。
   - managed `PostToolUse` hooks で書き換えが使えないとき、Claude にエラーが返るようになった
   - `Cd(...)` の deny ルールに出ていた誤警告が直った
   - managed `extraKnownMarketplaces` の自動更新は、2.1.334 にも見当たらない（先頭 10 万字の範囲で確認）。
4. **周知向け（勉強会ネタではない）**
   - **auto-compact の自動設定が、1M モデルの多くで約 400K に変わる**（"rolling out"、`-p` と SDK も対象）。`/config` に Auto-compact window の行が入った。長いセッションの compact のタイミングが早まる可能性がある（推測）。却下済みの「`/usage` 改善と idle compaction」に近いので、候補にはしない。
   - **Claude Code on the web の Git providers 設定**（既定 OFF）。Team / Enterprise の Owner が、組織に紐付けられる GitHub org・個人アカウントを制限できる。Owner 確認事項に足せる。
   - 2.1.333 で再発した Code Mode のサブエージェントの "Agent stalled" が修正された。

### Flutter / Dart

- Flutter: stable は 3.50.1（11/19）、beta は 3.51.0-0.2.pre（11/18）のまま。新しいタグはない。
- Dart: **3.14.2（2026-12-01）**。パッチ 1 件だけ。macOS 26 より前の macOS で、相対パス（`/` を含み、`workingDirectory` 基準で解決されるもの）を `Process.start` / `Process.run` に渡すと `ENOENT` で失敗する問題の修正（issue #64956）。Flutter 3.50 候補には影響しない。Flutter 3.50.2 が出て、これを同梱したら 1 行触れる程度。単独の枠にはしない。
- dev は 3.15.0-201.0.dev（12/2）まで進んでいる。

### CocoaPods trunk read-only（12/2）

- **予定日は変わっていない**。ブログリポジトリの最新コミットは今も 7185b3b（11/2 "Update dates"）。投稿本文は "December 2nd 2026: I will switch trunk to not accept new Podspecs permanently."（米国の Thanksgiving 明けの水曜日）。
- **実際に read-only になったかは、一次情報では確認できていない。**
  - CocoaPods/Specs の master には、12/1 付けで CocoaPodsBot の `[Add]` コミットが続いている（AEPBrandConcierge 5.11.0、DittoFlutter 4.14.8-rc.1 など）。GitHub の表示に時刻がないので、最後の追加がいつかは特定できない。
  - 今は 12/2 JST。米国時間ではまだ 12/1〜12/2 の早朝なので、切り替えはこれからの可能性が高い（推測）。
  - 切り替え後の告知記事やコミットは、ブログリポジトリにまだない。
- 既存の Pod と CDN は動き続ける、ビルドは壊れない、と投稿にある（"Making the switch will not break builds"）。trunk 経由の依存は更新されなくなる。
- backlog の決定事項「12/2 以降は『SwiftPM 移行』へ組み直すか却下」は、**次回（12/3）に Specs への `[Add]` コミットが止まったかを確かめてから**決めるのが安全（提案）。

### GitHub MCP Server / gh CLI / Backlog MCP Server / claude-code-action

| 対象 | 最新 | 前回からの変化 |
|---|---|---|
| GitHub MCP Server | v2.3.0（11/24） | なし |
| gh CLI | v2.106.0（11/25） | なし（`gh event` は preview のまま） |
| Backlog MCP Server | v0.24.0（11/30） | なし |
| claude-code-action | **v1.0.292（12/1）** | リリースノートが空（compare リンクのみ）。v1.0.291 と同じ扱いで候補にしない |

### support.claude.com リリースノート（12/1 以降）

- **12/1 "Time spent in your monthly recap"**: Settings の Reflect ページの月次まとめに、Claude と過ごした時間の推定が入った（11/22 以降の日が対象）。Monthly recap は以前の確認で Team 対象外とされている。今回の記事に Team 対象の記述はない。候補にしない。
- **12/1 "Claude for Apple Watch"**: Apple Watch から音声で会話できる。全プランで使えるが、Enterprise は既定 OFF。開発の勉強会ネタではないので候補にしない。
- 11/30 の Projects（beta）の項目は前回のとおり（12/9 から既定 ON。Owner が無効化を選ばない限り）。

### Web フロントエンド・その他（候補なし）

- Vite: v8.4.0（11/26）が最新。却下済み。
- Next.js: v16.5.0-rc.4（12/1）まで進んだが、まだ RC。却下理由は変わらない。
- TypeScript: 新しいリリースはない（最新の pre-release は 7.1 Beta、10/20）。
- Node.js: v26.14.0 / v24.23.0 LTS（11/30）。定例のマイナーリリースで、中身は未確認。候補にしない。
- Firebase AI Logic で「12/1 から Gemini のモデルが変わる」という話が、検索結果（ページ監視サービスの要約）にだけあった。一次情報の firebase.google.com が ENOTFOUND で確認できないので、候補にしない（SNS・まとめのみが根拠、の扱い）。

---

## 取得できなかった URL

- https://firebase.google.com/support/release-notes/js （ENOTFOUND。ネットワークの許可リストにないためと推測）
- 以下は、前回までに ENOTFOUND だったので今回は試していない: github.blog / docs.github.com / docs.cloud.google.com（GCP リリースノート）/ blog.cocoapods.org / nulab.com / developer.nulab.com / modelcontextprotocol.io / Google Workspace 系

## 一部だけ確認したもの

- https://code.claude.com/docs/en/changelog （先頭 10 万字。2.1.334 の項目は全部この範囲に入っていた）
- https://raw.githubusercontent.com/dart-lang/sdk/stable/CHANGELOG.md （先頭 10 万字。3.14.2 / 3.14.1 の項目を確認）
- https://github.com/nodejs/node/releases （先頭 10 万字。版名と日付だけ）

## 参照した一次情報 URL

- https://code.claude.com/docs/en/changelog
- https://code.claude.com/docs/en/routines.md
- https://code.claude.com/docs/en/scheduled-tasks.md
- https://code.claude.com/docs/en/code-review-local.md
- https://support.claude.com/en/articles/12138966-release-notes.md
- https://github.com/flutter/flutter/tags
- https://github.com/dart-lang/sdk/tags
- https://raw.githubusercontent.com/dart-lang/sdk/stable/CHANGELOG.md
- https://github.com/CocoaPods/blog.cocoapods.org/commits/master
- https://github.com/CocoaPods/blog.cocoapods.org/commit/7185b3b
- https://raw.githubusercontent.com/CocoaPods/blog.cocoapods.org/master/_posts/2024-11-30-CocoaPods-Specs-Repo.markdown
- https://github.com/CocoaPods/Specs/commits/master
- https://github.com/github/github-mcp-server/releases
- https://github.com/cli/cli/releases
- https://github.com/nulab/backlog-mcp-server/releases
- https://github.com/anthropics/claude-code-action/releases
- https://github.com/vitejs/vite/releases
- https://github.com/vercel/next.js/releases
- https://github.com/microsoft/TypeScript/releases
- https://github.com/nodejs/node/releases

## 運用メモ

- 今回も、ツール実行のたびに PostToolUse フックのエラーが出た（`/root/.claude/hooks/wf-collector.py` が見つからない、`base64: invalid input`）。調査には影響していない。
