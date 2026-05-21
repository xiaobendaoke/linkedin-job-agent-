# LinkedIn 页面导航参考

本文档记录 LinkedIn 各关键页面的 URL 结构、CSS 选择器和 DOM 特征，供浏览器自动化操作参考。

> **注意**：LinkedIn 会不定期更新页面 UI，以下选择器可能过时。优先使用 `playwright_browser_snapshot()` 的语义化快照定位元素，而不是硬编码 CSS 选择器。

---

## 1. 登录页

**URL**: `https://www.linkedin.com/login`

**标识**：
- URL 包含 `/login`
- 页面中存在用户名和密码输入框
- 登录成功后跳转到 `https://www.linkedin.com/feed/`

**检测登录状态**：
```javascript
// 检查是否存在 session cookie "li_at"
document.cookie.includes("li_at=")

// 或检查 URL
window.location.href.includes("/feed/")

// 或检查导航栏是否存在
document.querySelector('nav.global-nav')
```

---

## 2. 岗位搜索页

**URL 模板**: `https://www.linkedin.com/jobs/search/`

### URL 参数

| 参数 | 说明 | 示例值 |
|------|------|--------|
| `keywords` | 搜索关键词 | `software+engineer+intern` |
| `location` | 地点 | 留空表示不限定 |
| `f_E` | 经验级别过滤 | `1`=实习, `2`=入门级, `1,2`=实习+入门 |
| `f_TPR` | 发布时间 | `r86400`=1天, `r604800`=7天, `r2592000`=30天 |
| `f_WT` | 工作类型 | `1`= onsite, `2`= remote, `3`= hybrid |
| `distance` | 搜索半径(英里) | `0`=不限 |
| `geoId` | 地区 ID | 留空为全球 |
| `start` | 分页偏移 | `0`, `25`, `50`... |

### 构建示例

```
# 搜索 software engineer intern，全球范围，实习+入门级，最近7天
https://www.linkedin.com/jobs/search/?keywords=software%20engineer%20intern&f_E=1,2&f_TPR=r604800
```

### 搜索结果 DOM 特征

搜索结果列表通常位于：
- 页面主体区域包含多个 `job-card-container` 或类似 class 的元素
- 每个卡片包含：岗位标题、公司名称、地点、发布日期、Easy Apply 标识

**Easy Apply 标识**：
- 按钮文本通常为 "Easy Apply" 或 "轻松申请"
- 有 Easy Apply 按钮的岗位 = 可在领英直接投递
- 没有该按钮的岗位 = 需跳转官网投递

---

## 3. 岗位详情页

**URL**: `https://www.linkedin.com/jobs/view/{job_id}/`

**页面元素**：
- 岗位标题: 页面顶部
- 公司名 + 公司链接
- 地点
- 发布时间 + 申请人数
- 岗位描述: 通常在一个可展开的区域中
- Easy Apply 按钮 / "Apply externally" 按钮

### 获取完整描述

```javascript
// 展开"Show more"按钮
document.querySelector('button[aria-label*="show more" i]')?.click()

// 获取岗位描述文本
document.querySelector('.jobs-description-content__text')?.innerText
// 或
document.querySelector('[data-job-description-text]')?.innerText
```

---

## 4. Easy Apply 流程

### 弹窗表单结构

Easy Apply 通常以多步骤弹窗（Modal）形式出现：

**步骤**：
1. **第一步**：简历（通常自动从 LinkedIn 获取，可上传新文件）
2. **第二步**：附加问题（手机号、地址、是否合法工作等）
3. **第三步**：自定义问题（各公司不同）
4. **最后**：Review + Submit

### 按钮文本

| 阶段 | 英文 | 中文 |
|------|------|------|
| 开始 | Easy Apply | 轻松申请 |
| 下一步 | Next | 下一步 |
| 上一步 | Back | 上一步 |
| 审核 | Review | 审核 |
| 提交 | Submit application | 提交申请 |

### 表单字段常见映射

| 领英字段 | 解析来源 |
|----------|---------|
| First Name / 名 | 简历姓名 |
| Last Name / 姓 | 简历姓名 |
| Email / 邮箱 | 简历邮箱 |
| Phone / 电话 | 简历电话 |
| Resume / 简历 | 上传简历文件 |
| Cover Letter | AI 生成 |
| LinkedIn Profile | 简历 LinkedIn URL |
| Portfolio / Website | 简历中的个人网站 |
| GitHUb | 简历中的 GitHub |
| Work Authorization | 询问用户 |
| Gender / Race / Veteran | 通常选 "I prefer not to answer" |

---

## 5. 外部投递（官网跳转）

### "Apply externally" 按钮

```
定位: 页面右侧或顶部的 "Apply externally" / "在外部网站申请" 按钮
点击后可能:
  - 当前页面跳转到外部 URL
  - 在新标签页打开（需要 tabs 工具切换）
```

### 常见 ATS 系统

| ATS 系统 | 域名特征 | 表单特点 |
|----------|---------|---------|
| Greenhouse | *.greenhouse.io | 较标准化，字段清晰 |
| Lever | *.lever.co | 简洁表单，常含自定义问题 |
| Workday | *.myworkdayjobs.com | 多步骤，含大量下拉菜单 |
| ICIMS | *.icims.com | 传统表单，字段较多 |
| SmartRecruiters | *.smartrecruiters.com | 简洁，通常只需简历 |
| BambooHR | *.bamboohr.com | 简单表单 |
| Ashby | *.ashbyhq.com | 现代 UI，字段结构化 |

---

## 6. 语言检测

### HTML lang 属性检测

```javascript
const lang = document.documentElement.lang || '';
// "zh-CN" → 中文
// "en", "en-US" → 英文
// "ja" → 日文
```

### 内容语言检测

```javascript
const bodyText = document.body.innerText.substring(0, 1000);
const chineseChars = bodyText.match(/[\u4e00-\u9fff]/g) || [];
const ratio = chineseChars.length / bodyText.length;
// ratio > 0.05 → 中文为主
// ratio <= 0.05 → 英文或其他
```

### 语言判定规则

| 判断依据 | 结果 |
|----------|------|
| `html[lang]` 以 `zh` 开头 | 中文 |
| `html[lang]` 以 `en` 开头 | 英文 |
| 中文字符占比 > 5% | 中文 |
| 以上均否 | 英文（兜底） |

---

## 7. 会话跟踪文件结构

```
sessions/{YYYYMMDD}_{topic_short}/
├── resume_parsed.json    # 简历解析结果
├── jobs_raw.json         # 原始岗位列表
├── jobs_scored.json      # AI 评分后的岗位
├── applied.json          # 已投递记录
└── session_log.md        # 工作日志
```