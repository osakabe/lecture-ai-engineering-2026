# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング', 'topics': ['general']}), aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning in S3 buckets'})
- 気づき・疑問：aws_aws___search_documentationについては、日本語で検索した場合にAIがうまく関連文書を取得できず、英語で検索しなおすことがあった。AIへのツール利用の説明には英語で問い合わせることを入れると検索が効率的になるものと考えられる。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと： 演習で使った用語集の MCP サーバー（glossary）に、ツール（`get_lecture_summary`）を追加した。サーバー側の `app/mcp_server.py` を書き換え、一覧にツールが増えたこと及び質問で呼ばれることを確かめた。
- 結果：
  - uv run python -m app.mcp_agent --list-toolsを実行したところ、以下の表示があり、get_lecture_summaryがツール一覧に追加されたことを確認した。
    [glossary_get_lecture_summary]
    指定した回（1始まりの整数）の講義の要点を返す。「第3回では何を学ぶ？」のように、回の内容や関係を聞かれたときに使う。 引数: {"lecture": {"title": "Lecture", "type": "integer"}}
  - uv run python -m app.mcp_agent --trace "第2回では何を学びますか？"を実行したところ、以下の表示があり、get_lecture_summaryが呼び出されていることを確認した。
    [tool call]   glossary_get_lecture_summary({'lecture': 2})
- 気づき・疑問：MCPサーバーを多く登録すると、AI自体が多くのツールから必要なものを判断する必要がありタスク実行の成功率が低下する懸念がある。実際のAIシステムではどのようにMCPサーバー自体と個々のツールをうまくAIに渡すようにしているのか疑問がある。
