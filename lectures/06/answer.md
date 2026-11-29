# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：search_materials
- STEP 2 の [tool call]：glossary_search_glossary({"query": "LoRA"})
- STEP 3 の [tool call]：fetch_fetch({"url": "https://modelcontextprotocol.io/"})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning'})
- 気づき・疑問：MCPを利用することで、自作ツールだけでなく、公開されているツールや外部で稼働するサービスも共通の仕組みでエージェントから利用できることが分かった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

取り組んだレベル：基礎
やったこと：get_lecture_summary を MCP ツールとして公開し、第2回の講義内容を取得できるようにした。
結果：glossary_get_lecture_summary が正常に呼び出され、第2回「ファインチューニングとLoRA」の要点を取得できた。pytest は 21 passed で全テスト成功。
気づき・疑問：既存のPython関数を1行登録するだけでMCP経由のツールとして利用でき、MCPを使うことで外部機能を共通の仕組みで接続できることが理解できた。
