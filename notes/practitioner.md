# practitioner 調査メモ（2026-12-07 JST 実行）

- 対象期間: reports/2026-12-04.md（12/4 朝 JST）の後から今回まで（12/4〜12/7、週末を含む 3 日分）
- 観点: 社内の実務で明日から試せるか。デモを 30 分で準備できるか。参加者の半数以上が触る技術か
- 結論: **新規 1 件（弱め）。既出の更新は 4 件。** 一番大きいのは **Flutter 3.50.2（12/5 公開）で gen-l10n の不具合が直ったこと**。TOP2 のデモの段取りを決め直す必要がある

---

## 新規候補

### 1. チームの Claude Code の道具を plugin にまとめて、リポジトリ単位で配る（project scope + 2.1.337 の `/plugin install <git アドレス>`）

- **概要**: 社内で使っている skill / hook / MCP 設定を 1 つの plugin にまとめ、`claude plugin install <name>@<marketplace> --scope project` でリポジトリの `.claude/settings.json` に書き込んでコミットする。こうするとリポジトリの全員に同じ道具が行き渡る。2.1.337（12/4）では、ターミナルで `git@` / `https://` / `owner/repo` のアドレスを `/plugin install` に貼るだけでインストールできるようになった（changelog のみ）。また、組織がブロックしている plugin には `claude plugin configure` / `install --config` / `/plugin install` で設定を渡せなくなった
- **参加者が持ち帰れるもの**: 「自分の便利 skill」をチーム全員の標準装備にする手順（init → marketplace → project scope → コミット）
- **一次情報 URL**:
  - https://code.claude.com/docs/en/changelog （2.1.337、2026-12-04: "Added `/plugin install <git address>` in the terminal: type or paste a `git@`, `https://` or `owner/repo` address to install a plugin and use it right away"）
  - https://code.claude.com/docs/en/discover-plugins.md （スコープの違い。project scope は `.claude/settings.json` に書かれるが、各自のマシンにはダウンロードされない。各自が clone ごとに一度 `claude plugin install <name>@<marketplace> --scope project` を実行する。private marketplace は手元の git 認証情報で clone され、プロンプトは出ない）
  - https://code.claude.com/docs/en/plugins/cli-reference.md （`claude plugin init <name> --with skills hooks`、`install --scope project`、`--marketplace <source>`（v2.1.292 以上）、`--json`）
  - https://claude.com/changelog （2026-11-30「Plugins page starts rolling out to Team plans」。参考）
- **日付**: 2.1.337 は 2026-12-04。plugin の仕組み自体は以前からある
- **参考スコア**: 新しさ 3 / 実務への効き 3 / 15 分で話せるか 4 / デモ映え 4 = **14**
  - 新しさ: 新しいのは git アドレスからのインストールだけで、docs（cli-reference.md / discover-plugins.md）にはまだ載っていない。仕組みの大半は既存なので 3
  - 実務: Claude Code を使う人全員が対象になり得る。ただ、社内に配りたい skill / hook が既にあるかは不明なので 3
- **15 分構成案**:
  1. （4 分）user / project / local の 3 スコープと、「project scope はコミットしても配布はされない（各自が install する）」の落とし穴
  2. （7 分）デモ: `claude plugin init team-helper --with skills hooks` → 社内の GitHub private リポジトリを marketplace にする → `claude plugin install team-helper@<marketplace> --scope project` → `.claude/settings.json` の差分を見せる → 別の clone で `/plugin install <git アドレス>` を貼って入れる
  3. （4 分）運用: auto-update は自前 marketplace では既定 OFF、`claude plugin details` で常時かかるトークンを確認、plugin は hook / MCP を実行するのでレビューしてから入れる
- **30 分で準備できるデモ手順**:
  1. Claude Code を 2.1.337 以上にする（git アドレスのインストールを見せる場合）
  2. `claude plugin init team-helper --with skills hooks` で雛形を作る。skill を 1 つ（例: PR 説明文の書式）入れる
  3. 社内の GitHub に private の marketplace リポジトリ（`.claude-plugin/marketplace.json`）を作って push する。`gh auth login` 済みなら HTTPS で clone できる
  4. デモ用リポジトリで `claude plugin install team-helper --marketplace <org>/<repo> --scope project` を実行し、`.claude/settings.json` をコミットする
  5. 2 つ目の clone で `/plugin install` に git アドレスを貼り、`/team-helper:<skill>` が出ることを確認する（**git アドレスの書式の挙動は docs 未記載なので、リハーサルで必ず確認**）
- **社内で確認が必要な前提**:
  - 社内で共有したい skill / hook があるか（無ければ見せ場が「雛形」だけになる）
  - Team 組織の Owner が plugin / marketplace を制限していないか（managed settings の allowlist、claude.ai 側の Plugins ページの方針）
  - 社内 GitHub に private の marketplace リポジトリを置いてよいか
