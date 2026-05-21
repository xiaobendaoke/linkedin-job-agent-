---
name: linkedin-job-agent
description: |
  在领英（LinkedIn）上搜索并投递外企实习岗位的 Skill。
  使用浏览器自动化（Playwright）完成登录、搜索、AI 匹配评分、Easy Apply、
  官网投递和投递跟踪。
  当用户提到"投递"、"实习"、"LinkedIn"、"领英"、"找工作"、"外企"等关键词时触发。
  使用前用户需将简历（resume.pdf 或 resume.docx）放在当前工作目录。
---

# LinkedIn 外企实习投递 Agent

领英外企实习搜索、AI 匹配评分与半自动化投递。

---

## 7 阶段工作流

```
Phase 1: 简历解析        → 读取当前目录简历(PDF/Word) → AI提取技能/经历
Phase 2: 领英登录        → 打开 linkedin.com → 用户手动登录 → 等待确认
Phase 3: 搜索岗位        → 按用户关键词搜索实习 → 提取岗位列表+Easy Apply标识
Phase 4: AI筛选评分      → 岗位描述 vs 简历 → 匹配度评分 → 排序推荐
Phase 5: Easy Apply      → 用户确认后自动填写表单并投递
Phase 6: 官网投递        → 跳转官网 → 检测中/英文 → 对应语言填写并提交
Phase 7: 跟踪记录        → 已投递岗位记录到本地 → 去重管理
```

---

## Phase 1: 简历解析

### 目标
扫描当前工作目录，找到简历文件（`resume.pdf` 或 `resume.docx`），提取文本内容供 AI 分析。

### 执行步骤

1. **查找简历文件**
   ```
   使用 glob 工具搜索当前目录下的简历文件：
   - 优先匹配顺序: resume.pdf > resume.docx > *.pdf > *.docx
   ```

2. **读取简历内容**
   - **PDF 格式**: 使用 `read` 工具（原生支持 PDF 文字提取）
   - **DOCX 格式**: 使用 `bash` 执行 python3 脚本，用 `python-docx` 提取所有段落文本

   ```python
   # docx 提取脚本（由 bash 执行）
   from docx import Document
   doc = Document("resume.docx")
   text = "\n".join([p.text for p in doc.paragraphs if p.text.strip()])
   print(text)
   ```

3. **AI 结构化提取**
   ```
   将简历文本交给 AI，提取为结构化信息：
   {
     "name": "姓名",
     "email": "邮箱",
     "phone": "电话",
     "linkedin": "领英URL",
     "education": [
       {"school": "学校", "degree": "学位", "major": "专业", "period": "时间"}
     ],
     "skills": ["技能1", "技能2", ...],
     "experience": [
       {"company": "公司", "title": "职位", "period": "时间", "description": "描述"}
     ],
     "projects": [{"name": "项目名", "description": "描述", "tech": ["技术栈"]}],
     "languages": ["语言1", "语言2"]
   }
   ```

4. **保存到会话文件**
   ```
   写入 sessions/{YYYYMMDD}_{topic}/resume_parsed.json
   ```

---

## Phase 2: 领英登录

### 目标
通过 Playwright 浏览器打开 LinkedIn 登录页，让用户手动完成登录。

### 执行步骤

1. **打开领英登录页**
   ```
   playwright_browser_navigate(
     url: "https://www.linkedin.com/login"
   )
   ```

2. **等待用户登录**
   ```
   循环执行 playwright_browser_snapshot()，检测以下任一条件确认登录成功：
   - 当前 URL 变为 "https://www.linkedin.com/feed/" 或包含 "feed"
   - 页面中出现用户头像/导航栏（可通过 evaluate 检查 document.cookie 中的 li_at）
   - 页面中不再出现登录表单元素
   ```

3. **登录确认**
   - 向用户确认："是否已成功登录 LinkedIn？"
   - 如果用户说"是"，进入 Phase 3
   - 如果用户说"未登录成功"或"需要帮助"，协助解决（检查网络、验证码、2FA 等）

4. **保存会话 Cookie（可选）**
   ```
   使用 playwright_browser_evaluate 获取 cookie，
   方便同一会话内后续操作不重复登录
   ```

