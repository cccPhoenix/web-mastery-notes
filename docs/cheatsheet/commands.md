# 排错命令工具箱

只保留日常排查网络、端口、接口和容器故障时最常用的命令，附词根与逐参数说明，随章节进度补充。

| 场景 | 命令 | 词根与参数拆解 | 对应章节 |
| :--- | :--- | :--- | :--- |
| 查某端口被谁占、绑在哪张网卡 | `lsof -nP -iTCP:8000 -sTCP:LISTEN` | `lsof` (List Open Files)；`-n` 数字 IP；`-P` 数字端口；`-iTCP:8000` 过滤 TCP 8000 端口；`-sTCP:LISTEN` 只看监听态（`NAME` 列 `*` 表示 `0.0.0.0`） | 1-1 |
| 查看本机全部监听端口 | `lsof -nP -iTCP -sTCP:LISTEN` | 同上，省略 `:端口号` 即列出所有监听中的 TCP 端口 | 1-1 |
| 结束占用端口的进程 | `kill <PID>` / `kill -9 <PID>` | 默认发 `SIGTERM(15)` 通知进程正常退出；`-9` 发 `SIGKILL(9)` 强制立即终止 | 1-1 |
| 查看本机域名覆盖表 | `cat /etc/hosts` | `cat` (concatenate) 打印文本文件内容；`/etc` 为系统全局配置目录 | 1-2 |
| 快速查询 DNS 解析结果 | `dig +short <域名>` | `dig` (Domain Information Groper)；`+short` 仅输出最终 IP/别名（注意：`dig` 不读 `/etc/hosts`） | 1-2 |
| 指定 DNS 服务器查看 TTL 与答案 | `dig @223.5.5.5 <域名> +noall +answer +stats` | `@IP` 指定提问的 DNS；`+noall` 清空默认输出；`+answer` 显示答案与 TTL；`+stats` 显示耗时与服务器 | 1-2 |
| 查看 macOS 实际生效的域名解析 | `dscacheutil -q host -a name <域名>` | Directory Service Cache Utility；`-q host` 查主机解析；`-a name` 按域名匹配（含 `/etc/hosts` 与系统缓存） | 1-2 |
| 静默测试请求并打印报错 | `curl -sS --max-time 3 <URL>` | `curl` (Client URL)；`-s` 隐去进度条；`-S` 出错时仍显示错误信息；`--max-time 3` 最多等 3 秒 | 1-2 |
| 测试目标 IP 的某 TCP 端口是否连通 | `nc -zv -G 2 <IP> <端口>` | `nc` (netcat)；`-z` 只握手不发数据；`-v` 输出详情；`-G 2` macOS 建连超时 2 秒（Linux 用 `-w 2`） | 1-3 |
| 区分建连超时与总耗时排查请求 | `curl -v --connect-timeout 3 --max-time 10 <URL>` | `-v` 打印建连与收发全过程；`--connect-timeout` 限握手耗时；`--max-time` 限总耗时 | 1-3 |
| 发送 ICMP 探活（仅测网络层，无端口概念） | `ping -c 4 <IP/域名>` | `-c 4` (count) 发 4 个包后停止；禁 ping 服务器不通属正常，测端口请用 `nc -zv` | 1-3 |
