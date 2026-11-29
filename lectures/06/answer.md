# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：[glossary_search_glossary]
- STEP 2 の [tool call]： glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]： fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
- 気づき・疑問：出所の分からないサーバーは、使わないということなのだと思うが、「怪しい」サーバーに関する情報、もしくは「信頼できる」サーバーに関する情報は、どこかにまとめてあるのでしょうか？

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 /
- やったこと：基礎、応用と実装までやってみました。
- 結果：
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
第2回では「**ファインチューニングとLoRA**」について学びます。

### 主な内容
1. **事前学習とファインチューニングの違い**
   - ファインチューニングが向く場面（出力形式や口調の調整など）と向かない場面を理解します。
2. **SFT（教師あり微調整）**
   - 入力と出力のペアを用いた学習や、データの質・形式の重要性を学びます。
3. **PEFTとLoRA**
   - 全パラメータを更新するのではなく、小さな低ランク行列だけを学習する「LoRA」の仕組みを通じて、メモリやコストを抑えた効率的な学習手法を理解します。
4. **QLoRAとの関係や過学習への注意**
   - 4bit量子化を組み合わせるQLoRAの仕組みや、過学習、ハルシネーションへの注意点を扱います。
5. **演習**
   - Google Colab上で小さなモデルをLoRAで学習させ、学習の前後で出力の変化を体験します。

（第2回）

--- trace ---
[tool call]   glossary_get_lecture_summary({'lecture': 2})
[tool return] glossary_get_lecture_summary -> # 第2回 ファインチューニングとLoRA

## この回のねらい

- 事前学習とファインチューニングの違い、ファインチューニングが向く場面と向かない場面を理解する
- LoRAの考え方を理解し、Google Colab上で小さなモデルを…
[usage] 入力 6,110 tokens / 出力 257 tokens / モデル応答 2 回

という結果が得られました。「第99回のクイズを作って」という問いには、

[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
AIエンジニアリング講座（AIE2026）の用語集および講座内容を確認したところ、第99回は存在しません。

現在用意されている回は以下の通りです：
- 第1回、第2回、第3回、第4回、第6回、第7回

どの回の確認問題を作成しますか？ご希望の回をお知らせください。

--- trace ---
[tool call]   glossary_make_quiz({'lecture': 99})
[tool return] glossary_make_quiz -> 第99回の確認問題はまだありません。用意されている回: 01, 02, 03, 04, 06, 07…
[usage] 入力 5,635 tokens / 出力 101 tokens / モデル応答 2 回

存在しない、という正しい回答を得ることができました。

また、この講座は全部で何回ですか？と質問したところ、全8回という誤った回答をしてきました。

- 気づき・疑問：参照先にない情報は、答えられず、誤った断定を行うようです。
