# practitioner 調査メモ 2026-12-01（JST）

- 対象期間: reports/2026-11-30.md 以降〜12/01
- 観点: 明日から業務で試せるか（新しさより持ち帰れるか）
- **結論: 新規候補は 1 件。**
  - 期間内に一次情報で確認できた新しいリリースは 3 つ。
    - Claude Code 2.1.333（11/30）
    - Backlog MCP Server v0.24.0（11/30）
    - Claude 新 Projects（beta、11/30）
  - このうち Claude Code 2.1.333 と Backlog MCP は、backlog にある候補の更新にあたるので「既出の更新」に回した。新規候補は Projects だけ。
- 重複確認: backlog.md の候補・却下と、CLAUDE.md の過去テーマを確認済み。

---

## 新規候補

### P1. Claude の新 Projects（beta）: 12/9 に Team で自動的に ON になる前に、試して決める

- **概要**:
  - 11/30 に、Team / Enterprise 向けに新しい Projects が beta で出た。1 つの会話で仕事を頼むと、Claude が作業ごとにスレッドを分けて並行で進め、入力が必要になったら声をかけてくる。
  - スレッドどうしは、プロジェクトの指示を共有する。クラウドで動くスレッドは、プロジェクトのメモリも使う。ファイルは Context に置く。
  - **対象の Team 組織では、12/9 に既定で ON になる。** 止めたい場合は、Owner / Primary Owner が 12/9 より前に「Keep disabled」を選ぶ必要がある。
  - 勉強会では、Owner が判断する材料をそろえることと、ON になったあとの使い方を 15 分で見せることを両方ねらう。
- **参加者が持ち帰れるもの**: 旧 Projects から移すか残すかの判断基準と、仕事を並行スレッドに分けて頼むプロンプトの型（1 本）
- **確認できた事実**（ヘルプ記事より）
  - **有効にする場所**: Organization settings > Projects > Project coordinator。Team では Owner / Primary Owner だけが操作できる。
  - **前提条件**
    - 「Chat and Cowork unified」が ON であること
    - Claude Code の cloud sessions が有効であること
    - 自分の PC でスレッドを動かすなら、Remote Control も ON であること
  - **旧 Projects（classic）の扱い**
    - classic はそのまま残り、同じ一覧に並ぶ。
    - 移行は任意で、プロジェクトごとに行う。移行元はアーカイブされ、元に戻せる。ただし、新しい側でした作業は classic には戻らない。
  - **移行できないもの（リリース時点）**: 共有プロジェクト、scheduled task やローカルフォルダを使う一部のプロジェクト、独自のデータ保持設定をしている組織。
  - **新しいプロジェクトは作成者だけのもの**（private）。
  - **OFF に戻すと**: 新しいプロジェクトは read-only になり、その scheduled task は止まる。
  - **データエクスポート**に、新しい Projects はまだ含まれない。
  - **使用量と課金**: spend limit と、管理者のモデル設定が適用される。課金は作成した場所（Chat タブなら Cowork、Code タブなら Claude Code）で決まり、料金は変わらない。
  - **対象外の組織**: HIPAA、ZDR、CMEK、一部の独自データ保持、Bedrock などのサードパーティ経由。
  - **対応環境**: Web / Desktop / Mobile で開ける。ただし、Mobile からは移行を始められない。
- **推測・未確認**
  - ヘルプ記事には「Chat and Cowork unified も 12/1 に既定で ON（Keep disabled を選んだ場合を除く）」とある。一方、リリースノートの該当項目（9/16）は Pro / Max のことしか書いていない。Team に 12/1 から適用されるのかは、管理画面で確かめる必要がある。
  - 社内の Team 組織で、Claude Code の cloud sessions が有効かは不明。無効なら、12/9 になっても前提条件を満たさない可能性がある（推測）。
  - コネクタ（Google Drive など）をスレッドから使えるかは、記事に書かれていない。
  - 記事の更新日は「Updated today」とだけ表示され、日付はない。
- **根拠 URL**（すべて取得済み）
  - https://support.claude.com/en/articles/12138966-release-notes.md （2026-11-30 の項「Projects (beta) for Team and Enterprise plans」）
  - https://support.claude.com/en/articles/18672918 （有効化の手順、前提条件、制限。日付は「Updated today」の表示のみ）
- **15 分構成案**
  1. （3 分）何が変わるか。classic との違い、12/9 の既定 ON、OFF に戻すと read-only になること
  2. （8 分）デモ: 1 つの会話で「仕様メモの要約・テスト観点の洗い出し・Backlog 課題文の下書き」の 3 つを頼み、スレッドが並行で動いて途中で入力を求めてくるところを見せる
  3. （4 分）classic を移すか残すかの判断（共有プロジェクトは移行できない、作成者だけのもの、エクスポート対象外）と、Owner に確認すること
