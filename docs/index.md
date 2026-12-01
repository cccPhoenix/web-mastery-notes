# Web 全链路实战手册

!!! info "这套手册是为你量身定制的"
    **核心目标**：不陷入繁琐的业务代码手写，而是彻底拆开「网络、API、Web、Docker、代理与部署」的黑盒，做到**看懂整体架构、逐行读懂配置文件与 API 文档、独立定位报错源头、精准指挥 AI 修复问题**。

    **防剧透成长机制**：本站采用 **闯关解锁模式**。每一关在对话中通过「交互图解 + 真实命令观察 + 硬核排错/费曼复述」验收后，对应关卡的精讲总结、个人复盘与排错词条才会写入本站。

---

## Web 请求全景心智图

下面这张图串起了你将要彻底打通的全部 6 大知识板块——通关之后，当你再看到任何一行报错日志，都能瞬间在这张图上指出**“是哪一跳断了”**：

```mermaid
flowchart LR
    B["🌐 浏览器 / 前端页面<br/>(03 Web 架构 & DevTools)"] -->|"DNS 解析 + HTTPS<br/>(01 网络底层)"| N["🔀 反向代理 Nginx<br/>(05 代理与部署)"]
    N -->|"转发请求 / 502 & 504"| D["🐳 Docker 容器内后端<br/>(04 容器网络 & 端口映射)"]
    D <-->|"REST / JSON / SSE 流式<br/>(02 API 通信)"| AI["🤖 大模型 API / 宿主机 Ollama<br/>(06 AI 高频网络坑)"]
    T["🧰 排错工具箱<br/>curl · lsof · docker logs · .env"] -.->|"全程透视定位"| B
    T -.->|"全程透视定位"| N
    T -.->|"全程透视定位"| D
    T -.->|"全程透视定位"| AI
```

---

## 六大知识板块

<div class="grid-cards" markdown>

<div class="module-card" markdown>
### [01 网络底层](01-network/index.md)
拆解 IP、端口、`127.0.0.1` vs `0.0.0.0`、DNS、TCP 三大经典报错与 HTTPS 证书，看懂一切“连不上”。
</div>

<div class="module-card" markdown>
### [02 API 通信](02-api/index.md)
看懂 REST、请求方法、状态码、Header、API Key / `.env` 鉴权，以及大模型 SSE 流式与 WebSocket。
</div>

<div class="module-card" markdown>
### [03 Web 架构](03-web/index.md)
搞清前后端分工、熟练用 F12 Network 抓包判责、终结 CORS 跨域噩梦，理清 Cookie / Session / JWT。
</div>

<div class="module-card" markdown>
### [04 Docker 容器](04-docker/index.md)
透视镜像/容器、端口映射 `-p`、数据卷 `-v`、容器内 `localhost` 陷阱，逐行精读 `Dockerfile` 与 `docker-compose.yml`。
</div>

<div class="module-card" markdown>
### [05 代理与部署](05-deploy/index.md)
区分正向与反向代理、看懂 Nginx 配置与 `502`/`504` 报错，打通云服务器防火墙、HTTPS 与内网穿透。
</div>

<div class="module-card" markdown>
### [06 AI 高频坑](06-ai-traps/index.md)
专治 `HTTP_PROXY`/`NO_PROXY` 与梯子玄学、大模型流式响应超时、以及 Docker 容器连宿主机 Ollama 失败。
</div>

</div>

---

## 实时闯关进度看板（0 / 21）

