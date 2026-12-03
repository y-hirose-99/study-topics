# 勉強会ネタ backlog

リードが毎回更新する。人間は「フィードバック」欄に自由に追記してよい（次回以降の採点に反映される）。

## 候補（未採用）
| 追加日 | タイトル | スコア | 状態 | メモ |
|---|---|---|---|---|
| 2026-11-23 | `/code-review` 重要度ラベル + `--fix` でセルフレビュー定着（+ `/loop` で CI 見張り） | 18 | TOP1（11/24〜12/2 も TOP1） | reports/2026-11-24.md。Flutter デモ・Copilot 比較は避ける。デモは 2.1.332 推奨。11/26: 用語「routine」→「cloud scheduled task」に合わせる。VS Code で `/rewind` すると `/loop` が止まる点に注意。11/27: 2.1.330 で `/loop`・セッション内タスクの上限 7→30 日を 1 行補足（セッション継続中のみ、cloud scheduled task と混同しない、「終了時に通知」と断定しない）。12/1: 2.1.333 の changelog は「ローカル `/code-review` が default branch ルートの REVIEW.md に従う」だが docs 2 ページは「読まない」のまま。デモ版を 2.1.332 固定（REVIEW.md 不使用）か 2.1.333 以上で再リハーサルかに固定。構成 1 パート目「ローカル版とマネージド版の違い」は書き直し。19 点案は不採用。12/2: 2.1.334 でフォルダ単位の REVIEW.md（"folders above a committed change"）にも対応、docs は依然「読まない」。デモは 2.1.332 固定・REVIEW.md 不使用を推奨、発表では「ルールは CLAUDE.md」の 1 行で済ませる |
| 2026-11-23 | Claude Code の許可確認との付き合い方（deny 設定 + `PreSkillShellCommand` hook） | 16 | TOP3（11/26 に次点から再浮上、11/27・11/30 据え置き） | reports/2026-11-26.md。11/26 に 2.1.332 の `PreSkillShellCommand` と `/permissions` 改善を統合（15→16）。auto mode は社内で有効な場合のみ。MCP skill の防御として紹介しない。「以前は止められなかった」と言わない（`disableSkillShellExecution` があった）。12/1: 2.1.333 の `--allowedTools` / `--tools` 複数値で起動停止（"some lists"、どの書き方かは断定しない）を 1 行追加。新 Projects の cloud スレッドには permission rules / hooks が効かない点を混同させない。12/2: 2.1.334 で `Cd(...)` deny の誤警告修正（#104546）、デモの誤ルール例に `Cd(...)` を使わない |
| 2026-11-24 | VS Code 拡張「Fix with Claude Code」「Resolve Merge Conflicts」 | 16 | 次点（11/25 に TOP2 → TOP3、11/26 に同点比較で次点） | 2.1.330/2.1.331。2.1.331 の「Add Cell to Chat」も補足可。Copilot 比較表は作らない、Flutter 以外のリポジトリでデモ。12/2: 2.1.334 で「Review Session Changes」、返答内 Mermaid 表示、キュー中メッセージ編集（new look のみ、既定かは不明）。スライド 1 枚まで |
| 2026-11-24 | `gh event listen` で PR レビュー・CI 完了をポーリングなしで待つ | 14 | 保留 | gh v2.105.0（GitHub Releases 上は 11/18）、preview・ウェイトリスト制。通過していれば 16 点相当。v2.106.0（11/25）でも preview のまま |
| 2026-11-25 | Flutter 3.50 に上げるときに踏むもの（material_ui / cupertino_ui 移行 + 3.50.1 の Android ビルド修正） | 17 | TOP2（11/26〜12/3 も TOP2） | reports/2026-11-25.md。3.51 beta は中身なし（11/26 確認）。3.50 は 11/11 告知（タグ 11/9）。「今は警告のみ」と煽らない。CocoaPods は同じ枠に入れない。社内の Flutter バージョンと共通パッケージの有無を確認。12/3: 公式 breaking-changes の「Apps that use gen-l10n」節に `AppLocalizations.localizationsDelegates` で非英語ロケールが実行時に失敗とある（#191072、stable 修正 #197319 は candidate のみ、3.50.2 未リリース）。デモは 3.50.1 固定・ja/en サンプルで ja 失敗→回避策(1) delegate 手組みで直す。落とし穴 3 つ目を gen-l10n に、Android 修正 2 件は「3.50.0 は使わない」1 行に。「クラッシュ」と言わない、lint 黙らせ(2)だけで済ませない。3.50.2 が出たら構成を再決定 |
| 2026-11-25 | GitHub Actions ランナーイメージの 11 月の変更と `-latest` ラベルの棚卸し | 15 | 次点・条件付き | runner-images #14748/#15397/#15315/#15253。Go 削除は「11/18 以降」、Java 25 既定は要確認。社内 CI が Actions なら 16。11/26: #15373（VS 2027、VS 2026 ラベル非推奨化 12/1〜）は記述が自己矛盾、点は据え置き。11/27: #15368 は起票者が自分で改題・Close（メンテナ対応なし）、追跡終了。11/30: #15315/#15314（D: が ReFS、Arm64 workspace が D:）は「11/30 展開開始・2〜3 日」で「11/30 から適用」ではない。#15314 は本文の対象と矛盾、タイトルの範囲だけ書く。12/1: #15373 の VS 2026 ラベル非推奨化が 12/1 開始、削除日なし |
| 2026-11-25 | Backlog MCP Server を Claude に繋ぐ最小構成と toolset の絞り方 | 16 | 保留（社内許可待ち） | 初版 2025-04-21 で新しさ 1。新ネタが少ない回の予備。API キー発行・外部 MCP 利用の社内許可を確認。CVE 番号は NVD/GHSA で要確認。v0.23.4（11/18）は依存更新のみ、skills 非対応。12/1: v0.24.0（11/30、PR #303）で `update_document` / `update_document_content`（本文丸ごと置換）。スペースの document update API 有効化方法は未確認。内訳 1/5/4/4 維持。12/3: v0.24.1（12/2、PR #304/#305、commit 5d474ca）で `get_issue_context`（課題+最新コメント 5+関連課題最大 10+出典、読み取り専用）が issue toolset に既定で入った（Releases の "opt-in" は PR タイトル由来、README 未掲載）。3/5/4/4 = 16。issue toolset には書き込み系も含み read-only モードなし → 書き込み抑止はクライアント側 deny で（MCP deny 書式は未確認）。API キー・外部 MCP の社内許可が取れれば TOP3 入れ替え候補 |
| 2026-11-26 | Claude Code「Skills over MCP」（public beta、2.1.332） | 14 | 保留 | Team 組織は Owner が有効化するまで OFF、社内 MCP が skills を返すか未確認。モデル要件・feature flag fetching あり。docs「2.1.331 以上」は誤りの可能性、2.1.332 以上で統一。デモ候補 olaservo/skills-over-mcp-demo が動けば 15。`PreSkillShellCommand` と結び付けない。11/27: GitHub MCP Server v2.2.0（11/16）が skills に opt-in 対応（サーバー `--features=skills` とクライアント `MCP_SKILLS=true` の両方が必要、Claude Code 言及なし、server instructions が置き換わる副作用）。Claude Code で `github:<skill>` が出ればリハーサル確認後 16 程度（推測）。11/30: v2.3.0 に skills の変更なし |
| 2026-11-27 | Claude の Computer use（Team / Enterprise 向け beta、11/20） | 13 | 保留 | support.claude.com リリースノート。既定 OFF・Owner のみ有効化・Team は全員に適用・サンドボックスなし・Claude Code 非対応・macOS 14+ / Windows。Owner が有効化すれば 16 相当（推測）。Monthly recap（Team 対象外）や artifact アプリ化と束ねない。11/30: 「Send files to connected apps」（beta、11/24、Team は Owner 有効化が必要）も Owner 確認時にまとめて聞く。12/1: Owner 確認時に新 Projects（12/9 既定 ON）もまとめて聞く |
| 2026-11-30 | Dependabot のアラート棚卸しを Claude に手伝わせる（GitHub MCP Server v2.3.0 `update_dependabot_alert`） | 14 | 保留 | 11/24 公開、PR #3887。`dependabot` toolset は opt-in、classic は `security_events` / fine-grained は Dependabot alerts write。ローカルの read-only は `--read-only`（`X-MCP-Readonly` はリモート用）。lockfile だけで dismiss させない（判断は人、Claude は根拠集めと下書き）。Backlog MCP の toolset 話と重複するのでどちらかに寄せる。Dependabot alerts 有効 + ローカルでリハーサル通過 + 前提を 2 つに絞れば 17 相当（推測）。docs.github.com 未取得 |
| 2026-12-01 | Claude の新しい Projects（beta）: 1 つの会話から並列スレッドに仕事を配る | 13 | 保留 | 11/30 に Team / Enterprise へ拡大（Pro / Max は 9/17〜）。対象 Team 組織で 12/9 から順次既定 ON、Owner が「Keep disabled」で停止可。Owner が Cloud sessions → Chat and Cowork unified → Project coordinator の順で ON が必要。cloud スレッドは CLAUDE.md は読むが permission rules / hooks は読まない。CLI・VS Code 不可、github.com のみ + Claude GitHub App。Owner 有効化 + Cloud sessions ON + リハーサル通過で 16 相当（推測）。「12/9 に一斉 ON」「新製品」と言わない |
| 2026-12-02 | Claude Code の cloud scheduled task で「一度だけ」「cron」「PR / Issue 起点」の無人ジョブを作る | 13 | 保留 | 2.1.334（12/1）で作成ダイアログに One-time / Custom(cron)、一覧で失敗・未実行・入力待ちの表示。機能自体は既存で「新機能」と言わない。routines.md は Custom を「作成後に編集で選ぶ」のまま（changelog と食い違い）。research preview、Team は Owner の Scheduled tasks トグル + Cloud sessions + GitHub App が必要。5 フィールド cron は UTC、1 時間未満不可。トグル ON 確認 + 注意点 3 つに絞れば 15。`/loop`（TOP1）とは比較表 1 回、Projects とは束ねない |
| 2026-12-02 | Flutter アプリの SwiftPM 移行（実務手順）※旧「CocoaPods trunk read-only（12/2）と Flutter の SwiftPM 対応」（11/23 追加、14 点）を組み直し | 13 | 保留 | flutter_tools stable に「The following plugins do not support Swift Package Manager for …」警告あり（どのコマンドで出るかは未確認、「ビルド時に自動で出る」と言わない）。デモの見せ場は Podfile を外すよう勧めるメッセージ（Podfile が残った古いアプリ）。落とし穴: 最低 OS 変更後は `flutter build ios --config-only`（flutter/flutter#162196）。flutterfire #18315 は invalid クローズで例に使わない。docs 原文は "In general, don't do this."。CocoaPods read-only は 12/2 予定だが切替は未確認。社内 iOS がまだ CocoaPods なら 15 程度（推測）、SwiftPM 化済みなら却下。TOP2 と同じ回なら後に置く。12/3: Specs master に 12/2 付け `[Add]` あり、read-only 切替は未確認のまま |

