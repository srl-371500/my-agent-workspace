# Agent Sandbox Toolkit

A one-shot, local PowerShell setup that makes AI coding agents in your IDE behave:
it injects project rules into **Trae / VS Code (Copilot) / Cursor / Claude Code**, installs a
**pre-commit audit that blocks leaked API keys**, and keeps an **LLM-summarized project memory log**.

No service, no account, no cloud — everything runs from the repo root on Windows.

---

## What it does

| Module | What happens |
| --- | --- |
| **Rule injector** | Merges `src/01_memory_core/.trae/rules/*.md` into `.trae/rules/memory-agent.md`, `.vscode/copilot-instructions.md`, `.cursorrules`, `CLAUDE.md`, and appends the same block to any existing `claude` / `cursor` / `codex` / `agent` config file it finds. |
| **Git defender** | Binds `git config core.hooksPath src/02_git_defender/githooks`. The hook runs a 4-step audit on staged content and **fails the commit** if anything is off. |
| **Memory core** | `MEMORY.md` is the active log. Once it grows past 5 entries, `archive_chronicle.py` summarizes the old ones with an LLM and moves them to `CHRONICLE.md`. |
| **Proxy-free fetcher** | `crawl_test.py` fetches overseas sites with the Python standard library (`urllib`), so verification works without a system proxy. |

### The pre-commit audit

`src/02_git_defender/githooks/pre-commit-audit.py`, four steps:

1. **Secrets scan** — regex match on staged text for `sk-…`, `api_key=`, `secret_key=`,
   `password=`, `Bearer …`, `LLM_API_KEY=`, private keys. Placeholder values are whitelisted;
   a real-looking hit blocks the commit.
2. **Syntax check** — `py_compile` every staged `.py` file.
3. **Animation analysis** — summarize animations in staged `.html` files.
4. **Archive chronicle** — roll over the memory log (runs only when steps 1–2 pass).

## Requirements

- Windows + PowerShell
- Python 3.10+ (the script creates its own `.venv`)
- Only runtime dependency: `python-dotenv`
- Optional: Playwright Chromium (installed into a repo-local folder by the script)

## Quick start

```powershell
# 1. deploy: create venv, inject rules, bind git hooks, prepare .env
powershell -ExecutionPolicy Bypass -File .\setup.ps1

# 2. put your key in .env (git-ignored)
#    LLM_API_KEY=...

# 3. verify
.\.venv\Scripts\python.exe src/01_memory_core/crawl_test.py
```

Uninstall with `.\uninstall.ps1` (or `uninstall.bat`).

## Layout

```
setup.ps1                     one-shot deploy
uninstall.ps1                 clean removal
.cursorrules / CLAUDE.md      injected rule targets
src/01_memory_core/           memory log, chronicle archiver, crawler, utils
src/02_git_defender/githooks/ pre-commit hook + audit script
docs/                         spec and project notes
```

## Supported agents

Trae · VS Code / Copilot · Cursor · Claude Code (and any tool that reads a markdown rule file)

## Stack

PowerShell (deploy) · Python standard library + python-dotenv · Markdown rule files

## Docs

- [Spec](docs/SPEC.md)
- [Project memory](docs/MEMORY.md)

---

# 中文说明

> 一个能让你的 IDE AI 助手瞬间变聪明、守规矩、不写乱码、不泄露密钥的本地一键式配置外挂包。

## 快速开始

### 1. 一键部署
```powershell
powershell -ExecutionPolicy Bypass -File .\setup.ps1
```

### 2. 配置 API Key
编辑根目录下的 `.env` 文件，填入你的 LLM API Key。

### 3. 验证安装
```powershell
.\.venv\Scripts\python.exe src/01_memory_core/crawl_test.py
```

## 4 大核心功能

| 功能 | 说明 |
|------|------|
| **一键注入** | 自动向 Trae/VS Code/Cursor/Claude Code 写入 AI 行为规范 |
| **安全隔离** | 确保 `.env` 密钥永远不会被误提交到 GitHub |
| **Git 钩子** | 提交前自动检查是否包含密钥 |
| **免代理抓取** | 无需代理即可抓取海外网站 |

## 项目结构

```
├── setup.ps1          ← 一键启动
├── uninstall.ps1      ← 一键卸载
├── .env               ← 本地配置（已 Git 忽略）
├── docs/              ← 文档
├── src/               ← 核心代码
└── tests/             ← 测试集
```

## 支持的 IDE

- Trae
- VS Code / Copilot
- Cursor
- Claude Code

## 技术栈

- PowerShell（部署脚本）
- Python 标准库（urllib）
- python-dotenv（唯一依赖）
- Markdown（规则文件）

## 详细文档

- [产品规格说明书](docs/SPEC.md)
- [项目记忆](docs/MEMORY.md)

---

*版本：MVP 1.0*
