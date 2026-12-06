# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
- STEP 2 の [tool call]： glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'S3 Versioning overview', 'topics': ['general']})
- 気づき・疑問：サーバーのjsonファイルを微修正するだけで、外部ツールを容易に使用できるのは意外であった。一方で、信頼できるツールかどうかの見極めは慣れていないと容易でない印象であった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：サーバー側のファイル（mcp_server.py)に、使用可能なツールとしてget_lecture_summary を追加。エージェント側には変更を加えない。
- 結果：新たに書き足したツールが呼ばれることを確認した。
- 気づき・疑問：エージェント側を変更するのみでなく、サーバー側で使用可能なツールを足すのみで呼び出されるツールが変わった。これは、毎回エージェントがサーバー側に毎回使用可能なツール一覧を問い合わせる挙動をするためであることが理解できた。