- **懸念点**:
  - git アドレスからのインストールは changelog の 1 行だけが根拠。docs の install 節は `<plugin>@<marketplace>` と `--marketplace` しか書いていない。marketplace なしで plugin リポジトリを直接入れられるのか、marketplace 扱いになるのかは**未確認（推測で語らない）**
  - TOP3「許可確認との付き合い方」の構成 3「チームでの配り方」と重なる。同じ回に出すなら、hook の配布は TOP3、plugin の仕組みはこちらと切り分ける
  - claude.ai の Plugins ページ（Team 向け、11/30 から順次）から同期される `@synced` の plugin は Owner の判断次第。Owner 確認事項（Computer use の保留枠）とまとめて聞く

---

## 既出の更新

### A.【重要】TOP2「Flutter 3.50 に上げるときに踏むもの」: Flutter 3.50.2 が出て、gen-l10n の不具合が直った

- **事実**:
  - Flutter 3.50.2 は 2026-12-05T00:07Z（JST 12/5 09:07）に stable で公開。Dart 3.14.2（releases_linux.json）
  - stable の CHANGELOG の 3.50.2 節に "[flutter/191072]: `gen-l10n` in apps using standalone `material_ui` or `cupertino_ui` packages imports `flutter_localizations` and `flutter/widgets.dart` instead of the standalone UI delegates." とある
  - PR #197319（#194500 の stable 向け cherry-pick）は 11/24 に `flutter-3.50-candidate.0` へマージ済み。生成器が `pubspec.yaml` を読み、`material_ui` / `cupertino_ui` に依存していれば `show GlobalMaterialLocalizations` などの絞った import と各パッケージの delegate を出すようになった。`pubspec.yaml` も入力として扱うので、依存を変えるとキャッシュが無効になる。#196475 / #196770 も対象
  - 同じ 3.50.2 で #197400（flutter_tools が git remote URL の認証情報を保持する件、却下済みで周知のみ）も修正された
  - 他の修正: Windows のクラッシュ（#196618）、`flutter test --platform=chrome` が遅い（#195700）、Linux の描画（#101591 / #196529）、iOS で engine 停止後に plugin がメッセージを送るとクラッシュ（#195495）、macOS 上の iOS ビルドで flutter_tools がクラッシュ（#195906）
  - 公式 breaking-changes ページ（material-ui-and-cupertino-ui.md）は、12/7 の時点でもまだ「stable リリース待ち」と回避策 (1)(2) の記述のまま。3.50.2 への言及はない
- **デモの段取りの案（決め直し）**:
  - 案 1（推奨）: 3.50.1 で ja が失敗するところを見せる → `flutter upgrade`（3.50.2）→ `flutter gen-l10n` をやり直す → 生成された `app_localizations.dart` の import が変わり、ja が動く。**「上げるなら 3.50.2 以上」**を結論にする。FVM などで 3.50.1 と 3.50.2 を切り替えられるようにしておくと 30 分で準備できる
  - 案 2: 3.50.2 固定で、移行だけを見せる。gen-l10n は「3.50.1 までは落とし穴だった」の 1 枚で済ませる（デモ映えは下がる）
  - 回避策 (1)（delegate を手で組む）は「3.50.1 に留まる場合」の 1 行に格下げ。回避策 (2)（`ignore_for_file` の header）を入れたアプリは、3.50.2 に上げたら header を外すよう docs に書いてある
- **注意**:
  - 3.50.2 で ja が実際に動くかは**リハーサルで確認すること**（CHANGELOG の記述は「import の誤り」で、実行時の失敗が直ることは PR の説明（integration test で実行時のロケール解決を確認）からの推測）
  - 既存の生成物が残っていると変わらないかもしれない。`flutter gen-l10n` をやり直す手順をデモに入れる
  - 新しさは保たれる（3.50.2 は 12/5）。点は 17 のまま、構成を決め直す（リードの判断）
- **根拠 URL**:
  - https://raw.githubusercontent.com/flutter/flutter/stable/CHANGELOG.md
  - https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json
  - https://github.com/flutter/flutter/pull/197319
  - https://raw.githubusercontent.com/flutter/website/main/sites/docs/src/content/release/breaking-changes/material-ui-and-cupertino-ui.md
  - https://raw.githubusercontent.com/dart-lang/sdk/3.14.2/CHANGELOG.md （Dart 3.14.2 は 12/1。macOS 26 より前で `Process.start` / `Process.run` が相対パスで `ENOENT` になる問題の修正のみ）

### B. TOP1「`/code-review` + `/loop`」: 2.1.337 の小さな修正（デモ方針は変えない）

- 2.1.337（12/4）: "Fixed `/code-review` skipping some REVIEW.md rules: past 150,000 bytes, in folders with brackets or parentheses..." → REVIEW.md を使わない方針なので影響なし。code-review-local.md は 12/7 も "It doesn't read `REVIEW.md`" のまま
- 2.1.337: "Fixed `/loop` and other session-only scheduled tasks running twice after forking a session that is still open" → デモで fork した後に `/loop` を見せる場合は 2.1.332 固定だと 2 回走る可能性がある（推測）。**`/loop` のデモでは fork しない**
- code-review-local.md の `/rewind` の記述（バックグラウンドの `--fix` の編集は checkpoint の外、git で戻す）は前回の確認どおり

