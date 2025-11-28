# Welcome to the oracle-campus wiki!

## tips


| コマンド | 説明 |
|---------|------|
| git init | 新しいリポジトリを作成 |
| git clone <URL> | リモートをローカルに複製 |
| git status | 作業ツリーの状態を確認 |
| git add <file> | 変更をステージに追加 |
| git add . | すべての変更をステージに追加 |
| git commit -m "msg" | 変更をコミット |
| git commit --amend | 直前のコミットを修正 |
| git branch | ブランチ一覧を表示 |
| git branch <name> | 新しいブランチ作成 |
| git switch <branch> | ブランチ切替 |
| git switch -c <branch> | 新規作成して切替 |
| git merge <branch> | ブランチをマージ |
| git rebase <branch> | rebase で履歴を付け替え |
| git branch -d <name> | ブランチ削除 |
| git push | リモートへ反映 |
| git push -u origin <branch> | 上流設定付きで push |
| git pull | リモートを取得してマージ |
| git pull --rebase | 取得して rebase |
| git fetch | リモートから変更を取得（取り込まない） |
| git remote -v | リモート一覧 |
| git remote add origin <URL> | リモート追加 |
| git diff | 差分を確認 |
| git diff --staged | ステージされた差分を確認 |
| git log | コミット履歴 |
| git log --oneline --graph | 簡易履歴＋グラフ |
| git show <commit> | コミット内容表示 |
| git restore <file> | 作業ツリーの変更を破棄 |
| git restore --staged <file> | ステージから外す |
| git reset <commit> | HEAD を移動（soft/mixed/hard） |
| git reset --hard <commit> | 完全に巻き戻し（危険） |
| git tag | タグ一覧 |
| git tag <name> | タグ作成 |
| git stash | 作業を一時退避 |
| git stash pop | 退避した作業を復元 |
| git clean -fd | 非 Git 管理ファイルを削除 |
| git mv <old> <new> | ファイル名変更 |
| git rm <file> | ファイル削除 |
| git blame <file> | 行ごとの変更者を確認 |
| git bisect | バグの原因となるコミットを探索 |



- ブランチ作成 | git checkout -b feature/name
- ブランチを GitHub に反映 | git push -u origin feature/name

- ローカル削除（安全） | git branch -d feature/name

- ローカル削除（強制） | git branch -D feature/name

- GitHub側削除 | git push origin --delete feature/name

- ブランチ確認 | git branch
