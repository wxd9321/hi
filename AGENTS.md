# AGENTS.md

本仓库为占位项目，仅包含 `README.md`（内容为 `# hi`），无应用代码、依赖清单或可运行服务。

## Cursor Cloud specific instructions

### 仓库状态

- **无** `package.json`、`requirements.txt`、`go.mod` 等依赖文件
- **无** `Makefile`、`docker-compose.yml`、CI 配置或测试套件
- **无** 需要启动的后端、前端或数据库服务

### 开发环境

Cloud Agent VM 已具备常用工具（如 Node.js、Python、Git）。克隆本仓库后无需安装额外依赖。

### 常用命令

| 操作 | 命令 |
|------|------|
| 查看项目说明 | `cat README.md` |
| 检查 Git 状态 | `git status` |

### 若需添加真实应用

在引入代码与依赖后，请在本节补充：包管理器安装命令、开发服务器启动方式、lint/测试命令，以及必须联动的外部服务（数据库、缓存等）。
