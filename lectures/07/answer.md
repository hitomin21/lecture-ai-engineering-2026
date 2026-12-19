# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```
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
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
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

- STEP 4 の apply の最後の行：
website_bucket_name = "simplechat-web-9b11915e1c1be1279824c253c6"
- STEP 4 の `cloudfront_distribution_id`：
cloudfront_distribution_id = "E20ZV00WJ33W1P"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```
2026-12-19T08:46:41.090000+00:00 2026/12/19/[$LATEST]081c60cf0baf4138abf6ef9ca24bfb54 Using model: us.amazon.nova-lite-v1:0
2026-12-19T08:46:42.088000+00:00 2026/12/19/[$LATEST]081c60cf0baf4138abf6ef9ca24bfb54 Bedrock response: {"output": {"message": {"content": [{"text": "Hello! How can I assist you today? If you have any questions or need information on a particular topic, feel free to ask. Whether it's about science, technology, history, or something else, I'm here to help!"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 50, "totalTokens": 52, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-19T08:46:42.091000+00:00 2026/12/19/[$LATEST]081c60cf0baf4138abf6ef9ca24bfb54 REPORT RequestId: af70abe1-b4a6-4c4a-988f-f4ea642f97ff    Duration: 2764.99 ms    Billed Duration: 3188 ms  Memory Size: 128 MB      Max Memory Used: 91 MB  Init Duration: 422.41 ms
2026-12-19T08:47:12.517000+00:00 2026/12/19/[$LATEST]081c60cf0baf4138abf6ef9ca24bfb54 Using model: us.amazon.nova-lite-v1:0
2026-12-19T08:47:13.728000+00:00 2026/12/19/[$LATEST]081c60cf0baf4138abf6ef9ca24bfb54 Bedrock response: {"output": {"message": {"content": [{"text": "ベッドロックとは、地質学で地表下の岩石層を指す言葉です。岩盤や岩質層のことを指すこともあります。具体的には、地表の土壌の下にある、比較的硬い岩層のことです。日本語では「岩盤」と訳されることもあります。\n\nもし、あなたがゲームや他の文脈での「Bedrock」について知りたい場合は、その情報も提供できます。例えば、MinecraftのBedrock Editionは、ゲームのバージョンの一つです。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 66, "outputTokens": 109, "totalTokens": 175, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-19T08:47:13.730000+00:00 2026/12/19/[$LATEST]081c60cf0baf4138abf6ef9ca24bfb54 REPORT RequestId: 06d8faa5-e5e0-4b94-9b21-b88d47733e3f    Duration: 1212.68 ms    Billed Duration: 1213 ms  Memory Size: 128 MB      Max Memory Used: 91 MB
2026-12-19T08:51:15.788000+00:00 2026/12/19/[$LATEST]081c60cf0baf4138abf6ef9ca24bfb54 Using model: us.amazon.nova-lite-v1:0
2026-12-19T08:51:18.714000+00:00 2026/12/19/[$LATEST]081c60cf0baf4138abf6ef9ca24bfb54 Bedrock response: {"output": {"message": {"content": [{"text": "Amazon Bedrockは、Amazon Web Services（AWS）が提供する、人工知能（AI）と機械学習（ML）モデルを構築、テスト、デプロイするためのプラットフォームです。Amazon Bedrockは、開発者がカスタムAIモデルを簡単に開発し、データセットを活用して特定の課題に対応できるようにするツールを提供します。\n\nこのサービスは、機械学習モデルの開発における様々なステップを支援します。例えば、データの準備、モデルのトレーニング、モデルの評価、そしてモデルのデプロイメントなどが含まれます。開発者は、高度なAIモデルを迅速かつ効率的に構築し、既存のアプリケーションやサービスに統合することができます。\n\nAmazon Bedrockは、様々なAIタスクに対応しており、自然言語処理、画像認識、音声認識などの分野で活用が期待されています。また、このプラットフォームは、既存のAWSサービスと統合されているため、開発者は既存のインフラストラクチャーを活用して、よりスムーズにAIソリューションを展開することができます。\n\nこのサービスは、AIの開発において高い柔軟性とスケーラビリティを提供し、企業や開発者がより高度なAIアプリケーションを構築し、市場に提供することを可能にします。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 183, "outputTokens": 287, "totalTokens": 470, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-19T08:51:18.730000+00:00 2026/12/19/[$LATEST]081c60cf0baf4138abf6ef9ca24bfb54 REPORT RequestId: 536e8576-483d-4c0e-9ded-29da890b921d    Duration: 2943.28 ms    Billed Duration: 2944 ms  Memory Size: 128 MB      Max Memory Used: 91 MB

```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：
Terraform でアプリをデプロイし、ログイン前の API 応答と、ログイン後の Bedrock による回答・Lambda ログを確認
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
"usage": {"inputTokens": 183, "outputTokens": 287, "totalTokens": 470, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-19T08:51:18.730000+00:00 2026/12/19/[$LATEST]081c60cf0baf4138abf6ef9ca24bfb54 REPORT RequestId: 536e8576-483d-4c0e-9ded-29da890b921d    Duration: 2943.28 ms    Billed Duration: 2944 ms  Memory Size: 128 MB 　Max Memory Used: 91 MB
- 公開範囲　
URLは公開だが、AWSにアクセスできるのは自分のみ
- 月額試算
Amazon Nova Lite の料金（米国リージョン、オンデマンド）は、公式料金ページで 入力 $0.06／100万トークン、出力 $0.24／100万トークンです。 (Amazon Bedrock 料金)

入力：20,000回 × 183トークン ＝ 3,660,000トークン → $0.2196
出力：20,000回 × 287トークン ＝ 5,740,000トークン → $1.3776
推論の月額：約 $1.60

- STATE LIST
data.archive_file.chat_lambda
data.aws_caller_identity.current
data.aws_cloudfront_cache_policy.caching_optimized
data.aws_cloudfront_response_headers_policy.security_headers
data.aws_iam_policy_document.chat_lambda_bedrock
data.aws_iam_policy_document.lambda_assume_role
data.aws_iam_policy_document.website_bucket
data.aws_region.current
aws_api_gateway_authorizer.cognito
aws_api_gateway_deployment.chatbot
aws_api_gateway_gateway_response.cors["DEFAULT_4XX"]
aws_api_gateway_gateway_response.cors["DEFAULT_5XX"]
aws_api_gateway_integration.chat_post
aws_api_gateway_integration.options["chat"]
aws_api_gateway_integration.options["root"]
aws_api_gateway_integration_response.options["chat"]
aws_api_gateway_integration_response.options["root"]
aws_api_gateway_method.chat_post
aws_api_gateway_method.options["chat"]
aws_api_gateway_method.options["root"]
aws_api_gateway_method_response.options["chat"]
aws_api_gateway_method_response.options["root"]
aws_api_gateway_resource.chat
aws_api_gateway_rest_api.chatbot
aws_api_gateway_stage.prod
aws_cloudfront_distribution.website
aws_cloudfront_origin_access_control.website
aws_cloudwatch_log_group.chat_lambda
aws_cognito_user.allowed[0]
aws_cognito_user_pool.chatbot
aws_cognito_user_pool_client.chatbot
aws_iam_role.chat_lambda
aws_iam_role_policy.chat_lambda_bedrock
aws_iam_role_policy_attachment.chat_lambda_basic
aws_lambda_function.chat
aws_lambda_permission.api_gateway
aws_s3_bucket.website
aws_s3_bucket_cors_configuration.website
aws_s3_bucket_policy.website
aws_s3_bucket_public_access_block.website
aws_s3_object.config_js
aws_s3_object.frontend["assets/index-CcxwEGk7.css"]
aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]
aws_s3_object.index_html

- AI ツールを使った箇所と、自分で確かめた範囲：
動作・公開範囲・構成・月額試算やログなどでAIツールをつかい確認、
Terraform の apply した結果、未ログイン時の API 応答、Lambda ログを自分で確認した
- 気づき・疑問：CI/CDでつかう項目や設定の仕方を具体的に知りたいと思った。どこにAI適用がふさわしいかも。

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

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
