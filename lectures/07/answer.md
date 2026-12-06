# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`No changes. Your infrastructure matches the configuration.`
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
現在のstateでは初回作成ではなく差分なしだったため、このブロックはplanに表示されなかった。
```

- STEP 4 の apply の最後の行：`Apply complete! Resources: 0 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`EAMEQV69MU3AS`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T10:00:11.579000+00:00 2026/12/06/[$LATEST]222f1e9fab1e4c4994357439203e0618 Using model: us.amazon.nova-lite-v1:0
2026-12-06T10:00:12.407000+00:00 2026/12/06/[$LATEST]222f1e9fab1e4c4994357439203e0618 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできるでしょうか？質問や話題があれば、遠慮なく教えてくださいね。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 3, "outputTokens": 28, "totalTokens": 31, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T10:00:12.420000+00:00 2026/12/06/[$LATEST]222f1e9fab1e4c4994357439203e0618 REPORT RequestId: d4bec5fc-4b0f-480b-b84e-284aaa6cc48e Duration: 2616.48 ms Billed Duration: 2951 ms Memory Size: 128 MB Max Memory Used: 90 MB Init Duration: 334.14 ms
```

- 気づき・疑問：ログイン前のAPI呼び出しが401になり、Lambdaへ認証済み以外のリクエストが通らないことを確認できた。現在のstateでは差分がなく、初回作成時の36リソースを再度planできている環境ではなかった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：AWS SSOでログインし、Terraformの初期化・検証・plan・applyを実行した。ログイン前のchat API呼び出しが401になることと、LambdaのBedrock応答・トークン数・実行時間を確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：Lambdaのログで`Using model: us.amazon.nova-lite-v1:0`を確認し、1回の応答で入力3トークン・出力28トークン・合計31トークン、実行時間2616.48 msであった。応答は正常な`end_turn`で停止した。
  - 公開範囲：画面はCloudFrontの公開URLから配信されるが、チャットは許可されたCognitoユーザーのログイン後だけ利用できる。ログイン前のAPIは`HTTP/2 401`で拒否され、サインアップ画面もない。
  - 構成：CloudFrontとS3で画面を配信・保存し、Cognitoで利用者を認証し、API GatewayからLambdaへリクエストを渡す。LambdaはBedrockへ問い合わせ、CloudWatch Logsへログを記録する。
  - 月額試算：利用者100人×1日10回×20日＝20,000回と仮定した。実測値の入力3・出力28トークンを使用し、USリージョンのAmazon Nova Liteの参考単価として入力$0.06/1Mトークン、出力$0.24/1Mトークンを用いると、20,000 ×（3×$0.06/1M＋28×$0.24/1M）＝約$0.14/月になる。会話履歴を含む実運用では入力トークンが増えるため、この値は短い単発会話の概算である。
- AI ツールを使った箇所と、自分で確かめた範囲：answer.mdの記録整理にAIを使った。Terraformの出力、401応答、CloudWatch Logsの値は実行結果で確認し、未確認の画面ログインやメールは推測して記載していない。
- 気づき・疑問：差分を読んでから適用することで、実物の状態とTerraform設定の一致を確認できた。認証なしのAPIが401になることと、ログにトークン数と実行時間が残ることが、動作確認と料金試算に有用だった。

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
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<アカウントID伏せ>-us-east-1 を削除しました。`
