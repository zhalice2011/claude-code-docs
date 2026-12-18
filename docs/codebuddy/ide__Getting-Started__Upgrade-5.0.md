# 从 4\.x 版本升级到 5\.0 版本

已有对话和配置可以继续使用，不必从头重建。

配置过自定义 Agent、Hook、Skills 或命令黑名单的，请按下面的说明检查。（可以直接将下方变化直接给 AI 让其帮忙检查修改）

### 升级后，已有内容如何继续用

| **内容** | **升级后需要留意什么** |
| --- | --- |
| 历史对话 | 支持旧历史导入和手动迁移；使用 IDE 插件或 Remote\-SSH 时，在对应项目的工作区迁移 |
| 全局记忆 | 已有条目继续使用，仍可查看、编辑和删除 |
| 项目记忆 | 提供旧记忆迁移；个别内容整理失败，不影响已迁移部分 |
| MCP 工具连接 | 已有配置继续使用；切换发行渠道后可能需要重新授权 |
| Skills | 个人和项目中的技能继续使用；导入 Skill 时如提示格式错误，按提示修正 |
| command | 原内置命令 init、cr、tests、fix、explain、rules、summarize，以 skills 形式提供；压缩场景可使用 /compact ，原 summarize 不再提供压缩能力，仅提供总结能力。 |
| Agents | 之前有设置 MCP 权限的，需要重新在 `tools` 字段声明 `mcp__<srv>__*`，原本的 `mcpServers: <srv>` 不再生效；`enabled` 也不再生效，现在所有子代理都将被主代理自动决定是否调用，如果需要禁掉某个子代理，需要将其定义文件删除或者移至其他目录；之前设置为手动调用的子代理会变为自动调用，需要重新设置一下 |
| 联网搜索、图像生成等开关 | 联网搜索、联网搜索自动接受、图像生成、三方市场自动更新会自动迁移（仅 CodeBuddy IDE；在其他编辑器中使用插件时不迁移） |
| 自动运行与危险命令设置 | 不会迁移。原来的自动运行开关、自定义命令黑名单、安全类别设置不再生效，由安全沙箱与安全策略取代。配过黑名单的，请在安全策略中重新添加，例如 Bash(rm:\*) |

## 新增 agent\-harness 进程：企业防火墙 / 进程白名单需要放行

5\.0 起，对话的模型请求不再由 IDE 主进程（或扩展宿主）发出，而是交给新增的独立进程 **agent\-harness**（Windows 上为 `agent-harness.exe`，macOS / Linux 上为 `agent-harness`）。该进程会访问互联网，和 IDE 主进程共用同一份网络代理与证书配置。

如果企业启用了**进程白名单**或**上网白名单**，升级后需要同步放行，否则对话会提示网络连接失败（错误码 3002）。

### 进程白名单：放行 agent\-harness

| 放行对象 | 典型路径 | 说明 |
| --- | --- | --- |
| `CodeBuddy.exe` | `<安装目录>\\CodeBuddy.exe`（默认 `%LOCALAPPDATA%\\Programs\\CodeBuddy\\CodeBuddy.exe`，机器级安装为 `C:\\Program Files\\CodeBuddy\\CodeBuddy.exe`） | 主进程；渲染、GPU、扩展宿主、原生聊天进程都是同一个 exe 的 `--type=...` 子进程 |
| `agent-harness.exe` | `<安装目录>\\resources\\app\\extensions\\genie\\harness\\node_modules\\@tencent-ai\\agent-harness-win32-x64\\bin\\agent-harness.exe` | **5\.0 新增的出网进程**，模型请求由它发出 |

- 以插件形式（VSIX）安装到 VS Code 时，harness 位于 `%USERPROFILE%\\.vscode\\extensions\\<扩展目录>\\harness\\node_modules\\@tencent-ai\\agent-harness-win32-x64\\bin\\agent-harness.exe`，同样需要放行。
- 不要按进程名 `node.exe` 放行：范围过宽，而且 5\.0 的模型请求并不在 `node.exe` 上；`node.exe` 只出现在 MCP server / 用户脚本中。
- 终端安全软件如果只能按程序名匹配，至少同时加 `CodeBuddy.exe` 与 `agent-harness.exe`；能按路径匹配就按路径，避免被同名程序借用。
- macOS / Linux 上进程名为 `agent-harness`，位于安装目录内的 `@tencent-ai/agent-harness-darwin-arm64`（或对应平台）的 `bin/` 目录下。

