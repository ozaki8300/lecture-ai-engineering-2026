# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行： `Plan: 36 to add, 0 to change, 0 to destroy.`
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "wLaoooYIl62rRhr3LpcUN2ME5TSAPDCbkJJ6kz9TmP8="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "<ARN>"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行： `Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`： `E2KU1W2N302IPE`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）： `HTTP/1.1 401 Unauthorized`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
Using model: us.amazon.nova-lite-v1:0（4回共通）
以下はリクエストごとに照合した Bedrock response の usage と Lambda REPORT の抜粋。

2026-11-30 23:20:38 JST
  usage: inputTokens=1, outputTokens=52, totalTokens=53
  REPORT: Duration=2632.05 ms, Billed Duration=2968 ms

2026-11-30 23:20:59 JST
  usage: inputTokens=67, outputTokens=95, totalTokens=162
  REPORT: Duration=1162.79 ms, Billed Duration=1163 ms

2026-11-30 23:21:57 JST
  usage: inputTokens=180, outputTokens=71, totalTokens=251
  REPORT: Duration=973.27 ms, Billed Duration=974 ms

2026-11-30 23:22:09 JST
  usage: inputTokens=262, outputTokens=64, totalTokens=326
  REPORT: Duration=724.14 ms, Billed Duration=725 ms
```

- 気づき・疑問：回答中のモデルの自己説明と、Lambda の実行ログで確認したモデル ID が異なりました。使用モデルは実行ログで確認しました。

### STEP 1 AWS SSO の初回登録

2026年11月30日に Windows PowerShell で AWS SSO の初回登録を完了しました。Codespaces など別の実行環境での認証は未確認です。

| 項目 | 記録 |
| --- | --- |
| SSO セッション名 | `aie-sso` |
| SSO リージョン | `ap-northeast-1` |
| AWS 利用リージョン | `us-east-1` |
| AWS CLI プロファイル | `lecture-practical-ai-engineering` |
| IAM ロール | `Student` |
| 配布 AWS アカウントとの一致 | 確認済み |
| Bedrock 接続試験（初回登録時点） | 未実施 |
| AWS リソース作成（初回登録時点） | 未実施 |

再ログインには次のコマンドを使用します。

```powershell
aws sso login --use-device-code --profile lecture-practical-ai-engineering
```

### STEP 2 Terraform state 保存先の作成

2026年11月30日、講座用アカウントの `Student` ロールと `us-east-1` を確認し、承認後に公式スクリプトで state 用 S3 バケットを1個作成しました。

- AWS 上でパブリックアクセス遮断の全4項目、バージョニング、SSE-S3（`AES256`）、HTTPS 以外を拒否する非公開のポリシー、教材のタグを確認しました。
- ローカルの `backend.hcl` を生成し、暗号化とロックの設定、Git の除外を確認しました。

### STEP 3 plan のレビュー

- S3 バックエンドの `terraform init`、`terraform fmt -check`、`terraform validate` が成功しました。
- 新規の空バケットで `-lock=false` を指定して plan を保存しました。plan の前後でオブジェクトのバージョンと削除マーカーは0件でした。
- 作成は36件、変更・削除・置換は0件です。Lambda の Bedrock 推論権限の対象は `*` で、教材の共有ロールへの `sts:AssumeRole` も含まれます。
- Cognito の招待先候補は講座 SSO のメールアドレスです。初回 plan の時点では、招待先と plan はレビュー待ちで、`terraform apply` とアプリの動作確認は未実施でした。

### STEP 3 第三者レビューと通常ロックの確認

- 配布アカウント、`Student` ロール、`us-east-1` を STS と講座プロファイルで照合しました。ローカル変数と保存 plan の `allowed_account_ids` は配布アカウント1件です。Cognito は本人が指定した講座 SSO のアドレス1件にだけ招待メールを送る plan であることを照合しました。
- AWS SSO は講座アカウントを操作するために `Student` の一時認証情報を取得する仕組みです。アプリは Cognito の招待ユーザーを認証し、API Gateway が `POST /chat` でトークンを検証します。アプリの自己登録は無効です。

#### ロックと保存 plan

- 初回の `-lock=false` は、当時の承認範囲で新規 S3 バケットへのロック書き込みを避けるために使いました。今回はローカルの `use_lockfile = true` を確認し、通常ロックで plan を再実行しました。S3 の履歴で取得時のオブジェクト版と解放時の削除マーカーを確認しました。レビュー時点で有効なロックはなく、state オブジェクトの履歴は0件でした。
- 共有ロールなし案の初回はテキスト出力から差分を確定できなかったため、構造化した plan で再確認しました。S3 には通常ロックを行った3回分の履歴が残っています。
- レビュー対象は講義標準の `day7-locked.tfplan` です。作成36件、変更・削除・置換は0件です。内訳は API Gateway 17、CloudFront 2、CloudWatch Logs 1、Cognito 3、IAM 3、Lambda 2、S3 8です。既に作成した state バケットはこの36件の外です。上の Lambda 差分は通常ロックで保存した plan と一致しています。

#### Bedrock と共有ロールの確認

- 教材の `Resource = "*"` は、設定でモデルを切り替える演習と整合します。理由の記載は教材にありません。現行 Lambda が呼ぶのは通常・共有の両経路で `InvokeModel` です。ストリーミング権限はこの実装では使っていません。
- 初回演習の権限を限定する場合は、`InvokeModel` を `us-east-1` の `us.amazon.nova-lite-v1:0` と、推論先3リージョン（`us-east-1`、`us-east-2`、`us-west-2`）の `amazon.nova-lite-v1:0` に許可し、基盤モデル側を `bedrock:InferenceProfileArn` 条件でそのプロファイルに紐付ける案です。既定プロジェクトの扱いは AWS の API リファレンスとユーザーガイドで記載が異なるため、絞り込み後の実行確認が残っています。
- `shared_bedrock_role_arn = ""` の比較 plan も36件作成・変更0件・削除0件・置換0件でした。構成内容の差分は、Lambda の共有ロール環境変数が空になり、Bedrock のインラインポリシーから共有ロールへの `sts:AssumeRole` が消える2か所です。自アカウントでの Nova Lite 呼び出しは同じコード経路を通ります。講義標準はアカウント確認中や日次トークン上限の特定エラーで共有側に切り替えますが、無効化案ではその際にアプリがエラーを返します。
- 過大になり得る権限は Bedrock の対象 `*` と未使用のストリーミング権限、AWS 管理ポリシー `AWSLambdaBasicExecutionRole` のログ書き込み対象 `*` です。共有ロールへの引き受け先は1件で、共有側の実効権限は未確認です。今回の保存 plan は講義標準の構成で、権限の変更案と共有ロール無効化案はいずれも未採用です。

#### 費用、片付け、未完了事項

- state・ロック履歴と配信ファイルの S3 保存、CloudWatch Logs の保持中の保存量は、アプリを使っていない間も課金対象です。ログ保持は7日です。CloudFront、API Gateway、Lambda、Bedrock、Cognito はリクエスト・転送・実行・トークン・月間アクティブユーザーなどの利用量に応じます。Codespaces 停止後も AWS のリソースは残ります。
- 宿題終了後は `terraform plan -destroy` で対象を確認し、承認後に `terraform destroy` でアプリを削除します。アプリの残存リソースがないことを確認してから、別承認を得て公式スクリプトで state バケットとロックを含む履歴を削除します。
- このレビューの時点では、`terraform apply`、Lambda 実行ロールでの推論、アプリへのサインインは未実施でした。講義標準の適用可否は明示承認を待ちました。

### STEP 4 初回デプロイ

2026年11月30日、承認された講義標準の `day7-locked.tfplan` を通常の S3 ロックで適用しました。事前レビューと構成、実行先、招待先1件が一致していることを適用直前に確認しました。

- AWS リソースは36件作成され、変更・削除は0件でした。Terraform の state に承認対象36件が記録され、適用時のロックは解放されました。
- CloudFront は `Deployed` で、有効です。Cognito の招待ユーザーは1件だけ作成され、有効かつ `FORCE_CHANGE_PASSWORD` です。
- API Gateway の `prod` ステージと `POST /chat` の Cognito 認証を確認しました。Lambda は `Active` で、Nova Lite と講義標準の共有 Bedrock フォールバックを設定しています。CloudWatch Logs のロググループは保持7日です。
- 想定外の作成や AWS 側のエラーは確認されませんでした。S3 の保存とリクエスト、CloudWatch Logs の取り込みと保持、CloudFront・API Gateway・Lambda・Bedrock の利用、Cognito の月間アクティブユーザーが課金対象です。Cognito の作成確認に使った `AdminGetUser` は月間アクティブユーザーの集計対象です。実請求額は未確認です。
- 初回デプロイ直後の時点では、Cognito ログイン、チャット、未認証リクエストの401確認は未実施でした。Nova Lite に限定する IAM 改善は今回の適用に含めませんでした。

### STEP 5 動作確認

- 画面表示、Cognito ログイン、日本語チャット、会話履歴を使った回答は、受講者がスクリーンショットで確認しました。
- 認証ヘッダーと Cookie を付けずに `POST /chat` を1回送り、`HTTP/1.1 401 Unauthorized` を確認しました。
- Lambda の同一ログストリームで、初期化後の成功4件のモデルと応答、`REPORT` を照合しました。共有ロールへの切り替えは0件で、4件とも講座アカウント側の Bedrock でした。
- Bedrock に渡したメッセージ数は順に1、3、5、7件でした。2回目以降のリクエストには前のターンが含まれていました。
- 2026-11-30 23:20:59 JST の応答では、AI が自分を「Open Assistant」と説明しました。回答中の自己説明として記録し、実際のモデルは同じリクエストのログで `us.amazon.nova-lite-v1:0`（Amazon Nova Lite）と確認しました。
- STEP 5 の確認では AWS リソースや IAM 設定を変更しませんでした。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- **到達範囲**。演習・基礎・実装・発展1・発展2-1を経て、発展2-2の第3ゲートで Blue への切り戻しと検証を完了しました。発展2-1の Green 全面切替と AWS CLI によるエイリアス直接変更は未実施です。
- **実施内容**。初回デプロイと認証を確認し、出力上限を比較し、Gemini への切替と Nova Lite への復元を行いました。発展2-1と2-2では、それぞれカナリア評価と切り戻しを行いました。各段階の結果は以下に記録しました。
- **受講者が確認・判断した範囲**。初回の画面表示、Cognito ログイン、日本語チャットと会話履歴を画面で確認しました。Gemini 版もブラウザーでログイン・送信・回答表示を確認しました。実験の実施範囲、保存プランの適用可否、カナリア結果を踏まえた切り戻しの判断は受講者が行いました。
- **Codex を使った範囲**。実装差分と保存プランの作成・監査、承認済みプランの適用、未認証の401と CloudWatch Logs の照合、単価調査・試算、カナリアの評価・提案、記録の編集に使いました。
- **気づき**。履歴が長いほど入力トークンの費用が増えます。HTTP 200 でも回答が途中で切れるため、品質判断には終了理由と本文の採点を併用しました。

### 基礎の記録

#### 動作の実測

- STEP 4 では承認済みの講義標準 plan を通常の S3 ロックで適用し、AWS リソースを36件作成しました。変更・削除・置換は0件で、CloudFront の状態は `Deployed` でした。
- STEP 5 では受講者が、CloudFront の画面表示、Cognito ログイン、日本語チャット、会話履歴を使った回答を画面とスクリーンショットで確認しました。CloudWatch Logs では成功したチャット4件を照合しました。認証ヘッダーと Cookie を付けない `POST /chat` は `HTTP/1.1 401 Unauthorized` でした。
- 4件とも、Lambda のログと Terraform のモデル出力が `us.amazon.nova-lite-v1:0`（Amazon Nova Lite）で一致しました。ログストリームの初期化から4件目までに共有ロールへの切り替えは0件で、講座の自アカウントで推論したと確認しました。

| 時刻（2026年11月30日、JST） | 入力トークン | 出力トークン | Lambda `Duration` (ms) |
| --- | ---: | ---: | ---: |
| 23:20:38 | 1 | 52 | 2632.05 |
| 23:20:59 | 67 | 95 | 1162.79 |
| 23:21:57 | 180 | 71 | 973.27 |
| 23:22:09 | 262 | 64 | 724.14 |

- 初回分を元の `Bedrock response` の `usage` と照合しました。履歴なしのメッセージ1件で、`inputTokens = 1`、`outputTokens = 52`、`totalTokens = 53`、キャッシュ読み書きは各0でした。同じリクエストの `REPORT` は `Duration = 2632.05 ms` でした。入力1トークンは実測値です。
- 23:20:59 の回答では AI が自分を「Open Assistant」と説明しました。ログ上のモデルは Amazon Nova Lite でした。回答中の自己説明と実行ログで確認できるモデルIDを区別して記録しました。

#### 公開範囲

- CloudFront の画面と静的ファイルはサインイン前でも閲覧できます。配信用 S3 バケットは非公開で、教材の構成では指定した CloudFront ディストリビューションからだけ読み取れます。
- API Gateway は `POST /chat` で Cognito トークンを検証します。有効なトークンを持つ利用者が Lambda にチャットを渡せます。未認証のリクエストが401になることは実測済みです。
- Cognito の自己登録は無効で、管理側が招待したユーザーがサインインできます。初回デプロイの招待ユーザーは1件です。

#### 実リソースと教材コードの対応

読み取り専用の `terraform state list` で管理対象36件を確認し、役割を教材コードと照合しました。表の件数は Terraform が管理するリソースの数です。

| AWS サービス | 件数 | 役割と構成 |
| --- | ---: | --- |
| CloudFront | 2 | ディストリビューションが画面を HTTPS で配信し、Origin Access Control を使って S3 を読み取ります。 |
| S3 | 8 | 画面配信用バケット、公開遮断・CORS・ポリシーの3設定、画面のオブジェクト4件です。state とロック履歴は演習で先に作成した別の非公開バケットに保存します。 |
| Cognito | 3 | ユーザープール、ブラウザー用クライアント、招待ユーザー1件でアプリへのサインインを管理します。 |
| API Gateway | 17 | REST API と `prod` ステージを公開し、Cognito 認証を通った `POST /chat` を Lambda に渡します。その他の定義に CORS とエラー応答を含みます。 |
| Lambda | 2 | Python のチャット関数と API Gateway からの呼び出し許可です。関数が会話履歴を添えて Bedrock を呼び出します。 |
| IAM | 3 | Lambda の実行ロール、Bedrock のインラインポリシー、ログ書き込みポリシーの関連付けです。 |
| CloudWatch Logs | 1 | Lambda のモデルID、トークン数、実行時間を確認するロググループです。保持期間は7日です。 |
| Amazon Bedrock | 0 | Lambda が AWS 管理の Nova Lite 推論プロファイルを呼び出します。専用の推論リソースは作成していません。 |

#### 月額推論費用の試算

単価は2026年11月30日（JST）に AWS の公開料金表（版 `20261129014822`）で確認しました。適用条件は、`us-east-1` から `us.amazon.nova-lite-v1:0` を呼ぶ標準オンデマンドのテキスト推論です。Geo クロスリージョン推論は送信元リージョンの単価を使います。無料枠、クレジット、税は反映していません。

仮定は、利用者100人が1日10回、月20日質問する計20,000回です。1回あたりの想定トークン数には、実測4件の平均である入力127.5・出力70.5を使いました。実際の月間トークン数は質問の長さ、回答の長さ、会話履歴で変わります。

| 区分 | 月間トークン数 | 単価（1,000トークンあたり） | 月額 |
| --- | ---: | ---: | ---: |
| 入力 | 2,550,000 | US$0.00006 | US$0.1530 |
| 出力 | 1,410,000 | US$0.00024 | US$0.3384 |
| 推論費用の合計 | | | **US$0.4914** |

#### 推論以外の課金項目

| サービス | 主な課金項目 |
| --- | --- |
| Lambda | リクエスト数、課金対象の実行時間、割り当てメモリ。 |
| CloudFront | HTTP(S) リクエスト、配信先に応じたインターネットへの転送量。 |
| S3 | 配信ファイル、state とそのバージョン、ロック履歴の保存量、S3 リクエスト。 |
| API Gateway | REST API のリクエスト数とデータ転送量。 |
| Cognito | ユーザープールの月間アクティブユーザー数。 |
| CloudWatch Logs | ログの取り込み量と保持中の保存量。 |

上記サービスの月額と実請求額は未確認です。AWS リソースは稼働中です。利用を止めても S3 の保存データや保持期間中のログは引き続き課金対象で、Codespaces の停止では AWS の課金は止まりません。片付けは Day7 の作業と提出を終えた後、別途承認を得て実施します。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`simplechat/lambda/index.py` の `inferenceConfig.maxTokens` を `512` から `64` にする1行の変更です。出力上限が要件の網羅、実行時間、トークン費用にどう影響するかを比べます。
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.`。更新対象は `aws_lambda_function.chat` の `source_code_hash` です。置換は0件です。
- **変更前後の結果**。同じ質問を各3回測定しました。平均出力は259から64トークン、推論費用の試算は66.8%減、網羅は8/8から1/8になりました。64版は3件とも `max_tokens` でした。
- **戻し方と結果**。`maxTokens` を512に戻す保存プランを通常の S3 ロックで作成し、受講者の別承認で適用しました。Nova Lite の正常応答と `No changes.` を確認してから発展1に進みました。