- **30 分以内で準備できるデモ手順**
  1. Owner に、検証用の組織か期間を決めて Project coordinator を ON にしてもらう。前提条件の 3 つも確認する。
  2. 社外秘を含まないダミーの仕様メモを Context に置いた新しいプロジェクトを作り、指示（「出力は日本語、課題文は Backlog の書式で」）を 1 行書く。
  3. 上のプロンプトで 1 回リハーサルする。並行スレッドの画面を録画しておき、本番で動かなかったときの代わりにする。
  - **Owner が 12/9 より前に有効化しない場合**、デモは 12/9 以降の開催でないとできない。
- **懸念点**
  - beta で、Owner の判断に左右される。「Keep disabled」を選ばれたら、デモは成り立たない。
  - 前提条件が 3 つあり、説明が重くなりやすい。15 分で話すなら、条件の説明は 1 枚に収める。
  - Cowork / Claude Code の課金枠を使うので、使いすぎの注意が要る。
  - Computer use（保留中）や「Send files to connected apps」とは束ねない。ただし Owner に確認するときは、3 つまとめて聞くと効率がよい。
- **自己採点案**: 新しさ 5（11/30）/ 実務への効き 3（Claude Team は全員が使えるが、Owner の判断と前提条件次第）/ 15 分で話せるか 3（前提条件と classic との違いの説明が要る）/ デモ映え 3（並行スレッドは見栄えがよいが、有効化されていなければ録画になる）= **14**
  - Owner が有効化して前提条件がそろい、リハーサルが通れば 16 相当（推測）。
- **勉強会とは別に周知が必要**: **12/9 の既定 ON を止めるかどうかは、Owner が 12/9 より前に決める必要がある。**

---

## 既出の更新

### `/code-review`（TOP1）: 2.1.333（11/30）で REVIEW.md に対応（changelog と docs が食い違っている）
- changelog（2.1.333 Added）の記述は「Added REVIEW.md support to `/code-review`: local reviews now follow the root REVIEW.md on your repository's default branch」。
- **一方で、12/01 時点の docs は古いまま。**
  - code-review-local.md: 「It doesn't read `REVIEW.md`」
  - code-review-customize.md: 「The `/code-review` command ... reads your CLAUDE.md files and not REVIEW.md」
- スライドでは、根拠を changelog にし、docs はまだ更新されていないことを書く。読まれるのは「default branch にある root の REVIEW.md」だけと読める。subdirectory の REVIEW.md や `@` include がローカルでも効くかは書かれていないので、言わない（未確認）。
- TOP1 のデモに「REVIEW.md に『Nit は 5 件まで』『生成ファイルは指摘しない』と書いて default branch に merge → `/code-review` の結果が変わる」を足せる。チームのレビュー基準を 1 ファイルで配れるので、持ち帰れる量が増える。
- **点への影響（提案）**: 実務への効き 4 → 5 で 19 になる可能性がある。ただし、docs と食い違っているため、リハーサルで REVIEW.md が実際に効くことを確認できるまでは 18 のまま据え置くのが妥当。
- **注意**: 2.1.332 推奨としていたデモバージョンは、2.1.333 に上げる。
- 根拠:
  - https://code.claude.com/docs/en/changelog （2.1.333、2026-11-30）
  - https://code.claude.com/docs/en/code-review-local.md
  - https://code.claude.com/docs/en/code-review-customize.md

### 許可確認との付き合い方（TOP3）: 2.1.333 で `--allowedTools` の書き方が変わった（無人実行への影響）
- changelog（2.1.333 Changed）の記述は「Changed `--allowedTools` and `--tools` to stop the launch on some lists given as several values; put the list in one value, such as `--allowedTools "Read,Edit,Write"`」。
- `claude -p --allowedTools Read Edit` のように、複数の値に分けて渡しているスクリプトや CI は、2.1.333 から**起動が止まる**可能性がある。この勉強会ネタの調査のような無人の scheduled task も、該当するか確認したほうがよい。
- TOP3 の枠で 1 行触れられる。勉強会とは別に、すぐ周知する価値がある。
- 「some lists」がどの形を指すのかは、changelog から特定できない（未確認）。
- 根拠: https://code.claude.com/docs/en/changelog （2.1.333）

