# Contributing to DevSucceed · 协作与贡献指南

感谢参与 **DevSucceed**（D-Robotics 开发者成功 & AI-Native 生态基建）的共建！无论是团队内部成员还是外部开源贡献者，以下规范适用于组织下的所有仓库。

---

## 1. 创建新仓库规范 · Repository Setup

新建仓库时，请按以下清单完成初始化：

- **命名**：统一使用小写连字符 `kebab-case`（例：`rdk-skills`、`hil-test-runner`、`rdk-demo-vla`）。
- **可见性**：
  - 面向开发者的工具、Skills、案例、文档、Benchmark → `Public`
  - 内部运维基础设施、未发布硬件适配、内部配置与分析脚本 → `Private`
- **基础文件**：
  - `README.md`：包含项目简介、适用硬件/系统环境、安装与 Quick Start、示例输出、维护者信息
  - `LICENSE`：公开仓库必须明确开源协议（默认推荐使用 Apache-2.0 或 MIT）
  - `.gitignore`：排除编译产物、模型权重缓存、本地 `.env` 与密钥文件
  - `CODEOWNERS`：明确模块负责人

---

## 2. 分支与提交规范 · Branching & Commits

- 主分支统一使用 `main`，保持随时可构建、可运行。
- 功能开发与修复请从 `main` 切出短生命周期分支：
  - `feat/<topic>`：新功能 / 新 Skill / 新案例
  - `fix/<topic>`：缺陷修复
  - `docs/<topic>`：文档与教程更新
  - `chore/<topic>`：CI、依赖与工程杂项
- 推荐使用 [Conventional Commits](https://www.conventionalcommits.org/) 提交风格：
  - `feat(skills): add camera bring-up verification workflow`
  - `fix(hil): handle board reboot timeout gracefully`
  - `docs(readme): add RDK X5 quickstart commands`

---

## 3. Pull Request 与复现要求 · PR & Verification

提交 PR 前请自检：

1. **可复现验证**：在 PR 描述中写明测试环境（硬件型号、系统/SDK 版本）及实际运行结果。
2. **代码与敏感信息检查**：确认未误提交密钥、Token、私有配置或大体积临时文件。
3. **小步提交、清晰评审**：单次 PR 尽量聚焦一个主题，由至少 1 位维护者 Review 后合入。

---

## 4. 社区行为准则 · Code of Conduct

我们倡导开放、务实、互相尊重的工程协作氛围：聚焦技术事实与开发者体验，欢迎任何建设性的 Issue、讨论与 PR。
