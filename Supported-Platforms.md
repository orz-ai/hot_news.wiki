# 支持平台

平台注册的权威代码位于 `app/services/sites/factory.py`。当前共 50 个平台，下列代码可直接用于 API 的 `platform` 参数。

## 综合新闻

| 平台 | 代码 | 内容 |
| --- | --- | --- |
| 百度热搜 | `baidu` | 社会、娱乐与事件 |
| 今日头条 | `jinritoutiao` | 综合新闻与热点 |
| 腾讯网 | `tenxunwang` | 综合新闻 |
| 新浪热榜 | `sina` | 新闻与社会热点 |
| 网易新闻 | `netease` | 新闻与娱乐 |
| 凤凰网 | `ifeng` | 新闻与热点 |
| 央视新闻 | `cctv` | 新闻与热点 |
| 搜狐新闻 | `sohu` | 新闻、娱乐与体育 |
| 人民网 | `people` | 新闻与热点 |
| 新华网 | `xinhua` | 新闻与热点 |
| 中国新闻网 | `chinanews` | 新闻与热点 |
| 澎湃新闻 | `thepaper` | 新闻与社会热点 |
| BBC 中文 | `bbc_zh` | 国际新闻 |

## 社交与社区

| 平台 | 代码 | 内容 |
| --- | --- | --- |
| 微博热搜 | `weibo` | 社交与娱乐热点 |
| 知乎热榜 | `zhihu` | 问答与社会热点 |
| 哔哩哔哩 | `bilibili` | 视频与社区热点 |
| 豆瓣 | `douban` | 书影音与讨论 |
| 虎扑 | `hupu` | 体育、游戏与数码 |
| 百度贴吧 | `tieba` | 兴趣社区 |
| 抖音 | `douyin` | 短视频热点 |
| 快手热榜 | `kuaishou` | 短视频热点 |
| V2EX | `v2ex` | 技术社区 |
| LinuxDo | `linuxdo` | 技术与开发讨论 |
| Mastodon Trends | `mastodon` | 社交网络趋势 |

## 科技与开发者

| 平台 | 代码 | 内容 |
| --- | --- | --- |
| 少数派 | `shaoshupai` | 科技、数码与生活方式 |
| 36氪 | `36kr` | 科技创业与商业 |
| 吾爱破解 | `52pojie` | 技术、软件与安全 |
| 掘金 | `juejin` | 编程与技术文章 |
| Stack Overflow | `stackoverflow` | 编程问答 |
| GitHub Trending | `github` | 开源项目 |
| Hacker News | `hackernews` | 科技与创业 |
| DEV Community | `devto` | 技术文章 |
| Lobsters | `lobsters` | 技术新闻 |
| IT之家 | `ithome` | 科技与数码 |
| Solidot | `solidot` | 科技与开源 |
| HelloGitHub | `hellogithub` | 开源项目 |
| 牛客 | `nowcoder` | 编程与求职 |
| 果壳 | `guokr` | 科学与深度内容 |
| 爱范儿 | `ifanr` | 科技与数码 |

## 财经与商业

| 平台 | 代码 | 内容 |
| --- | --- | --- |
| 新浪财经 | `sina_finance` | 财经与股市 |
| 东方财富 | `eastmoney` | 财经与投资 |
| 雪球 | `xueqiu` | 股票与投资社区 |
| 财联社 | `cls` | 财经快讯 |
| 金色财经 | `jinse` | 财经与市场快讯 |
| 金十数据 | `jin10` | 财经快讯 |
| 华尔街见闻 | `wallstreetcn` | 财经与市场分析 |
| 21财经 | `21jingji` | 财经新闻 |
| 第一财经 | `yicai` | 财经与商业 |
| 虎嗅 | `huxiu` | 商业与科技 |
| 界面新闻 | `jiemian` | 商业新闻 |

## 平台可用性

“已注册”表示代码中存在对应爬虫，不代表第三方站点永久可用。平台改版、风控、地区限制或接口变更都可能使单个平台临时失败。

排查单个平台时，先请求：

```bash
curl "http://127.0.0.1:18080/api/v1/dailynews/?platform=平台代码"
```

再结合后端日志判断是返回空列表、网络错误还是解析错误。
