- [ ] レギュレーションがわかったら変更する

```
$ ./bin/bench -remotes=<id> -output result.json
$ sudo apt install jq
$ jq . < result.json | grep score
```



## 本番
```
$ ssh -i ~/.ssh/isucon-team-a.pem centos@54.64.109.120
$ sudo su - isucon
$ TARGET_IP=172.31.22.113 ./bench
[2019/05/09 12:56:33] BENCH team#team-A (shintani-okuyama) (target: http://172.31.22.113) Started
[2019/05/09 12:56:33] BENCH Running...
Score : 1524
```
