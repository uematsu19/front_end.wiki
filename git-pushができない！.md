### エラーその1
>  ! [rejected]        master -> master (fetch first)  
error: failed to push some refs to 'https://github.com/XXXXX'  
hint: Updates were rejected because the remote contains work that you do  
hint: not have locally. This is usually caused by another repository pushing  
hint: to the same ref. You may want to first integrate the remote changes  
hint: (e.g., 'git pull ...') before pushing again.  
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
  
ローカルリポジトリ(自分のpc)がリモートリポジトリ(GitHub)と比べて最新じゃないよ！  
といっているので`git pull`してから`git push`する。
  
リモートに上げてしまったコミットを編集しちゃった場合も出るらしい。