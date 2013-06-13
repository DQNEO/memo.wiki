[[Git-Internals]]

## ノード間の差分を見る

<起点>はコミット名、ブランチ名、タグ名のいずれかの名前。
リポジトリの２つの時点間での差分を表示する

    git diff <起点> <終点>

## 差分を見る
コードレビュー

    cd ~/repo
    git diff   master..origin/mybranch | nkf -w | cdf | less -R

## ステージングとレポジトリ

       WC -> (git add )-> STAGE -> (git commit) -> REPO
       
       git diff                     git diff --cached

                 git diff HEAD


## git config
* git config --global user.name userhoge
* git config --global user.email userhoge@example.com
* git config --global alias.co checkout
* git config --global alias.ci commit
* git config --global alias.st status
* git config --global alias.br branch
* git config --global alias.di diff

## コマンド別のわかりやすい解説
git diff

http://d.hatena.ne.jp/murank/20110320/1300619118