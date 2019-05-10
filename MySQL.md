### 操作コマンド

```
sudo systemctl restart mysql.service
sudo systemctl status mysql.service
```

⚠️ 注意すること ⚠️ 

max_connectionsは設定しただけでは効かない可能性がある。

1. `sudo vim /etc/security/limits.conf`に以下を追記する
```
* soft nofile 65535
* hard nofile 65535
```
2. `sudo systemctl status mysql.service` でsystemdの設定ファイルを探して以下を追記する

```
LimitNOFILE=65535
```

https://tmtms.hatenablog.com/entry/2017/10/12/mysql-max-connections

さらにsystemdのユーザーをrootにしないと反映されないことがあった。原因はよくわかってない

### 秘伝のタレ

メモリ8GBのDB用サーバの想定の設定。
1GBとかだとそのまま8で割ってしまえばよい
```
[mysqld]
# グローバルバッファ InnoDB編
innodb_additional_mem_pool_size = 20M
innodb_buffer_pool_size = 4G
innodb_log_file_size = 32M
innodb_log_buffer_size = 64MB
 
# グローバルバッファ MyISAM編
key_buffer_size = 256M
 
# スレッドバッファ
join_buffer_size = 256K
max_allowed_packet = 8M
read_buffer_size = 256K
read_rnd_buffer_size = 2M
sort_buffer_size = 4M
 
# クエリキャッシュ
query_cache_limit = 16M
query_cache_size = 512M #グローバルバッファ
query_cache_type = 1
 
# その他
max_connections = 300
thread_cache_size = 100 # max_connections / 3
max_heap_table_size = 16M
tmp_table_size = 16M #スレッドバッファ
innodb_flush_method = O_DIRECT
innodb_flush_log_at_trx_commit = 2

```