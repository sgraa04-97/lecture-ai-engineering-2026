# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：pydantic-ai v2.57.0 • Python 3.14.6
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
- 気づき・疑問：
awsと公開されているサーバーの違い．

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：ツールをもう一つ公開する
- 結果：
  `app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)` を1行足しただけで、`--list-tools` に `glossary_get_lecture_summary` が増えた
- 気づき・疑問：
エージェント（`app/mcp_agent.py`）も設定ファイルも変えていない。ツールを増やすのはサーバー側で、エージェントはつないだサーバーが公開しているものをそのまま使う、という役割分担が分かった。

