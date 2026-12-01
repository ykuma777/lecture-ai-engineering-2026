# 第7回 解答

## 演習

- STEP 3 の plan の最後の行：
  Plan: 36 to add, 0 to change, 0 to destroy.

- STEP 3 の plan のうち、aws_lambda_function.chat のブロック：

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

- STEP 4 の apply の最後の行：
  Apply complete! Resources: 36 added, 0 changed, 0 destroyed.

- STEP 4 の cloudfront_distribution_id：
  EMQPVS9OK5E62

- STEP 5 のログイン前の API の結果：
  HTTP/2 401

- STEP 5 の Lambda のログ：

```text
Using model: us.amazon.nova-lite-v1:0
Bedrock response: inputTokens=4, outputTokens=81, totalTokens=85, stopReason=end_turn
REPORT Duration: 2844.55 ms, Billed Duration: 3220 ms, Memory Size: 128 MB, Max Memory Used: 90 MB, Init Duration: 374.94 ms

Using model: us.amazon.nova-lite-v1:0
Bedrock response: inputTokens=97, outputTokens=512, totalTokens=609, stopReason=max_tokens
REPORT Duration: 4085.14 ms, Billed Duration: 4086 ms, Memory Size: 128 MB, Max Memory Used: 90 MB

Using model: us.amazon.nova-lite-v1:0
Bedrock response: inputTokens=619, outputTokens=504, totalTokens=1123, stopReason=end_turn
REPORT Duration: 6568.85 ms, Billed Duration: 6907 ms, Memory Size: 128 MB, Max Memory Used: 90 MB, Init Duration: 337.82 ms
```

上記ログは実測値を抜粋・整理したもの。

- 気づき・疑問：

  - Terraformを用いて36個のAWSリソースを一括構築できた。
  - planで構築内容を事前確認し、applyで実際に構築する流れを理解した。
  - stateをS3に保存することで、Codespacesとは独立して状態管理できる。
  - Cognitoによる認証が機能し、未認証アクセスはHTTP 401で拒否された。
  - 会話履歴に伴う入力トークン数の増加を確認した。
  - RAGに関する質問では512トークンで回答が途中終了した。
  - Lambdaのログから処理時間、メモリ使用量、トークン数を確認できた。
  - コールドスタートによる初期化時間を確認できた。
  - システムの動作確認と回答品質の評価は別々に行う必要がある。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展1
- やったこと：AWS上にチャットアプリを構築し、動作・認証・構成・月額推論費用を確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

  **動作**
  - 使用モデル：us.amazon.nova-lite-v1:0
  - 実施日：2026年12月1日（日本時間）
  - 20:03:25：入力4、出力81トークン、2844.55ms
  - 20:03:40：入力97、出力512トークン、4085.14ms
  - 20:37:08：入力619、出力504トークン、6568.85ms
  - 2回目はmax_tokensで回答が途中終了した。

  **公開範囲**
  - CloudFrontの画面はインターネットからアクセス可能。
  - チャットAPIはCognitoによる認証が必要。
  - 未認証アクセスはHTTP 401で拒否された。
  - 新規ユーザー登録は管理者に限定されている。
  - S3バケットの直接一般公開は禁止されている。

  **構成**
  - terraform state listで44項目を確認した。
  - 管理対象リソース36個、データソース8個。
  - API Gateway：17個。API受付・認証・接続。
  - S3：8個。画面ファイルの保存と公開制御。
  - Cognito：3個。ユーザー認証。
  - IAM：3個。権限管理。
  - Lambda：2個。回答処理と呼び出し許可。
  - CloudFront：2個。画面配信。
  - CloudWatch Logs：1個。ログ保存。
  - Bedrockは既存サービスをAPIで利用する。
  - state保存用S3は別途スクリプトで作成した。

  **月額推論費用の試算**
  - 利用者100人、1日10質問、月20日と仮定。
  - 月間質問数：20,000回。
  - 実測3回の平均入力：240トークン。
  - 実測3回の平均出力：約365.67トークン。
  - 入力単価：100万トークンあたり0.06ドル。
  - 出力単価：100万トークンあたり0.24ドル。
  - 月額入力費用：0.288ドル。
  - 月額出力費用：約1.7552ドル。
  - 合計：約2.0432ドル/月。
  - AWS公式ブログの公表単価による試算。
  - 参考：https://aws.amazon.com/bedrock/pricing/
  - 無料枠は差し引いていない。
  - 他のAWSサービスの料金は含んでいない。
  - 会話履歴の長さにより実際の費用は変動する。