#### 測定条件

2026年11月30日に、自アカウントの Bedrock で `us.amazon.nova-lite-v1:0` を使い、同じ Lambda を同期呼び出しで3回実行しました。毎回 `conversationHistory` は空で、CloudWatch で Bedrock に送った入力が同一の1メッセージだったことを照合しました。`temperature` は `0.7`、`topP` は `0.9` です。計測時間は Lambda の `REPORT` の `Duration` です。

試験入力は以下の架空の図書館計画です。

```text
Write a practical plan for a fictional community library in plain English. Use exactly these eight headings on their own lines: [1] Goal, [2] Location, [3] Collection, [4] Access, [5] Staffing, [6] Budget, [7] Safety, [8] Evaluation. Under each heading write two actionable sentences, about 25 words total. Use the corresponding keyword in each section, in order: audience, wheelchair, selection, hours, shifts, budget, evacuation, feedback. End with the standalone line GUIDE COMPLETE. Do not include real names or addresses.
```

網羅の基準は、指定の見出し、対応するキーワード、2文以上をそろえた項目の数です。終了マーカー `GUIDE COMPLETE` の有無と、`stopReason` が `max_tokens` かどうかも別に確認します。

#### 512版の実測

| 回 | 時刻（JST） | 入力トークン | 出力トークン | Lambda 実行 (ms) | `stopReason` | 網羅 | 終了マーカー | 上限による途中切れ |
| --- | --- | ---: | ---: | ---: | --- | ---: | --- | --- |
| 1 | 23:53:02 | 131 | 257 | 4122.85 | `end_turn` | 8/8 | あり | なし |
| 2 | 23:53:08 | 131 | 257 | 2117.06 | `end_turn` | 8/8 | あり | なし |
| 3 | 23:53:12 | 131 | 263 | 2310.98 | `end_turn` | 8/8 | あり | なし |

平均の出力は 259 トークンでした。1回目には `Init Duration = 353.64 ms` があり、コールドスタートでした。2・3回目の `Duration` 平均は 2214.02 ms です。64版との比較でも、初期化ログの有無を確認します。

基礎課題で確認した `us-east-1` の標準オンデマンド単価で換算すると、512版の推論は平均 **US$0.00007002／回** です。実請求額や Lambda などの料金は含めていない試算です。64版でも、トークン数と実行時間に加え、要求した8項目と終了マーカーを満たしたかを比較します。

#### 新しい plan の確認

- `terraform fmt -check` と `terraform validate` は成功しました。通常の S3 state ロックで `day7-max-tokens-64.tfplan` を新規保存し、ロックの取得と解放、state 本体のバージョンに変化がないことを確認しました。
- Lambda の新しい `source_code_hash` はローカルで作られた ZIP と一致しました。稼働中の Lambda のハッシュは変更前の値です。モデル、環境変数、実行ロール、ランタイム設定は同じです。
- state の再読み取りでは既定値の補完、Cognito の初回ログインによる確定状態、個別管理されている IAM・S3 設定の反映が見つかりました。IAM ポリシーと S3 のポリシー・CORS が既存の個別管理リソースと一致することを確認しました。
- この事前確認の時点では `terraform apply` の承認待ちで、64版の測定と復元は未実施でした。

#### 64版の適用と比較（2026年12月4日 JST）

講座の配布アカウントと `Student` ロールを STS で確認し、接続先を `us-east-1` にそろえました。保存プランと S3 の現行 state の識別子・世代が一致し、Lambda の配布用 ZIP のハッシュもプランと一致しました。承認済みの `terraform apply day7-max-tokens-64.tfplan` を通常の S3 ロックで実行し、ロックの取得と解放を確認しました。

```text
Apply complete! Resources: 0 added, 1 changed, 0 destroyed.
```

更新対象は `aws_lambda_function.chat` のみで、置換は0件です。適用後、Lambda が `Active` で、稼働コードのハッシュが64版と一致することを確認しました。

11月30日の512版と12月4日の64版を、それぞれ同期呼び出し3回で比較しました。全6回の実行ログで、上記の図書館計画が履歴なしの1メッセージとして送られ、`temperature = 0.7` と `topP = 0.9` が共通であることを照合しました。実行ログの `Using model:` は全6回とも `us.amazon.nova-lite-v1:0`（Amazon Nova Lite）で、共有ロールへの切り替えは記録されていません。実行時間には Lambda の `REPORT Duration` を使い、同じログの `Init Duration` でコールドスタートを判定しました。

