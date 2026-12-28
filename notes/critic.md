# critic 判定メモ 2026-12-28（JST）

- 対象: notes/trend-scout.md、notes/practitioner.md（どちらも新規候補 0 件）
- 突き合わせ: CLAUDE.md、backlog.md、reports/2026-12-25.md
- 照合した原文: 下の各項目の URL（今回 WebFetch / WebSearch で確認したもの）

## 結論（要約）

| 論点 | 判定 |
|---|---|
| (1) 「新規なし」 | **妥当**。critic の抜き取り確認でも 12/25 以降の一次情報の動きはなかった |
| (2a) npm dist-tags `stable: 2.1.352` | **値は一致、使い方は条件付き**。stable チャネルは「約 1 週間遅れで動く」チャネルなので、「デモ版を 2.1.352 に固定する理由」には使えない。backlog のリハーサルメモ 1 行まで。スライドには載せない |
| (2b) Gemini agent の Business 提供 | **条件付きで 1 行追記可**。12/22 メモとほぼ重複。新しいのは「新規顧客 12/11〜」「Business Starter / Standard / Plus」の 2 点だけで、検索スニペットのみ。「検索スニペットのみ、本文未読」と明記するなら追記してよい。点は動かさない |
| (2c-1) Workspace 12/18 週次まとめ（Antigravity / Gemini Helium） | **候補にも周知にもしない**。調査メモに 1 行残すだけ |
| (2c-2) Copilot code review の 12/30 請求変更・1/14 effort 変更 | **勉強会の候補にはしない。12/30 の請求変更だけは「人間への確認」に条件付きの 1 行を入れてよい**。1/14 の effort 変更は critic の検索では裏付けが見つからず、載せない |
| (3) TOP3（17 / 16 / 16） | **妥当。12/28 の時点で期限による点の変化はない**。次に点が変わるのは 1/5（TOP1 → 16） |

---

## (1) 「新規なし」の判断 — 妥当

critic が今回取得して確認した結果（2 人の報告と一致）:
- Claude Code: Latest は v2.1.358（24 Dec）。その次は v2.1.357（23 Dec）、v2.1.356（22 Dec）。それより新しい版はない。
  - https://github.com/anthropics/claude-code/releases
- claude.com/changelog: 最新は Dec 22, 2026 の「Projects can now message each other」。それ以降の項目はない。
  - https://claude.com/changelog
- Flutter: stable 3.50.4（2026-12-21T22:22Z）、beta 3.52.0-0.2.pre（2026-12-19）。
  - https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json
- gh: v2.108.0（16 Dec 2026）が最新。
  - https://github.com/cli/cli/releases

見落としの可能性（推測）:
- Xcode / Android Studio は今回も誰も見ていない。年末なので判断は変わらないと見る（前回と同じ）。
- workspaceupdates.googleblog.com と github.blog は critic の環境でも ENOTFOUND だった。セッションのネットワーク許可の外にあると見られる。Google Workspace 系と GitHub 公式ブログの一次情報は、この 3 週間ずっと確かめられていない。社内の公式 AI（Gemini）に直結する保留候補があるので、**この 2 ホストの許可を人間に依頼することを強く勧める**（運用上の提案）。

## (2) 既出の更新

### (2a) npm dist-tags → TOP2 — 値は一致、使い方は条件付き

- 原文（registry の先頭部分）: `{"stable":"2.1.352","latest":"2.1.358","next":"2.1.358"}`。practitioner の報告と一致する。`time` 欄は critic の取得範囲にも入っておらず、stable がいつ 2.1.352 になったかは未確認のまま。
  - https://registry.npmjs.org/@anthropic-ai/claude-code
- **ただし「なぜこの版か」の説明に使うのは不可**。公式 docs の setup ページの記載は次のとおり:
  - `"stable"`: "use a version that is typically about one week old, skipping releases with major regressions"
  - "If you choose the stable channel, a native installation can move down to a version that's older than yours."
  - "A newly launched model can require a Claude Code version newer than the stable channel serves."
  - https://code.claude.com/docs/en/setup
  - つまり stable は動くチャネルで、今 2.1.352 なのはたまたま。発表日（早くても 1/5 以降）には別の版になっている可能性が高い（推測）。TOP2 を 2.1.352 に固定した本当の理由は、誰も始めていない `/loop` が勝手に動く不具合の修正（2.1.352）と、2.1.354 からの既定 Opus 5.6 を避けること。npm の stable タグとは関係がない。スライドに「stable チャネルの版だから」と書くと、発表日には事実と違っている恐れがある。
