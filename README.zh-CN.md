# Project Experience Skills

这是一组从真实开发故障和运维事故中提炼的项目级 Agent Skills，目标是把具体问题、修复过程、设计取舍和验证方法整理成跨项目可复用的经验。

Skill 正文为英文，本文件是中文概览。英文版本是规范版本；详细内容见 [README.md](README.md)、[VALIDATION.md](VALIDATION.md) 和 [RESEARCH.md](RESEARCH.md)。

## 两个独立 Skill

| Skill | 适用场景 | 不适用 |
|---|---|---|
| `development-experience` | 较重要的软件开发，以及共享组件、设计 token、契约检查等定向修改：架构边界、共享契约、权限和数据语义、工具脚本、验证设计 | 没有共享契约的简单孤立改动、纯内容工作、生产事故响应 |
| `ops-incident-response` | 生产运维和事故：发布与回滚、服务器访问、凭据和权限、备份、健康检查、失陷排查 | 普通功能开发、UI/设计工作 |

开发任务和线上事故的触发条件、证据要求、失败代价不同，所以拆成两个 Skill，而不是做成一个大而全的入口。

## 已验证的运行时

当前只验证了 **DSH 0.4.0-rc.2**。它的项目级 Skill 目录是：

```text
.dsh/skills/<name>/SKILL.md
.agents/skills/<name>/SKILL.md
```

本仓库是一个集合，根目录没有 `SKILL.md`。不要整个仓库复制到 `.dsh/skills/`，要复制 `skills/` 下面的单个 Skill 目录。

Claude Code、Cursor、Codex 等其他 Agent Skills 客户端可能使用不同的安装目录或打包方式。它们可能能读取相同格式的 Markdown，但安装和触发没有在本仓库验证；请按对应运行时文档安装。

## 在 DSH 项目中安装

在消费项目根目录执行（POSIX shell）：

```sh
mkdir -p .dsh/skills
cp -R /path/to/project-experience-skills/skills/development-experience .dsh/skills/
cp -R /path/to/project-experience-skills/skills/ops-incident-response .dsh/skills/
```

PowerShell：

```powershell
New-Item -ItemType Directory -Force .dsh\skills | Out-Null
Copy-Item -Recurse -LiteralPath C:\path\to\project-experience-skills\skills\development-experience -Destination .dsh\skills\
Copy-Item -Recurse -LiteralPath C:\path\to\project-experience-skills\skills\ops-incident-response -Destination .dsh\skills\
```

目录名必须和 Skill 的 `name` 一致。两个 Skill 可以分别安装，不需要全局安装。

## 内容结构

```text
SKILL.md              触发、权威来源、工作流、安全规则、references 路由
references/           设计决策、失败案例、规范，按需加载
```

主文件保持精简，详细案例放在 references 中，避免每次加载整本知识库。

`development-experience` 还包含：

```text
references/design-decisions.md       架构与设计决策
references/failure-lessons.md        真实失败与验证教训
references/norms.md                  权限、HTTP 语义、验证、样式、文档规范
references/unresolved-field-notes.md 尚未确认根因的现场线索，只用于诊断和复现
```

最后一份文件不是已验证规则。其中案例的根因仍未确立；使用前必须复现并核对当前项目材料。

## 证据与范围

- 公开内容已去除源项目名、路径、角色、域名、凭据和项目专属命令。
- 经验区分已验证记录、field-reported 教训和未解决线索；未解决线索不会作为规则使用。
- 项目文档、ADR、测试、运行手册和当前系统状态始终优先于 Skill。
- 项目没有某项能力时，不要因为 Skill 提到它而新增认证、权限、路由、后台或其他系统。
- 没有运行过的检查、不可用的前置条件、未完成的验证，必须明确写成未验证。

详细测试结果和边界见 [VALIDATION.md](VALIDATION.md)。
