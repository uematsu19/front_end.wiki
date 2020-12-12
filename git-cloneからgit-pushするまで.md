まず、git cloneしたいディレクトリまで移動する。
`cd [your directory]`
  
移動したディレクトリにgit cloneする。
`git clone https://github.com/uematsu19/front_end.git`
  
ローカルリポジトリ内に移動する。
`cd front_end`
  
ローカルリポジトリにファイルの追加やコードの編集を行う。  
例.`touch test.txt`
  
変更をaddする。
`git add .`  
(上はローカルリポジトリ内の全ての変更をaddする。個別にファイル名やディレクトリ名でも指定できる。)  
このとき、カレントディレクトリがローカルリポジトリ内にいること。  
現在地は`pwd`で分かる。
  
変更をコミット
`git commit -m "hoge_hoge"`
hoge_hogeには変更した内容を入れる。
  
リモートリポジトリ(GitHub上)に変更を反映させる。
`git push origin main`
  
これで、以後変更があった場合はaddしてpushまでを行えば良い。  
しかし、このリポジトリは複数人で編集を行っているため、他の人の変更をローカルに反映する必要がある。  
`git pull origin main`
してからadd以降を行う。
  
> [【メモ】GitHubでgit clone〜git pushまで](https://qiita.com/nt_naito/items/c5ea999a2638e03ee418)