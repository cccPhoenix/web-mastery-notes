# 高频报错字典

按报错特征记录根因、核查手段与修复思路，随章节进度持续补充。

| 报错特征 | 对应章节 | 根因 | 核查与给 AI 的精准修复方向 |
| :--- | :--- | :--- | :--- |
| 服务本机可访问，但外部设备或 Docker 宿主机连不上（日志见 `127.0.0.1:<port>`） | 1-1 | 服务端仅绑定了回环网卡 `lo0`（`127.0.0.1`），对外网卡未监听 | 用 `lsof -nP -iTCP:<port> -sTCP:LISTEN` 确认是否为 `127.0.0.1:<port>`；让 AI 将启动命令/配置中的监听 host 从 `127.0.0.1` 改为 `0.0.0.0` |
| `EADDRINUSE` / `OSError: [Errno 48] Address already in use` | 1-1 | 目标端口已被另一个进程占用（旧进程未退出或端口冲突） | 用 `lsof -nP -iTCP:<port> -sTCP:LISTEN` 查出占用进程 `PID`，`kill <PID>` 释放端口，或改用空闲端口 |
| `Could not resolve host` / `getaddrinfo ENOTFOUND` / `nodename nor servname` | 1-2 | 域名解析失败，还没拿到目标 IP（请求根本未发往对方服务器） | ① 检查 URL 域名是否拼错或未配置解析记录；② 检查本机网络、DNS 配置与代理状态；用 `dig +short <域名>` 与 `dscacheutil -q host -a name <域名>` 交叉验证 |
| 别人能访问某域名，唯独本机报 `Connection refused`，但 `dig` 查出的 IP 正常 | 1-2 | `/etc/hosts` 曾把该域名指向 `127.0.0.1` 或旧 IP；`dig` 无视 `/etc/hosts` 所以看不出来 | 用 `cat /etc/hosts` 或 `dscacheutil -q host -a name <域名>` 检查是否被本机 hosts 劫持，删除多余条目即可 |
| 域名刚改指向新服务器 IP，但本机仍访问到旧站点 | 1-2 | 旧 DNS 记录的 TTL 尚未过期，本地或上游递归 DNS 仍在使用缓存 | 用 `dscacheutil -q host -a name <域名>` 核对当前生效 IP，等待旧 TTL 过期或临时刷新本机 DNS 缓存 |
