# 主要なUnixコマンド
* ディレクトリ内容の表示	ls	$ ls -l
* ディレクトリの作成	mkdir <ディレクトリ名>	$ mkdir workspace
* ディレクトリの移動	cd <ディレクトリ名>	$ cd workspace/
* 上のディレクトリに移動		$ cd ..
* ホームディレクトリに移動		$ cd ~ もしくは $ cd
* ホームディレクトリ直下のworkspaceに移動		$ cd ~/workspace/
* ファイルの移動やリネーム	mv <移動元/現在の名前> <移動先/変更後の名前>	$ mv foo bar
* ファイルのコピー	cp <コピー元> <コピー先>	$ cp foo bar
* ファイルの削除	rm <ファイル名>	$ rm foo
* 空のディレクトリの削除	rmdir <ディレクトリ名>	$ rmdir workspace/
* 中身のあるディレクトリの削除	rm -rf <ディレクトリ名>	$ rm -rf tmp/
* ファイルの内容の結合と表示	cat <ファイル名>	$ cat ~/.ssh/id_rsa.pub

