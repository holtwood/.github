# .github

[@holtwood](https://github.com/holtwood) 账号的默认社区健康文件和 Issue / PR 模板。

当某个仓库没有自己的同名文件时，GitHub 会回退到本仓库查找。因此这里的内容是账号级兜底默认值。

优先级：**仓库自带文件 > 本仓库默认文件**。如果某个项目已经定义了自己的 `CONTRIBUTING.md` 或 Issue 模板，以项目自己的为准。

## 文件

| 文件 | 作用 |
|------|------|
| [`CONTRIBUTING.md`](./CONTRIBUTING.md) | 贡献指南 |
| [`SECURITY.md`](./SECURITY.md) | 安全漏洞报告方式 |
| [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md) | 贡献者行为准则 |
| [`.github/ISSUE_TEMPLATE/`](./.github/ISSUE_TEMPLATE/) | Issue 表单模板 |
| [`.github/PULL_REQUEST_TEMPLATE.md`](./.github/PULL_REQUEST_TEMPLATE.md) | PR 描述模板 |

## 修改注意

这里的改动会影响账号下所有没有自带对应文件的仓库。内容必须对工具库、文档站和配置仓库都通用；只适合单个项目的规则不要写到这里。
