# 小白一键 ip落地（wg/sock5）


支持 Debian / Ubuntu / CentOS / Rocky / AlmaLinux / Alpine，x86_64 和 ARM64；


## 一键安装

```bash
PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:$PATH"; U=https://raw.githubusercontent.com/imthnio/WireGuard/main/wg-luodi.sh; command -v curl >/dev/null 2>&1 || apk add --no-cache curl || { apt-get update -qq && DEBIAN_FRONTEND=noninteractive apt-get install -y curl; } || dnf install -y curl || yum install -y curl; rm -f /tmp/wg-luodi.sh; if { curl -fsSL -o /tmp/wg-luodi.sh "$U" || wget -O /tmp/wg-luodi.sh "$U"; } && [ -s /tmp/wg-luodi.sh ]; then sh /tmp/wg-luodi.sh; else echo "脚本没下载下来。请把上面的报错发出来。"; fi
# 按提示粘贴 WireGuard 配置（粘完按一次回车空一行）或直接粘贴 SOCKS5 链接（socks5://用户:密码@地址:端口#备注，自动识别），再输入端口。看不懂就回车用默认。
```




## 已经安装的服务器更新

```bash
wg-luodi update
```
