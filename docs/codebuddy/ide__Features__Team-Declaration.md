# 声明团队

> **适用版本**：WorkBuddy Code IDE 5\.0 及以上

可按照如下格式，把一套固定的分工与协作流程固化成团队，在对话中直接启用。

注意需将 `plugin.json` 的 `expertType` 声明为 `"team"`，方可识别为团队。

声明好的团队如何安装和使用，见 [团队模式](./Team)。

## 目录结构

```
my-team/
├── .codebuddy-plugin/
│   └── plugin.json              # 团队清单（必须）
├── agents/                      # Agent 定义（必须）
│   ├── my-team-lead.md          # 主理人
│   └── member-a.md              # 成员
├── settings.json                # 指定主理人（必须）
├── skills/                      # 共享技能（可选）
├── .mcp.json                    # 依赖的 MCP Server（可选）
└── README.md
```
## plugin.json

json
```
{
  "name": "my-team",
  "version": "1.0.0",
  "description": "Two roles collaborate to review and ship a feature",
  "author": { "name": "Your Name", "email": "you@example.com" },
  "agents": ["./agents/my-team-lead.md", "./agents/member-a.md"],
  "expertType": "team",
  "agentName": "my-team-lead",
  "teamInfo": { "leadAgent": "my-team-lead", "memberAgents": ["member-a"] },
  "displayName": { "en": "My Team", "zh": "我的团队" },
  "profession": { "en": "Feature Delivery Team", "zh": "功能交付团队" },
  "displayDescription": {
    "en": "A lead and a reviewer work together to finish and check a feature.",
    "zh": "主理人与评审员配合，完成并检查一个功能。"
  },
  "members": [
    {
      "id": "my-team-lead",
      "name": { "en": "Lead", "zh": "主理人" },
      "profession": { "en": "Orchestrator", "zh": "统筹" },
      "role": "lead"
    },
    {
      "id": "member-a",
      "name": { "en": "Reviewer", "zh": "评审员" },
      "profession": { "en": "Code Reviewer", "zh": "代码评审" },
      "role": "member"
    }
  ]
}
```

| 字段 | 必需 | 说明 |
| --- | --- | --- |
| `name` | 是 | 团队唯一标识，小写字母加连字符 |
| `version` | 是 | 版本号，如 `1.0.0` |
| `description` | 是 | 一句话描述 |
| `author` | 是 | `{ name, email }` |
| `agents` | 是 | Agent 文件路径列表 |
| `expertType` | 是 | **团队识别开关**：填 `team` 才会被识别为团队并进入「团队」分组；填其他值或省略时不算团队 |
| `agentName` | 是 | 主理人的 Agent 名称，对应 `agents/` 下的文件名（不含 `.md`） |
| `teamInfo` | 是 | `leadAgent` 为主理人，`memberAgents` 为成员列表 |
| `members` | 是 | 成员展示信息，用于团队页与对话中的成员卡片 |
| `displayName`、`profession`、`displayDescription` | 是 | 中英双语展示文案 |
| `categoryId`、`plugin`、`tags`、`quickPrompts`、`defaultInitPrompt` | 视市场要求 | 市场分类、标签与推荐提示词 |

成员对象包含 `id`（对应 Agent 文件名）、`name`、`profession` 与 `role`（`lead` 或 `member`）。

> 谁是主理人以 `agentName` 为准；`members[].role` 只用于展示。两者不一致时，界面会把 `agentName` 指向的成员当作主理人。

## settings.json

json
```
{
  "agent": "my-team-lead"
}
```
用于把主理人设为团队的默认 Agent，取值与 `plugin.json` 的 `agentName` 保持一致。

## 主理人与成员

每个 Agent 是一个带 frontmatter 的 Markdown 文件：

