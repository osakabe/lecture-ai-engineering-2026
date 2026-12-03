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
  - 変更：index.pyのrequest_payloadに以下を追加した。
    `"system": [{"text": "あなたは質問に答えるプロです。回答は端的に要点を絞って2文以内に抑えてください。"}],`
  - 理由：出力トークン数を削減できるのか？をみるため。
- plan の差分（最後の行と、変わるリソース）：
  ```
  Plan: 0 to add, 1 to change, 0 to destroy.
  # aws_lambda_function.chat will be updated in-place
  ~ source_code_hash = "wLaoooYIl62rRhr3LpcUN2ME5TSAPDCbkJJ6kz9TmP8=" -> "BP2XD8NvlMdrA3G/p4tBzO7hOItrcC28ONIMEukATdc="
  ```
- 変更の前後の結果（同じ質問での違い）：
  以下の質問をしたところ、変更前は複数段落で詳しく説明していたが、変更後は 2 文の簡潔な回答になった。入力トークン数が少し増加し、出力トークン数が大幅に減少した。また、課金対象時間も短くなった。
  質問：フジテレビのポンキッキーに出てくるガチャピンとムックについてわかりやすく教えて。
  - 変更前：入力トークン数: 22、出力トークン数: 412、課金対象時間：2.823秒
  - 変更後：入力トークン数: 51、出力トークン数: 49、 課金対象時間: 0.846秒

- 戻し方と、戻した結果：
  - 戻し方：git restore index.pyでファイルを戻し、terraform plan -out=day7.tfplanとterraform apply day7.tfplanでクラウド上のシステムを変更した。
  - 戻した結果：同じ質問をしたところ、以前と同じく複数段落で詳しく説明をするようになった。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
  - 接続先：Google Gemini API
  - 使ったモデル：gemini-3.5-flash-lite
- API の仕様（認証・リクエストとレスポンスの形）：
  - 認証：HTTP ヘッダー x-goog-api-key に API キーを指定
  - リクエストの形：

    |項目|Gemini APIの形式|
    |---------|---------------------------|
    |会話の履歴|contents。役割は user・model|
    |発言の本文|"parts": [{"text": ...}]|
    |生成の設定|generationConfig|

  - レスポンスの形：

    |項目|Gemini APIの形式|
    |---------|---------------------------|
    |回答|candidates[0].content.parts[0].text|
    |トークン数|usageMetadata|
