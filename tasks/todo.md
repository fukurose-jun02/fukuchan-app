# Cloudflare移行計画レビュー

## アプリ全体の改善調査・Issue起票（2026-10-07）

- [x] ファイル一覧、プロジェクト指示、過去のLessons、既存Issue・PRを確認する
- [ ] アプリのコード・テスト・設定・開発文書・作業ログ・画像を領域別に全件確認する
- [ ] 最新PRとローカルの差分を確認し、現行方針に合う改善候補を選ぶ
- [ ] 不具合の再現と既存テストで根拠を確認する
- [ ] 既存Issueとの重複を除き、優先度・利用者価値・受入条件を記載してfukurose-jun02/fukuchan-appへ起票する
- [ ] 起票結果と調査範囲・検証結果をReviewへ記録する

### 調査方針

使いやすさと利便性を優先し、確認できた不具合と新機能提案を区別する。生成物・依存ライブラリ・Git内部は個別レビューの対象外。実秘密値や実家計明細はIssueへ転記しない。アプリ実装や本番データは変更しない。

### Review

調査中。GitHub PR #9に家計機能分離の変更があるため、採用状態を照合して起票対象を確定する。

- [x] `docs/` の計画書と現行実装を照合する
- [x] Cloudflare・Gemini・GitHubの公式仕様で重要事項を検証する
- [x] セキュリティ、切り替え、ロールバック、運用・監視の抜けを確認する
- [x] 重要度順に指摘と改善案をまとめる

## Review

判定: 実装開始前に要修正。

主な修正事項:

1. クライアント側PINとは別に、`/chat`へサーバー側認証を設ける。
2. Pages + Worker分離案と、現行推奨のWorkers Static Assetsによる一体構成を比較し、ADRとして決定する。
3. ローカル秘密情報はgitignore済みの`.dev.vars`で扱い、`wrangler secret put`が即時デプロイを伴うことを手順へ反映する。
4. 日付注入、履歴role、Geminiモデル、REST payload/responseを正規のAPI契約として確定し、自動契約テストを追加する。
5. GitHub PagesとCloudflare側で独立した切り戻し経路を作り、LINEのリンク変更・旧URL転送も切り替え手順へ追加する。
6. 入力上限、レート制限、GitHub取得失敗時のfail-closed、タイムアウト、ログ・メトリクス・アラートを定義する。
7. 公開README、SETUP_MANUAL、CI/CD、ツールチェーン固定、旧環境の保持期間を完了条件へ加える。

## Re-review（2026-09-05）

判定: 大幅改善。ただし実装開始前に高優先の修正が残る。

解消済み:

- Workers Static Assetsによる単体構成と同一オリジン化
- 日付処理・履歴role・Geminiモデルの契約整理
- `.dev.vars`と本番Secretsの分離、`secret put`の即時デプロイ認識
- GitHub取得失敗時のfail-closed、タイムアウト、基本テスト
- LINEリンク切り替え、2週間の旧環境保持、CI/CD、文書更新範囲

実装前の必須修正:

1. PIN入力時に認証を完了できる`/auth`またはCloudflare Accessへ変更し、公開JSの`CORRECT_PIN`を削除する。
2. `workers.dev`ではzone向けWAF Rate Limiting Rulesを使わず、Workers Rate Limiting bindingまたはAccessを採用する。4桁PINに20回/分は緩すぎる。
3. ルートの旧`index.html`を切り替えまで保持し、Worker用には`public/`へコピーする。旧版をタグ・専用ブランチ等で固定し、LINEリンクを含む復旧手順を用意する。
4. `public/images/fuku-icon.png`を含む全静的アセットを移し、配信テストを追加する。
5. Worker側でraw body、history件数、各content、総文字数を制限する。

追加修正:

- GeminiキーをURL queryではなく`x-goog-api-key`ヘッダーで送る。
- `@cloudflare/vitest-pool-workers`を現行の`@cloudflare/vitest-plugin`へ更新する。
- 必須secret未設定時は503でfail-closedし、可能なら一括投入する。
- ログへPIN、Authorization、会話、ナレッジ、上流秘密情報を出さない。
- `GITHUB_REPO`のWrangler vars、Workers Logs設定、上流エラー契約とテストを明記する。
- 要件書に残るCloudflare Pages表記をWorkers Static Assetsへ統一する。

## Final re-review（2026-09-05）

判定: 前回指摘の大半は解消。以下を直した後に実装着手可。

実装前の必須修正:

1. Publicリポジトリへ実PIN・実在人物の情報を記載しない。例をプレースホルダーへ置換し、公開済みPINは移行時に必ず新しい値へローテーションする。
2. Workers Rate Limiting bindingは10秒または60秒窓しか扱えず、「5回/15分」は実装不能。4桁PINを維持するならAccessまたは状態を持つ厳密なロックアウトへ変更する。簡易bindingを使うならPINを十分に長いパスフレーズへ変更し、補助防御として位置づける。
3. 50KB上限を`Content-Length`だけに依存させず、実際に読み込んだUTF-8バイト数を検証する。ヘッダー欠落・偽装ケースをテストへ加える。
4. Secrets初回投入を4回の`wrangler secret put`にしない。`--secrets-file`を使った単一Versionのupload/deploy等へ統一し、必須secret名をWrangler設定で宣言する。
5. Workers Logs設定を現行仕様の`[observability] enabled = true`へ直し、新規Workerは既定有効である旨と、Free 3日/Paid 7日の保持期間を反映する。

実装と同時に詰める事項:

- Static Assetsの`directory`・`binding`・API向け`run_worker_first`を`wrangler.toml`に明記する。
- テスト用パッケージを現行の`@cloudflare/vitest-plugin`へ確定し、429の契約テストを追加する。
- 30日Bearerの`localStorage`保存をHttpOnly Cookieへ変更するか、TTL短縮・署名鍵ローテーションによる失効手順と残余リスクを明記する。
- GitHub/Geminiのタイムアウト応答を502/504のどちらかへ統一する。
- カットオーバー直後か2週間後か、GitHub Pages転送ページへの切替時期を3章・8章・実装計画で統一する。
- Gemini APIキーが現行のAuth keyであることをデプロイ前に確認する。
- 親リポジトリの`.gitignore`へ`/fukuchan-knowledge/`を追加し、Privateな入れ子リポジトリの誤追加を防ぐ。

### 認証方針の決定

- 4桁数字のPINを維持し、Durable Objectは導入しない。
- `/auth`にはWorkers Rate Limiting bindingで実装可能な60秒窓の制限を設ける。
- 厳密な総当たり防止にはならないことを残余リスクとして受容する。
- 公開済みのPIN値は再利用せず、移行時に別の4桁へローテーションする。

## Phase 0 Go/No-Go確認（2026-09-05）

判定: Phase 0（現行mainへのタグ付与・作業ブランチ作成）はGo。

開始前確認:

- 現在のブランチは`main`。
- ローカルの`main`と追跡中の`origin/main`は同じコミット`1a65d44`を指している。
- `pre-cloudflare-migration`タグと`cloudflare-migration`ブランチは未作成。

後続フェーズまでに残っていた文書修正（対応済み）:

- [x] `/auth`のRate Limitを`5回/60秒/IP`へ統一
- [x] 初回本番投入を`wrangler deploy --secrets-file .dev.vars`の単一操作へ統一
- [x] 転送ページへの切り替え時期を「カットオーバー直後」へ統一
- [x] 概要表に残っていた`wrangler secret put`表記（`design.md` 43行、`implementation-plan.md` 12行）を確定手順へ統一

## Phase 3 secret準備（2026-09-05）

- [x] ローカル既存資料から`GEMINI_API_KEY`と`GITHUB_TOKEN`を値非表示で`.dev.vars`へ転記
- [x] 公開済みPINと異なる新しい4桁`WORKER_PIN`を生成
- [x] 会話に露出した値を再利用せず、256-bit相当の`AUTH_TOKEN_SECRET`を新規生成
- [x] `.dev.vars`の4キー、形式、ファイル権限600、gitignoreを確認
- [x] 既存secretを含むローカル専用手順書をgitignoreへ追加
- [x] 自動テスト23件の成功を確認

