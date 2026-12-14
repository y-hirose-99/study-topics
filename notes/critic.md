# critic レビュー 2026-12-14（JST）

- 対象: notes/trend-scout.md（新規 0、見送り 5、既出の更新）、notes/practitioner.md（新規 1、既出の更新 7）
- 照合した一次情報: releases_linux.json、dart-lang/sdk の CHANGELOG（タグ 3.15.0-235.0.dev / 3.15.0-118.0.dev / 3.15.0-118.1.beta）、dart-lang/sdk の tags 一覧、code.claude.com/docs/en/changelog（2.1.346 全文）、GitHub Releases v2.1.346、code.claude.com/docs/en/scheduled-tasks.md、claude.com/changelog/dispatch-is-now-retired
- 結論の要約: **採用可 0、条件付き 0、却下 1（Flutter 3.52 beta）。既出の点は動かさない。TOP3 の顔ぶれも今回は変えない（ただし 12/19・12/25 に「新しさ」の期限が来る）**

---

## 1. 新規候補: Flutter 3.52 beta（Dart 3.15）を先に触る — **却下（現時点）。出し直し条件付き**

### 原文照合の結果
| 主張 | 照合結果 |
|---|---|
| 3.52.0-0.1.pre が beta、2026-12-12T01:12:35Z、Dart 3.15.0（3.15.0-235.1.beta） | **一致**（releases_linux.json。current_release.beta も同じ hash 4c07475…） |
| 3.15.0-235.0.dev の CHANGELOG に `this` の昇格 / 合流時の昇格 / `unnecessary_this_alias`（`dart fix` で消せる）/ `show`・`hide` 1 個まで | **一致**。"Released on: Unreleased"。`this` 昇格・合流昇格・`show`/`hide` 制限は「SDK 制約の下限を 3.15 以上」で有効。experiment フラグの記載なし。lint がどの lint セットに入るか（要有効化か）は書かれていない |
| `Function.toJS` の `Future` 非対応化、Windows の証明書検証が CryptoAPI に | 235.0.dev には**あり**（どちらも Breaking change、言語バージョンに関係なく適用） |
| 3.52 beta で「新しく入った」という位置付け | **誤り（重大）**。下記 |

### 却下の主因: 「3.52 beta の新機能」ではない
- releases_linux.json では、**3.51.0-0.1.pre（2026-11-11）、0.2.pre（11/19）、0.3.pre（12/2）がすべて Dart 3.15.0-118.1.beta**。
- dart-lang/sdk の **3.15.0-118.1.beta タグの CHANGELOG に、`this` の昇格と `unnecessary_this_alias`（`dart fix` で消せる）がすでに載っている**。118.0.dev にも、`this` の昇格・合流時の昇格・`show`/`hide` の制限が載っている。
- つまり、この候補の中身（デモの 3 項目すべて）は **11/11 から Flutter beta に入っていた**（CHANGELOG の記載にもとづく。実装が CHANGELOG どおり動くかは未検証）。backlog の「3.51 beta は中身なし（11/26 確認）」は見落としだったことになる。
- 3.52 beta で新しく増えたのは、118 → 235 の差分のうち `Function.toJS`（Web）と Windows の CryptoAPI など。どちらも参加者の一部にしか関係がなく、デモの見せ場にもならない。
- practitioner の「235.1.beta のタグは 404」は、235.1.beta のタグが見つからないという意味では正しい（tags 一覧にも 235.0.dev までしか出ない）。ただし、118.1.beta のタグは raw で取れた。beta タグが常に無いわけではない。

### 4 軸の点（critic）
| 軸 | 点 | 理由 |
|---|---|---|
| 新しさ | 4 | 中身の初出は beta 3.51.0-0.1.pre（11/11）で、1 か月を超えている。3.52 beta 自体は 12/12 だが、話す中身は 3.52 で増えていない。Dart 3.15 stable 前なので「定番」でもない |
| 実務への効き | 2 | practitioner と同じ。Flutter 担当だけが対象で、beta は本番に入れられない。言語機能は SDK 制約を 3.15 に上げるまで効かない |
| 15 分で話せるか | 4 | 要点 3 つに収まる |
| デモ映え | 3 | beta SDK の別インストールが必要。`sdk: ^3.15.0-0` で言語 3.15 が有効になるかは推測（practitioner も推測と明記）。`unnecessary_this_alias` がどの版の linter に入っているか、`dart fix` が beta で動くかは未確認（dart.dev が ENOTFOUND で lint ページを読めない） |
| 合計 | **13** | 仮 15（5/2/4/4）から -2 |

### 出し直し条件
- **Flutter stable が Dart 3.15 になったとき**に、「3.15 に上げるときに消せる回避コード（`self = this`）と壊れる書き方（`show`/`hide` の重ね書き）」として出し直す。新しさ 5、実務 3〜4（Flutter 担当全員が上げる作業に直結）で 16〜17 程度（推測）。
- それまで backlog に入れるなら「保留・13」。タイトルから「3.52」を外し、「Dart 3.15 の `this` 昇格（beta 3.51 から）」とする。
- TOP2 のおまけ 3 分にするのも勧めない。TOP2 の 15 分構成（3 / 7 / 5 分）に余白がなく、stable 3.50 の話に beta を混ぜると「どの版で何が起きるか」がぶれる。

