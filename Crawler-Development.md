# 爬虫开发

## 代码位置

爬虫位于：

```text
app/services/sites/
```

公共基类：

```text
app/services/sites/crawler.py
```

平台注册：

```text
app/services/sites/factory.py
```

## 接口约定

每个爬虫继承 `Crawler` 并实现两个方法：

```python
from .crawler import Crawler


class ExampleCrawler(Crawler):
    def fetch(self, date_str):
        return []

    def crawler_name(self):
        return "example"
```

`fetch(date_str)` 返回列表，每一项应至少包含下列字段：

| 字段 | 要求 |
| --- | --- |
| `title` | 非空标题 |
| `url` | 可访问的详情链接 |
| `content` | 文本内容，通常可以先使用标题 |
| `source` | 平台代码 |
| `source_id` | 稳定唯一标识，建议带平台前缀 |
| `score` | 热度值，无法获得时可为空 |
| `rank` | 当前榜单排名 |

其他时间字段应尽量转换为带时区的 UTC 时间。基类提供：

- `clean_text()`：清理 HTML、反转义并折叠空白。
- `parse_datetime()`：解析 ISO 时间、Unix 时间和时间戳。

## 注册平台

在 `factory.py` 中导入类并加入 `crawler_map`：

```python
from .example import ExampleCrawler

crawler_map = {
    # ...
    "example": ExampleCrawler(),
}
```

平台代码是 API 的公开契约，发布后不要随意修改。

## 实现原则

- 优先使用平台公开 JSON 接口，其次解析 HTML，最后才使用浏览器自动化。
- 设置明确的超时，捕获网络和解析异常，单平台失败时返回空列表。
- 限制单次抓取数量，避免无限翻页。
- 对标题和正文调用 `clean_text()`，限制标题长度。
- 使用稳定的 `source_id` 去重。
- 不绕过登录、付费墙、验证码或明确的访问控制。
- 不在代码中硬编码个人 Cookie、Token 或代理账号。
- 尊重第三方站点的 robots、服务条款和访问频率。

## 浏览器型爬虫

需要 JavaScript 渲染时，使用容器内固定的 Chromium 和 ChromeDriver。Docker 镜像中路径通常为：

```text
/usr/bin/chromium
/usr/bin/chromedriver
```

Compose 已为后端设置 `/dev/shm` 大小。若页面渲染异常，先检查日志、浏览器版本和页面改版，不要直接无限增加超时。

## 验证方法

开发时至少验证：

1. 平台代码已出现在 `list_platforms`。
2. `fetch()` 能在正常网络下返回非空列表。
3. 单条记录有标题、URL、来源和稳定 ID。
4. 重复运行不会在数据库制造大量重复记录。
5. 平台失败时不会拖垮其他爬虫。
6. 历史日期行为与接口约定一致。

不要只根据一次成功结果判断爬虫稳定。至少覆盖正常返回、接口空数据、HTTP 错误和解析字段缺失。