## Phase 3 ローカル動作確認（2026-09-05）

状態: 完了。外部APIを含む正常系`/chat`まで確認済み。

- [x] `/health` 200
- [x] `/auth` 正しいPINで200・Cookie発行、誤ったPINで401
- [x] `/chat` Cookieなしで401
- [x] 長文で413、不正roleで413
- [x] `/`と`/images/fuku-icon.png`が200
- [x] 無効なGitHub資格情報を502でfail-closed
- [x] 新しいGitHub fine-grained PAT（対象repo限定、Contents read-only）へ更新
- [x] 新しいGemini Auth keyへ更新
- [x] ユーザーの明示承認後、PrivateナレッジをGeminiへ送信する実フローで`/chat`正常系200と応答本文の存在を確認

## 全体進捗のログ再照合（2026-09-06）

- [x] フェーズ0〜5：完了（本番手動デプロイ、カットオーバー、LINEリンク更新を含む）
- [x] フェーズ4のCI/CD自動化：ワークフロー作成・GitHub Actions Secrets登録・main pushでの実行確認まで完了
- [ ] フェーズ6：2週間の監視期間中。定期確認は設定済み、最終確認は2026-09-19予定
- [ ] フェーズ7：監視終了後に旧Cloud Run、旧Python backend、Pages workflowを削除予定

## Issue管理ルールの明文化（2026-09-10）

- [x] `AGENTS.md`に、このフォルダのIssueを`fukurose-jun02/fukuchan-app`で管理するルールを追加
- [x] `CLAUDE.md`を`AGENTS.md`へのシンボリックリンクにし、Claude Codeからも同じルールを参照可能にした
- [x] Issue操作前にリポジトリ完全名を確認する再発防止策を`tasks/lessons.md`へ記録

### Review

- アプリ開発・デプロイ・インフラ・運用監視のIssue作成先を`fukuchan-app`へ統一した。
- 同番号Issueの取り違えを防ぐため、作成だけでなく参照・更新・クローズ時の確認規則も明記した。
- 指示の実体は`AGENTS.md`に一本化し、`CLAUDE.md`から同じファイルを参照する構成にした。

## Issue #2：Cloudflare Workers CI/CD自動化（2026-09-10）

- [x] 現行のデプロイ方式・Issue要件・Cloudflare公式仕様を照合する
- [x] PRでは契約テスト、mainへのpushでは契約テスト成功後に本番デプロイするワークフローを作成する
- [x] Wranglerに本番必須シークレット名を宣言し、値をGitHubへ複製せず設定漏れを検知する
- [x] Node.jsバージョンを固定し、ローカルとCIのツールチェーンを一致させる
- [x] README・設計・実装計画を実際のCI/CD方式へ更新する
- [x] ローカルテスト、ワークフロー構文、差分、秘密情報非混入を検証する
- [x] GitHub Actions用のCloudflare認証情報を設定し、実際のワークフロー成功を確認する

### 方針

- CIでは`CLOUDFLARE_API_TOKEN`と`CLOUDFLARE_ACCOUNT_ID`だけをGitHub Actions Secretsとして使用する。
- アプリ本体の4シークレットはCloudflare Workers Secretsを正本とし、CIから値を再投入しない。
- `wrangler deploy`は既存Secretsを保持する。`[secrets].required`で4つの存在をデプロイ前に検証する。

### Review

