# Docker 部署

## 镜像

发布镜像：

```text
orzai/hotnews-backend:latest
```

镜像内含 Chromium、ChromeDriver 和中文字体，可运行需要浏览器渲染和截图能力的爬虫。

## Compose 服务

发布编排包含三个服务：

| 服务 | 作用 | 默认暴露 |
| --- | --- | --- |
| `backend` | FastAPI、调度器、爬虫、MCP | 宿主 `18080` |
| `mysql` | 新闻、抓取记录和分析结果 | 仅 Compose 内部 |
| `redis` | 缓存与运行时数据 | 仅 Compose 内部 |

命名卷：

| 卷 | 内容 |
| --- | --- |
| `mysql-data` | MySQL 数据 |
| `redis-data` | Redis AOF 数据 |
| `backend-logs` | 后端日志 |

Compose 项目名默认为 `hotnews`，Docker 实际生成的卷名可能带有项目前缀。使用 `docker volume ls` 查看真实名称。

## 使用发布编排

```bash
docker compose -f docker-compose.release.yml pull
docker compose -f docker-compose.release.yml up -d
```

确认后端、MySQL 和 Redis 全部健康：

```bash
docker compose -f docker-compose.release.yml ps
docker compose -f docker-compose.release.yml logs --tail=100 backend
```

## 升级镜像

先备份数据库，然后拉取新镜像并重新创建后端容器：

```bash
docker compose -f docker-compose.release.yml pull backend
docker compose -f docker-compose.release.yml up -d backend
```

如果明确使用 `latest`，拉取前应确认镜像版本已经更新。生产环境建议固定到具体版本标签，避免不可预期的自动升级。

## 数据备份

导出 MySQL：

```bash
docker compose exec -T mysql sh -c \
  'exec mysqldump -uroot -p"$MYSQL_ROOT_PASSWORD" "$MYSQL_DATABASE"' \
  > hotnews-backup.sql
```

恢复前应先停止写入并确认备份文件完整。恢复操作会覆盖同表中的现有数据。

## 使用外部 MySQL 和 Redis

发布编排中的主机名由 `HOTNEWS_DB_HOST=mysql` 和 `HOTNEWS_REDIS_HOST=redis` 注入。接入外部服务时，需要调整 Compose 或运行环境中的地址、端口、账号和密码，然后移除对应内部服务。

外部数据库需要预先创建数据库和账号，并允许后端容器访问。

## 单副本要求

API、定时抓取和分析任务位于同一个进程内。对 `backend` 做多副本扩容会启动多个调度器，可能造成重复抓取和重复分析。

横向扩展前，应先把调度器拆成独立进程，或者保证同一时间只有一个调度器实例运行。

## 公开部署建议

- 修改数据库和 Redis 密码。
- 为 `/mcp` 设置 Bearer Token。
- 限制 `MCP_ALLOWED_HOSTS` 和 `MCP_ALLOWED_ORIGINS`。
- 在 Caddy、Nginx 或云网关层终止 TLS。
- 对爬虫和查询接口配置合理的限流。
- 不要把 MySQL 或 Redis 端口直接暴露到公网。
- 定期备份 MySQL 数据卷。

配置项详见 [配置说明](Configuration)。
