# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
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

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：cloudfront_distribution_id = "E32A4J4VOSUXWD"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/1.1 401 Unauthorized
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```
2026-12-02T13:01:20.322000+00:00 2026/12/02/[$LATEST]da64197efd1f46cd981c94c297b1f549 Using model: us.amazon.nova-lite-v1:0
2026-12-02T13:01:23.686000+00:00 2026/12/02/[$LATEST]da64197efd1f46cd981c94c297b1f549 Bedrock response: {"output": {"message": {"content": [{"text": "私はオープンソースの人工知能アシスタントです。具体的には、複雑な情報を理解し、質問に回答し、タスクの支援を行うことができます。開発者は様々な分野で活用できるように設計しています。質問やタスクがあれば、喜んでお手伝いしま す。何かお手伝いできることはありますか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 6, "outputTokens": 79, "totalTokens": 85, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-02T13:01:23.703000+00:00 2026/12/02/[$LATEST]da64197efd1f46cd981c94c297b1f549 REPORT RequestId: fda1274a-6bd6-4e8b-8702-f70d2d207ff8       Duration: 5158.24 ms    Billed Duration: 5496 ms        Memory Size: 128 MB     Max Memory Used: 92 MB     Init Duration: 337.72 ms
```

- 気づき・疑問：AIの利用コストはbedrock responseのトークンを確認する。AWS Lambdaの利用コストはBilled DurationとMemory Sizeを確認する。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展2
- やったこと：
  - 基礎	初回デプロイを完了し、動作を確かめた
  - 実装	設定かコードを 1 か所変更し、差分を読んで再デプロイした。
  - 発展1	LLM の接続先を、Bedrock 以外のAPIに変えた
  - 発展2	Lambdaを新旧2つの版で動かし、一部だけ新しい版に流して確かめてから切り替え、切り戻した。続けて、同じ作業をAIに行わせ、人は報告を読んで承認した。

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  1. **動作**
     - **時刻：** `2026-12-02T13:01:20.322000+00:00`(日本時間：2026年12月2日22時1分20.322秒)
     - **使用モデル：** `us.amazon.nova-lite-v1:0`
     - **トークン数：** 入力 `6` tokens / 出力 `79` tokens / 合計 `85` tokens
     - **実行時間・メモリ：** 実測実行時間（`Duration`）`5158.24 ms`、初期化時間（`Init Duration`）`337.72 ms`、課金対象時間（`Billed Duration`）`5496 ms`、割り当てメモリ `128 MB`（最大使用メモリ `92 MB`）

  2. **公開範囲**