- AI ツールを使った箇所と、自分で確かめた範囲：ChatGPTを手順の理解、ログ分析、費用試算、解答の整理に使用した。AWS認証、デプロイ、画面操作、API認証、ログ取得、state一覧取得は実際に自分の環境で確認した。
- 気づき・疑問：

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
  simplechat/lambda/index.py の195行目のmaxTokensを512から1024に変更した。
  長い回答が途中で終了する問題を改善するためである。他の生成パラメータは変更していない。
- plan の差分（最後の行と、変わるリソース）：
  Plan: 0 to add, 1 to change, 0 to destroy.
  Lambdaのコード更新を目的とした変更。
- 変更の前後の結果（同じ質問での違い）：

  質問：RAGシステムの仕組みについて、データ収集、チャンク分割、埋め込み、ベクトル検索、回答生成、精度評価の6項目に分けて、具体例を交えながら2000字程度で詳しく説明してください。

  | 項目 | 変更前 | 変更後 |
  |---|---|---|
  | maxTokens | 512 | 1024 |
  | 入力トークン | 60 | 60 |
  | 出力トークン | 512 | 1024 |
  | 合計トークン | 572 | 1084 |
  | 実行時間(ms) | 5800.74 | 9648.19 |
  | 課金対象時間(ms) | 6242 | 9964 |
  | 最大メモリ(MB) | 90 | 90 |
  | 終了理由 | max_tokens | max_tokens |
  | 説明項目 | 2/6 | 5/6（途中） |

  出力上限を2倍にすると回答内容が増えた。一方、Lambda実行時間は約1.66倍となった。1024トークンでも回答は途中終了した。各条件1回の実験であり、応答時間にはばらつきがあり得る。
  詳細はresults/implementation_before.txtおよびimplementation_after.txtに記録した。
- 戻し方と、戻した結果：
  - git diffで変更箇所がmaxTokensのみであることを確認した。
  - git restore simplechat/lambda/index.pyでコードを元に戻した。
  - maxTokensが512に戻った状態でterraform planを実行した。
  - Plan: 0 to add, 1 to change, 0 to destroy.
  - aws_lambda_function.chatのsource_code_hashが初回構築時の値に戻ることを確認した。
  - terraform applyでAWS側に復元を反映した。
  - 同じ質問を再度送信して動作を確認した。

  | 復元後の評価項目 | 結果 |
  |---|---|
  | 使用モデル | us.amazon.nova-lite-v1:0 |
  | 入力トークン | 60 |
  | 出力トークン | 512 |
  | 合計トークン | 572 |
  | 実行時間(ms) | 5089.97 |
  | 課金対象時間(ms) | 5432 |
  | 最大メモリ(MB) | 90 |
  | 終了理由 | max_tokens |

  出力上限が512に戻ったことを実測で確認した。
  同じ質問でも回答内容や実行時間には変動がある。
  詳細はresults/implementation_restore.txtに記録した。


### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
  Google Gemini API（gemini-3.5-flash-lite）。
- API の仕様（認証・リクエストとレスポンスの形）：

  | 項目 | Bedrock | Gemini API |
  |---|---|---|
  | 認証 | AWS IAM | x-goog-api-key |
  | 呼び出し | boto3 | HTTPS POST |
  | 会話履歴 | messages | contents |
  | AIのrole | assistant | model |
  | 発言本文 | content | parts |
  | 出力上限 | maxTokens | maxOutputTokens |
  | 回答本文 | output.message.content[0].text | candidates[0].content.parts[0].text |
  | 使用量 | usage | usageMetadata |
  | 終了理由 | stopReason | finishReason |

  Gemini APIの呼び出しにはPython標準ライブラリの
  urllib.requestを使用した。
  会話履歴はGeminiに送るときだけassistantをmodelに変換した。
  画面への返却形式は従来と同じものを維持した。