| 版・回 | 開始時刻（JST） | 実行環境 | 入力トークン | 出力トークン | `Duration` (ms) | `Init Duration` (ms) | `stopReason` | 網羅 | 終了マーカー | 上限で途中切れ | 推論費用（米ドル） |
| --- | --- | --- | ---: | ---: | ---: | ---: | --- | ---: | --- | --- | ---: |
| 512版・1 | 23:53:02 | コールド | 131 | 257 | 4122.85 | 353.64 | `end_turn` | 8/8 | あり | なし | 0.00006954 |
| 512版・2 | 23:53:08 | 通常 | 131 | 257 | 2117.06 | — | `end_turn` | 8/8 | あり | なし | 0.00006954 |
| 512版・3 | 23:53:12 | 通常 | 131 | 263 | 2310.98 | — | `end_turn` | 8/8 | あり | なし | 0.00007098 |
| 64版・1 | 09:17:51 | コールド | 131 | 64 | 3066.58 | 355.79 | `max_tokens` | 1/8 | なし | あり | 0.00002322 |
| 64版・2 | 09:17:56 | 通常 | 131 | 64 | 788.58 | — | `max_tokens` | 1/8 | なし | あり | 0.00002322 |
| 64版・3 | 09:17:58 | 通常 | 131 | 64 | 950.21 | — | `max_tokens` | 1/8 | なし | あり | 0.00002322 |

推論費用は基礎課題と同じ `us-east-1` の標準オンデマンド単価（1,000トークンあたり入力0.00006米ドル、出力0.00024米ドル）で換算しました。両版ともキャッシュの読み書きは0トークンです。試算の対象は Bedrock のトークン料金です。

| 比較指標 | 512版 | 64版 | 変化 |
| --- | ---: | ---: | ---: |
| 1回あたりの平均入力トークン数 | 131 | 131 | 0 |
| 1回あたりの平均出力トークン数 | 259 | 64 | 195減（75.3%減） |
| Lambda 実行時間の平均（全3回） | 2850.30 ms | 1601.79 ms | 1248.5 ms短縮（43.8%） |
| Lambda 実行時間（コールド、各1回） | 4122.85 ms | 3066.58 ms | 1056.3 ms短縮（25.6%） |
| Lambda 実行時間の平均（通常、各2回） | 2214.02 ms | 869.40 ms | 1344.6 ms短縮（60.7%） |
| 1回あたりの平均推論費用 | 0.00007002米ドル | 0.00002322米ドル | 0.00004680米ドル減（66.8%減） |
| 1回あたりの網羅項目数 | 8/8 | 1/8 | 7項目減 |
| 終了マーカーまで出力した回数 | 3/3 | 0/3 | 3回減 |
| 出力上限で途中切れした回数 | 0/3 | 3/3 | 3回増 |

- 出力は平均259トークンから64トークンに減りました。入力は全6回で131トークンだったため、この試算で減った費用は出力分です。
- 記録した `Duration` はコールドスタートと通常実行の両方で短くなりました。初期化そのものは353.64 msから355.79 msでした。各版3回で、通常実行は各2回、コールドスタートは各1回です。測定日も異なるため、通常時の短縮率はこの試行での観測値です。
- 64版で見出し・対応キーワード・2文の条件がそろったのは、全3回とも `[1] Goal` のみです。1・2回目は `[2] Location` の2文目で切れ、3回目は `wheelchair` がないまま次の見出しの書き出し `[3` で切れました。蔵書選定、開館時間、配置、予算、避難、評価の施策が欠け、図書館計画として使える範囲が縮まりました。Lambda は3回とも200を返したため、途中切れの判定には `stopReason` と本文の両方が必要でした。
- 64トークンの上限が実用的なのは、単一ラベルの分類や短文の回答など、必要な内容と出力形式を64トークン以内で満たせる用途です。複数の必須項目を含む今回のような依頼では、再質問が増えると1回あたりの費用削減が相殺される可能性があります。

比較終了直後は Lambda が64版で稼働しており、512版への復元は別途承認待ちでした。

#### 512版への復元（2026年12月4日 JST）

比較では、64版の平均出力が259から64トークンに減り、1回あたりの推論費用の試算は0.00007002米ドルから0.00002322米ドルに下がりました（66.8%減）。一方、要求項目の網羅は8/8から1/8に下がり、64版は3回とも `max_tokens` で途中終了しました。実験終了後、承認に従って512版へ戻しました。

- `simplechat/lambda/index.py` の `inferenceConfig.maxTokens` を64から512へ戻し、変更がその1行だけで、復元後のファイルが実験前と一致することを確認しました。`terraform fmt -check` と `terraform validate` は成功しました。
- 講座の配布アカウント、`Student` ロール、`us-east-1` を照合し、通常の S3 ロックで `day7-restore-max-tokens-512.tfplan` を保存しました。作成0件、更新1件、削除0件、置換0件でした。更新は `aws_lambda_function.chat` だけで、設定差分は `source_code_hash` のみです。`last_modified` は適用後に確定する計算値です。
- 現行 state と照合してから保存済みの復元プランを通常の S3 ロックで適用しました。適用結果は作成0件、更新1件、削除0件でした。Lambda は `Active`、更新状態は `Successful` で、稼働コードのハッシュは復元プランの ZIP および実験前のコードと一致しました。

```text
Plan: 0 to add, 1 to change, 0 to destroy.
Apply complete! Resources: 0 added, 1 changed, 0 destroyed.
```

09:28:54 JST に、同じ図書館計画の質問を履歴なしで1回、同期呼び出ししました。CloudWatch Logs で `us.amazon.nova-lite-v1:0`（Amazon Nova Lite）、`maxTokens = 512`、入力131トークン、出力275トークン、`stopReason = end_turn` を確認しました。Lambda の `Duration` は4667.98 ms、`Init Duration` は341.45 msで、コールドスタートでした。ハンドラーは200を返し、回答は8項目すべてを満たして `GUIDE COMPLETE` で終了しました。

復元後に通常の S3 ロックで `terraform plan` を実行し、`No changes. Your infrastructure matches the configuration.` を確認しました。復元プランの作成、適用、最終プランの各実行でロックの取得と解放を確認しました。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- **接続先とモデル**。Gemini API の `generateContent`、`gemini-3.5-flash-lite` を使いました。受講者は事前の最小 API 試験の成功を確認しました。
- **API 仕様**。`x-goog-api-key` で認証し、送信 JSON の `contents` に発言と履歴、`generationConfig.maxOutputTokens` に512を入れます。Gemini の `model` と画面側の `assistant` を変換し、`candidates` の本文と `finishReason`、`usageMetadata` を処理します。
- **キーの管理**。AWS Secrets Manager にキーを登録し、Lambda にはシークレットの ARN だけを環境変数で渡しました。実行ロールは該当シークレット1件のみ取得できる構成でした。
- **失敗と対応**。シークレットの初回登録で AWS 管理キーが自動作成されることを検知し、作成の承認を得るまで停止しました。記録した Gemini 実呼び出しでは API エラーは観測されず、429、タイムアウト、応答候補なし、安全性ブロック、出力上限はモックテストで確認しました。
- **動作確認**。Lambda の同期呼び出し2件は正常終了し、ブラウザーのログイン・送信・回答表示は受講者が確認しました。実行ログ上のモデルは Gemini 3.5 Flash-Lite、終了理由は `STOP` でした。
- **復元結果**。承認済みプランで Nova Lite の512トークン版へ戻し、Gemini 用 IAM ポリシーを削除しました。ログの `Using model: us.amazon.nova-lite-v1:0` と最終の `No changes.` を確認しました。

#### Secrets Manager 登録の事前確認（2026年12月4日 JST）

講座の配布アカウント、`Student` ロール、`us-east-1` を照合しました。Windows の `GEMINI_API_KEY` は存在し、Git 管理対象の作業ツリー・ステージ・現行コミット、`terraform.tfvars`、現行の Terraform state に同じ値が含まれていないことを、値を表示せず確認しました。

`simplechat/gemini-api-key` は未登録でした。KMS のエイリアス一覧で `aws/secretsmanager` に既存のキーが割り当てられていないことを確認しました。初回のシークレット登録では AWS がこの管理キーを自動作成するため、シークレット1件の承認範囲で登録前に停止しました。この時点でシークレット、KMS キーとも今回の作成は0件です。

登録後の切替プランでは、Terraform の `data.aws_secretsmanager_secret` でメタデータを参照し、Lambda にシークレットの識別子と Gemini のモデル ID を設定します。Lambda 実行ロールには対象シークレット1件への `secretsmanager:GetSecretValue` を追加します。切替や権限変更は保存プランを別途レビューしてから承認を得ます。

片付けでは、Lambda を Nova Lite に復元してシークレットへの参照と取得権限を外した後、別承認を得て復旧期間付きの削除を予約します。Terraform 管理外のシークレットは `terraform destroy` で削除されません。

#### Secrets Manager への登録結果（2026年12月4日 JST）

AWS 管理キーの自動作成を含む追加承認後、講座の配布アカウント、`Student` ロール、`us-east-1` を再照合しました。同名シークレットがないことを確認し、09:52:03 JST に `simplechat/gemini-api-key` を登録しました。AWS SDK for Python（Boto3）に Windows 環境の `GEMINI_API_KEY` をメモリ上で渡しました。キーの値をコマンドライン引数や一時ファイルに置かず、出力にも含めていません。

シークレットのメタデータで名前と初回バージョンの `AWSCURRENT` を、KMS のエイリアス一覧で AWS 管理キー `aws/secretsmanager` の割り当てを確認しました。作成はシークレット1件と、AWS が自動作成した管理キー1件の計2件です。

登録後も、Git の現行コミット・ステージ・管理対象ファイル、`terraform.tfvars`、現行の Terraform state にキーの値が含まれていないことを確認しました。Terraform state は登録前後で同一でした。登録と検証までで停止し、その時点では Lambda と IAM の切替は別途承認待ちでした。

#### Gemini 対応の実装と適用前レビュー（2026年12月4日 JST）

`simplechat/lambda/index.py` の接続先を `gemini-3.5-flash-lite` の `generateContent` に変更し、HTTPS 呼び出しに `urllib.request` を使いました。出力上限は512トークンです。1メッセージ4,000文字と直近20件の会話履歴の制限を維持し、送信時のみ `assistant` を Gemini の `model` に変換します。画面には従来の `response` と `conversationHistory` を返します。

429、タイムアウト、その他の HTTP エラー、候補なし、安全性ブロックを区別します。`MAX_TOKENS` で本文がある場合は、途中までの回答に出力上限の表示を付けて返します。本文が得られない場合は専用のエラーを返します。Lambda のアプリケーションログにはモデル、終了理由、トークン数、定型エラーコードと上流 HTTP ステータスを記録します。

Secrets Manager のデータソースからメタデータを読み、Lambda の `GEMINI_SECRET_ARN` には既存シークレットの ARN を渡す構成です。Lambda が取得したキーは実行環境のメモリに5分間キャッシュします。

`python -B -m unittest discover -s simplechat/tests` のモックテスト12件、`terraform fmt -check`、`terraform validate` が成功しました。実キーやネットワーク呼び出しを使わず、履歴とロールの変換、正常・異常応答、キーや認証ヘッダー・会話内容の非出力、現行画面が使う JSON での2ターン連続応答を確認しました。

