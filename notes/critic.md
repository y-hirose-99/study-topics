# critic レビュー 2026-11-30（JST）

- 対象: notes/trend-scout.md、notes/practitioner.md
- 前提として読んだもの: CLAUDE.md / backlog.md / reports/2026-11-27.md
- 方針: 弱い候補を落とす。事実は一次情報で確認できたものだけ「確認済み」と書く。確認できなかったものは推測と明記する。

## 結論（要約）

| ID | 候補 | 判定 | スコア修正案（新しさ / 実務 / 15 分 / デモ） |
|---|---|---|---|
| P1 | Dependabot / code scanning アラート棚卸しを Claude に任せる（GitHub MCP Server v2.3.0） | **保留** | 5 / 3 / 3 / 3 = **14**（自己採点 15 から -1） |
| R1 | Next.js v16.5.0-rc.0 | **却下**（候補にしない判断は妥当） | 5 / 1 / 2 / 2 = 10 |
| R2 | Claude「Send files to connected apps」beta | **保留扱いの参考情報**（候補にしない判断は妥当） | 5 / 2 / 2 / 2 = 11 |

- 対象期間に新ネタはないという両担当の結論は妥当。**TOP3 は変える必要がない。**
- 既出の更新には、事実の書き方の誤りが 2 点、言い過ぎが 1 点ある。どれも点数は変えなくてよい（下の「既出の更新」を参照）。

---

## P1. Dependabot / code scanning アラート棚卸しを Claude に任せる — 保留（14）

### 事実確認（一次情報）

| 主張 | 結果 | 根拠 |
|---|---|---|
| v2.3.0 は 11/24 公開で、#3887 / #3888 / #3889 を含む | **正しい。** 「Security product update tools」が Highlights の先頭。Immutable release、commit c6b6295。年の表示はない | releases/tag/v2.3.0 |
| `update_dependabot_alert` は #3887 で追加、11/19 マージ | **正しい。** 2026-11-19 マージ。opt-in の `dependabot` toolset に属する | pull/3887 |
| 必須は `owner` / `repo` / `alertNumber` と、`state` か `assignees` の少なくとも一方。dismiss には理由が必要。コメントは 280 文字まで | **正しい。** 補足: `assignees` に空配列を渡すと担当者が外れる。`agent_assignment` は未対応として拒否される | pull/3887 |
| パラメータ名（`dismissed_reason` など）は確認できない | **誤り（確認不足）。** README のツール一覧に `alertNumber, assignees, dismissed_comment, dismissed_reason, owner, repo, state` がある。dismiss の理由として指定できる値は README からは読めなかった。REST docs（docs.github.com）は ENOTFOUND で確認できていない | README |
| code scanning 側は `update_code_scanning_alert` | **正しい。** パラメータに `create_request` もある（意味は未確認。推測で説明しない） | README |
| secret scanning 側のツール名は確認できない | **確認できた。** `update_secret_scanning_alert`（`code_security` ではなく `secret_protection` toolset）。パラメータの形が違う: `state` / `resolution` / `resolution_comment` / `assignee`（**単数**） / `validity`。`resolution_comment` は後から変更も削除もできない | README（offset 100000 以降） |
| 既定の toolset は context / repos / issues / pull_requests / users で、dependabot は opt-in | **正しい** | README |
| read-only では書き込みツールが除外される | **正しい。** README によると、`--tools` で明示しても read-only が優先される | README / pull/3887 |
| scope は classic の `security_events`、fine-grained は Dependabot alerts の write | **正しい。** GitHub 側の権限・ポリシー検査は別に掛かる | pull/3887 / README |
| リモートは `/mcp/x/dependabot`、読み取り専用は `/readonly`、`X-MCP-Toolsets` | **正しい。** 補足: `/x/{toolset}` に指定できる toolset は 1 つだけ。`X-MCP-Toolsets` に知らない toolset 名を書くと、エラーにならず黙って無視される（デモで typo に気付けない） | docs/remote-server.md |
| リモートに v2.3.0 のツールが出ているかは未確認 | **未確認のまま。** remote-server.md には「定期的に最新コードを取り込む」とあるだけで、反映されているバージョンは書かれていない | docs/remote-server.md |

