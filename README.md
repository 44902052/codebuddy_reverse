# CodeBuddy CN 逆向还原源代码

本项目是对 CodeBuddy CN IDE 的逆向还原工程，从打包/编译后的 Electron 应用中还原出可读的源代码。

## 项目概述

CodeBuddy CN 是腾讯基于 VSCode (v1.106.1) 开发的 AI 编程助手 IDE，集成了多种 AI 模型（Claude、GPT-5、Gemini、DeepSeek、混元等），提供代码补全、代码审查、单元测试生成、内联聊天等功能。

- **应用名称**: CodeBuddy CN (buddycn)
- **版本**: 1.106.1 (Genie 扩展 v3.10.0/v4.11.2)
- **技术栈**: Electron 37.7.0 + TypeScript 6.0.0-dev + Webpack
- **AI 模型**: Claude-4.0-Sonnet, GPT-5, Gemini-2.5-Pro, DeepSeek-v4-flash, 混元等

## 目录结构

```
reverse/
├── README.md                              # 本文件
├── config/                                # 配置文件
│   ├── package.json                       # NPM 包配置
│   ├── product.json                       # 产品配置
│   ├── product-ide.json                   # IDE 配置 (国际版)
│   ├── product-ide-cn.json                # IDE 配置 (国内版, 含 agents/models/prompts)
│   └── prompts/                           # AI Prompt 模板 (Nunjucks)
│       ├── commit-message-generate-prompt.njk
│       ├── code-completion-nes-prompt.njk
│       ├── code-review-prompt.njk
│       ├── explain-prompt.njk
│       ├── fix-prompt.njk
│       ├── inline-chat-document-prompt.njk
│       ├── inline-chat-edit-prompt.njk
│       ├── inline-chat-generate-prompt.njk
│       └── unit-test-prompt.njk
├── docs/
│   └── architecture.md                    # 项目架构文档 (1142行)
├── src/                                   # 还原的源代码
│   ├── bootstrap-window.ts                # 窗口引导模块
│   ├── main/                              # Electron 主进程
│   │   ├── main-entry.ts                  # 主进程入口
│   │   ├── error-handler.ts               # 错误处理系统
│   │   ├── cli-args.ts                    # CLI 参数解析
│   │   └── performance.ts                  # 性能标记工具
│   ├── codebuddy/                         # CodeBuddy Webview 主题系统
│   │   ├── CodeBuddyThemeManager.ts       # 主题管理器 (主协调器)
│   │   ├── ThemeLoader.ts                 # 主题文件加载器 (IPC)
│   │   ├── CodeBuddyColorRegistry.ts      # 颜色注册表 (72种颜色)
│   │   ├── ThemeResolver.ts              # 主题颜色解析器
│   │   ├── ThemeInjection.ts              # CSS 变量注入
│   │   ├── SettingsReader.ts              # 设置读取器 (IPC)
│   │   ├── SettingsWatcher.ts             # 设置监听器 (IPC)
│   │   └── FastThemeReceiver.ts           # 快速主题接收器 (实时推送)
│   ├── utils/
│   │   └── ipc-typed.ts                   # IPC 类型定义
│   └── vs/code/                           # VSCode 工作台 HTML
│       ├── workbench.html                 # 工作台入口 HTML
│       ├── workbench.js                   # 工作台引导脚本
│       ├── agentManager.html              # Agent 管理器 HTML
│       └── agentManager.js                # Agent 管理器引导脚本
└── extensions/genie/                      # Genie (CodeBuddy) 扩展
    ├── package.json                       # 扩展清单 (36条命令, 30项设置)
    ├── package.jsonc                      # 带注释的扩展清单
    ├── package.nls.json                   # 英文本地化
    ├── package.nls.zh-cn.json             # 中文本地化
    ├── .env.example                       # 环境变量示例
    ├── README.md                          # 扩展说明
    ├── CHANGELOG.md                       # 更新日志
    ├── LICENSE.txt                        # MIT 许可证
    ├── src/                               # 还原的扩展源代码
    │   ├── extension.ts                   # 扩展入口 (Cell.js DI 启动)
    │   ├── commands.ts                    # 命令注册 (36条命令)
    │   ├── webview-provider.ts            # Webview 提供器 (RPC + 心跳)
    │   ├── authentication.ts              # 认证提供器
    │   ├── completions.ts                 # 内联补全 (NES 支持)
    │   ├── agent-manager.ts               # Agent 管理器
    │   └── interactive-env.html          # AnyDev 环境选择页
    ├── lib/test/                          # 测试代码 (从 .d.ts 还原)
    │   ├── runTest.ts                     # 测试运行器
    │   ├── suite/
    │   │   ├── index.ts                   # 测试套件入口
    │   │   ├── extension.test.ts          # 扩展测试
    │   │   └── webview.test.ts            # Webview 测试
    │   └── utils/
    │       ├── activity-utils.ts          # 活动工具类
    │       ├── get-webview-info.ts        # Webview 信息获取
    │       ├── login-utils.ts             # 登录工具类
    │       └── webview-info.ts            # Webview 信息接口
    ├── out/
    │   ├── extension/webviews/
    │   │   └── index.html                # Webview 入口 HTML
    │   ├── builtin/                      # 内置技能
    │   │   ├── buddy-multimodal-generation/  # 多模态生成
    │   │   │   ├── SKILL.md
    │   │   │   └── scripts/buddy-cloud.py
    │   │   ├── lsp-code-analysis/         # LSP 代码分析
    │   │   │   └── SKILL.md
    │   │   └── skill-creator/            # 技能创建器
    │   │       ├── SKILL.md
    │   │       ├── LICENSE.txt
    │   │       └── scripts/
    │   │           ├── init_skill.py
    │   │           ├── package_skill.py
    │   │           └── quick_validate.py
    │   ├── wecom-skills/                  # 企微技能
    │   │   ├── wecom-contact-lookup/      # 通讯录查找
    │   │   ├── wecom-doc-manager/         # 文档管理
    │   │   ├── wecom-edit-todo/           # 编辑待办
    │   │   ├── wecom-get-todo-detail/     # 待办详情
    │   │   ├── wecom-get-todo-list/       # 待办列表
    │   │   ├── wecom-meeting-create/      # 创建会议
    │   │   ├── wecom-meeting-manage/      # 管理会议
    │   │   ├── wecom-meeting-query/       # 查询会议
    │   │   ├── wecom-msg/                 # 消息
    │   │   ├── wecom-schedule/            # 日程
    │   │   ├── wecom-smartsheet-data/     # 智能表格数据
    │   │   └── wecom-smartsheet-schema/   # 智能表格结构
    │   └── vendor/shim/                   # 安全删除工具
    │       ├── sitecustomize.py           # Python 运行时拦截
    │       ├── node-safe-delete-shim.cjs  # Node.js 运行时拦截
    │       ├── safe-delete-bulk-guard.cjs # 批量删除守卫
    │       ├── node-language-shim.cjs     # 语言入口
    │       ├── shell-runtime-bash-env.sh  # Bash 环境
    │       ├── safe-bin/                  # 安全删除二进制
    │       │   ├── cb-del.cmd             # Windows del 包装
    │       │   ├── cb-rd.cmd              # Windows rd 包装
    │       │   ├── safe-delete-common.sh  # 共享实现
    │       │   ├── safe-delete-posix-init.sh  # POSIX 初始化
    │       │   └── safe-delete-bash-env.sh # Bash 环境
    │       └── powershell/                # PowerShell 模块
    │           ├── CodeBuddy.SafeDelete.psm1
    │           └── Initialize-CodeBuddySafeDelete.ps1
    └── integration-mcp/                   # MCP 集成
        ├── anydev/                        # AnyDev (云开发环境)
        │   ├── index.js
        │   ├── assets/
        │   └── chunks/
        ├── eop/                           # EOP
        ├── lighthouse/                    # Lighthouse
        └── tcb/                           # TCB
```

