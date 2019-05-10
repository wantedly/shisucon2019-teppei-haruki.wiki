## setup
1. Gemfileにredisとhiredisを追加する
1. remote serverで sudo systemctl status xxx.ruby.service でsystemdの設定ファイルを見つける
1. bundle execとか書いてあるところがあるのでそのコマンドでbundle installする
1. redis_client.rbをコピペしておいておく

`redis_client.rb`
```ruby
require 'redis'
require 'redis/connection/hiredis'

class RedisClient
  @@redis = (Thread.current[:isu_redis] ||= Redis.new(host: (ENV["REDIS_HOST"] || "127.0.0.1"), port: 6379))
  class << self
    def health_check
      @@redis.keys('*')
    end
  end
end
```
https://github.com/euglena1215/isucon6-q/issues/14#issuecomment-489386659
https://github.com/euglena1215/isucon7q-20190427/pull/14/files