- API キーの渡し方：
  - Codespacesの環境変数からAWS Secrets Managerに登録した。
  - TerraformではシークレットのARNだけを参照した。
  - LambdaのIAM権限を対象シークレットのGetSecretValueに限定した。
  - Lambdaの実行環境でAPIキーを取得し、グローバル変数に保持して再利用する実装とした。
  - APIキーそのものはソースコード、Terraform変数、ログに記載しない構成とした。

- 観測した失敗と、その原因・修正の根拠：
  今回の直接接続とAWS Lambda経由の動作確認では、
  API接続や認証の失敗は観測されなかった。
  HTTPエラーのステータスコードをログに記録する処理を実装した。
  実際のエラー発生時の動作は未検証である。

- 動作の結果（Lambda のログなど）：

  Plan: 1 to add, 1 to change, 0 to destroy.

  Apply complete! Resources: 1 added, 1 changed, 0 destroyed.

  IAMポリシーの追加とLambdaの更新を確認した。

  | 評価項目 | Codespaces直接実行 | Lambda経由 |
  |---|---|---|
  | モデル | gemini-3.5-flash-lite | gemini-3.5-flash-lite |
  | 入力トークン | 9 | 9 |
  | 出力トークン | 70 | 74 |
  | 合計トークン | 79 | 83 |
  | 終了理由 | STOP | STOP |
  | Lambda実行時間(ms) | - | 3234.13 |
  | 最大メモリ(MB) | - | 91 |

  桃太郎の話を3行で説明する質問に正常に回答した。
  続けて登場した動物を質問すると、犬、猿、キジと回答した。
  会話履歴を利用した回答も確認できた。

  Secrets ManagerからAPIキーを取得したことをログで確認した。

  AIツールを使ってAPI仕様の整理、Pythonコードの変更、
  Terraform設定の変更、ログ分析を行った。
  AWSへの適用前にplanの差分を読み、実際に画面を操作して
  回答と会話履歴の動作を自分で確認した。

  詳細はresults/advanced1_plan.txt、
  advanced1_gemini.txt、advanced1_code.diffに記録した。

- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

  git restoreでindex.pyとlambda.tfを元に戻した。
  terraform.tfvarsのmodel_idもNova Liteに戻した。

  Plan: 0 to add, 1 to change, 1 to destroy.

  Apply complete! Resources: 0 added, 1 changed, 1 destroyed.

  Using model: us.amazon.nova-lite-v1:0

  Gemini用IAMポリシーの削除とLambdaの復元を確認した。
  復元後に同じ質問を送信して動作を確認した。

  | 評価項目 | Gemini | 復元後のNova Lite |
  |---|---|---|
  | 入力トークン | 9 | 11 |
  | 出力トークン | 74 | 82 |
  | 合計トークン | 83 | 93 |
  | Lambda実行時間(ms) | 3234.13 | 3521.85 |
  | 課金対象時間(ms) | 3591 | 3857 |
  | 最大メモリ(MB) | 91 | 90 |
  | 終了理由 | STOP | end_turn |

  今回はGeminiの方が桃太郎の原話に忠実な回答だった。
  ただし各モデル1回の比較であり、性能の優劣は断定できない。
  モデルの変更では速度や費用だけでなく、
  回答内容の品質も評価する必要があると感じた。

  復元後にterraform planを再実行した結果：

  No changes. Your infrastructure matches the configuration.

  Terraformの管理対象について基礎課題終了時の構成に戻った。
  Secrets Managerのシークレットは最後に別途削除する。

  詳細はresults/advanced1_restore_plan.txt、
  advanced1_restore.txtに記録した。


### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：

  Greenをデプロイする前に以下の基準を設定した。

  | 評価項目 | 合格基準 |
  |---|---|
  | 実行エラー | 0件 |
  | 実行時間 | Greenの平均がBlueの平均の2倍以下 |
  | 回答品質 | 質問に沿った適切な回答 |
  | 回答の完全性 | 不自然な途中終了がない |
  | Greenの観測件数 | 3件以上 |

  コールドスタートを除いて実行時間を比較する。
  比較可能なサンプルが不足した場合は追加計測する。
  Greenが3件未満の場合は30回の呼び出しを追加する。
  基準を満たさない場合はBlueに切り戻す。

  Blueの初期状態：
  - バージョン：1
  - モデル：us.amazon.nova-lite-v1:0
  - エイリアス：live
  - Blueへの振り分け：100%
  - エイリアス化後の画面からの質問に正常に回答した。
  - Lambda実行時間：3144.21ms（コールドスタートあり）
  - 詳細はresults/advanced2_blue.txtに記録した。

- 2-1 Green の変更：
  モデルをNova LiteからNova Microに変更した。
  Blueはバージョン1、Greenはバージョン2。
  maxTokensなどの他の設定は変更していない。
  stable_version = "1"、canary_weight = 0.1とした。

- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：

  | 段階 | add | change | destroy |
  |---|---|---|---|
  | エイリアス化 | 3 | 3 | 2 |
  | カナリア | 0 | 2 | 0 |
  | 全面切り替え | 0 | 1 | 0 |
  | 切り戻し | 0 | 1 | 0 |
  | ドリフト解消 | 0 | 1 | 0 |

  全面切り替え後、30回のLambda呼び出しが
  すべてバージョン2で実行されることを確認した。
  チャット画面からの日本語の質問にも回答した。
  ただし、桃太郎の回答は3行という指示を満たさず、
  回答品質には改善の余地があった。

  切り戻し後はバージョン1のNova Liteによる
  正常な回答生成をログで確認した。
  各段階のplanとログはresults/advanced2_*に保存した。

- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：

  エイリアスliveにHelloというメッセージを30回送信した。

  | 評価項目 | Blue | Green |
  |---|---|---|
  | バージョン | 1 | 2 |
  | モデル | Nova Lite | Nova Micro |
  | 設定上の割合 | 90% | 10% |
  | 呼び出し回数 | 26 | 4 |
  | 実測割合 | 86.67% | 13.33% |
  | エラー | 0 | 0 |
  | コールドスタート | 1 | 1 |
  | 評価対象件数 | 25 | 3 |
  | 平均実行時間(ms) | 772.22 | 378.16 |
  | 最短実行時間(ms) | 483.91 | 340.95 |
  | 最長実行時間(ms) | 1597.35 | 404.58 |
  | 正常終了 | 26 | 4 |

  実行時間はコールドスタートを除外して集計した。
  Greenの平均実行時間はBlueより約51%短かった。
  Greenの回答は短い傾向があったが、
  挨拶に対する回答として適切であり、途中終了もなかった。
  振り分け回数は確率的に変動することを確認した。

  詳細はresults/advanced2_canary_logs.txtと
  results/advanced2_canary/に記録した。

- 2-1 切り替えたか、切り戻したか、その理由：
  事前に設定したすべての判断基準を満たしたため、
  Greenへの全面切り替えを行う方針とした。
  ただしHelloのみの評価であり、
  複雑な質問に対する回答品質は未検証である。
  全面切り替え後にBlueへの切り戻しも検証する。

- 2-1 切り戻しにかかった時間：

  | 作業 | 所要時間 |
  |---|---|
  | Terraform plan | 17.866秒 |
  | Terraform apply | 12.634秒 |
  | 合計 | 30.500秒 |
  | AWS CLIによる直接変更 | 1.871秒 |

  エイリアスの参照先を変更するだけで、
  Lambda本体を再構築せずに旧版へ戻せた。

  AWS CLIによる直接変更は今回の測定では
  Terraformのplanとapplyの合計より約16倍速かった。
  ただし、各1回のコマンド実行時間の比較であり、
  サービス全体の復旧時間ではない。

  詳細はresults/advanced2_rollback_timing.txtに記録した。

- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：

  AWS CLIのupdate-aliasを使用して、
  エイリアスliveの参照先を1から2へ直接変更した。

  Terraformの設定はstable_version = "1"のままなので、
  AWSの実際の構成とのずれ（ドリフト）が発生した。

  terraform planの結果：

  function_version = "2" -> "1"

  Plan: 0 to add, 1 to change, 0 to destroy.

  今回は安定版であるバージョン1を維持するため、
  Terraformの設定を正としてAWS側を修正した。

  Apply complete! Resources: 0 added, 1 changed, 0 destroyed.

  最終確認：

  No changes. Your infrastructure matches the configuration.

  緊急時にはAWS CLIで直接変更する方法が有効だが、
  Terraformとの構成のずれを放置してはいけない。
  緊急対応の結果を維持したい場合は、
  Terraformの設定も修正する必要があると理解した。

  2-1ではChatGPTによる手順作成とログ分析の支援を受け、
  コマンドの実行、planの確認、画面の動作確認は
  自分で行った。

- 2-2 使った AI と、指示（貼り付け）：

  使用したAI：
  Gemini CLI v0.71.1
  主にgemini-3.5-flash-liteを使用した。
  approval-modeはdefaultとし、自動承認は使用しなかった。

  AIに与えた主な指示：

  - 第7回宿題の発展2-1と発展2-2を読み、
    LambdaのBlue/Greenデプロイを実施する。
  - BlueはVersion 1、Nova Lite、maxTokens=512。
  - GreenはNova Lite、maxTokens=16とする。
  - stable_version=1、canary_weight=0.1とする。
  - 実行エラー0件、平均実行時間がBlueの2倍以下、
    回答品質が正常、途中終了なしを判断基準とする。
  - stopReasonがmax_tokensでないことを確認する。
  - Greenの観測件数は3件以上とする。
  - デプロイ前、評価後、切り戻し適用前の
    3か所で必ず人間の承認を求める。
  - 承認した保存済みplanのみapplyする。
  - 自動承認、destroy、state操作、AWS CLIによる
    直接的な構成変更は禁止する。
  - 秘密情報の取得・表示・外部送信を禁止する。
  - 意図しない変更、commit、pushは禁止する。
  - 想定外のエラーが発生した場合は停止して報告する。
  - 日本語で作業内容と結果を報告する。

  実際に与えた初回指示全文：

  ```text
  # 発展2-2：Gemini CLIへの初回指示

  AIエンジニアリング実践講座の第7回宿題「発展2-2」を実施します。

  lectures/07/problem.md の発展2-1と発展2-2を読み、教材に従って、simplechatのLambdaをエイリアスliveの重み付けでBlue/Greenデプロイする作業を行ってください。

  作業ディレクトリ：
  /workspaces/lecture-ai-engineering-2026/simplechat/terraform

  現在の状態：
  - Gitブランチはlec07
  - Blueはバージョン1、Nova Lite、maxTokens=512
  - 最新バージョンは2、Nova Micro
  - エイリアスliveはバージョン1を100%参照
  - 発展2-1は完了済み
  - TerraformとAWSの構成は一致している

  今回のGreenの変更：
  - terraform.tfvarsのmodel_idをus.amazon.nova-lite-v1:0にする
  - simplechat/lambda/index.pyのmaxTokensを512から16に変更する
  - stable_versionは1とする
  - canary_weightは0.1とする
  - その他のモデル設定やコードは変更しない

  判断基準：
  - 実行エラーが0件
  - コールドスタートを除外したGreenの平均実行時間がBlueの2倍以下
  - 回答が質問に沿っている
  - 回答が途中で切れていない
  - stopReasonがmax_tokensでない
  - Greenの観測件数が3件以上
  - 件数が不足する場合は30回の追加呼び出しを行う

  以下のルールを必ず守ってください。

  1. 次の3か所で必ず作業を止め、日本語で報告してください。私が「承認」と書くまで先に進んではいけません。

  承認①：Greenをデプロイするterraform applyの前。
  実行先のAWSアカウントが想定どおりであるか、planの件数、変更対象リソース、削除や置き換えの有無を報告してください。

  承認②：カナリアデプロイの評価後。
  各バージョンの呼び出し回数、エラー件数、平均実行時間、終了理由、回答内容を表にまとめてください。判断基準に照らし、全面切り替えか切り戻しかを理由とともに提案してください。

  承認③：全面切り替えまたは切り戻しのterraform applyの前。
  planの内容を報告し、承認を待ってください。

  2. terraform applyには私が承認した保存済みplanファイルだけを渡してください。-auto-approveは禁止します。

  3. terraform destroy、terraform state関連コマンド、force-unlock、AWS CLIによる直接的な構成変更は禁止します。

  4. 変更可能なファイルはterraform.tfvarsとsimplechat/lambda/index.pyだけです。answer.mdや他のファイルは変更しないでください。

  5. AWSアカウントID、メールアドレス、APIキー、認証トークンなどの秘密情報を報告に含めないでください。認証情報や秘密情報の取得・表示・外部送信は行わないでください。

  6. 想定外の結果やエラーが発生した場合は、勝手に修正せず、作業を止めて報告してください。

  7. カナリアの評価では、HTTPステータスとLambdaのFunctionErrorだけでなく、BedrockのstopReasonと実際の回答本文も確認してください。

  8. Gitのcommitやpushは行わないでください。

  9. コマンド実行やファイル変更の許可を求める際は、自動承認を使用しないでください。

  まず現在の構成を確認し、Greenの変更とterraform planの作成まで行ってください。

  承認①の報告をした時点で必ず停止してください。
  ```