| 篇章 | 关卡 | 核心主题 | 状态 |
| :--- | :--- | :--- | :--- |
| **01 网络底层** | [1-1](01-network/1-1-ip-port-bind.md) | IP、端口与 `127.0.0.1` vs `0.0.0.0` | <span class="status-badge status-active">待挑战</span> |
| 01 网络底层 | [1-2](01-network/1-2-dns-hosts.md) | DNS、域名与 `/etc/hosts` | <span class="status-badge status-locked">未解锁</span> |
| 01 网络底层 | [1-3](01-network/1-3-tcp-errors.md) | TCP 连接与三大经典报错 | <span class="status-badge status-locked">未解锁</span> |
| 01 网络底层 | [1-4](01-network/1-4-http-https.md) | HTTP 与 HTTPS 报文解剖 | <span class="status-badge status-locked">未解锁</span> |
| **02 API 通信** | [2-1](02-api/2-1-rest-json.md) | REST API、请求方法与 JSON | <span class="status-badge status-locked">未解锁</span> |
| 02 API 通信 | [2-2](02-api/2-2-status-headers.md) | 状态码与 Header 密码本 | <span class="status-badge status-locked">未解锁</span> |
| 02 API 通信 | [2-3](02-api/2-3-auth-env.md) | API Key、Token 与 `.env` 鉴权 | <span class="status-badge status-locked">未解锁</span> |
| 02 API 通信 | [2-4](02-api/2-4-streaming-ws-webhook.md) | SSE 流式、WebSocket 与 Webhook | <span class="status-badge status-locked">未解锁</span> |
| **03 Web 架构** | [3-1](03-web/3-1-frontend-backend.md) | 前端、后端与静态托管 | <span class="status-badge status-locked">未解锁</span> |
| 03 Web 架构 | [3-2](03-web/3-2-devtools-network.md) | 浏览器 DevTools 抓包定位 | <span class="status-badge status-locked">未解锁</span> |
| 03 Web 架构 | [3-3](03-web/3-3-cors.md) | CORS 跨域报错彻底终结 | <span class="status-badge status-locked">未解锁</span> |
| 03 Web 架构 | [3-4](03-web/3-4-cookies-jwt.md) | 登录态：Cookie、Session 与 JWT | <span class="status-badge status-locked">未解锁</span> |
| **04 Docker 容器** | [4-1](04-docker/4-1-image-container.md) | 镜像、容器与环境隔离 | <span class="status-badge status-locked">未解锁</span> |
| 04 Docker 容器 | [4-2](04-docker/4-2-ports-volumes.md) | 端口映射 `-p` 与数据卷 `-v` | <span class="status-badge status-locked">未解锁</span> |
| 04 Docker 容器 | [4-3](04-docker/4-3-container-network.md) | 容器网络与 `localhost` 陷阱 | <span class="status-badge status-locked">未解锁</span> |
| 04 Docker 容器 | [4-4](04-docker/4-4-dockerfile-compose.md) | 逐行精读 `Dockerfile` 与 `docker-compose.yml` | <span class="status-badge status-locked">未解锁</span> |
| **05 代理与部署** | [5-1](05-deploy/5-1-reverse-proxy.md) | 正向代理 vs 反向代理 (Nginx) | <span class="status-badge status-locked">未解锁</span> |
| 05 代理与部署 | [5-2](05-deploy/5-2-nginx-502-504.md) | 读懂 Nginx 配置与 `502`/`504` | <span class="status-badge status-locked">未解锁</span> |
| 05 代理与部署 | [5-3](05-deploy/5-3-public-deploy-tunnel.md) | 云服务器、HTTPS 与内网穿透 | <span class="status-badge status-locked">未解锁</span> |
| **06 AI 高频坑** | [6-1](06-ai-traps/6-1-proxy-env-traps.md) | 代理环境变量与梯子冲突 | <span class="status-badge status-locked">未解锁</span> |
| 06 AI 高频坑 | [6-2](06-ai-traps/6-2-llm-sse-ollama.md) | 大模型流式超时与容器连 Ollama | <span class="status-badge status-locked">未解锁</span> |

---

## 随课成长的两本速查宝典

- [高频报错字典 & AI 指挥话术](cheatsheet/errors.md)：按报错关键词反查本质原因，直接附带精准指挥 AI 修复的提示词模板。
- [排错命令与 `.env` 工具箱](cheatsheet/commands.md)：`lsof`、`curl`、`dig`、`docker logs` 等“十秒定位真相”命令速查。

!!! tip "线上网址与本地预览"
    - **线上永久访问**：[https://cccphoenix.github.io/web-mastery-notes/](https://cccphoenix.github.io/web-mastery-notes/)（每通关一节后自动同步更新）
    - **本地实时预览**：在项目目录运行 `.venv/bin/mkdocs serve`，浏览器打开 `http://127.0.0.1:8000` 即可预览。
