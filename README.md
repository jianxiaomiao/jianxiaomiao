<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/profile-banner-dark.svg">
  <img alt="XiaoMiaoJian · Java Backend / Full-Stack" src="./assets/profile-banner.svg" width="100%">
</picture>

我是**小淼（XiaoMiaoJian）**，河北工程大学软件工程专业本科生，正在寻找 **Java 后端 / 全栈开发实习**。

**[完整工程作品集 · Developer Profile ↗](https://jianxiaomiao.github.io/profile/)**<br>
[交互式作品集 · Codeville ↗](https://jianxiaomiao.github.io/portal/) · [个人网站](https://myxiaomiao.com)

## 精选项目 · Selected Works

<p><a href="https://github.com/jianxiaomiao/Nexus"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/nexus-dark.svg"><img alt="01 Nexus · 开发者 API 平台，查看源码" src="./assets/nexus.svg" width="100%"></picture></a></p>

**[Nexus](https://github.com/jianxiaomiao/Nexus)** 让开发者签发 API Key、查询应用配额和调用记录。异步截图任务在受理时用短事务扣减配额，完成后按配置发送 Webhook 通知。后端使用 Java 21 和 Spring Boot 4.1.1。

<p><a href="https://github.com/jianxiaomiao/flowOps"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/flowops-dark.svg"><img alt="02 FlowOps · 多租户工单与工作流，查看源码" src="./assets/flowops.svg" width="100%"></picture></a></p>

**[FlowOps](https://github.com/jianxiaomiao/flowOps)** 将工单分派到指定部门，用版本号校验认领操作，记录从接单到方案确认的状态变化。基于 Spring Boot 3.5.16，内部通知使用 RabbitMQ。

<p><a href="https://github.com/jianxiaomiao/newCrisp"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/newcrisp-dark.svg"><img alt="03 NewCrisp · 实时客服工作台，查看源码" src="./assets/newcrisp.svg" width="100%"></picture></a></p>

**[NewCrisp](https://github.com/jianxiaomiao/newCrisp)** 连接访客聊天窗与客服工作台。WebSocket 重连后，客户端从当前会话最后已加载的消息序号开始补拉后续消息。后端使用 Spring Boot 4.1.1。

**其他作品**　[Read](https://github.com/jianxiaomiao/Read) 桌面 AI 阅读器　·　[Portal](https://github.com/jianxiaomiao/portal) 交互式小镇　·　[WebTsglxt](https://github.com/jianxiaomiao/WebTsglxt) 在线书屋与知识图谱

## 系统协作 · System Interconnect

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/interconnect-dark.svg">
  <img alt="Nexus 通过 HTTP 异步投递工单到 FlowOps，向 NewCrisp 申请授权，NewCrisp 回查 Nexus 会话" src="./assets/interconnect.svg" width="100%">
</picture>

- **提交工单**　Nexus 在同一事务中保存工单和待投递事件，再由后台通过 HTTP 异步投递给 FlowOps。
- **在线咨询**　Nexus 向 NewCrisp 申请一次性客服授权。NewCrisp 向 Nexus 核验登录会话后建立客服会话。

## 工程实践 · Engineering Practice

**01　工单回执丢了，会重复建单吗？**<br>
Nexus 重投原事件，FlowOps 核对标识和请求内容后返回原工单号。[重放测试 ↗](https://github.com/jianxiaomiao/flowOps/blob/main/demo/src/test/java/com/example/demo/integration/ExternalTicketServiceTest.java)

**02　Webhook 投递进程退出了怎么办？**<br>
租约过期后，其他 Worker 可以重新认领，旧令牌不能覆盖新结果。[进程恢复测试 ↗](https://github.com/jianxiaomiao/Nexus/blob/main/nexus-server/src/test/java/com/nexus/webhook/dispatch/WebhookJvmCrashIntegrationTests.java)

**03　扣减配额为什么会死锁？**<br>
用量写入时的外键检查与配额扣减锁序相反。我把两条路径统一为先锁 Application，再锁 API Key。[MySQL 实验记录 ↗](https://github.com/jianxiaomiao/Nexus/blob/main/docs/OBSERVABILITY_BASELINE.md?plain=1#L237-L262)

## 技术栈 · Technical Stack

- **Backend & Data**　Java 21 · Spring Boot · MyBatis-Plus · MySQL 8.4 · Redis
- **Frontend**　Vue 3 · TypeScript · Three.js
- **Infrastructure & Engineering**　RabbitMQ · Docker Compose · GitHub Actions · JUnit · Playwright
- **AI & Agent Exploration**　Spring AI · Ollama · MCP
