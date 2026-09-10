# 贡献指南

感谢你对本项目的关注！本文档适用于 [@holtwood](https://github.com/holtwood) 账号下的所有仓库。

> 如果具体仓库自带 `CONTRIBUTING.md`，请以该仓库的版本为准。

## 目录

- [行为准则](#行为准则)
- [报告问题](#报告问题)
- [提交改动](#提交改动)
- [提交信息规范](#提交信息规范)
- [分支命名](#分支命名)
- [审核流程](#审核流程)

---

## 行为准则

参与本项目即表示你同意遵守我们的[行为准则](./CODE_OF_CONDUCT.md)。核心原则：

- 尊重所有贡献者
- 接受建设性批评
- 关注对社区最有利的事情

---

## 报告问题

### 报告 Bug

请使用仓库的 **Bug 报告** Issue 模板，并尽量提供：

- **可复现的最小步骤** —— 这是最关键的信息
- 实际行为 vs 期望行为
- 环境信息（操作系统、版本号、运行时版本）
- 相关日志或截图

### 提出功能建议

请使用 **功能建议** Issue 模板，说明：

- 你试图解决什么问题（而非直接描述实现方案）
- 你考虑过的替代方案
- 该功能对多少人有价值

### 报告安全漏洞

**请勿通过公开 Issue 报告安全问题**，改用 [SECURITY.md](./SECURITY.md) 中的私密渠道。

---

## 提交改动

### 准备工作

```bash
# 1. Fork 并克隆仓库
git clone https://github.com/<your-name>/<repo>.git
cd <repo>

# 2. 关联上游
git remote add upstream https://github.com/holtwood/<repo>.git

# 3. 创建功能分支
git checkout -b feat/your-feature
```

### 提交前检查

- 确认改动范围聚焦 —— **一个 PR 只做一件事**
- 如果仓库有测试，请确保通过
- 如果仓库有 lint 配置，请确保通过
- 更新受影响的文档

### 发起 Pull Request

- PR 标题遵循[提交信息规范](#提交信息规范)
- 在描述中说明**为什么**要这样改，而不只是改了什么
- 关联相关 Issue（如 `Closes #123`）

---

## 提交信息规范

本项目遵循 [Conventional Commits](https://www.conventionalcommits.org/zh-hans/)：

```
<type>(<scope>): <subject>
```

### type 取值

| type | 用途 |
|------|------|
| `feat` | 新增功能 |
| `fix` | 修复缺陷 |
| `docs` | 仅文档改动 |
| `style` | 不影响逻辑的格式调整 |
| `refactor` | 重构（既不新增功能也不修缺陷） |
| `perf` | 性能优化 |
| `test` | 测试相关 |
| `build` | 构建系统或依赖改动 |
| `ci` | CI 配置改动 |
| `chore` | 其他不修改源码或测试的杂项 |
| `revert` | 回滚此前的提交 |

### 示例

```
feat(parser): 支持嵌套条件的规则解析
fix(ci): 修正 Pages 部署的触发条件
docs(readme): 补充 Windows 环境安装说明
chore(deps): 升级 markdownlint-cli2 至 0.23.2
```

### 要点

- **subject 用祈使句**，描述"做了什么"而非"做了什么改动"
- **不要以句号结尾**
- **说明为什么**，而不只是"改了什么" —— 代码本身能说明改了什么，但说明不了动机

---

## 分支命名

| 前缀 | 用途 | 示例 |
|------|------|------|
| `feat/` | 新功能 | `feat/rule-validation` |
| `fix/` | 缺陷修复 | `fix/broken-links` |
| `docs/` | 文档改动 | `docs/install-guide` |
| `refactor/` | 重构 | `refactor/config-loader` |
| `chore/` | 杂项 | `chore/bump-deps` |

---

## 审核流程

1. 维护者会尽快查看你的 PR
2. 可能会提出修改建议 —— 请直接在原分支追加提交
3. 通过审核后由维护者合并

感谢你的贡献！