---

## Phase 3: 搜索岗位

### 目标
根据用户提供的搜索方向和关键词，在领英上搜索实习岗位。

### 输入
- 用户的搜索方向（如 "后端开发"）
- 搜索关键词（如 "software engineer intern 2026"）
- 简历中提取的技能信息（可辅助扩展关键词）

### 搜索 URL 结构

```yaml
base_url: "https://www.linkedin.com/jobs/search/"
参数:
  keywords:  用户提供的关键词（URL 编码）
  location:  "" （不限定地点）
  f_E:       "1,2"  # 1=实习, 2=入门级
  f_TPR:     "r86400"  # 最近 1 天（可选，r604800=7天）
  f_WT:      "2,3"  # 2=远程, 3=混合（可选）
  distance:  "0"  # 不限距离
```

### 搜索执行步骤

1. **构建搜索 URL**
   ```
   将用户关键词进行 URL 编码后替换到搜索 URL 中。
   如果用户未提供具体关键词，根据用户的"方向"由 AI 生成 3-5 个搜索关键词。
   ```

2. **导航到搜索页**
   ```
   playwright_browser_navigate(url: 构建后的搜索URL)
   ```

3. **提取岗位列表**
   ```
   使用 playwright_browser_snapshot() 获取页面结构，
   对每个岗位提取：
   {
     "job_id": "领英内部ID",
     "title": "岗位标题",
     "company": "公司名称",
     "location": "地点",
     "posted": "发布时间",
     "applicants": "申请人数",
     "is_easy_apply": true/false,  # 通过查找"Easy Apply"按钮判断
     "url": "岗位详情URL",
     "description_snippet": "描述摘要"
   }
   ```

4. **翻页获取更多**
   ```
   使用 playwright_browser_click 点击"下一页"，重复提取。
   建议每页 25 条，最多取 4 页（共 100 条）。
   ```

5. **保存到文件**
   ```
   sessions/{YYYYMMDD}_{topic}/jobs_raw.json
   ```

---

## Phase 4: AI 筛选评分

### 目标
对搜索到的所有岗位，AI 分析岗位描述与用户简历的匹配程度，按匹配度排序。

### 执行步骤

1. **逐个进入岗位详情页**
   ```
   对 Phase 3 提取的每个岗位：
   1. playwright_browser_navigate(url: 岗位详情URL)
   2. playwright_browser_snapshot() 获取完整描述
   3. 提取全部描述文本
   ```

2. **AI 匹配评分**

   ```
   用户简历信息: {{resume_parsed.json 的结构化内容}}

   当前岗位分析:
   - 标题: {{title}}
   - 公司: {{company}}
   - 地点: {{location}}
   - 描述: {{full_description}}

   评分维度（各 1-5 分）:
   1. 技能匹配度：岗位所需技能与简历技能的重合程度
   2. 经验匹配度：岗位要求的经验年限与简历经历的匹配程度
   3. 教育匹配度：岗位要求的专业/学历与简历教育的匹配程度
   4. 语言匹配度：岗位语言要求与用户语言能力的匹配程度
   5. 综合匹配度：整体考虑后的推荐程度

   输出格式:
   ```json
   {
     "job_id": "",
     "title": "",
     "company": "",
     "score": 4.5,
     "max_score": 5.0,
     "recommendation": "强烈推荐" / "推荐" / "一般" / "不推荐",
     "reason": "简短推荐理由（一句话）",
     "is_easy_apply": true/false,
     "url": ""
   }
   ```
   ```

3. **排序与过滤**
   - 按 score 降序排列
   - 过滤掉评分 < 2.5 的岗位
   - 将 Easy Apply 岗位排在前面