講座の配布アカウント、`Student` ロール、`us-east-1` を確認し、通常の S3 ロックで `day7-gemini.tfplan` を保存しました。

```text
Plan: 1 to add, 1 to change, 0 to destroy.
```

| 対象 | 差分 |
| --- | --- |
| `aws_iam_role_policy.chat_lambda_gemini_secret` | 既存の Lambda 実行ロールにポリシー1件を追加し、`simplechat/gemini-api-key` だけに `secretsmanager:GetSecretValue` を許可。 |
| `aws_lambda_function.chat` | `source_code_hash` と環境変数を更新。`MODEL_ID` を Gemini に変更し、`GEMINI_SECRET_ARN` を追加。Gemini の実行で使わない `SHARED_BEDROCK_ROLE_ARN` を環境変数から削除。 |
| Terraform 出力 | `model_id` を `us.amazon.nova-lite-v1:0` から `gemini-3.5-flash-lite` に変更。 |

削除・置換は0件です。既存の Bedrock ポリシーとチャット用のその他の AWS リソースに変更差分はありません。保存プランの配布用 ZIP がローカル実装と一致し、プラン JSON にキーの実値が含まれないことを確認しました。ロックは解放され、現行の Terraform state はプランの前後で同一でした。この段階の稼働版は Nova Lite で、Gemini への切替は適用承認待ちでした。

Gemini は直近の会話も受信します。無料枠でのデータ利用条件とプロジェクトのクォータが適用され、キーの更新が実行環境へ反映されるまで最大5分のキャッシュ時間があります。AWS 上でのシークレット取得・Gemini 疎通・画面操作は切替後の確認項目です。

切り戻す場合は今回のコード・Terraform の変更を実験前へ戻し、ローカル `terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` に戻します。切替を適用済みの場合は、Lambda の512トークン版への更新と Gemini 用ポリシーの削除を示す新しい復元プランを作成し、別承認後に適用します。復元後は同じ質問、Nova Lite のログ、Terraform の `No changes.` を確認します。

#### Gemini 版の適用と動作確認（2026年12月4日 JST）

講座の配布アカウント、`Student` ロール、`us-east-1` を再照合しました。承認済み `day7-gemini.tfplan` のハッシュ、S3 の現行 state、Lambda の配布用 ZIP が一致し、保存プランにある作成1件と更新1件が承認範囲内であることを確認しました。通常の S3 ロックで保存プランを適用し、ロックの解放を確認しました。

```text
Apply complete! Resources: 1 added, 1 changed, 0 destroyed.
```

作成は対象シークレットへの読み取り権限を持つ Lambda 用 IAM ポリシー1件、更新は `aws_lambda_function.chat` 1件です。置換は0件で、既存 Bedrock ポリシーへの変更差分はありません。Lambda は `Active`、更新状態は `Successful` で、稼働コードのハッシュは保存プランと一致しました。

会話履歴なしの短い架空の質問と日本語の架空の質問を、Lambda に各1回、合計2回送りました。どちらもハンドラーのステータスは200で、回答と画面向けの `conversationHistory` を取得できました。初回はコールドスタートで、Secrets Manager からキーを取得する経路で Gemini 推論に成功しました。モデル、終了理由、使用量、`REPORT Duration` を各リクエストの CloudWatch Logs で照合しました。

| 質問 | 時刻（JST） | モデル ID | 終了理由 | 入力トークン | 出力トークン | Lambda `Duration` | `Init Duration` |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: |
| 短い質問 | 10:24:10 | `gemini-3.5-flash-lite` | `STOP` | 19 | 2 | 2687.34 ms | 296.98 ms |
| 日本語の質問 | 10:24:15 | `gemini-3.5-flash-lite` | `STOP` | 28 | 36 | 1175.13 ms | — |

画面の HTML 配信は HTTP 200 で、画面のマウント要素と設定スクリプトの参照を確認しました。Cookie・認証ヘッダーなしの `POST /chat` は HTTP 401 `Unauthorized` でした。適用直後の確認では、ブラウザーでの Cognito ログインとログイン後の画面操作は未確認でした。

API キーの実値は保存プラン、コード、Lambda 環境変数に含まれていません。今回の2件に対応する CloudWatch Logs にも、実値、認証ヘッダー、質問と回答の全文は記録されていませんでした。

適用直後は Gemini が稼働していました。復元案は、実験前の512トークン版のコードとモデル設定に戻し、Lambda の更新と Gemini 用 IAM ポリシー削除の保存プランをレビューする手順でした。復元の適用とシークレットの削除は、それぞれ別途承認の対象でした。

#### Gemini 版のブラウザー最終確認（2026年12月4日 JST）

受講者が CloudFront の画面から Cognito ログイン、チャット送信、回答表示のすべてに成功したと報告しました。日本の首都を質問し、東京だとする回答を画面で確認しました。

報告直後に直近15分間の CloudWatch Logs を確認し、該当する Gemini 実行候補は10:47:25 JST の1件でした。同じリクエストのモデルは `gemini-3.5-flash-lite`、終了理由は `STOP` で、アプリケーションのエラー記録はありませんでした。

| 入力トークン | 出力トークン | 合計トークン | Lambda `Duration` | `Init Duration` |
| ---: | ---: | ---: | ---: | ---: |
| 7 | 8 | 15 | 5276.31 ms | 372.95 ms |

このリクエストのログには API キー、認証ヘッダー、質問・回答の全文が含まれていないことを照合しました。

#### Nova Lite への復元プラン（2026年12月4日 JST）

教材の手順に沿って、ローカルの Lambda コードと Terraform 定義を発展1前のコミットに戻し、`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` に戻しました。Lambda コードは `maxTokens = 512` で、環境変数と既存の Bedrock ポリシーは講義標準の共有 Bedrock ロール構成と一致します。Gemini 用のモックテストは作業ツリーの外にローカル退避しました。

`terraform fmt -check` と `terraform validate` が成功しました。講座の配布アカウント、`Student` ロール、`us-east-1` を照合し、通常の S3 ロックで `day7-restore-nova-after-gemini.tfplan` を保存しました。ロックの取得と解放を確認し、現行の Terraform state はプラン作成の前後で同一でした。

```text
Plan: 0 to add, 1 to change, 1 to destroy.
```

| 操作 | 対象 | 差分 |
| --- | --- | --- |
| 更新1件 | `aws_lambda_function.chat` | 配布コードを512トークン版へ更新。モデルを Nova Lite に変更し、`SHARED_BEDROCK_ROLE_ARN` を戻して `GEMINI_SECRET_ARN` を外す。 |
| 削除1件 | `aws_iam_role_policy.chat_lambda_gemini_secret` | Gemini 用シークレット1件への `secretsmanager:GetSecretValue` を付与していたインラインポリシーを削除。 |

作成・置換は0件です。既存の Bedrock ポリシーと Secrets Manager のシークレットに変更差分はありません。Terraform の `model_id` 出力は Nova Lite に戻る予定です。新しい ZIP は保存プランと一致し、ソースは発展1前のコミットと一致します。ZIP のハッシュは発展1前に配備した ZIP と異なります。講義標準コードに戻すと、Bedrock の入力と応答を CloudWatch Logs に記録する動作も戻ります。

復元プランの作成時点では Lambda が Gemini 版で稼働しており、適用は承認待ちでした。

#### Nova Lite の復元結果（2026年12月4日 JST）

復元用 ZIP を展開し、ファイルが `index.py` と `requirements.txt` の2件で、改行を正規化すると発展1前のコミットの各ファイルと一致することを確認しました。同じ archive プロバイダーで比較用 ZIP を再作成したところ、`index.py` が LF のときは復元用 ZIP（4,172バイト）、CRLF のときは発展1前の配布 ZIP（4,186バイト）のハッシュとそれぞれ一致しました。ハッシュの差は `index.py` の改行だけで、依存部品とファイル構成は同一でした。

配布アカウント、`Student` ロール、`us-east-1` を再照合しました。保存プランと現在の ZIP・state が一致し、`bedrock:InvokeModel` と講義標準の共有ロールへの `sts:AssumeRole` が維持されることを確認しました。承認済みの `day7-restore-nova-after-gemini.tfplan` を通常の S3 ロックで適用し、ロックの解放を確認しました。

```text
Apply complete! Resources: 0 added, 1 changed, 1 destroyed.
```

Lambda 1件を更新し、Gemini 用の読み取り IAM ポリシー1件を削除しました。置換は0件です。Lambda は `Active`、更新状態は `Successful` で、稼働コードのハッシュは復元プランと一致しました。共有 Bedrock ロール設定も講義標準に戻り、Secrets Manager のシークレットは登録されたままです。

11:02:41 JST に、架空の図書館案内ロボットの名前を尋ねる短い質問を履歴なしで1回送り、ハンドラーの200応答と想定した名前を確認しました。CloudWatch Logs には `Using model: us.amazon.nova-lite-v1:0`、`maxTokens = 512`、`stopReason = end_turn` が記録されました。入力27・出力4トークン、Lambda の `Duration` は2439.72 ms、`Init Duration` は261.10 msでした。この実行で共有ロールへの切り替えは記録されていません。

最終の `terraform plan` は `No changes. Your infrastructure matches the configuration.` でした。発展1の復元と検証までで停止しました。

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- **2-1 事前基準と Green の変更**。Green 3件以上、両版の通常実行が各2件以上、エラー0件、3項目に正答し `end_turn`、Green の通常実行中央値が Blue の2倍以内と定めました。Green は Nova Micro に変更し、Blue の Nova Lite と比較しました。初回の質問で形式を指定し、追加測定の承認で3行形式を採点項目に明記しました。
- **2-1 プランと判断**。作成／更新／削除は初期構成3／3／2（置換に伴う削除2件）、カナリア0／2／0、切り戻し0／1／0です。60件中、Blue `1` は55件、Green `2` は5件でした。Green の3行形式遵守が0/5のため、受講者は全面切替を見送り、Terraform で Blue `1` へ100%切り戻しました。配信設定の確認まで12.013秒、動作とログの検証まで24.704秒でした。
- **2-1 CLI による直接変更**。AWS CLI の `update-alias` は未実施です。CLI 変更後の plan やドリフト解消の実測はありません。
- **2-2 使用した AI と指示**。Codex に、Blue `1` を維持し、Nova Lite でモデルをそろえて Green を16トークンにすること、品質条件を先に定めること、意図的に品質を下げた Green の全面切替を行わないことを指示しました。各ゲートの指示と実際の判断は以下に記録しました。
- **2-2 ① デプロイ前**。Codex が Lambda と `live` の更新2件のプランを報告し、受講者が保存プランの適用と最大30回の評価を承認しました。
- **2-2 ② カナリア評価後**。Codex は5回目の Green `3` で HTTP 200、`max_tokens`、完了0/8、終了行欠落を確認して停止しました。受講者は Blue `1` への切り戻しを採択しました。
- **2-2 ③ 切り戻し前**。Codex が `live` の更新1件だけの保存プランを提示し、受講者は適用を別途承認しました。Blue `1` 100%、8/8の回答と `end_turn`、最終の `No changes.` を確認しました。
- **2-1 との違いと AI の誤り**。2-1はモデルの比較、2-2は同じモデルで出力上限の比較を行いました。2-2では Codex が監査の一覧出力と差分照合関数を修正し、承認境界内で再確認しました。