　　 ログインしなくてもログイン画面の表示までは可能である。しかし、ログインしないとチャット画面へのアクセス・質問の送信・API の呼び出しはできない。未認証のAPIリクエストは401 Unauthorizedとなり、LambdaやBedrockは起動しない。
     - **URL：** URL を知っていればログイン画面自体には誰でもアクセスできる。ログインできるのは `terraform.tfvars` の `allowed_emails` に事前登録したメールアドレスの利用者のみ。
     - **API：** ログインせずに未認証状態でリクエストを送ると`HTTP/1.1 401 Unauthorized` が返され利用できない。
     - **サインアップ：** ログイン画面に新規アカウント作成がない。また、forget passwordボタンからも事前登録したメールアドレス以外ではパスワードリセット用のメールを受け取ることができない。

  3. **構成**
    - **画面の配信（CloudFront）：** `aws_cloudfront_distribution`、`aws_cloudfront_origin_access_control`
    - **画面ファイルの保存（S3）：** `aws_s3_bucket`、`aws_s3_bucket_cors_configuration`、`aws_s3_bucket_policy`、`aws_s3_bucket_public_access_block`、`aws_s3_object`
    - **利用者の認証（Cognito）：** `aws_cognito_user_pool`、`aws_cognito_user_pool_client`、`aws_cognito_user`
    - **API の入口（API Gateway）：** `aws_api_gateway_rest_api`、`aws_api_gateway_resource`、`aws_api_gateway_method`、`aws_api_gateway_authorizer`、`aws_api_gateway_deployment`、`aws_api_gateway_stage`、`aws_api_gateway_gateway_response`、`aws_api_gateway_integration`、`aws_api_gateway_integration_response`、`aws_api_gateway_method_response`
    - **アプリの処理（Lambda）：** `aws_lambda_function`、`aws_lambda_permission`、`aws_iam_role`、`aws_iam_role_policy`、`aws_iam_role_policy_attachment`
    - **回答の生成（Bedrock）：** なし
    - **ログ（CloudWatch Logs）：** `aws_cloudwatch_log_group`

  4. **月額試算**
     - **全体合計　無料枠控除前：約$13、無料枠控除後（13か月後）：約$9.1**
     - **利用量の前提：**
       - 月間質問数：利用者 100 人 × 1 日 10 回 × 月 20 日 ＝ **20,000 回 / 月**
       - 1 回あたりのトークン数：ログ実測値の **入力 `2,300` tokens / 出力 `1,300` tokens** を基準とする。
       - 1 回あたりのログデータ量：多めに見積もって10KBとする。
     - **推論の月額（Amazon Bedrock / Amazon Nova Lite 単価）：**
       - 単価：入力 `$0.06 / 100万トークン`、出力 `$0.24 / 100万トークン`
       - 入力コスト：$20,000\text{ 回} \times 2,300\text{ tokens} \times (\$0.06 / 1,000,000) = \$2.76$
       - 出力コスト：$20,000\text{ 回} \times 1,300\text{ tokens} \times (\$0.24 / 1,000,000) = \$6.24$
       - **推論月額合計：$\$9.00$**
     - **周辺 AWS サービスの月額概算（無料利用枠控除前）：**
       - **AWS Lambda（x86 / 128 MB、1 回あたり約 18 秒、月あたり約4.5万 GB・秒）：**
        - リクエストコスト:$20,000\text{ 回} \times (\$0.2 / 1,000,000) = \$0.004$
        - 実行時間コスト  :$20,000\text{ 回} \times 18\text{ 秒} \times \$0.0000021 = \$0.76$
        - 無料枠        ：月あたり100 万リクエスト・40 万 GB-秒
        - **小計：$\$0.76$（無料枠適用後$\$0$）**
       - **Amazon API Gateway（REST API）：**
        - リクエストコスト：$20,000 \text{ 回} \times (\$3.50 / 1,000,000) ＝ \$0.070$
        - 無料枠        ：100 万リクエスト（アカウント作成日から 12 か月以内）
        - **小計：$\$0.070$（無料枠適用後$\$0$（アカウント作成日から 12 か月以内））**
       - **Amazon CloudFront（4ファイル、1.1MB）：**
        - データ転送コスト：$20,000 \text{ 回} \times 0.0011\text{ GB} \times \$0.114\text{ / GB}＝ \$2.51$
        - リクエストコスト：$20,000 \text{ 回} \times 4 ファイル \times (\$0.0120 / 10,000)　＝ \$0.096$
        - 無料枠         ：月あたり1 TB転送・1,000 万リクエスト
        - **小計：$\$2.6$（無料枠適用後$\$0$）**
       - **Amazon S3（4ファイル、1.1MB）：**
        - 保存コスト　　　：$0.0011\text{ GB}　\times \$0.023\text{ / GB}　= \$0.000025$
        - リクエストコスト：$20,000 \text{ 回} \times 4 ファイル \times (\$0.0004 / 1,000)　＝ \$0.032$
        - 無料枠　　　　　： $200利用分（アカウント作成日から 12 か月以内）
        - **小計：$\$0.032$（無料枠適用後$\$0$）（アカウント作成日から 12 か月以内）**
       - **Amazon CloudWatch Logs（1回あたり10KBのログ、1年分を保存するとする。）：**
        - ログ取込みコスト：$20,000 \text{ 回} \times 0.00001\text{ GB} \times\$0.50\text{ / GB}＝ \$0.1$
        - ログ保存コスト　：$20,000 \text{ 回} \times 0.00001\text{ GB} \times 12 \times\$0.03\text{ / GB}= \$0.072$
        - 無料枠　　　　　：月あたり 取込み・保存それぞれ5 GB
        - **小計：$\$0.17$（無料枠適用後$\$0$）**
       - **小計　無料枠控除前：約 $3.6、無料枠控除後（13か月後）：約 $0.10**

- AI ツールを使った箇所と、自分で確かめた範囲：
  - **AI ツールを使った箇所：** ターミナルの出力、AWSサイトの料金など。回答に関連する箇所を検索するために使った。
  - **自分で確かめた範囲：** AIの検索結果を基に回答に関連する箇所をすべて確認した。

- 気づき・疑問：
  - Bedrock 本体の Terraform リソースは作成されない（AWS 管理のマネージド API を直接呼び出す構成のため）。
  - コストの大部分はBedrock（AI）の利用料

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
