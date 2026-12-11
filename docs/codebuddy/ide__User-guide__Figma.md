# 从 Figma 导入设计稿

## 功能概述

WorkBuddy Code IDE 提供强大的设计到代码转换功能，通过内置集成的 **Figma2Code** 功能，您可以直接从 Figma 设计稿生成高质量的生产代码。本功能支持精确的设计还原，大幅提升开发效率。

## 使用前提

⚠️ **重要提示**：使用此功能需要满足以下条件：

- **Figma 账户权限**：您需要拥有 Figma 设计文件的编辑或开发权限
- **文件访问权限**：确保您有权访问要导入的 Figma 设计文件
- **团队协作权限**：如果是团队项目，需要获得相应的协作权限

如果您没有相关权限，请联系设计文件的所有者或团队管理员获取访问授权。导入需要 Figma 插件 API 可用，打开设计文件后请确认能够使用 Dev Mode（开发模式）。

> 本文介绍 WorkBuddy Code IDE 的内置导入能力。入口是否显示取决于当前版本是否开放该能力；VS Code、JetBrains 等插件形态不提供此入口。

## 操作步骤

### 1\. 打开 Figma 导入入口

在对话输入框中输入 `@`，选择「添加 Figma 文件」（英文界面为 **Add from Figma**）。也可以点击输入框左下角的 `+`，选择「添加上下文」，再选择「添加 Figma 文件」。

Figma 官网会在 IDE 内置浏览器中打开，不再通过输入框上独立的 Figma 按钮进入。

![@ 菜单中的「添加 Figma 文件」](https://download.codebuddy.cn/web/docs/99630eb57ebbdf6f3eab6aa18deb5f6236bd8dee/docs/static/add_from_figma_1.0OG7pn1W.png)

### 2\. 登录 Figma

内置浏览器打开 Figma 页面时，会弹出「Figma2Code 使用指南」，概括了后续流程：登录 Figma 账户（需要编辑权限或开发模式）、选择要开发的设计文件、点击「添加到对话」、描述要开发的内容。点击「立即尝试」或右上角的关闭按钮即可关闭弹窗，继续操作。同一个浏览器标签只弹出一次，累计最多显示 3 次。

在内置浏览器打开的 Figma 页面中，使用您的 Figma 账户登录；已经登录时可直接继续。这里是登录 Figma 网站，不需要先在 WorkBuddy Code 的集成管理中完成额外授权。

![Figma 登录](https://download.codebuddy.cn/web/docs/99630eb57ebbdf6f3eab6aa18deb5f6236bd8dee/docs/static/add_from_figma_2.B3IMsLX4.png)

### 3\. 查看设计文件

登录后，在 Figma 的文件列表或工作区中找到您有权访问的设计文件。

![Figma 文件列表](https://download.codebuddy.cn/web/docs/99630eb57ebbdf6f3eab6aa18deb5f6236bd8dee/docs/static/add_from_figma_3.DdBk_dbv.png)

### 4\. 打开设计文件

点击需要的设计文件，进入设计编辑界面，并确认该文件的 Dev Mode（开发模式）可用。

![打开设计文件](https://download.codebuddy.cn/web/docs/99630eb57ebbdf6f3eab6aa18deb5f6236bd8dee/docs/static/add_from_figma_4.D7nBHnh0.png)

### 5\. 选择设计组件并添加到对话

1. 在 Figma 的 Layers 面板或画布中，选中需要转换的组件或设计区域。
2. 点击 **IDE 内置浏览器地址栏右侧**的「添加到对话」（英文界面为 **Add to Conversation**）按钮。它是 IDE 提供的按钮，不是 Figma 页面内的按钮。
3. 所选设计会作为 Figma 上下文加入对话输入框，等待您发送。

如果按钮呈灰色，先检查文件访问权限和 Dev Mode 是否可用；提示 Figma API 不可用时，可点击该图标按 Dev Mode 重新加载页面，再选择组件。

![选择设计组件](https://download.codebuddy.cn/web/docs/99630eb57ebbdf6f3eab6aa18deb5f6236bd8dee/docs/static/add_from_figma_5.DXGQyWK_.png)

### 6\. 发送需求，开始代码生成

导入成功后，输入框会显示 Figma 设计上下文标签。**导入不会自动发送消息，也不会自动开始代码生成。**

在输入框中补充要开发的功能、技术栈和设计还原要求，确认选中的设计后发送，AI 会结合设计稿与您的需求生成代码。只有 Figma 上下文、没有文字时也可以直接发送，但建议补充需求以减少歧义。

![开始代码生成](https://download.codebuddy.cn/web/docs/99630eb57ebbdf6f3eab6aa18deb5f6236bd8dee/docs/static/add_from_figma_6.DwJbSSjF.png)

### 7\. 预览生成结果

代码生成完成后，您可以在内置浏览器中预览效果（见 [预览](./preview)）。

## 使用技巧

- **精确选择**：在 Figma 中选择组件时，建议选择完整的设计模块以获得更好的转换效果
- **描述需求**：在代码生成时，详细描述功能需求和技术栈偏好，AI 将生成更符合预期的代码
- **迭代优化**：可以基于生成的代码继续与 AI 对话，进行功能完善和样式调整

通过 Figma 集成功能，设计师和开发者可以无缝协作，快速将设计理念转化为可运行的代码。