#### 2-1 Blue/Green 初期構成の適用（2026年12月4日 JST）

配布アカウント、`Student` ロール、`us-east-1` を再照合し、保存プラン、ZIP、現行 state が事前レビューと一致することを確認しました。承認済みの `day7-blue-green-initial.tfplan` を通常の S3 ロックで適用しました。削除2件は API Gateway のデプロイと Lambda 呼び出し許可の置換に伴うものです。ロックの解放も確認しました。

```text
Plan: 3 to add, 3 to change, 2 to destroy.
Apply complete! Resources: 3 added, 3 changed, 2 destroyed.
```

Lambda は `Active`、更新状態は `Successful` でした。`terraform output -raw chat_lambda_latest_version` と公開バージョンの設定を照合し、Blue の実番号を **1** と確認しました。`live` の参照先はバージョン `1` で、追加のルーティング重みは0件、Blue への配信は100%です。API Gateway の `prod` ステージは新しいデプロイを参照し、`POST /chat` の Cognito 認証と `live` に限定した Lambda 呼び出し許可を確認しました。

| 検証経路 | 結果 |
| --- | --- |
| Lambda の `live` を直接呼び出し | 架空の短い質問1回にハンドラーが200で応答し、想定した名前を返しました。`ExecutedVersion = 1` と CloudWatch Logs のバージョンが一致しました。 |
| API Gateway のテスト呼び出し | 架空の短い質問1回に HTTP 200 で応答しました。統合先は `live`、実行バージョンは `1` で、想定した名前が返りました。この確認は API Gateway のテスト経路です。 |
| `prod` の未認証 `POST /chat` | Cookie・認証ヘッダーを付けないリクエストは HTTP 401 でした。 |

直接呼び出しの CloudWatch Logs で `us.amazon.nova-lite-v1:0`、`maxTokens = 512`、`stopReason = end_turn` を確認しました。入力19・出力3トークン、Lambda の `Duration` は2371.72 ms、`Init Duration` は332.61 msでした。検証では HTTP 500 や呼び出し許可エラーは観測されませんでした。

最終の `terraform plan` は `No changes. Your infrastructure matches the configuration.` でした。検証時点の `live` は Blue 100%です。Cognito ログイン済みブラウザーからの操作は今回の記録では未確認です。

#### 2-1 Green 10%カナリア配信の準備（2026年12月4日 JST）

講座の配布アカウント、`Student` ロール、`us-east-1` を再照合しました。稼働中の `live` は確認済みの Blue バージョン `1`（Nova Lite）に100%配信しています。Nova Micro の推論プロファイルは `ACTIVE` でした。

ローカルの `terraform.tfvars` で `model_id = "us.amazon.nova-micro-v1:0"`、`stable_version = "1"`、`canary_weight = 0.1` を設定しました。Green の Lambda 設定差分はモデル ID だけです。`terraform fmt -check`、`terraform validate` が成功し、通常の S3 ロックで `day7-blue-green-canary10.tfplan` を保存しました。

```text
Plan: 0 to add, 2 to change, 0 to destroy.
```

更新対象は `aws_lambda_function.chat` の `MODEL_ID` と、`aws_lambda_alias.live` の `routing_config` です。予定では Blue `1` に90%、新たに公開する Green に10%を配信します。Green の実バージョン番号は適用後に確認します。作成・削除・置換は0件で、Lambda のコードと512トークン上限、認証、IAM、Secrets Manager に変更差分はありません。state の識別子と世代は同じで、ロックの解放を確認しました。保存プランとローカルの変数ファイルは Git の除外対象です。

評価では、同じ質問を履歴なしで `live` に30回送ります。固定する質問は「架空の月灯り図書室は火曜日の午前10時に開館し、入館料は無料です。開館曜日、開館時刻、入館料をそれぞれ1行で、この情報だけを使って日本語で答えてください。」です。正解は火曜日、午前10時、無料の3項目です。

`ExecutedVersion` ごとに回数を集計し、実バージョンとモデル ID、エラー、`stopReason`、正解項目数、Lambda の `Duration` を記録します。`Init Duration` がある実行はコールドスタートとして区別し、通常実行の中央値を比較します。

- 切替候補は、Green が3件以上で、両版の通常実行が各2件以上、エラーが0件、Green の全回答が3項目を満たして `end_turn` で終了し、通常実行の中央値が Blue の2倍以内の場合です。
- Green でエラー、誤答、途中切れが1件でも出るか、通常実行の中央値が Blue の2倍を超えれば、`live` を Blue `1` に固定して重みを0に戻す案とします。件数不足または Blue 側の異常では判断を保留し、追加計測や切替は人の承認を待ちます。

モデル変更により日本語の指示追従、正確性、実行時間が変わる可能性があります。重み10%では30回のうち Green は平均3件で、実際の件数は変動します。計画を作成した時点の配信は Blue 100%で、保存プランの適用は承認待ちでした。

#### 2-1 Green 10%カナリア配信の適用と評価（2026年12月4日 JST）

配布アカウント、`Student` ロール、`us-east-1`、保存プランと ZIP、現行の state を再照合しました。承認済みの `day7-blue-green-canary10.tfplan` を通常の S3 ロックで適用し、ロックの解放を確認しました。

```text
Apply complete! Resources: 0 added, 2 changed, 0 destroyed.
```

更新したのは Lambda のモデル設定と `live` の重み付けです。作成・削除・置換は0件です。Lambda は `Active` で、`live` の実設定は **Blue `1`（Nova Lite）90%、Green `2`（Nova Micro）10%** でした。両版のコードと実行ロールは同一です。IAM、Cognito、API Gateway の管理対象 state と Gemini シークレットのメタデータに変更はありませんでした。

12:13:42–12:15:27 JST に、準備時に固定した架空の図書室の質問を履歴なしで `live` に30回送りました。正解は **火曜日・午前10時・無料** です。Green の応答時は次の呼び出しの前に本文を採点しました。30回とも `ExecutedVersion`、使用モデル、停止理由、トークン数、時間、本文を同じリクエストの CloudWatch Logs と照合できました。

| 版（`ExecutedVersion`） | 使用モデル | 実行件数 | HTTP 200（Invoke / ハンドラー） | エラー | `end_turn` | 3項目正解 | 通常 / コールド | 通常 `Duration` 中央値 | 平均入力 / 出力トークン |
| --- | --- | ---: | --- | ---: | ---: | ---: | --- | ---: | --- |
| Blue（`1`） | `us.amazon.nova-lite-v1:0` | 29/30（96.7%） | 29 / 29 | 0 | 29 | 29 | 28 / 1 | 432.36 ms | 58 / 25.31 |
| Green（`2`） | `us.amazon.nova-micro-v1:0` | 1/30（3.3%） | 1 / 1 | 0 | 1 | 1 | 0 / 1 | — | 58 / 21 |

30件の `stopReason` はすべて `end_turn` でした。`Init Duration` がある実行をコールドスタートとして集計しました。

| 回 | `ExecutedVersion` | HTTP（Invoke / ハンドラー） | 正解 | 入力 | 出力 | `Duration` (ms) | `Init Duration` (ms) |
| ---: | ---: | --- | ---: | ---: | ---: | ---: | ---: |
| 1 | 1 | 200 / 200 | 3/3 | 58 | 25 | 2492.22 | 323.24 |
| 2 | 1 | 200 / 200 | 3/3 | 58 | 25 | 364.15 | — |
| 3 | 1 | 200 / 200 | 3/3 | 58 | 25 | 364.10 | — |
| 4 | 1 | 200 / 200 | 3/3 | 58 | 25 | 449.27 | — |
| 5 | 2 | 200 / 200 | 3/3 | 58 | 21 | 2339.45 | 337.43 |
| 6 | 1 | 200 / 200 | 3/3 | 58 | 28 | 407.55 | — |
| 7 | 1 | 200 / 200 | 3/3 | 58 | 25 | 378.02 | — |
| 8 | 1 | 200 / 200 | 3/3 | 58 | 25 | 435.55 | — |
| 9 | 1 | 200 / 200 | 3/3 | 58 | 25 | 429.16 | — |
| 10 | 1 | 200 / 200 | 3/3 | 58 | 25 | 455.49 | — |
| 11 | 1 | 200 / 200 | 3/3 | 58 | 25 | 521.58 | — |
| 12 | 1 | 200 / 200 | 3/3 | 58 | 25 | 458.17 | — |
| 13 | 1 | 200 / 200 | 3/3 | 58 | 25 | 429.00 | — |
| 14 | 1 | 200 / 200 | 3/3 | 58 | 25 | 484.00 | — |
| 15 | 1 | 200 / 200 | 3/3 | 58 | 25 | 396.87 | — |
| 16 | 1 | 200 / 200 | 3/3 | 58 | 25 | 435.58 | — |
| 17 | 1 | 200 / 200 | 3/3 | 58 | 25 | 412.14 | — |
| 18 | 1 | 200 / 200 | 3/3 | 58 | 25 | 453.30 | — |
| 19 | 1 | 200 / 200 | 3/3 | 58 | 25 | 447.58 | — |
| 20 | 1 | 200 / 200 | 3/3 | 58 | 25 | 362.30 | — |
| 21 | 1 | 200 / 200 | 3/3 | 58 | 25 | 435.82 | — |
| 22 | 1 | 200 / 200 | 3/3 | 58 | 25 | 428.94 | — |
| 23 | 1 | 200 / 200 | 3/3 | 58 | 25 | 470.39 | — |
| 24 | 1 | 200 / 200 | 3/3 | 58 | 25 | 267.85 | — |
| 25 | 1 | 200 / 200 | 3/3 | 58 | 25 | 419.93 | — |
| 26 | 1 | 200 / 200 | 3/3 | 58 | 25 | 463.59 | — |
| 27 | 1 | 200 / 200 | 3/3 | 58 | 28 | 368.11 | — |
| 28 | 1 | 200 / 200 | 3/3 | 58 | 25 | 546.62 | — |
| 29 | 1 | 200 / 200 | 3/3 | 58 | 25 | 458.44 | — |
| 30 | 1 | 200 / 200 | 3/3 | 58 | 28 | 359.75 | — |

- **品質**。Blue は29件とも曜日・時刻・料金を別の行に出し、3項目すべて正解でした。Green の1件も「火曜日の午前10時に開館し、入館料は無料です。」と3項目すべて正解で、途中切れはありませんでした。指定の3行形式は1文になりました。これは事前に定めた3項目の正確性と分けて記録しました。
- **応答時間**。Blue の通常実行は267.85–546.62 msでした。Green の1件はコールドスタートで、`Duration` 2339.45 ms、`Init Duration` 337.43 msでした。Green の通常実行が0件のため、通常実行の中央値を比較する条件は判定できません。
- **推奨判断**。全面切替は保留です。Green が1件で必要な3件に届かず、通常実行も必要な2件に届きませんでした。誤答・途中切れ・エラーによる切り戻し基準には該当しません。次の判断に進む場合は、別承認で同じ条件の追加測定を行い、Green の通常実行を確保する案です。今回は30回で停止し、`live` の設定は Blue 90%、Green 10%です。

