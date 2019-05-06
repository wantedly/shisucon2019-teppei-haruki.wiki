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



### 秘伝のタレ

```
```