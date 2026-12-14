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

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2（完了）
- やったこと：`lec07`ブランチを作成し、TerraformとAWS CLIを導入した。AWS SSOでログインして実行アカウントとBedrock Nova Liteの疎通を確認した。state用S3バケットとTerraform設定を作成し、画面をビルドした。Terraformのplanで追加のみであることを確認してapplyし、36リソースを作成した。認証なしのAPIは`HTTP/2 401`を返し、ブラウザログイン後のチャット、Lambdaログ、トークン数、実行時間を確認した。さらにLambdaの生成設定で`temperature`を`0.7`から`0.2`へ変更し、plan/applyで再デプロイして固定質問の前後を比較し、最後に`0.7`へ戻した。発展1ではGemini APIキーをSecrets Managerに保存し、TerraformでLambdaの権限と環境変数を設定して`gemini-3.5-flash-lite`へ切り替えた。planを確認してから適用し、ブラウザーのチャットでGeminiの回答を確認した。発展2の2-1ではLambdaのバージョンと`live`エイリアスを作成し、API Gatewayからエイリアス経由で呼ぶ構成にして、Blue/Greenのカナリア、切り替え、切り戻しを確認した。2-2ではAIの提案と人の承認で同じ流れを行い、品質基準を満たさないGreenをversion 1へ切り戻した。最後にLambdaのトークン上限を512へ戻してversion 4を発行し、`live`はversion 1のまま、Terraform planが`No changes`であることを確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：ログイン前のチャットAPIは`HTTP/2 401`を返し、Lambdaは呼ばれなかった。ログイン後はNova Liteで回答を返し、固定質問では入力14トークン、出力50～52トークン、実行時間約2.7～2.8秒を確認した。構成はCloudFront、S3、Cognito、API Gateway、Lambda、CloudWatch Logs、IAMで、画面とAPIは許可されたCognitoユーザーだけが利用できる。月額推論は、利用者100人が1日10回、20日利用すると質問数20,000回と仮定した。実測の入力14トークン・出力50トークンを用いる試算式は、20,000 ×（14 × 入力単価 + 50 × 出力単価）で、正確なNova Liteのリージョン別単価は料金ページで確認して計算する。
- AI ツールを使った箇所と、自分で確かめた範囲：環境構築、Terraformコマンド、差分確認、解答記録にAIツールを使った。AWSアカウント、Bedrock疎通、stateバケット、plan件数、401、固定質問の応答、トークン数、実行時間、`No changes`の戻し結果は表示内容を自分でも確認した。発展1ではGemini APIの`HTTP 200`と、ブラウザー上の回答を自分で確認した。
- 気づき・疑問：AWS SSO、リージョン、プロファイル名、Terraform stateは設定ごとに分かれていることを確認した。`temperature`を下げると固定質問の表現がやや安定した一方、短い事実確認では出力差は限定的だった。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`simplechat/lambda/index.py`の生成設定`temperature`を基準値`0.7`から`0.2`へ変更した。回答のばらつきを抑えて安定性を確認するためで、モデルや履歴処理は変更していない。
- plan の差分（最後の行と、変わるリソース）：変更後は`Plan: 0 to add, 1 to change, 0 to destroy.`で、`aws_lambda_function.chat`の`source_code_hash`だけが更新された。applyは`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`だった。
- 変更の前後の結果（同じ質問での違い）：固定質問「日本の首都はどこですか。3行で答えてください。」を変更前後で送った。`0.7`では入力14、出力50、実行2.823秒、`0.2`では入力14、出力52、実行2.716秒だった。どちらも東京についての正しい3行回答だったが、`0.2`では「日本最大の都市」や「調和した魅力的な都市」を使い、表現はやや安定して簡潔になった。
- 戻し方と、戻した結果：`temperature`を`0.7`へ戻し、保存したplanを適用した。applyは0追加・1変更・0削除だった。その後の`terraform plan`は`No changes. Your infrastructure matches the configuration.`となり、基準設定へ完全に戻った。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：Google Gemini API の`generateContent`、`gemini-3.5-flash-lite`。
- API の仕様（認証・リクエストとレスポンスの形）：`x-goog-api-key`ヘッダーで認証し、`contents`に`user`/`model`の会話、`generationConfig`に生成設定を入れてPOSTした。応答は`candidates[0].content.parts[].text`から取得し、使用量は`usageMetadata`で確認した。
- API キーの渡し方：AWS CLIからSecrets Managerの`simplechat/gemini-api-key`に保存した。TerraformにはシークレットのARNだけを渡し、Lambda実行ロールはそのシークレットの`secretsmanager:GetSecretValue`だけを許可した。キー自体はコード・Terraform変数・stateに含めていない。
- 観測した失敗と、その原因・修正の根拠：Gemini APIおよびブラウザーチャットでの失敗はなかった。事前の最小APIリクエストは`HTTP 200`を返した。
- 動作の結果（Lambda のログなど）：ブラウザーのチャットで日本語の回答を確認した。事前の最小APIリクエストでは、モデル`gemini-3.5-flash-lite`、入力9・出力38・合計47トークンを確認した。ブラウザーチャットのCloudWatchログ・使用量は未記録。
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：`Plan: 1 to add, 2 to change, 1 to destroy.`でBedrock用IAM権限の追加、Gemini用権限の削除、LambdaとAPI Gatewayの更新を確認して適用した。applyは`Apply complete! Resources: 1 added, 2 changed, 1 destroyed.`で、その後のplanは`No changes. Your infrastructure matches the configuration.`。復元後にブラウザーチャットで回答が返ることを確認し、CloudWatch Logsにも`Using model: us.amazon.nova-lite-v1:0`が記録された。

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：エラー0件、回答が空でなく途中で切れていないこと、コールドスタートを除くGreenの`Duration`がBlueの2倍以内。30回中Greenが3件未満なら、もう30回呼んで判断する。
- 2-1 Green の変更：`terraform.tfvars`の`model_id`を`us.amazon.nova-micro-v1:0`に変更し、Blue（Nova Lite）からGreen（Nova Micro）へモデルだけを変更する。
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：エイリアス基準構成は`Plan: 3 to add, 3 to change, 2 to destroy.`。適用後の初期バージョンは`1`で、ブラウザーから回答が返ることを確認した。10%カナリアは`Plan: 0 to add, 2 to change, 0 to destroy.`。全体切り替えとTerraformでの切り戻しは各`Plan: 0 to add, 1 to change, 0 to destroy.`。
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：30回の呼び出しでversion 1（Nova Lite）が26回、version 2（Nova Micro）が4回。30件すべて回答成功、アプリのエラーは0件。`max_tokens`で終了したログは0件。各バージョン1回ずつコールドスタートがあり、除外後の`REPORT Duration`はversion 1が25件で平均693.4 ms（最小418.0、最大2009.6）、version 2が3件で平均372.0 ms（最小365.7、最大379.5）。Greenの回答例は「Hello! How can I assist you today?」で、質問に沿い途中切れなし。
- 2-1 切り替えたか、切り戻したか、その理由：事前基準を満たしたため、利用者の判断でversion 2へ全体切り替えした。適用後、エイリアスはversion 2を100%指し、30回の呼び出しすべてがversion 2で成功した。その後、Terraformでversion 1（Blue）へ切り戻し、エイリアスがversion 1を指すこととplanが`No changes`であることを確認した。
- 2-1 切り戻しにかかった時間：保存済みplanを適用するTerraformコマンドの実測は13.564秒。
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：問題指定のAWS CLIで`live`をversion 2へ変更し、Terraform planに`function_version = "2" -> "1"`、`Plan: 0 to add, 1 to change, 0 to destroy.`が出ることを確認した。Terraform設定を正としてそろえる判断をし、planを適用。aliasはversion 1に戻り、その後のplanは`No changes`。
- 2-2 使った AI と、指示（貼り付け）：VS Code Copilot（このAIアシスタント）を使用。

