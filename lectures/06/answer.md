# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_make_quiz
- STEP 2 の [tool call]：glossary_make_quiz({'lecture': 2})
- STEP 3 の [tool call]：
- STEP 4 の [tool call]：
- 気づき・疑問：範囲外の回では `glossary_make_quiz({'lecture': 99})` が呼ばれ、利用可能な講義回を案内するメッセージが `[tool return]` としてモデルに渡る。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：実装・発展
- やったこと：講義要点から〇×クイズを作る `make_quiz` を追加し、MCP サーバーで公開した。存在しない講義回では利用可能な回を案内するメッセージを返すようにした。
- 結果：`glossary_make_quiz` が MCP クライアントから呼び出せることをテストで確認し、有効な回と範囲外の回を確認した。
- 気づき・疑問：範囲外の入力を例外ではなく文字列で返すと、`[tool return]` としてモデルに渡り、利用可能な選択肢を案内できる。

## 発展課題：VS CodeのMCP設定調査

- 調査日：2026年11月30日
- 調査対象：VS Code（Copilot harness）
- 公式ドキュメント：
  - [Add and use MCP servers in VS Code](https://code.visualstudio.com/docs/agent-customization/mcp-servers)
  - [MCP configuration reference](https://code.visualstudio.com/docs/agents/reference/mcp-configuration)

### 演習の設定との比較

| 調べた項目 | 演習の `app/mcp_servers.json` | VS Code（Copilot） |
|---|---|---|
| 設定を書く場所 | プロジェクト内の `app/mcp_servers.json` | ユーザー全体は `$COPILOT_HOME/mcp-config.json` または `~/.copilot/mcp-config.json`、ワークスペース共有はワークスペース直下の `.mcp.json` |
| コマンドで起動する書き方 | `"command": "uv"` と `"args": ["run", "python", "-m", "app.mcp_server"]` | トップレベルの `mcpServers` 内で `"type": "stdio"`、`"command"`、`"args"` を使う |
| URLで接続する書き方 | `"url": "https://..."` | トップレベルの `mcpServers` 内で `"type": "http"` と `"url": "https://..."` を使う |
| 有効になる範囲 | この設定ファイルを読み込むエージェントで利用 | `Copilot Global` はホスト上の同じ個人設定を複数ワークスペースで共有する。ワークスペースの `.mcp.json` はチームで共有できる |

コマンドで起動する形式とURLで接続する形式という考え方は同じですが、VS CodeのCopilot設定ではサーバー種別を示す `type`（`stdio` または `http`）を明示する点が主な違いです。

また、VS Codeでは個人向けのグローバル設定とワークスペース向けの設定を選べます。演習の `app/mcp_servers.json` はリポジトリ内に置く設定で、このプロジェクトのエージェントが読み込むための形式です。
