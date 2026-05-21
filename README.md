# LinkedIn Job Agent - 领英外企实习投递 Skill

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

一个 opencode Skill，通过浏览器自动化在领英（LinkedIn）上搜索并投递外企实习岗位。

## 功能

- **自动解析简历** — 支持 PDF / DOCX 格式，AI 提取技能、经历、教育等结构化信息
- **AI 匹配评分** — 岗位描述 vs 简历，5 维度评分（技能/经验/教育/语言/综合）
- **Easy Apply 优先** — 识别可一键申请的岗位，自动填写表单并提交
- **官网投递** — 跳转公司官网，自动检测页面语言（中文/英文），对应语言填写
- **投递跟踪** — 本地持久化记录，自动去重，避免重复投递

## 前置依赖

- **opencode** (≥ 1.0.0) — [安装指南](https://opencode.ai/download)
- **Playwright MCP** — 已在 `opencode.jsonc` 中配置
- **Python 3.8+** + `python-docx` — 用于解析 Word 格式简历

## 安装

```bash
# 1. 安装 python-docx（解析 Word 简历）
pip install python-docx

# 2. 克隆仓库
git clone https://github.com/你的用户名/linkedin-job-agent.git
cp -r linkedin-job-agent ~/.config/opencode/skills/

# 3. 重启 opencode
```

或者将本仓库添加为 opencode 的外部 skill：

```json
// opencode.jsonc
{
  "skills": {
    "urls": ["https://raw.githubusercontent.com/你的用户名/linkedin-job-agent/main/mcp.json"]
  }
}
```

## 使用方法

### 第一步：准备简历

将简历文件放在当前工作目录：

```
/path/to/your/project/
├── resume.pdf     # 或 resume.docx
└── (其他文件)
```

### 第二步：调用 Skill

在 opencode 中发送消息：

> 帮我投外企实习，方向是后端开发，用关键词 "backend engineer intern 2026"

或更简洁：

> 用 linkedin 投实习，关键词 "swe intern 2025"

### 工作流程

```
Phase 1: 简历解析     → 读取简历 → AI 提取技能/经历/教育
Phase 2: 领英登录     → 打开 linkedin.com → 你手动登录
Phase 3: 搜索岗位     → 按关键词搜索 → 提取岗位列表
Phase 4: AI 筛选评分   → 匹配度评分 → Top 推荐展示
Phase 5: Easy Apply   → 你确认后自动填写并投递
Phase 6: 官网投递     → 跳转官网 → 检测中/英文 → 填写提交
Phase 7: 跟踪记录     → 记录投递历史 → 去重管理
```

## 文件结构

```
linkedin-job-agent/
├── SKILL.md                  # Skill 主定义 + 7阶段工作流
├── AGENTS.md                 # 架构说明
├── install.yaml              # 安装依赖配置
├── mcp.json                  # MCP 注册配置
├── LICENSE                   # MIT 许可证
├── .gitignore                # Git 忽略规则
├── SECURITY.md               # 安全说明
└── references/
    └── linkedin-nav.md       # 领英页面结构参考
```

## 安全说明

- 不存储 LinkedIn 密码
- 不记录任何敏感信息
- 所有投递操作需用户确认后才执行
- 浏览器自动化仅访问 linkedin.com 及目标公司官网
- 请遵守 LinkedIn 和各公司官网的服务条款

## 许可证

[MIT](LICENSE)