- API キーの渡し方：AWS Secrets Manager で渡す。
- 観測した失敗と、その原因・修正の根拠：観測した失敗はない。
- 動作の結果（Lambda のログなど）：
```
2026-12-03T15:59:03.006000+00:00 2026/12/03/[$LATEST]8e54446376914ff19147a09e7ab4fc6e Using model: gemini-3.5-flash-lite
2026-12-03T15:59:06.007000+00:00 2026/12/03/[$LATEST]8e54446376914ff19147a09e7ab4fc6e Gemini response: {"candidates": [{"content": {"parts": [{"text": "フジテレビの長寿子ども番組『ひらけ！ポンキッキ』（現在は『ガチャピン・ムック』などとして活躍）の大人気キャラクター、**ガチャピン**と**ムック**について、わかりやすく紹介しますね！\n\n2人は、見た目も性格も正反対ですが、大の仲良しコンビです。\n\n---\n\n### 1. ガチャピン（緑色の恐竜の子ども）\n\n*   **見た目:** 緑色の体で、大きくて丸い目と、頭にある赤い突起が特徴。\n*   **モデル:** **恐竜の子ども**（年齢は5歳、ずっと5歳です）。\n*   **性格:** チャレンジ精神が旺盛で、好奇心のかたまり。\n*   **すごいところ:** 見た目によらず、**運動神経がバツグン**！\n    *   スキー、スノーボード、スキューバダイビング、スカイダイビング、フィギュアスケート、果ては宇宙飛行まで、何でもできちゃいます。「ガチャピ ンにできないスポーツはない」と言われるほどアクティブです。\n\n---\n\n### 2. ムック（赤色の雪男の子ども）\n\n*   **見た目:** 全身真っ赤で、頭 にプロペラのようなもの（プロペラではなく「毛」のようです）があり、大きな目と黄色い顔が特徴。\n*   **モデル:** 南極の島に住む**雪男（イエティ ）の子ども**（こちらも5歳）。\n*   **性格:** 食いしん坊でおっとりしていますが、ちょっぴり理屈っぽくて、得意げになる可愛い一面もあります。\n*   **得意なこと:** 歌ったり、楽器を演奏したり、お料理をしたりするのが得意。ガチャピンの良き相棒（であり、時にはライバル？）として、番組を盛り 上げます。\n\n---\n\n### まとめると…\n\n*   **ガチャピン** ＝ **スポーツ万能でアクティブな緑色**\n*   **ムック** ＝ **食いしん坊で多才な赤色**\n\n昭和・平成・令和と時代をまたにかけて愛されており、今ではテレビだけでなく、YouTubeやSNS、さまざまな企業のCMなどでも大活躍している日本の超有名キャラクターです！", "thoughtSignature": "EqMBCqABAVjVB3sbc9w2k7JizpJQvdQLC9u0LiZyW+Ro2Do3KIeTLKBWYlav2acHLxqRZRW8XXmhNFBqUUeEilHcyajeB0Gwi+1QYxwSvwFcuijGWtcJVLE1voFd1xj7egigvFihCogZQKBAgIg8FEqV0PWlgV6AIT3UreC6UWTfz875xc5ajtg1Qs4AEbAXrzF9b6hQDRD/5c3kqgEACutZL1YlqA=="}], "role": "model"}, "finishReason": "STOP", "index": 0}], "usageMetadata": {"promptTokenCount": 19, "candidatesTokenCount": 487, "totalTokenCount": 506, "promptTokensDetails": [{"modality": "TEXT", "tokenCount": 19}], "serviceTier": "standard"}, "modelVersion": "gemini-3.5-flash-lite", "responseId": "x5ERa8CsB_q1xdIPmdeU8Qg"}
2026-12-03T15:59:06.009000+00:00 2026/12/03/[$LATEST]8e54446376914ff19147a09e7ab4fc6e REPORT RequestId: 1f35b016-6613-4f7a-a5ec-d05dbb28e1caDuration: 3017.95 ms     Billed Duration: 3018 ms        Memory Size: 128 MB     Max Memory Used: 93 MB
```
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：
  - planの最後の行：
    ```
    Plan: 0 to add, 2 to change, 0 to destroy.
    Changes to Outputs:
    ~ model_id                   = "gemini-3.5-flash-lite" -> "us.amazon.nova-lite-v1:0"
    ```
  - ログの `Using model`:us.amazon.nova-lite-v1:0

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
  - エラーが 0 件であること
  - 回答が質問に沿っており、的はずれや不自然な内容でないこと
  - コールドスタート（`Init Duration` のある行）を除いた応答時間（`Duration`）が Blue の 2 倍を超えないこと
  - 出力トークン数（`outputTokens`）が長くなりすぎず（Blue の1.5 倍以内）、`stopReason` が `"end_turn"` であること
  - 30 回の呼び出しで Green が 3 件未満の場合は、判断を保留して追加で 30 回呼び出す
- 2-1 Green の変更：us.amazon.nova-lite-v1:0 → us.amazon.nova-micro-v1:0
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
  - エイリアス化：Plan: 3 to add, 3 to change, 2 to destroy.
  - カナリア：Plan: 0 to add, 2 to change, 0 to destroy.
  - 切り替え：Plan: 0 to add, 1 to change, 0 to destroy.
  - 切り戻し：Plan: 0 to add, 1 to change, 0 to destroy.
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：

  |項目|nova-lite-v1|nova-micro-v1|
  |----|------------|-------------|
  |回数|23|7|
  |平均出力トークン数|64.2|41.1|
  |平均応答時間(ms)|727.21|449.17|

- 2-1 切り替えたか、切り戻したか、その理由：上記の結果から2-1の判断基準に合致したことから、切り替えた。
- 2-1 切り戻しにかかった時間：0.106秒
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
  - plan：
    ```
    ~ function_version = "2" -> "1"
    Plan: 0 to add, 1 to change, 0 to destroy.
    ```
  - どちらにそろえたか：実物に合わせた。コードをstable_version = "2"に書き換えた。
- 2-2 使った AI と、指示（貼り付け）：
  - 使ったAI：Gemini4 Hydrogen
  - 指示：
    ```
    simplechat の Lambda を、エイリアス live の重み付けで Blue/Green に切り替える作業を手伝ってください。
    作業するディレクトリは simplechat/terraform です。手順は lectures/07/problem.md の「2-1」と同じです。

    Green の変更：index.py の maxTokens を 16 にする
    判断の基準：エラーが 0 件、応答時間が Blue の 2 倍を超えない、回答が途中で切れない（ログの stopReason が max_tokens でない）

    次のルールを必ず守ってください。
    - 次の 3 か所では作業を止めて報告し、私が「承認」と書くまで先に進まない
      1. Green を出す terraform apply の前（plan の結果を報告する）
      2. カナリアの確認のあと（バージョンごとの回数・エラー・応答時間を表にし、切り替えか切り戻しかを、理由とともに提案する）
      3. 切り替え（または切り戻し）の terraform apply の前
    - terraform apply には、私が承認した plan のファイルだけを渡す。-auto-approve は使わない
    - terraform destroy、terraform state のコマンド、force-unlock、AWS の設定の変更はしない
    - 変更してよいファイルは terraform.tfvars と、Green の変更に必要なファイルだけ
    - アカウント ID・メールアドレス・トークンを報告に書かない
    - 分からないこと、想定と違うことがあれば、推測で進めずに止めて質問する
    ```
