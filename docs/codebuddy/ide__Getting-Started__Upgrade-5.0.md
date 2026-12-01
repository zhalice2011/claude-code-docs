# 从 4\.x 升级到 5\.0

> **适用版本**：从 CodeBuddy IDE 4\.x 升级到 5\.0

5\.0 更换了任务执行引擎（CodeBuddy Code）。已有对话和大部分配置可以继续使用，但有**不少自定义配置属于破坏性变更**：升级后不会自动迁移，或字段、工具名不再生效。如果升级后出现 Hook 不触发、自定义 Agent 能力缺失、Skill 无法加载，基本都能在下面的速查表里找到原因。

建议升级前先备份项目里的 `.codebuddy/` 目录。

## 破坏性变更速查

| 你配置过什么 | 升级后的变化 | 需要做什么 |
| --- | --- | --- |
| 自定义 Agent 的 `tools` | 有对应关系的旧工具名会自动转换；已移除的工具被忽略 | 按新工具名更新 |
| 自定义 Agent 的 `enabled`、`agentMode`、`enabledAutoRun` | 不再生效 | 移出 `.codebuddy/agents/`，或改用 `disable-model-invocation` |
| 自定义 Agent 的 `reasoningEffort`、`enableThinking` | 不再生效 | 改用 `effort` |
| Hook 的 `matcher` | 写旧工具名的不再匹配 | 改为新工具名；Windows 需兼容 `PowerShell` |
| Skill 的 `disable: true`、`disabledSkillsByPath` | 不再生效 | 在设置「技能」页重新关闭 |
| 规则的启停状态 | 不迁移，新版本默认全部启用 | 在「规则」页重新关闭 |
| 自动运行开关、命令黑名单、安全类别 | 不再生效，由安全沙箱与安全策略取代 | 在安全中心重新配置 |
| `/summarize` | 已移除 | 压缩上下文改用 `/compact` |

## 升级后，已有内容如何继续用

| 内容 | 升级后需要留意什么 |
| --- | --- |
| 历史对话 | 先导入会话列表，正文在打开会话时迁移；需要批量补齐正文时，在命令面板运行「迁移 4\.x 会话正文（当前工作区）」。使用 IDE 插件或 Remote\-SSH 时，在对应项目的工作区中迁移 |
| 已有会话的搜索范围 | 存在「已导入、正文未迁移」的旧会话时，历史顶部会提示「N 个旧会话的内容不在搜索范围内」。补齐正文后再搜索 |
| 全局记忆 | 已有条目继续使用，仍可查看、编辑和删除 |
| 项目记忆 | 项目记忆改存到本机的 CodeBuddy 数据目录，不再写入工作区。在「记忆」页按提示迁移；迁移后旧文件保留在原处，可手动删除。AI 可能按主题整理成多个文件，个别内容整理失败不影响已迁移的部分 |
| 规则 | 规则的启停状态不会迁移：新版本默认全部启用，需要关闭的请在「规则」页重新关闭，或在 frontmatter 中写入 `enabled: false` |
| MCP 工具连接 | 已有配置继续使用；切换发行渠道后，需要 OAuth 授权的服务器可能需要重新授权 |
| Skills | 个人和项目中的技能继续使用；提示格式错误时需要修正，启停状态需要重新设置。见 [Skills](./../Features/Skills) |
| Agent 配置 | 见下文「自定义 Agent 表现变了」：`enabled`、`agentMode` 不再生效，MCP 工具需要在 `tools` 中声明 |
| 联网搜索、联网搜索自动接受、图像生成、第三方市场自动更新 | 启动时自动迁移（仅 CodeBuddy IDE 本体；在其他编辑器中使用插件时不迁移） |
| 自动运行与危险命令设置 | **不会迁移**：原来的自动运行开关、自定义命令黑名单、安全类别设置不再生效，由安全沙箱与安全策略取代。配过黑名单的，请在安全中心重新添加规则，例如 `Bash(rm:*)`。见 [安全中心](./../User-guide/Security-Center) |

在命令面板中可用的迁移命令：

- 「迁移 4\.x 会话列表」：重新扫描并导入旧会话列表。
- 「迁移 4\.x 会话正文（当前工作区）」：批量补齐当前项目旧会话的正文，可中途取消；单条失败不影响其他会话，磁盘空间不足时会停止并提示。

## 破坏性变更一：工具名称变化

5\.0 统一采用 CodeBuddy Code 的工具名称，影响自定义 Agent 的 `tools` 字段、Agent 提示词，以及 Hook 的 `matcher` 与脚本。

### 常用工具改名

| 旧名称 | 新名称 |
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

### 不再提供的工具

| 旧工具 | 改用 |
| --- | --- |
| `delete_file`／`delete_files` | `Bash` 或 `PowerShell` |
| `append_to_file` | `Edit`／`Write` |
| `list_code_definition_names` | `Grep` 或符号查找 |
| `create_rule` | 直接编辑规则文件 |
| `read_rules` | 无需替代，规则会自动加载 |
| `read_lints`、`preview_url` | 由 IDE 内置提供，无法在 Agent 的 `tools` 中单独选用；需要时去掉 `tools` 字段，继承默认工具 |
| `mcp_call_tool`、`mcp_get_tool_description` | 直接调用 `mcp__<服务名>__<工具名>`，通过 `ToolSearch` 查找工具 |

### 对你的配置有什么影响

