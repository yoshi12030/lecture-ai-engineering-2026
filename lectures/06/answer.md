# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
aws_aws___search_documentation({'search_phrase': 'Using versioning Amazon S3', 'topics': ['general']})
- 気づき・疑問：外部が公開しているサービスに基づくツールを使う際はMCPサーバーの仕組みは便利だと感じた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：GitHub Copilotを使っているVS Codeを選び、VS Codeの公式ドキュメントでMCPサーバーの設定方法を調べ、演習の `app/mcp_servers.json` と比べた（2026年11月29日調査）。
- 結果：
  - 設定を書く場所：チームで共有する場合はワークスペース直下の `.mcp.json`、自分の複数ワークスペースで使う場合は `$COPILOT_HOME/mcp-config.json`（未設定なら `~/.copilot/mcp-config.json`）。
  - コマンドで起動する場合：サーバーを起動するコマンドを `command`、そのコマンドに渡す引数を `args` に書き、`type: "stdio"` で標準入出力による通信を指定する。例えば演習の `command: "uv"` と `args: ["run", "python", "-m", "app.mcp_server"]` は `uv run python -m app.mcp_server` を起動する設定にあたる。
  - URLで接続する場合：`type: "http"` と `url` に接続方式と接続先を書く。演習のAWSサーバーなら、`"aws": {"type": "http", "url": "https://knowledge-mcp.global.api.aws"}` のようになる。コマンドを起動するのではなく、そのURLのサーバーに接続する。
  - 有効になる範囲：ユーザー設定は同じホスト上の複数ワークスペースで使う設定、ワークスペース直下の `.mcp.json` はそのプロジェクトで共有する設定。
  - 演習の `app/mcp_servers.json` もコマンド起動とURL接続の両方を設定できる。VS Codeの形式では、上記のように設定ファイルの場所が異なり、接続方式を `type` で明示する。
  - 参照した公式資料：[VS CodeでMCPサーバーを追加・使用する](https://code.visualstudio.com/docs/agent-customization/mcp-servers)、[CopilotのMCP設定リファレンス](https://code.visualstudio.com/docs/agents/reference/mcp-configuration)
- 気づき・疑問：コマンド接続ではVS Codeがローカルのプロセスを起動し、URL接続ではリモートのサーバーに接続する。どちらもMCPサーバーを使う方法だが、接続方式と設定場所が異なることが分かった。