- 2-2 ① デプロイの報告と、自分の判断：
  - デプロイの報告：
    ```
    Green デプロイ（カナリア 10%）の plan 結果
    実行先・前提の確認
    ロール：AWSReservedSSO_Student_...（事前の terraform plan で差分なし、現在の live エイリアスはバージョン "2" を指していることを確認済み）
    変更したファイル：
    index.py：maxTokens を 512 → 16 に変更
    terraform.tfvars：canary_weight = 0 → 0.1 に変更（stable_version = "2" は維持）

    plan の結果（保存ファイル：day7-green.tfplan）
    件数： Plan: 0 to add, 2 to change, 0 to destroy.
    削除・置き換え： なし（0 件）
    変わるリソース（2 件とも update in-place）：
    aws_lambda_function.chat：source_code_hash が更新され、新しいバージョン（2 → known after apply）が作成されます。
    aws_lambda_alias.live：routing_config が追加され、新しいバージョン（Green）へ 10% 振り分ける設定になります（安定版 function_version = "2" は維持）。
    ```
  - 自分の判断：コードとplanを確認し、適用を承認と判断。
- 2-2 ② カナリアの状況の報告と、自分の判断：
  - カナリアの状況の報告：
    ```
    カナリアテスト結果と切り替え／切り戻しの提案
    simplechat-chat:live へ 30 回呼び出しを行い、全 30 件のログを確認しました。

    1. バージョン別の結果表
    |項目|Blue（バージョン 2：maxTokens = 512）|Green（バージョン 3：maxTokens = 16）|
    |呼び出し回数|26 回|4 回|
    |エラー件数（HTTP / Error:）|0 件|0 件|
    |コールドスタート回数|2 回（5986.42 ms / 4949.60 ms）|1 回（4905.66 ms）|
    |平均応答時間 Duration（コールド除外）|480.11 ms（最小 357.18 〜 最大 723.62 ms）|343.33 ms（最小 325.21 〜 最大 367.79 ms）|
    |平均出力トークン数|38.5 tokens|16.0 tokens|
    |stopReason の内訳|end_turn：26 件|max_tokens：4 件（全件）|
    Green（v3）の実際の回答例：
      "Hello! How can I assist you today? Whether you have questions, need information"
      "Hello! How can I assist you today? If you have any questions or need"
    → 4 件すべてが outputTokens = 16 で打ち切られ、文の途中で途切れています。
    2. 判断の基準との照合と提案
      エラーが 0 件：○（0 件）
      応答時間が Blue の 2 倍を超えない：○（343.33 ms < 480.11 ms）
      回答が途中で切れない（stopReason が max_tokens でない）：×（4 件すべてが max_tokens で途中切れ）
    提案：基準を満たしていないため、「切り戻し」を提案します。
    ```
  - 自分の判断：max_tokensで切れていることをログを確認し、切り戻しと判断。
- 2-2 ③ 切り替えの報告と、自分の判断：
  - 切り替えの報告：
    ```
    切り戻しの適用と適用後の確認
    terraform apply "day7-rollback.tfplan" を実行し、エイリアス live をバージョン 2（Blue）100% へ切り戻しました。

    1. 適用の結果
      Apply complete! Resources: 0 added, 1 changed, 0 destroyed.（aws_lambda_alias.live の更新のみ・所要約 1 秒）
      aws lambda get-alias 確認：FunctionVersion = "2"、RoutingConfig = null
    2. 適用後の確認（simplechat-chat:live を 30 回呼び出し）
      バージョン振り分け： バージョン 2 が 30 回 / 30 回（HTTP 200・success = True が全件）
      ログ確認（全 30 件）：
      エラー件数：0 件
      stopReason：end_turn：30 件 / 30 件（途中切れなし）
    ```
  - 自分の判断：コードのmaxTokensも元に戻して、承認。
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：誤りやルールに反することもなかった。おおむね、自分が2-1で行ったのと同じであった。

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 37 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
  ```
  Versions: 46 件を削除しました。
  DeleteMarkers: 31 件を削除しました。
  ```