# 故障排查

## 服务没有启动

查看 Compose 状态和日志：

```bash
docker compose -f docker-compose.release.yml ps
docker compose -f docker-compose.release.yml logs --tail=200 backend
docker compose -f docker-compose.release.yml logs --tail=100 mysql
```

常见原因：

- `.env` 缺少必填数据库密码。
- MySQL 初始化尚未完成。
- 宿主端口 `18080` 已被占用。
- Docker Desktop 虚拟化或 WSL 2 后端不可用。
- 容器无法访问外部网络。

检查健康接口：

```bash
curl http://127.0.0.1:18080/health
```

## 接口有响应但没有数据

1. 第一次抓取是否已经完成。
2. 查询的平台代码是否正确。
3. 指定日期是否早于已保存数据。
4. 第三方平台是否对当前服务器地区或 IP 返回空内容。
5. 后端日志是否出现解析错误、超时或 HTTP 非 200。

```bash
curl "http://127.0.0.1:18080/api/v1/dailynews/?platform=weibo"
```

## 单个平台抓取失败

先确认其他平台是否正常。如果只有单个平台失败，通常是站点改版、反爬策略变化、地区限制或临时故障。

排查顺序：

1. 使用相同 URL 和请求头手动请求。
2. 检查响应状态、Content-Type 和字段结构。
3. 检查爬虫是否对空字段做了安全处理。
4. 检查是否需要浏览器渲染。
5. 修复后同时验证正常和异常响应。

不要通过无限重试掩盖持续失败。

## MCP 连接失败

确认：

- 地址包含 `/mcp`。
- 反向代理支持 `POST`、JSON 和 `text/event-stream`。
- `Host` 没有被代理改写为未允许的值。
- `Origin` 在 `MCP_ALLOWED_ORIGINS` 中。
- 设置 Token 后客户端发送了正确的 `Authorization` 头。
- 代理读取超时足够长。

## 分析接口一直 processing

查看后端日志和任务表。可能原因包括数据量过大、数据库锁、模型凭据错误或分析任务失败。

不要在任务尚未结束时连续发送 `refresh=true`。

## 日期结果不符合预期

接口默认使用 UTC。北京时间查询前需要换算日期。历史榜是当天最后一次成功抓取结果，不等于全天累计热点。

## 修改密码后数据库无法连接

MySQL 只在空数据卷首次启动时应用初始化密码。已有数据卷不会因为修改 `.env` 自动修改数据库内账号密码。

需要：

1. 在数据库中修改用户密码。
2. 同步更新 `.env`。
3. 重新创建后端和 MySQL 容器。

直接删除数据卷会丢失全部历史数据，执行前必须备份。

## 浏览器型爬虫失败

检查：

- 容器是否仍有足够内存和共享内存。
- Chromium 与 ChromeDriver 是否存在。
- 页面是否需要登录或验证码。
- 页面是否因为地区、Cookie 或用户代理返回不同内容。
- 日志中是否有浏览器崩溃、超时或元素定位失败。

遵守目标站点的访问规则，不要通过绕过验证码或访问控制修复抓取。

## Windows 与 WSL 2

Docker Desktop 在 Windows 上通常依赖 WSL 2。若 WSL 2 无法启动，检查 BIOS 虚拟化、Windows 虚拟机平台组件和 Hyper-V 状态。

VMware 与 Hyper-V 的兼容性取决于 VMware 版本和宿主配置。不要同时启用互相冲突的虚拟化选项；调整前先确认其他虚拟机不会受到影响。
