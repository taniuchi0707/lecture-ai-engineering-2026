# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E2YUL7441L1TJB`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/1.1 401 Unauthorized`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行。`?Switching` も足して絞り込みました）：

```text
2026-12-05T17:23:33.754000+00:00 2026/12/05/[$LATEST]69b330bb586a4c1c9c5b93f604250716 Using model: us.amazon.nova-lite-v1:0
2026-12-05T17:23:34.866000+00:00 2026/12/05/[$LATEST]69b330bb586a4c1c9c5b93f604250716 Bedrock response: {"output": {"message": {"content": [{"text": "It looks like you've entered a single letter. If you have a question or need information on a specific topic, feel free to provide more details, and I'll do my best to help! Whether it's about a particular subject, a concept, or anything else, just let me know how I can assist you."}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 1, "outputTokens": 68, "totalTokens": 69, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T17:23:34.875000+00:00 2026/12/05/[$LATEST]69b330bb586a4c1c9c5b93f604250716 REPORT RequestId: 23b2ae88-c949-4938-9177-2f485661aa37	Duration: 3043.09 ms	Billed Duration: 3403 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 359.27 ms
2026-12-05T17:32:44.065000+00:00 2026/12/05/[$LATEST]0f7ec462bce94528afc50bc507f3476d Using model: us.amazon.nova-lite-v1:0
2026-12-05T17:32:45.333000+00:00 2026/12/05/[$LATEST]0f7ec462bce94528afc50bc507f3476d Bedrock response: {"output": {"message": {"content": [{"text": "AWS Lambda は、Amazon Web Services (AWS) が提供するサーバーレスコンピューティングサービスです。ユーザーがコードをアップロードし、そのコードが様々なイベント（例えば、HTTPリクエスト、データベースの変更、ファイルのアップロードなど）に反応して自動的に実行されます。サーバーの管理や運用に関連する負担をAWSが引き受けてくれるため、開発者はコードに集中できます。Lambdaは、イベントに応じて自動的にスケーリングし、使用された分だけ課金される従量制料金モデルを採用しています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 83, "outputTokens": 126, "totalTokens": 209, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T17:32:45.346000+00:00 2026/12/05/[$LATEST]0f7ec462bce94528afc50bc507f3476d REPORT RequestId: f2e0463e-b8b1-46eb-a731-e7d760c344c6	Duration: 3079.88 ms	Billed Duration: 3429 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 348.19 ms
2026-12-05T17:32:54.078000+00:00 2026/12/05/[$LATEST]0f7ec462bce94528afc50bc507f3476d Using model: us.amazon.nova-lite-v1:0
2026-12-05T17:32:57.427000+00:00 2026/12/05/[$LATEST]0f7ec462bce94528afc50bc507f3476d Bedrock response: {"output": {"message": {"content": [{"text": "AWS Lambda の料金は、主に以下の要因に基づいて決まります：\n\n1. **リクエスト数**：Lambda関数が呼び出されるたびに1リクエストとしてカウントされます。リクエスト数は、最も基本的な課金要素です。\n\n2. **実行時間**：Lambda関数のコードが実行される時間は、秒単位で計算されます。実行時間は、関数の処理内容と、指定されたメモリ量によって異なります。より多くのメモリを割り当てると、関数の実行時間が短くなる傾向があります。\n\n3. **使用したメモリ量**：Lambda関数が実行される際に使用するメモリ量は、100 MB単位で課金されます。デフォルトでは128 MBが割り当てられますが、1 MBから10 GBまで調整可能です。\n\n4. **初期化時間（コールドスタート）**：初めてLambda関数が起動される場合、初期化時間が発生します。コールドスタートは、関数の初回実行時にのみ発生し、その後のコールドスタートは減少します。ただし、実行時間には含まれず、別途課金される場合があります。\n\n5. **データ転送**：Lambda関数が実行される際に発生するネットワークデータ転送量も課金されます。ただし、特定のサービス（例えば、Amazon S3やAmazon DynamoDB）からの転送は無料です。\n\n料金モデルは、フリーティア（無料層）とそれ以上の2つの部分に分かれています。フリーティアは、毎月100万リクエストと400,000 GB-秒のコンピューティング時間を提供し、これらは無料で使用できます。それ以上の使用については、通常の料金が適用されます。\n\nまた、AWS Lambda には、コンテナイメージのサイズや、関連するサービス（例えば、API GatewayやAmazon EventBridge）の使用による追加料金も考慮する必要があります。具体的な料金は、AWSの公式ウェブサイトやAWSの料金ページで確認できます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 221, "outputTokens": 460, "totalTokens": 681, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T17:32:57.429000+00:00 2026/12/05/[$LATEST]0f7ec462bce94528afc50bc507f3476d REPORT RequestId: ab87824d-e5f7-4830-82fd-b0fea7f79756	Duration: 3351.72 ms	Billed Duration: 3352 ms	Memory Size: 128 MB	Max Memory Used: 90 MB
```

