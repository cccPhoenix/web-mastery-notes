# Web 全链路实战手册

本手册记录 Web 开发与开源项目部署中最常碰到的底层概念与排错方法，覆盖网络连接、API 通信、浏览器调试、Docker 容器、反向代理和 AI 项目网络问题。目标不是背语法，而是能看懂架构与配置文件、快速定位报错原因、并准确描述修复需求。

```text linenums="1"
web-mastery-notes
├── 01 网络底层      IP、端口、绑定地址、DNS、TCP 报错、HTTP/HTTPS
├── 02 API 通信      REST、状态码、Header、鉴权与 .env、SSE / WebSocket / Webhook
├── 03 Web 架构      前后端分工、DevTools 抓包、CORS 跨域、Cookie / Session / JWT
├── 04 Docker 容器   镜像与容器、-p / -v、容器网络与 localhost 陷阱、Dockerfile / Compose
├── 05 代理与部署    Nginx 反向代理、502 / 504、公网安全组、HTTPS 与内网穿透
├── 06 AI 高频坑     HTTP_PROXY / NO_PROXY 冲突、SSE 流式截断、容器连宿主机 Ollama
└── 排错速查         高频报错字典、一线排错命令
```

## 1 请求全链路概览

绝大多数 Web / AI 项目的报错，本质上都是下面这条链路里的某一跳断了：

```mermaid
flowchart LR
    B["浏览器 / 前端"] -->|"DNS + HTTPS"| N["反向代理 Nginx"]
    N -->|"转发 / 502 & 504"| D["Docker 容器内后端"]
    D <-->|"REST / JSON / SSE"| AI["外部 API / 宿主机服务"]
```

## 2 学习进度（2 / 21）

各章节采用通关后写入的方式更新，左侧目录可直接翻阅对应页面。

| 章节 | 主题 | 状态 |
| :--- | :--- | :--- |
| 1-1 | IP、端口与 `127.0.0.1` vs `0.0.0.0` | 已通关 |
| 1-2 | DNS、域名与 `/etc/hosts` | 已通关 |
| 1-3 | TCP 连接与三大经典报错 | 进行中 |
| 1-4 | HTTP 与 HTTPS 报文解剖 | 未解锁 |
| 2-1 | REST API、请求方法与 JSON | 未解锁 |
| 2-2 | 状态码与 Header 速查 | 未解锁 |
| 2-3 | API Key、Token 与 `.env` 鉴权 | 未解锁 |
| 2-4 | SSE 流式、WebSocket 与 Webhook | 未解锁 |
| 3-1 | 前端、后端与静态托管 | 未解锁 |
| 3-2 | 浏览器 DevTools 抓包定位 | 未解锁 |
| 3-3 | CORS 跨域原理与排查 | 未解锁 |
| 3-4 | 登录态：Cookie、Session 与 JWT | 未解锁 |
| 4-1 | 镜像、容器与环境隔离 | 未解锁 |
| 4-2 | 端口映射 `-p` 与数据卷 `-v` | 未解锁 |
| 4-3 | 容器网络与 `localhost` 陷阱 | 未解锁 |
| 4-4 | 精读 `Dockerfile` 与 `docker-compose.yml` | 未解锁 |
| 5-1 | 正向代理与反向代理 (Nginx) | 未解锁 |
| 5-2 | Nginx 配置与 `502` / `504` 排查 | 未解锁 |
| 5-3 | 云服务器、HTTPS 与内网穿透 | 未解锁 |
| 6-1 | 代理环境变量与梯子冲突 | 未解锁 |
| 6-2 | 大模型流式超时与容器连 Ollama | 未解锁 |

## 3 本地渲染文档

如需在本地实时预览或修改笔记：

```bash
.venv/bin/mkdocs serve
```

浏览器打开 `http://127.0.0.1:8000` 即可查看渲染结果。