### C. TOP3「許可確認との付き合い方」: 2.1.337 の関連修正

- `--allowedTools` / `--tools` に古いツール名や `*` 単体を書くと起動が止まる回帰（2.1.333）が直った（"regression in 2.1.333"）。構成からは既に外しているので影響なし
- hook が受け取る MCP サーバー情報に `built_in` が追加された（Claude Desktop 自身のサーバーに付く）。docs 未確認なので紹介しない
- 組織がブロックしている plugin には設定を渡せなくなった（新規候補 1 と関係）
- `claude -p` / SDK で auto mode が操作を審査できなかったとき、`is_error: true` / exit 1 で終わるようになった（`CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1` で戻せる）。auto mode を CI で使っている場合だけ関係（社内で有効かは未確認）

### D. 次点「VS Code 拡張 Fix / Resolve」: 2.1.337 の VS Code 修正

- 許可の確認が「開いていたメニューを使い終わってすぐ」表示されるようになった（以前は最大 20 秒後）。前回周知した「日本語 IME で最大 20 秒」と**同じ問題かは changelog から判断できない**（IME の言及なし）。周知文は書き換えない
- 提案された diff を保存すると、クリックなしで編集を受け入れるようになった。Accept / Reject のアイコンが Claude のタブの横にすぐ出る。デモのスクリーンショットに影響する可能性がある
- Fix / Resolve の機能自体は変わっていない。点は据え置き

### その他（変化なし・周知のみ）

- gh v2.106.1（12/4）: `gh event listen` のヒントは Event Subscriptions が有効なときだけ表示、アクセス拒否のエラーに Event Streams preview の docs へのリンク。preview のまま → `gh event listen` は保留のまま
- Backlog MCP Server: v0.24.2（12/3）が最新のまま
- GitHub MCP Server: v2.3.0（11/24）が最新のまま（Skills over MCP / Dependabot 候補は保留のまま）
- claude-code-action v1.0.296（12/5）: セキュリティアドバイザリ付き依存の更新（#2131）ほか。社内利用は未確認（却下済みの候補）
- runner-images: 12/3〜12/7 に新しい告知はない（#15456 以降は個別の不具合報告だけ）
- claude.com/changelog の 12/3「Terraform provider（beta）」、12/4「Inference hooks で添付ファイルを検査」は Platform / Enterprise 管理者向けで、社内の実務ネタにならない（推測）
- 周知候補: claude.com/changelog の 11/24 付けで「Claude Sonnet 4.6 leaves the model selector December 8」（Free / Pro / Max / Ultra が対象と書いてあり、Team は書かれていない）。12/8 が近いので、リードの周知欄の判断材料に

---

## 見送り（今回検討したもの）

| 候補 | 理由 |
|---|---|
| 2.1.337「Run in background」（実行中の skill をバックグラウンドへ） | Desktop / cloud / Remote Control セッションのみで、ターミナルと VS Code は対象外。単独では薄い（参考 4/2/3/2 = 11） |
| 2.1.337 の会話内メッセージの「∷」マーク・ダイアログの縮小 | 見た目の変更だけ |
| Anthropic Terraform provider（beta、12/3） | Claude Platform（API）の管理者向けで、Team プランの利用者は触らない（推測） |
| Inference hooks のファイル検査（beta、12/4） | 組織のエンドポイントが必要で、一般のメンバーはデモできない |
| Dart 3.14.2 単独 | 修正 1 件のみ。Flutter 3.50.2 の中で触れれば十分 |

---

## 取得できなかった URL

- https://workspaceupdates.googleblog.com/ （ENOTFOUND。Gemini / Workspace の 12 月の更新は今回も確認できず。session のネットワーク設定で許可が必要）
- https://github.blog/changelog/ （ENOTFOUND。同上）
- 前回までに ENOTFOUND だったドメイン（nextjs.org / docs.github.com / docs.cloud.google.com / blog.cocoapods.org / nulab.com / developer.nulab.com / modelcontextprotocol.io / firebase.google.com / flutter.dev / support.google.com）は今回は試していない

## 一部だけ確認したもの

- https://code.claude.com/docs/en/changelog （先頭 10 万字。2.1.337 と 2.1.336 の見出しまで）
- https://raw.githubusercontent.com/flutter/flutter/stable/CHANGELOG.md （先頭 10 万字。3.50.2 節は全部読めた）
- https://code.claude.com/docs/en/plugins/cli-reference.md （前半のみ。`plugin install` 節には git アドレスからのインストールの記載なし）

## 未確認の事項

- `/plugin install <git アドレス>` が marketplace なしで動くのか（docs 未記載）
- Flutter 3.50.2 で、material_ui に移行したアプリの ja ロケールが実際に動くか（リハーサルで確認）
- CocoaPods trunk の read-only 切り替え（今回は確認していない）

## 運用メモ

- 今回も PostToolUse フックのエラーがツールを使うたびに出た（`/root/.claude/hooks/wf-collector.py` が無い、`base64: invalid input`）。調査には影響していない
