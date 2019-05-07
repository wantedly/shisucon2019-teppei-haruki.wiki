## setup
1. Gemfileにredisとhiredisを追加する
1. remote serverで sudo systemctl status xxx.ruby.service でsystemdの設定ファイルを見つける
1. bundle execとか書いてあるところがあるのでそのコマンドでbundle installする
1. redis_client.rbをコピペしておいておく

`redis_client.rb`
```ruby
class RedisClient
  @@redis = (Thread.current[:isu_redis] ||= Redis.new(host: (ENV["REDIS_HOST"] || "13.230.223.121"), port: 6379))
  class << self
  end
end
```

https://github.com/euglena1215/isucon7q-20190427/pull/14/files

## 複数台構成の流れ
- 1台目での動作を確認後, 2・3台目にgit checkout
- bundleのpathを確認して`bundle install --path vendor/bundle`
- DBの参照先を変更する(.gitignoreされてるのでサーバごとに手作業で変更)
`env.sh`
```
ISUBATA_DB_HOST=<サーバ1>
ISUBATA_DB_USER=isucon
ISUBATA_DB_PASSWORD=isucon
```
- 