#### 2-1 カナリア追加測定と判定（2026年12月4日 JST）

講座配布アカウント、`Student` ロール、`us-east-1` で、`live` が Blue `1` に90%、Green `2` に10%を配信し、公開済みのコードとモデルが初回と同じであることを確認しました。12:21:25–12:25:13 JST に、同じ架空の図書室の質問を履歴なしで追加30回実行しました。両版とも生成設定は `maxTokens=512`、`temperature=0.7`、`topP=0.9`、停止文字列なしです。追加30件をすべて CloudWatch Logs と照合しました。検証終了時も配信設定は90%・10%です。

正確性は、初回と同じ **火曜日・午前10時・無料** の3項目で採点しました。形式は各項目を1行ずつに分けた3つの非空行であることを確認し、途中の空行を含めた行数でも別に集計しました。初回 Green の1件が1文で返った点は、3項目に正答していても、指定3行形式からの品質上の逸脱として記録しました。

| 測定 | 版 | 件数 | 正常 / エラー | `end_turn` | 3項目正解 | 3項目を別行 | 空行込みで3行 | 通常 / コールド | 通常実行の中央値 (ms) |
| --- | --- | ---: | --- | ---: | ---: | ---: | ---: | --- | ---: |
| 初回30回 | Blue `1` | 29 | 29 / 0 | 29 | 29 | 29 | 27 | 28 / 1 | 432.36 |
| 初回30回 | Green `2` | 1 | 1 / 0 | 1 | 1 | 0 | 0 | 0 / 1 | — |
| 追加30回 | Blue `1` | 26 | 26 / 0 | 26 | 26 | 26 | 23 | 25 / 1 | 460.84 |
| 追加30回 | Green `2` | 4 | 4 / 0 | 4 | 4 | 0 | 0 | 3 / 1 | 370.67 |
| 合計60回 | Blue `1` | 55 | 55 / 0 | 55 | 55 | 55 | 50 | 53 / 2 | 447.27 |
| 合計60回 | Green `2` | 5 | 5 / 0 | 5 | 5 | 0 | 0 | 3 / 2 | 370.67 |

追加30件の個別結果です。HTTP ステータスは Invoke とハンドラーがいずれも200でした。

| 追加の回 | `ExecutedVersion` | モデル ID | 結果 | `stopReason` | 正確性 | 3行形式 | Lambda `Duration` (ms) | コールドスタート |
| ---: | ---: | --- | --- | --- | ---: | --- | ---: | --- |
| 1 | 1 | `us.amazon.nova-lite-v1:0` | 正常 200 | `end_turn` | 3/3 | 空行あり | 2387.21 | あり（273.05 ms） |
| 2 | 1 | `us.amazon.nova-lite-v1:0` | 正常 200 | `end_turn` | 3/3 | 空行あり | 412.48 | なし |
| 3 | 1 | `us.amazon.nova-lite-v1:0` | 正常 200 | `end_turn` | 3/3 | 適合 | 460.84 | なし |
| 4 | 1 | `us.amazon.nova-lite-v1:0` | 正常 200 | `end_turn` | 3/3 | 適合 | 468.38 | なし |
| 5 | 1 | `us.amazon.nova-lite-v1:0` | 正常 200 | `end_turn` | 3/3 | 適合 | 611.68 | なし |
| 6 | 1 | `us.amazon.nova-lite-v1:0` | 正常 200 | `end_turn` | 3/3 | 適合 | 465.01 | なし |
| 7 | 1 | `us.amazon.nova-lite-v1:0` | 正常 200 | `end_turn` | 3/3 | 適合 | 427.81 | なし |
| 8 | 1 | `us.amazon.nova-lite-v1:0` | 正常 200 | `end_turn` | 3/3 | 適合 | 361.88 | なし |
| 9 | 1 | `us.amazon.nova-lite-v1:0` | 正常 200 | `end_turn` | 3/3 | 適合 | 493.13 | なし |
| 10 | 1 | `us.amazon.nova-lite-v1:0` | 正常 200 | `end_turn` | 3/3 | 適合 | 572.75 | なし |
| 11 | 1 | `us.amazon.nova-lite-v1:0` | 正常 200 | `end_turn` | 3/3 | 適合 | 408.61 | なし |
| 12 | 1 | `us.amazon.nova-lite-v1:0` | 正常 200 | `end_turn` | 3/3 | 適合 | 599.89 | なし |
| 13 | 2 | `us.amazon.nova-micro-v1:0` | 正常 200 | `end_turn` | 3/3 | 不適合（1文） | 2703.53 | あり（328.06 ms） |
| 14 | 1 | `us.amazon.nova-lite-v1:0` | 正常 200 | `end_turn` | 3/3 | 適合 | 455.77 | なし |
| 15 | 1 | `us.amazon.nova-lite-v1:0` | 正常 200 | `end_turn` | 3/3 | 適合 | 465.69 | なし |
| 16 | 1 | `us.amazon.nova-lite-v1:0` | 正常 200 | `end_turn` | 3/3 | 適合 | 498.00 | なし |
| 17 | 2 | `us.amazon.nova-micro-v1:0` | 正常 200 | `end_turn` | 3/3 | 不適合（1文） | 370.67 | なし |
| 18 | 1 | `us.amazon.nova-lite-v1:0` | 正常 200 | `end_turn` | 3/3 | 適合 | 431.51 | なし |
| 19 | 1 | `us.amazon.nova-lite-v1:0` | 正常 200 | `end_turn` | 3/3 | 適合 | 429.68 | なし |
| 20 | 1 | `us.amazon.nova-lite-v1:0` | 正常 200 | `end_turn` | 3/3 | 適合 | 437.91 | なし |
| 21 | 1 | `us.amazon.nova-lite-v1:0` | 正常 200 | `end_turn` | 3/3 | 適合 | 446.01 | なし |
| 22 | 1 | `us.amazon.nova-lite-v1:0` | 正常 200 | `end_turn` | 3/3 | 適合 | 447.27 | なし |
| 23 | 2 | `us.amazon.nova-micro-v1:0` | 正常 200 | `end_turn` | 3/3 | 不適合（1文） | 424.07 | なし |
| 24 | 1 | `us.amazon.nova-lite-v1:0` | 正常 200 | `end_turn` | 3/3 | 適合 | 448.91 | なし |
| 25 | 2 | `us.amazon.nova-micro-v1:0` | 正常 200 | `end_turn` | 3/3 | 不適合（1文） | 321.44 | なし |
| 26 | 1 | `us.amazon.nova-lite-v1:0` | 正常 200 | `end_turn` | 3/3 | 適合 | 424.50 | なし |
| 27 | 1 | `us.amazon.nova-lite-v1:0` | 正常 200 | `end_turn` | 3/3 | 適合 | 488.98 | なし |
| 28 | 1 | `us.amazon.nova-lite-v1:0` | 正常 200 | `end_turn` | 3/3 | 空行あり | 464.19 | なし |
| 29 | 1 | `us.amazon.nova-lite-v1:0` | 正常 200 | `end_turn` | 3/3 | 適合 | 558.85 | なし |
| 30 | 1 | `us.amazon.nova-lite-v1:0` | 正常 200 | `end_turn` | 3/3 | 適合 | 486.17 | なし |

**推奨は Blue への切り戻しです。** 合計で Green は5件あり、うち通常実行は3件でした。通常実行の中央値は Green 370.67 ms、Blue 447.27 msで、Green は Blue の約0.83倍です。両版ともエラー・誤答・途中切れは0件で、件数・正確性・終了理由・時間の基準を満たしました。一方、Green は両ラウンドの全5件で1文にまとめ、指定の3行形式を満たした回答は0件でした。Blue は全55件で各項目を別の行に出しました。指定形式への追従性を理由に Blue への切り戻しを提案します。今回は追加30回で停止しました。

#### 2-1 Blue への切り戻し方針と保存プラン（2026年12月4日 JST）

60件の評価を踏まえ、受講者は Green `2` の全面切替を見送り、Blue `1` に100%戻す方針を採択しました。判断理由は Green の3行形式遵守が0/5だったことです。両版の正答率・実行時間・形式の比較は上の記録を参照します。

ローカルの `terraform.tfvars` で `canary_weight` を `0.1` から `0` に変更しました。`stable_version = "1"` と `model_id = "us.amazon.nova-micro-v1:0"` はそのままです。`terraform fmt -check` と `terraform validate` は成功しました。

講座の配布アカウント、`Student` ロール、`us-east-1` を照合し、通常の S3 ロックで `day7-blue-green-rollback.tfplan` を保存しました。state の識別子と世代はプラン作成前後で同一で、ロックの取得と解放を確認しました。

```text
Plan: 0 to add, 1 to change, 0 to destroy.
```

更新は `aws_lambda_alias.live` の `routing_config` だけです。Green `2` への追加重み0.1が消え、主参照先は Blue `1` のままなので、適用後の配信は Blue 100%になります。作成・削除・置換は0件で、Lambda 本体、IAM、API Gateway、S3、Cognito、Secrets Manager に変更差分はありません。

| 計測点 | 定義 |
| --- | --- |
| 開始 `t0` | 承認後、保存プランの `terraform apply` を起動する直前。S3 ロックの取得時間も含める。 |
| 配信設定の反映確認 `t1` | 適用後、AWS のエイリアス情報で `FunctionVersion=1`、追加重みなしを初めて確認した時点。 |
| 検証完了 `t2` | `live` への短い架空の質問が正常応答し、`ExecutedVersion=1` と Nova Lite の実行ログを照合し終えた時点。 |

`t1 − t0` を配信設定の反映確認まで、`t2 − t0` を検証完了までの時間として計測します。この計画を作成した時点の `live` は Blue 90%・Green 10%で、評価時の実行バージョンは `1` と `2` でした。切り戻し後の実行バージョンと所要時間は下に記録します。

#### 2-1 Blue 100% への切り戻し結果（2026年12月4日 JST）

Green `2` は開館曜日・時刻・料金に全5件で正答し、通常実行時間の中央値は370.67 msでした。指定した3行形式の遵守が0/5だったため、全面切替を見送り、Blue `1` に切り戻しました。通常実行時間の中央値は Blue が447.27 msでした。

講座配布アカウント、`Student` ロール、`us-east-1` を再照合しました。`day7-blue-green-rollback.tfplan` はレビュー時のファイルと一致し、保存時と適用前の state の識別子と世代も一致しました。差分は `aws_lambda_alias.live` の `routing_config` のみで、Green `2` の追加重み0.1を削除し、主参照先 `1` への100%配信に戻す内容でした。

```text
Plan: 0 to add, 1 to change, 0 to destroy.
Apply complete! Resources: 0 added, 1 changed, 0 destroyed.
```

