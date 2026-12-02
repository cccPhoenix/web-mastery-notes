# 1-2 DNS、域名与 `/etc/hosts`

## 1. 先分清 URL 与域名

完整网址叫 **URL（统一资源定位符）**，以本站为例：

```text
https://cccphoenix.github.io:443/web-mastery-notes/
└─┬─┘   └─────────┬────────┘ └┬┘└────────┬────────┘
 协议           域名          端口       路径
```

- **协议（Scheme）**：`http://` 或 `https://`，决定通信方式（明文或加密）。
- **端口（Port）**：浏览器通常省略默认端口——`http` 默认 `80`，`https` 默认 `443`。
- **路径（Path）**：连上目标机器后，请求的具体资源或接口路径。
- **域名（Domain Name）**：给人记的名字；底层发包仍然只认 IP。

域名按层级**从右往左**组织（最右端有一个通常省略的根 `.`）：

```text
cccphoenix . github . io .
└────┬───┘   └──┬─┘  └┬┘ └ 根域（Root）
   子域名     二级域  顶级域（TLD：.com / .io / .cn / .org）
```

同一个二级域下的不同子域名（如 `api.openai.com` 与 `platform.openai.com`）可以分别指向完全不同的服务器 IP。

## 2. DNS 是什么，以及完整解析链路

**DNS（Domain Name System，域名系统）** 是全互联网的分布式分层“电话簿”，负责把域名翻译成 IP。早期互联网曾尝试全网共用一张手动维护的 `HOSTS.TXT` 文本表，但联网主机数量爆炸后无法同步，于是演化出分级自治的 DNS。

当程序访问一个域名时，操作系统按严格顺序查找：

1. **内存缓存（浏览器缓存 / 系统 DNS 缓存）**：刚查过的域名在有效期内直接复用，不重复发包。
2. **本机 `/etc/hosts` 文件**：硬盘上的静态手工映射表，**优先级高于所有外部 DNS 服务器**；命中即止，不会再问外网。
3. **本地递归 DNS 解析器（UDP 53 端口）**：例如路由器、运营商 DNS、阿里 `223.5.5.5`、腾讯 `119.29.29.29`、Google `8.8.8.8`。
   - 如果它本地有缓存，直接返回 IP；
   - 如果没有，它替你自顶向下逐级查询：**根域名服务器（`.`） → 顶级域服务器（如 `.com`） → 权威域名服务器（管理该域名记录的服务器）**，拿到结果后缓存并返回给你。

> 注意区分两个概念：**系统 DNS 缓存**是内存里按 TTL 自动过期的临时记录；**`/etc/hosts`** 是硬盘里人工写死的静态配置文件，不会自动缓存你平时访问的网站。

### TTL（Time To Live，缓存生存时间）

每条 DNS 记录都带有一个以秒为单位的 **TTL**（如 `60`、`300`、`600`），表示中间节点和本机缓存最多可保留该记录多久。修改服务器 IP（更改 A 记录）后，如果自己电脑一段时间内仍访问到旧服务器，通常就是本地或运营商缓存的旧 IP 的 TTL 尚未过期。

## 3. 常见 DNS 记录类型

| 记录类型 | 映射内容 | 典型使用场景 |
| :--- | :--- | :--- |
| `A` | 域名 → IPv4 地址 | 将域名指向云服务器公网 IPv4（如 `47.100.12.34`） |
| `AAAA` | 域名 → IPv6 地址 | 将域名指向服务器 IPv6 地址 |
| `CNAME` | 域名 → 另一个域名（别名） | 自定义域名绑定 GitHub Pages（指向 `*.github.io`）或 CDN |
| `TXT` | 域名 → 纯文本字符串 | 申请 HTTPS 证书、接入邮件/云服务时验证域名所有权 |
| `NS` | 域名 → 权威 DNS 服务器地址 | 把域名的解析管理权转交给 Cloudflare 等 DNS 服务商 |

## 4. `/etc/hosts` 详解与常见陷阱

- `/etc/` 是 Linux / macOS 中专门存放系统全局配置文件的目录。
- 文件格式为 `IP  域名`，`#` 开头为注释。系统默认至少包含：
  ```text
  127.0.0.1       localhost
  ::1             localhost
  ```
  其中 `::1` 是 IPv6 的本机回环地址。普通用户只能查看，修改需要 `sudo` 权限。
- **典型陷阱**：调试时往 `/etc/hosts` 写入 `127.0.0.1 api.example.com` 后忘记删掉。之后浏览器和 `curl` 都会被导流到本机 `127.0.0.1:443`；而本机 443 端口没有进程在 `LISTEN`，于是触发 `Connection refused`。

## 5. 实测报文读法、`dig` 陷阱与 Fake-IP

一条典型的 `dig` 输出关键行如下：

```text
github.com.             1       IN      A       198.18.0.218
;; Query time: 0 msec
;; SERVER: 223.5.5.5#53(223.5.5.5)
```

- `github.com.`：完整域名（末尾 `.` 表示根域）；
- `1`：TTL 秒数；`IN`：Internet 类别；`A`：IPv4 记录；`198.18.0.218`：解析结果；
- `223.5.5.5#53`：提问的 DNS 服务器与 53 端口。

两个实战关键点：

1. **`dig` 无视 `/etc/hosts`**：`dig` 直接发网络包问 DNS 服务器，不走操作系统 hosts 文件。因此改了 `/etc/hosts` 后，用 `dig` 看到的仍是公网 IP；在 macOS 上确认系统真正生效的解析结果应使用 `dscacheutil`。
2. **看到 `198.18.x.x` 且 TTL 为 `1`**：这是本机代理软件（Clash / Surge 等 TUN 模式）分配的 **Fake-IP（虚拟占位 IP）**，用来在底层接管域名流量再按规则转发，并非对方真实公网 IP。

## 6. 本节命令与参数逐项拆解

| 命令与参数 | 词根与逐参数含义 |
| :--- | :--- |
| `cat /etc/hosts` | `cat` = con**cat**enate，打印文本文件内容到终端 |
| `dig +short github.com` | `dig` = **D**omain **I**nformation **G**roper（域名查询工具）；`+short` 只输出最终解析值，隐藏头部与统计 |
| `dig @223.5.5.5 github.com +noall +answer +stats` | `@IP` 指定要询问的 DNS 服务器；`+noall` 先关闭所有输出区块；`+answer` 只显示答案区；`+stats` 显示耗时与服务器 |
| `dscacheutil -q host -a name <域名>` | macOS 专查“最终生效解析”（包含 `/etc/hosts` 与系统缓存）；`-q host` 按主机类查询；`-a name` 按域名属性匹配 |
| `curl -sS --max-time 3 <URL>` | `curl` = **C**lient **URL**；`-s`（silent）隐藏进度条；`-S`（show error）报错时仍显示错误；`--max-time 3` 最多等待 3 秒 |

## 7. 常见 DNS 报错特征

看到以下任意关键词，说明请求**还没发到目标服务器**，在域名解析阶段就中止了：

- `curl`: `Could not resolve host`
- Node.js: `getaddrinfo ENOTFOUND`
- Python: `socket.gaierror: [Errno 8] nodename nor servname provided, or not known` / `Temporary failure in name resolution`

优先排查顺序：① 核对域名是否拼写错误、域名是否配置了 A/CNAME 记录；② 检查本机网络、DNS 服务器或代理软件状态。

## 延伸阅读

- [MDN 中文文档：什么是域名](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Howto/Web_mechanics/What_is_a_domain_name)
- [DNSimple 漫画：How DNS Works](https://dnsimple.com/comics/how-dns-works/)
