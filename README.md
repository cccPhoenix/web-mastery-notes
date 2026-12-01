# Web 全链路实战手册（MkDocs Material 学习站）

在线阅读地址：<https://cccphoenix.github.io/web-mastery-notes/>

这是一套基于 **MkDocs + Material for MkDocs**（高校系统课程同款风格）搭建的个人 Web 全链路学习与排错知识站。

## 本地实时预览

```bash
.venv/bin/mkdocs serve
```

启动后在浏览器打开 `http://127.0.0.1:8000` 即可实时预览（保存任何 Markdown 文件页面会自动热更新）。

## 一键更新线上 GitHub Pages

每通关一节并沉淀笔记后，运行以下两条命令即可同时备份源码并更新线上网页：

```bash
git add . && git commit -m "docs: unlock level" && git push
.venv/bin/mkdocs gh-deploy --force
```
