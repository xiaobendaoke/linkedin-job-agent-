# Security Policy - LinkedIn Job Agent

## 安全承诺

本 Skill 高度重视用户隐私和数据安全。以下是我们的安全设计和最佳实践。

---

## 数据安全

### 不收集的信息
- 不存储 LinkedIn 密码
- 不记录键盘输入或表单数据到外部
- 不向任何第三方发送数据

### 本地存储
- 所有数据存储在本地 `sessions/` 目录
- 投递记录仅包含岗位信息（不包含密码/token）
- 用户可以随时删除 `sessions/` 目录清除所有数据

---

## 浏览器自动化安全

- 仅通过用户已配置的 Playwright MCP 控制浏览器
- 网络访问限制为：
  - `linkedin.com` 及其子域名
  - 目标公司的官方 ATS 系统（Greenhouse, Lever, Workday 等）
- 禁止访问 `file://` 协议和 `localhost`

---

## 使用建议

1. **简历文件**：使用完毕后及时删除当前目录的简历副本
2. **会话管理**：定期清理 `sessions/` 目录
3. **浏览器**：使用后登出 LinkedIn 账号
4. **公开分享**：上传到 GitHub 前确保 `.gitignore` 已排除简历文件和 `sessions/` 目录

---

## 报告安全问题

如发现安全漏洞，请通过 GitHub Issues 报告，不要公开发布未修复的漏洞细节。