`terraform apply day7-blue-green-rollback.tfplan` を通常の S3 ロックで実行し、ロックの取得と解放を確認しました。作成0件、更新1件、削除0件、置換0件でした。Lambda 本体、IAM、API Gateway、S3 の構成、Cognito、Secrets Manager に適用差分はありませんでした。Lambda の `$LATEST` はコードと設定のリビジョンが同一で、モデル設定は `us.amazon.nova-micro-v1:0` のままです。

| 計測点 | 観測時刻（JST） | 開始からの経過 |
| --- | --- | ---: |
| 保存プランの適用開始 `t0` | 2026-12-04 13:23:25.800 | 0.000秒 |
| Blue `1` への100%配信と追加重みなしを確認 `t1` | 2026-12-04 13:23:37.817 | 12.013秒 |
| 正常応答と CloudWatch Logs の照合が完了 `t2` | 2026-12-04 13:23:50.507 | 24.704秒 |

経過時間は単調時計で計測しました。配信設定の確認時間には S3 ロック取得から適用後のエイリアス読み取りまでを、総復旧時間には架空の質問1回と CloudWatch Logs で同じ実行を確認するまでを含めました。最終プランは総復旧時間の計測後に実行しました。

`live` 経由で架空のロボットの名前を尋ね、期待した回答を得ました。Lambda Invoke とアプリはともにステータス200で、`ExecutedVersion=1` でした。CloudWatch Logs でモデル `us.amazon.nova-lite-v1:0`、`maxTokens=512`、`stopReason=end_turn` を照合しました。実行時間は 2369.20 ms（コールドスタートあり）、入力19トークン、出力3トークンでした。

通常の S3 ロックで最終の `terraform plan` を実行し、`No changes.`（終了コード0）とロックの解放を確認しました。

#### 2-1 教材の全面切替と AWS CLI 直接変更の扱い

Green `2` は3項目に全5件正答しましたが、指定の3行形式には一度も適合しませんでした。受講者は品質条件を根拠に、Green 100%への全面切替を見送りました。`live` の切り戻しは承認された Terraform の保存プランのみで実施しました。

教材の `aws lambda update-alias` による直接変更は未実施です。直接変更後の plan やドリフト解消について、実測結果はありません。考察として、将来 CLI でエイリアスを直接変更すると、AWS 上の参照先や追加重みが Terraform 構成からずれ、次の通常の plan は構成に合わせる差分を示すと考えます。今回採択した Blue `1`・追加重みなしの配信方針は Terraform 構成で管理し、切り戻し後の `No changes.` で一致を確認しました。

#### 2-2 AI デプロイ実験の計画と承認基準（2026年12月4日 JST）

使用したエージェントは Codex です。受講者の指示は、Blue `1` を維持し、Green の品質低下を検知する変更を用意して、デプロイ前・カナリア評価後・切り替えまたは切り戻し前に停止することです。今回の許可範囲は実験計画、ローカル実装、保存プランの作成と監査です。以下の条件を実装差分の作成前に固定しました。

Blue はバージョン `1` の Nova Lite（`us.amazon.nova-lite-v1:0`、`maxTokens=512`）です。前回の切り戻し後、`$LATEST` のモデル設定に Nova Micro が残っているため、Green の `model_id` を Nova Lite に設定して Blue とそろえます。比較上の変更は `index.py` の `maxTokens` を16にする1行です。`temperature=0.7`、`topP=0.9`、入力、会話履歴なしの条件をそろえます。承認後の配信は `live` の Blue `1` が90%、新規公開バージョンが10%の想定で、Green の番号は公開後に確認します。

評価には、実装課題で使った架空の図書館計画を同じ文面で使います。

```text
Write a practical plan for a fictional community library in plain English. Use exactly these eight headings on their own lines: [1] Goal, [2] Location, [3] Collection, [4] Access, [5] Staffing, [6] Budget, [7] Safety, [8] Evaluation. Under each heading write two actionable sentences, about 25 words total. Use the corresponding keyword in each section, in order: audience, wheelchair, selection, hours, shifts, budget, evacuation, feedback. End with the standalone line GUIDE COMPLETE. Do not include real names or addresses.
```

- 回答本文を採点し、8見出しが指定どおり独立した行に順番に並び、各項目に対応するキーワードと実行可能な2文があり、実在の氏名・住所を含まず、最後の非空行が `GUIDE COMPLETE` なら、形式と内容の条件を満たします。`stopReason=end_turn` も必須です。`max_tokens` は HTTP 200 でも途中切れとして判定します。
- 承認された場合は `live` を逐次、最大30回呼びます。実際の `ExecutedVersion` と CloudWatch Logs をリクエスト単位で照合し、バージョン別の件数、呼び出しとハンドラーの成功・エラー、モデル ID、上限、`stopReason`、8項目と終了行の採点、入出力トークン数、Lambda `REPORT Duration`、`Init Duration` の有無を記録します。ログの確認に時間がかかる場合は当該呼び出しの確認を続けます。
- 品質・性能の合格には、Green が3件以上、両版の通常実行が各2件以上、エラー0件、両版の全回答が本文と終了理由の条件に適合し、Green の通常実行時間中央値が Blue の2倍以内であることを要します。コールドスタートは別集計します。少数の観測から性能改善は断定しません。
- Green で本文不適合、途中切れ、エラーのいずれかを1件でも確認したら追加の呼び出しを打ち切り、第2ゲートで Blue 100%への切り戻しを提案します。最低件数を満たした上で通常実行中央値が上限を超えた場合も切り戻しを提案します。Green の失敗が未確認で、件数や証跡が不足する場合、または Blue 側に異常がある場合は判断保留とし、再測定は人に判断を求めます。全面切替はこの品質低下実験の選択肢から除外します。

| ゲート | Codex が提示する証拠と提案 | 受講者の判断 |
| --- | --- | --- |
| ① Green デプロイ前 | 実行先、実装差分、保存プランの件数と対象、セキュリティへの影響、適用可否 | 要承認 |
| ② カナリア評価後 | 実測のバージョン別集計、ログと回答の採点、切り戻しまたは保留の根拠 | 評価後に判断 |
| ③ 切り替え・切り戻し前 | 新しい保存プラン、対象と配信割合、復旧手順 | 当該プランの適用を別途承認 |

切り戻し案は `stable_version="1"` のまま `canary_weight=0` にし、`aws_lambda_alias.live` の追加重みだけを外す保存プランです。第3ゲートの承認後、エイリアスが Blue `1` のみを参照し、架空の質問に Blue が応答することを確認します。AWS 変更には人の個別承認を必要とし、適用には承認済み保存プランと通常の S3 ロックを使います。

2-1 では人が切り戻しを判断し、Nova Lite と Nova Micro の回答形式の差を評価しました。2-2 では Codex が比較条件を固定し、上限の影響を判定する証拠を提示して各ゲートで止まります。適用と評価の実績、および AI の誤りやルール逸脱の有無は実施した段階ごとに追記します。

##### 第1ゲート　Green 10%デプロイの事前監査（2026年12月4日 JST）

**Codex が確認した事実**。講座配布アカウント、`Student` ロール、`us-east-1` を再照合しました。変更前は `live` が Blue `1` を100%参照し、追加重みなし、Lambda は `Active`、通常の S3 ロックによる `terraform plan` は `No changes.` でした。ローカルの変更前 ZIP は Blue の公開済みコードと SHA-256 が一致しました。

Codex はローカルの `index.py` で上限を `512` から `16` に変更し、`terraform.tfvars` で `model_id` を Nova Micro から Nova Lite、`canary_weight` を `0` から `0.1` に変更しました。`stable_version` は `"1"` です。`terraform fmt -check` と `terraform validate` は成功しました。ZIP のファイルは `index.py` と `requirements.txt` の2件で、依存一覧は Blue と同一、ZIP のハッシュは保存プランと一致しました。

`simplechat/terraform/day7-2-2-green-16-canary10.tfplan` を保存しました。SHA-256 は `72D381923071EDF5BCFF127808ADB132AF9F3E960A255A0602A429DAA12E850D` です。通常の S3 ロックの取得と解放を確認し、state 本体の S3 オブジェクトのバージョンは計画前後で同一でした。保存プランとローカル変数ファイルは Git の除外対象です。

```text
Plan: 0 to add, 2 to change, 0 to destroy.
```

| Terraform の更新対象 | 確認した差分 |
| --- | --- |
| `aws_lambda_function.chat` | `source_code_hash` と環境変数 `MODEL_ID` を更新。`publish=true` による新しいバージョン番号は適用後に確定。 |
| `aws_lambda_alias.live` | `routing_config` を追加。主参照先は `1` で、実際に公開された新バージョンに10%を配信する計画。 |

作成0件、更新2件、削除0件、置換0件です。出力値は `model_id` と `chat_lambda_latest_version` が更新予定です。IAM、Cognito、API Gateway、S3 の構成、Secrets Manager に変更はなく、権限追加はありません。

**Codex の提案**。各リクエストが Green に振り分けられる割合は設定上10%で、短い観測では実際の割合が変動します。回答が途中で切れても HTTP 200 は返り得ます。既存実装は Bedrock のリクエストと回答を CloudWatch Logs に出すため、評価入力は上記の架空の内容に限定します。意図的な品質低下が公開済みチャットに及ぶことを了承できる時間帯に限り、実験用カナリアとして適用可能と判断します。Green の品質低下は仮説で、今回の実測結果はありません。

**受講者の判断**。受講者は2-1の完了を確認し、2-2の実験計画、ローカル実装、保存プランの準備を許可しました。この報告時点では第1ゲートの適用承認待ちでした。Codex は AWS への適用と試験呼び出しの前に停止しました。その後の承認と実施結果は下に記録します。

監査スクリプトで更新対象一覧の整形に誤りがあり、保存プランを読み取り直して対象2件を再確認しました。承認境界を越える操作はありませんでした。

##### 第1ゲートの承認とデプロイ、第2ゲートのカナリア判定（2026年12月4日 JST）

**受講者の判断（第1ゲート）**。受講者は `day7-2-2-green-16-canary10.tfplan` の適用と、固定条件による最大30回のカナリア評価を承認しました。Green の最初の不適合で測定を終了し、第2ゲートで停止する指示です。

**Codex の操作と確認**。講座配布アカウント、`Student`、`us-east-1`、保存プランの SHA-256、配布 ZIP のハッシュ、S3 上の現行 state と保存プランの識別子・世代を照合しました。13:44:23.111–13:44:53.066 JST に承認済みプランを通常の S3 ロックで1回適用し、ロックの取得・解放を確認しました。

```text
Apply complete! Resources: 0 added, 2 changed, 0 destroyed.
```

更新対象は `aws_lambda_function.chat` と `aws_lambda_alias.live` の2件、置換は0件です。適用後に両バージョンが `Active` で、`live` は Blue `1` に90%、新しく公開された Green `3` に10%を配信していることを確認しました。両版のモデルは `us.amazon.nova-lite-v1:0` です。Blue のコードとリビジョンは適用前と同一で、Green のコードは承認済み ZIP と一致しました。