| 你配置过什么 | 需要怎样处理 |
| --- | --- |
| Agent 的工具列表（`tools`） | 有对应关系的旧名称会自动转换；已移除的工具会被忽略，需手动替换，不会自动补上替代工具 |
| Agent 使用 MCP 工具 | 写了 `tools` 的 Agent，只有在列表中写明 `mcp__<服务名>__<工具名>` 或 `mcp__<服务名>__*` 时才能使用对应的 MCP 工具；`mcp__*` 无效。原本的 `mcpServers: <服务名>` 不再生效 |
| Agent、Skill、规则的正文 | 不会自动转换；正文里的旧工具名、参数需要手动更新 |
| Hook 匹配规则或脚本 | 不会自动转换；按下一节检查 |

### Hook 升级后不再触发或判断出错

4\.x 发给 Hook 的工具名本来就是 `Write`、`Bash` 这类新名称，`matcher` 写新名称的 Hook 大多可以继续使用。请重点检查：

| 检查项 | 旧行为 | 新行为 |
| --- | --- | --- |
| `matcher` 写的是旧名称（如 `write_to_file`） | 能匹配 | 不再匹配，改为新名称，如 `Write` |
| 子任务 | `Task` | `Agent` |
| 已不存在的工具 | `Delete`、`ReadLints`、`PreviewUrl`、`CreateRule` | 删除相关 `matcher` |
| Windows 下的命令执行 | `Bash` | 可能是 `PowerShell`，`matcher` 写成 \`Bash |

`tool_input` 的参数也有改名，脚本按参数判断时需要同步更新：

| 工具 | 旧参数 | 新参数 |
| --- | --- | --- |
| `Read`、`Write`、`Edit` | `filePath` | `file_path` |
| `Edit` | `old_str`、`new_str` | `old_string`、`new_string` |
| `Glob`（原 `list_dir` 等） | `target_directory` | `path` |
| `Bash` | `requires_approval` | 已取消，由安全策略决定是否需要确认 |

需要同时兼容新旧版本时，`matcher` 可写成 `Write|write_to_file`，脚本里两种参数名都读取一次。

其他变化：

- **配置合并**：用户级、项目级等来源的 Hooks 会合并执行，不再是项目级覆盖用户级；两处配置了同样的 Hook 时可能执行两次。
- **新增事件**：可以使用 `Notification`、`SubagentStop`；`SessionStart` 支持 `resume`、`clear`、`compact`。

## 破坏性变更二：自定义 Agent 配置

| 现象 | 原因 | 需要做什么 |
| --- | --- | --- |
| 工具限制失效、模型或权限设置不生效 | Agent 文件的 YAML 配置块格式不合法，整个配置块被忽略；Agent 仍会加载，并拿到全部工具 | 修正 YAML 格式 |
| 部分能力缺失，或无法启动 | 已移除的工具被忽略；全部工具都不可用时，Agent 无法启动 | 配置新版工具 |
| 原来停用的 Agent 又能使用了 | `enabled: false` 不再生效 | 暂不使用时，将文件移出 `.codebuddy/agents/` |
| 原来只能手动调用，现在 AI 也会调用 | `agentMode: manual` 不再生效 | 改写为 `disable-model-invocation: true`，AI 不会自动选用，但仍可按名字手动调用；或在设置中重新创建为「手动」Agent |
| 原来自动执行，现在需要确认 | `enabledAutoRun` 不再生效 | IDE 中命令是否需要确认由安全沙箱与安全策略决定，Agent 不需要额外设置 |
| 原来的思考设置没有生效 | `reasoningEffort` 改为 `effort`；`enableThinking` 不再使用，是否思考由模型决定 | 改用 `effort`，可选 `minimal`、`low`、`medium`、`high`、`xhigh`、`max` |

字段说明见 [Subagents](./../Features/Subagents)。

## 破坏性变更三：Skill 加载与启停

| 现象 | 原因 | 需要做什么 |
| --- | --- | --- |
| 导入 Skill 提示格式错误 | 新版按完整 YAML 规范检查 `SKILL.md` 开头的配置块，并要求填写 `name` 和 `description`；格式不合法或字段缺失都会拒绝导入 | 按提示修正 YAML、补齐 `name` 和 `description` 后重新导入 |
| 原来停用的技能又能使用了 | 启停配置从 `disabledSkillsByPath` 换成 `skillOverrides`，`SKILL.md` frontmatter 中的 `disable: true` 也不再生效 | 在设置「技能」页重新按需关闭 |
| 插件技能、内置技能不再显示启停开关 | 插件技能跟随插件启停；内置技能默认启用 | 在插件管理页启停插件；内置技能无需设置 |

见 [Skills](./../Features/Skills)。

## 破坏性变更四：斜杠命令

- 压缩上下文改用 `/compact`，`/summarize` 已移除。
- 新增 `/goal`：设定可验证的目标，AI 会跨轮持续工作直到目标达成。
- 新增 `/btw` 旁路提问。

见 [斜杠命令](./../User-guide/Slash-Commands)。

## 常见问题

**Q：升级后 AI 每次都要我确认？**

5\.0 用安全中心规则决定哪些操作需要确认。可以为常用操作添加「允许」规则，或在已明确范围的对话中选择「允许完全访问」。

**Q：原来的命令黑名单还需要保留吗？**

不需要，也不会自动迁移。请把常用规则重新加到安全中心，例如 `Bash(rm:*)` 按需设为「询问」或「拒绝」。

**Q：提示沙箱限制了命令执行？**

说明命令被安全沙箱拦截。可前往 **IDE 设置 → 安全中心** 关闭沙箱；如果只是个别命令，也可以为该命令添加「允许」规则，保留其他保护。