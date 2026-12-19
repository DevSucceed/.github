# Security & Data Hygiene Policy · 安全与敏感信息规范

## 敏感信息红线 · Secret & Data Hygiene

所有在 `DevSucceed` 组织下开发的成员与贡献者，必须遵守以下安全底线：

1. **严禁明文提交凭据**：不得将任何 API Key、Access Token、SSH 私钥、密码、Webhook Secret 或 `.env` 敏感配置提交到 Git 历史中。
2. **保护私有与客户信息**：不得在公开仓库、Issue 或 PR 中暴露内部系统地址、未公开发布的硬件规格、客户私有数据或内部商业文档。
3. **强制开启 2FA**：所有组织成员必须为 GitHub 账号启用两步验证（Two-Factor Authentication）。
4. **误提交应急处理**：若不慎将敏感凭据推送到仓库，请**第一时间吊销/轮换对应凭据**，随后清理 Git 历史并通知组织管理员。

## 漏洞上报 · Reporting a Vulnerability

如在 `DevSucceed` 公开仓库中发现安全隐患或敏感信息泄露，请**不要直接提交公开 Issue**，建议通过 GitHub Security Advisories（Private Vulnerability Reporting）或直接联系组织管理员进行私密上报，我们将在收到后尽快评估与修复。
