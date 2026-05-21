# AGENTS.md - LinkedIn Job Agent Skill

## 项目概述

本项目是一个 opencode Skill（技能插件），名为 `linkedin-job-agent`，用于帮助用户在领英（LinkedIn）上搜索并投递外企实习岗位。

**版本**: 1.0.0
**最后更新**: 2026-05-21

### 核心特性

- **简历解析**：自动解析 PDF/Word 简历，提取结构化信息
- **浏览器自动化**：通过 Playwright MCP 控制浏览器
- **AI 匹配评分**：岗位描述 vs 简历的多维度评分
- **双模式投递**：先 Easy Apply，再跳转官网（自动检测中/英文）
- **投递跟踪**：本地持久化记录，去重管理

---

## 技术栈

- **浏览器自动化**: Playwright MCP（已配置在 `opencode.jsonc`）
- **简历解析**:
  - PDF: 使用 `read` 工具原生支持
  - DOCX: 使用 `python-docx` 库（需安装）
- **语言检测**: 浏览器端 JavaScript 检测 `html[lang]` + 中文字符占比
- **数据存储**: 本地 JSON/Markdown 文件

---

## 项目结构

```
linkedin-job-agent/
├── SKILL.md                     # Skill 定义文件（主入口）
├── AGENTS.md                    # 本文件
├── install.yaml                 # 安装依赖配置
├── mcp.json                     # MCP 注册配置
└── references/
    └── linkedin-nav.md          # 领英页面结构参考
```

---

## 7 阶段工作流

```
Phase 1: 简历解析     → 读取简历(PDF/Word) → AI提取技能/经历/教育
Phase 2: 领英登录     → 打开linkedin.com → 用户手动登录
Phase 3: 搜索岗位     → 按关键词搜索实习 → 提取岗位列表+Easy Apply标识
Phase 4: AI筛选评分   → 岗位描述 vs 简历 → 5维度评分 → 排序推荐
Phase 5: Easy Apply   → 用户确认后自动填写表单并投递
Phase 6: 官网投递     → 跳转官网 → 检测中/英文 → 对应语言填写提交
Phase 7: 跟踪记录     → 本地记录 → 去重管理 → 会话总结
```

---

## 使用工具清单

| 阶段 | 工具 | 用途 |
|------|------|------|
| 1 | `glob` | 搜索简历文件 |
| 1 | `read` | 读取 PDF 简历 |
| 1 | `bash` | 执行 python-docx 解析 docx |
| 2,3,4,5,6 | `playwright_browser_navigate` | 页面导航 |
| 2,3,4,5,6 | `playwright_browser_snapshot` | 获取页面结构 |
| 2,3,4,5,6 | `playwright_browser_evaluate` | 执行 JS 检测状态/提取数据 |
| 6 | `playwright_browser_tabs` | 多标签页管理 |
| 3,4,5,6 | `playwright_browser_click` | 点击按钮/链接 |
| 5,6 | `playwright_browser_fill_form` | 批量填写表单字段 |
| 5,6 | `playwright_browser_type` | 输入文本到文本框 |
| 5,6 | `playwright_browser_select_option` | 下拉菜单选择 |
| 5,6 | `playwright_browser_file_upload` | 上传简历文件 |
| 7 | `write` | 写入投递记录 |
| 7 | `read` | 读取历史记录去重 |

---

## 安全说明

- 不存储用户密码
- 不记录敏感信息
- 所有投递需用户确认
- 仅访问 linkedin.com 及投递目标官网

---

## 版本历史

### v1.0.0 (2026-05-21)
- 初始版本
- 简历自动解析（PDF/DOCX）
- LinkedIn 搜索 + AI 评分
- Easy Apply + 官网投递（自动中/英文检测）
- 投递跟踪与去重