# trend-scout 調査メモ 2026-12-01（JST）

- 対象期間: 前回レポート（2026-11-30 JST）以降〜2026-12-01
- 前提として読んだもの: CLAUDE.md / backlog.md / reports/2026-11-30.md / 前回の notes/trend-scout.md

## 結論: 新規候補 1 件 + 既出の更新（TOP1 に関係する更新あり）

- 新規候補は 1 件: **Claude の新しい Projects（Project coordinator、Team / Enterprise で beta、11/30）**
- 既出の更新で最も重要なもの: **Claude Code 2.1.333（11/30）で、ローカルの `/code-review` が REVIEW.md を読むようになった**（TOP1 に関係）。ただし公式 docs 2 ページは「REVIEW.md は読まない」のままで、changelog と食い違っている。
- managed `extraKnownMarketplaces` の自動更新は、2.1.333 でも入っていない（changelog に記載なし。docs も「その他のマーケットプレイスは既定 OFF」のまま）。
- Flutter / Dart / Web / GCP には、期間内に勉強会ネタになる一次情報の新リリースはなかった。

---

## 新規候補

### N1. Claude の新しい Projects: 1 つの会話から並列スレッドに仕事を配る（Team は 12/9 から既定 ON）

- **概要**
  - 11/30 に、Team / Enterprise プランで新しい Projects が beta になった。1 つの会話に作業をまとめて渡すと、Claude（Project coordinator）がタスクごとにスレッドを作り、並列で動かす。
  - スレッドは、既定では Claude Code の cloud session として動く。GitHub リポジトリ上で作業し、必要なら PR を出す。Overview 画面で「レビュー待ちの PR」「人の回答待ち」が一覧できる。
  - 既存の（classic）projects は自動では移行されず、そのまま残る。新しい版への切り替えはプロジェクトごとに任意で行う。
- **なぜ今話す価値があるか**: Team プランの全席が対象で、12/9 から既定で ON になる（Owner が「Keep disabled」を押さない限り）。社員が触り始める前に、使いどころと注意点を共有できる。
- **根拠 URL**
  - https://support.claude.com/en/articles/12138966-release-notes.md （2026-11-30 の項「Projects (beta) for Team and Enterprise plans」、取得できた）
  - https://support.claude.com/en/articles/18672918 （Owner 向けの有効化手順。ページ上は「Updated today」で日付の記載なし。12/1 と 12/9 の既定 ON の記述がある。取得できた）
  - https://code.claude.com/docs/en/claude-projects.md （利用者向けの docs。公開日の記載なし。取得できた）
- **確認できた事実**（上の一次情報から）
  - 有効化は Organization settings > Projects の「Project coordinator」。Team は Owner / Primary Owner だけが変更できる。
  - 前提: Organization settings > Capabilities の「Chat and Cowork unified」が ON で、Claude Code の cloud sessions も ON であること。ローカル PC でスレッドを動かすには Remote Control が必要（既定 OFF）。
  - コードを扱う場合は github.com 上のリポジトリに限られ、Claude GitHub App のインストールと push 権限が必要。
  - cloud スレッドが読むのは各リポジトリの `CLAUDE.md` だけで、`.mcp.json` や `.claude/settings.json`（hooks、permission rules、env）は読まない。
  - 「1 セッションより早く利用枠を消費する」と docs に明記されている。
  - Projects を OFF にすると、新しい版のプロジェクトは read-only になり、その scheduled tasks も止まる。
  - HIPAA / ZDR / CMEK / 一部の独自保持設定 / Bedrock などのサードパーティ経由の組織では使えない。
- **自己採点**: 新しさ 5 / 実務への効き 3 / 15 分で話せるか 3 / デモ映え 3 = **14**
  - 実務 3: 社内の Claude は Team プランなので全員が対象になり得る。ただし Owner の有効化、GitHub App のインストール、利用枠の消費という壁があり、すぐに全員が使えるわけではない。
  - 15 分 3: 前提の説明（Owner 設定、cloud session、GitHub App、classic との違い）が多い。classic との違いと「何をスレッドに任せるか」の 2 点に絞れば 4 になり得る。
  - デモ 3: 有効化済みなら、サンプルリポジトリに小さなタスクを 2〜3 個投げ、Overview で PR が並ぶところを見せられる。cloud スレッドの完了待ちが長いので、事前に走らせた結果を見せる形が現実的（推測）。有効化されていなければスクリーンショットだけになり、1〜2 点。
  - Owner が有効化し（または 12/9 の既定 ON を受け入れ）、リハーサルが通れば 16 相当（推測）。