- 使ってよい範囲（リハーサルメモ）:
  - 固定のやり方は docs どおり `curl -fsSL https://claude.ai/install.sh | bash -s 2.1.352` と `DISABLE_AUTOUPDATER=1` で行う（`claude update` まで止めたいなら `DISABLE_UPDATES`）。`autoUpdatesChannel: "stable"` だけに頼らない。stable はいずれ 2.1.352 より上に動く。
  - Homebrew の `claude-code` cask は stable を追う。今入れると 2.1.352 になる可能性があるが、これも動くので固定の手段にしない。
  - npm の dist-tag `stable` とネイティブインストーラーの stable チャネルが同じ版を指しているかは確かめていない（推測では同じ）。
- 点は動かない。backlog 案: `12/28: npm dist-tag stable=2.1.352（latest 2.1.358）。stable は約 1 週間遅れで動くので固定の理由にしない。固定は install.sh に版を指定 + DISABLE_AUTOUPDATER。16 据え置き`

### (2b) Gemini agent の Workspace Business 提供 — 条件付きで 1 行追記可

- 12/22 の backlog メモに「Business の既存顧客に 12/16 から管理者 opt-in で順次（二次情報のみ）」がもう載っている。今回の practitioner の報告で新しいのは次の 2 点だけ:
  - 新規の Business 顧客には 12/11 から順次
  - 対象は Business Starter / Standard / Plus
- 本文は critic の環境でも ENOTFOUND で読めなかった。ホストは公式（workspaceupdates）だが、本文を読んでいない以上、**扱いは二次情報と同じ**（CLAUDE.md の根拠ルール）。
  - https://workspaceupdates.googleblog.com/2026/12/bringing-gemini-agent-and-new-admin-controls-to-Google-Workspace-Business-plans.html （取得失敗）
- 判定: 追記するなら「検索スニペットのみ、本文未読」を明記した 1 行にする。「対象エディションは不明」という既存の記述は消さず、「スニペットでは Business Starter / Standard / Plus」と並べて書く。点（13）は動かさない。
- 社内テナントの状態を確かめるだけで評価が 15〜16 に上がる候補（12/18 メモ）。一次情報を待つより、管理者に「Gemini agent の opt-in 画面が管理コンソールに出ているか」を聞く方が早い（提案）。

### (2c-1) Workspace 12/18 週次まとめ（Antigravity / Gemini Helium） — 候補にも周知にもしない

- 理由:
  1. 根拠は検索の要約だけで、本文は ENOTFOUND。CLAUDE.md のルールでは減点の対象になり、点を付けられる材料がない。
  2. 12/18 の話で、今回の対象期間（12/25〜12/28）の外にある。
  3. Antigravity は 11/24 に「Gemini CLI → Antigravity CLI 移行」を却下している。「Workspace アカウントで使える」が開発者向けの使い方を変える話なのか分からない。分からないまま出すと、却下した話の焼き直しになる恐れがある。
  4. 「Gemini Helium」が何なのか（モデル名なのか機能名なのか）は、要約からは分からない。
- 扱い: レポートの調査メモに 1 行（「一次情報が読めたら、保留『Gemini agent と minis』と一緒に確認する」）。backlog には足さない。

### (2c-2) GitHub Copilot code review の変更 — 勉強会の候補にはしない。12/30 は条件付きで確認 1 行

- 12/30 の請求変更: critic の検索で、github.blog の changelog に「Copilot code review billing will default to the organization」（URL の日付は 2026-11-25）が見つかった。検索の要約によると、請求方法を選んでいない Copilot Business / Enterprise の org では、12/30 から利用者のレビュー代が org に請求される。12/30 より前に Member を選べば今のまま。本文は ENOTFOUND で読めていない。
  - https://github.blog/changelog/2026-11-25-copilot-code-review-billing-will-default-to-the-organization （タイトルと URL は検索結果で確認、本文未取得）
  - 告知は 11/25 で、1 か月以上前のもの。新しいネタではない。
