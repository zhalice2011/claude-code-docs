# 内置浏览器

TIP

**适用版本**：WorkBuddy Code IDE 5\.0 及以上。

内置浏览器让你在 IDE 中查看网页、检查页面交互，并把具体元素或错误反馈给 AI。看到效果不符合预期时，可以结合页面上下文继续修改代码，不必只靠文字描述「左边第二块」。

本文介绍运行中网页的预览与调试，Markdown、HTML 文件渲染见 [文件预览](./File-Preview)。

## 打开预览

### 让 AI 打开

在**标准模式**下，可以描述目标，让 AI 检查启动方式、启动开发服务，并调用预览工具打开实际地址：

text
```
请启动这个项目的前端开发服务，并在内置浏览器打开实际访问地址。
```
也可以输入 `/preview`，在 `/` 面板的 **Skills** 分组选择「预览前端项目」技能，让 AI 分析并尝试启动服务。这是附加预览技能，不是直接打开网页的命令；是否打开内置浏览器，仍取决于 AI 是否调用预览工具。

**修改代码不等于已经打开预览。** 需要服务正常运行、地址正确，并完成打开预览的操作。计划模式即使能选择 `/preview` 技能，也不能启动服务或调用该预览工具；仅回答模式不提供该技能与工具。两种模式下仍可手动打开网页。小程序工程使用专门的编译预览卡片，见 [小程序预览](./MiniProgram)。

