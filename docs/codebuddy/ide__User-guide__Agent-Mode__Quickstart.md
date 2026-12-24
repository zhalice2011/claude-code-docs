# 快速开始

工作台（Agents Window）是 WorkBuddy Code IDE 中用于 AI 编程的独立窗口。你可以接续 IDE 中的会话，并行推进多个项目的开发任务。审查代码、运行测试和提交改动都能在工作台内完成。

## 从 IDE 打开工作台

[安装并打开 WorkBuddy Code IDE](./../../Getting-Started/Installation) 后，任选一种方式打开工作台。

① 在编辑器右上角点击**工作台**。如果你正在 IDE 中与智能体对话，工作台会打开同一会话。对话记录和执行进度在两端双向同步。

② 在 IDE 首页底部点击**进入工作台**。无需先打开项目，新建任务时再选择工作空间即可。

![IDE 首页的两个入口，① 右上角的工作台，② 底部的进入工作台](https://download.codebuddy.cn/web/docs/61dfbbd5917c435f14ebcd4c368cffc33cdadb27/docs/static/quickstart-2.DhzVI-hX.png)

如果你的 IDE 首页是双栏布局，点击右侧「工作台」下方的**开始工作**。

如果出现登录页，点击**登录**并按提示完成登录。使用 AI 模型时请保持网络连接。

![工作台登录页中的登录按钮](https://download.codebuddy.cn/web/docs/61dfbbd5917c435f14ebcd4c368cffc33cdadb27/docs/static/quickstart-3.BdvIt7GL.png)

## 发起第一个任务

1. 在工作台左侧点击**新建任务**。如果已打开新建任务页，跳到下一步。
2. 点击输入框下方的**选择工作空间**，选择本机项目或通过 Remote\-SSH 连接的远程项目。如果项目使用 Git，发送前确认要修改的分支。
3. 在输入框中说明要改什么、修改范围和验收标准。输入 `@` 可以引用项目文件。
4. 按 `Enter` 或点击发送按钮。智能体开始执行后，你可以在会话区查看进度、确认操作或补充要求。

![工作台新建任务页，输入框下方可选择工作空间](https://download.codebuddy.cn/web/docs/61dfbbd5917c435f14ebcd4c368cffc33cdadb27/docs/static/quickstart-4.BdPDIHg9.png)

## 跟进任务并验证结果

- 在[侧边栏](./Task-Management)按工作空间或状态查看任务，用颜色标记相关任务。切换任务时，其他任务会继续执行。
- 在[会话区](./Conversation)查看智能体的执行步骤和回复。需要回到 IDE 继续编码时，点击右上角的**编辑器**，就能接着当前会话工作。
- 在右侧[详情面板](./Results)中对照代码变更和页面预览，打开终端运行测试。如果结果不符合预期，可以把报错或截图发回当前会话，让智能体继续修改。