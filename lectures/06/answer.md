# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：glossary_search_glossary({'query': 'Model Context Protocol'})
- STEP 4 の [tool call]：glossary_search_glossary({'query': 'Amazon S3'})
- 気づき・疑問：
用語集に「Amazon S3」は見つかりませんでした。…
## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.pyにserver.tool()(tools.search_glossary)を追加
- 結果：
[tool call]   glossary_get_lecture_summary({'lecture': 2})
[tool return] glossary_get_lecture_summary -> # 第2回 ファインチューニングとLoRA
- 気づき・疑問：
変更の確認のところで、実習で変更したファイルも変更ファイルリストに出ていたが、これを戻す手段がわからなかった。