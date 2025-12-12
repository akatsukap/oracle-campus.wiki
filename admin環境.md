ターミナルまたはコマンドプロンプトで、プロジェクトのルートディレクトリに移動し、以下のコマンドを実行してください。

```
pip install python-dotenv
```
通常、Web3.pyを使ったプロジェクトでは、これらの依存関係を一覧化した requirements.txt ファイルが存在するはずです。そのファイルを使ってまとめてインストールすることもできます。


```
pip install -r requirements.txt
```
これにより、Web3Manager が環境変数を正しく読み込めるようになり、Admin画面のWeb3接続チェックに進めるようになります。
