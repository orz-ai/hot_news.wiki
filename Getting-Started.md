# 快速开始

## 前置条件

- Docker Engine 或 Docker Desktop
- Docker Compose v2
- 能够访问 Docker Hub 和项目依赖的第三方站点

Windows 使用 Docker Desktop 时，推荐启用 WSL 2 后端。浏览器型爬虫会启动容器内的 Chromium，因此不要额外关闭容器所需的内存和进程能力。

## 方式一：直接使用发布镜像

只需要 `docker-compose.release.yml` 和 `.env`，不需要克隆完整源码。

```bash
cp .env.example .env
```

至少修改以下配置：

```dotenv
HOTNEWS_DB_PASSWORD=replace-with-a-strong-database-password
HOTNEWS_MYSQL_ROOT_PASSWORD=replace-with-another-strong-password
```

启动服务：

```bash
docker compose -f docker-compose.release.yml pull
docker compose -f docker-compose.release.yml up -d
```

检查状态和健康接口：

```bash
docker compose -f docker-compose.release.yml ps
curl http://127.0.0.1:18080/health
```

默认地址：

- API 根地址：`http://127.0.0.1:18080`
- Swagger：`http://127.0.0.1:18080/api/v1/docs`
- ReDoc：`http://127.0.0.1:18080/api/v1/redoc`
- MCP：`http://127.0.0.1:18080/mcp`

## 方式二：从源码构建

```bash
git clone https://github.com/orz-ai/hot_news.git
cd hot_news
cp .env.example .env
docker compose up -d --build
```

源码 Compose 会构建本地的 `backend` 镜像，同时启动 MySQL 和 Redis。

## 常用命令

```bash
# 查看后端日志
docker compose logs -f backend

# 重启后端
docker compose restart backend

# 停止服务，保留数据卷
docker compose down

# 停止服务并删除数据卷
docker compose down -v
```

`docker compose down -v` 会删除 MySQL、Redis 和日志数据，只应在确认不需要历史数据时使用。

## 首次启动注意

1. MySQL 第一次初始化通常比后端慢，后端会等待健康检查通过。
2. 第一次抓取需要一定时间，刚启动时接口可能暂时没有数据。
3. 修改 `.env` 后需要重新创建容器，单纯重启容器不一定会重新载入变量。
4. 公开部署时请在反向代理层配置 HTTPS、限流和访问日志。

下一步阅读 [Docker 部署](Docker-Deployment) 和 [配置说明](Configuration)。
