<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/DevSucceed/.github/main/assets/logo-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/DevSucceed/.github/main/assets/logo-light.png">
  <img alt="D-Robotics" src="https://raw.githubusercontent.com/DevSucceed/.github/main/assets/logo-light.png" width="260">
</picture>

# DevSucceed

**地瓜机器人（D-Robotics）开发者成功 & AI-Native 生态基础设施**  
*Developer Success & AI-Native Ecosystem Infrastructure*

让每一位机器人与具身智能开发者，从 0 到 1 顺畅上手、从原型到量产高效成功。  
*Empowering robotics & embodied AI developers from zero-to-one onboarding to production success.*

[开发者社区 Portal](https://developer.d-robotics.cc) · [D-Robotics 官方组织](https://github.com/D-Robotics) · [团队协作指南](https://github.com/DevSucceed/.github/blob/main/CONTRIBUTING.md) · [安全规范](https://github.com/DevSucceed/.github/blob/main/SECURITY.md)

</div>

---

## 我们是谁 · About DevSucceed

**DevSucceed** 是 **D-Robotics（地瓜机器人）开发者成功与生态赋能团队** 面向工程基础设施、AI-Native 开发工具链及开源生态协作的统一阵地。

- 与官方主组织 [`D-Robotics`](https://github.com/D-Robotics)（承载平台底软、核心 SDK 与官方系统组件）形成分工互补；
- **DevSucceed** 聚焦于**开发者体验（DX）与开发者成功（Developer Success）工程化落地**：围绕 RDK 系列硬件平台，沉淀 Agent-Ready Skills、真机自动化验证（HIL）、Model Zoo 评测管线、端到端机器人参考案例与全球社区共建资产。

---

## 核心建设方向 · Core Infra & Pillars

| 模块 Pillar | 建设重点 Focus | 典型产出 Typical Artifacts |
| :--- | :--- | :--- |
| **AI-Native Skills & Tooling** | 让开发任务做到 Agent 可发现、可执行、可验证 | RDK 开发/量化/外设调试 Skills、CLI 工具链、Agent Workflows |
| **HIL & Support Automation** | 多硬件真机验证与全渠道智能开发者支持闭环 | Hardware-in-the-Loop 测试框架、自动化诊断与回归门禁、知识检索评测集 |
| **Model Zoo & Benchmarks** | 面向多芯片平台的开放模型矩阵与标准化评测 | 模型一键部署示例、精度/性能基准测试脚本、半自动量化与验收流水线 |
| **Reference Projects & Community** | 高质量可复现机器人样板与海内外生态共创 | 端到端实体机器人 Demo、课程与实战教程、RDK Challenge / DUG / 黑客松模板 |

---

## 团队协作与工程规范 · Team Onboarding & Conventions

欢迎新加入 `DevSucceed` 组织的团队成员！为保持代码资产长期可维护、可复用，请遵循以下基线约定：

### 1. 新成员入组清单 · Getting Started
- [ ] 配置本地 SSH Key / `gh` CLI。建议为个人 GitHub 账号开启**两步验证（2FA）**，当前由个人自愿启用。
- [ ] 核对本地 Git 提交身份（`user.name` / `user.email`）与组织成员信息一致
- [ ] 阅读组织级 [CONTRIBUTING.md](https://github.com/DevSucceed/.github/blob/main/CONTRIBUTING.md) 与 [SECURITY.md](https://github.com/DevSucceed/.github/blob/main/SECURITY.md)
- [ ] 接受组织邀请并确认内部协作仓的写权限。推荐从 `main` 创建分支，通过 PR 协作。

### 2. 仓库可见性与数据红线 · Visibility & Security
- **`Public` 公开仓库**：对外开源的工具链、Skills、参考案例、教程、评测脚本与社区共创项目。
- **`Private` 私有仓库**：内部自动化运维脚本、HIL 集群编排配置、未发布硬件适配、内部数据看板及受限工程设施。
- **零泄密红线**：严禁向任何仓库（尤其是公开仓库）提交 API Key、访问 Token、内网域名/IP、未脱敏客户信息或内部商业机密文档。

### 3. 仓库命名与交付标准 · Naming & Quality Bar
- **命名规范**：统一使用小写连字符 `kebab-case`，语义清晰，如 `rdk-skills`、`hil-runner`、`model-bench`、`demo-microduck`，并完善仓库 Description 与 Topics。
- **交付验收“三件套”**：
  1. **可用交付物**：每个仓库均提供结构完整的 `README.md`（定位、适用硬件/镜像版本、Quick Start）。
  2. **非作者可复现**：明确环境依赖与验证命令，确保团队其他成员或外部开发者按文档可直接跑通。
  3. **明确维护责任人**：通过 `CODEOWNERS` 或 README 注明维护者，确保 Issue 与 PR 有持续响应。

---

## 相关链接 · Ecosystem Links

- [RDK Skills 能力广场](https://devsucceed.github.io/rdk-skills/#catalog)
- **地瓜机器人开发者社区**：https://developer.d-robotics.cc
- **D-Robotics 官方主组织**：https://github.com/D-Robotics
- **组织协作与贡献指南**：[CONTRIBUTING.md](https://github.com/DevSucceed/.github/blob/main/CONTRIBUTING.md)
- **安全与敏感信息规范**：[SECURITY.md](https://github.com/DevSucceed/.github/blob/main/SECURITY.md)
