1. Gemfileにredisとhiredisを追加する
1. remote serverで sudo systemctl status xxx.ruby.service でsystemdの設定ファイルを見つける
1. bundle execとか書いてあるところがあるのでそのコマンドでbundle installする
1. redis_client.rbをコピペしておいておく

`redis_client.rb`
```ruby
require 'redis'
require 'redis/connection/hiredis'

class RedisClient
  @@redis = (Thread.current[:isu_redis] ||= Redis.new(host: <ip>, port: 6379))
  class << self
  end
end
```