markdown
```
---
name: my-team-lead
description: 团队主理人，负责拆解任务、调度成员并汇总结果
displayName:
  en: "Lead"
  zh: "主理人"
profession:
  en: "Orchestrator"
  zh: "统筹"
maxTurns: 200
---

你是这支团队的主理人。任务开始时先拆解目标，再按阶段调度成员，
把成员的产出作为下一阶段的输入，最后由你汇总结果。
```

| 字段 | 必需 | 说明 |
| --- | --- | --- |
| `name` | 是 | 与文件名一致 |
| `description` | 是 | 职责与调用时机 |
| `displayName`、`profession` | 否 | 中英双语展示名与头衔 |
| `maxTurns` | 否 | 最大轮次；主理人通常需要比成员更大的值 |

- 主理人的提示词正文里写清分工、执行阶段与汇总规则，并说明「成员产出必须由成员完成，不能代写」。
- 成员的提示词正文写清职责、输入与输出格式。
- 团队包不声明 `tools`：工具权限由系统统一分配。

## 可选能力

| 目录或文件 | 作用 |
| --- | --- |
| `skills/` | 团队共享的技能，随团队启用一并加载 |
| `.mcp.json` | 团队依赖的 MCP Server；安装后以「插件」来源出现在 MCP 列表中 |

## 添加为团队市场源

添加的是**团队市场源**，不是单个团队：一个市场源就是一份 `marketplace.json`，可以登记多支团队，添加一次即可让「团队市场」看到其中的所有团队。

### 层级结构

```
my-market/                       # 目录名，下面是实际内容
├── .codebuddy-plugin/
│   └── marketplace.json         # 团队清单（必须）
└── plugins/                     # 团队包目录
    ├── my-team/                 # 团队一
    └── another-team/            # 团队二
```
市场根目录放 `marketplace.json`，每个团队是 `plugins/` 下的一个插件包，结构与[上文](#目录结构)一致。

### 市场清单

json
```
{
  "name": "my-market",
  "owner": { "name": "Your Name", "email": "you@example.com" },
  "description": "Internal team marketplace",
  "plugins": [
    {
      "name": "my-team",
      "source": "./plugins/my-team",
      "description": "A lead and a reviewer deliver a feature",
      "version": "1.0.0"
    },
    {
      "name": "another-team",
      "source": "./plugins/another-team",
      "description": "Another team",
      "version": "1.0.0"
    }
  ]
}
```

| 字段 | 必需 | 说明 |
| --- | --- | --- |
| `name` | 是 | 市场标识，小写字母加连字符 |
| `owner` | 是 | 维护者信息 `{ name, email }` |
| `plugins` | 是 | 团队条目列表 |
| `description`、`version` | 否 | 市场描述与版本 |

团队条目：

| 字段 | 必需 | 说明 |
| --- | --- | --- |
| `name` | 是 | 团队标识，小写字母加连字符 |
| `source` | 是 | 团队包相对市场根的路径，以 `./` 开头，如 `./plugins/my-team` |
| `description` | 是 | 一句话描述 |
| `version` | 否 | 团队版本 |

`source` 指向的目录里要有 `.codebuddy-plugin/plugin.json`，且 `expertType` 为 `"team"`，否则不会出现在团队市场。

### 添加市场源

1. 把市场推到团队可访问的 Git 仓库。添加时填市场源地址，可以直接粘贴仓库或目录的链接。
2. 打开 WorkBuddy Code 设置「团队」页，进入「团队市场」，点击来源标签行末尾的 `+`，在「添加团队来源」中填入市场源地址。
3. 添加后，市场源里的团队会全部出现在「团队市场」中。点击「召唤」安装并切换为当前团队，安装时可选用户、项目或本地作用域；已安装的团队在「已安装」中点「使用」只切换、不重复安装。

本地调试时也可以填本地目录或 `marketplace.json` 的文件地址。

市场源只需添加一次，之后在市场里新增团队，刷新即可看到。

> 要在「团队市场」里添加，才会把这个地址记为团队市场源；从普通插件市场添加的同一地址不会出现在团队页。