![图片说明](https://download.codebuddy.cn/web/docs/61dfbbd5917c435f14ebcd4c368cffc33cdadb27/docs/static/preview-1.BALqn1_k.png)

### 手动打开

1. 点击 IDE 右上角的浏览器图标，或按 `Option+Cmd+/`（macOS）／`Ctrl+Alt+/`（Windows、Linux）。已有浏览器标签时，会先显示标签选择列表，可以切换已有页面或新建标签。

![图片说明](https://download.codebuddy.cn/web/docs/61dfbbd5917c435f14ebcd4c368cffc33cdadb27/docs/static/preview-2.UfzXcRMh.png)

2. 在地址栏输入网址并按 `Enter`。本地服务可输入 `http://localhost:5173`，请换成实际地址和端口。

![图片说明](https://download.codebuddy.cn/web/docs/61dfbbd5917c435f14ebcd4c368cffc33cdadb27/docs/static/preview-3.DA2A3DJy.png)

3. 输入地址时，下拉候选来自**浏览历史**，不是自动检测正在运行的服务；地址栏也不是搜索引擎，普通关键词不能直接搜索。

打开浏览器不会安装依赖或启动开发服务。服务停止后，浏览器标签仍可能保留，但页面无法正常加载。

## 选中元素，反馈问题

页面加载完成后，点击地址栏右端的「AI 视觉优化」图标，在页面上直接标注：

![图片说明](https://download.codebuddy.cn/web/docs/61dfbbd5917c435f14ebcd4c368cffc33cdadb27/docs/static/preview-4.DmZl1ubG.png)

1. 单击选择元素；按住 `Shift` 点击可增减多选，拖动可框选区域。
2. 在元素旁弹出的标注框中描述问题，可补充参考图，例如：

text
```
这里间距太大，和上面的卡片对齐
```
text
```
这个按钮点击没反应，帮我排查事件绑定
```
3. 默认情况下，点击发送图标（提示「发给 Agent」），或在描述区按 `Enter`，直接提交到对话；`Shift+Enter` 换行。
4. AI 修改后，检查原问题是否解决；不满意可以继续标注调整。

标注提供元素的 DOM 信息、位置与尺寸，通常还附带截图。**截图失败时仍可发送，但不带截图**；页面位置不等于已经定位到源码文件，AI 仍需结合项目查找实现。

### 一次提交多条标注

打开标注框中的「批量编辑」后，`Enter` 变为**加入堆栈**，不会立即发送，可以继续标注其他位置。

![图片说明](https://download.codebuddy.cn/web/docs/61dfbbd5917c435f14ebcd4c368cffc33cdadb27/docs/static/preview-5.DizrXZoC.png)

确认后，点击「发送」统一修改，每次最多保留 20 条。

![图片说明](https://download.codebuddy.cn/web/docs/61dfbbd5917c435f14ebcd4c368cffc33cdadb27/docs/static/preview-6.CttGPjkh.png)

发送失败时检查标注是否仍在堆栈或输入框中，不要误以为已经交给 AI。

![图片说明](https://download.codebuddy.cn/web/docs/61dfbbd5917c435f14ebcd4c368cffc33cdadb27/docs/static/preview-7.BmFLRLlj.png)

## 查看控制台，把错误交给 AI

在地址栏点击「显示控制台」（英文界面为 **Show Console**），或在浏览器中按 `F12`，可打开\*\* DevTools 面板\*\*。页面尚未就绪时，请等待加载完成后重试；关闭面板不会关闭网页。

![图片说明](https://download.codebuddy.cn/web/docs/61dfbbd5917c435f14ebcd4c368cffc33cdadb27/docs/static/preview-8.DgLXin3q.png)

本地 `localhost`／`127.0.0.1` 的 HTTP(S) 页面收集到错误后，会显示「发送错误」及错误数量；远程站点不提供这一按钮，加载失败页也不会叠加显示。

点击按钮只把错误作为 **Web Error 上下文加入聊天输入框**，不是立即发送或自动修复。补充问题说明并发送消息后，AI 才会结合错误排查；服务启动失败等终端错误，需要另行提供。

![图片说明](https://download.codebuddy.cn/web/docs/61dfbbd5917c435f14ebcd4c368cffc33cdadb27/docs/static/preview-9.D3s1F4cM.png)

## 让 AI 检查页面（@Browser）

浏览器自动化开启时，AI 可以使用内置浏览器工具读取页面结构、点击、输入、滚动、截图，以及查看控制台和网络请求。输入框的 `@` 菜单中选择 **Browser**，是明确告诉 AI 本轮要操作页面，**不是调用工具的必需步骤，也不会把页面内容直接附到消息里**。

text
```
@Browser 打开 http://localhost:5173，用测试数据填写注册表单，检查提交后是否跳转首页。不要使用真实个人信息。
```
- 浏览器工具在**标准模式**可用，计划和仅回答模式不提供；即使菜单中能选 Browser，也不代表当前模式可以操作页面。
- 这些工具操作 IDE 的内置浏览器，不会接管本机 Chrome 或其他外部浏览器。工具调用结果在对话中查看；需要手动操作时，先切到对应浏览器标签，避免与 AI 同时输入或点击。
- 自动化可以在后台浏览器标签中执行，标签不必始终在前台；**截图时 IDE 窗口本身需可见**，最小化或隐藏时可能失败。
- 涉及登录、提交表单或修改外部数据时，请明确页面、测试数据与授权范围。已登录页面、截图、日志或网络响应可能包含敏感信息，发送前先确认。

## 与文件预览、小程序预览的区别

- **内置浏览器**：打开网址，查看已经运行的前端应用，检查路由、接口和页面交互；打开浏览器本身不会安装依赖或启动服务。
- **文件预览**：直接渲染 Markdown 或 HTML 文件，不等于启动网站。源码切换、Markdown 大纲、图片与 Mermaid 全屏等操作，见 [文件预览](./File-Preview)。
- **小程序预览**：编译并运行支持的微信小程序工程，不是把小程序当普通网址打开。使用范围与点选修改流程见 [小程序预览](./MiniProgram)。

## 高级：用 CDP 命令排查

常规操作覆盖不到时，可以让 AI 直接向页面发送 CDP 指令：执行 `Runtime.evaluate` 读取页面状态、查询 DOM 节点与计算样式、获取性能指标、采集 CPU profile。

控制台日志和网络请求请用「控制台日志」「网络请求」工具查看；导航与输入也要用浏览器工具完成，CDP 中的 `Page.navigate`、`Page.reload`、`Input.*` 等命令被禁用。

## 常见问题

### 预览页面空白怎么办？

先区分是服务没运行，还是页面加载后报错：

1. 检查开发服务的终端输出，确认实际地址和端口。端口被占用时，服务可能退出或改用其他端口。
2. 打开页面控制台查看错误；也可以把终端报错和页面现象一起交给 AI，例如「这个地址打开后空白，请检查服务是否启动和页面运行错误」。
3. 按项目实际使用的包管理器检查依赖，不要只因为页面空白就反复执行 `npm install`。
4. 修复后刷新或重新打开正确地址，再验证原来的问题是否解决。只重新打开浏览器不会修复代码或启动已停止的服务。

### 看不到 Browser 入口，或选中后没有操作页面？

检查编辑器设置中的 `codingcopilot.browserAutomation`。IDE 默认开启，关闭后 `@` 菜单不显示 Browser，也不提供浏览器自动化工具；已有的 Browser 引用不代表开关仍开启。

再检查当前模式：计划与仅回答模式不提供浏览器操作工具，需要操作时切到标准模式。

### 浏览器图标不见了？

标题栏图标受 `workbench.browser.showInTitleBar` 控制；关闭后仍可尝试用 `Option+Cmd+/`／`Ctrl+Alt+/` 打开或选择浏览器标签。