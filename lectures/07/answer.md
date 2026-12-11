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
- STEP 4 の `cloudfront_distribution_id`：E2H6M5JRGJF68W
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-11T03:45:00.636000+00:00 2026/12/11/[$LATEST]5c729e9e21dd4484ad3501a737bee8d0 Using model: us.amazon.nova-lite-v1:0
2026-12-11T03:45:02.745000+00:00 2026/12/11/[$LATEST]5c729e9e21dd4484ad3501a737bee8d0 Bedrock response: {"output": {"message": {"content": [{"text": "フレイルとサルコペニアは高齢者の健康状態を表す概念で、関連性がありますが、異なる特徴を持っています。フレイルは、身体的衰弱、エネルギー低下、運動速度の低下、筋力低下、歩行速度の減少など、複数の症状が複合的に現れる状態です。これにより、転倒、入院、要介護状態などへの脆弱性が高まります。\n\n一方、サルコペニアは特定の症状で、筋量の減少と筋力低下を特徴とします。筋肉量の減少は年齢とともに自然に起こりますが、サルコペニアは特に激しく、歩行困難や転倒リスクを高めます。\n\nフレイルは複数の健康問題が絡み合う全体的な脆弱性状態であり、サルコペニアは主に筋力と筋肉量の減少に焦点を当てた状態です。両者は独立した概念ですが、多くの場合、サルコペニアはフレイルの一部として現れます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 22, "outputTokens": 247, "totalTokens": 269, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-11T03:45:02.756000+00:00 2026/12/11/[$LATEST]5c729e9e21dd4484ad3501a737bee8d0 REPORT RequestId: 639ac190-cf13-4fbd-a02a-67a25b1b5198     Duration: 3998.36 ms    Billed Duration: 4371 ms        Memory Size: 128 MB     Max Memory Used: 90 MB   Init Duration: 372.12 ms
```

- 気づき・疑問：
本演習を通して、Terraformを利用することで、複数のAWSサービスを組み合わせたアプリケーションを一括で構築できることが分かった。また、planで変更内容を事前に確認することが、安全なデプロイにつながると感じた。
特に、未認証の状態でAPIにアクセスすると401エラーが返されることや、CloudWatch Logsからトークン数、実行時間、メモリ使用量などを確認できる点が興味深かった。
一方で、利用者数が増加した場合に、応答時間や費用がどの程度変化するのか疑問に感じた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装
- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2
- やったこと：
Terraformを用いて、Amazon Bedrockを利用したチャットアプリをAWS上にデプロイした。変更計画から作成されるリソースやLambdaの設定を確認し、認証機能、回答生成、未認証アクセスの拒否が正常に機能することを確認した。また、CloudWatch Logsからトークン数や実行時間を取得し、月額推論費用を試算した。
実装課題では、terraform.tfvarsのmodel_idをNova LiteからNova Microに変更し、planで既存のLambdaの環境変数のみが更新されることを確認してから再デプロイした。同一の質問を用いて比較した結果、Lambdaの実行時間が約12.4%、合計トークン数が約9.3%、月額推論費用の試算額が約47.4%減少した。
最後に、モデルをNova Liteに戻して再デプロイし、正常に回答が生成されることを確認した。復元前後でも実行時間やトークン数に違いが見られたため、モデルの性能を正確に比較するには複数回の測定が必要であると考えた。

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
-動作：

  2026年12月11日12時45分（日本時間）にAmazon Nova Liteを用いて回答生成を行った。入力トークン数は22、出力トークン数は247、合計269トークンであった。Lambdaの実行時間は3998.36 ms、課金対象時間は4371 ms、最大メモリ使用量は90 MBであった。

-公開範囲：

  CloudFrontのURLからチャットアプリの画面にアクセスできるが、チャット機能を利用するにはCognitoによる認証が必要である。ログインしていない状態でAPIにPOSTリクエストを送ったところ、HTTP/2 401が返り、未認証のアクセスが拒否されることを確認した。また、教材の構成では自由なサインアップが禁止され、許可されたメールアドレスのみログインできる。

-月額試算：

  利用者100人、1人当たり1日10回、月20日利用すると仮定し、月間質問数を20,000回とした。
　Amazon Nova Liteの入力単価を100万トークン当たり0.06ドル、出力単価を0.24ドルとして、実測したトークン数か　ら以下のように計算した。
　20,000 × (22 × 0.06 ＋ 247 × 0.24) ÷ 1,000,000 ＝ 1.212ドル/月
　したがって、月額推論費用は約1.21ドルとなった。ただし、LambdaやS3などの費用は含まれておらず、会話履歴や回　答の長さによって推論費用も変動する。
　参考：https://aws.amazon.com/bedrock/pricing/

- AI ツールを使った箇所と、自分で確かめた範囲：
AIツールを利用して、演習の進め方やコマンドの意味の理解、開発環境の不具合への対処、実行ログの分析を行った。AWSへのログイン、Terraformのコマンド実行、変更計画の確認、チャットアプリの動作確認、未認証アクセスの検証については、自分で実行して結果を確認した。
- 気づき・疑問：
Terraformを利用することで、複数のAWSサービスを効率的に構築・管理できることを学んだ。また、AIの指示に従うだけでなく、変更計画や実行結果を自分で確認することが、安全なシステム構築において重要であると感じた。今後は、使用するLLMの違いが回答品質や処理時間、運用費用にどの程度影響するのか検証したい。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
変更した箇所：
simplechat/terraform/terraform.tfvars の model_id を us.amazon.nova-lite-v1:0 から us.amazon.nova-micro-v1:0 に変更した。

変更理由：
使用するLLMの違いによって、回答品質、処理時間、トークン数、推論費用がどの程度変化するのか検証するため。

- plan の差分（最後の行と、変わるリソース）：

- 変更の前後の結果（同じ質問での違い）：
Terraformのplanにより、既存のLambdaの環境変数のみが更新され、リソースの追加や削除が発生しないことを確認した。
Plan: 0 to add, 1 to change, 0 to destroy.

再デプロイを行った結果、以下の出力が得られた。
Apply complete! Resources: 0 added, 1 changed, 0 destroyed.

変更前後で「フレイルとサルコペニアの違いについて、300文字程度で説明してください。」という同一の質問を送り、比較した。

### 結果の比較

| 評価項目 | 入力トークン数 | 出力トークン数 | Lambda実行時間 | 最大メモリ使用量 | 月額推論費用（試算） | 
|---|---|---|---|---|---|
| Nova Lite | 22 | 247 | 269 | 3998.36 ms | 90 MB | $1.212 |
| Nova Micro | 22 | 222 | 244 | 3502.00 ms | 90 MB | $0.637 |

Nova Microに変更したことで、Lambdaの実行時間は約12.4%、合計トークン数は約9.3%、月額推論費用の試算額は約47.4%減少した。
- 戻し方と、戻した結果：
terraform.tfvarsのmodel_idを元のus.amazon.nova-lite-v1:0に変更し、planで差分を確認した後、applyを実行した。
Apply complete! Resources: 0 added, 1 changed, 0 destroyed.
terraform output -raw model_idにより、元のモデルに戻ったことを確認した。また、同じ質問を送信したところ正常に回答が生成され、LambdaのログからもNova Liteが使用されていることを確認できた。復元後の実行時間は3704.61 ms、入力トークン数は22、出力トークン数は199であった。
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
- `terraform destroy` の最後の行：
Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除した。