### 指摘（厳しめ）

1. **デモ手順 4 が誤り。** 「ローカル v2.3.0 で `X-MCP-Readonly` 相当（または `/readonly`）」と書いているが、`X-MCP-Readonly` と `/readonly` はリモート用。ローカルでは `--read-only` フラグ（Docker なら `GITHUB_READ_ONLY=1`）を使う。デモを「ローカル前提」にするなら、手順をローカル用に書き直すこと。
2. **デモのシナリオに危うい判断が入っている。** 「lockfile を見て実際に使われているか調べる → 使っていないものは dismiss」としているが、lockfile に載っているのはインストールされているという事実だけで、コードから到達するかどうかはわからない。lockfile を根拠に「使っていない」と言って dismiss する流れを社内で見せるのは、まさに真似されて困る運用。**判断は人がやり、Claude は根拠集めと dismiss コメントの下書きまで**、という形にシナリオを直すべき。
3. **15 分に収まるかは怪しい。** 説明すべき前提が 4 つある（Dependabot alerts の仕組み、MCP と toolset、fine-grained token の権限、read-only と書き込みの切り替え）。モバイルの参加者は Dependabot alerts を見たことがない可能性がある。構成案の「3 分」では足りない。15 分は 4 ではなく 3 にする。
4. **デモの準備が 30 分に収まる保証がない。** 検証リポジトリにアラートが出るまでの時間、ローカルでのバイナリまたは Docker の用意、token の発行。どれもリハーサルしていない。デモが成功すれば「GitHub の画面で状態が変わる」のは見せ場になるが、現時点のデモ映えは 3。
5. **新しさは 4 ではなく 5 にする。** 評価基準は「直近 1 か月以内なら 5」。11/27 に Computer use（11/20 公開）を 5 にした扱いとも揃う。「対象期間外」は採点の軸ではなく、レポートでの注記として扱う。
6. **実務への効きは 3 のまま。** GitHub は全員が使うが、社内で Dependabot alerts が有効か、アラートが溜まっているかは不明。Flutter（pub）のリポジトリで Dependabot alerts が出るかもこの回では確認していない（GitHub Advisory Database が pub に対応しているという記憶はあるが、推測扱い）。
7. **既出との重複は小さい。ただし発表の組み方には注意が要る。**
   - Skills over MCP（保留）とは機能が別。v2.2.0 の skills の話を混ぜないという方針は正しい。
   - Backlog MCP（保留、「toolset の絞り方」）とは、「MCP の toolset を絞って使う」という説明が丸ごと重なる。両方を出すなら、toolset の説明はどちらか一方に寄せること。
   - TOP3（許可確認との付き合い方）の「dismiss は ask を通す」とも話が重なる。P1 の側では 1 行にとどめる。
   - 過去テーマ（Copilot からの乗り換え比較）: リモートのエンドポイントが `api.githubcopilot.com` なので、話が Copilot に流れやすい。「Copilot は比べない」という方針は維持する。
8. **一次情報としての根拠は十分。** 4 本ともリポジトリ内の一次情報。減点はしない。

### 判定: 保留（14 点: 5 / 3 / 3 / 3）

次の 3 つがそろえば **17（5 / 4 / 4 / 4）相当**（推測）。その場合は VS Code 拡張・許可確認（16）を抜く可能性がある。
- 社内で Dependabot alerts が有効で、棚卸しが実際に課題になっていることを確認する（実務 4）
- 検証リポジトリでアラートが出て、ローカル v2.3.0 で一覧 → dismiss 1 件までリハーサルが通る（デモ 4）
- 前提の説明を 2 つ（Dependabot alerts と toolset）に絞り、token の作り方はスライド 1 枚にする（15 分 4）