### managed `extraKnownMarketplaces` の自動更新（周知事項）
- 2.1.333（11/30）の changelog に、この変更の項目はない。12/01 時点では、自動更新が既定になったことは確認できない。
- 周知は引き続き「次のリリースより前に `"autoUpdate": false` を書く」でよい。ただし、2.1.333 に黙って入った可能性は否定できない（ページが長く、全文は読んでいない）。

### Backlog MCP Server（保留、14）: v0.24.0（11/30）でドキュメントの更新ツールが入った
- PR #303（11/30 マージ）で、`update_document`（タイトル・絵文字の変更）と `update_document_content`（本文を Pandoc Markdown で丸ごと置き換え）が `document` toolset の書き込みツールとして入った。
- README には「the document update API to be enabled for the Backlog space」が必要とある。どうやって有効にするのか（スペース設定か、申し込み制か）は、nulab 側の docs を取得できず未確認。
- PR の説明によると、HTTP 409 の競合への対処と Markdown のフォールバックが書かれている（README には記載なし）。
- 書き込みを防ぐ read-only モードは、README に書かれていない。toolset の選択で絞るだけになる。
  - `ENABLE_TOOLSETS` の既定は all。CLI 節の一覧には `document` が載っておらず、README の中でも記述が揃っていない。
- **実務の効き**: 「会議メモや仕様の変更を、Claude が Backlog のドキュメントに反映する」という使い道がはっきりした。これまでの「定番 Tips」から一段進んだ。
  - 新しさは 1 → 5 になるが、評価が保留になっていた理由（API キーの発行、外部 MCP の利用許可）は残る。
  - 本文を丸ごと置き換えるため、既存のドキュメントを壊す危険がある。デモは検証用のプロジェクトで行い、置き換える前に差分を見せる流れにする。
- **点の目安（推測）**: 新しさ 5 / 実務 3 / 15 分 3 / デモ 3 = 14 で、点は変わらない。スペースで update API が使えると確認でき、リハーサルが通ればデモ 4 で 15。
  - Dependabot（GitHub MCP）の候補と「toolset の絞り方」が重なる点は変わらない。
- 根拠:
  - https://github.com/nulab/backlog-mcp-server/releases （v0.24.0、11/30。ページに年は表示されない）
  - https://github.com/nulab/backlog-mcp-server/pull/303 （2026-11-30 マージ）
  - https://raw.githubusercontent.com/nulab/backlog-mcp-server/main/README.md

### CocoaPods trunk の read-only 化（12/2、明日）
- blog リポジトリの最新 commit は、引き続き 7185b3b（11/2「Update dates」）。日付は変わっていない。
- 明日（12/2）を過ぎるので、次回は「SwiftPM 移行」に組み直すか、却下するかを決める。
- 根拠: https://github.com/CocoaPods/blog.cocoapods.org/commits/master

### 変化なし
- **gh**: v2.106.0（11/25）のまま。`gh event` は preview・ウェイトリスト制のまま。
- **GitHub MCP Server**: v2.3.0（11/24）のまま。Skills over MCP と Dependabot の候補に新しい情報はない。
- **Claude の Computer use**: 11/20 の項から更新なし。
- **Flutter**: 3.50.1 / 3.51.0-0.2.pre のまま。
- **Dart SDK**: 3.15.0-x.dev（dev ビルド）が出ているだけ。
- **runner-images**: Announcement は #15397（11/23）が最新で、新しいものはない。
- **Claude Code 2.1.333 のその他の変更**: `/plugin` の Built-in タブ、VS Code の `claudeCode.newLook` などは小粒で、単独の候補にはしない。

---

## 取得できなかった URL

- https://github.blog/changelog/ （ENOTFOUND。セッションのネットワーク許可リストの外と推測。GitHub 本体の 11/28〜12/1 の変更は確認できていない）
- 上のエラーを受けて、前回まで ENOTFOUND だったホストは今回試していない。このため、Gemini / Workspace と Backlog 本体の新機能、Backlog の document update API の有効化方法は未確認。
  - 試していないホスト: workspaceupdates.googleblog.com / workspace.google.com / support.google.com / nulab.com / developer.nulab.com / docs.github.com / docs.cloud.google.com / blog.cocoapods.org
- Web 検索では、Workspace の 12 月の一次情報は見つからなかった。検索結果の中で最も新しかった一次情報は、workspaceupdates.googleblog.com の 11/10「Gemini in Gmail の対象拡大」で、これも本文は取得していない。

## 補足
- PostToolUse hook のエラー（`/root/.claude/hooks/wf-collector.py` が見つからない、`base64: invalid input`）は今回も出た。調査には影響なし。
