# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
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

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E272DTO2XQAO7L
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T18:13:23.017000+00:00 2026/12/06/[$LATEST]5d902b8c828740c394452e73700b1098 Using model: us.amazon.nova-lite-v1:0
2026-12-06T18:13:23.975000+00:00 2026/12/06/[$LATEST]5d902b8c828740c394452e73700b1098 Bedrock response: {"output": {"message": {"content": [{"text": "富士山は日本で最も高い山であり、その標高は約3,776メートルです。この高さは、最新の測量値に基づいています。富士山は、その完璧な円錐形と自然の美しさで知られ、多くの観光客や登山愛好家を惹きつけています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 8, "outputTokens": 82, "totalTokens": 90, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T18:13:23.978000+00:00 2026/12/06/[$LATEST]5d902b8c828740c394452e73700b1098 REPORT RequestId: b5da7d61-1735-4df4-95b1-167ecd08a3bc Duration: 2866.99 ms Billed Duration: 3226 ms Memory Size: 128 MB Max Memory Used: 91 MB Init Duration: 358.65 ms



- 気づき・疑問：Terraformでは、applyの前にplanで作成・変更・削除されるリソースを確認できるため、意図しない変更を防いでからデプロイできることが分かった。また、Cognitoで認証していない状態でAPIを呼ぶと401となり、認証後はBedrockから回答を得られることを実際に確認できた。今後は、利用量が増えた場合のBedrockやLambdaなどの料金がどの程度になるのか確認したい。
## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- やったこと：TerraformでAWS上にチャットアプリをデプロイし、Cognitoによるログイン、Amazon Bedrock（Nova Lite）による回答、未認証でのAPIアクセスが401になること、CloudWatch Logsへの実行ログ出力を確認した。また、terraform state listで構成を確認し、実測したトークン数とAmazon Bedrockの料金表をもとに月額の推論料金を試算した。

- 基礎の記録：
  - 動作：Amazon Nova Liteを使用し、質問に対して正常に回答が返ることを確認した。ログでは入力8トークン、出力82トークン、合計90トークン、Lambdaの実行時間は2866.99 msだった。
  - 公開範囲：画面はCloudFrontから配信されるが、チャットの利用にはCognitoによるログインが必要である。ログインせずにAPIを直接呼び出すとHTTP 401 Unauthorizedとなることを確認した。画面からの自由なサインアップはできず、allowed_emailsに設定したユーザーだけがログインできる。
  - 構成：CloudFrontが画面を配信し、S3が画面ファイルを保存する。Cognitoが利用者を認証し、API GatewayがAPIの入口となる。Lambdaがアプリの処理を行い、Amazon Bedrock（Nova Lite）が回答を生成する。実行ログはCloudWatch Logsに保存される。
  - 月額試算：100人が1日10回、月20日利用すると仮定し、20,000質問/月とした。今回の実測値（入力8トークン、出力82トークン）とNova Liteの単価（100万入力トークンあたりUSD 0.06、100万出力トークンあたりUSD 0.24）を用いると、入力はUSD 0.0096/月、出力はUSD 0.3936/月で、Bedrockの推論料金は合計約USD 0.4032/月となる。これは今回の短い質問・回答を前提とした試算であり、会話履歴が長くなると入力トークン数も増える。

- AI ツールを使った箇所と、自分で確かめた範囲：Microsoft Copilotを使って、演習・宿題の手順の確認、実行するコマンドの意味や結果の読み方、月額試算の整理を行った。AWS CLIやTerraformのコマンドは自分で実行し、terraform planの内容、applyの結果、Cognitoでのログイン、チャットの回答、未認証APIへのアクセスがHTTP 401になること、CloudWatch Logsの内容、terraform state listによる構成を自分で確認した。月額試算では、Amazon Bedrockの料金ページでNova Liteの入力・出力単価を自分で確認した。

- 気づき・疑問：Terraformを使うことで、CloudFront、S3、Cognito、API Gateway、Lambda、Bedrockなど複数のAWSサービスを一貫して構築・管理できることが分かった。また、planで変更内容を確認してからapplyすることや、未認証アクセスが401になることを実際に確認し、安全にデプロイするための確認手順の重要性を理解できた。料金については、今回のような短い質問ではBedrockの推論料金は小さいが、会話履歴が長くなった場合や利用者が増えた場合に、全体のAWS利用料金がどの程度増えるのかを今後確認したい。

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

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
