# 常见问题

## 日志问题

#### Q: 如何查看本地日志？

MAC：打开 WorkBuddy Code IDE，点击顶部帮助 \-\-\-\> 打开日志文件夹，找到对应的日志 （.zip） 包

![alt text](https://download.codebuddy.cn/web/docs/c7963699f7c50ec6a7f14d8e57f66675e623dcde/docs/static/%E6%9F%A5%E8%AF%A2%E6%97%A5%E5%BF%97.946D9IBc.png)

Windows：

- 打开 WorkBuddy Code IDE，点击顶部帮助 \-\-\-\> 打开日志文件夹，找到对应的日志 （.zip） 包
- 手动查询路径：`C:\Users\<你的用户名>\AppData\Roaming\CodeBuddy\logs`（将\<你的用户名\>替换为 Windows 系统用户名）

通过「帮助 → 打开日志文件夹」打包的日志，已包含任务执行与安全沙箱的相关日志，反馈问题时直接提供该日志包即可。

## 账户相关问题

#### Q: 购买旗舰版后登录提示Credits余额不足

1. 检查账户是否已购买旗舰版
2. 检查账户是否还有余额，[点击跳转企业后台查询](https://copilot.tencent.com/admin/overview)。
3. 检查是否登录到正确的账号

退出当前账号，通过 `手机号` 重新登录到旗舰版账号

![alt text](https://download.codebuddy.cn/web/docs/c7963699f7c50ec6a7f14d8e57f66675e623dcde/docs/static/%E9%80%80%E5%87%BA%E7%99%BB%E5%BD%95.cvlSimDS.png)![alt text](https://download.codebuddy.cn/web/docs/c7963699f7c50ec6a7f14d8e57f66675e623dcde/docs/static/%E6%89%8B%E6%9C%BA%E5%8F%B7%E7%99%BB%E5%BD%95.C-rd4__z.png)

#### Q: 使用自定义模型后WorkBuddy Code账户仍有Credits消耗

在使用联网搜索时，WorkBuddy Code默认选择内置的最低价模型对搜索结果进行汇总，这一过程对Credits有少量消耗。

## 远程开发（ SSH 常见问题）

#### Q: 无法连接

**远程SSH插件请求/登录报错**

需测试下本地IDE是否正常登录, 如果是远程服务器上的请求问题,要确认远程服务器的外网是否可访问, 如使用`ping+网址`来判断

![alt text](https://download.codebuddy.cn/web/docs/c7963699f7c50ec6a7f14d8e57f66675e623dcde/docs/static/%E7%99%BB%E5%BD%95%E6%8A%A5%E9%94%99.DOnLrBSE.png)

如果无法登录，排查如下：

1. 打开 WorkBuddy Code IDE 设置 `Ctrl/Cmd+,`
2. 搜索 codebuddy.remote.SSH.enableDynamicForwarding
3. 取消勾选这个选项(设置为 false)
4. 重新连接 SSH

![alt text](https://download.codebuddy.cn/web/docs/c7963699f7c50ec6a7f14d8e57f66675e623dcde/docs/static/%E7%B3%BB%E7%BB%9F%E8%AE%BE%E7%BD%AE.CzJmv-n4.png)

**打开容器报错**

原因是 WorkBuddy Code 上使用的 Vscode 的 `Remotessh` 和 `dev-container` 插件, 报错是 Vscode 的插件报错。 使用 WorkBuddy Code IDE 不需要额外安装 Vscode 官方的 `Remotessh` 和 `dev-container` 插件, IDE 内置了这两个插件，需要卸载掉 Vscode 的插件使用内置插件连接即可。

![alt text](https://download.codebuddy.cn/web/docs/c7963699f7c50ec6a7f14d8e57f66675e623dcde/docs/static/%E5%AE%B9%E5%99%A8%E6%8A%A5%E9%94%99.BmKlx2zC.png)

## 网络检查

#### Q: 腾讯云上的机器，没开公网可以使用 WorkBuddy Code 吗？

可以，WorkBuddy Code 主域名已支持腾讯云国内站资源内网访问。

只需在「首选项 → 设置」中将 `Codingcopilot: Endpoint` 地址配置为 `copilot.internal.tencentbuddy.com` 即可，无需开通外网。

#### Q: 代理检测显示“失败/警告”（如 `connect ECONNREFUSED`）怎么办？

- **可能原因**

	- 已开启代理模式，但代理服务未启动、端口不可达或地址填写错误。
	- 代理协议不兼容（建议优先使用 `HTTP` 代理）。
	- 本机安全软件或公司网络策略拦截了代理端口。
- **排查指引**

	1. 打开 IDE 设置，检查代理项（`http.proxy`、`codingcopilot.httpProxySettings`、`codingcopilot.httpProxyURL`）是否配置正确。
	2. 在终端验证代理可用性：
		- 国内版：`curl -x http://127.0.0.1:8004 -v https://copilot.tencent.com`
		- 国际版：`curl -x http://127.0.0.1:8004 -v https://www.codebuddy.ai`。
	3. 若代理验证失败，先修复代理服务（启动进程、校对端口/协议）；无需代理时可临时关闭后重试。

#### Q: Hosts 解析显示“警告/异常”怎么排查？

- **可能原因**

	- `hosts` 文件存在旧映射，导致域名被解析到错误 IP。
	- DNS 服务异常，无法正确解析目标域名。
	- VPN/系统代理影响了本地解析路径。
- **排查指引**

	1. 检查 `hosts` 文件是否包含目标域名映射：
		- macOS/Linux：`/etc/hosts`
		- Windows：`C:\Windows\System32\drivers\etc\hosts`
	2. 对比解析结果：
		- 国内版：`nslookup copilot.tencent.com` 或 `dig copilot.tencent.com`
		- 国际版：`nslookup www.codebuddy.ai` 或 `dig www.codebuddy.ai`。
	3. 删除错误映射并刷新 DNS 缓存后，重新执行网络检测。

#### Q: 服务连通性显示“失败”（`HTTP 失败`）怎么办？

- **可能原因**

	- 服务端点可解析，但 HTTP 请求被拦截、超时或握手失败。
	- 证书链、公司网关或代理鉴权导致请求失败。
	- 短时网络波动引发偶发失败。
- **排查指引**

	1. 在终端验证服务可达：
		- 国内版：`curl -v https://copilot.tencent.com`
		- 国际版：`curl -v https://www.codebuddy.ai`。
	2. 再执行超时验证：
		- 国内版：`timeout 30s curl -v https://copilot.tencent.com`
		- 国际版：`timeout 30s curl -v https://www.codebuddy.ai`。
	3. 若失败，重点检查错误关键词（如 `timeout`、`certificate`、`proxy`、`connection refused`），按对应方向继续排查。

#### Q: TCP 连接延迟显示“失败/警告”怎么处理？

- **可能原因**

	- 到目标主机 `443` 端口的直连被防火墙或企业网络策略阻断。
	- 网络质量差导致连接超时。
	- 代理场景下可能出现“直连失败但代理可用”。
- **排查指引**

	1. 先测试 TCP 连通性（macOS/Linux）：
		- 国内版：`nc -vz copilot.tencent.com 443`
		- 国际版：`nc -vz www.codebuddy.ai 443`。
	2. 若不可达，检查本机与公司网络出站规则是否放通 `443`。
	3. 若代理已启用且业务正常，可结合 `Proxy Detection` 结果综合判断。

#### Q: 丢包率显示异常（高丢包或 100% 丢包）怎么办？

- **可能原因**

	- 当前链路质量差，存在真实丢包。
	- 目标或中间设备禁用了 ICMP（Ping），导致看起来“全丢包”。
	- 本机环境不支持 `ping` 或结果无法解析。
- **排查指引**

	1. 先看检测结果中的 `Sent/Received` 是否持续异常，而非单次抖动。
	2. 终端补充验证：
		- 国内版：`ping -c 18 copilot.tencent.com`（Windows：`ping -n 18 copilot.tencent.com`）
		- 国际版：`ping -c 18 www.codebuddy.ai`（Windows：`ping -n 18 www.codebuddy.ai`）。
	3. 若业务访问正常但 ICMP 全丢包，优先判断为 ICMP 受限，并结合 `Service Connectivity` 与 `TCP` 结果综合判断。

#### Q: 常见错误码和网络检查项如何对应？

- **可能原因**

	- `3002/3003` 多与链路连通性相关。
	- `3005` 多与短时波动或请求超时相关。
	- `10001` 多与代理配置不当相关。
- **排查指引**

	1. `3002/3003`：优先查看“`TCP 连接延迟`”与“`服务连通性`”两项检查结果。
	2. `3005`：先重试；频繁出现时重点查看“`丢包率`”与“`服务连通性`”，并确认输入是否超出上下文窗口（约 `200K`）。
	3. `10001`：检查代理协议与地址，建议优先使用 `HTTP` 代理。

## Figma 使用

#### Q: Figma 无法添加到对话中？

需要申请 Figma 编辑和开发权限，因为 Figma 查看权限默认不开放 `Api`

开发侧可只开通开发权限，需要先切普通模式再切换到开发模式（ Figma 网页若切换不成功，需手动切换一次）

## 插件相关

#### Q: 安装问题

一般是因为本地之前装过错误版本的插件或者有插件迁移导致，以下两个方案选一个执行：

方案一：

1. 卸载插件；
2. 清空 `cache vsix：help > open Logs Folder > 回退到上一级目录 > cachedVSIXs` 的文件夹；

（`~/Library/Application\ Support/CodeBuddy\ CN/CachedExtensionVSIXs`）

清空本地插件，删除 `.codebuddycn/extensions/${插件id}`

3. 重新去插件商店安装；

方案二：

卸载插件，查询一下 `Vscode 1.100.0` 对应的插件版本，安装指定版本插件

![alt text](https://download.codebuddy.cn/web/docs/c7963699f7c50ec6a7f14d8e57f66675e623dcde/docs/static/%E6%8F%92%E4%BB%B6%E5%AE%89%E8%A3%851.Dkpa-rJS.png)

![alt text](https://download.codebuddy.cn/web/docs/c7963699f7c50ec6a7f14d8e57f66675e623dcde/docs/static/%E6%8F%92%E4%BB%B6%E5%AE%89%E8%A3%852.BIFBycWN.png)

#### Q: Python 没有语法高亮, 无法跳转定义

`Pylance` 校验了微软自己的签名，第三方会有运行不起来的问题"

1. 卸载 `Pylance`
2. 安装 `BasedPyright``BasedPyright` 默认的检查比较严格，觉得多余可以在设置的这个位置改成 `standard`：

`basedpyright.analysis.typeCheckingMode`

![alt text](https://download.codebuddy.cn/web/docs/c7963699f7c50ec6a7f14d8e57f66675e623dcde/docs/static/%E9%AB%98%E4%BA%AE1.ETnHlYnN.png)

![alt text](https://download.codebuddy.cn/web/docs/c7963699f7c50ec6a7f14d8e57f66675e623dcde/docs/static/%E9%AB%98%E4%BA%AE2.DW-twDrY.png)

#### Q: C/C\+\+ 无法跳转/高亮

1. `C/C++` 微软官方的插件在 WorkBuddy Code IDE 上会有限制, WorkBuddy Code IDE 建议安装 `clangd` 作为 `c/c++`的 `lsp` (语法高亮和跳转) , 建议安装 `clangd` 插件进行代码跳转和高亮

> 注意: 同时要卸载掉  `C/C++` 插件, 否则会有冲突

2 如果个别还有问题,确认下项目跟目录是否存在 compile\_commands.json文件, 使用如下命令生成:

```
 cmake -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON

```
## 终端

#### Q: 无法打开终端

操作方法如下：点击顶部WorkBuddy Code IDE ，查看首选项，选择设置。

![alt text](https://download.codebuddy.cn/web/docs/c7963699f7c50ec6a7f14d8e57f66675e623dcde/docs/static/%E6%89%93%E5%BC%80%E7%BB%88%E7%AB%AF%E8%AE%BE%E7%BD%AE.BvVwhlVf.png)

在设置中所搜 `Shell`，开启 `Terminal › Integrated › Shell Integration: Decorations` 为 `Enabled`

![alt text](https://download.codebuddy.cn/web/docs/c7963699f7c50ec6a7f14d8e57f66675e623dcde/docs/static/shell%E8%AE%BE%E7%BD%AE.DhhTzeYh.png)

#### Q: 终端无法复用

**MAC**

`zsh` 安装了有慢速组件或者主题会导致获取 `Terminal` 状态失败

- 对 `zsh` 没有诉求的用户，可以考虑更换 `bash` 主题

![alt text](https://download.codebuddy.cn/web/docs/c7963699f7c50ec6a7f14d8e57f66675e623dcde/docs/static/bash%E4%B8%BB%E9%A2%981.DaI8nv5X.png)

![alt text](https://download.codebuddy.cn/web/docs/c7963699f7c50ec6a7f14d8e57f66675e623dcde/docs/static/bash%E4%B8%BB%E9%A2%982.B47AyiC5.png)

- 对 `zsh` 有诉求的用户，可以排查下 `~/.zshrc` 有没有配置类似的主题

![alt text](https://download.codebuddy.cn/web/docs/c7963699f7c50ec6a7f14d8e57f66675e623dcde/docs/static/zshrc%E4%B8%BB%E9%A2%98%20.BtPnwX4D.png)

## 安全中心与命令执行

#### Q: 升级后命令执行失败，提示没有权限或被安全沙箱限制？

5\.0 默认开启安全沙箱，AI 执行的命令在沙箱中运行，需要访问沙箱外资源的命令可能因此失败。

1. 先查看提示中命中的规则，确认是否被「命令安全」中的命令规则或程序黑名单拦截，按需调整。
2. 确认是沙箱限制导致时，可以在 IDE 设置「安全中心 → 沙箱安全」中关闭沙箱（macOS、Linux 上较常见）。关闭前会二次确认；关闭后，默认权限下高危命令审批、删除文件确认等基础安全机制仍然保留。
3. 仍无法解决时，请在设置「帮助与反馈」中反馈问题，并附上本地日志（获取方式见本页「日志问题」）。

#### Q: 命令执行时总是弹出确认卡片，如何配置白名单或黑名单？

先看确认卡片说明的是命令、文件还是网络访问，以及命中了哪条规则。点击卡片上的齿轮，可以直接跳到安全中心中对应的规则。然后在 IDE 设置「安全中心」中按类型配置：

| 被拦截的对象 | 配置位置 | 做法 |
| --- | --- | --- |
| 命令 | 命令安全 → 命令规则 | 按命令前缀添加「放行」规则（白名单），例如 `git push`；需要每次确认的设为「询问」 |
| 不允许运行的程序 | 命令安全 → 程序黑名单 | 填写程序名（黑名单），例如 `rm`；只填名称，不带路径和参数 |
| 文件 | 文件安全 | 按路径分别设置读取、修改、删除的动作 |

规则自上而下匹配，第一条命中的规则生效，修改后从 AI 的下一轮执行开始生效。详见 [安全中心](./../User-guide/Security-Center)。

#### Q: 升级后访问内部网络地址直接失败或弹出确认，如何放行？

5\.0 中 AI 访问网络时受安全中心的网络规则约束。在 IDE 设置「安全中心 → 网络安全」中调整：

- **网络规则**：为需要访问的域名添加「放行」规则，支持 `example.com`、`*.example.com`、IP 地址等写法。
- **HTTP 请求拦截**：访问未加密的 HTTP 地址时，分别为「HTTP 远程链接」和「HTTP 本地链接（localhost）」选择放行、询问或拒绝。不需要确认时可改为「放行」。

## MCP

#### Q: MCP使用

需要在 `Craft` 模式下使用,`Ask` 模式不能修改文件，所以禁用了 `Mcp`，因为 `Mcp` 可能会修改文件

#### Q: MCP连接不上

将配置文件内名称有空格的位置删除

![alt text](https://download.codebuddy.cn/web/docs/c7963699f7c50ec6a7f14d8e57f66675e623dcde/docs/static/MCP%E9%93%BE%E6%8E%A5.m-20yMV4.png)

#### Q: 服务器一直连接失败？

1. 查看错误日志，确认命令能在终端中正常运行（例如 `npx`、`python` 是否已安装、版本是否满足）。
2. 检查 JSON 格式和字段是否正确，环境变量是否填写。
3. 修改后点击服务器卡片上的「重新连接」图标。

#### Q: 项目中的 MCP 服务器没有启动？

确认工作区已受信任，并在「我的 MCP」中批准该服务器。

#### Q: 提示工具数量超出上限？

停用不需要的服务器或单个工具，减少同时提供给 AI 的工具数量。

## 对话与输入

#### Q: 内联对话无法唤起？

- 检查快捷键是否与其他功能冲突。
- 尝试重启 IDE。

#### Q: 生成的代码不符合预期？

- 尝试提供更详细的需求描述。
- 可以多次尝试，选择最佳结果。

#### Q: 如何撤销已接受的代码？

使用 IDE 的撤销功能（`Ctrl + Z` / `Cmd + Z`）即可撤销已接受的代码修改。

#### Q: 新建的命令没有出现在 `/` 面板？

1. 确认文件位于 `.codebuddy/commands/` 或 `~/.codebuddy/commands/`、扩展名为 `.md`，frontmatter 为合法 YAML。
2. 新建对话后再试。

#### Q: 命令里的 `!` 命令没有执行？

这是 WorkBuddy Code CLI 的能力，需在命令的 `allowed-tools` 中放行对应的 `Bash` 命令，否则不执行。

#### Q: 对话中的执行过程默认折叠，如何展开？

在 IDE 设置「对话与任务 → 消息展示」中修改「折叠执行过程」。默认为「回答完成后折叠」，还可以选择「完全不折叠」「过程折叠」或「简洁」。

#### Q: 输入框的极光边框等效果在哪里开关？

极光边框位于 IDE 设置「通用偏好 → 实验功能」中。其他对话相关的展示选项，可以在「通用偏好」或「对话与任务」页中查找。

## 上下文

#### Q: 为什么上下文窗口默认是较小的档位？

支持多档上下文窗口的模型，默认使用该模型配置的默认档位；未配置默认档位时使用最小档。

需要更大的上下文时，在输入框的模型下拉中把鼠标悬停在模型上，在弹出的卡片中切换「上下文」档位。手动选择的档位会被记住，之后新建的对话会沿用。

大多数任务使用 300K 左右的上下文已经足够。上下文越大，消耗的 Credits 越多；受模型注意力影响，部分模型在上下文过长时效果也可能下降。

#### Q: 没有 Max 开关了，上下文如何压缩？

5\.0 不再提供 Max 开关，改为按模型选择上下文窗口档位（见上一问）。上下文接近当前档位的上限时会自动压缩；也可以随时输入 `/compact` 主动压缩。`summarize` 只生成对话摘要，不会压缩上下文。

## 规则、技能与记忆

#### Q: 规则没有生效？

1. 新建对话后再试，当前对话不会加载新增或修改的规则。
2. 检查 `enabled` 是否为 `false`。
3. 「智能体请求」类型需要填写 `description`；「手动」类型需要在对话中 `@` 引用。
4. 在对话中问 AI「当前应用了哪些规则？」确认加载情况。

#### Q: 新建的 Skill 没有出现在列表或 `/` 菜单中？

1. 确认目录结构为 `skills/<技能目录>/SKILL.md`。
2. 检查 frontmatter 是否为合法 YAML。
3. 确认没有设置 `user-invocable: false`（该设置会让 Skill 从 `/` 菜单隐藏）。
4. 在设置「技能」页刷新，或新建对话后再试。

#### Q: AI 没有自动使用我的 Skill？

完善 `description`，写明触发场景与关键词；也可以在 `/` 菜单手动选择。确认没有设置 `disable-model-invocation: true`。

#### Q: AI 没有用上我之前保存的记忆？

1. 确认「记忆」页中对应的开关已打开。
2. 确认记忆的作用范围：项目记忆不会在其他项目中出现。
3. 可以在对话中直接提醒 AI「参考我的记忆」。

## 模型与定时任务

#### Q: 定时任务没有执行？

1. 确认 WorkBuddy Code 正在运行，并已登录创建任务的账号。
2. Remote\-SSH 任务还需对应主机和文件夹已有就绪窗口。
3. 确认任务未暂停，且仍在有效期内。
4. 查看运行记录中给出的原因。

#### Q: 定时任务执行时一直等待确认？

定时任务无人值守执行时，需要用户授权的操作会自动允许，不会停下来等待。极少数没有可自动允许选项的请求会转入普通审批，长时间无人处理会超时取消，本次执行可能失败。

可以在 [安全中心](./../User-guide/Security-Center) 为相应命令或文件添加「允许」规则；对于已明确范围、足够信任的任务，也可以选择「允许完全访问」。

## 集成与部署

#### Q: 集成连接失败怎么办？

- 确认网络连接正常。
- 确认对应平台的账号已登录，并完成了授权步骤。
- 授权过期后，重新点击连接完成授权。

#### Q: 为什么 AI 没有使用已连接的集成？

部分集成只在标准模式中可用。确认当前模式，并在需求中说明要使用哪个服务。

#### Q: 部署失败怎么办？

请检查：项目代码是否有语法错误、依赖是否正确安装，以及部署日志中的错误信息。

#### Q: Cloud Studio 的临时地址有效期是多久？

临时地址有一定有效期，如需长期使用，建议改用 EdgeOne Makers 等正式部署方式。

#### Q: 如何更新已部署的应用？

修改代码后，重新触发部署即可自动更新。

## 内置浏览器

#### Q: 预览页面空白怎么办？

可能的原因：代码存在语法错误、依赖未正确安装、端口被占用或服务未启动。

解决方法：

1. 在对话中描述现象，例如「预览页面空白，请帮我排查问题」。
2. 页面有报错时，点击 **Send errors** 把错误发送给 AI。
3. 重新打开预览，或输入「请重新打开预览」。

#### Q: 看不到 Browser 入口？

确认已开启浏览器自动化。关闭时 `@` 菜单中不会显示 Browser。

## 历史记录

#### Q: 找不到之前的对话？

1. 确认当前打开的是同一个项目（工作区），历史按项目区分。
2. 用对话中的关键词搜索，搜索会同时匹配提问与 AI 回复。
3. 历史加载失败时，可以点击重试。

#### Q: Remote\-SSH 项目的历史在哪里？

在连接到远程工作区后打开历史列表，即可看到该远程项目的对话。

## Hooks

#### Q: Hook 没有触发？

- 检查 `matcher` 是否使用新工具名，大小写是否正确。
- 检查 JSON 格式是否正确、配置是否写在 `hooks` 字段下。
- 确认事件名拼写正确（区分大小写）。

#### Q: Hook 执行了两次？

用户级与项目级配置会合并执行，检查是否在多处配置了相同的 Hook。

#### Q: Stop Hook 导致 AI 一直不停？

在脚本中判断 `stop_hook_active`，为 `true` 时直接放行。

## 语言

#### Q: 如何约束Agent对话语言？

配置 `Rules` 切换语言，示例如下图：

![alt text](https://download.codebuddy.cn/web/docs/c7963699f7c50ec6a7f14d8e57f66675e623dcde/docs/static/%E8%AF%AD%E8%A8%80rules%E7%A4%BA%E4%BE%8B.BIxMtln_.png)

也可以直接告诉 AI「以后都用中文回答我，记到全局记忆里」，见 [记忆](./../User-guide/Memory)。

## 升级到 5\.0 后

#### Q: Hook 升级后不再触发？

5\.0 调整了工具名称，Hook 配置不会自动转换。检查 `matcher` 是否仍是旧工具名，例如 `write_to_file` 需改为 `Write`；需要同时兼容新旧版本时，可写成 `Write|write_to_file`。脚本中判断工具名和参数的逻辑也需要同步更新。详见 [Hooks](./../Features/Hooks#从-4-x-升级)。

#### Q: 自定义 Agent 部分能力缺失或无法启动？

Agent `tools` 中已移除的旧工具会被忽略，不会自动补上替代工具；全部工具都不可用时 Agent 无法启动。请改用新工具名。Agent 提示词中的旧工具名也需要手动更新。

#### Q: 原来停用的 Agent 又能用了 / 原来只能手动用的 Agent 被 AI 自动调用？

`enabled: false` 与 `agentMode: manual` 在 5\.0 中不再生效。暂不使用的 Agent 请把文件移出 `.codebuddy/agents/`；只想手动调用时改写为 `disable-model-invocation: true`，或在设置「智能体」页以 manual 模式重新创建。详见 [Subagents](./../Features/Subagents)。

#### Q: Agent 里用不到 MCP 工具？

写了 `tools` 时只能使用列表中的工具。把需要的 MCP 工具写成 `mcp__<服务名>__<工具名>` 或 `mcp__<服务名>__*`；`mcp__*` 无效，旧的 `mcpServers: <服务名>` 也不再生效。

#### Q: 升级后规则全部生效了？

规则的启停状态不会迁移，升级后默认全部启用。需要关闭的规则请在规则页重新关闭，或在 frontmatter 中写 `enabled: false`。见 [从 4\.x 版本升级到 5\.0 版本](./../Getting-Started/Upgrade-5.0#升级后-已有内容如何继续用)。

#### Q: 升级后原来停用的技能又能用了？

技能启停改由 `skillOverrides` 管理，旧的 `disabledSkillsByPath` 与 frontmatter 的 `disable: true` 不再生效。请在设置「技能」页重新关闭。见 [从 4\.x 版本升级到 5\.0 版本](./../Getting-Started/Upgrade-5.0)。

#### Q: Skill 提示格式错误或不见了？

5\.0 会严格校验 `SKILL.md` 的 frontmatter。检查名称、描述和 YAML 格式（例如包含冒号的描述需要加引号），修正后重新导入。

#### Q: 升级后 AI 操作需要频繁确认？

4\.x 的自动运行设置已升级为安全沙箱与安全中心规则。可以在 IDE 设置「安全中心」中为常用操作添加「允许」规则，或在已明确任务范围的对话中把权限档切换为「允许完全访问」。见 [安全中心](./../User-guide/Security-Center)。

#### Q: 提示沙箱无法启动、已自动关闭？

部分容器环境无法使用沙箱，IDE 会自动关闭沙箱以保证功能可用，此时沙箱的命令隔离与保护不生效。请通过安全中心的命令与文件规则控制 AI 的操作范围。

#### Q: 文件被删除后在哪里找回？

开启「删除保护」时，AI 删除的文件会先移入系统回收站 / 废纸篓；也可以在安全中心「自动备份」中打开备份文件夹查找修改前的版本，或通过 [检查点](./../User-guide/Checkpoint) 回退整轮改动。

#### Q: 4\.x 的历史对话、记忆去哪了？

历史对话会自动导入到历史列表；项目记忆需要在设置「记忆」页按提示迁移。使用 Remote\-SSH 或 IDE 插件时，请在对应项目的工作区中迁移。详见 [从 4\.x 版本升级到 5\.0 版本](./../Getting-Started/Upgrade-5.0)。

#### Q: `/summarize` 之后上下文还是很长？

5\.0 中压缩上下文请使用 `/compact`；`summarize` 只生成对话摘要。

## 会话轨迹

#### Q: 右键标签没有「查看会话轨迹」？

该入口由账号与环境开放情况决定，未开放时不显示；子代理标签不提供该入口。见 [会话轨迹](./../User-guide/Session-Trace)。

#### Q: 轨迹是空的，或只有部分数据？

轨迹从会话的下一次提示词开始记录，不回溯此前的对话；轨迹文件达到体积上限后，只记录轮次的开始、结束与用量。

## 小程序预览

#### Q: 对话里没有出现小程序卡片？

确认目录中存在 `app.json`、工程在当前工作区内，并且编译没有报错。见 [小程序预览](./../User-guide/MiniProgram)。

#### Q: 二维码预览或真机预览失败？

需要本机安装并登录微信开发者工具，工程填写真实 AppID，且登录的微信号是该 AppID 的开发者。