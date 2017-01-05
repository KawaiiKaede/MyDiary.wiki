GitHub 準備編
xxx = 任意名称  
  
  
1.a ファイルの作成  
mkdir　xxx  

1.b 作成したファイルに移動  
cd　xxx  
  
1.c ユーザ設定  
$ git config --global user."ユーザ名"  
$ git config --global user."メールアドレス"  
  
1.d Gitリポジトリの作成  
git init xxx  
  
1.e ローカルリポジトリをプッシュしてリモートリポジトリへ反映  
git push origin master  
  
-------------------------------------------------------
1.z 既存のリポジトリをチェックアウトする  
git clone "url"
