GitHub　応用編  
  
3.a コミット履歴の確認  
git log  
  
3.b 検索  
git grep '単語名'  
  
3.c コミット取り消し  
git reset-soft HEAD^  

3.d 他ブランチの変更を現在のブランチに取り込む  
git checkout '取り込み先ブランチ'  
git marge '取り込む元のブランチ'  

3.e リモートブランチの変更を現在のブランチに取り込む  
git checkout '取り込み先ブランチ'  
git pull origin master  
  
