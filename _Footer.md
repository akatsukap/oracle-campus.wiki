| 操作内容 | コマンド | 説明 |
|---------|----------|------|
| メインブランチへ切替 | git switch main | 作業は基本 main（または master）で行う前提 |
| リモートの最新情報だけ取得 | git fetch origin | まだ取り込まない、最新状態の確認だけする |
| リモートとローカルの差分確認 | git diff main origin/main | GitHub 上の main と自分の main の違いを比較 |
| ログで比較 | git log main..origin/main | どのコミットが GitHub にだけあるか確認 |
| ローカルの変更を確認 | git status | 自分の作業状態をチェック |
| ローカルの変更とリモートの競合をチェック | git fetch --dry-run | 何が更新されるかだけ確認できて安全 |
| GitHub の最新を取り込む（マージ版） | git pull origin main | GitHub → ローカルへ統合（merge 方法） |
| GitHub の最新を取り込む（rebase版） | git pull --rebase origin main | 履歴をきれいに保ちながら最新を取り込む |
| pull 前にローカルの作業を一時避難 | git stash | pull できないときに変更を避難 |
| 避難した作業を戻す | git stash pop | 最新化後に作業を復元 |
| ローカルを完全に最新の状態へ合わせる | git reset --hard origin/main | ⚠ GitHub の状態で上書き（破壊的） |