4. **展示给用户**

   ```
   共找到 {N} 个匹配岗位，以下为 Top 15：

   ── Easy Apply ──
   #1  ⭐⭐⭐⭐⭐  Google - SWE Intern (4.8分)
       "后端技能高度匹配，Golang/Java 均为必需技能"
   #2  ⭐⭐⭐⭐    Meta - Backend Intern (4.2分)
       "Python/系统设计经验匹配"

   ── 官网投递 ──
   #3  ⭐⭐⭐⭐    Stripe - Backend Intern (4.0分)
       "Rust/分布式系统经验相关"
   ...

   请选择要投递的岗位编号（输入编号/多个编号用逗号隔开/输入 all 全部投递/输入 skip 跳过）：
   ```

---

## Phase 5: Easy Apply

### 目标
对用户选中的 Easy Apply 岗位，自动填写表单并提交。

### 执行步骤

1. **导航到岗位详情页**
   ```
   playwright_browser_navigate(url: 岗位URL)
   ```

2. **点击 "Easy Apply"**
   ```
   playwright_browser_click(target: "Easy Apply 按钮")
   等待弹窗/表单加载
   ```

3. **逐页填写表单**

   ```
   使用 playwright_browser_snapshot() 识别表单字段类型：

   常见字段映射规则:
   - 姓名/First Name/Last Name → 从简历结构化数据中提取
   - 邮箱/Email → 从简历提取
   - 电话/Phone → 从简历提取
   - 简历上传 → playwright_browser_file_upload(path: 当前目录的简历文件)
   - 其他 LinkedIn 已存信息 → 通常已预填，跳过

   自定义问题/Q&A → 使用 AI 根据简历信息生成回答，然后:
   - 单行文本: playwright_browser_fill_form / playwright_browser_type
   - 下拉菜单: playwright_browser_select_option
   - 复选框: playwright_browser_click
   ```

4. **逐页提交**
   ```
   每填写完一页，点击 "Next" 或 "Review" 按钮
   最后一页点击 "Submit" 或 "Submit application"
   ```

5. **确认结果**
   ```
   检查提交后的页面：
   - 出现 "Application submitted" / "提交成功" 等文字 → 投递成功
   - 出现错误提示 → 记录错误信息，询问用户是否手动处理
   ```

6. **记录投递结果**
   ```
   {
     "job_id": "",
     "company": "",
     "title": "",
     "type": "easy_apply",
     "status": "submitted" / "failed",
     "error": "",
     "timestamp": "2026-05-21T10:30:00"
   }
   ```

---

## Phase 6: 官网投递

### 目标
对用户选中的需要跳转官网投递的岗位，打开官网申请页面，检测语言后对应填写提交。

### 执行步骤

1. **获取官网申请链接**
   ```
   在岗位详情页面找到 "Apply externally" / "在外部网站申请" 等按钮或链接
   playwright_browser_click(target: "外部申请按钮")
   或从页面元素中提取出站 URL
   ```

2. **导航到官网申请页**
   ```
   如有新标签页打开:
     playwright_browser_tabs(action: "list")
     playwright_browser_tabs(action: "select", index: 新标签页索引)
   否则:
     playwright_browser_navigate(url: 官网URL)
   ```

3. **检测页面语言**

   ```
   方法一（优先）: 检测 HTML lang 属性
   playwright_browser_evaluate(
     function: "() => document.documentElement.lang || ''"
   )

   方法二（兜底）: 检测页面内容中的中文字符占比
   playwright_browser_evaluate(
     function: "() => { const t = document.body.innerText.substring(0,1000); const c = (t.match(/[\\u4e00-\\u9fff]/g) || []).length; return c / t.length; }"
   )

   判定规则:
   - lang 属性以 "zh" 开头 或 中文字符占比 > 5% → 中文
   - 否则 → 英文
   ```

4. **按对应语言填写表单**

   **中文站点** — 所有填写内容用中文：
   ```
   playwright_browser_snapshot() 识别字段
   
   字段映射:
   - 姓名 / 姓 / 名 → 中文姓名
   - 手机 / 电话 → 手机号
   - 电子邮箱 / Email → 邮箱
   - 教育经历 / 毕业院校 → 中文填写学校名称和专业
   - 个人简介 / 自我介绍 / Cover Letter → AI 根据简历生成中文版本
   - 简历上传 → playwright_browser_file_upload
   ```

   **英文站点** — 所有填写内容用英文：
   ```
   playwright_browser_snapshot() 识别字段
   
   字段映射:
   - First Name / Last Name → 拼音/英文名
   - Email → 邮箱
   - Phone → 电话
   - Education → 英文填写学校名称和专业
   - Cover Letter / Additional Info → AI 根据简历生成英文版本
   - Resume/CV → playwright_browser_file_upload
   ```

   注意：如果官网是 Workday、Greenhouse、Lever 等常见 ATS，字段通常较为标准化，可参考 `references/linkedin-nav.md` 中的常见 ATS 字段映射。