## 採用済み（実際に発表した / 予定）
| 日付 | タイトル | 発表者 |
|---|---|---|

## 却下
| 日付 | タイトル | 理由 |
|---|---|---|
| 2026-11-23 | Vite+ 安定版 / Vinext 1.0 | 対象期間外（9/28）、本番非推奨、帰属誤りの可能性、Web 限定 |
| 2026-11-23 | Claude Code `/usage` 改善と idle compaction | 中身が薄くデモ不安定、fast mode 終了（11/30）で陳腐化 |
| 2026-11-24 | Gemini CLI → Antigravity CLI 移行と 11 月更新 | 移行告知は 2026-05-19 で古い。本文未確認、Gemini CLI は開発継続中で軸が定まらない（11/23 保留から却下） |
| 2026-11-24 | Gemini の Gem → skills 移行と skills 共有 | 一次情報本文未取得、当初英語のみ、移行時期の情報が矛盾。日本語対応・日程確認後に再評価可 |
| 2026-11-25 | Flutter 3.50.1 hotfix 単独枠 | 単独では薄い。「Flutter 3.50 に上げるときに踏むもの」に統合 |
| 2026-11-25 | Dart package skills（`dart run skills@ get`） | 新しさ不足（最新 10/16）、社内依存パッケージの skills 同梱が未確認でデモ不成立の恐れ。同梱が増えたら再評価可 |
| 2026-11-25 | Firebase CLI v15.37.0 / Crashlytics MCP | 中核の使い方が検索要約のみ、新要素は filterExpression のみ。firebase.google.com が読め、社内の Crashlytics 利用が確認できれば出し直し可 |
| 2026-11-26 | gh v2.106.0（脆弱性 7 件修正、`gh auth logout` のトークン失効） | 単独では 15 分にならない。深刻度・`GH_TOKEN` の扱いが未記載でデモは危険。勉強会とは別に即時周知を推奨 |
| 2026-11-27 | Vite v8.4.0（`server.fs.strict: 'extended'` ほか） | 既定 `true` で既に制限済みで強化幅が小さい、後続修正 PR #24206 で挙動未確定、前提説明が重い、Web 限定。社内 Web が Vite 8 なら「8.4 へ上げるときの確認点」として出し直し可（14 程度） |
| 2026-11-30 | Next.js v16.5.0-rc.0 | RC（pre-release）、docs 未確認、Web 限定で社内利用不明。stable が出て社内で使っていれば再評価。12/3: v16.5.0 stable（12/2）を再評価したが却下のまま（社内利用未確認・軸なし、参考 2/2/3/3=10） |
| 2026-11-30 | Claude「Send files to connected apps」（beta） | 根拠がリリースノート 1 行のみ、Team は Owner 有効化が必要。Computer use 保留枠の Owner 確認事項に統合 |
| 2026-12-03 | flutter_tools #197400（git remote URL の認証情報保持、3.50） | 勉強会ネタにならない。周知のみ（3.50.2 待ち、アドバイザリなし） |
| 2026-11-26 | claude-code-action v1.0.288（`allow_fork_prs` 既定 false） | 社内利用未確認、デモの見せ場なし。カスタム `github_token` の `pull-requests: read` 不足で private でも影響し得る点は別途確認 |

## フィードバック（人間が記入）
<!-- 例: 「AI ツール比較系はもう飽和気味」「デモありのネタが好評だった」など -->
