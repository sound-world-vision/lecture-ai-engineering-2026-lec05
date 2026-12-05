# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行： Plan: 36 to add, 0 to change, 0 to destroy.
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
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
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

- STEP 4 の apply の最後の行： Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`： "E257HLUBCN63SE"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）： HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-11-30T11:29:12.327000+00:00 2026/11/30/[$LATEST]eb2cf8fa8f874f019d3969fdb2650578 Using model: us.amazon.nova-lite-v1:0
2026-11-30T11:29:13.631000+00:00 2026/11/30/[$LATEST]eb2cf8fa8f874f019d3969fdb2650578 Bedrock response: {"output": {"message": {"content": [{"text": "私はAIアシスタントです。具体的には、自然言語処理技術を活用して、テキストベースの質問やタスクに対して、情報を提供したり、支援を行ったりする役割を担っています。あなたが質問や課題を投げかけたり、情報やアドバイスを求めたりすれば、それに対してできる限り適切な回答や助言を提供します。例えば、情報の提供、問題解決のヒント、学習や研究のサポートなどです。どうすればお手伝いできますか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 116, "totalTokens": 118, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-11-30T11:29:13.648000+00:00 2026/11/30/[$LATEST]eb2cf8fa8f874f019d3969fdb2650578 REPORT RequestId: c1990f78-74a6-4bb5-8e49-8596182ec8de   Duration: 3186.92 ms    Billed Duration: 3588 ms        Memory Size: 128 MB   Max Memory Used: 90 MB   Init Duration: 400.12 ms
2026-11-30T11:29:27.656000+00:00 2026/11/30/[$LATEST]eb2cf8fa8f874f019d3969fdb2650578 Using model: us.amazon.nova-lite-v1:0
2026-11-30T11:29:30.853000+00:00 2026/11/30/[$LATEST]eb2cf8fa8f874f019d3969fdb2650578 Bedrock response: {"output": {"message": {"content": [{"text": "私が持つ知識は、2022年9月時点までに広く公開された情報に基づいています。この範囲内で、さまざまな分野の知識を提供することができます。以下に、いくつかの例を挙げます：\n\n### 科学と技術\n- **物理学**：基本的な法則、量子力学、相対性理論など\n- **化学**：元素周期表、化学反応、有機化学の基本など\n-**生物学**：細胞構造、遺伝学、生態学など\n- **情報技術**：プログラミング言語（Python、Java、C++など）、アルゴリズム、データベースなど\n\n### 社会科学\n- **経済学**：マクロ経済学、ミクロ経済学、経済政策など\n- **心理学**：基本的な理論、心理療法の種類など\n- **政治学**：政治システム、国際関係理論など\n\n### 人文科学\n- **歴史**：世界史、地域史、重要な出来事など\n- **文学**：著名な作家、文学ジャンル、文学理論など\n- **哲学**：主要な哲学者、哲学的思想と流派など\n\n### その他\n- **芸術**：絵画、音楽、映画などの歴史と分析\n- **言語**：言語学、言語の構造、言語の学習方法など\n- **スポーツ**：競技のルール、著名な選手、歴史的な出来事など\n\nただし、最新の研究や事象については、2022年9月以降の情報は提供できません。また、専門的で詳細な情報については、常に最新の文献や専門家に相談することをお勧めします。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 132, "outputTokens": 404, "totalTokens": 536, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-11-30T11:29:30.867000+00:00 2026/11/30/[$LATEST]eb2cf8fa8f874f019d3969fdb2650578 REPORT RequestId: 601e8be1-272d-4c30-8756-79425f6b0964   Duration: 3211.96 ms    Billed Duration: 3212 ms        Memory Size: 128 MB   Max Memory Used: 90 MB
```