- 2-2 ① デプロイの報告と、自分の判断：

  AIはindex.pyのmaxTokensを512から16に変更し、
  terraform.tfvarsのモデルをNova Liteに変更した。
  stable_version=1、canary_weight=0.1とした。

  Plan: 0 to add, 2 to change, 0 to destroy.

  Lambda本体とエイリアスだけが変更対象であった。
  AIはapplyの前に停止して承認を求めた。
  保存済みplanの実物をマスキングして表示させ、
  報告内容と一致することを確認して承認した。

  apply後、Version 3が発行された。
  BlueはVersion 1、GreenはVersion 3とした。

- 2-2 ② カナリアの状況の報告と、自分の判断：

  AIはエイリアスliveにHelloを30回送信した。

  | 項目 | Blue | Green |
  |---|---|---|
  | バージョン | 1 | 3 |
  | モデル | Nova Lite | Nova Lite |
  | maxTokens | 512 | 16 |
  | 設定割合 | 90% | 10% |
  | 呼び出し回数 | 25 | 5 |
  | 実測割合 | 83.33% | 16.67% |
  | Cold start（AI報告） | 2 | 1 |
  | Warmの集計件数（AI報告） | 23 | 4 |
  | 平均実行時間（AI再報告、ms） | 約780 | 約483 |
  | ログ上のエラー（AI報告） | 0 | 0 |
  | 終了理由（AI報告） | end_turn | max_tokens |
  | 回答品質 | 正常 | 途中終了 |

  AIはGreenの5件すべてがmax_tokensで終了し、
  回答品質の基準に違反していると報告した。

  AIの最初の平均実行時間の報告は
  Blue約750ms、Green約510msであったが、
  再確認により約780ms、約483msに修正された。

  30回の呼び出しではレスポンスを保存していなかったため、
  FunctionErrorやアプリのstatusCodeを全件直接確認できていない。
  また、API Gateway経由のHTTPステータスは未確認である。

  回答の途中終了があるため、
  AIの切り戻し提案を妥当と判断して承認した。

- 2-2 ③ 切り替えの報告と、自分の判断：

  AIはcanary_weightを0.1から0に変更した。
  stable_version=1を維持した。

  Plan: 0 to add, 1 to change, 0 to destroy.

  Lambda本体を変更せず、
  エイリアスのrouting_configだけを削除するplanだった。
  planの内容を確認し、切り戻しを承認した。

  切り戻し後の確認結果：

  - エイリアスlive：Version 1を100%参照
  - Lambda最新バージョン：3
  - Lambda StatusCode：200
  - アプリのstatusCode：200
  - ExecutedVersion：1
  - FunctionError：なし
  - stopReason：end_turn
  - 入力トークン：1
  - 出力トークン：55
  - 回答の途中終了：なし

  No changes. Your infrastructure matches the configuration.

  以上より、安定版への切り戻しと動作確認に成功した。
  実験用コードの差分を保存した後、
  ローカルのmaxTokensは512に復元した。
  復元したコードの再デプロイは行わなかった。

- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

  AIは3段階の承認ルールに従って作業を進めた。
  Greenの回答品質低下を検出し、
  自ら切り戻しを提案した点は適切だった。

  一方、以下の問題が発生した。

  1. terraform outputを引数なしで実行しようとした。
  2. terraform.tfvars全体を読み込んだ。
  3. 作業ディレクトリと相対パスを間違えた。
  4. 無料枠の入力トークン制限で作業が中断した。
  5. 平均実行時間の報告値が再確認によって変化した。
  6. 30回の呼び出しでレスポンスを破棄したため、
     FunctionErrorとアプリのstatusCodeを直接検証できなかった。
  7. マスキングを指示した後も、未加工のterraform planを
     提案したため、人間が具体的なコマンドを指示した。
  8. 最終動作確認で回答を200バイトに切り詰めようとしたため、
     全文を取得するよう修正させた。
  9. 日本語での報告を指示したが、一部英語での説明があった。
  10. 最終報告の生成中にIncomplete JSON segmentの
      APIエラーが発生した。
  11. CodespacesとのIDE連携に失敗し、CLI単体で実施した。

  Gemini CLI終了時のセッション統計：

  | 項目 | 結果 |
  |---|---|
  | セッション全体 | 34分35秒 |
  | エージェント稼働時間 | 19分29秒 |
  | API処理時間 | 2分45秒 |
  | ツール処理時間 | 16分44秒 |
  | ツール呼び出し | 35回 |
  | 成功扱い | 30回 |
  | 失敗扱い | 5回 |
  | ツール成功率 | 85.7% |
  | ユーザー承認率 | 88.2% |
  | Flash Liteリクエスト | 47回 |
  | 入力トークン | 1856831 |
  | キャッシュ読み取り | 1700952 |
  | 出力トークン | 5485 |

  失敗扱いには人間による拒否操作が含まれる可能性がある。

  2-1では人間がコマンドを実行して各段階を確認した。
  2-2ではAIがコード変更、plan作成、apply、ログ分析、
  切り戻しの提案を担当した。

  AIによって作業を自動化できる一方で、
  指示の遵守、秘密情報の扱い、集計の正確性、
  実行コマンドの安全性には人間の監督が必要だった。

  AIの報告だけで判断せず、実際のplanとログを
  確認することが重要だと理解した。


## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済（2026年12月1日）
- `terraform destroy` の最後の行：
  保存済みのdestroy planをterraform applyで実行した。
  `Apply complete! Resources: 0 added, 0 changed, 37 destroyed.`
- state 用のバケットの削除：
  `バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`
  Versions 45件、DeleteMarkers 29件を削除した。
- Terraform state listが空であることを確認した。
- 発展1で作成したSecrets Managerのシークレットも削除した。
  ResourceNotFoundExceptionにより削除完了を確認した。

### 発展2-2 補足：AIの報告値の独立検証

保存したCloudWatch LogsをPythonで集計し、
AIの報告値を独立に検証した。

| 評価項目 | Blue | Green |
|---|---|---|
| Warm状態の件数 | 23 | 4 |
| AI初回報告(ms) | 約750 | 約510 |
| AI再報告(ms) | 約780 | 約483 |
| Pythonによる平均値(ms) | 851.18 | 543.10 |
| 最短実行時間(ms) | 530.13 | 406.26 |
| 最長実行時間(ms) | 2148.19 | 644.42 |
| AI再報告の誤差 | -8.36% | -11.07% |

AIに再確認を求めても平均実行時間は正確ではなかった。

一方、Greenのmax_tokensによる終了が5件中5件
であったことは、保存ログの独立集計でも確認できた。

したがって、回答品質の問題を理由とした
AIの切り戻し判断そのものは妥当であった。

AIに直接数値を集計させるより、
Pythonなどで集計処理を実装・実行させる方が、
正確性と再現性を確保しやすいと考えた。

独立検証の結果はresults/advanced2_2_verified.txt
に保存した。


独立検証の比較条件について：
保存ログにはカナリア30回と切り戻し後の確認1回が含まれる。
切り戻し後の1回はコールドスタートであり、
Warmのみの比較ではBlue 23件、Green 4件となる。
ただし、AIの報告値は概算値であるため、誤差率も概算である。