## 还原文件统计

| 类别 | 文件数 | 说明 |
|------|--------|------|
| 配置文件 | 4 | product.json, package.json 等 |
| Prompt 模板 | 9 | 代码审查、单元测试、修复、解释等 |
| 主进程代码 | 4 | main-entry, error-handler, cli-args, performance |
| CodeBuddy Webview | 9 | 主题管理系统的 8 个模块 + IPC 工具 |
| 窗口引导 | 1 | bootstrap-window.ts |
| 工作台 HTML | 4 | workbench, agentManager |
| Genie 扩展源码 | 6 | extension, commands, webview, auth, completions, agent |
| 测试代码 | 8 | 从 .d.ts + .js 还原的 TypeScript |
| 安全删除脚本 | 12 | Python/Node.js/Shell/PowerShell |
| 内置技能 | 8 | 多模态生成、LSP 分析、技能创建器 |
| 企微技能 | 29 | 11 个企微技能 + API 参考文档 |
| MCP 集成 | 15 | AnyDev, EOP, Lighthouse, TCB |
| 扩展配置 | 6 | package.json, NLS, .env 等 |
| 架构文档 | 1 | 1142 行完整架构文档 |
| **总计** | **~116** | |

## 逆向还原方法

### 1. 配置文件
JSON 配置文件直接原样保留，因为它们本身就是可读的。

### 2. TypeScript 源代码还原
- 从 `.d.ts` 类型声明文件和对应的 `.js` 实现文件合并还原
- 去除 CommonJS 打包辅助代码 (`__createBinding`, `__importStar` 等)
- 添加 ES Module 导入/导出语法
- 补充 TypeScript 类型注解

### 3. 打包 JavaScript 还原
- **main.js** (1.7MB CJS): 分析 CodeBuddy 特定的代码段，提取关键模块
- **codebuddy/main.js** (62MB Webpack): 提取主题管理系统的 8 个核心模块
- **genie/index.js** (21MB Webpack UMD): 分析扩展入口、命令注册、Webview、认证、补全、Agent

### 4. 安全删除脚本
直接从原始文件复制，添加了头注释说明每个文件的作用和架构。

### 5. 技能定义
SKILL.md 文件和参考文档原样保留，Python 脚本原样保留。

## 关键技术发现

### Cell.js 依赖注入框架
Genie 扩展使用腾讯内部的 Cell.js 框架，通过 `@Component` 和 `@Autowired` 装饰器进行依赖注入，`Application.start()` 激活所有组件。

### 双路径主题系统
CodeBuddy Webview 的主题系统有两条初始化路径：
- **快速路径**: 通过 IPC 推送预解析的颜色映射，亚毫秒级切换
- **传统路径**: 通过 IPC 读取设置 -> 加载主题文件 -> 解析颜色引用链 -> 注入 CSS 变量

### ACP (Agent Communication Protocol)
Agent 系统使用 ACP 协议进行工具调用和权限管理，支持远程 Agent 代理。

### NES (Next Edit Suggestion)
除了传统的行内补全，还支持 NES —— 基于编辑窗口和历史改动的下一步编辑建议。

### 安全删除系统
跨语言的安全删除实现（Python/Node.js/Bash/PowerShell/cmd.exe），所有删除操作重定向到回收站，包含批量删除守卫机制。
