# OpsWorksで環境構築

時が経てば環境はコロコロ変わるもので、このソースを書いてから、4回は環境構築したと思う。

もうそろそろ面倒になってきたのでちゃんと自動化します。

## recipe development

recipeを作るときの環境を作る

- OpsWorksで空の環境を作る
- solo.rb作成
```
$ sudo vim /etc/chef/solo.rb

file_cache_path "/tmp/chef-solo"
cookbook_path ["/home/ec2-user/.chef/cookbooks"]
log_level :info
```
- ディレクトリ作成
```
$ mkdir .chef/cookbooks
```
- cookbook作成
```
$ knife cookbook create 3a-classic -o .chef/cookbooks
```
- chef実行
```
$ chef-solo -o 3a-classic
```

以上！