# WorkBuddy Code 接入微信机器人指南

本指南将帮助您通过「微信机器人」能力，将 WorkBuddy Code 接入微信。绑定后，您可以直接在微信中向电脑上的 WorkBuddy Code 发送任务，并接收执行结果。

## 前提条件

在开始之前，请确保您已满足以下条件：

- 已在电脑上安装并登录**WorkBuddy Code IDE**
- 手机上已登录一个可正常使用的**微信 \>\= 8\.0\.70**

提示

微信机器人接入无需填写 App ID、App Secret 等开发凭证，只需扫码即可完成绑定。

## 配置微信机器人

### 打开微信机器人设置

1. 点击**WorkBuddy Code IDE**右上角的**工作台**，进入 WorkBuddy Code 工作台界面。

![图片说明](https://download.codebuddy.cn/web/docs/c7963699f7c50ec6a7f14d8e57f66675e623dcde/docs/static/weixinbot-guide-1.DZxTrf7M.png)

2. 在左侧 Buddy 栏点击齿轮图标，进入设置页面。

![图片说明](https://download.codebuddy.cn/web/docs/c7963699f7c50ec6a7f14d8e57f66675e623dcde/docs/static/weixinbot-guide-3.CDhLH7PG.png)

3. 在列表中找到「微信机器人」，点击右侧的「配置」按钮。

![图片说明](https://download.codebuddy.cn/web/docs/c7963699f7c50ec6a7f14d8e57f66675e623dcde/docs/static/weixinbot-guide-4.fA13Jw9m.png)

### 等待二维码生成

点击「配置」后，按钮会短暂显示为「绑定中...」，WorkBuddy Code 正在生成用于绑定的二维码。

### 使用微信扫描二维码

二维码生成后会直接显示在卡片下方。打开手机微信，扫描该二维码即可完成绑定。

![图片说明](https://download.codebuddy.cn/web/docs/c7963699f7c50ec6a7f14d8e57f66675e623dcde/docs/static/weixinbot-guide-5.gkmbvBWm.png)

注意

二维码有时效限制。如果二维码过期或扫码失败，请重新生成新的二维码。

### 确认绑定成功

扫码完成后，卡片状态会变为「已连接」。如果后续需要更换账号，可以点击「断开」后重新绑定。

![图片说明](https://download.codebuddy.cn/web/docs/c7963699f7c50ec6a7f14d8e57f66675e623dcde/docs/static/weixinbot-guide-6.CT31bUTq.png)

## 开始使用

绑定完成后，您就可以直接在微信里和 WorkBuddy Code 对话，例如：

- 帮我总结今天桌面上最新的会议记录
- 帮我检查这个项目最近改过的接口有没有明显问题
- 帮我生成一个登录页原型

WorkBuddy Code 会在电脑上自动执行任务，并把执行过程和最终结果同步回微信聊天窗口。

TIP

- 如果您已经能在微信里收到 WorkBuddy Code 的执行结果，说明「微信机器人」接入已完成。
- 首次使用,请先在工作台的 Buddy 中发起一次对话后再在微信中开始聊天。
- 当微信消息到达时，WorkBuddy Code 会自动切换到 Buddy 标签页并加载对应的会话，无需手动切换。
## 常见问题

**Q：页面一直停留在绑定中怎么办？**

1. 确认电脑上的 WorkBuddy Code 正在运行，且网络连接正常
2. 关闭当前配置窗口后，重新进入「微信机器人」配置页面
3. 如果问题仍然存在，重启 WorkBuddy Code 后重新绑定

**Q：扫码后没有显示已绑定怎么办？**

1. 确认扫码使用的是您希望绑定的微信账号
2. 等待几秒钟让绑定状态同步
3. 如果二维码已经失效，请生成新的二维码后再次扫码

**Q：微信里发消息没有响应怎么办？**

1. 确认电脑上的 WorkBuddy Code 仍在运行，且「微信机器人」服务未关闭
2. 返回「微信机器人」配置页面，检查卡片状态是否为「已连接」
3. 如有必要，可先解绑后重新扫码绑定