- **懸念点**
  - 社内の Owner の判断次第で、使えるかどうかが決まる。12/9 より前に Owner が「Keep disabled」を選ぶ可能性もある。
  - 利用枠の消費が速い。デモや社内展開で枠を使い切るリスクがある。
  - `CLAUDE.md` 以外の repo 設定（hooks、permission rules）が cloud スレッドに効かない。TOP3「許可確認との付き合い方」と話がつながる一方で、誤解も招きやすい。同じ回にやるなら注意が要る。
  - Flutter のアプリをスレッドで扱うには、cloud environment に Flutter SDK を入れられるかの確認が必要（未確認）。デモは Flutter 以外のリポジトリにするのが無難。
  - 過去テーマ「Claude を使った Flutter モバイル開発の実践」とは、軸（並列タスク管理）が違うので重複しないと判断した。
  - 「Chat and Cowork unified」が Team では 12/1 から既定 ON になる、という記述は 18672918 の記事にしかなかった。リリースノート本体では確認できていない。

---

## 既出の更新

| 対象 | 確認結果（2026-12-01 時点） | 根拠 URL（取得できたか） |
|---|---|---|
| Claude Code changelog | **2.1.333（2026-11-30）が出た。** 関係する項目は下の表を参照 | https://code.claude.com/docs/en/changelog （取得できた。先頭 10 万字を確認） |
| managed `extraKnownMarketplaces` の自動更新 | **2.1.333 にも入っていない。** 2.1.333 のマーケットプレイス関連項目は、Windows での再試行と、同時ダウンロードの失敗の修正だけ。docs（plugins/loading.md「Which marketplaces and plugins auto-update」）の既定も「Anthropic 公式は ON、その他は OFF」のまま。2.1.331 の「on or after November 30, 2026 のリリースで既定化」は、まだ反映されていない。次のリリース（2.1.334 以降）で入る可能性がある（推測）。周知は引き続き急ぎ | https://code.claude.com/docs/en/changelog （取得できた）<br>https://code.claude.com/docs/en/plugins/loading.md （取得できた）<br>https://code.claude.com/docs/en/plugins/org.md （取得できた） |
| TOP1 `/code-review`（2.1.333） | **追加:「Added REVIEW.md support to `/code-review`: local reviews now follow the root REVIEW.md on your repository's default branch」**。ただし docs は 2 ページとも古い記述のまま。code-review-local.md には「It doesn't read `REVIEW.md`」、code-review-customize.md には「The `/code-review` command ... reads your `CLAUDE.md` files and not `REVIEW.md`」とある。**changelog と docs が食い違っている。** スライドで「REVIEW.md も効く」と言うなら、2.1.333 で実際に挙動を確かめてからにする。確認できるまでは、TOP1 のデモは CLAUDE.md だけで組むのが安全。読むのは「default branch のルートの REVIEW.md」で、作業ブランチの変更は効かないと読める（changelog の文言からの推測）。点数は据え置きでよい。リハーサルで確認できれば、「CLAUDE.md と REVIEW.md の使い分け」を 1 枚足せる | https://code.claude.com/docs/en/changelog （取得できた）<br>https://code.claude.com/docs/en/code-review-local.md （取得できた）<br>https://code.claude.com/docs/en/code-review-customize.md （取得できた） |
| TOP1 のデモ版の指定 | backlog の「デモは 2.1.332 推奨」は、REVIEW.md を使うなら 2.1.333 以上に変える必要がある。2.1.333 は 163 件のバグ修正を含む大きなリリースなので、デモの版を上げるならリハーサルし直す | 同上 |
| 2.1.333 の破壊的変更（周知候補） | 「Changed `--allowedTools` and `--tools` to stop the launch on some lists given as several values; put the list in one value, such as `--allowedTools "Read,Edit,Write"`」。CI や無人実行で複数の値に分けて渡している場合、**起動しなくなる可能性がある**。cloud scheduled task や CI のスクリプトを要確認（このリポジトリの無人実行も含む） | https://code.claude.com/docs/en/changelog （取得できた） |
| 2.1.333 のその他（参考） | workflow の 1 エージェントだけを止める機能、VS Code の `claudeCode.newLook`、`/plugin` の Built-in タブ、mod の OpenTelemetry 記録など。単独のネタにはならない。VS Code 拡張の候補（次点）には、`claudeCode.newLook` や held messages の Deny / Deliver ボタンを補足できる程度 | 同上 |
| Flutter stable / beta | **新しいタグなし。** stable 3.50.1（11/19）、beta 3.51.0-0.2.pre（11/18）のまま | https://github.com/flutter/flutter/tags （取得できた） |
| Dart SDK | dev タグ（3.15.0-185〜194.0.dev、11/26〜11/30）だけ。stable / beta はない | https://github.com/dart-lang/sdk/tags （取得できた） |
| gh CLI | **新しいリリースなし。** v2.106.0（11/25）が Latest のまま。`gh event` は preview のまま | https://github.com/cli/cli/releases （取得できた） |
| CocoaPods trunk read-only（12/2） | **新しい告知なし。** ブログリポジトリの最新コミットは 11/2 の「Update dates」（7185b3b）のまま。12/2 は明日。12/2 を過ぎたら、次回「SwiftPM 移行」に組み直すか却下するかを決める | https://github.com/CocoaPods/blog.cocoapods.org/commits/master （取得できた） |
| GitHub MCP Server | **新しいリリースなし。** v2.3.0（11/24）が Latest のまま | https://github.com/github/github-mcp-server/releases （取得できた） |
| GitHub Actions runner-images | 11/27 以降に新しい Announcement はない。#15373 は、VS 2026 ラベル（`windows-2025-vs2026` / `windows-11-vs2026-arm`）の非推奨化が **12/1（今日）開始**。削除日の記載なし。11/27 以降にメンテナのコメントはない。11/25 に「`windows-2025` の clang-cl が STL エラーで失敗する」というユーザー報告がある（メンテナ未対応）。前回の「記述が自己矛盾」の評価は変えない | https://github.com/actions/runner-images/issues （取得できた）<br>https://github.com/actions/runner-images/issues/15373 （取得できた） |
| claude-code-action | v1.0.291（11/30）が出たが、リリースノートは空（compare リンクだけ）。中身は未確認 | https://github.com/anthropics/claude-code-action/releases （取得できた） |
| Claude の Computer use（保留） | 11/30 のリリースノートは Projects の 1 件だけ。Computer use に変化はない。Owner に確認する事項へ「Projects（12/9 既定 ON）」と「Chat and Cowork unified（12/1 既定 ON と記事に記載）」を足すとよい | https://support.claude.com/en/articles/12138966-release-notes.md （取得できた） |
| Next.js（11/30 却下） | v16.5.0-rc.1（11/30）が出たが、まだ RC。却下理由は変わらない | https://github.com/vercel/next.js/releases （取得できた） |
| Vite / Firebase CLI / Gemini CLI（却下済み） | 新しいリリースなし。Vite v8.4.0、firebase-tools v15.37.0、Gemini CLI v0.71.1 のまま（nightly を除く） | https://github.com/vitejs/vite/releases / https://github.com/firebase/firebase-tools/releases / https://github.com/google-gemini/gemini-cli/releases （いずれも取得できた） |
| Anthropic news | 11/20 の IPO 関連以降、タイトルのある新しい記事はない。一覧には「Dec 1, 2026 / Announcements」の行があるが、タイトルとリンクが出ておらず中身は不明 | https://www.anthropic.com/news （取得できた）<br>https://www.anthropic.com/news/announcements （取得できた。12/1 の項目は出ていない） |

