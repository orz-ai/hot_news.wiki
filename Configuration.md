# 配置说明

Docker 部署通过环境变量覆盖 `config/config.yaml` 中的运行配置。公开仓库的 `.env.example` 是变量清单和默认值的权威来源。

## 端口与镜像

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `HOTNEWS_API_PORT` | `18080` | 后端在宿主机上的端口 |
| `HOTNEWS_BACKEND_IMAGE` | `orzai/hotnews-backend:latest` | 发布编排使用的后端镜像 |

## MySQL

| 变量 | 说明 |
| --- | --- |
| `HOTNEWS_DB_NAME` | 数据库名，默认 `news_crawler` |
| `HOTNEWS_DB_USER` | 应用账号，默认 `hotnews` |
| `HOTNEWS_DB_PASSWORD` | 应用账号密码，必须修改 |
| `HOTNEWS_MYSQL_ROOT_PASSWORD` | MySQL root 密码，必须修改 |
| `HOTNEWS_DB_HOST` | 数据库主机名 |
| `HOTNEWS_DB_PORT` | 数据库端口，默认 `3306` |

## Redis

| 变量 | 说明 |
| --- | --- |
| `HOTNEWS_REDIS_HOST` | Redis 主机名 |
| `HOTNEWS_REDIS_PORT` | Redis 端口，默认 `6379` |
| `HOTNEWS_REDIS_DB` | Redis 数据库编号，默认 `0` |
| `HOTNEWS_REDIS_PASSWORD` | Redis 密码，留空表示不启用认证 |

## MCP

| 变量 | 说明 |
| --- | --- |
| `HOTNEWS_MCP_AUTH_TOKEN` | `/mcp` 的 Bearer Token，留空表示允许匿名访问 |
| `MCP_ALLOWED_HOSTS` | 允许访问 MCP 的 Host，逗号分隔，支持通配 |
| `MCP_ALLOWED_ORIGINS` | 允许访问 MCP 的 Origin，逗号分隔，支持通配 |

示例：

```dotenv
HOTNEWS_MCP_AUTH_TOKEN=replace-with-a-long-random-token
MCP_ALLOWED_HOSTS=news.example.com,localhost,127.0.0.1
MCP_ALLOWED_ORIGINS=https://news.example.com,http://localhost:3000
```

## LLM

Docker 默认关闭 LLM 总结。

| 变量 | 说明 |
| --- | --- |
| `HOTNEWS_LLM_ENABLED` | 是否启用 LLM |
| `HOTNEWS_LLM_PROVIDER` | `openai-compatible` 或 `codex-responses` |
| `HOTNEWS_LLM_BASE_URL` | 模型接口地址 |
| `HOTNEWS_LLM_API_KEY` | 模型 API Key |
| `HOTNEWS_LLM_MODEL` | 模型名称 |
| `HOTNEWS_LLM_CODEX_TOKEN` | `codex-responses` 使用的令牌 |
| `HOTNEWS_LLM_CODEX_ACCOUNT_ID` | `codex-responses` 使用的账号标识 |

不要把真实密钥提交到 Git，也不要把包含密钥的 `.env` 打进镜像。

## 调度器

`config/config.yaml` 中的默认值：

```yaml
crawler:
  interval: 1800
  timeout: 1700
  max_retry_count: 2
  max_instances: 2
  misfire_grace_time: 300
```

调度器时区默认为 UTC。API 中未显式指定日期时也按 UTC 处理。

## 日志

容器内日志目录为 `/app/logs`，通过 `backend-logs` 卷持久化。日志级别、轮转数量和大小由 `config/config.yaml` 的 `logging` 段控制。

## 配置原则

- 生产环境不要使用示例密码。
- `.env` 应保持在 Git 之外。
- 修改数据库密码时，旧数据卷不会自动修改已有 MySQL 用户密码。
- 修改环境变量后使用 `docker compose up -d` 重新创建容器。
- 使用外部数据库时，先验证网络、时区和字符集。
