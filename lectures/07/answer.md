# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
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
- STEP 4 の `cloudfront_distribution_id`："E2U2J91JLGDPMS"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：
{"output": {"message": {"content": [{"text": "銀座は高級店が並ぶ地域として知られており、接待にも適したレストランやバーが数多くあります。以下に、接待におすすめの銀座の店をいくつか紹介します：\n\n1. **すき焼き 平野屋**\n   - 伝統的なすき焼きを楽しめる高級店で、接待に最適です。\n\n2. **割烹 にしむら**\n   - 季節の食材を使った懐石料理を提供する老舗の割烹料理店です。\n\n3. **京料理 清水**\n   - 伝統的な京料理を提供する高級店で、接待にふさわしい雰囲気があります。\n\n4. **フレンチ ラ・メール**\n   - 銀座の中心部に位置し、洗練されたフランス料理を提供するレストランです。\n\n5. **イタリアン リストランテ ダル・ビアンコ**\n   - イタリア料理を提供する高級イタリアンレストランで、接待に適しています。\n\n6. **ステーキ 銀座コージーコーナー**\n   - 上質な牛肉のステーキを提供する老舗のレストランで、接待におすすめです。\n\n7. **焼肉 銀座吉澤**\n   - 高級和牛の焼肉を提供する焼肉店で、接待にふさわしい雰囲気があります。\n\n8. **個室居酒屋 銀座 花さか家**\n   - 個室を完備し、様々な料理を楽しめる居酒屋で、接待に適しています。\n\n9. **中国料理 楼蘭**\n   - 本格的な北京料理を提供する高級中華料理店で、接待にふさわしいです。\n\n10. **寿司 すし久**\n    - 伝統的な江戸前寿司を提供する寿司店で、接待に最適です。\n\nこれらの店は銀座の中心部に位置し、接待にふさわしい雰囲気と料理を提供しています。接待の目的や予算に合わせて、適切な店を選ぶことをおすすめします。"}],　Duration: 2829.36 ms      Billed Duration: 2830 ms 

```text

```

- 気づき・疑問：
今回のコードは難解であったが、デプロイの際の留意点、コストの相場も含め理解が進んだ。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- やったこと：Bedrockチャットボットを作成、デプロイ後に、「天皇の全員の順番」というプロンプトを試した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
【動作】
126代以上の天皇が存在することを示しつつ、実際には主な47天皇の名称を列挙した。
"inputTokens": 9, "outputTokens": 512, "totalTokens": 521, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
Duration: 9035.79 ms      Billed Duration: 9368 ms        Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 331.50 ms
【公開範囲】
・インターネットから誰もアクセス可能だが、チャットを使用できるのは登録されたアドレスのみ。
【構成】
【月額試算】
1. 1 か月の質問数を仮定（利用者 1000 人 × 1 日 20 回 × 25 日 = 500,000 回）
2. 1 回あたりの入力・出力のトークン数:Input 20, Output 512(STEP 5 のログの `usage` より）
3. 入力単価：$0.00000006、出力単価$0.00000024；　
　　※[Amazon Bedrock の料金ページ](https://aws.amazon.com/bedrock/pricing/) より
4. 推論の月額 = 質問数 ×（入力トークン数 × 入力単価 ＋ 出力トークン数 × 出力単価）で計算
　　入力コスト（月額）500,000 × 20 × 0.00000006 = $0.60
  出力コスト（月額）500,000 × 512 × 0.00000024 = $61.44
  合計コスト（月額）$62.04

- AI ツールを使った箇所と、自分で確かめた範囲：terraform. tfvarsのファイルのファイルの変更の方法が分からず、質問した。推論月額の計算も一度任せ、再度確かめた。

- 気づき・疑問：想定はしていたが、通常の使用だと入力コストよりも出力コストの方が大幅に高くなる見込みであること。ユーザーのAIの使用の増加が見込まれる中で、コストが非常に問題になると実感した。技術進化によりコストダウンが必須であると思われる。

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
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
