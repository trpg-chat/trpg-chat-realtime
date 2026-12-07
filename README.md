# TRPG Chat 实时服务

实时服务将聊天消息推送到已登录客户端。它订阅一个 Redis Pub/Sub 主题，按频道分发消息，并用 PostgreSQL 核验会话和频道权限。消息和会话由 API 服务写入，实时服务使用只读数据库连接池。

## 本地运行

项目需要 Java 21 和 Maven。使用已迁移到应用最新版本的 PostgreSQL 和可访问的 Redis。

```sh
mvn -B package
PORT=8081 java -jar target/trpg-realtime.jar
```

容器默认监听 8080。数据库使用 `DATABASE_URL`、`DATABASE_USER`、`DATABASE_PASSWORD`。本地 Redis 使用 `REDIS_HOST` 和 `REDIS_PORT`。生产可使用 Spring Boot 的 `SPRING_DATA_REDIS_SENTINEL_*` 设置和 `SPRING_DATA_REDIS_PASSWORD`、`SPRING_DATA_REDIS_DATABASE`。代理需保留真实的外部协议和主机，以便应用校验浏览器的 Origin。

## 实时协议

- `GET /events?channelId=…` 使用现有的 `trpg_session` Cookie。响应为 `text/event-stream`，反向代理需要关闭响应缓冲。
- `ready` 在服务端注册订阅后发出。客户端收到后从 HTTP API 补齐历史，之后处理无专门事件名的消息，数据仍是 `{"type":"message","message":…}`。
- `access` 表示频道权限或登录会话失效。服务端随后关闭事件流。
- `reconnect` 表示服务正在退出、Redis 重订阅或客户端积压。服务端随后关闭事件流，客户端重连并通过 HTTP 补齐历史。
- `/ws?channelId=…` 使用同一鉴权和广播，以兼容仍在使用 WebSocket 的旧页面。
- `/actuator/health` 检查数据库、Redis 以及 Redis 主题订阅状态。

Redis 主题为 `trpg-chat:realtime:v1`。类型为 `message` 的消息按频道推送，类型为 `access` 的消息触发权限复核。聊天历史以 PostgreSQL 记录为准。

在 `dev` 积累和验证变更，按项目版本从 `dev` 提交至 `main` 的发布 PR，经明确批准后合并。

## 许可证

本仓库采用 [PolyForm Noncommercial License 1.0.0](LICENSE)。原版或改版的商业用途如超出公开许可范围，须另行取得书面授权。适用范围、历史版本与第三方授权见[许可证说明](LICENSE-SCOPE.md)。
