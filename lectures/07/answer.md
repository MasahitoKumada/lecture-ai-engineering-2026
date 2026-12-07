# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + filename         = "./.build/chat_lambda.zip"
      + function_name    = "simplechat-chat"
      + handler          = "index.lambda_handler"
      + memory_size      = 128
      + runtime          = "python3.14"
      + timeout          = 30
      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }
    }
```

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E3VNAU25DAFCLR`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：ログイン後の会話を送っていないため、この時点では該当ログなし。

```text
該当なし（認証なしのAPI呼び出しは401で、Lambdaは呼ばれなかった）
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装
- やったこと：`lec07`ブランチを作成し、TerraformとAWS CLIを導入した。AWS SSOでログインして実行アカウントとBedrock Nova Liteの疎通を確認した。state用S3バケットとTerraform設定を作成し、画面をビルドした。Terraformのplanで追加のみであることを確認してapplyし、36リソースを作成した。認証なしのAPIは`HTTP/2 401`を返し、ブラウザログイン後のチャット、Lambdaログ、トークン数、実行時間を確認した。さらにLambdaの生成設定で`temperature`を`0.7`から`0.2`へ変更し、plan/applyで再デプロイして固定質問の前後を比較し、最後に`0.7`へ戻した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：ログイン前のチャットAPIは`HTTP/2 401`を返し、Lambdaは呼ばれなかった。ログイン後はNova Liteで回答を返し、固定質問では入力14トークン、出力50～52トークン、実行時間約2.7～2.8秒を確認した。構成はCloudFront、S3、Cognito、API Gateway、Lambda、CloudWatch Logs、IAMで、画面とAPIは許可されたCognitoユーザーだけが利用できる。月額推論は、利用者100人が1日10回、20日利用すると質問数20,000回と仮定した。実測の入力14トークン・出力50トークンを用いる試算式は、20,000 ×（14 × 入力単価 + 50 × 出力単価）で、正確なNova Liteのリージョン別単価は料金ページで確認して計算する。
- AI ツールを使った箇所と、自分で確かめた範囲：環境構築、Terraformコマンド、差分確認、解答記録にAIツールを使った。AWSアカウント、Bedrock疎通、stateバケット、plan件数、401、固定質問の応答、トークン数、実行時間、`No changes`の戻し結果は表示内容を自分でも確認した。
- 気づき・疑問：AWS SSO、リージョン、プロファイル名、Terraform stateは設定ごとに分かれていることを確認した。`temperature`を下げると固定質問の表現がやや安定した一方、短い事実確認では出力差は限定的だった。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`simplechat/lambda/index.py`の生成設定`temperature`を基準値`0.7`から`0.2`へ変更した。回答のばらつきを抑えて安定性を確認するためで、モデルや履歴処理は変更していない。
- plan の差分（最後の行と、変わるリソース）：変更後は`Plan: 0 to add, 1 to change, 0 to destroy.`で、`aws_lambda_function.chat`の`source_code_hash`だけが更新された。applyは`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`だった。
- 変更の前後の結果（同じ質問での違い）：固定質問「日本の首都はどこですか。3行で答えてください。」を変更前後で送った。`0.7`では入力14、出力50、実行2.823秒、`0.2`では入力14、出力52、実行2.716秒だった。どちらも東京についての正しい3行回答だったが、`0.2`では「日本最大の都市」や「調和した魅力的な都市」を使い、表現はやや安定して簡潔になった。
- 戻し方と、戻した結果：`temperature`を`0.7`へ戻し、保存したplanを適用した。applyは0追加・1変更・0削除だった。その後の`terraform plan`は`No changes. Your infrastructure matches the configuration.`となり、基準設定へ完全に戻った。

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
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット <BUCKET_NAME> を削除しました。`