---

## 参考（候補にしないもの）

- **Gemini Code Assist**: 検索結果の要約では、最新のリリースノートは 10/8 で、10/9 以降は Standard / Enterprise の新規購入ができない（Antigravity を推奨）。対象期間外で、一次情報（docs.cloud.google.com）も取得できない環境なので候補にしない。根拠は検索結果だけ（ページ本体は未取得）。
- **Flutter / Dart の 12 月の発表**: 検索しても見つからなかった。3.50 / Dart 3.14（11/11）が最新。

---

## 取得できなかった URL

- https://github.blog/changelog/ （ENOTFOUND。ネットワークの許可リストに入っていないためと推測。GitHub 本体の変更は確認できていない）
- https://cloud.google.com/release-notes （301 で https://docs.cloud.google.com/release-notes に転送される。転送先は前回 ENOTFOUND で、今回は「ENOTFOUND が出たら他のサイトを試さない」という指示に従い再取得していない。GCP の 11/30〜12/1 の変更は未確認）

前回までに ENOTFOUND で、今回は試していないもの: blog.cocoapods.org（GitHub のブログリポジトリで代替した）/ docs.cloud.google.com / nulab.com / modelcontextprotocol.io / workspaceupdates.googleblog.com / workspace.google.com / support.google.com / docs.github.com

## 調査上の注意

- changelog（約 148 万字）は先頭 10 万字だけを確認した。2.1.333 の項目は、キーワードに一致したものを取得ツールに逐語で抜き出させた。全文を目で見たわけではない。
- 検索結果に出た 2 次情報（verygood.ventures、LinkedIn、lilachbullock.com など）は根拠にしていない。
- PostToolUse フックのエラー（`/root/.claude/hooks/wf-collector.py` が見つからない、`base64: invalid input`）が毎回出たが、調査には影響していない。
