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