- 気づき・疑問：
  - terraform はクラウドベンダーに関わらず使用できると聞いていたが、実際には特に抽象化されているわけではないため結局それぞれのサービスの知識が必要

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか： 発展2
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作
    - 開始時刻: 2026-11-30T11:29:12.327000+00:00 
    - モデル: us.amazon.nova-lite-v1:0
    - トークン数: 
      - {"inputTokens": 2, "outputTokens": 116, "totalTokens": 118, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
      - {"inputTokens": 132, "outputTokens": 404, "totalTokens": 536, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
    - 実行時間
      - Duration: 3186.92 ms    Billed Duration: 3588 ms        Memory Size: 128 MB   Max Memory Used: 90 MB   Init Duration: 400.12 ms
      - Duration: 3211.96 ms    Billed Duration: 3212 ms        Memory Size: 128 MB   Max Memory Used: 90 MB
  - 公開範囲
    - 上記記録の通り、未ログイン時のリクエストには 401 エラーが返ることを確認
  - 構成
    ```text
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
    ```
  - 月額試算（2026-12-05時点の概算、USD/月）
    - 想定：100人 × 1日10回 × 20日 = 20,000回。10ターン会話として平均入力約2,095 tokens、出力約448 tokens。
    - Bedrock：約$4.67、Lambda：約$0.15、API Gateway：約$0.16、S3・CloudWatch Logs：約$0.13、CloudFront・Cognito等：約$0。
    - 合計：約$5.10/月（Lambda/API Gatewayの対象無料枠が使える場合：約$4.82/月）。

- AI ツールを使った箇所と、自分で確かめた範囲：
  - 料金の月額試算には基本的に Copilot Chat で調査を依頼した
  - レポートには CloudWatch Logs と S3 の無料枠が確認できない、とあったのでその部分を自身で調査したところ、実際には CloudWatch Logs には 5GB の無料枠があることが分かった
- 気づき・疑問：
  - terraform では CloudFormation と異なり、途中で失敗したときの自動ロールバック機能がないと聞くが、それで運用に困らないのか疑問
  - 発展の課題で terraform 外で切り戻しを行ったときに、terraform 側できちんとドラフト状態を検出できていた

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由： index.py の maxTokens を 2048 に変更（理由：インフラではなくコードの差分を terraform がどう検出するかみるため）
- plan の差分（最後の行と、変わるリソース）：
  ```
    # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat-chat"
      ~ last_modified                  = "2026-11-30T11:22:44.004+0000" -> (known after apply)
      ~ source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0=" -> "rIGQI4/PmzEH2yZqeBGPJu5fP2W2U0k6I+7NPmiKXHo="
        tags                           = {}
        # (30 unchanged attributes hidden)

        # (4 unchanged blocks hidden)
    }

  Plan: 0 to add, 1 to change, 0 to destroy.
  ```

- 変更の前後の結果（同じ質問での違い）：
  - 変更前は 600 文字程度で回答してきたのと同じ質問に、およそ 1000 文字近い回答を生成した。
- 戻し方と、戻した結果：
  ```
  git restore simplechat/lambda/index.py
  cd simplechat/frontend && npm ci && npm run build && cd ../terraform
  terraform plan -out=day7.tfplan
  terraform apply day7.tfplan
  ```
  デプロイは成功した。変更後に同じ質問をすると、やはりリストア前よりも短い回答をする傾向が見られた。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
  - Gemini API（`gemini-3.5-flash-lite`）
  - `POST https://generativelanguage.googleapis.com/v1beta/models/gemini-3.5-flash-lite:generateContent` に接続。
- API の仕様（認証・リクエストとレスポンスの形）：
  - `x-goog-api-key` ヘッダーで認証
  - `contents` に `user` / `model` の発言を `parts[].text` として送信
  - 応答は `candidates[0].content.parts[0].text` から取得
  - 生成設定は `maxOutputTokens: 512`、`temperature: 0.7`、`topP: 0.9`
- API キーの渡し方：
  - AWS Secrets Manager の `simplechat/gemini-api-key` に保存
  - Terraform から Lambda へはシークレットの ARN のみを環境変数で渡す
  - 実行ロールにはそのシークレットだけを対象に `secretsmanager:GetSecretValue` を許可
  - Lambda はキーを取得して実行環境内でキャッシュ
- 観測した失敗と、その原因・修正の根拠：
  - Gemini APIのHTTPエラー（`Gemini API request failed`） => なし
  - Lambdaの`Error:`ログ => なし
  - 失敗は未観測のため、修正もなし。
- 動作の結果（Lambda のログなど）：
  - チャット画面で回答を確認
  - CloudWatch Logsには `Using model: gemini-3.5-flash-lite` が3回記録
  - 対応するLambda実行時間は約6.39秒、5.45秒、3.72秒
  - エラー記録なし
  ```
  Using model: gemini-3.5-flash-lite
  REPORT Duration: 6387.04 ms  Billed Duration: 6722 ms  Max Memory Used: 91 MB  Init Duration: 334.37 ms

  Using model: gemini-3.5-flash-lite
  REPORT Duration: 5454.63 ms  Billed Duration: 5455 ms  Max Memory Used: 91 MB

  Using model: gemini-3.5-flash-lite
  REPORT Duration: 3715.88 ms  Billed Duration: 3716 ms  Max Memory Used: 91 MB
  ```
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：
  - plan の最後の行：
    ```
    Plan: 1 to add, 2 to change, 1 to destroy. # モデルIDを元に戻し忘れていた際
    Plan: 0 to add, 1 to change, 0 to destroy. # モデルIDも元にもどしたあと
    ```
  - ログ:
    ```
    Using model: us.amazon.nova-lite-v1:0
    REPORT Duration: 4730.73 ms  Billed Duration: 5113 ms  Max Memory Used: 90 MB  Init Duration: 382.07 ms
    ```

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
  - エラーの回数が 0
  - 応答時間が Blue の 2 倍を超えない
- 2-1 Green の変更：
  ```
  model_id       = "us.amazon.nova-micro-v1:0" # すでにある行を書き換える
  stable_version = "1"                         # 手順 1 で確かめた番号
  canary_weight  = 0.1
  ```
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
  - エイリアス化
    ```
    Plan: 3 to add, 3 to change, 2 to destroy.
    ```
  - カナリア
    ```
    Plan: 0 to add, 2 to change, 0 to destroy.
    ```
  - 切り替え
    ```
    Plan: 0 to add, 1 to change, 0 to destroy.
    ```
  - 切り戻し
    ```
    Plan: 0 to add, 1 to change, 0 to destroy.
    ```
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
  - バージョンごとの回数
    - Version 1: 25
    - Version 2: 5
  - ログで見た違い
    - Version 1
      - モデル: nova-lite-v1:0
      - 典型的に回答が50トークン前後で、比較的長い
      - 応答例は「science, technology, history」などを列挙する傾向
    - Version 2
      - モデル: nova-micro-v1:0
      - 回答は31〜54トークン程度で、より簡潔
      - 同じ「Hello」への応答でも、文章量と表現が異なる
- 2-1 切り替えたか、切り戻したか、その理由：
  - 切り替えた：エラー、応答時間、応答内容いずれも問題がなかったため
- 2-1 切り戻しにかかった時間：
  - 0m15.415s
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
  - plan
    ```
    Plan: 0 to add, 1 to change, 0 to destroy.
    ```
  - どちらにそろえたか
    - コードに揃えるために、`terraform apply` を利用してもとに戻した
    - コードとの実物の乖離を許すとコードでの管理が不可能になるため
- 2-2 使った AI と、指示（貼り付け）：
  - 使った AI
    - VS Code GitHub Copilot Chat 拡張機能 (Copilot Fusion)
  - 指示
    ```text
    simplechat の Lambda を、エイリアス live の重み付けで Blue/Green に切り替える作業を手伝ってください。
    作業するディレクトリは simplechat/terraform です。手順は lectures/07/problem.md の「2-1」と同じです。
    なお、ソースコード的には 2-1 を終了し、function version を切り戻す手順まで終わっています。

    Green の変更：<例：index.py の maxTokens を 16 にする（わざと小さくして、回答が途中で切れる Green にする）>
    判断の基準：<例：エラーが 0 件、応答時間が Blue の 2 倍を超えない、回答が途中で切れない（ログの stopReason が max_tokens でない）>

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
    - 実行ログなどは lectures/07/enfancement02-ai.log (コミットしない)などに各ステップごとに追記してあとから検証可能とすること
    ```
- 2-2 ① デプロイの報告と、自分の判断：
  - Green について下記の二点を確認
    - index.py の maxTokens を 16 にするという変更
    - エラーが0件、応答時間がBlueの2倍を超えない、回答が途中で切れない（ログのstopReasonがmax_tokensでない）
  - プラン作成後に、計画の内容の確認と承認を求めた
  - 自分の判断：承認
- 2-2 ② カナリアの状況の報告と、自分の判断：
  - カナリア状況の確認
    ```
    30回のカナリア結果を集計しました。5回すべてのGreenが stopReason=max_tokens で終了しており、停止基準に達しています。エラーと応答時間は基準内ですが、回答切れのため切り戻しを推奨します。結果を監査ログに追記します。
    【承認地点2：カナリア確認後】カナリアの結果は次のとおりです（30回、Lambda statusCode=200/success=true は全回、FunctionError なし）。

    バージョン	役割	回数	エラー	stopReason	warm実行時間（cold start除外）
    1	Blue	25	0	end_turn 25/25	24回、365.01–1192.28 ms、平均535.11 ms
    3	Green	5	0	max_tokens 5/5（各16 output tokens）	4回、367.54–465.40 ms、平均416.42 ms
    CloudWatchのLambda Error: は0件でした。遅延基準も通過しています（Greenの平均・最大ともBlue平均の2倍=1070.22 ms未満）。ただしGreenは全5回とも max_tokens で終了しており、「回答が途中で切れない」基準に失敗しました。

    提案：切り戻し（liveをversion 1に戻し、canary_weight=0）。このまま進める場合は「承認」と選択してください。Greenへ切り替える判断を選ぶこともできますが、基準未達を了承したうえでの選択になります。
    ```
  - 自分の判断
    - 切り戻しを承認
- 2-2 ③ 切り替えの報告と、自分の判断：
  - 報告
    ```
    承認地点3：切り戻しapply前】version 1へ戻すplanを作成しました。まだapplyしていません。

    Planファイル: simplechat/terraform/day7-ai-rollback.tfplan
    SHA-256: dcf57b0bb7acf193e3985a7ddc0e7ea014aaf6088a535368066ffd34b3499569
    Plan: 0 to add, 1 to change, 0 to destroy
    aws_lambda_alias.live からversion 3への10%ルーティングを外し、primary version 1を維持する変更のみです。Lambdaコードや公開バージョンは変更せず、削除・置換もありません。
    この承認済みplanファイルで切り戻しapplyを実行する場合は「承認」と入力してください。
    ```
    ```
    Greenを10%で公開し、カナリア確認後にversion 1へ切り戻しました。両方のapplyは、承認されたplanファイルのハッシュ一致を確認してから実行しています。

    30回の検証では、Blue（v1）が25回、Green（v3）が5回。エラーは0件でした。
    Greenは5回すべて stopReason=max_tokens（各16 output tokens）で終了し、「回答が途中で切れない」基準を満たさなかったため、切り戻しを提案・実行しました。遅延基準は通過しています。
    切り戻し後はaliasがv1のみを指し、テスト呼び出しも ExecutedVersion=1、200:ok。Terraformの再planも No changes. でした。
    enfancement02-ai.log に各段階のplan・判断・結果を記録しました。未コミットです。現在、ソースの maxTokens=16 とGreen v3は残っていますが、liveの利用者にはv1が配信されています。Bedrockへ切り戻すコード変更や追加applyは行っていません。

    terraform validate は成功しました。terraform fmt -check は既存の api_gateway.tf の書式差分を検出しましたが、変更範囲外のため修正していません。
    ```
  - 自分の判断
    - 承認
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：
  - 下記のようにターミナルコマンドでエラー
    ```
    liasはversion 1を主系、version 3を10%に設定できています。30回検証の実行スクリプトが最初の呼び出し後にローカルの表示処理で構文エラーになったため、アプリの応答自体を確認し、修正した集計処理で新たに30回測定します。
    ```
  - 実行ログをファイルに保存するように指定していたが、コマンドのログというよりも自身のやったことの報告となっていた。こちらの指示が不明瞭であったために発生した可能性がある。
  - 自分で行った 2-1 との違い
    - 各工程の確認のステップはむしろ細かい(validateなど)
    - スクリプトなどを駆使して正確に集計する
    - terafform 実行後も、aws コマンドなどで細かく状態を確認

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：後で行う（予定の時期： 12/7）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