- `npm test`：23件すべて成功。
- `npx wrangler deploy --dry-run`：設定読込・Workerバンドル・静的アセット3件の読込に成功。
- Workflow YAMLの構文解析と`git diff --check`に成功。
- PRのテストと本番デプロイを条件分岐し、PRから本番へデプロイされないことを確認した。
- [PR #4](https://github.com/fukurose-jun02/fukuchan-app/pull/4)のチェック成功後にmainへマージした。
- main pushのActions Run 2（23テスト成功、Wranglerデプロイ成功）を確認した。
- 本番Workerの`/health`がHTTP 200・`{"status":"ok"}`を返すことを確認した。
- `CLOUDFLARE_API_TOKEN`（対象アカウントのWorkers Scripts: Edit）と`CLOUDFLARE_ACCOUNT_ID`をGitHub Actions Secretsへ登録した。
- ActionsのNode.js 20非推奨警告（`actions/checkout@v4`・`actions/setup-node@v4`）は出たが、ジョブは成功。アクションのメジャー更新時に追随する。

## 旧fukuchan-knowledge Issue #1：家計簿MCP化の事前設計（2026-09-11）

- [x] 対象Issueのリポジトリ完全名と本文を確認する
- [x] 現行のふくちゃんトークと家計データ形式を確認する
- [x] 参照実装`hiroppy/mf-dashboard`の現行版と旧MCP版を比較する
- [x] Cloudflare上でのRemote MCP・認証・Worker間連携の実現性を確認する
- [x] 要件定義書を作成する
- [x] 設計書を作成する
- [x] 実装計画書を作成する
- [x] 3文書の整合性・リンク・秘密情報非混入を検証する

### 現時点の判断

- 条件付きで実現可能。
- 旧v1のstdio MCPとSQLiteを既存Workerへ直接移植する方式は採用しない。
- Money Forward MEの取得は信頼済みローカル環境、照会はCloudflare上の読み取り専用Remote MCPに分離する案を推奨する。

### Review

- `docs/issue-1-household-finance-mcp/`に要件定義書・設計書・実装計画書を作成した。
- 旧v1 MCP、現行v2構成、Cloudflare Remote MCP・D1・Service Binding、Gemini function callingの公式・一次資料を照合した。
- P0は集計データと読み取り専用5ツールに限定し、取引摘要・口座番号・書き込み操作・任意SQLを対象外にした。
- `git diff --check`、文書間リンク、見出し構成、既知のsecret形式非混入を確認した。
- 実装前に決めるブロッキング項目を5件に整理した。実装コードと外部設定はまだ変更していない。

### 要件補足：今月途中と先月同日までの比較（2026-09-11）

- [x] 自然言語の「今月と先月」の既定比較期間を同日までと決める
- [x] `period_mode=auto`、`month_to_date_same_day`、`full_month`の使い分けを文書化する
- [x] 日次集計をD1へ保存する設計へ更新する
- [x] 日次データがない場合に月次全期間で代用しない受け入れ条件を追加する

### Review（要件補足）

- 「今月の食費は先月に比べてどう？」は、当月1日〜Asia/Tokyoの当日と、先月1日〜同日（存在しない場合は先月末）を比較する。
- 現行の月次`finance.csv`だけではこの回答を保証できないため、日次集計を作れる同期経路をP0の前提にした。
- 要件定義書・設計書・実装計画書へ同じ期間ルール、D1テーブル、テスト条件を反映した。

## Issue #1 実装：フェーズ1 D1・query層PoC（2026-09-11）

- [x] `workers/finance-mcp/`のWorker雛形を作成する
- [x] 日次・月次・カテゴリ・資産のD1スキーマを作成する
- [x] 実在しないデモ家計データを作成する
- [x] activeスナップショットを読むquery層を実装する
- [x] P0の5照会関数を実装する
- [x] 同期間比較、月末丸め、stale、対象月なし、0除算、日次データ不足をテストする
- [x] `npm test`と文書・秘密情報チェックを実行する

### 作業方針

- Money Forward ME、Cloudflare本番D1、OAuth、Geminiへの接続はフェーズ1では行わない。
- query層はD1の読み取り専用SQLだけを発行し、INSERT・UPDATE・DELETE・任意SQLを持たせない。
- デモデータとテスト値は実在の家計情報を使わない。

### Review（フェーズ1）

- Worker雛形、D1スキーマ、架空データ、query層、テストを追加した。
- `npm test`：35件すべて成功（既存23件、finance query 12件）。
- `wrangler d1 execute --local`：スキーマ・架空データ投入と日次カテゴリSELECTに成功。
- `wrangler deploy --dry-run`：WorkerバンドルとD1バインディングの読込に成功。
- 本番D1、Money Forward ME、OAuth、Gemini、Service Bindingは変更していない。
- フェーズ0の実データ関連ブロッキング項目は未決定のため、フェーズ2以降の着手条件として残す。
- 対象リポジトリは`fukurose-jun02/fukuchan-app`と確認した。`gh` CLIが未導入のため、実装用GitHub Issueの作成は保留した。
- `AGENTS.md`へ開発文章の必読・状況変化時の自動更新ルールを追加し、`tasks/lessons.md`にも記録した。

## Issue #1 実装：フェーズ2 Remote MCP＋GitHub OAuth（2026-09-11）

状態: ローカル実装完了（実クライアント接続・本番設定待ち）

- [x] GitHub OAuthと「Geminiへ集計結果のみ送信」の方針を確定する
- [x] 公式MCP SDK v2・Cloudflare OAuth ProviderのAPIと制約を確認する
- [x] `POST /mcp`のstateless Streamable HTTPハンドラを実装する
- [x] P0の5ツールをquery層へ接続する
- [x] ツール入力スキーマ、JSON出力、エラー契約を実装する
- [x] GitHub OAuth認可画面・callback・token endpointを実装する
- [x] OAuth許可ユーザー制限とfail-closedを実装する
- [x] ローカル契約テスト（未認証、認証済み、tools/list、tools/call、エラー）を追加する
- [x] WranglerのOAuth KV・Secrets設定項目と本番URL設定手順を追記する
- [x] `npm test`、Worker dry-run、差分・秘密情報チェックを実行する
- [ ] MCP Inspectorと実クライアントでOAuth接続を確認する（本番URL・ユーザー承認待ち）
- [ ] finance MCPのツール評価テストをCIへ追加する

### 方針

- OAuth Providerが検証した`ctx.props`をMCP SDKへ渡し、MCP側でトークンを再実装・再保存しない。
- 金融データはツールが要求した集計結果だけを返し、ユーザー識別子・明細・認証情報を結果やログへ出さない。
- 本番のGitHub Client ID/Secret、Cookie暗号鍵、OAuth KV、許可login、D1 IDはコードへ入れない。

### Review（フェーズ2ローカル実装）

- `npm test`：48件すべて成功（既存アプリ23、finance query 12、MCP 6、OAuth 7）。
- `npx wrangler deploy --config workers/finance-mcp/wrangler.toml --dry-run`：OAuth KV、D1、Workerバンドルの読込に成功。
- ローカルWorker smoke test：`GET /health`は200、未認証`POST /mcp`は401（Bearer challenge）を確認。
- OAuth callbackのstateはKVへ10分・single-useで保存し、GitHub access tokenは保存・ログ出力しない。
- 本番設定（D1/KVの実ID、GitHub OAuth secrets、許可login、callback URL）と実クライアント接続は未実施。

## 本日の作業ログ（2026-09-11）

状態: ユーザー指示により本日はここで中断。次回この続きから再開する。

### 今日完了したこと

- Issue #1 フェーズ2のローカル実装を完了した。Remote MCP、5つの読み取り専用ツール、GitHub OAuth、許可ユーザー制限、fail-closed、契約テストを追加した。
- 開発文章（要件定義書・設計書・実装計画書）とREADME、`AGENTS.md`、この進捗ログを実装内容に合わせて更新した。
- `npm test` は48件すべて成功した。
- Worker dry-run、`/health`（200）、未認証`POST /mcp`（401）、未設定OAuth（503）、差分・リンク・秘密情報チェックを確認した。

### 次回に残っていること

- 本番D1/KVの実ID、GitHub OAuth App（Client ID/Secret・callback URL・許可login）、必要なSecretsとOrigin設定を確定する（まだ本番変更・本番デプロイはしていない）。
- MCP Inspectorまたは実クライアントでOAuth接続と5ツールの実応答を確認し、finance MCPの評価テストをCIへ追加する。
- その後、実装計画書に沿ってService BindingとGemini function callingを実装する。Geminiへ渡すのは集計値・期間・鮮度・as-ofに限定する。
- `gh` CLIが未導入のため保留中の実装用Issueを、対象リポジトリ`fukurose-jun02/fukuchan-app`へ作成する。
- `npm install`時に表示された依存関係のhigh severity警告は、実装再開後に影響範囲を確認する（自動修正は行わない）。

### 次回の開始手順

1. `requirements.md`、`design.md`、`implementation-plan.md`を先に読み直す。
2. このログと実装計画書の未完了チェック項目、本番設定の有無を突き合わせる。
3. ユーザー承認が必要な外部設定を確認してから、Inspector接続へ進む。

## 再開計画：フェーズ3ローカル統合（2026-09-11）

- [x] 現行`/chat`のGeminiリクエスト・レスポンス契約とテストを再確認する
- [x] finance Workerの内部RPC（Service Binding相当）契約を設計する
- [x] `fukuchan-app`側へ家計ツールのfunction declarationとallowlist検証を追加する
- [x] Geminiのfunction call → finance Worker → function responseの往復を実装する
- [x] 家計以外の質問、ツール不正引数、MCP障害、staleデータの回帰テストを追加する
- [x] 要件定義書・設計書・実装計画書と`tasks/todo.md`の状態を更新する
- [x] `npm test`、dry-run、差分・秘密情報チェックを実行する

### 再開時の前提

- Cloudflare本番D1/KV、GitHub OAuth secrets、実クライアント接続はこの計画では変更しない。
- Geminiへ渡すのは質問に必要な集計結果・期間・鮮度・`as_of`だけとし、明細・口座番号・OAuth情報は渡さない。
- Service Bindingが未設定のローカル環境でも、既存の一般会話と安全なフォールバックを維持する。

### Review（フェーズ3ローカル統合）

- `workers/finance-mcp/src/contracts.js`を追加し、MCP・RPC・Geminiの5ツール名、引数スキーマ、RPCメソッド対応を一元化した。
- finance Workerへ`WorkerEntrypoint`の5 RPCメソッドを追加し、RPC境界でも入力を検証するようにした。
- root Workerへ`FINANCE_SERVICE` bindingと`FINANCE_TOOL_ENABLED`フラグを追加した。フラグfalseは旧CSV経路、trueかつbinding欠落は503で停止する。
- Geminiのfunction callを最大2ラウンド・1ラウンド最大5件で処理し、function responseへ同じcall idと固定エラーコードを返すようにした。
- `npm test`：57件すべて成功。root Worker・finance Workerのdry-run、`git diff --check`も成功した。
- 本番デプロイ、D1へのスキーマ・実データ投入、GitHub OAuth secrets、実クライアント接続、実データ同期は未実施。D1/KVリソース自体は後続作業で作成済み。

## 外部設定確認（2026-09-11）

状態: Wrangler認証待ちは解消済み。D1/KV作成以外の外部設定・デプロイは未実施。

- 初回確認ではローカルのWrangler認証トークンが期限切れだったが、ユーザーが対話ログインを完了し、`whoami`で対象アカウントを確認できた。
- 認証情報の値は取得・記録・表示していない。
- その後のD1/KV作成はユーザー承認を得て実施した。Secrets登録・本番設定・デプロイは引き続き承認を得てから行う。

## 外部設定確認の再開計画（2026-09-11）

- [x] 要件定義書・設計書・実装計画書を読み直し、必要な外部リソース名と設定項目を再確認する
- [x] Wranglerの認証アカウントと対象アカウントIDを読み取り確認する
- [x] D1データベースとKV namespaceを読み取り確認し、Wrangler設定のプレースホルダーとの差分を整理する
- [x] 変更・作成・デプロイを行わず、次に必要なユーザー承認事項をログへ記録する

### 確認結果

- `npx wrangler whoami`：OAuthログイン成功。対象アカウントを確認した。
- （作成前確認時点）`npx wrangler d1 list`：D1は0件。
- （作成前確認時点）`npx wrangler kv namespace list`：KV namespaceは0件。
- （作成前確認時点）`workers/finance-mcp/wrangler.toml`のD1/KV IDはゼロ値プレースホルダーだった。
- 作成前に必要だったユーザー承認を取得し、以下の作成作業を実施した。

### 作成結果（ユーザー承認後、2026-09-11）

- [x] D1 `fukuchan-finance`を作成する
- [x] KV namespace `OAUTH_KV`を作成する
- [x] 発行されたD1/KV IDを`workers/finance-mcp/wrangler.toml`へ反映する
- [x] finance Worker dry-runでD1/KVバインディングを確認する

確認内容（作成直後）:

- D1は作成済み・テーブル数0。KVは作成済み・保存データなし。
- この時点ではD1スキーマ・デモデータ、Secrets、GitHub OAuth App、Workerデプロイは未実施だった。

## リモートD1スキーマ適用（2026-09-11）

- [x] `workers/finance-mcp/schema.sql`にDROP・DELETE・UPDATEなどの既存データを破壊する命令がないことを確認する
- [x] `fukuchan-finance`へスキーマだけをリモート適用する
- [x] 適用後のテーブル一覧と件数を読み取り確認する
- [x] デモデータ、実データ、Secrets、Workerデプロイはこの作業では行わない

### Review

- `npx wrangler d1 execute fukuchan-finance --remote --file workers/finance-mcp/schema.sql`：11クエリ成功、6つのアプリ用テーブルを作成した。
- `sqlite_master`で`sync_runs`、`daily_summaries`、`monthly_summaries`、`category_daily_totals`、`category_totals`、`asset_summaries`を確認した（`_cf_KV`はCloudflare管理用テーブル）。
- 適用直後の6テーブルの行数はすべて0。デモデータ・実データはまだ投入していない状態だった。
- 検証時のUNION ALL集計はSQLiteのcompound SELECT制限で失敗したが、同じ確認をスカラーサブクエリで再実行し成功した。DBへの変更は発生していない。
- [ ] 新しいGitHub fine-grained PAT（対象repo限定、Contents read-only）へ更新
- [ ] 新しいGemini Auth keyへ更新
- [ ] 有効な資格情報で`/chat`正常系が200となることを確認

## リモートD1デモデータ投入（2026-09-11）

状態: 完了。実在しないfixtureのみを投入し、読み取り検証を行った。

- [x] `demo-data.sql`がINSERTのみで、DROP・DELETE・UPDATEを含まないことを確認する
- [x] `fukuchan-finance`へ架空デモデータをリモート投入する
- [x] 各テーブル件数と代表集計を読み取り確認する

### Review

- 投入元は`codex/issue-2-cloudflare-cicd`の`bb64747`に含まれる架空fixtureで、実在の家計情報は含まれない。
- 投入結果：`sync_runs` 1件、`daily_summaries` 22件、`monthly_summaries` 2件、`category_daily_totals` 22件、`category_totals` 4件、`asset_summaries` 3件。
- 月次集計は2026-08が収入300,000円・支出109,000円、2026-09が収入300,000円・支出148,000円として確認した（日次合計と一致）。
- 資産集計は預金1,000,000円、投資信託500,000円、負債-200,000円として確認した。
- D1スキーマ・デモデータはCloudflare上に反映済み。Secrets、GitHub OAuth App、Workerデプロイ、`FINANCE_TOOL_ENABLED=true`への切り替えは未実施。
- MCP実装一式は`codex/issue-2-cloudflare-cicd`の`bb64747`から`main`へfast-forward統合済みである。

## main統合と回帰検証（2026-09-12）

- [x] `codex/issue-2-cloudflare-cicd`を`main`へfast-forward統合する
- [x] 退避していたデモ投入ログを統合後の`tasks/todo.md`へ戻す
- [x] 統合後に全テストとroot/finance Workerのdry-runを実行する

### Review

- `main`のHEADは`cb8714f`（実装統合後の作業ログコミット）。作業ツリーはクリーン。
- `npm test`：6ファイル、57テストすべて成功。
- root Worker dry-run：`FINANCE_SERVICE`（`FinanceMcpApi` entrypoint）と機能フラグfalseを確認。
- finance Worker dry-run：リモートD1とKVバインディングを確認。
- GitHub OAuth App、finance WorkerのSecrets、本番デプロイは完了。`FINANCE_TOOL_ENABLED=true`への切り替えと実クライアント接続は未実施。

## OAuth設定準備計画（2026-09-12）

- [x] 実装・設定・作業ログの状態をCloudflare上のD1/KV・デモデータと照合する
- [x] GitHub OAuthで必要な入力（Client ID/Secret、許可login、callback URL）を整理する
- [x] finance Worker専用`.dev.vars`をgitignoreへ追加し、Secrets投入手順を分離する
- [x] finance Workerのデプロイ履歴を読み取り確認する（未デプロイを確認）
- [x] finance Worker用`.dev.vars`の存在を値非表示で確認する（3項目設定済み、権限600へ変更済み）
- [x] GitHub OAuth Appを作成する（ユーザー操作）
- [x] `GITHUB_ALLOWED_LOGIN`とcallback URLをWrangler varsへ設定する
- [x] `GITHUB_CLIENT_ID`、`GITHUB_CLIENT_SECRET`、`COOKIE_ENCRYPTION_KEY`をWorkers Secretsへ登録する（値は会話へ貼らない）
- [x] finance Workerをdry-run後に本番デプロイする
- [x] MCP InspectorでOAuth接続と5ツールを確認する（実クライアント接続は別途）

### 設定メモ

- Worker名は`fukuchan-finance-mcp`。デプロイ後に確認したcallback URLは`https://fukuchan-finance-mcp.fukuchan-app.workers.dev/github/callback`で、GitHub OAuth Appの登録値と一致させている。
- 実装がGitHubへ要求するOAuth scopeは`read:user`のみ。許可loginは推測で設定せず、ユーザーが指定したGitHub loginを使う。

## デモfixture整合性修正とroot有効化計画（2026-09-12）

- [x] `demo-data.sql`の月次・日次合計を読み取り比較し、修正値を確定する
- [x] 架空データの対象月だけをリモートD1で更新し、月次・日次・カテゴリ集計を再検証する
- [x] root Workerの`FINANCE_TOOL_ENABLED=true`をdry-runで確認する
- [x] root Workerを本番デプロイし、既存の認証・health・Service Bindingを確認する
- [x] ふくちゃんの自然文質問でfinance function callingを確認する（デモデータ・本番Worker）

## 本日の作業ログ（2026-09-12）

状態: finance WorkerのOAuth設定・本番デプロイ・MCP Inspector確認、root Workerのfinance有効化・再デプロイまで完了。実データ同期と実クライアント接続は未着手。

### 今日完了したこと

- `codex/issue-2-cloudflare-cicd`のfinance MCP実装を`main`へfast-forward統合した。
- 統合後に`npm test`（57件）、root Worker dry-run、finance Worker dry-runを実行し、すべて成功した。
- リモートD1には架空デモデータを投入済みで、active syncと代表集計を確認した。
- GitHub OAuth Appの設定、許可login、callback URL、finance Worker Secretsを設定し、finance Workerを本番デプロイした。
- 本番smoke testで`/health`=200、未認証`POST /mcp`=401、OAuthパラメータなし`/authorize`=400を確認した。Dynamic Client Registrationの疎通確認後、一時テストクライアントは削除した。
- MCP Inspectorの初回OAuthでscope省略時の`invalid_scope`、再認証時の`Invalid authorization code format`を確認した。scope既定付与と、認可コードの区切り文字と衝突しないuserId形式を実装して再デプロイした。OAuthテスト9件が成功した。
- MCP InspectorでOAuth接続後、`get_monthly_summary`、`get_category_breakdown`、`compare_months`の実応答を確認した。食費は同期間で33,000円から55,000円へ22,000円（66.7%）増加した。
- MCP Inspectorで`get_data_freshness`、`get_monthly_summary`、`get_category_breakdown`、`compare_months`、`get_asset_summary`の5ツールすべての実応答を確認した。資産は総資産1,500,000円、負債200,000円、純資産1,300,000円だった。
- デモfixtureの月次9月支出を148,000円（収支152,000円）へ修正し、リモートD1で月次・日次合計が一致することを再検証した。
- 最終合成ターンでfunctionResponseを唯一の根拠とするGemini指示を追加し、finance統合テストにその指示とモデルroleの検証を加えた。
- 修正後の`npm test`（59件）、root Worker dry-run、root Worker本番デプロイ、`/health`=200・`/auth`=200を確認した。
- 日付履歴を含む架空デモ値のGemini往復再現で、食費55,000円・先月33,000円・差額22,000円を正しく回答できることを確認した。
- 本番Workerで日付履歴付きの代表質問を1回実行し、`/auth`=200、`/chat`=200、食費55,000円（先月33,000円、差額+22,000円）と鮮度・基準日時の反映を確認した。送信対象はリモートD1の架空デモ集計値のみである。

### 次回に残っていること

- MCP InspectorでOAuth接続と5ツールの実応答を確認する（実クライアント接続は別途、確認済み）。
- デモfixtureの月次・日次集計差分（9月10,000円）を原因特定し、整合性を取る（修正・リモート検証済み）。
- root Workerを`FINANCE_TOOL_ENABLED=true`で再デプロイし、代表質問の新旧比較を行う（デモデータによる本番確認まで完了。実データでの確認は未実施）。
- 次回は手動CSVを介さないCloudflare Browser Run＋Cron Trigger方式の自動同期PoCへ進む。
- GitHubへのpush／Pull Request作成は、ユーザー確認後に行う。

## 手動CSVなしの自動同期方針検討（2026-09-12）

- [x] Macのスリープ中も動かせる同期方式が必要だと確認する
- [x] 手動CSVを前提にせず、Cloudflare定期同期を第一候補として整理する
- [x] 同期専用Worker、Cron Trigger、Browser Run / Playwright、D1 staging/activeの構成案を作る
- [ ] Browser RunでMoney Forwardのログイン・読み取りPoCを実施する
- [x] ユーザーからCloudflare SecretsへのMoney Forward認証情報保管と実ログインPoCの承認を得る
- [x] OTP・Bot対策・失敗時のstale運用を確定する（ADR-003でHITL、Bot/OTP/タイムアウト、stale維持の境界を定義。実アカウントでの認証後取得は未検証）
- [ ] 1時間ごとのCron同期を実装し、実データのGo/No-Goを判断する

## 自動同期PoC再開計画（2026-09-12）

- [x] 前回ログ・要件定義書・設計書・実装計画書と現行コードの状態を再確認する
- [x] Cloudflare自動同期案をADR-002（Proposed）として文書化する
- [x] 実データを使わないPoC範囲、Go/No-Go条件、承認ゲートを明文化する
- [x] Browser Runの非機密起動PoCを実行する
- [x] Browser Runで認証情報なしにMoney Forwardログイン画面へ到達できることを確認する
- [x] 未認証ログイン画面のフォーム構造とCAPTCHA/OTP表示の有無を確認する
- [x] Cron Triggerの`scheduled()`架空fixture呼び出しを確認するためのローカルPoCを作成する
- [x] ローカルPoCを`wrangler dev --test-scheduled`で実行確認する
- [x] Cloudflare公式仕様のBrowser Run費用・制限・Bot対策・セッション保持を確認する
- [x] Money Forward ME公式利用規約の認証情報管理・自動接続に関する記載を確認する
- [x] Money Forward側でBrowser RunのBot対策・OTP・セッション継続可否を確認する（ログイン画面からOTP要求まで確認、OTP入力・セッション永続化は未実施）
- [x] ユーザーからCloudflare SecretsへのMoney Forward認証情報保管と実ログインPoCの承認を得る
- [x] 承認後にのみPoC専用Workerを実装し、実ログイン検証を行う

### Review（2026-09-12）

- `docs/issue-1-household-finance-mcp/adr-002-automatic-sync.md`を追加した。
- ADR-002は提案状態であり、既存の「認証情報はローカルのみ」の要件や設計の採用判断を変更していない。
- Browser Runの空セッションを60秒で作成・表示確認・終了し、残存セッションがないことを確認した。Money ForwardのURL・認証情報・実データは使用していない。
- Browser Runで`https://id.moneyforward.com/sign_in`を認証情報なしで開き、origin、パス、読み込み完了状態だけを確認した。画面内容・Cookie・認証情報は保存していない。
- `workers/finance-sync/poc/`を追加し、Cron fixtureのテスト（2件）、dry-run、ローカル`/health`と`/__scheduled`呼び出しに成功した。
- Cron fixtureの応答は`Ran scheduled event`、Workerのhealthは`{"status":"ok","mode":"cron-fixture"}`だった。
- Cloudflare公式仕様で、Free/ Paidの利用枠、セッションのアイドル終了、Bot識別、料金の扱いを確認した。Money Forward側での実際のBot対策・OTP・セッション継続可否は未確認である。
- 未認証ログイン画面でメール欄・パスワード欄を確認し、CAPTCHA/OTPの表示は検出されなかった。これはログイン後の挙動を保証しない。
- Money Forward ME公式利用規約を確認した。ID・パスワードの貸与・譲渡・第三者利用を禁止し、自動入力/API接続は利用者自身の行為として責任を負う旨がある。Cloudflareへの保管可否は、技術的に可能でも規約・利用者判断が必要である。
- 次はPoC専用Workerの実装と、Money Forward側のログイン後のBot対策・OTP・セッション継続可否の確認である。実データ投入・本番Cron有効化は別途承認が必要である。

## 実ログインPoC（Cloudflare Secrets保管の承認後、2026-09-12）

- [x] ユーザーからCloudflare SecretsへのMoney Forward認証情報保管と実ログインPoCの承認を得る
- [x] PoC専用WorkerにBrowser binding、認証情報参照、保護した手動起動口を実装する
- [x] Money Forward認証情報を会話へ貼らず、ユーザー操作でCloudflare Secretsへ投入する
- [x] 実ログインPoCを1回実行し、成功・Bot対策・OTP・セッション失効の状態だけを確認する（修正後に`OTP_REQUIRED`、`/email_otp`まで到達）
- [x] PoC終了後に手動起動口を無効化し、セッション・一時データを残さない
- [x] Wranglerを4.131.1へ合わせ、公開ページだけでBrowser Run接続を再診断する
- [x] Cloudflare公式のCDP互換性切り戻しフラグでも公開ページ診断を行う
- [x] CloudflareダッシュボードObservabilityでPoC WorkerのHTTP応答とWorker outcomeを確認する（過去イベントの`/health`=200、`/poc/login`=401、集計は2 Success/0 Errors）
- [ ] 実データのD1投入・定期Cron有効化は、PoCのGo/No-Goと別途承認が完了するまで行わない

### Review

- ユーザーは`おｋ`で、Cloudflare SecretsへのMoney Forward認証情報保管と1回の実ログインPoCを承認した。
- 承認範囲はPoCに限定し、認証情報の会話・Git・ログへの出力、Geminiへの実データ送信、D1への実データ投入、本番Cron有効化、セッション永続化は含まない。
- PoC専用Workerを一時有効化して1回実行したが、認証付きリクエストはHTTP 400（本文なし）で判定未到達だった。原因調査のための追加ログイン試行は行わず、`POC_ENABLED=false`で再デプロイして実行口を無効化した。
- ユーザー承認後に安全なtailを併用して1回だけ再試行したが、同じHTTP 400（本文なし）でログイン状態を分類できなかった。Workerの実行口は再び`POC_ENABLED=false`で無効化済みである。
- Money Forwardへ接続しない`https://example.com`の公開ページ診断もHTTP 400（本文なし）となったため、資格情報の正否ではなく、WorkerからBrowser Runを起動する経路の問題が疑われる。診断用エンドポイントは削除し、Workerを無効状態で再デプロイした。
- Wranglerを4.131.1へ更新して同じ公開ページ診断を行ってもHTTP 400（本文なし）が再現した。バージョン差では解消しないため、Browser Runの利用状態・アカウント側設定またはCloudflare側の実行障害を確認する段階へ移る。
- `no_websocket_standard_binary_type`をPoC専用Workerへ一時適用してもHTTP 400（本文なし）が再現した。診断後は標準設定へ戻し、Workerを無効状態で再デプロイした。
- CloudflareダッシュボードObservabilityで`/health`=200と`/poc/login`=401（Worker outcome=`ok`）を確認した。集計は`2 Success / 0 Errors`で、HTTP 400の発生箇所は未確定のままである。Workerは無効状態を維持し、追加のBrowser Run・ログイン試行は行わない。
- `SYNC_POC_TOKEN`にANSI制御文字が混入していたため、AuthorizationヘッダーがCloudflare端でHTTP 400になっていた。トークンを64文字hexへローテーションした後、公開サイト診断はHTTP 200となり、Browser Run bindingの正常動作を確認した。
- Money Forwardログイン画面の送信ボタンセレクタを`button#submitto`優先へ修正し、実ログインPoCは`OTP_REQUIRED`（`/email_otp`）まで到達した。診断ルート削除と`POC_ENABLED=false`への復旧、`/health`=200・`/poc/login`=404を確認済みである。

## PRマージとmain統合（2026-09-13）

- [x] ローカル変更9件をコミットする（秘密情報ファイルは対象外、`npm test`69件成功を確認）
- [x] `codex/issue-1-finance-sync-poc`ブランチを作成し、`main`へ直接pushせずoriginへpushする
- [x] PR #5を作成し、CI成功・`mergeStateStatus=CLEAN`を確認する
- [x] PRを`main`へマージし、ローカル`main`を`origin/main`へ同期する

### 次回の開始地点

- OTPを安全に扱う方式を決める。
- OTP後のMoney Forward画面から必要集計を取得できるか検証する。
- Go/No-Goと別途承認が完了するまで、実データのD1投入・本番Cron有効化は行わない。

### Review

- コミット`31061f7`「fix: complete finance login poc validation」を作成し、`npm test`69件成功を確認した。秘密情報ファイルはステージしていない。
- ローカル`main`が`origin/main`より31コミット先行していたため、`main`へ直接pushせず`codex/issue-1-finance-sync-poc`ブランチを作成してpushした。
- [PR #5「Issue #1: add finance MCP and automatic sync PoC」](https://github.com/fukurose-jun02/fukuchan-app/pull/5)を作成し、CI（`test-and-deploy`）のpassと`mergeStateStatus=CLEAN`を確認してからマージした。マージコミットは`46d5a56`。
- ローカル`main`を`origin/main`へfast-forward同期し、`git status --short -uall`のクリーンを確認した。`git push --force`・秘密情報の表示・`main`への直接pushは行っていない。
- Issue #1関連の実装一式（finance MCP、自動同期PoC、ログインPoCのOTP到達まで）が`main`へ統合された。実データ取得・D1への実データ投入・本番Cron有効化は引き続き未実施。次はOTP以降の認証フローと同期処理の設計。

## 次フェーズ：OTP/Human in the Loopと認証後集計取得（2026-09-14）

### 計画

- [x] 現行PoC・ADR・要件・実装計画と、Cloudflare Browser Runの現行Live View/Human in the Loop仕様を照合する
- [x] OTPをWorker API・KV・ログ・LLMへ渡さない認証フローをADRとして確定する
- [x] OTP要求、Live View handoff、認証後画面、集計取得、セッション破棄の契約をローカルfixtureで固定する
- [x] PoC専用Workerへ構造化handoffとCLI Live Viewフォールバックを実装する（実行時の`getLiveView`失敗を確認し、CLI経路を追加）
- [x] 実ブラウザで認証済みMoney Forward MEへ入り、実データの値を保存せず認証後画面の構造とセレクタを観測する
- [x] 観測済みセレクタから日付・金額・カテゴリ・件数だけを集計する抽出アダプタをWorkerへ接続する
- [x] 認証後に取得する値を集計値・件数・基準日時だけに限定し、明細・Cookie・Storage State・画面本文を保存しない境界実装を追加する
- [x] 認証後集計取得のセレクタ変更・未ログイン・OTP再要求・Bot対策・タイムアウトをfixtureテストする
- [ ] ユーザーの別途承認後に限り、実アカウントで1回だけHITLログイン後の集計取得を検証する
- [ ] 実データのD1投入・本番Cron有効化・継続セッション保存はGo判定と別途承認まで行わない

### 実装前の不変条件

- OTPはLive View上で管理者が直接入力し、WorkerのHTTP body、Secrets、KV、ログ、LLMへ渡さない。
- Browser RunのLive View URL、セッションID、handoff状態は短時間・最小権限で扱い、録画を有効化しない。
- 認証後に返すのは検証済みの集計値・件数・`as_of`・粗い状態コードだけとし、Cookie、Storage State、画面本文、取引摘要、口座番号を返さない。
- 集計取得に失敗した場合は新しいactiveを作らず、直前のactiveをstaleとして維持する。
- OTPが毎回必要、Live Viewを安全に運用できない、または集計画面が安定しない場合は、Cloudflare自動同期をNo-Goとしてローカル同期または手動CSVへ戻す。

### Review

- Cloudflare公式仕様では、Browser RunのLive View/Human in the Loopで認証やMFAを人へ委譲でき、Playwrightセッションは再接続できる。一方、非アクティブ保持は最大10分で、Browser RunはBotとして識別される。
- 実アカウント試行は行ったが、OTP入力、認証後画面の取得、実データ取得、D1投入、本番Cron有効化は行っていない。
- [ADR-003](../docs/issue-1-household-finance-mcp/adr-003-otp-and-authenticated-session.md)を追加し、OTPを独自APIで受け取らず、Live View/Human in the Loop上で管理者が直接入力する方針を提案した。
- `workers/finance-sync/login-poc/src/workflow.js`と契約テストを追加し、Live View URLのorigin検証、handoffの10分上限、OTP/Bot優先判定、集計値だけの正規化、機密フィールド拒否を固定した。
- `npm test`：10ファイル・85テストすべて成功。`git diff --check`と既知のsecret形式チェックも成功した。
- 実ブラウザでMoney Forward IDのアカウント選択後にMoney Forward ME本体へ入り、`/`と`/cf`の構造を値非表示で観測した。取得処理・実データ同期・D1投入・本番Cron・セッション永続化は未実施のままとした。
- `workflow.js`へ認証済み集計だけを通す`extractAggregateSnapshot`を追加し、架空の認証済み・OTP・Bot・セレクタ変更fixtureを追加した。
- 実画面で確認した`#monthly_total_table_home`、`#monthly_total_table_kakeibo`、`.daily-info .cf-detail-table`、`tr[id^="js-transaction-"]`、`.assets-info`をPoCの観測セレクタへ反映した。
- `aggregate.js`を追加し、明細本文・口座名・メモを返さず、日次・月次・カテゴリ・資産の集計スナップショットへ変換する抽出アダプタを実装した。HITL resumeからホームと`/cf`を読み、構造化集計だけを返す境界へ接続した。
- `@cloudflare/playwright`を`1.3.6`へ固定した。構造化Live Viewの実行時エラーを安全な`hitl_live_view`として記録し、OTP要求まで到達したことだけを確認した。
- 実アカウントの試行では、最初の試行が`BROWSER_ERROR`、更新後の試行がOTP検出後に`getLiveView`失敗となった。OTP入力、認証後画面の取得、実データの保存・D1投入は行っていない。
- CLIのLive Viewで一時セッションを確認し、セッションを明示的に終了した。その後Workerを`POC_ENABLED=false`で再デプロイし、`/health`=200、HITL開始口=404、Browser Run残存セッション=0を確認した。
- 実行時の制約に対応するため、既存ページ再利用・手動CLI Live View・Handoff状態非対応時の保留応答をフォールバックとして実装した。
- ユーザーの再承認後にPoC専用Workerを一時有効化して1回再試行した。OTP要求後に`MANUAL_LIVE_VIEW_REQUIRED`となったが、CLI Live Viewは空のDevTools表示で、OTP入力・認証後画面取得・実データ取得には進めなかった。
- 同じ一時セッションのresumeは`BROWSER_ERROR`となった。セッションを終了し、Workerを`POC_ENABLED=false`で再デプロイ、`/health`=200、HITL開始口=404、Browser Run残存セッション=0を再確認した。
- 今回の再試行でOTP後のHITL画面を観測できなかったため、同じ経路の追加試行は新たな判断と承認まで行わない。

### HITL再試行（明示承認後、2026-09-14）

- [x] 既存Cloudflare Secretsを再配備せず、ログインPoCの実行ゲートだけを一時有効化する
- [x] HITL開始からLive View接続までを1回再試行する
- [x] OTP入力前に空のDevTools画面であることを確認し、セッションを閉じる
- [x] Workerを無効化し、health・HITL開始口・残存Browser Runを確認する

### Review

- ユーザーの明示承認後、既存Secretsを保持したまま`POC_ENABLED=true`だけを一時デプロイした。
- `/poc/hitl/start`はHTTP 200で`MANUAL_LIVE_VIEW_REQUIRED`に到達したが、構造化Live View URLは発行されなかった。
- CLI Live Viewは`about:blank`の空画面とDevToolsだけで、Money ForwardのOTP画面ではなかった。OTPは入力していない。
- 一時Browser Runセッションを閉じ、`POC_ENABLED=false`へ復旧した。復旧後は`/health`=200、HITL開始口=404、残存セッション0件を確認した。
- 現行Browser RunのLive View経路では認証後取得を検証できないため、実データD1投入・本番Cron有効化は行わない。

## 次フェーズ：集計スナップショットのD1 staging/active writer（2026-09-14）

### 計画

- [x] 認証後集計に日次カテゴリ集計を追加し、D1の全集計表へ対応する
- [x] 日次/月次、カテゴリ日次/月次、件数、期間、金額の整合性を投入前に検証する
- [x] 固定SQLとbindパラメータだけでstaging投入・active切り替えを行う計画を実装する
- [x] 検証失敗時のD1未呼び出しと、batch失敗時の旧active維持を合成fixtureで確認する
- [x] ローカルD1へ架空fixtureを適用し、新syncのactive化・旧syncのsuperseded化・日次/月次合計一致を確認する
- [x] リモートD1へ架空fixtureを1回投入して読み取り検証し、既存デモsyncをactiveへ復元する（実データは対象外）
- [x] snapshot loaderとD1 writerを接続する同期オーケストレーターを追加し、失敗時の固定エラー境界をfixture化する
- [x] 本番同期Workerの骨格へD1 bindingを接続し、同期口・Cronを無効状態でdry-runする
- [x] 無効化済み同期Workerをデプロイし、health=200・POST同期口=404を確認する
- [x] 認証済みページ参照→aggregate snapshot→D1 writerの接続契約をfixture化する
- [ ] 認証済みsnapshot loaderを実ブラウザ取得へ接続する
- [ ] 実データ同期・本番Cron有効化・認証済みセッション永続化はGo/No-Goと別途承認まで行わない

### Review

- `workers/finance-sync/login-poc/src/aggregate.js`へ`categoryDaily`を追加し、`category_daily_totals`への入力契約を揃えた。
- `workers/finance-sync/src/d1-sync.js`を追加し、正規化、整合性検証、固定SQL/bind、atomic batchによるstaging→active切り替えを実装した。値はSQL文字列へ埋め込まず、明細・口座・Cookie等を扱わない。
- `npm test`：14ファイル・100テストすべて成功。D1 writer、同期オーケストレーター、同期Worker骨格、認証済みページloaderの境界テストも成功した。
- `workers/finance-sync/fixtures/d1-writer-smoke.sql`をローカルD1へ適用し、`writer-smoke-2026-09-14`が`active`、旧`writer-old-active`が`superseded`になることを確認した。日次収入・支出と月次収入・支出も一致した。
- リモートD1の読み取り確認はWrangler OAuthの認証エラーで停止したため、リモートD1への変更は行っていない。
- 実データの取得・D1投入、本番Cron、セッション永続化は行っていない。今回のリモートD1操作は架空fixtureのみで、既存デモsyncはactiveへ復元した。
- `workers/finance-sync/src/sync.js`を追加した。snapshot loaderの失敗や不正集計を固定error codeへ変換し、画面本文・例外詳細を返さない。実WorkerのD1 binding/Cron接続は未実施である。
- `workers/finance-sync/wrangler.toml`と`src/index.js`を追加し、`FINANCE_DB` bindingだけを骨格へ接続した。`SYNC_ENABLED=false`、Cron未設定、同期APIなしの状態でWorker dry-runとhealth fixtureを確認する。
- `workers/finance-sync/src/browser-loader.js`を追加し、認証済みページ参照を`extractAggregateFromPages`へ渡し、その結果だけを同期オーケストレーターへ渡す契約をfixture化した。実ブラウザ取得・OTP・Cronは未接続である。
- `fukuchan-finance-sync`を`SYNC_ENABLED=false`・Cron未設定でデプロイした。`/health`は200、`POST /sync`は404、本文は`mode=disabled`であり、同期口は公開していない。

## 次フェーズ：Option 2 手動CSVインポート（2026-09-14）

### 計画

- [x] 月次CSVを`monthly_only`スナップショットへ変換するimporterを実装する
- [x] `メモ`などの余分な列を出力・ログ・D1へ含めない境界をテストする
- [x] 月次専用スナップショットをD1 staging/active writerへ接続し、日次行を生成しない
- [x] 一時SQLを生成するCLIを追加し、入力・出力パスを明示する手順を固定する
- [x] 合成CSVをlocal D1へ投入し、active状態・月次合計・カテゴリ合計・件数を確認する
- [x] 実CSVを手動で置くローカルdropboxを作成し、CSV本体をGit管理対象外にする
- [x] 1ヶ月分のMoney Forward「収入・支出詳細」CSVをShift_JISとしてdry-runし、月次集計へ変換できることを確認する
- [x] 日次データなしの同期間比較が`unsupported_granularity`で停止する既存契約を確認する
- [ ] 実CSVの元画面・元CSV合計との突合を確認する
- [x] ユーザー承認後に1ヶ月分の実CSVをremote D1へ投入する
- [ ] ふくちゃんと外部MCPの実データ結果を比較する
- [ ] Browser Run自動同期の再試行・本番Cron有効化は別のGo/No-Goまで行わない

### Review

- `workers/finance-sync/src/csv-importer.js`を追加し、`年月・カテゴリ・金額`を必須、`方向`を任意、`メモ`を破棄するRFC4180系CSVパーサーと月次・カテゴリ集計を実装した。出力は`granularity=monthly_only`、日次件数0、資産件数0とする。
- `workers/finance-sync/src/d1-sync.js`に月次カテゴリ合計の検証を追加し、月次専用入力では`daily_summaries`と`category_daily_totals`を生成しない。日次を混入させた入力はfail-closedする。
- `tools/finance-sync/import-csv.mjs`と`npm run finance:import-csv`を追加した。SQLは固定文のプレースホルダをローカルでリテラル化するが、標準出力は状態・粒度・件数・statement数だけで、メモや明細を出さない。
- 合成fixtureからSQLを生成し、`fukuchan-finance`のlocal D1へ8コマンドを適用した。`manual-csv-smoke-20260914`がactive、daily=0、monthly=2、category=3、asset=0となり、月次・カテゴリ合計が一致した。remote D1と実データは対象外である。
- 単体テスト22件、全体テスト16ファイル・107件、`git diff --check`を確認した。
- 2026-09-15に`data/manual-csv/inbox/収入・支出詳細_2026-08-01_2026-08-31.csv`をdry-runし、`monthly_only`・日次0・月次1・カテゴリ18・資産0となった。金額・内容・金融機関・メモ・IDは標準出力へ出していない。
- 詳細CSVの`計算対象=0`（全角`０`を含む）を除外する条件を追加し、合成fixtureで集計件数に含まれないことを確認した。
- ユーザーの`OK`後、`manual-csv-20260915-aug`をremote D1へ投入した。active、daily=0、monthly=1、category=18、asset=0、日次テーブル0行、月次カテゴリ合計一致、active 1件を確認した。
- 初回のSQL実行はD1 CLIが明示的な`BEGIN TRANSACTION`を拒否したため適用されなかった。トランザクション文を外し、active化を旧active切り替えより先にするD1 CLI用SQLへ修正後、22クエリの投入に成功した。一時SQLは削除済みである。
- CSVの投入先として`data/manual-csv/inbox/`を作成した。実CSVはこのフォルダへ手動保存し、`.gitignore`で除外する。

## 次フェーズ：ふくちゃん応答のMarkdown表示（2026-09-16）

### 計画

- [x] botメッセージのMarkdown記法を安全なDOMへ変換する
- [x] 太字・箇条書き・見出し・コード表示の見た目をモバイル画面で整える
- [x] HTMLを実行しないことと既存チャット表示の回帰をテストする

### Review

- `public/markdown.js`を追加し、bot回答の太字・箇条書き・見出し・引用・コード・`https`リンクをDOM要素へ変換するようにした。`innerHTML`は使用していない。
- ユーザーの吹き出しは従来どおり`textContent`で表示し、ユーザー入力をMarkdownとして解釈しない。
- `public/index.html`へモバイル向けのMarkdown要素の余白・リスト・コード表示を追加した。
- Markdownパーサーの単体テスト3件、全体テスト17ファイル・110件、`git diff --check`を確認した。

## 次フェーズ：家計回答の簡潔化（2026-09-16）

### 計画

- [x] fresh時の基準日時・鮮度メタ情報を通常回答へ自動表示しない
- [x] 単一金額回答の主要項目・金額をMarkdown太字にし、不要な定型句を抑える
- [x] stale/expired時の短い警告と既存finance function-callingの回帰をテストする

### Review

- `src/index.js`のfinance synthesis指示を更新し、単一金額の項目名・主要金額をMarkdown太字にし、不要な定型句・括弧付きメタ情報を避けるようにした。
- `fresh`時は基準日時・鮮度コードを通常回答へ追記せず、`stale`/`expired`時だけ日付付きの短い警告を付けるようにした。
- 要件・設計・実装計画にも、鮮度メタ情報は内部判定し必要時だけ表示する方針を反映した。
- finance統合テスト7件、全体テスト17ファイル・111件、`git diff --check`を確認した。

## 2026年Money Forward CSV一括処理（2026-09-16）

### 計画

- [x] `data/manual-csv/inbox/`の対象CSVを列形式・対象月・粒度だけで検証する
- [x] 2026年分CSVを明細・メモ非保持の`monthly_only`スナップショットへ統合する
- [x] D1 staging/active切り替えSQLのdry-runと件数・整合性を確認する
- [ ] 実データのremote D1反映は、dry-run結果を提示して別途承認を得るまで行わない

### Review

- `data/manual-csv/inbox/`にある9ファイル（2026-01〜2026-09）を検証した。全ファイルがMoney Forward「収入・支出詳細」形式で、`monthly_only`として読み込めた。
- 9ファイルを1スナップショットへ統合し、月次9件・カテゴリ130件・日次0件・資産0件、D1 SQL 142ステートメントを生成した。
- 元CSVのデータ行1,287件のうち、振替・計算対象外を除く1,097件を集計対象とした。ファイル名の対象月と検出月は全件一致した。
- 出力SQLへ明細・メモ・金融機関・IDを含めていないこと、明示的トランザクション文がないことを確認した。
- `npm test`：17ファイル・111件すべて成功。remote D1への実データ反映は未実施。

## 家計簿機能の分離方針（2026-10-02）

### 計画

- [x] 現行の家計機能が`fukuchan-app`へ残している依存関係を棚卸しする
- [x] 別アプリ／エージェント分離のADR案を作成する
- [ ] 最初の利用面を外部MCPクライアント／エージェントか専用Webアプリか決める
- [ ] finance MCPの論理分析ツール契約を固定する
- [ ] standalone finance agentをデモデータで作成・検証する
- [ ] 現行ふくちゃん回答との並行比較を行う
- [ ] 受け皿の検証後に`fukuchan-app`から家計機能を段階的に削除する
- [ ] 必要性を確認した後、financeコードの別リポジトリ化を検討する

### Review

- 家計のD1・MCP・同期Workerは既に別Workerとして存在するが、root Workerが`FINANCE_SERVICE`、finance function calling、`finance.csv`読み込みを保持しているため、論理的な分離は未完了と判断した。
- `docs/issue-1-household-finance-mcp/adr-004-finance-separation.md`をProposedとして追加した。
- 本番挙動、D1、Secrets、デプロイ設定は変更していない。standalone consumerを検証するまでrootの家計機能は停止しない。

## 新プロジェクト作成とふくちゃんからの家計簿除去（2026-10-02）

### 計画

- [x] 新しい独立プロジェクト`家計分析エージェント`を作成し、最小限の設計用骨格を用意する
- [x] 既存の家計簿コード・設計文書・CSVを新プロジェクトの`legacy/`へ退避し、旧資産を失わないようにする
- [x] `fukuchan-app`から家計簿の実行コード・テスト・Service Binding・設定・依存パッケージを除去する
- [x] README・AGENTS・gitignoreから家計簿機能の説明と旧プロジェクト固有の参照を除去する
- [x] `fukuchan-app`に家計簿関連の実行時参照が残っていないことを検索で確認する
- [x] 既存テスト、`git diff --check`、新プロジェクトの初期状態を検証する

### Review

- `家計分析エージェント`を新規Gitプロジェクトとして作成し、要件・構成のDraftと`legacy/`退避領域を用意した。
- 旧家計簿資産は削除せず、新プロジェクトへ退避した。認証用`.dev.vars`の値は表示していない。
- `fukuchan-app`本体から家計簿コード、UI、設定、依存関係、家計CSV参照を除去した。
- 作業ログ（`logs/`）は除去対象から除外し、`fukuchan-app`側に残した。
- 本番デプロイや既存D1の削除は行っていない。旧本番側の停止・削除は別途明示承認が必要である。

## 4桁の数字から合言葉への変更（2026-12-31）

### 計画

- [x] 数字キーの画面を、合言葉の入力欄に変える（表示の切り替え、スマホのパスワード保存に対応。v1.1.0）
- [x] 回数制限・サーバー不調のときの案内を、合言葉の間違いと分ける
- [x] 要件・設計・READMEを新しい方針に合わせ、以前の番号の記載を伏せる
- [x] （ユーザー）公開後に`WORKER_PIN`と`AUTH_TOKEN_SECRET`を新しい値にする
- [x] 以前の番号が使えないことを本番で確認する（401を確認。以前のログインは署名用の鍵の更新で無効になる仕組みで、実際の端末では未確認）
