Welcome to the shisucon2019-teppei-haruki wiki!

- 当日のipアドレス

private ip	public ip	host (bench あるのはベンチ動かす host)

`172.31.17.238`	`54.64.109.120`	private-isucon-a-bench

`172.31.22.113`	`13.114.9.110`	private-isucon-a-1

`172.31.22.115`	`13.114.212.209` private-isucon-a-2

`172.31.21.245`	`18.182.41.4`	private-isucon-a-3

$
- レギュレーション

https://gist.github.com/south37/c135963a25320303892e062cb388843b

スコア: `成功レスポンス数(GET) x 1 + 成功レスポンス数(POST) x 2 - (サーバエラー(error)レスポンス数 x 10 + リクエスト失敗(exception)数 x 20 + 遅延POSTレスポンス数 x 100)`
- マシンスペック

`grep processor /proc/cpuinfo | wc -l`でCPU数
->2

`free -m`でサーバのメモリサイズ

->
              total        used        free      shared  buff/cache   available

Mem:           3600         604        2568          24         427        2806

Swap:             0           0           0

- kataribeを実行する

```
# access_logを空にする
sudo cp /dev/null /var/log/nginx/access.log

# kataribeで整形して出力、timestampをつけてファイルとして保存
sudo cat /var/log/nginx/access.log | ~/kataribe -f ~/kataribe.toml > ~/kataribe-`date "+%H%M%S"`.log
```


- [Database Table](https://github.com/euglena1215/shisucon2019-teppei-haruki/issues/4)
---
shintani: 🐥
okuyama: 🐸

11:00-12:00 
- phase1: setup
  - 🐥🐸 レギュレーションを読む(スコア計算, マシンスペック)
  - 🐥🐸 ipとベンチマーク実行方法確認
  - 🐥 nginx, mysqlも含めてgit管理
    - `mkdir ~/scripts`
    - `cd ~/scripts`
    - `curl https://raw.githubusercontent.com/agatan/isucon7-qualify/master/scripts/link_etc.sh > link_etc.sh`
    - `./link_etc.sh`
    - [deploy.sh](https://github.com/euglena1215/shisucon2019-teppei-haruki/wiki/deploy.sh)もこのタイミングで置いてしまう
  - 🐸 DBスキーマ確認(table,column,indexをWBに書き出す. テーブル詳細とuser,passwordはissueに書く)
  - 🐸 プロファイラツールsetup
  - 🐥 kataribe, myprofilerを見ながらbenchを回して終了.

12:00-12:30
- phase1.5(30分程度): 🐥🐸ご飯&作戦会議

12:30-13:00
- phase2: コスパの良い作業を行う
  - 🐥 秘伝のタレ流し込み
  - 画像があれば画像の切り出し
  - 🐥 indexを貼っていく `CREATE INDEX part_of_name ON customer (name(10));`
  - 🐸 redisのsetup

13:00-15:00
- phase3: ひたすら頑張る！
  - 🐥 N+1などのボトルネックを潰す

15:00-16:00
- phase4: 
  - 🐸 複数台構成

16:00-17:00
- phase5:
  - 再起動チェック
  - nginxのログをOFFにする

17:30-
- Demoday参加

18:30-
- CTOに勝った後の飯はうまい！！！！