---

## 2. trend-scout の見送り案

| 項目 | 判定 | 一言 |
|---|---|---|
| OpenTelemetry（2.1.346 の span 追加） | **見送り妥当** | collector / ダッシュボードを持つ参加者がほぼいない。"Failed turns now have the status error, so check dashboards and alerts that count it" は使っている人向けの周知 1 行で足りる |
| `sandbox.allowNewRepositories`（macOS） | **見送り妥当** | changelog 原文は "for macOS: with it on, sandboxed commands can clone or create git repositories inside your project"。macOS × sandbox 利用者だけ。TOP3 の sandbox の 1 枚にも足さない（TOP3 は 1 行追加が積み上がりすぎている。下記 4 参照） |
| Dispatch 退役 | **見送り妥当**（周知のみ） | 下記 3 の記述修正あり |
| Flutter beta 3.52.0-0.1.pre | **見送り妥当**（trend-scout の判断が正しかった） | 上記 1 のとおり |
| Gemini agent と minis | **新規候補として backlog に「保留」で入れてよい。TOP3 入りは不可** | 下記 |

### Gemini agent と minis の扱い（CLAUDE.md の減点ルールとの関係）
- CLAUDE.md は「まとめ記事・SNS だけが根拠の候補は『新しさ』『実務への効き』を各 1 点減点」としている。**二次情報だけの候補を禁じてはいない**。減点したうえで候補に入れるのはルールどおり。ただし次を守る。
  - 一次情報の URL（workspace.google.com/blog/…、blog.google/…）は「取得失敗・本文未確認」と明記する。中身を一次情報の内容として書かない。
  - 対象プラン・展開時期は二次情報どうしで食い違っているので、断定しない。
- 「対象期間外（12/9）」は却下理由にしない。前回までは Google 系のホストに届かず評価できていなかっただけで、評価漏れを拾い直すのは妥当。
- critic の点: 新しさ 5-1=**4** / 実務 4-1=**3**（社内の公式 AI なので全員が対象になり得る）/ 15 分 **3**（minis の概念説明と、どのプラン・いつ届くかの説明が要る）/ デモ **1**（既存顧客には "over the coming weeks" で順次。社内テナントに届いているか不明で、30 分でデモを準備できる見込みがない）= **11**。trend-scout の 12（デモ 2）より 1 点低い。
- 再評価条件: (a) workspace.google.com / workspaceupdates.googleblog.com が読める、(b) 社内テナントの管理コンソールで有効になっている（エディションも確認）。両方満たせば減点が外れ、デモも 3〜4 になり 15〜16 程度（推測）。人間への確認事項に入れる。

---

## 3. 既出の更新: 2.1.346 と Dispatch の原文照合

2.1.346 の日付: docs changelog は December 11, 2026。GitHub Releases は "11 Dec 19:54"（年表示なし）。両者の記述と一致。

### TOP1
- **shallow clone**: 原文 "Fixed `/code-review` of a branch in a shallow clone reporting changes that the branch never made"。両者とも正確。「デモ用リポジトリは `--depth` を付けずに clone」のリハーサルメモで足りる。2.1.332 にも当てはまるかは推測（両者とも推測扱いで問題なし）。
- **`/loop` の Stop**: 原文 "Fixed cloud and self-hosted sessions sometimes running an old message again after you press Stop, and Stop not ending a `/loop` that sets its own pace"。
  - **食い違い**: trend-scout は「cloud / self-hosted が対象。ローカルには関係ないと推測」、practitioner は「ローカルが対象かは読み切れない」。文法上は後半の主語が cloud / self-hosted かどうか曖昧で、practitioner の書き方のほうが原文に忠実。
  - 補強材料: scheduled-tasks.md では、ローカルの self-paced loop は「空のプロンプトで `Esc`（または待機中の `Ctrl+C`）」で止める、とある。ターミナルに "Stop" ボタンはないので、cloud / self-hosted（ボタンのある画面）の話と読むのが自然（推測）。どちらにしてもメモのみで、点は動かない。
  - **追加のリハーサルメモ（docs 原文から、2.1.346 とは別件）**: 固定間隔の `/loop 5m …` は `Esc` / `Ctrl+C` では止まらず、"cancel the … loop" と Claude に頼む必要がある。self-paced（間隔なし）は `Esc` で止まる。TOP1 の `/loop` デモの最後で止め方を間違えないよう、どちらの形で見せるかを決めておく。docs は現行版の記述で、2.1.332 で同じ挙動かは未確認（推測）。

