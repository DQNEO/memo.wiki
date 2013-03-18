# Ubuntu9.04 on coLinux0.78 のセットアップ手順
* 7zipでイメージを解凍・リネーム
* colinux-daemon.exeを起動
```bat
c:\coLinux>colinux-daemon.exe @c:\z\cobuntu\ubuntu.conf
```
* Ubuntu側でのネットワーク設定
```bash
cat << EOF  > /etc/network/interfaces
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
  address 192.168.100.2
  netmask 255.255.255.0
  gateway 192.168.100.1
EOF
```
```bash
echo "nameserver 8.8.8.8" > /etc/resolve.conf
```

* aptのセットアップ
```
sed s/archive/old-releases/g -i /etc/apt/sources.list
apt-get update -y
apt-get upgrade -y
apt-get install nano
```