5. **提交申请**
   ```
   逐一填写所有必填字段 → 点击 Submit / 提交 / 发送
   确认提交成功（页面跳转到感谢页或出现成功提示）
   ```

6. **关闭官网标签页**，回到领英搜索页
   ```
   playwright_browser_tabs(action: "close")
   ```

7. **记录投递结果**
   ```
   {
     "job_id": "",
     "company": "",
     "title": "",
     "type": "external",
     "website": "官网域名",
     "language": "zh" / "en",
     "status": "submitted" / "failed",
     "error": "",
     "timestamp": "2026-05-21T10:30:00"
   }
   ```

---

## Phase 7: 跟踪记录

### 目标
管理投递历史，支持去重和后续状态更新。

### 目录结构
```
sessions/
└── {YYYYMMDD}_{topic_short}/
    ├── resume_parsed.json       # 简历解析结果
    ├── jobs_raw.json            # 搜索到的原始岗位
    ├── jobs_scored.json         # AI 评分结果
    ├── applied.json             # 已投递岗位记录
    └── session_log.md           # 会话日志
```

### 去重逻辑
```
每次投递前，检查 applied.json 中是否已有相同 job_id 或 (company + title) 组合。
如果已存在，跳过并提示用户"该岗位已投递过"。
```

### applied.json 格式
```json
[
  {
    "job_id": "123456",
    "company": "Google",
    "title": "Software Engineer Intern",
    "location": "Mountain View, CA",
    "type": "easy_apply",
    "status": "submitted",
    "language": "en",
    "score": 4.8,
    "applied_at": "2026-05-21T10:30:00",
    "note": ""
  }
]
```

### 后续操作
- 每轮投递结束后，显示总结：
  ```
  === 本轮投递总结 ===
  成功投递: 5 个（3 个 Easy Apply + 2 个官网）
  失败: 1 个（XX公司 - 原因: 需要额外资料）
  已投递总数: 12 个（历史累计）
  ```
- 询问用户是否继续搜索下一批岗位

---

## 通用指南

### 错误处理
| 问题 | 处理方式 |
|------|---------|
| 简历文件不存在 | 提示用户将简历放在当前目录，命名为 resume.pdf 或 resume.docx |
| LinkedIn 登录超时 | 询问用户是否遇到验证码/2FA，等待用户完成 |
| Easy Apply 表单不识别 | 截图给用户，询问是否手动填写 |
| 官网提交失败 | 记录错误，提供给用户官网链接手动处理 |
| 网络超时/页面加载慢 | 等待 5 秒后重试，最多 3 次 |

### 安全说明
- 不存储用户的 LinkedIn 密码
- 不在日志中记录任何密码或敏感信息
- 所有操作在用户可控范围内执行
- 每次投递前需要用户确认

### AI 提示词要点
- 简历解析：严格从文本提取，不编造信息
- 匹配评分：公正客观，说明评分理由
- 表单填写：从简历提取真实信息，不编造
- Cover Letter 生成：基于简历真实经历生成

### 调用示例

```
用户: 帮我投外企实习，方向是全栈开发，关键词 "full stack intern 2026"
执行:
  1. 扫描当前目录找到 resume.pdf → 解析 → AI 提取技能
  2. 打开 LinkedIn → 等用户登录
  3. 搜索 "full stack intern 2026" → 提取 100 条
  4. AI 评分 → 展示 Top 15
  5. 用户选 → Easy Apply 自动投 → 官网检测语言 → 填写提交
  6. 记录跟踪

用户: 继续投下一批
执行:
  3-6 重复（跳过 1-2）
```