- 気づき・疑問：ログに `Switching to the shared Bedrock role` の行が無いので、共有ロールには切り替えず、自分のアカウントの権限で Bedrock を呼べていました。デプロイ直後の 1 回目（17:23）と、約 9 分あとの 2 回目（17:32:44）の `REPORT` には `Init Duration`（359.27 ms・348.19 ms）があり、しばらく呼ばないと次の呼び出しがコールドスタートになっていました。その 10 秒後の 3 回目には `Init Duration` が無く、同じ実行環境が使い回されています。`Billed Duration` は、コールドスタートの回では `Duration` に初期化の時間を足した値（3043.09 ＋ 359.27 → 3403 ms）になっていて、初期化の時間も課金に含まれることが分かりました。ログイン前の API は 401 で、Lambda のログにはその呼び出しが出ていないので、API Gateway の Cognito オーソライザーで止まっています。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：演習の STEP 1〜5 を手元の PC（Windows。Terraform v1.17.2、AWS CLI 2.43.3、スクリプトは Git Bash）で行い、初回のデプロイと動作の確認をしました。基礎の 4 つ（動作・公開範囲・構成・月額試算）を下に記録します。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作**：公開 URL の画面からログインして、3 回送りました（時刻は UTC。日本時間は ＋9 時間）。どの回も `Using model:` は `us.amazon.nova-lite-v1:0`、`stopReason` は `end_turn`、メモリは 128 MB のうち 90 MB で、共有ロールへの切り替え（`Switching`）はありませんでした。
    - 2026-12-05 17:23:33：試しの 1 文字。入力 1・出力 68 トークン。実行 3043.09 ms（課金 3403 ms、初期化 359.27 ms）。
    - 17:32:44：「AWS Lambda を一言で説明して」。入力 83・出力 126 トークン。実行 3079.88 ms（課金 3429 ms、初期化 348.19 ms）。
    - 17:32:54：同じ会話の続きで「では、料金はどう決まる？」。入力 221・出力 460 トークン。実行 3351.72 ms（課金 3352 ms、初期化なし）。2 往復目の入力 221 は、1 往復目の入力 83 と出力 126 の合計 209 より大きく、前の会話がそのまま入力に入っていると読めます。
  - **公開範囲**：
    - 画面の URL（CloudFront）：誰でも開けます（`geo_restriction` は `none`）。ただし画面で使えるのはログインの欄だけで、チャットはログインしないと使えません。S3 のバケットは一般公開を止め（public access block）、CloudFront の OAC からだけ読める設定です。
    - API（API Gateway の `POST /chat`）：`COGNITO_USER_POOLS` のオーソライザーが付いていて、Cognito の ID トークンが無いと 401 です（STEP 5 の `curl` で確認）。認証なしで通るのは CORS の `OPTIONS` だけで、Lambda と Bedrock は呼ばれません。
    - サインアップ：`allow_admin_create_user_only = true` なので、画面から自分で登録はできません。ログインできるのは `terraform.tfvars` の `allowed_emails` に書いた 1 アドレス（自分）だけで、Terraform が作ったユーザーに仮パスワードのメールが届き、初回に新しいパスワードを決めます。
  - **構成**（`terraform state list` の 36 リソースを役割ごとに分けたもの）：
    - 画面の配信（CDN）：`aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website`
    - 画面ファイルの保存：`aws_s3_bucket.website`、`aws_s3_bucket_policy.website`、`aws_s3_bucket_public_access_block.website`、`aws_s3_bucket_cors_configuration.website`、`aws_s3_object.index_html`・`config_js`・`frontend["assets/…"]`（2 つ）
    - 利用者の認証：`aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]`
    - API の入口：`aws_api_gateway_rest_api.chatbot`、`_resource.chat`、`_method`（`chat_post` と `options` 2 つ）、`_integration`（3 つ）、`_method_response`・`_integration_response`（各 2 つ）、`_gateway_response.cors`（4XX・5XX）、`_authorizer.cognito`、`_deployment.chatbot`、`_stage.prod`、`aws_lambda_permission.api_gateway`
    - アプリの処理：`aws_lambda_function.chat`、`aws_iam_role.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic`
    - 回答の生成（呼び出す権限とモデル ID）：`aws_iam_role_policy.chat_lambda_bedrock`（`bedrock:InvokeModel`・`bedrock:InvokeModelWithResponseStream` と、共有ロールへの `sts:AssumeRole`）、Lambda の環境変数 `MODEL_ID`
    - ログ：`aws_cloudwatch_log_group.chat_lambda`
    - このほかに、state 用の S3 バケットを `setup-state-bucket.sh` で作りました（Terraform の管理の外）。
  - **月額試算**：
    - 前提：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回／月。1 回のトークン数は、STEP 5 で送った 2 往復の会話（入力 83・出力 126 と、入力 221・出力 460）の平均の、入力 152・出力 293 とします。
    - 単価：Amazon Nova Lite、US East (N. Virginia)、オンデマンドの標準料金で、入力 $0.00006／1,000 トークン、出力 $0.00024／1,000 トークン（AWS の公開の料金一覧（Price List）の `AmazonBedrock` の `USE1-NovaLite-input-tokens`・`USE1-NovaLite-output-tokens` の値）。
    - 計算：20,000 ×（152 × 0.00006 / 1,000 ＋ 293 × 0.00024 / 1,000）＝ 20,000 × 0.00007944 ＝ **約 $1.59／月**。
    - 幅：全部が 1 往復目のような短い質問なら 20,000 × 0.00003522 ＝ 約 $0.70、全部が 2 往復目のように履歴つきで答えが長いなら 20,000 × 0.00012366 ＝ 約 $2.47 です。会話が長くなるほど入力が積み上がるので、上に振れます。
    - Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金は、この推論の額には含めていません。