- 1/14 の「既定の effort が Adaptive に」: critic の検索では裏付けが見つからなかった。見つかったのは、9/28 に既定が Lite から Balanced に変わったという 8 月の告知だけ。**未確認なので、どこにも載せない**。
- 判定:
  - 勉強会ネタとしては却下相当。社内は Claude 中心で、過去テーマ「Copilot から Claude への乗り換え」とも重なる。15 分にならない。
  - ただし 12/30 は今回のレポートの 2 日後。社内の GitHub org で Copilot Business / Enterprise の契約が残っていれば、org 側に請求が増える可能性がある（推測）。「人間への確認」に条件付きで 1 行入れるのは妥当: 「社内 org に Copilot の契約が残っていれば、12/30 より前に code review の請求先の設定を確認（本文未読、検索要約ベース）」。周知の文面までは作らない。

## (3) TOP3 の点と順位（12/28 時点） — 妥当、期限による変化なし

| 順位 | 候補 | 今回 | 次の期限 |
|---|---|---|---|
| 1 | Flutter 3.50 移行 | 17（5/4/4/4） | 1/5 の回から新しさ 4 → 16（12/25 に確定済み） |
| 2 | `/code-review` + `/loop` | 16（4/4/3/5） | 1/19 の回から 15（「中核から 2 か月で 3」の提案。未確定） |
| 3 | VS Code ターミナル読み取り + Fix / Resolve | 16（5/3/4/4） | 1/11 の回から新しさ 4 → 15（根拠を 2.1.345 に置いた場合） |
| 次点 | 許可確認との付き合い方 | 15 | 1/25 の回から 14（同じ提案を採った場合） |

- 12/28 で期限が来る候補はない。12/25 から 12/28 の間に、点の根拠になる一次情報（新しい版や告知）も出ていない。
- 2 位と 3 位はどちらも 16。順位は 12/25 のままでよい。理由はデモ映え（5 対 4）で、12/25 の「人間への確認 2」で出した同点ルール案（実務 → デモ映え）とも合う（実務はどちらも 4 と 3 で、TOP2 が上）。
- 他の保留候補にも、12/28 で期限が来るものはない（Gemini agent・Explore は 1/9 ごろまで新しさ 5、推測による計算）。
- 前回からの持ち越しで、日付が迫っているもの（点ではなく周知）:
  - advisor 終了は 2027-01-05 UTC。周知の文案は reports/2026-12-23.md。年末年始を挟むので、今回のレポートでも確認事項の先頭近くに残すべき。
  - runner-images #15552 と #15557 は 2027-01-04 開始予定。次点「ランナーイメージ」を出すかどうかの返事は、1/4 より前にほしい。

## 取得状況・注意

- 今回取得した URL:
  - https://registry.npmjs.org/@anthropic-ai/claude-code （先頭 10 万字。dist-tags は取得済み、`time` 欄は未取得）
  - https://code.claude.com/docs/en/setup
  - https://github.com/anthropics/claude-code/releases
  - https://claude.com/changelog
  - https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json （先頭 10 万字）
  - https://github.com/cli/cli/releases
- 取得できなかった URL（ENOTFOUND）:
  - https://workspaceupdates.googleblog.com/2026/12/bringing-gemini-agent-and-new-admin-controls-to-Google-Workspace-Business-plans.html
  - https://github.blog/changelog/
  - このホストを読むには、セッションのネットワーク設定で workspaceupdates.googleblog.com と github.blog を許可する必要がある
- 検索結果のタイトルだけで使ったもの: https://github.blog/changelog/2026-11-25-copilot-code-review-billing-will-default-to-the-organization
- https://github.com/flutter/flutter/releases は古いスナップショット（3.19 beta が最新と表示）しか返さなかった。判定には使っていない。
- WebFetch は要約を返すので、引用はその要約を通したもの。
- 今回も、ツールを呼ぶたびに PostToolUse フックのエラー（`wf-collector.py` が見つからない、`base64: invalid input`）が出た。判定には影響していない。
