# trend-scout 調査メモ 2026-12-07（JST）

- 対象期間: 前回レポート（reports/2026-12-04.md、12/4 朝 JST）以降〜2026-12-07（週末を含む 3 日分）
- 前提として読んだもの: CLAUDE.md / backlog.md / reports/2026-12-04.md / 前回の notes/trend-scout.md
- 結論: **新規候補は 1 件（12 点）で弱い。実質的には「新規 0 件に近い」。** 今回の主な動きは既出候補の更新。
  - **Flutter 3.50.2 が 12/4 に出た**（タグ 3.50.2・stable の CHANGELOG・commit 7ba05dd で確認）。gen-l10n の修正（#191072）と #197400 が入っている → **TOP2 は構成を決め直す必要がある**（U1）
  - **CocoaPods/Specs に 12/4 付けの `[Add]` がある** → 12/4 時点では trunk はまだ read-only になっていない（U6）
  - Claude Code 2.1.337（12/4）: `/code-review` の REVIEW.md 修正、`/loop` が 2 回実行される不具合の修正、`--allowedTools` の不具合（2.1.333 で発生）の修正など（U2〜U4）
  - gh v2.106.1（12/4）は小さな修正のみ。GitHub MCP Server・Backlog MCP Server に新しいリリースはない
  - Gemini / Google Workspace は今回も確認できていない（ENOTFOUND）

---

## 新規候補

### N1. Claude Platform を Terraform で管理する（Anthropic Terraform provider、beta）

- **概要**: 2026-12-03 に Anthropic の Terraform provider が beta で公開された（Registry の source は `anthropics/anthropic`）。workspace・service account・Workload Identity Federation の issuer と rule といった組織リソースと、Claude Managed Agents のリソース（agents・environments・vaults・skills）をコードで管理できる。Claude Models on Google Cloud（Anthropic managed）でも「多くのリソース」を管理できる。
- **一次情報 URL**:
  - https://platform.claude.com/docs/en/release-notes/overview （December 3, 2026 の項）
  - https://claude.com/changelog/manage-claude-platform-with-terraform
  - https://github.com/anthropics/terraform-provider-anthropic （README）
  - 参考（今回は開いていない。リリースノートと README のリンク先）: https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform / https://registry.terraform.io/providers/anthropics/anthropic/latest
- **リリース日**: 2026-12-03
- **参考スコア**: 新しさ 5 / 実務への効き 1 / 15 分で話せるか 3 / デモ映え 3 = **12**
  - 実務への効きを 1 にした理由: 社内の Claude は Team プラン（claude.ai）。このプロバイダーは Claude Console の組織 ID と **Admin API key** が必要（README）。社内で API（Console）の組織を持ち、Terraform を使っているインフラ担当がいなければ、触る人がほぼいない（推測）。
- **デモ案**: Admin API key を使い、`anthropic_workspace` を 1 つ `terraform plan` → `apply` → `destroy`（README の例そのまま）。準備は 30 分以内（Console の組織と Admin 権限があることが前提）。
- **懸念点**:
  - beta で、README には "breaking changes" が起こり得るとある（changelog にも "Resource types and arguments can change during the beta."）。
  - GitHub の Releases 欄は空。バージョンは README の例にある `~> 0.1.0` しか確認できていない。Registry は開いていない。
  - 社内で API や Managed Agents を使っているかがわからない。Team プランの管理（メンバーやコネクタ）は対象外とみられる（推測。リリースノートのリソース一覧に入っていない）。
  - 社内 GCP で Vertex 経由の Claude を使っていれば、話の軸は変わる。ただし、それは「Claude Models on Google Cloud（Anthropic managed）」と書かれている環境の話で、Vertex AI と同じものかは未確認。
  - 提案: Admin API key を持つ人が社内にいるかを人間に確認するまで、保留か却下でよい。

### 検討して新規にしなかったもの

