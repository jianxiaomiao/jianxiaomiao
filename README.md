<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/profile-banner-dark.svg">
  <img alt="XiaoMiaoJian · Java Backend / Full-Stack" src="./assets/profile-banner.svg" width="100%">
</picture>

我是**小淼（XiaoMiaoJian）**，河北工程大学软件工程专业本科生，正在寻找 **Java 后端 / 全栈开发实习**。

[个人网站](https://myxiaomiao.com) · [进入 Codeville 互动作品集](https://jianxiaomiao.github.io/portal/)

## 从一个 API 平台出发

在 **[Nexus](https://github.com/jianxiaomiao/Nexus)** 里，开发者可以签发 API Key、查询应用配额和调用记录。配置 Webhook 后，平台会在异步截图任务结束时尝试发送通知。我用 Java 21、Spring Boot 4.1.1 和 MySQL 实现后端，用 Vue 3 搭建控制台。

控制台里有两条独立的支持路径。

- **[FlowOps](https://github.com/jianxiaomiao/flowOps) · 工单处理**　Nexus 在同一事务中保存工单和待投递事件，后台通过 HTTP 异步发送。FlowOps 将新工单分派到指定部门，由客服认领和处理。
- **[NewCrisp](https://github.com/jianxiaomiao/newCrisp) · 在线咨询**　NewCrisp 在建立客服会话前向 Nexus 核验登录状态。WebSocket 重连后，客户端从当前会话最后已加载的消息序号开始，补拉后续消息。

## 我怎样验证这些设计

| 问题 | 处理与证据 |
| --- | --- |
| 工单回执丢了怎么办？ | Nexus 重投原事件，FlowOps 核对标识和内容后返回原工单号。[重放测试](https://github.com/jianxiaomiao/flowOps/blob/main/demo/src/test/java/com/example/demo/integration/ExternalTicketServiceTest.java) |
| Webhook 进程退出了？ | 租约过期后重新认领，旧令牌不能覆盖新结果。[进程恢复测试](https://github.com/jianxiaomiao/Nexus/blob/main/nexus-server/src/test/java/com/nexus/webhook/dispatch/WebhookJvmCrashIntegrationTests.java) |
| 扣减配额为何会死锁？ | 用量写入与配额扣减的锁序相反。统一先锁 Application，再锁 API Key。[实验记录](https://github.com/jianxiaomiao/Nexus/blob/main/docs/OBSERVABILITY_BASELINE.md?plain=1#L237-L262) |

## 其他作品

[Read](https://github.com/jianxiaomiao/Read) 用 Electron 把文档预览和 AI 助手放在同一窗口。[Portal](https://github.com/jianxiaomiao/portal) 用 Three.js 把项目变成可探索的小镇。[WebTsglxt](https://github.com/jianxiaomiao/WebTsglxt) 将在线阅读、书签和知识图谱连在一起。