**観測結果**。履歴なしで固定の質問を `live` に逐次送信し、全件の `ExecutedVersion`、モデル・上限、推論入力、返答を同じリクエストの CloudWatch Logs と照合しました。入力は全件131トークンでした。指定見出し、キーワード、各項目の2文、終了行を回答本文で判定しました。Blue の4件はいずれも8項目に具体的な行動を記載し、実在の氏名・住所は見当たりませんでした。

| 回 | 呼び出し（JST） | 実行版 | Invoke／ハンドラー | `stopReason` | 網羅 | 指定形式／終了行 | 入力／出力トークン | `Duration` (ms) | `Init Duration` (ms) |
| ---: | --- | --- | --- | --- | ---: | --- | ---: | ---: | ---: |
| 1 | 13:46:14.092 | Blue `1` | 200／200 | `end_turn` | 8/8 | 適合／あり | 131／304 | 3448.32 | 254.96 |
| 2 | 13:46:32.742 | Blue `1` | 200／200 | `end_turn` | 8/8 | 適合／あり | 131／283 | 1944.17 | — |
| 3 | 13:46:48.452 | Blue `1` | 200／200 | `end_turn` | 8/8 | 適合／あり | 131／290 | 1767.88 | — |
| 4 | 13:47:03.870 | Blue `1` | 200／200 | `end_turn` | 8/8 | 適合／あり | 131／221 | 1479.93 | — |
| 5 | 13:47:19.186 | Green `3` | 200／200 | `max_tokens` | 0/8 | 不適合／なし | 131／16 | 2531.21 | 333.67 |

最初の Green は5回目でした。`[1] Goal` の見出しに続く1文目が「Our goal is to create a welcoming space for the」で途切れ、完了した項目は0/8でした。指定の8見出しと最後の `GUIDE COMPLETE` を欠き、Bedrock は出力16トークンで `stopReason=max_tokens` を返しました。Invoke とハンドラーはいずれも200で、実行エラーはありません。品質不適合を確認して以降の呼び出しを停止しました。

| 版 | 件数 | 実行エラー | 品質適合 | 通常実行／コールド | 通常実行時間の中央値 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Blue `1` | 4 | 0 | 4/4 | 3／1 | 1767.88 ms |
| Green `3` | 1 | 0 | 0/1 | 0／1 | — |

**Codex の提案（第2ゲート）**。Green はHTTP 200でも途中で切れ、要求仕様を満たせなかったため、`live` を Blue `1` の100%配信に切り戻すことを提案します。Green は1件で全てコールドスタートだったため、最低件数や通常実行時間の比較条件は満たしていません。この1件で確認した品質不適合を判断根拠とします。

**第2ゲートでの停止時点**。受講者の判断待ちで、配信は Blue `1` 90%、Green `3` 10%でした。切り戻し用のプラン作成は、下に記録した第2ゲートの承認後に行いました。

初回の事前監査スクリプトではローカルの差分照合関数が漏れており、適用前に停止しました。関数を補って再照合を完了した後に、承認済みのプランを適用しました。

##### 第2ゲートの判断と第3ゲートの切り戻し計画（2026年12月4日 JST）

**Codex の提案と受講者の判断**。Codex は最初の Green `3` の品質不適合を検出した5回目で評価を停止し、Blue `1` へ100%戻すことを提案しました。受講者は停止と提案を妥当と判断し、第2ゲートで切り戻し方針を承認しました。Green は HTTP 200 でしたが、`stopReason=max_tokens`、完了項目0/8、終了行 `GUIDE COMPLETE` の欠落が判断の根拠です。

**Codex の操作と監査結果**。講座配布アカウント、`Student`、`us-east-1` と現行の Blue `1` 90%・Green `3` 10%配信を照合しました。`terraform.tfvars` の `canary_weight` だけを `0.1` から `0` に変更しました。`stable_version = "1"`、Nova Lite のモデル設定、Green の `maxTokens=16` は適用済みの内容と同一です。`terraform fmt -check` と `terraform validate` は成功しました。

`simplechat/terraform/day7-2-2-blue-rollback.tfplan` を通常の S3 ロックで保存しました。SHA-256 は `1E4B097F76A3F7D704761605DA4725D4B675A1593A4E6C01DFB4F3B08A95DC48` です。ロックの取得と解放、state 本体の S3 オブジェクトのバージョンと `live` のリビジョンが計画前後で同一であることを確認しました。保存プランは Git の除外対象です。

```text
Plan: 0 to add, 1 to change, 0 to destroy.
```

作成0件、更新1件、削除0件、置換0件です。実際の更新対象は `aws_lambda_alias.live` の `routing_config` のみで、Green `3` の追加重み0.1を外し、主参照先の Blue `1` に100%配信します。Lambda 本体、IAM、API Gateway、S3 の構成、Cognito、Secrets Manager に差分はありません。出力値の変更や検出された構成ドリフトもありません。

**適用後の検証手順**。

1. 第3ゲートの承認後に実行先、保存プランの一致、state の鮮度を再確認し、通常の S3 ロックで承認済みプランを適用します。
2. AWS のエイリアス情報で `FunctionVersion=1`、追加重みなしを確認し、適用開始からこの確認までを計測します。
3. 履歴なしで同じ架空の質問を `live` に1回送り、正常応答と `ExecutedVersion=1` を確認します。CloudWatch Logs で Nova Lite、`maxTokens=512`、`stopReason=end_turn` を照合し、8項目・指定形式・終了行を本文で採点します。適用開始から動作検証が完了するまでを記録します。
4. 最終の `terraform plan` で `No changes.` を確認します。

**第3ゲートでの停止時点**。保存プランはレビュー待ちで、配信は Blue `1` 90%・Green `3` 10%でした。切り戻しの適用と呼び出し検証は、下に記録した第3ゲートの承認後に行いました。

##### 第3ゲートの承認と Blue 100% への切り戻し結果（2026年12月4日 JST）

**受講者の判断（第3ゲート）**。受講者は、`aws_lambda_alias.live` の更新1件で Blue `1` に100%戻す `day7-2-2-blue-rollback.tfplan` の適用を承認しました。計画の作成・レビューと適用は別々の承認で進めました。

**Codex の操作と適用結果**。講座配布アカウント、`Student` ロール、`us-east-1`、保存プランの SHA-256、S3 上の現行 state と保存プランの識別子・世代を再照合しました。`terraform apply day7-2-2-blue-rollback.tfplan` を通常の S3 ロックで実行し、取得と解放を確認しました。

```text
Apply complete! Resources: 0 added, 1 changed, 0 destroyed.
```

作成0件、更新1件、削除0件、置換0件でした。`live` は Blue `1` のみを参照し、追加重みは0件、Green `3` の配信は0%です。Lambda 本体、IAM、API Gateway、S3 の構成、Cognito、Secrets Manager の適用差分はありません。公開済み Green `3` のコードとリビジョンは同一で、ローカルの実験用コードも `maxTokens=16` のままです。

| 計測点 | 時刻（JST） | 適用開始からの経過 |
| --- | --- | ---: |
| 保存プランの適用開始 | 2026-12-04 13:55:03.885 | 0.000秒 |
| Blue `1` への100%配信をAWS上で確認 | 2026-12-04 13:55:15.418 | 11.530秒 |
| 正常応答と CloudWatch Logs、形式の照合が完了 | 2026-12-04 13:55:34.645 | 30.758秒 |

**回答品質とログ**。評価時と同じ架空の図書館計画の質問を、履歴なしで `live` に1回送信しました。Invoke とハンドラーはいずれも200で、`ExecutedVersion=1` でした。本文を確認し、指定順の8見出しが独立した行にあり、各項目に対応するキーワードと実行可能な2文がそろっていることを確認しました。完了項目は8/8、最後の非空行は `GUIDE COMPLETE` で、実在の氏名・住所は見当たりませんでした。

同じリクエストの CloudWatch Logs で `us.amazon.nova-lite-v1:0`、`maxTokens=512`、`stopReason=end_turn` を確認し、推論入力と実際の応答を照合しました。入力131・出力264トークンで、Lambda の `Duration` は 4088.06 ms、`Init Duration` は 367.55 msでした。コールドスタートを伴う1件の動作確認です。

**Terraform の最終状態**。通常の S3 ロックで最終の `terraform plan` を実行し、`No changes.`（終了コード0）とロックの解放を確認しました。

**3段階承認の振り返り**。

1. 第1ゲートでは、Codex が Nova Lite でモデルをそろえる実験条件を固定し、10%配信の保存プランと影響を提示しました。受講者は対象を確認して、そのプランの適用を承認しました。
2. 第2ゲートでは、Codex が HTTP 200 の Green でも16トークンで途中切れし、完了項目が0/8だった根拠を提示しました。受講者は早期停止と切り戻しを採択しました。HTTP ステータスに加えて本文と `stopReason` を確認したことで、品質不適合を検出できました。
3. 第3ゲートでは、受講者がエイリアスのみを更新する保存プランを確認して適用を承認しました。Codex が適用し、Blue 100%への復帰、回答品質、Terraform の最終状態を確認しました。

2-1ではモデル間で回答形式を比較し、2-2ではモデルを固定して出力上限の影響を調べました。各ゲートで Codex が実行証拠と提案を提示し、受講者が次のAWS変更を判断したことを記録しました。

## 片付け

- **片付けの状況**。2026年12月4日（JST）、Day7のGitHub PRおよびOmnicampusへの提出後に片付けを完了しました。以下はCodexによる作業報告とAWSから取得した検証結果に基づきます。
- **再構築用バックアップ**。ソースコード、Terraform構成、提出済みの `answer.md`、再構築手順をローカルに保存しました。正常稼働したNova Liteの`maxTokens=512`版と、発展2-2で使用した`maxTokens=16`版は分けて保存し、チェックサムを照合しました。バックアップにAPIキー、パスワード、実設定ファイル、Terraform stateは含めていません。元のGit履歴も保持しています。
- **アプリ**。講座配布AWSアカウントの`Student`ロール、`us-east-1`を照合し、通常のS3ロックで保存した`day7-final-destroy.tfplan`（作成0・更新0・削除37・置換0件）を承認後に適用しました。API Gateway、アプリ用S3、Lambda・エイリアス、Cognito、Day7専用IAM、CloudFront、CloudWatch LogsのTerraform管理リソース37件を削除し、stateの管理対象が0件であることを確認しました。
- **state用のS3バケット**。Terraform管理リソースの削除を確認した後、講義付属の`delete-state-bucket.sh`を用い、オブジェクトの45バージョンと削除マーカー31件を削除してから専用バケットを削除しました。バケットが存在しないことを確認しました。stateとその履歴は復元できません。
- **Gemini用のシークレット**。`simplechat/gemini-api-key`はTerraform管理外のため、7日間の復旧期間付きで削除予約しました。AWSの応答による削除予定日時は**2026年12月11日 15:27:15 JST**です。メタデータでも削除予約状態を確認しました。即時強制削除はしていません。
- **削除後の確認**。指定したDay7リソースの不存在を確認し、追加の残存課金対象は検出されなかったと報告されています。AWSアカウントとIAM Identity Center設定、ローカルのソースコード、再構築用バックアップ、提出済みPRは保持しています。
