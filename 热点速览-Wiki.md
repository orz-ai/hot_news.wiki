# 热点速览 Wiki

热点速览是一个多平台热点聚合服务，定时抓取公开榜单并通过 REST API、MCP 和历史分析接口提供数据。

## 入口

- [线上站点](https://news.orz.ai/)
- [API 文档](https://news.orz.ai/api/v1/docs)
- [后端源码](https://github.com/orz-ai/hot_news)
- [前端源码](https://github.com/orz-ai/hot_news_front)
- [Docker Hub](https://hub.docker.com/r/orzai/hotnews-backend)

## 核心能力

- 支持 50 个内容平台，覆盖新闻、社交、科技、财经和开发者社区。
- 默认每 30 分钟抓取一次，数据持久化到 MySQL。
- 提供当前热榜、历史热榜、多平台查询和关键词搜索。
- 提供趋势、平台对比、跨平台话题、关键词云等分析接口。
- 提供只读 MCP 服务，支持 Streamable HTTP。
- 提供后端 Docker 镜像和 Compose 编排。

## 架构

```mermaid
flowchart LR
    Scheduler[APScheduler] --> Crawlers[平台爬虫]
    Crawlers --> MySQL[(MySQL)]
    Crawlers --> Redis[(Redis)]
    MySQL --> API[FastAPI]
    Redis --> API
    API --> REST[REST API]
    API --> MCP[MCP /mcp]
    Analyzer[分析任务] --> MySQL
    LLM[可选 LLM] --> MySQL
```

API、定时任务和分析任务运行在同一个后端进程中。生产环境必须保持后端单副本，避免重复调度。

## 从哪里开始

- 部署服务：[Docker 部署](Docker-Deployment)
- 首次安装：[快速开始](Getting-Started)
- 接入数据：[API 参考](API-Reference)
- 连接 AI 客户端：[MCP 指南](MCP-Guide)
- 查询平台代码：[支持平台](Supported-Platforms)
- 增加数据源：[爬虫开发](Crawler-Development)
- 排查问题：[故障排查](Troubleshooting)

## 数据说明

所有内容均来自第三方平台公开页面或接口，版权归原作者和原平台所有。项目不保证第三方数据的准确性、完整性和持续可用性。
