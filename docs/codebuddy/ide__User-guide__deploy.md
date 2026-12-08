# 部署

连接腾讯云能力，一键交付到目标环境。

WorkBuddy Code 提供多种部署入口，帮助你将项目从开发预览、团队联调逐步交付到线上环境。你可以根据项目交付物形态（静态站点、服务端应用、Serverless 应用等）选择合适的部署方式。所有入口均支持在 WorkBuddy Code 内完成连接、配置与发布流程，减少重复配置成本。

### 快速选择

| 部署方式 | 适合场景 | 核心特点 |
| --- | --- | --- |
| **EdgeOne Pages** | 纯静态网站/前端应用 | 全球 CDN 加速，自动构建 |
| **CloudBase** | 前端 \+ 云开发一体化 | 集成后端能力，环境隔离 |
| **Cloud Studio** | 临时预览/快速演示 | 即时预览，无需域名 |
| **Tencent Lighthouse** | 全栈应用/自定义服务 | 完整服务器控制权 |

### 部署入口

#### EdgeOne Pages

- **适用**：纯静态网站与前端应用
- **用途**：将构建产物发布为可访问的网站（如文档站、官网、前端 SPA）
- **典型场景**：个人博客、企业官网、SPA 单页应用、营销落地页
- **特点**：全球 CDN 边缘节点加速、自动 CI/CD、免费 HTTPS 与自动证书管理

#### CloudBase

- **适用**：前端与云开发一体化项目
- **用途**：以托管与函数化方式部署应用与接口，支持与 CloudBase 数据库/云函数无缝集成
- **典型场景**：需要用户认证与数据库的应用、前后端一体化开发、轻量后端与函数接口
- **特点**：环境隔离（开发/测试/生产）、内置 CDN 加速、安全域名配置

#### Cloud Studio

- **适用**：开发阶段预览与联调
- **用途**：在云端开发环境中运行项目，快速获得可访问的预览地址
- **典型场景**：原型验证、给客户快速展示、内部测试预览、临时分享链接
- **特点**：即时部署、无需域名配置；临时链接，不适合生产环境

#### Tencent Lighthouse

- **适用**：需要完整运行环境的服务部署
- **用途**：将应用交付到轻量云服务器环境，适用于需要系统级依赖或长驻服务的场景
- **典型场景**：后端服务、全栈应用、Next.js SSR（服务端渲染）、自定义服务器配置
- **特点**：完整的云服务器控制权、支持任意后端语言、可运行数据库与 Nginx 等服务

### 选型指引

根据交付物形态选择部署入口：

- 如果你的项目是**纯前端静态资源**（HTML/CSS/JS），推荐使用 **EdgeOne Pages**
- 如果你的项目已集成 **CloudBase 数据库/认证**，或需要前后端一体化能力，推荐使用 **CloudBase**
- 如果你需要**快速展示给他人**，且不需要长期访问，使用 **Cloud Studio** 进行临时预览
- 如果你需要**完整的服务器控制权**，或需要运行非静态的后端服务，选择 **Tencent Lighthouse** 或询问WorkBuddy Code，获取智能建议

![alt text](https://download.codebuddy.cn/web/docs/74682734b36df29a3a5b60cf4f11d8f7d4a8e194/docs/static/Pasted%20image%2020260112214445.COmaxnFm.png)

你也可以根据团队习惯与项目实际情况选择合适的部署方式。

### Cloud Studio

Cloud Studio 提供一键部署能力，可将应用快速发布至云端沙箱环境，生成一个可分享的访问链接，便于团队即时试用与反馈。

#### 部署流程

1. 点击 Cloud Studio 触发 Deploy

![alt text](https://download.codebuddy.cn/web/docs/74682734b36df29a3a5b60cf4f11d8f7d4a8e194/docs/static/Pasted%20image%2020260112195109.CSoNupAo.png)

2. Agent 会先扫描整个代码库，分析项目类型，选择使用 Cloud Studio 沙盒环境进行部署

#### 部署结果

部署成功后，最终生成一个 **可公开访问的临时地址**。

![](https://download.codebuddy.cn/web/docs/74682734b36df29a3a5b60cf4f11d8f7d4a8e194/docs/static/Clipboard_Screenshot_1768219139.D0XH-Qqy.png)

### EdgeOne Pages

EdgeOne Pages 是高效的生产级站点部署平台，能快速构建并发布静态站点和无服务器（Serverless）应用，实现从代码到线上服务的快速交付。

#### 适用场景

- 面向公众的正式网站发布
- 需要稳定、高性能的生产环境
- 需要 CDN 加速的静态站点

部署流程

![](https://download.codebuddy.cn/web/docs/74682734b36df29a3a5b60cf4f11d8f7d4a8e194/docs/static/Pasted%20image%2020260112200314.B_OGRUw1.png)

![](https://download.codebuddy.cn/web/docs/74682734b36df29a3a5b60cf4f11d8f7d4a8e194/docs/static/Pasted%20image%2020260112200334.DJjl4liZ.png)

![](https://download.codebuddy.cn/web/docs/74682734b36df29a3a5b60cf4f11d8f7d4a8e194/docs/static/Pasted%20image%2020260112200423.Du6SdFcP.png)![](https://download.codebuddy.cn/web/docs/74682734b36df29a3a5b60cf4f11d8f7d4a8e194/docs/static/Pasted%20image%2020260112200451.DseYtYTe.png)

### 常见问题

#### 部署失败怎么办？

请检查以下几点：

- 项目代码是否有语法错误
- 依赖是否正确安装
- 查看部署日志中的错误信息

#### 临时地址的有效期是多久？

Cloud Studio 生成的临时地址有一定的有效期限制，如需长期使用，建议使用 EdgeOne Pages 进行正式部署。

#### 如何更新已部署的应用？

修改代码后，重新触发部署即可自动更新。