| 対象 | 理由 |
|---|---|
| Inference hooks の File checks（beta、12/4） | platform.claude.com のリリースノートでは "beta for Claude Enterprise organizations"。社内は Team なので対象外 |
| Claude Code 2.1.337 `/plugin install <git address>` | changelog に 1 行（"type or paste a `git@`, `https://` or `owner/repo` address to install a plugin and use it right away"）。discover-plugins.md には、まだ `--marketplace` を使う方法（2.1.275 以上）しか書かれていない。docs に載っていないうえ、単独では 15 分にならない。社内でプラグインを配布する話が出たら補足 1 行に使える |
| Claude Code 2.1.337「Run in background」（skill） | Desktop / cloud / Remote Control セッションだけが対象で、ターミナルは対象外。中身も薄い |
| Claude Code 2.1.337 のその他（∷ マーク、ダイアログの簡素化、メモリ使用量の改善など） | 寄せ集めで軸がない |
| Dart 3.14.2（2026-12-01） | 修正は 1 件（macOS 26 より前で、相対パスの `Process.start` / `Process.run` が ENOENT になる、#64956）。Flutter 3.50.2 に入っている。stable の CHANGELOG の先頭には日付のない 3.14.3 の節（`dart migrate` が pub workspace のルートを拒否する、#65165）もあるが、タグは未確認 |
| gh v2.106.1（12/4） | `gh skill` の WordPress Studio 対応（#15175）、`gh event listen` のヒント表示の変更（#15223）、トークン更新の失敗を報告する修正など。小さく、ネタにならない（U5） |
| firebase-tools v15.38.0 / v15.38.1（12/3） | 前回すでに確認済みで対象期間外。Firebase CLI は 11/25 に却下済み |
| claude-code-action v1.0.295（12/4）/ v1.0.296（12/5） | v1.0.296 は依存の更新（#2131）、`.gitattributes` の扱い（#2132）、Mix のホームディレクトリの扱い（#2135）のみ。v1.0.295 はリリースノートなし |
| Gemini CLI | stable は v0.72.0（12/2）のまま。12/3 以降は nightly だけ。11/24 に却下済み |
| Vite | v8.4.1（12/2）のまま |

---

## 既出の更新

### U1. 【TOP2 Flutter 3.50 移行】**Flutter 3.50.2 が 12/4 にリリースされた。gen-l10n の修正入り → 構成を決め直す**