候補として出すときに直すこと
- 「パラメータ名は確認できなかった」を削除し、`dismissed_reason` / `dismissed_comment` と書く。
- secret scanning のツールは `update_secret_scanning_alert`。パラメータの形が違う（`resolution`、`assignee` が単数、コメントは後から消せない）ことを注記する。
- デモ手順 4 をローカルの `--read-only` に直す。
- lockfile を根拠に dismiss するシナリオをやめる。

---

## R1. Next.js v16.5.0-rc.0 — 却下（候補にしない判断は妥当）

- 事実: 11/28 に公開された pre-release。`turbopackMinifyBeforeChunking` の既定有効化（#102520）、`@next/mcp` の private 化（#102451）、`next upgrade --ci`（#102511 ほか）。ここまでは一次情報と一致する。
- `next upgrade --ci` が AI エージェントでアップグレードする仕組みだ、というのは PR のタイトル（「model と effort を尋ねる」「handoff ファイル」）からの推測。trend-scout も推測と明記していて、問題ない。リリースページにコマンドの説明はない。
- 却下理由: RC で、docs がない。Web に限った話で、社内で Next.js を使っているかもわからない（参加者の多くに関係しない）。実務への効きは 2 ではなく **1** が妥当（使っているか不明な Web フレームワークの RC なので）。仮の点は 10。
- 出し直しの条件: stable が出て、`next upgrade --ci` の公式ドキュメントが出て、社内の Web が Next.js を使っていること。このときは「AI にフレームワークのアップグレードを任せる」という切り口で、AI 活用の具体例として再評価できる（推測）。

## R2. Claude「Send files to connected apps and save files from them」beta — 参考情報（候補にしない判断は妥当）

- 事実: 11/24 のリリースノート。Pro / Max / Ultra で beta、順次展開。Team / Enterprise は Owner が有効にした場合だけ使える。対応アプリの名前はリリースノートに書かれていない。ここまでは一次情報と一致する。
- practitioner の補足（Connectors のヘルプ）も確認した。Organization settings > Connectors > File transfers に、「File uploads to connectors」と「File downloads from connectors」の 2 つのトグルがあり、既定は OFF。どのコネクタが対応しているか（Google Drive を含むか）は書かれていない。
- 新しさは、評価基準どおりに付けるなら 5（1 か月以内）。trend-scout の 4 は甘めの減点で、合計を 11 にしても判定は変わらない。
- 候補にしない理由: 対応アプリが不明で、デモを組めない。Owner の判断待ちという点で Computer use と同じ。**Computer use（保留）の「Owner に確認したいこと」に 1 行足すだけでよい。**単独で backlog に載せる必要はない。Google Drive に対応していることを確認でき、Owner が有効にすれば、Workspace の利用者向けに 5 分程度の小ネタにはなる（推測）。

---

## 既出の更新

### runner-images #15315 / #15314（次点・条件付き、15 点）— 書き方を直す。点数は据え置き

- practitioner の「**今日 11/30 から適用**」は不正確。どちらの issue も「Image deployment will start on November 30, 2026 and will take 2-3 days」と書いている。正しくは「**11/30 に展開開始、2〜3 日かけて行き渡る**」。11/30 時点で全ランナーに反映済みとは言えない。
- #15315 の対象は Windows Server 2022、Windows Server 2025 with VS 2026、Windows Desktop 11 with VS 2026（x64 と Arm64）。D: ドライブが NTFS から ReFS に変わる。Open のままで、日付の変更はない。
- #15314 は、タイトルでは Windows 11 Arm64 に限っているが、本文の「Runner images affected」には Ubuntu / macOS まで含めたほぼ全部にチェックが入っていて、対象範囲が自己矛盾している。スライドでは**タイトルの範囲（Windows 11 Arm64）だけ**を書き、「チェックリストとは食い違っている」と添える。
- 勉強会が 12/3 以降なら、事前の告知ではなく「変わった後に CI で何が壊れ得るか」という振り返りの話になる。社内で Windows ランナーを使っていなければ関係しない（Flutter の CI は Ubuntu か macOS が中心のはず。推測）。点数は 15 のまま。