### TOP3
- 原文 "Changed auto mode to check Claude's edits to scripts that your `PreToolUse` and `PermissionRequest` hooks run"。両者の引用は一致。`PreSkillShellCommand` は列挙されていない（trend-scout の「対象かは不明、断定しない」が正しい）。
- critic の判断: **スライドには足さず、想定問答 1 つに留める**。TOP3 の想定対象は「auto mode は社内で有効な場合のみ」で、しかも構成 1・3 にはすでに 2.1.340 / 2.1.341 / 2.1.345 の 1 行が積み上がっている。
- `cp` / `sed` の修正（原文 "Fixed `cp` and `sed` asking for permission to edit files in skill, agent, command and `--plugin-dir` folders when they only read them"）は両者とも正確。`PreSkillShellCommand` のデモで skill フォルダを `cp` / `sed` で読む手順があるなら 2.1.346 以上でリハーサル（リハーサルメモ）。
- `claude mcp get` の `[REDACTED]` は原文どおり。周知（スクリプトで値を読む人）止まり。

### 次点 VS Code
- **食い違い（軽微）**: trend-scout は "[VSCode] Fixed changes you make in VS Code's diff being dropped when you answer Yes in the terminal" と `[VSCode]` 付きで引用しているが、**原文（docs changelog、GitHub Releases とも）は `[VSCode]` なしの一般の項目**。さらに両者とも後半 "and an edit that waits for your approval being rejected when another agent finishes" を落としている。スライドに引用するなら全文で。
- その他の `[VSCode]` 行（リロード後のモード、CJK 2 文字検索、折りたたんだ許可確認のダブルクリック、同時入力時の編集消失）と Windows の MCP 同期は原文と一致。
- 「デモは 2.1.346 以上推奨」は妥当（推測の範囲）。点は 16 のまま。**2.1.346 は「chat panel を使う人が半数以上か」という実務の論点を何も変えない。**

### Dispatch 退役
- 原文と一致: 12/11、"retired for everyone"、メッセージ送信不可、Dispatch の scheduled task は手元で動かない、組織が許可すれば Settings > Desktop app からメモリ・チャット・タスク一覧をダウンロード可、private project へのコピーは Pro / Max / Ultra のみ、代替は Cowork の cloud と Projects（beta）。
- **修正すべき記述**: trend-scout の「12/11 から 30 日なら 2027-01-10 ごろ（推測）」は書かない。原文は "at least 30 days after **your** retirement notice appeared" で、起点は各ユーザーに告知が出た日。12/11 とは限らない（告知が先に出ていれば期限も早い）。周知では「告知が出てから少なくとも 30 日。早めにダウンロード」とだけ書く。
- 補足: **Team は private project へのコピーの対象外**（原文の列挙は Pro / Max / Ultra）。Team の人はダウンロードだけ、と周知に明記する。

### 既出の点
- **すべて据え置き**。2.1.346 の項目はどれもリハーサルメモ・想定問答・周知の粒度で、どの候補の 4 軸も動かさない。

---

## 4. TOP3（18 / 17 / 16）の顔ぶれ

**今回は変えない。** 入れ替えの根拠になる新情報（VS Code の chat panel 利用率、Backlog MCP の社内許可）がどれも出ていない。

ただし次回以降の注意として、「新しさ 5 = 直近 1 か月以内」の期限が近い。
- **TOP1**（中核は 2.1.328、2026-11-19）: **12/19 を過ぎると新しさ 4 → 17**。TOP2 と同点になる。
- **TOP3**（中核は 2.1.332、2026-11-25）: **12/25 を過ぎると新しさ 4 → 15**。その時点で次点の VS Code（中核 2.1.345、12/10、16）が上に来る。
- **TOP2**（3.50 の告知は 11/11 で、すでに 1 か月超）: 現在の 5 は「デモの中核が 3.50.2（12/5）/ 3.50.3（12/10）の修正」という理由で辛うじて成り立っている。次回以降も 5 を付けるなら、その根拠をレポートに 1 行書くべき。
- TOP3 は毎回 1 行ずつ追記が積み上がり、15 分に収まるかが怪しくなっている（構成 1 の sandbox の 1 枚に 3 項目、構成 3 に 2 項目）。今回の 2.1.346 分は想定問答に回し、スライドの追記は凍結を推奨する。

---

## 取得できなかった URL
- https://dart.dev/tools/linter-rules/unnecessary_this_alias （ENOTFOUND。lint の所属セット・追加された版を確認できず。dart.dev をネットワーク許可に入れる必要あり）
- Gemini agent の一次情報（workspace.google.com / blog.google）は、trend-scout・practitioner とも ENOTFOUND だったので、critic は再試行していない

## 一部だけ確認したもの
- dart-lang/sdk の CHANGELOG と releases_linux.json、docs changelog は WebFetch の先頭 100,000 文字の範囲（対象の節はすべてこの範囲内）。WebFetch の要約経由なので、スライドに載せる行は原文で再確認する
- 118.1.beta / 118.0.dev の CHANGELOG に記載があることは確認したが、beta SDK 上で実際に `this` 昇格と lint が動くかは未検証
- dart-lang/sdk の tags 一覧は 1 ページ分（235.0.dev〜227.0.dev）だけ