- AI ツールを使った箇所と、自分で確かめた範囲：Claude Code（Claude）に、手順書（problem.md）に沿ったコマンドの実行（AWS CLI の設定、state 用バケットの作成、`terraform init`〜`apply`、`curl`、ログの取得）、Price List からの単価の取り出しと月額の計算、この answer.md の下書きを任せました。AWS のアクセスポータルへのログインとデバイスコードの承認、仮パスワードでのアプリへのログインとパスワードの変更、3 回の質問の送信と画面での回答の確認は、自分で行いました。提出の前に、この answer.md の内容を読んで確かめました。
- 気づき・疑問：出力の単価は入力の 4 倍で、どの回も費用のほとんどが出力のトークンでした（2 往復目では入力 221 に対して出力 460）。一方で、会話を続けると前の質問と答えが毎回入力に足されるので、長い会話では入力の方も効いてきます。会話の履歴の長さに上限を付けるかどうかが、費用の分かれ目になりそうです。Bedrock の料金ページはブラウザで表を読み込む作りで取り込めなかったため、同じ値を AWS の公開の料金一覧（Price List）から確かめました。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済（2026-12-06。CLI で CloudFront・Lambda・Cognito・API Gateway・S3・CloudWatch Logs・IAM ロールに `simplechat` のものが残っていないことを確かめました）
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`