- **事実（一次情報）**
  - タグ `3.50.2` は 2026-12-04。stable の最新コミットは 7ba05dd「Update CHANGELOG for 3.50.2 (#197966)」（12/4）。
  - stable の CHANGELOG の 3.50.2 節には 8 項目ある（Issue 番号は CHANGELOG の表記どおり）:
    - flutter/191072: standalone の `material_ui` / `cupertino_ui` を使うアプリで、gen-l10n が誤った delegate を import する件
    - flutter/197400: flutter_tools がリポジトリ URL（http / https / ssh）に埋め込まれた認証情報を保持する件（**前回の周知事項が解消**）
    - flutter/195906: macOS の iOS ビルドで、Xcode の一時ビルドディレクトリが先に消えると flutter_tools がクラッシュする件
    - flutter/195495: エンジン終了後にプラグインがメッセージを送るかチャネルを登録すると、iOS でクラッシュする件
    - flutter/196618: Windows で、IO スレッドと raster スレッドが同時に GPU 処理をするとクラッシュする件
    - flutter/195700: `flutter test --platform=chrome` がスイートごとにテスト用アセットを再ダウンロードして遅い件
    - flutter/101591, flutter/196529: 新しい Linux 描画の性能低下とロックアップ
    - flutter/197799: Dart 3.14.2 へ更新
  - 修正の中身（PR #197319、#194500 の stable への cherry-pick、11/24 マージ）: gen-l10n がアプリの `pubspec.yaml` を読み、`material_ui` / `cupertino_ui` に依存していれば、それに合わせた import（`show GlobalMaterialLocalizations` など）を出力する。`pubspec.yaml` がビルド入力として追跡されるようになったので、依存を変えると生成物が作り直される。
  - **公式の breaking-changes ページ（material-ui-and-cupertino-ui.md）は 12/7 時点でまだ更新されていない。** 今も "Until [Issue 191072] ([PR 194500]) lands in a stable release, you can work around both issues" のままで、3.50.2 には触れていない。
  - #191072 は 11/23 に close 済み。close 後に「3.50.2 でも直らない」という報告はない。ただし、非英語ロケールの実行時失敗（11/14 の報告）がこの修正で直ると明言したコメントもない。
  - 下流プロジェクト（dart-pdf）のコミットメッセージに「3.50.2 では生成される delegate リストに `material_ui` の `GlobalMaterialLocalizations.delegates` が入る」とある、と取得ツールは要約した。**一次情報ではないので、根拠には使わない。リハーサルで生成ファイルを見て確かめる。**
- **影響（提案）**:
  - デモの筋書きを「3.50.1 で ja が失敗する → **3.50.2 に上げて `flutter gen-l10n`（または通常のビルド）で再生成すると直る**」に変えられる（ja が直るかはリハーサルで要確認）。手で delegate を組む回避策 (1) は、「3.50.1 に留まる場合」の 1 枚に格下げする案。
  - 落とし穴 3 つ目（gen-l10n）は「3.50.2 で修正済み。回避策を入れていた人は外すかどうかを判断する」に変える。公式 docs は回避策を外すタイミングを "Remove this header once you upgrade to a Flutter release that includes the `gen-l10n` fix." と書いているだけ。回避策を残したまま 3.50.2 に上げたときの挙動は未確認。
  - 「3.50.0 は使わない」の 1 行は「**3.50.2 を使う**」に変えてよい（Android ビルド修正の 3.50.1 に加えて、iOS / Windows のクラッシュ修正も入ったため）。
  - 点は据え置きの 17 を提案。新しさは維持で、デモは「上げれば直る」になって準備が楽になる。一方で「踏むもの」の 1 つが消えるので、話の山は弱くなる。
- **根拠 URL**:
  - https://github.com/flutter/flutter/tags
  - https://github.com/flutter/flutter/commits/stable
  - https://raw.githubusercontent.com/flutter/flutter/stable/CHANGELOG.md
  - https://github.com/flutter/flutter/pull/197319
  - https://github.com/flutter/flutter/issues/191072
  - https://raw.githubusercontent.com/flutter/website/main/sites/docs/src/content/release/breaking-changes/material-ui-and-cupertino-ui.md

### U2. 【TOP1 `/code-review` + `/loop`】2.1.337 で REVIEW.md の読み飛ばしと `/loop` の二重実行を修正。docs は今も「REVIEW.md を読まない」

- **事実（changelog 2.1.337、2026-12-04）**
  - "Fixed `/code-review` skipping some REVIEW.md rules: past 150,000 bytes, in folders with brackets or parentheses in their name, and sometimes in every folder of a large repository"
  - "Fixed `/loop` and other session-only scheduled tasks running twice after forking a session that is still open"
  - code-review-local.md は 12/7 時点でも "It doesn't read `REVIEW.md`." のまま。`--fix` と `/rewind` の記述（バックグラウンドのレビューの編集は checkpoint の外で行われ、git で戻す）も前回と同じ。
- **影響（提案）**: 「デモは 2.1.332 固定・REVIEW.md は使わない」の方針は変えない。2.1.333〜2.1.337 の 5 版続けて REVIEW.md まわりに手が入っており、固定は妥当。`/loop` の注意に「開いているセッションを fork すると 2 回動くことがあった（2.1.337 で修正）。デモでは fork しない」を 1 行足せる。点は 18 のまま。
- **根拠 URL**: https://code.claude.com/docs/en/changelog / https://code.claude.com/docs/en/code-review-local.md

### U3. 【TOP3 許可確認との付き合い方】`--allowedTools` の不具合修正、`claude -p` と auto mode の終了コード、hook に `built_in`

- **事実（changelog 2.1.337）**
  - "Fixed launches stopping when `--allowedTools` or `--tools` held an old tool name or a bare `*`, and the resume command printed at exit being refused for some lists (regression in 2.1.333)" → **12/1 に backlog へ書いた「どの書き方で止まるかは断定しない」の答えが出た**（古いツール名、または `*` 単体）。
  - "Changed `claude -p` and SDK runs to end with `is_error: true` and exit 1 when auto mode could not check an action; set `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1` to opt out"（無人実行で auto mode を使っている場合だけ関係する）
  - "Added `built_in` to the MCP server details that hooks receive: Claude Desktop sets it on its own servers, some of which run commands or control the computer"（docs への反映は未確認）
  - "Changed `allowedMcpServers` to no longer block Claude Code's own Artifacts server; `deniedMcpServers` and your organization's Artifacts setting still do"
  - "Fixed worktree sessions and subagents refusing commands that name a path or branch such as `tests/eval` or `x/source`"
- **影響（提案）**: 構成は変えない。`--allowedTools` の 1 行は前回スライドから外したので影響はない。auto mode を社内で使っているなら、cloud scheduled task や CI で `claude -p` の終了コードが変わる点を周知する（ただし cloud scheduled task が `claude -p` 相当で動くかは未確認）。`built_in` は docs で確認できていないので紹介しない。点は 16 のまま。
- **根拠 URL**: https://code.claude.com/docs/en/changelog

### U4. 【次点 VS Code 拡張】2.1.337 で許可リクエストの「最大 20 秒待ち」がなくなった

- **事実（changelog 2.1.337）**
  - "[VSCode] Changed permission requests to show soon after you stop using an open menu, not up to 20 seconds later, unless a screen reader is in use" → 前回の周知（日本語 IME で、最大 20 秒待てば受け付ける）は **2.1.337 以上で待ち時間がほぼなくなる**（スクリーンリーダー使用時は除く）。IME 入力中の挙動と同じ話かは、changelog の文言だけでは断定できない（"after you stop using an open menu" と書かれている）。
  - "[VSCode] Changed proposed diffs: saving one accepts the edit with no click in it first, and its Accept and Reject icons show at once beside a Claude tab"
  - "[VSCode] Fixed the cursor jumping to the start of an unsent message after replying to a permission prompt ..." など、VS Code の修正が 20 件以上。
  - 「Fix with Claude Code」「Resolve Merge Conflicts」自体への変更は見当たらない。
- **影響（提案）**: 点は 16 のまま。IME の周知は「2.1.337 以上に上げる」に書き換える案（IME の件が本当に解消したかは日本語環境で確認）。
- **根拠 URL**: https://code.claude.com/docs/en/changelog

### U5. 【保留 `gh event listen`】gh v2.106.1（12/4）でも preview のまま

- **事実**: v2.106.1 で "`gh event listen` shows hints only when Event Subscriptions are enabled"（#15223）と、"Event Streams preview documentation is linked when access is denied"（#15206）。preview でウェイトリスト制という前提は変わらない。
- **影響**: 点は 14 のまま。ウェイトリストを通っていない人がアクセス拒否されたとき、docs へのリンクが出るようになった程度。
- **根拠 URL**: https://github.com/cli/cli/releases/tag/v2.106.1

### U6. 【保留 SwiftPM 移行】**CocoaPods/Specs に 12/4 付けの `[Add]` がある → read-only にはなっていない**

- **事実**: CocoaPods/Specs master の最新コミットは「[Add] BonreeSDK 8.35.2」（2026-12-04）。12/3 は `[Delete]` 1 件だけだった。
- **影響（提案）**: 前回の「read-only になった可能性が高い（推測）」は**外れ**。12/4 時点では trunk への新規 push が通っている。「CocoaPods read-only 確定」は**確定していない**。冒頭の 1 枚は「12/2 予定だったが、12/4 時点ではまだ受け付けている」に直す。点は 13 のまま。ブログの告知は今回確認していない（blog.cocoapods.org は ENOTFOUND の実績あり。GitHub のブログリポジトリも今回は開いていない）。
- **根拠 URL**: https://github.com/CocoaPods/Specs/commits/master

### U7. 【保留 Skills over MCP】2.1.337 で起動時の rate limit 修正

- 2.1.337: "Fixed skills from MCP servers (beta) disappearing when the server rate-limited a second request for them at startup"。GitHub MCP Server は v2.3.0（11/24）のままで、新しいリリースはない。点は 14 のまま。
- **根拠 URL**: https://code.claude.com/docs/en/changelog / https://github.com/github/github-mcp-server/releases

### U8. 【保留 Projects / cloud scheduled task】12/9 の既定 ON に関する新しい告知なし

- claude.com/changelog の 12/3 以降の項目は 2 件だけ（12/3 Terraform、12/4 Inference hooks の file checks）。12/5〜12/7 の項目はない。Projects の新しい告知もない。
- Claude Code 2.1.337 の cloud 関連の修正: 再起動後に workflow が失われたと誤って伝える件、名前に日本語などを含む添付ファイル（例: 報告.txt）を cloud セッションで認識しない件、ほか。
- 点はどちらも 13 のまま。**12/9 は前回レポートどおり Owner 判断の期限**。
- **根拠 URL**: https://claude.com/changelog / https://code.claude.com/docs/en/changelog

### 変化なし（確認済み）

| 対象 | 最新 | 前回からの変化 |
|---|---|---|
| Claude Code | **2.1.337（12/4）** | U2〜U4、U7。2.1.338 以降はない（changelog の先頭 10 万字で確認） |
| Flutter stable | **3.50.2（12/4）** | U1 |
| Flutter beta | 3.51.0-0.3.pre（12/2） | なし |
| Dart | stable 3.14.2（12/1）、dev 3.15.0-222.0.dev（12/7） | 3.14.2 は Flutter 3.50.2 に入っている |
| gh CLI | v2.106.1（12/4） | U5 |
| GitHub MCP Server | v2.3.0（11/24） | なし |
| Backlog MCP Server | v0.24.2（12/3） | なし（main にも 12/3 より後のコミットはない） |
| runner-images Announcement | #15456（12/3）が最新 | なし（12/4 以降の新しい Announcement はない） |
| claude-code-action | v1.0.296（12/5） | 保守のみ |
| Gemini CLI | stable v0.72.0（12/2） | nightly のみ |
| Vite | v8.4.1（12/2） | なし |
| firebase-tools | v15.38.1（12/3） | なし |

---

## 周知向け（勉強会ネタではない）

- **Flutter 3.50.2（12/4）**: 3.50 系を使っているなら 3.50.2 に上げるのを推奨。gen-l10n の修正、#197400（リポジトリ URL の認証情報を保持する件）の修正、iOS ビルドのクラッシュ修正が入っている。前回まで「3.50.2 待ち」だった周知事項 2 件（gen-l10n と #197400）は、これで解消する。
- **CocoaPods trunk はまだ read-only になっていない**（12/4 に `[Add]` あり）。
- Claude Code: 2.1.333 で入った `--allowedTools` / `--tools` で起動が止まる不具合は 2.1.337 で修正済み（古いツール名、または `*` 単体を指定した場合）。auto mode を `claude -p` で使っていると、チェックできなかった操作があるときに exit 1 になるようになった（2.1.337）。
- 前回からの継続: claude.ai/design は 12/14 に閉鎖、Projects は 12/9 から既定 ON（Owner 判断）。

---

## 取得できなかった URL

DNS 解決エラー（ENOTFOUND）。ネットワークの許可リストに入っていないためと推測。
- https://workspaceupdates.googleblog.com/ （**Gemini / Google Workspace の 12 月の更新は今回も確認できていない。** このドメインを session の network settings で許可してもらう必要がある）

前回までに ENOTFOUND だったので、今回は試していない: github.blog / nextjs.org / docs.github.com / docs.cloud.google.com / blog.cocoapods.org / nulab.com / developer.nulab.com / modelcontextprotocol.io / firebase.google.com / flutter.dev / support.google.com

## 一部だけ確認したもの

- https://code.claude.com/docs/en/changelog （全 158 万字のうち先頭 10 万字。2.1.337 の全文は範囲内）
- https://raw.githubusercontent.com/flutter/flutter/stable/CHANGELOG.md （先頭 10 万字。3.50.2 節は範囲内。取得ツールの引用制限のため、原文ではなく要約で受け取った）
- https://raw.githubusercontent.com/dart-lang/sdk/stable/CHANGELOG.md （先頭 10 万字。3.14.3 の節に日付がない）
- https://github.com/anthropics/terraform-provider-anthropic （README のみ。Releases 欄は空）
- Terraform provider の docs と Registry（https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform / https://registry.terraform.io/providers/anthropics/anthropic/latest）は**開いていない**。リリースノートと README のリンク先として記載しているだけ

## 参照した一次情報 URL

- https://code.claude.com/docs/en/changelog
- https://code.claude.com/docs/en/code-review-local.md
- https://code.claude.com/docs/en/discover-plugins.md
- https://claude.com/changelog
- https://claude.com/changelog/manage-claude-platform-with-terraform
- https://platform.claude.com/docs/en/release-notes/overview
- https://github.com/anthropics/terraform-provider-anthropic
- https://github.com/flutter/flutter/tags
- https://github.com/flutter/flutter/commits/stable
- https://raw.githubusercontent.com/flutter/flutter/stable/CHANGELOG.md
- https://github.com/flutter/flutter/pull/197319
- https://github.com/flutter/flutter/issues/191072
- https://raw.githubusercontent.com/flutter/website/main/sites/docs/src/content/release/breaking-changes/material-ui-and-cupertino-ui.md
- https://github.com/dart-lang/sdk/tags
- https://raw.githubusercontent.com/dart-lang/sdk/stable/CHANGELOG.md
- https://github.com/cli/cli/releases
- https://github.com/cli/cli/releases/tag/v2.106.1
- https://github.com/github/github-mcp-server/releases
- https://github.com/nulab/backlog-mcp-server/releases
- https://github.com/nulab/backlog-mcp-server/commits/main
- https://github.com/actions/runner-images/issues?q=is%3Aissue+label%3AAnnouncement
- https://github.com/CocoaPods/Specs/commits/master
- https://github.com/anthropics/claude-code-action/releases
- https://github.com/google-gemini/gemini-cli/releases
- https://github.com/vitejs/vite/releases
- https://github.com/firebase/firebase-tools/releases

## 運用メモ

- 今回も、ツール実行のたびに PostToolUse フックのエラーが出た（`/root/.claude/hooks/wf-collector.py` が見つからない、`base64: invalid input`）。調査には影響していない。
- GitHub のリリースページは年を表示しないことがある。日付は、タグ一覧やコミット一覧の年付きの表示と照らし合わせた。