### 上网白名单：放行访问域名

agent\-harness 访问的域名与 IDE 主进程相同，清单以官网「防火墙配置」页为准，升级时请按该页核对：

- 国内站：[防火墙配置](./../../plugin/操作指南/防火墙配置)

主域名：

| 站点 | 域名 | 用途 |
| --- | --- | --- |
| 国内站 | `copilot.tencent.com`、`api.copilot.tencent.com` | 模型请求、账号、OpenAPI |
| 国际站 | `www.codebuddy.ai` | 模型请求、账号 |

使用企业版 / 专属企业域名（如 `<enterpriseId>.copilot.tencent.com`、`<enterpriseId>.copilot.qq.com`）、iOA 或「腾讯统一身份」登录时，还要一并放行对应域名，详见上述防火墙配置页。

> 只放行 CodeBuddy 主程序、未放行 agent\-harness 的典型表现：内置终端可以访问上述域名，但对话提示「网络连接失败 / 3002」。可在任务管理器中搜索 `agent-harness.exe` 确认其完整路径后按路径放行。

## 工具名称变化：影响自定义 Agent 与 Hook

5\.0 统一采用 CodeBuddy Code 的工具名称。

### 对你的配置有什么影响

**影响自定义 Agent**

| 你配置过什么 | 需要怎样处理 |
| --- | --- |
| Agent 的工具列表（`tools`） | 有对应关系的旧名称会自动转换；已移除的工具会被忽略，需手动替换，不会自动补上替代工具 |
| Agent 使用 MCP 工具 | 写了 tools 列表的 Agent，只有在列表中写明 `mcp__<服务名>__<工具名>`或 `mcp__<服务名>__*` 时才能使用 MCP 工具；`mcp__*` 无效 |
| Agent、Skill、规则的正文 | 不会自动转换；正文里的旧工具名、参数需要手动更新 |
| Hook 匹配规则或脚本 | 不会自动转换；按下一节检查 |

**Hook 升级后不再触发或判断出错**

4\.x 发给 Hook 的工具名本来就是 Write、Bash 这类新名称，matcher 写新名称的 Hook 大多可以继续使用。请重点检查以下几处：

