# 1-3 TCP 连接与三大经典报错

## 1. 网络分层直觉：IP、TCP/UDP 与 HTTP 的分工

网络通信采用分层封装，每一层只解决一个问题：

```text
应用层：HTTP / HTTPS / API（真正的业务内容：网页 HTML、JSON 数据）
   ↓ 装进
传输层：TCP / UDP（送到具体“端口”，决定是否可靠重传与保序）
   ↓ 装进
网络层：IP（负责跨路由器找到目标机器）
```

**TCP 与 UDP 的核心区别：**

| 协议 | 全称 | 核心特性 | 典型用途 |
| :--- | :--- | :--- | :--- |
| **UDP** | User Datagram Protocol（用户数据报协议） | 不提前建连接，发出即止；不保序、不重传，但延迟极低 | DNS 查询（53 端口）、音视频通话、直播、网游同步 |
| **TCP** | Transmission Control Protocol（传输控制协议） | 必须先建立连接；编号传输、丢包重传、乱序重排，保证字节完整 | HTTP/HTTPS 网页、REST API、SSH、数据库连接 |

## 2. TCP 三次握手与关键标志位

在传输 HTTP 数据之前，客户端和服务端内核会自动完成**三次握手（Three-way Handshake）**，确认双方收发能力都正常。核心标志位：

- **`SYN`**（Synchronize）：发起连接请求并同步初始序号。
- **`ACK`**（Acknowledge）：确认收到对方的包。
- **`RST`**（Reset）：强制拒绝连接或立刻掐断已建立的连接。

正常建连流程：

```text
客户端                                    服务端 (IP:端口)
  │ ────────── 1. SYN (请求连接) ──────────▶ │  确认：客户端能发、服务端能收
  │ ◀───────── 2. SYN-ACK (同意并确认) ──── │  确认：服务端能发、客户端能收
  │ ────────── 3. ACK (确认收到) ──────────▶ │  双向确认完毕，管道打通
  │ ══════════ 开始传输 HTTP / 业务数据 ════ │
```

## 3. “两道门”模型：防火墙放行 vs 进程监听

公网服务器共有 65535 个端口，为防扫描和攻击，数据包进入操作系统前会先经过**防火墙 / 云服务器安全组（Security Group）**。防火墙采用白名单机制：**“放行（Allow）”**指在入站规则中明确允许某端口的流量进入；未写进白名单的端口默认被静默丢弃（**`DROP`**，直接扔掉数据包且不给任何回复）。

因此外部请求访问 `47.100.10.20:8000` 必须依次通过两道门：

```text
客户端发出 TCP SYN → 47.100.10.20:8000
          │
          ▼
【第 1 道门：安全组 / 防火墙（入站白名单）】
   ├─ 未放行 8000 ──▶ 静默 DROP（不回话）──▶ 客户端反复重发 SYN 直到超时：Connection timed out
   └─ 已放行 8000 ──▶ 放数据包进入服务器操作系统
                          │
                          ▼
【第 2 道门：服务器内进程 LISTEN（绑定地址与端口）】
   ├─ 进程未启动 / 端口错 / 只绑了 127.0.0.1 ──▶ 内核秒回 RST ──▶ 客户端瞬间报错：Connection refused
   └─ 进程绑定在 0.0.0.0:8000 ────────────────▶ 回发 SYN-ACK ──▶ TCP 三次握手成功
```

## 4. 三大经典 TCP 报错对照

| 报错名称 | 常见报错特征（curl / Node / Python） | 三次握手成没成 | 底层发生了什么 | 优先排查点 |
| :--- | :--- | :--- | :--- | :--- |
| **`Connection refused`** | `curl (7)` / `ECONNREFUSED` / `ConnectionRefusedError`；**瞬间报错（< 50ms）** | **未成** | 包已到达目标机器（防火墙放行了），但该端口无人 `LISTEN`，内核秒回 `RST` | 目标机上服务是否启动、端口是否写错、是否只绑了 `127.0.0.1`、`/etc/hosts` 是否指错 |
| **`Connection timed out`** | `curl (28)` / `ETIMEDOUT` / `TimeoutError`；**卡死干等很久** | **未成** | `SYN` 石沉大海，既无 `SYN-ACK` 也无 `RST`（常被防火墙静默 `DROP`） | 云服务器安全组 / 系统防火墙（`ufw`/`iptables`）是否放行该端口、IP 是否正确、网络路由或代理是否不通 |
| **`Connection reset by peer`** | `curl (56)` / `ECONNRESET` / `ConnectionResetError`（近亲：`curl (52) Empty reply`、`EOF`） | **已成** | 建连成功甚至已发数据后，对方或中间设备突然发 `RST` 强行掐断连接 | 对端服务日志（是否处理请求时崩溃/OOM）、HTTP 与 HTTPS 协议是否搞反、中间代理/防火墙拦截、长连接超时被踢 |

## 5. 本节命令与参数逐项拆解

| 命令 | 词根与逐参数含义 |
| :--- | :--- |
| `nc -zv -G 2 47.100.10.20 8000` | `nc` = **n**et**c**at；`-z`（zero-I/O）只做 TCP 三次握手测端口通不通、不发业务数据；`-v`（verbose）打印详细成功/失败原因；`-G 2`（macOS）设置 TCP 建连超时 2 秒（Linux 上为 `-w 2`）。IP 与端口间用空格分隔 |
| `curl -v --connect-timeout 3 --max-time 10 <URL>` | `-v`（verbose）打印 DNS、TCP 建连、请求头与响应头；`--connect-timeout 3` 仅限制建连阶段最多等 3 秒；`--max-time 10` 限制整个请求从开始到收完数据的总时长（调大模型 API 时两者区分很关键） |
| `ping -c 4 <IP/域名>` | 发 **ICMP** 探活包，`-c 4`（count）发 4 次自动停止。注意：`ping` **不是 TCP，没有端口概念**；且很多云服务器默认禁 ping，因此 `ping` 不通不代表服务器挂了，`ping` 得通也不代表 8000 端口开了 |

> 提示：若 macOS 开启了代理软件的 TUN 模式，代理可能在本地虚拟网卡先行接管外网 TCP 握手，导致 `nc` 测公网 IP 时误显示 `succeeded`；在测本机、局域网或云服务器内部端口时 `nc -zv` 结果完全可靠。

## 延伸阅读

- [MDN 中文词汇表：TCP](https://developer.mozilla.org/zh-CN/docs/Glossary/TCP)
- [MDN 中文词汇表：TCP 握手](https://developer.mozilla.org/zh-CN/docs/Glossary/TCP_handshake)
