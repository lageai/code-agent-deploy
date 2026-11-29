# code-agent-deploy

An agent skill that takes a local web project to a **public URL that opens**, without touching Docker, servers, firewalls or SSH.

Say *"deploy this project"* in Claude Code, Codex, Cursor, WorkBuddy or any agent that reads `SKILL.md`, and the skill makes the project deployable, sends it to the [LageSkills](https://skills.lageyun.com/) platform, waits for the build, and repairs from whatever the server reports.

Works for a single HTML page, a small internal tool, or a full management system. Node.js, Java, Python, Go, Rust, static sites, MySQL / PostgreSQL or SQLite.

## What it does

- **Prepares the project** — multi-stage Dockerfile, `deploy.manifest.json`, `/api/health` endpoint, persistent storage declarations, `0.0.0.0` + `PORT` listening, mainland-China build mirrors. Shows you the whole diff once, then asks once before touching anything.
- **Deploys and waits** — uploads, creates the build task, waits for `succeeded` or `failed`. A queued or running task is never reported as a success.
- **Repairs from evidence** — reads the real build and runtime logs, quotes the lines it based a fix on, redeploys at most 3 times, then hands the decision back to you.
- **Runs the project afterwards** — status, logs, runtime parameters, sleep and wake, backups and restore, rollback, delete, plan limits.

## Requirements

- Node.js 22 or later on the machine running the agent
- A LageSkills deploy key, set once by you in your own terminal:

```bash
appcli auth set-key
```

The skill never reads, prints or asks for that key. If `appcli` is missing, the skill installs it from the platform (`npm install -g https://console.lageyun.com/downloads/appcli`).

## Install

**skills.sh**

```bash
npx skills add lageai/code-agent-deploy
```

Install count and ranking live at https://skills.sh/lageai/code-agent-deploy

**Claude Code** — copy the skill folder into your skills directory:

```bash
git clone https://github.com/lageai/code-agent-deploy.git
cp -R code-agent-deploy/skills/code-agent-deploy ~/.claude/skills/
```

**SkillHub / 小红书 / any agent with a skill hub** — send this prompt to the agent:

> 请根据 https://skillhub.cn/install/skillhub.md，安装 `@org-5k9f212o/code-agent-deploy`。

## 中文说明

把这个仓库里的 `skills/code-agent-deploy/` 放进你的 Agent 技能目录，或者在对话里直接说"部署这个项目 / 上线这个网站 / 把它发到服务器"。技能会先改好项目（Dockerfile、`deploy.manifest.json`、健康检查），给你看一次完整 diff，确认后交给平台构建并等待结果，失败时读真实日志修，最多重试 3 次。

前提两条：本机 Node.js ≥ 22；部署密钥由你自己在终端里设一次，技能不会读、不会打印、也不会向你索取。

## Layout

```
skills/code-agent-deploy/
├── SKILL.md                     the workflow
└── references/
    ├── appcli-reference.md      commands, output fields, error codes
    ├── troubleshooting.md       what to do when a deployment fails
    ├── operations.md            status, logs, backups, rollback, delete
    ├── personal-configuration.md  where runtime values come from
    ├── stacks.md                static / Java / Python / Go / Rust / MySQL / PostgreSQL
    ├── base-images.md           FROM lines, package installs, mirrors
    └── example-nextjs-sqlite/   a complete Next.js + SQLite project that passed acceptance
```

`SKILL.md` loads only the reference it needs, when it needs it, so the body stays small and the detail stays available.

## Non-negotiables the skill enforces

- Every deployment goes through the platform via `appcli` — no SSH, no SCP, no remote Docker.
- `.env` files, keys, tokens, local databases and uploads never enter the image.
- Logs are redacted before they are shown: `Authorization`, `Cookie`, `password`, `token`, `secret`, private keys, credentials inside connection strings, anything starting with `dpk_`.
- Business code is not changed outside the checklist unless it is explained separately and you agree.

## Links

- Platform: https://skills.lageyun.com/
- Skill page (Chinese console): https://skillhub.cn/skills/org-5k9f212o/code-agent-deploy
- Version: 1.0.10
