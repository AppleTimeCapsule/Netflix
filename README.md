# Netflix 解锁一键部署脚本

在 CentOS 7 的 VPS A 上一键部署 DNS + SNIProxy，把 Netflix 流量导到 VPS B 出口，实现 Netflix 解锁。

## 它做了什么

- 装 dnsmasq：把 Netflix 相关域名（netflix.com、nflxvideo.net 等 9 个）解析到本机 127.0.0.1
- 装 SNIProxy：监听 80/443，按 SNI 把 TLS/HTTP 流量转发出去
- iptables 管控：53/80 端口只放行 VPS B 和本机访问，443 全放行（vmess 可用）
- 守护：每 5 分钟检查 dnsmasq 和 SNIProxy 是否活着，挂了自动重启

## 用法

以 root 身份运行：

```bash
bash Netflix
```

## 运行前先改

脚本开头的 `B_IP` 是 VPS B 的公网 IP，现在写的是 `67.209.181.120`。VPS B 换了 IP，要先改这里再跑。

## 注意

- 只在 CentOS 7（yum 环境）上跑过
- Netflix 域名列表在脚本开头的 `NETFLIX_DOMAINS` 里，要加域名改那里
