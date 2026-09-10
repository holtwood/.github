# .github

本仓库存放 [@holtwood](https://github.com/holtwood) 账号下所有仓库的**默认社区健康文件**与 **Issue / PR 模板**。

## 它是如何生效的

GitHub 在某个仓库缺少社区健康文件时，会自动回退到本账号的 `.github` 仓库查找。因此这里的内容会作为**兜底默认值**应用到所有未自带同名文件的仓库。

优先级：**仓库自带文件 > 本仓库的默认文件**

如果某个仓库已经定义了自己的 `CONTRIBUTING.md` 或 Issue 模板（例如 [awesome-cursorrules-zh](https://github.com/holtwood/awesome-cursorrules-zh)），则**以该仓库自己的为准**，本仓库不会覆盖它。

## 包含的文件

| 文件 | 作用 |
|------|------|
| [`CONTRIBUTING.md`](./CONTRIBUTING.md) | 贡献指南：如何报告问题、提交 PR、遵循什么规范 |
| [`SECURITY.md`](./SECURITY.md) | 安全政策：如何私密报告安全漏洞 |
| [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md) | 贡献者行为准则 |
| [`.github/ISSUE_TEMPLATE/`](./.github/ISSUE_TEMPLATE/) | Issue 表单模板 |
| [`.github/PULL_REQUEST_TEMPLATE.md`](./.github/PULL_REQUEST_TEMPLATE.md) | PR 描述模板 |

## 修改说明

本仓库的改动会立即影响账号下所有未自带对应文件的仓库。修改前请确认内容对**所有项目**（工具库、文档站、配置仓库）都通用，避免写入只适用于单个项目的内容。
