# 小白一键 IP 落地（WireGuard / SOCKS5 / HTTP / HTTPS）


支持 Debian / Ubuntu / CentOS / Rocky / AlmaLinux / Alpine，x86_64 和 ARM64；


## 一键安装

请在 Linux 服务器上用 root 执行。密钥和代理链接请在交互提示中粘贴，避免写进命令历史。

```bash
PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:$PATH"; U=https://raw.githubusercontent.com/imthnio/wdsock/main/wg-luodi.sh; command -v curl >/dev/null 2>&1 || apk add --no-cache curl || { apt-get update -qq && DEBIAN_FRONTEND=noninteractive apt-get install -y curl; } || dnf install -y curl || yum install -y curl; ( f=$(mktemp) || exit 1; trap 'rm -f "$f"' EXIT; curl -fsSL --connect-timeout 10 --max-time 120 -o "$f" "$U" && test -s "$f" && sh -n "$f" && sh "$f" )
# 按提示粘贴 WireGuard 配置（粘完按一次回车空一行）或直接粘贴代理链接（socks5://、http://、https://，自动识别），再输入端口。看不懂就回车用默认。
```




## 已经安装的服务器更新

```bash
wg-luodi update
```