### managed `extraKnownMarketplaces` の自動更新 — 事実は正しい。周知の文言だけ更新

- changelog の先頭は 2.1.332（11/25）のままで、それより新しい版はない（確認済み）。2.1.331 の原文は「Changed in a future release, on or after November 30, 2026: plugin marketplaces in managed `extraKnownMarketplaces` will auto-update by default. To opt one out, set `"autoUpdate": false` on its entry」。
- 前回のレポートの「**【急ぎ・11/30 まで】**」は期限の書き方として古くなった。「**次のリリース（2.1.333 以降）で入る可能性がある。それまでに `"autoUpdate": false` が要るかを判断する**」に直す。勉強会ネタではなく周知事項という扱いは変えない。

### CocoaPods trunk read-only（12/2）— 事実は正しい。期限が切れた後の扱いを決めておく

- commit 7185b3b を確認した。変更されたのは試験停止の期間（11/1-7 から 11/2-6）と、メールアドレスの書式だけ。「December 2nd 2026」の見出しと、その日から新しい Podspec を永久に受け付けなくなるという記述は変わっていない。
- ただし、commit ページに日付は表示されていなかった。trend-scout の「11/2 の commit」は commits 一覧の側で確認したものと思われるが、critic は再確認していない。
- 12/2 を過ぎると、告知としての価値はなくなる。**次回（12/2 以降）の実行で、「read-only 後に `pod repo update` / 自作 pod の公開で何が起きるか」という移行ネタに組み直すか、却下に回すかを決める。**点数は 14 のまま。

### Skills over MCP（保留、14 点）— practitioner の書き方を直す

- practitioner は「skills 関連の変更は Gemini plugin manifest（#3910）だけ」と書いている。しかし、v2.3.0 のリリースノートには skills という語が出てこない。#3910 のタイトルは「Add Gemini plugin manifest with initial version」。これを skills 関連と呼ぶのは根拠がない。critic は PR の本文を見ていないので、中身は不明。trend-scout の「skills の変更はない」のほうが正確。点数は据え置き。

### その他

- Claude Code 2.1.332、Flutter 3.50.1 / 3.51.0-0.2.pre、gh v2.106.0、claude-code-action v1.0.290、Vite v8.4.0、Firebase CLI v15.37.0 は「変化なし」のまま。critic が再確認したのは Claude Code の changelog だけで、残りは両担当の確認を信用した。

---

## 取得できなかった URL

- https://docs.github.com/en/rest/dependabot/alerts （ENOTFOUND。セッションのネットワーク許可リストの外と推測。Dependabot alert の dismiss の理由の値、private リポジトリで GHAS なしに使えるか、を確認できていない。確認するには docs.github.com を許可リストに入れる必要がある）
- 試していないもの: https://github.com/github/github-mcp-server/pull/3910 （本文。Gemini plugin manifest の中身）、https://github.com/github/github-mcp-server/pull/3888 / #3889 （README で代用した）

## 確認に使った URL（すべて取得できた）

- https://github.com/github/github-mcp-server/releases/tag/v2.3.0
- https://github.com/github/github-mcp-server/pull/3887
- https://raw.githubusercontent.com/github/github-mcp-server/main/README.md （offset 0 と 100000）
- https://raw.githubusercontent.com/github/github-mcp-server/main/docs/remote-server.md
- https://github.com/actions/runner-images/issues/15315
- https://github.com/actions/runner-images/issues/15314
- https://code.claude.com/docs/en/changelog （先頭 10 万字）
- https://support.claude.com/en/articles/12138966-release-notes.md
- https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities
- https://github.com/vercel/next.js/releases/tag/v16.5.0-rc.0
- https://github.com/CocoaPods/blog.cocoapods.org/commit/7185b3b

## 補足

- PostToolUse フックのエラー（`/root/.claude/hooks/wf-collector.py` が見つからない、`base64: invalid input`）が毎回出た。レビューには影響していない。
