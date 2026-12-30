# Gitの更新・同期方法

## 1. ローカルの変更をGitHubに反映する

プログラムやライブラリを編集したあと、以下のコマンドを実行する。

```bash
# 変更状況を確認
git status

# 変更したファイルをステージング
git add .

# 変更をコミット
git commit -m "update"

# GitHubに反映
git push
```

### コミットメッセージの例

```bash
git commit -m "add BIT"
git commit -m "fix Dijkstra"
git commit -m "update README"
```

## 2. GitHub側の変更をローカルに取り込む

GitHub上でREADMEなどを編集した場合や、別の環境からpushした変更を取り込む場合に実行する。

```bash
git pull
```

## 3. 基本的な運用

- 作業を始める前：`git pull`
- 作業が終わったあと：`git add .` → `git commit` → `git push`

## 4. よく使う確認コマンド

| コマンド | 内容 |
| --- | --- |
| `git status` | ファイルの変更状況を確認 |
| `git diff` | コミット前の変更内容を確認 |
| `git log --oneline` | コミット履歴を確認 |
| `git remote -v` | リモートリポジトリを確認 |
| `git branch` | 現在のブランチを確認 |

## 5. pushできない場合

GitHub側にローカルにない変更があると、pushが拒否されることがある。

その場合は、まず変更を確認してから取り込む。

```bash
git pull
```

競合（conflict）が発生した場合は、該当ファイルを修正し、解決後に以下を実行する。

```bash
git add .
git commit
git push
```

※ 競合が発生した場合、内容を確認せずに変更を上書きしないこと。
