# 公司工程规范

这里集中维护可供公司各项目引用的通用工程规范。规范以 Markdown 编写，尽量保持独立、可链接，并注明适用范围；项目可以在此基础上补充业务约束。

## 规范目录

| 规范文档 | 适用范围 | 内容概要 |
| --- | --- | --- |
| [Annil 小程序开发规范](annil-mini-program-guidelines.md) | 基于 `annil` npm 包开发的微信小程序项目 | 跨项目通用的开发约束、任务路由与验证 |

## 规范引用

1. 在根目录执行以下命令，将本仓库作为子模块(`git submodule`)加入到 `docs/hry-docs` 目录。
```bash
git submodule add git@github.com:missannil/hry-docs.git docs/hry-docs
```
 
2. 在项目根目录下的 `AGENTS.md` 中引用 Annil 小程序开发规范。例如
```md AGENTS.md
## 通用规范
- 本项目遵循 Annil 小程序开发规范，详细约定见子模块本地文件：@docs/hry-docs/annil-mini-program-guidelines.md
```

> **兼容性提示**：@ 是主流 Agent 工具的按需加载语法。若所用工具不解析 @ 符号，请改用自然语言明确指示，例如：“当涉及 Annil 小程序开发时，请使用工具读取 docs/hry-docs/annil-mini-program-guidelines.md 文件并遵循其中的规范。”

> **注意**：克隆包含子模块的项目时，请使用 `git clone --recurse-submodules <仓库地址>`，或在克隆后执行 `git submodule update --init`，以确保规范文档被正确拉取到本地。