| 检查项 | 旧行为 | 新行为 |
| --- | --- | --- |
| matcher 写的是旧名称（如 `write_to_file` ） | 能匹配 | 不再匹配，改为新名称，如 `Write` |
| 子任务 | `Task` | `Agent` |
| 已不存在的工具 | `Delete`、`ReadLints`、`PreviewUrl`、`CreateRule` | 删除相关 matcher |
| Windows 下的命令执行 | `Bash` | 可能是 `PowerShell`，matcher 写成 \`Bash |

tool\_input 参数改名（脚本按参数判断时需要更新）：

| 工具 | 旧参数 | 新参数 |
| --- | --- | --- |
| `Read`、`Write` 、`Edit` | `filePath` | `file_path` |
| `Edit` | `old_str`、`new_str` | `old_string`、`new_string` |
| `Glob` （原 `list_dir` 等） | `target_directory` | `path` |
| `Bash` | `requires_approval` | 已取消，由安全策略决定是否需要确认 |

需要同时兼容新旧版本时，matcher 可写成 `Write|write_to_file`，脚本里两种参数名都读取一次。

**常用工具改名情况**

| **旧名称** | **新名称** |
| --- | --- |
| `read_file` | `Read` |
| `write_to_file` | `Write` |
| `replace_in_file` | `Edit` |
| `execute_command` | `Bash` |
| `search_content` | `Grep` |
| `list_dir`／`list_files`／`search_file` | `Glob` |
| `task` | `Agent` |
| `web_search` | `WebSearch` |
| `web_fetch` | `WebFetch` |
| `use_skill` | `Skill` |
| `todo_write` | `TodoWrite` |
| `ask_followup_question` | `AskUserQuestion` |
| `image_gen` | `ImageGen` |

**不再提供的工具**

| **旧工具** | **改用** |
| --- | --- |
| `delete_file`／`delete_files` | `Bash` 或 `PowerShell` |
| `append_to_file` | `Edit`／`Write` |
| `list_code_definition_names` | `Grep` 或符号查找 |
| `create_rule` | 直接编辑规则文件 |
| `read_rules` | 无需替代，规则会自动加载 |
| `read_lints`、`preview_url` | 由 IDE 内置提供，无法在 Agent 的 tools 列表中单独选用；需要时去掉 tools 字段，继承默认工具 |
| `mcp_call_tool`、`mcp_get_tool_description` | 直接调用 `mcp__<服务名>__<工具名>`，通过 `ToolSearch` 查找工具 |

自定义 Agent 表现变了，检查这些设置

| **现象** | **原因** | **需要做什么** |
| --- | --- | --- |
| 工具限制失效、模型或权限设置不生效 | Agent 文件的 YAML 配置块格式不合法，整个配置块被忽略；Agent 仍会加载，并拿到全部工具 | 修正 YAML 格式 |
| 部分能力缺失，或无法启动 | 已移除的工具被忽略；全部工具都不可用时，Agent 无法启动 | 配置新版工具 |
| 原来停用的 Agent 又能使用了 | `enabled: false` 不再生效 | 暂不使用时，将文件移出 `.codebuddy/agents/` |
| 原来只能手动调用，现在 AI 也会调用 | `agentMode: manual` 不再生效 | 可选方案一：改为`disable-model-invocation: true`，这样 AI 不会自动选用这个 Agent，但仍然可以手动按照名字来调用。可选方案二：重新在 Agent 管理页面建为【手动】Agent |
| 原来设置了 enabledAutoRun | 该字段不再生效 | IDE 中命令是否需要确认，由安全沙箱与安全策略决定，Agent 不需要额外设置 |
| 原来的思考设置没有生效 | `reasoningEffort` 改为 `effort`；`enableThinking` 不再使用，是否思考由模型决定 | 改用 `effort`可选值：minimal、low、medium、high、xhigh、max |

### Skill 表现变了，检查这些设置

| **现象** | **原因** | **需要做什么** |
| --- | --- | --- |
| 导入 Skill 提示格式错误 | 新版按完整 YAML 规范检查 SKILL.md 开头的配置块，并要求填写 `name` 和 `description`；格式不合法或字段缺失都会拒绝导入 | 按提示修正 YAML 格式、补齐 name 和 description 后重新导入 |
| 原来停用的技能又能使用了 | 启停配置从 disabledSkillsByPath 换成 skillOverrides，SKILL.md frontmatter 的 `disable: true` 也不再生效 | 在「设置 → 技能」重新按需关闭 |
| 插件技能、内置技能不再显示启停开关 | 插件技能跟随插件启停；内置技能默认启用 | 在插件管理页启停插件；内置技能无需设置 |

### 部分功能使用习惯变更

1. **对话流现在是默认折叠，如何让他默认展示执行过程？**

**A:** 可以前往 IDE设置\-对话\-消息展示中，切换不同模式，如不折叠执行过程。

1. **模型返回没有权限或安全沙箱限制执行，需要怎么做**

**A:** 前往 IDE设置\-安全中心\-关闭安全沙箱，沙箱在 mac 机器中会限制脚本的提权行为。

1. **我应该如何配置执行命令的黑名单和白名单**

**A:** 前往 IDE设置\-安全中心\-安全沙箱，可配置黑名单，白名单等策略。除命令外，还可配置文件、网络的安全策略。

**4\. 没有 Max 开关了，压缩策略是怎样的？**

**A:** 新版本的压缩策略会更智能一点，目前在 约 90% 会主动压缩，上下文窗口也可以按需调整。