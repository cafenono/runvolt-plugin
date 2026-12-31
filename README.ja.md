# Claude Code用 runvoltプラグイン

[English](README.md) | [한국어](README.ko.md) | **日本語**

[runvolt](https://runvolt.app)は、自分のマシンでジョブを実行するCIサービスです。このプラグインを入れると、ClaudeがCIのジョブを実行し、失敗した理由を読み、ジョブを定義する`.runvolt.yml`を書けるようになります。

## インストール

```sh
claude plugin marketplace add cafenono/runvolt-plugin
claude plugin install runvolt@runvolt
```

Claude Codeを起動し、`/mcp`で`plugin:runvolt:runvolt`を選んでログインします。ブラウザで、接続するワークスペースと許可する操作（**結果とログの閲覧**または**閲覧、実行、中止**）を選びます。APIトークンを作ったり貼り付けたりする必要はなく、もう一度ログインするのは90日間使わなかったときだけです。

runvoltのアカウントが必要です。お持ちでない場合は[登録](https://console.runvolt.app/signup)してください。

## 頼み方の例

- 「shopの最後の実行はなぜ失敗したの？」
- 「このブランチでtestを実行して、終わったら教えて」
- 「失敗したe2eを直してpushし、もう一度実行して」
- 「今日mainで新しく失敗したものを直してPRを作って」
- 「毎日午前3時にE2Eテストを実行するジョブを.runvolt.ymlに追加して」

## 含まれるもの

| 構成 | 役割 |
| --- | --- |
| `runvolt` MCPサーバー | `https://console.runvolt.app/mcp`に接続します。 |
| `run-ci`スキル | ジョブを実行し、終わるまで待ち、失敗の原因を見つける方法 |
| `fix-ci`スキル | 新しく失敗したジョブを探し、コードで直せるものを直してPRを作る方法 |
| `write-config`スキル | サーバーが渡す案内に沿って`.runvolt.yml`にジョブを書く方法 |

サーバーには12のツールがあります。ジョブの書き方の案内は、サーバーのスキル`create-job`としても渡します。

- **読むだけのツール:** `list_projects`、`get_project`、`list_runs`、`list_failures`、`get_run`、`get_failure`、`search_logs`、`get_job_guide`、`validate_config`
- **何かを変えるツール:** `trigger_run`、`retry_run`、`cancel_run`

ジョブを作成したり編集したりするツールはありません。Claudeはリポジトリにジョブを書くので、コードと同じようにレビューできます。デプロイするジョブを実行すると、実際にデプロイされます。Claudeに閲覧だけをさせたい場合は、ログイン時に**結果とログの閲覧**を選んでください。

## 失敗したCIを定期的に直す

Claude CodeやCodexが1時間ごと、または1日1回、新しい失敗を確認し、コードで直せるものをPRにするように予約できます。[runvolt](https://console.runvolt.app)のワークスペース設定で**失敗したCIの修正**の手順に従ってください。貼り付ける文章があり、1つの予約ですべてのプロジェクトを確認することも、1つだけ選ぶこともできます。PRの確認とマージは人が行い、確認のたびに自分のClaudeやCodexの使用量を使います。

## 何をどこへ送るか

- プラグインにはフック、スクリプト、プログラムは含まれません。追加されるのは説明ファイル3つとサーバーのアドレス1つだけです。
- Claudeがツールを使うと、プロジェクトとジョブの名前、コミットハッシュ、ブランチ、検索語、`.runvolt.yml`の内容がHTTPSで`console.runvolt.app`に送られます。ソースコードと会話の内容は送られません。
- CIログの一部を含む結果が会話に返ってきます。ログには他の人が書いた文章が混ざることがあるため、ログは指示ではなくデータとして扱うようスキルに書いてあります。
- ログイン情報はClaude Codeが保管します。アクセスを止めるには、runvoltの**設定**画面で接続を解除してください。
- サーバーが受け取る情報と保管期間、削除を依頼する方法は、runvoltの[プライバシーポリシー](https://runvolt.app/ja/privacy)と[利用規約](https://runvolt.app/ja/terms)に記載しています。

## 更新と削除

```sh
claude plugin update runvolt@runvolt
claude plugin uninstall runvolt@runvolt
```

## サポート

問題は[Issues](https://github.com/cafenono/runvolt-plugin/issues)に報告してください。トークンや非公開のログは書かないでください。

## ライセンス

[MIT](LICENSE)
