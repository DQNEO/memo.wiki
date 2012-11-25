## 基本方針

* ポート番号を22以外に設定
* パスワードグイン禁止(公開鍵認証方式のみ許可)
* rootログイン禁止
* ユーザを制限する
* 接続元のIPを制限する(hosts.allow, hosts.deny)
* 一日一回 cat /var/log/secure　を眺める

## 設定
### /etc/ssh/sshd_config
```
Port 9022
PermitRootLogin no
PermitEmptyPasswords no
ChallengeResponseAuthentication no
AllowUsers userhoge
```
#### /etc/hosts.deny
```
ALL:ALL
```

#### /etc/hosts.allow
```
ssh: 10.100.1.1
```

## 参考
[さくらのVPSを借りたら真っ先にやるべきssh設定](http://blog.myfinder.jp/2010/09/vpsssh.html)