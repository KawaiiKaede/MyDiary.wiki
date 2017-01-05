GitHub　応用編  
  
3.a コミット履歴の確認  
git log  
  
3.b 検索  
git grep '単語名'  
  
3.c コミットのやり直し  
git commit --amend  
  
3.d ローカルファイルの変更は戻さずにコミットを取り消す  
git reset --soft  
  
3.e ローカルファイルの変更を戻してコミットを取り消す  
git reset --hard  
  
3.f ひとつ前のコミットを取り消す  
git reset --soft HEAD^  
  
3.g 指定されたプッシュまで取り消す  
git rebase -i HEAD~"任意の数字"  
git push -f //強制的にプッシュさせる  
  
-------------------------------
3.h 他ブランチの変更を現在のブランチに取り込む  
git checkout '取り込み先ブランチ'  
git marge '取り込む元のブランチ'  
  
3.i リモートブランチの変更を現在のブランチに取り込む  
git checkout '取り込み先ブランチ'  
git pull origin master  
  
