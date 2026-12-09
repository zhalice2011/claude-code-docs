# 配置集成

集成是 WorkBuddy Code 预先接好的后端与部署服务。连接后，AI 可以直接为你创建数据库表、配置认证、部署应用，无需手动配置 SDK 和密钥。

## 功能特性

- **开箱即用**：无需手动配置数据库、认证等后端服务。
- **多平台支持**：后端服务支持 Supabase、腾讯云 CloudBase；部署支持 Cloud Studio、EdgeOne、Lighthouse 等。
- **授权即用**：通过简单的授权流程完成接入，AI 在需要时直接调用。

| 集成 | 用途 |
| --- | --- |
| Tencent CloudBase | 腾讯云一体化后端服务：数据库、云函数、云存储、登录认证，也适合全栈应用部署 |
| Supabase | 需要 PostgreSQL 高级功能的项目 |
| Cloud Studio | 快速部署到远程环境，获得可分享的预览地址，无需登录 |
| EdgeOne | 部署静态站点、全栈与云函数应用，返回线上访问地址 |
| Lighthouse | 需要完整服务器实例的项目 |

可用的集成以 IDE 中实际显示为准，可能随版本与账号类型变化。部署相关的选型见 [部署](./deploy)。

## 打开集成

- 在输入框的 `@` 菜单中选择集成，查看各集成的连接状态并发起连接。
- 也可以打开 WorkBuddy Code 设置，切换到「集成」页统一管理。
- 不确定用哪个时，直接告诉 AI 你的需求（如「这个项目需要用户登录和数据库」），AI 会推荐合适的集成并引导你连接。

## Supabase

Supabase 是一个开源的后端服务平台，主要提供：

| 服务类型 | 说明 |
| --- | --- |
| **数据库** | 托管的 PostgreSQL 数据库 |
| **身份验证** | 应用的用户登录与用户管理 |
| **边缘函数** | 处理 API 需求，可与 Stripe 等第三方服务通信 |

### 连接 Supabase

1. 在集成入口中找到 **Supabase**，点击连接。

![连接 Supabase](https://download.codebuddy.cn/web/docs/588608e8df519fd780d384beffd673bc9e136952/docs/static/config-integration-connect-supabase.DiQaKvk-.png)
2. 在浏览器中登录或注册 Supabase 账号，完成授权。

![登录 Supabase](https://download.codebuddy.cn/web/docs/588608e8df519fd780d384beffd673bc9e136952/docs/static/Pasted%20image%2020260112204630.4gkNjt-Z.png)
3. 选择要使用的组织与项目，完成连接。

![选择项目](https://download.codebuddy.cn/web/docs/588608e8df519fd780d384beffd673bc9e136952/docs/static/Pasted%20image%2020260112204855.CJ8f6lOY.png)

连接后：

- 选择的项目按工作区记住，重启 IDE 后在授权仍有效时自动恢复连接。
- AI 只能操作当前绑定的项目（查看表结构、执行 SQL、执行迁移、查看日志、查询文档等），不会跨项目操作。
- Supabase 能力只在标准模式中可用，计划与仅回答模式下不会调用。
- 如果你在 MCP 中自己配置了名为 `supabase` 的服务器，集成连接期间它会暂时隐藏，断开集成后恢复。

### 断开 Supabase

1. 打开 WorkBuddy Code 设置，切换到「集成」页。

![集成页](https://download.codebuddy.cn/web/docs/588608e8df519fd780d384beffd673bc9e136952/docs/static/config-integration-disconnect-tcb-2.BAlJ66KY.png)
2. 在 Supabase 项目右侧点击「禁用」。

![禁用 Supabase](https://download.codebuddy.cn/web/docs/588608e8df519fd780d384beffd673bc9e136952/docs/static/config-integration-disconnect-supabase-3.Dz2KlVie.png)

## Tencent CloudBase

Tencent CloudBase（简称 TCB）是腾讯云的云原生一体化开发平台，主要提供：

| 服务类型 | 说明 |
| --- | --- |
| **登录认证** | 用户身份管理和访问控制 |
| **数据库** | 基于 Serverless 架构、开通即用的数据管理服务 |
| **云函数** | 无需管理服务器即可运行后端代码 |
| **云存储** | 存储图片、文档、音视频等文件 |

### 连接 CloudBase

1. 在集成入口中找到 **Tencent CloudBase**，点击连接。

![连接 CloudBase](https://download.codebuddy.cn/web/docs/588608e8df519fd780d384beffd673bc9e136952/docs/static/config-integration-tcb-1.UBi5X3TM.png)
2. 登录腾讯云账号并完成授权。

| 登录授权 | 选择环境 |
| --- | --- |
| 登录授权 | 选择环境 |
3. 连接成功后，在对话中描述需求即可，例如「用 CloudBase 为这个应用添加用户注册登录」。

![使用 CloudBase](https://download.codebuddy.cn/web/docs/588608e8df519fd780d384beffd673bc9e136952/docs/static/config-integration-use-tcb-1.DlQ-D54I.png)

![CloudBase](https://download.codebuddy.cn/web/docs/588608e8df519fd780d384beffd673bc9e136952/docs/static/cloudbase.DjnO-MXB.png)

### 断开 CloudBase

在 WorkBuddy Code 设置的「集成」页中，点击 CloudBase 右侧的「禁用」。

![断开 CloudBase](https://download.codebuddy.cn/web/docs/588608e8df519fd780d384beffd673bc9e136952/docs/static/config-integration-disconnect-tcb-3.Dr-47v8x.png)

## 集成与 MCP 的关系

集成本质上是预先配置好、带授权流程的 MCP 服务。需要接入集成列表之外的工具时，可以自行配置 [MCP](./MCP)。

## 常见问题

### 连接失败怎么办？

- 确认网络连接正常。
- 确认对应平台的账号已登录，并完成了授权步骤。
- 授权过期后，重新点击连接完成授权。

### 如何切换后端服务？

在「集成」页断开当前服务，再连接其他服务即可。

### 为什么 AI 没有使用已连接的集成？

部分集成只在标准模式中可用。确认当前是标准模式，并在需求中说明要使用哪个服务。