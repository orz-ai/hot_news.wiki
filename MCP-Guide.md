# MCP 指南

热点速览提供只读 MCP 服务，协议为 Streamable HTTP。

```text
https://news.orz.ai/mcp
```

自行部署时地址通常为：

```text
http://127.0.0.1:18080/mcp
```

## 客户端配置

```json
{
  "mcpServers": {
    "orz-news": {
      "url": "https://news.orz.ai/mcp"
    }
  }
}
```

不同客户端的配置字段可能不同，请以客户端文档为准。

## 工具

| 工具 | 作用 |
| --- | --- |
| `list_platforms` | 列出支持的平台代码 |
| `get_hot_news` | 获取指定平台热榜 |
| `search_hot_news` | 按关键词搜索热榜标题 |
| `get_cross_platform_topics` | 读取已生成的跨平台热点分析 |
| `get_hot_summary` | 读取已保存的 AI 热点总结 |

## 只读行为

MCP 工具只读取已经保存的数据，不会触发爬虫、分析任务或 LLM 调用。分析或总结尚未生成时，应把返回结果视为暂无数据，而不是发起刷新。

历史日期默认使用 UTC。历史热榜返回指定日期最后一次成功抓取的榜单。

## 认证

服务端未设置 `HOTNEWS_MCP_AUTH_TOKEN` 时允许匿名访问。设置后，客户端需要携带：

```http
Authorization: Bearer <token>
```

示例：

```bash
curl -i "http://127.0.0.1:18080/mcp" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -H "Authorization: Bearer replace-with-your-token" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_hot_news","arguments":{"platform":"weibo","limit":5}}}'
```

## Host 和 Origin 防护

`MCP_ALLOWED_HOSTS` 和 `MCP_ALLOWED_ORIGINS` 用于限制哪些域名可以通过 MCP 访问服务。反向代理必须保留原始 `Host` 和请求路径。

本地开发示例：

```dotenv
MCP_ALLOWED_HOSTS=localhost,localhost:*,127.0.0.1,127.0.0.1:*
MCP_ALLOWED_ORIGINS=http://localhost:*,http://127.0.0.1:*
```

公开域名示例：

```dotenv
MCP_ALLOWED_HOSTS=news.example.com
MCP_ALLOWED_ORIGINS=https://news.example.com
```

## 反向代理

需要把 `/mcp` 原样转发到后端，并支持：

- `GET` 和 `POST`
- JSON 与 `text/event-stream`
- 较长的读取超时
- `Host`、`Origin` 和 `Authorization` 请求头

如果代理改写了 `Host`，应同步调整 `MCP_ALLOWED_HOSTS`。
