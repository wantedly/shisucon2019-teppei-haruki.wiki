- [ ] xxxの部分を変更

各サーバのホームディレクトリに置いといてこのshellを動かすだけで最新版がdeployされるようにする
```
#/bin/bash

sudo systemctl reload nginx.service
sudo systemctl restart nginx.service
sudo systemctl status nginx.service

sudo systemctl restart mysql.service
sudo systemctl status mysql.service

sudo systemctl restart xxx.ruby.service
sudo systemctl status xxx.ruby.service
```