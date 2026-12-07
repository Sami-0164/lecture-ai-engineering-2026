# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行： Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```# aws_lambda_function.chat will be created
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

- STEP 4 の apply の最後の行： Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：EIQSUH45LZ580
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-04T13:01:32.344000+00:00 2026/12/04/[$LATEST]b2078ed7cbc24a3dbdbe125933e89bef Using model: us.amazon.nova-lite-v1:0
2026-12-04T13:01:36.453000+00:00 2026/12/04/[$LATEST]b2078ed7cbc24a3dbdbe125933e89bef Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！私はオープンアシスタントというAIチャットボットです。質問があれば何でも答えますよ。どうぞよろしくお願いします！あなたが何か質問したり、話したいことがあれば、ぜひ教えてください。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 7, "outputTokens": 50, "totalTokens": 57, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T13:01:36.465000+00:00 2026/12/04/[$LATEST]b2078ed7cbc24a3dbdbe125933e89bef REPORT RequestId: 6844fdca-f012-4ff0-bc1d-3f888daad3dd    Duration: 5841.43 ms    Billed Duration: 6162 ms        Memory Size: 128 MB       Max Memory Used: 92 MB  Init Duration: 320.55 ms
```

- 気づき・疑問：今回は運営側が用意したファイル構成に従ってコードを実行することで、実装を体験した。しかし、本来最も難しいのは、これらのファイルを用意するところであると考えるので、各ファイルと記述内容について、AIも活用してもう少し理解を深めたい。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：「こんにちは。あなたは誰ですか？」尋ねたところ、「こんにちは！私はオープンアシスタントというAIチャットボットです。質問があれば何でも答えますよ。どうぞよろしくお願いします！あなたが何か質問したり、話したいことがあれば、ぜひ教えてください。」と回答が返ってきた。
  - 公開範囲：　URL自体は全世界に公開？しかし、認証済アカウントは自分のアドレスのみで、未認証アカウントに対しては401エラーが出る仕様なので、チャットボットを操作できるのは自分のみ。
  - 構成：state listから確認できた構成は以下のとおり：
    - CDN/CloudFront：distributionによる画面配信機能の他、cache_policy.cachingからキャッシュの利用による配信の効率化や、origin_access_controlや、response_header_policyにより、画面側からS3への悪意ある操作の制限や、安全な接続設定等のセキュリティ対策がなされる構成となっている。
    - 画面ファイルの保存/S3：S3内にHTML、CSS、JavaScriptが格納されている他、public_access_blockがあり、S3への外部からの直接アクセスが禁じられた構成になっている。
    - 利用者認証/Cognito：Cognito_poolで利用者アカウントを利用し、user_pool_client.chatbotでCognitoの認証機能をチャットボットが使用できるようにする構成。また、Cognitoの認証をAPIゲートウェイ経由で受け付ける仕組みになっている模様。
    - APIゲートウェイ/API Gateway：APIゲートウェイではRESTのPOSTメソッドが使用されている他、API Gatewayからlambdaの実行が許可される構成になっている。
    - アプリ処理/lambda　及び　回答の生成/Bedrock：アプリの処理は、lambda/index.pyに書かれたコードに沿って実行されるが、index.pyはBedrock上に既に構築されたNova lightを呼び出して、ユーザがPOSTを用いてAPIゲートウェイから受け取った投稿への返信を作成させている。この構成では、Terraform（で作成した環境）が管理しているのは、lambdaがBedrockを呼び出す権限と、呼び出すモデルの2つとなる。
    - ログ/CoudWatch Logs：上記で設定したアプリケーションの動きをログとして保存する構成となっている。
  - 月額試算：インプットトークン数一月150,035,040、アウトプットトークン数10,557,360として、150.03504*0.3 + 10.55736*2.5 = 約71.40USD、日本円で11424円。計算の仮定は以下のとおり。
    - 今回は仮実装として、文字の入出力しかないことを想定。
    - 利用目的については、AIE講座の学習支援チャットボットであると想定。
    - トークン数については、今回のusageの量ではなく、RAGやMCPも用いていることを想定し、一例として、RAGの演習でベクトル検索をした際の入力トークン数6722と、出力トークン数473を一回あたりの平均と想定。なお、RAGの演習の際はGemini-3.5-flash-lightを用いたが、検索する範囲ではAmazonとGoogleのトークンカウントルールは大きく変わらないということなので、今回の試算に当たっては、Googleのトークン数をそのまま計算に用いることにした。
    - AIE2026講座の受講人数がSlackで確認する限り1751人なので、運営側から参加しているアカウントを15アカウントと仮定し、ユーザ数を1736人と仮定。
    - 1人当たり1週間に3回質問すると仮定し、1人1日当たりの平均質問回数を3/7回と仮定。
    - 以上から、インプットトークン数は、ひと月当たり、1回6722*ユーザ数1736人*一日平均質問回数3/7回*30日=150,035,040。
    - アウトプットトークン数は、ひと月当たり、1回473*ユーザ数1736人*一日平均質問回数3/7回*30日=10,557,360。
- AI ツールを使った箇所と、自分で確かめた範囲：構成については、state listの出力の意味が分からなかったので、AIを使って解説させた。それ以外は自分で確認させた。
- 気づき・疑問：ブラウザで動く単純なチャットボットでも、極めて多くの事項を設定する必要があり、クラウドでのデプロイはその手間をかなり簡素にしていることが、構成を理解し、自分の言葉で説明することで理解できた。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：simplechat/lambda/index.pyのtemperatureを0.7から1.2に変更。モデルそのものは変えずに、挙動の違いを見たかったため。
- plan の差分（最後の行と、変わるリソース）：最後の行はPlan: 0 to add, 1 to change, 0 to destroy.変更される箇所は以下のとおり
``` # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat-chat"
      ~ last_modified                  = "2026-12-04T12:54:28.454+0000" -> (known after apply)
      ~ source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM=" -> "ib+Cdv1T1mpURupXj+QIvl3R0DgGwzkmvC+b+tG5dcc="
        tags                           = {}
        # (30 unchanged attributes hidden)

        # (4 unchanged blocks hidden)
    }
```
- 変更の前後の結果（同じ質問での違い）：変更後、質問に対して500エラーが返ってくるようになった。ログを見てみても、モデルにはユーザからのリクエストがきちんと渡っているにもかかわらず、返答だけが返ってきていないようだった。そこで、Amazon Nova 2 Liteの温度について、設定可能な範囲を調べたところ、0~1.0の間で設定可能ということであった。Terraformでソースコードのハッシュはきちんと変わっているところを見ると、リソースのコードにおいて設定不能な値を定義することが可能になっているが、その場合モデルが動作しないという挙動になる模様。
- 戻し方と、戻した結果：index.pyのtemperatureを0.7にしたところ、500エラーが返ることなく正常に起動した。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-＜アカウント＞-us-east-1 を削除しました。