```text
simplechat の Lambda を、エイリアス live を使って lectures/07/problem.md の「2-2」の手順で進めてください。作業ディレクトリは simplechat/terraform です。

Green の変更：simplechat/lambda/index.py の inferenceConfig.maxTokens を 512 から 16 に変更する。
判断基準：四季を尋ねる質問への回答に「春・夏・秋・冬」がすべて含まれ、stopReason が max_tokens ではなく、エラーがないこと。30回中Greenが3件未満なら、もう30回呼んで判断する。

次の3か所で作業を止め、私の承認を待ってください。
1. Green をデプロイする apply の前：実行先のリージョン、planの件数、変更リソース、置き換えの有無を報告する。アカウントIDは表示しない。
2. カナリア確認後：バージョン別の回数・エラー・応答時間・回答内容・stopReasonを報告し、基準に照らした切り替え/切り戻し案を出す。
3. 切り替えまたは切り戻しの apply の前：plan内容を報告する。

承認された保存済みplanだけをapplyし、-auto-approveは使わない。変更するファイルは simplechat/lambda/index.py と simplechat/terraform/terraform.tfvars のみ。terraform destroy、terraform state、force-unlock、承認のないAWS変更はしない。アカウントID・メールアドレス・トークンを報告せず、想定外の差分や失敗があれば止めて報告する。
```
- 2-2 ① デプロイの報告と、自分の判断：対象は指定profile・`us-east-1`。planは`Plan: 0 to add, 2 to change, 0 to destroy.`で、Lambdaコード更新と新バージョン発行、`live`の10% routingを確認。置き換え・削除なし。利用者がplanを確認して承認し、applyは`0 added, 2 changed, 0 destroyed`、Greenはversion 3。
- 2-2 ② カナリアの状況の報告と、自分の判断：30回でversion 1（Nova Lite）24回、version 3（Nova Micro）6回。全件成功・空回答なし、アプリエラー0件。四季すべてを含む回答はversion 1が24件、version 3は0件。stopReasonはversion 1が`end_turn` 24件、version 3が`max_tokens` 6件。コールドスタートを除く`Duration`はversion 1が22件で平均1593.1 ms、version 3が5件で平均434.0 ms。Greenの回答は「春（」で途切れた。品質基準を満たさないため、AIはversion 1への切り戻しを推奨し、利用者も切り戻しを選択した。
- 2-2 ③ 切り替えの報告と、自分の判断：切り戻しplanは`Plan: 0 to add, 1 to change, 0 to destroy.`で、`live`のversion 3への10% routingを削除してversion 1に戻す内容。利用者がplanを確認して承認し、applyは`0 added, 1 changed, 0 destroyed`。適用後のaliasはversion 1、追加routingなし。確認の30回もすべてversion 1で、四季を含む回答が30件、エラー・空回答は0件だったため、切り戻し完了と判断した。その後、Green用に16だった`maxTokens`を512へ戻すplan（`0 to add, 1 to change, 0 to destroy`）も別途承認してapplyした。新しいversion 4が発行されたが、aliasはversion 1のままで、その後のTerraform planは`No changes`。
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：承認前にGreenのデプロイと切り戻しplanの適用をせず、カナリアも指定の30回を確認してから報告した。重大なルール違反はなかった。2-1では自分でCLI/Terraformを順に操作して判断したのに対し、2-2ではAIがplan作成・実行・集計・提案を行い、人が各段階で出力を確認して承認した。Greenの失敗を応答時間だけで評価せず、回答内容と`stopReason`で判断した。

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：発展1・2の作業中のため未完了。基礎終了時の片付け後にAWS環境を再作成しており、発展課題完了後に再度片付ける。
- `terraform destroy` の最後の行（基礎終了時）：`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除（基礎終了時。`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット <BUCKET_NAME> を削除しました。`
