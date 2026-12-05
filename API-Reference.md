# API 参考

线上基础地址：

```text
https://news.orz.ai
```

本地 Docker 默认地址：

```text
http://127.0.0.1:18080
```

OpenAPI 是请求参数和响应结构的最终来源：

- Swagger UI：`/api/v1/docs`
- ReDoc：`/api/v1/redoc`
- OpenAPI JSON：`/api/v1/openapi.json`

## 健康检查

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| `GET` | `/health` | 服务健康状态 |

```bash
curl http://127.0.0.1:18080/health
```

## 热点新闻

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| `GET` | `/api/v1/dailynews/` | 查询单个平台热榜 |
| `GET` | `/api/v1/dailynews/all` | 查询全部平台汇总 |
| `GET` | `/api/v1/dailynews/multi` | 查询多个平台 |
| `GET` | `/api/v1/dailynews/search` | 按关键词搜索标题 |

单平台示例：

```bash
curl "http://127.0.0.1:18080/api/v1/dailynews/?platform=weibo"
```

历史日期示例：

```bash
curl "http://127.0.0.1:18080/api/v1/dailynews/?platform=weibo&date=2026-12-05"
```

日期默认按 UTC 解释。历史热榜返回指定日期最后一次成功抓取的榜单，不是全天所有上榜内容的累计集合。

平台代码见 [支持平台](Supported-Platforms)。

## 工具接口

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| `GET` | `/api/v1/tools/website-meta/` | 获取网页标题、描述和 favicon 等元信息 |

```bash
curl "http://127.0.0.1:18080/api/v1/tools/website-meta/?url=https://v2ex.com/"
```

## 分析接口

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| `GET` | `/api/v1/analysis/trend` | 趋势分析 |
| `GET` | `/api/v1/analysis/platform-comparison` | 平台对比 |
| `GET` | `/api/v1/analysis/cross-platform` | 跨平台话题 |
| `GET` | `/api/v1/analysis/advanced` | 高级分析 |
| `GET` | `/api/v1/analysis/prediction` | 预测分析 |
| `GET` | `/api/v1/analysis/keyword-cloud` | 关键词云 |
| `GET` | `/api/v1/analysis/data-visualization` | 可视化数据 |
| `GET` | `/api/v1/analysis/trend-forecast` | 趋势预测 |

分析接口默认读取已经持久化的结果。结果不存在时通常返回 `processing` 状态。传入 `refresh=true` 只会提交后台计算任务，不会同步等待计算完成。

## LLM 接口

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| `GET` | `/api/v1/llm/hot-summary` | 获取指定日期和条件的 AI 热点总结 |
| `GET` | `/api/v1/llm/hot-summary/latest` | 获取最新已生成总结 |

LLM 未启用时，相关接口无法生成新结果。查询接口不会因为一次请求就保证触发模型调用。

## 请求约定

- 请求和响应通常使用 JSON。
- `date` 使用 `YYYY-MM-DD`，默认时区为 UTC。
- 第三方榜单可能暂时不可用，单平台失败不保证整个汇总接口失败。
- 对 `refresh=true` 控制频率，避免重复触发计算任务。
- 生产环境应通过网关设置限流和超时。

## 错误与限流

公开服务目前没有承诺固定的调用额度。客户端应自行控制并发，并正确处理超时、空数据和第三方平台异常。不要把热点数据当作新闻原始来源或交易依据。
