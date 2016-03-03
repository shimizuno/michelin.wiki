1./home/vagrantにてクローンする
git clone shimizuno/michelin

2.リモートレポジトリの確認（GitHubのみ）
git remote -vv

3.ローカルリポジトリの確認
git branch -vv

4.ローカルレポジトリ上でブランチ作成
git branch branch_【各自の名前】

5.ブランチへ移動
git checkout branch_【各自の名前】

6.ローカル環境(Branch)へのコミット
git add .
git commit -m 'Commit 【各自の名前】_【各自での連番】'

7.GitHubへの反映
git push -u shimizuno branch_【各自の名前】

8.プルリ
ブラウザで！

9.ローカルリポジトリの確認
git branch -vv

10.ローカルリポジトリのBranchのmichelinをHerokuへ登録
heroku login
heroku create
git push heroku master

11.リモートレポジトリの確認（GitHub/Heroku）
git remote -vv

■GitHubプロジェクト名
shimizuno

■レポジトリ名
michelin

■みんなのユーザID
kannyu
memidam
shimizuno
mikakokido



