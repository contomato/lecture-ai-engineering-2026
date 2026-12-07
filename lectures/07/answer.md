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
- STEP 4 の `cloudfront_distribution_id`：E1XZPCMD7J05JT
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-02T07:49:55.123000+00:00 2026/12/02/[$LATEST]30ace7cbebe445dba6f8638030649109 Using model: us.amazon.nova-lite-v1:0
2026-12-02T07:49:57.701000+00:00 2026/12/02/[$LATEST]30ace7cbebe445dba6f8638030649109 Bedrock response: {"output": {"message": {"content": [{"text": "はい、月曜日始まりの週は少数派です。世界的に見ると、日曜日始まりの週が最も一般的です。多くの国では日曜日が週末として認識されており、週は日曜日から始まり、土曜日で終わります。これはキリスト教の影響が大きく、日曜日は聖日として休まれる日となっています。\n\n一方で、月曜日始まりの週は主にビジネスや産業の分野で使用されることが多く、特にヨーロッパのいくつかの国や日本などでは月曜日始まりの週が採用されています。しかし、この形式は世界的に見ると少数派です。\n\nまた、他の地域や文化では、別の曜日から週が始まることもあります。例えば、イスラム教徒の国では金曜日が週末となることが多く、週は金曜日から始まります。\n\n結論として、月曜日始まりの週は少数派であり、世界の大多数では日曜日始まりの週が一般的です。ただし、地域や文化、宗教的背景によって週の始まりの日が異なることがあります。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 10, "outputTokens": 230, "totalTokens": 240, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-02T07:49:57.704000+00:00 2026/12/02/[$LATEST]30ace7cbebe445dba6f8638030649109 REPORT RequestId: df7c3d12-7e49-46f5-8fae-1aaf6d7e9a55 Duration: 4305.27 ms    Billed Duration: 4641 ms        Memory Size: 128 MB  Max Memory Used: 90 MB  Init Duration: 335.37 ms
```

- 気づき・疑問：
もともと触っていた技術だったので大きな気づきはなかった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：時刻は標準時刻、モデルはnova-lite-v1:0、入力トークン10、出力トークン230、実行時間 4641ms
  - 公開範囲：URLは誰でも見れる、サインアップは計画で許可して適用された人のみ、ログインしないとチャット機能などは使えない
  - 構成：
     - 画面の配信 → aws_cloudfront_distribution.website
     - 画面ファイルの保存 → aws_s3_bucket.website、aws_s3_object.frontend など
     - 利用者の認証 → aws_cognito_user_pool.chatbot
     - APIの入口 → aws_api_gateway_rest_api.chatbot
     - アプリの処理 → aws_lambda_function.chat
     - 回答の生成 → LambdaからAmazon Bedrockを呼び出す設定
     - ログ → aws_cloudwatch_log_group.chat_lambda
  - 月額試算：月3000回、単純な軽い質問用として入力は平均 20、出力は 300トークンと想定して、月2＄（少なすぎた）
- AI ツールを使った箇所と、自分で確かめた範囲：構成の課題がわからなかったのでcopiltに回答の要求と、確認すべきポイントを説明してもらった
- 気づき・疑問：普段コード編集で使っているときのトークンをきちんと計算したいと思った（出力が膨大になりがちなので）

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->　

- 変更したところと理由：maxtokne 512 -> 1024 長い回答が途切れており、ログを確認すると 512 トークン使い切っていたため
- plan の差分（最後の行と、変わるリソース）：Plan: 0 to add, 1 to change, 0 to destroy. aws_lambda_function.chat
- 変更の前後の結果（同じ質問での違い）：きちんと最後まで出力できた
- 戻し方と、戻した結果：ファイルを戻した

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：gemini-3.5-flash-lite
- API の仕様（認証・リクエストとレスポンスの形）：推奨の仕様
- API キーの渡し方：ステップ3の推奨通り
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
```text
2026-12-04T10:17:00.034000+00:00 2026/12/04/[$LATEST]619dd8b86336482fafa16f241841df55 Using model: gemini-3.5-flash-lite
2026-12-04T10:17:06.263000+00:00 2026/12/04/[$LATEST]619dd8b86336482fafa16f241841df55 Gemini usage: {"promptTokenCount": 10, "candidatesTokenCount": 508, "totalTokenCount": 518, "promptTokensDetails": [{"modality": "TEXT", "tokenCount": 10}], "serviceTier": "standard"}
2026-12-04T10:17:06.265000+00:00 2026/12/04/[$LATEST]619dd8b86336482fafa16f241841df55 REPORT RequestId: ffeaabd4-d3a4-422b-bfcb-c139545d103b    Duration: 7955.81 ms        Billed Duration: 8282 ms        Memory Size: 128 MB     Max Memory Used: 93 MB  Init Duration: 325.80 ms
```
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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-xxx-us-east-1 を削除しました。
