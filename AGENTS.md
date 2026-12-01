工作前请牢记[《开发守则》](docs/开发守则.md)

使用以下模板撰写文档以保证人类可读性：
- 创建SPEC文档时，使用[spec文档模板](docs/模板/spec文档模板.md)撰写。
- 提交PR时，使用[pr描述模板](docs/模板/pr描述模板.md)撰写PR描述，确保PR的目的、改动内容、改动范围、关键调用链和验证方法清晰可读。
- AI 审查或复审 PR 时，必须读取并执行仓库内的 [PR 审查技能](docs/模板/skills/pr-review-report/SKILL.md)。它是 AI 执行项目 PR 审查的唯一流程标准，并要求按 [PR 审查结论模板](docs/模板/pr审查结论模板.md)撰写报告。

## 仓库架构

本仓库是 AgentLuo（洛天依对话 Agent）项目：一个服务端 + 多个客户端（桌面 / CLI / 移动端），客户端通过 HTTP / WebSocket 使用服务端；角色认知、对话与记忆、世界任务运行在服务端。

| 子项目 | 职责与技术 | 入口 |
| --- | --- | --- |
| `server/` | Python / FastAPI 服务端：角色运行时、对话、技能、持久化、世界任务、管理接口 | `server/server_main.py`、`server/src/server_runtime.py` |
| `client/` | Python / PySide6 桌面客户端：窗口、Live2D、消息收发、音频播放 | `client/main.py` |
| `cli-client/` | 无 GUI 命令行客户端：注册、登录、历史、聊天、回复与场景判定 | `cli-client/cli.py` |
| `app/` | Expo / React Native 移动客户端（当前重点 Android），Live2D 通过 WebView | `app/app/_layout.tsx`、`app/app/index.tsx` |
| 管理控制台 | 服务端附带的 Web 前端（配置、账号、运行时管理），不是角色聊天客户端 | `server/res/admin_ui/` |

`server/src/` 主要模块：`domain`（共享契约）、`web`（HTTP / WS 入口）、`application`（应用用例）、`adapter`（信道语义转换）、`stage`（交互生命周期与时序）、`agent`（认知与技能）、`agent_runtime`（角色装配）、`infrastructure`（模型 / 存储 / 媒体 / 配置）、`world`（世界任务与采集）；组合根为 `server_runtime.py`。

运行时消息链：客户端 → `web.websocket` → `adapter.websocket` → `ChatStage` → `Agent.handle_stimulus` → 计划队列 → `Agent.realize_action_plan` → 输出 sink → `adapter.websocket` → 客户端。

改动代码前先读 [《代码地图》](docs/代码地图.md)（模块职责、边界、关键设计理由与测试入口）；领域术语见 [CONTEXT.md](CONTEXT.md)；路线图见 [docs/TODO.md](docs/TODO.md)；进行中的功能文档见[开发进程文档](docs/开发进程文档/README.md)，历史 SPEC 与决策记录见[归档目录](docs/归档/README.md)。

## 提交前本地 CI 闸门（强制）

推送分支、更新 PR 或创建 PR 之前，必须先在本地跑完与 `.github/workflows/ci.yml` 相同的离线检查并全部通过；不得把“等 CI 结果”当作第一道验证。

- 一键执行：`python scripts/local_ci.py --jobs all`（使用已安装项目依赖的 Python 3.10，例如本机 `C:\Users\Administrator\.conda\envs\agent\python.exe`）。
- 按改动范围执行：`--jobs auto` 会以 `upstream/dev` 的合并基点为基线选择作业；也可显式指定，如 `--jobs desktop-tests`。
- 作业与 CI 一一对应：`changes`（改动范围与文档引用）、`server-lint`、`server-tests`、`desktop-tests`、`cli-tests`、`app-checks`、`admin-build`。
- 本机前置条件：Python 3.10；`pip install -e server[dev] httpx`；`ruff 0.14.10` 与 `black 26.5.1`；Node 22（先 `npm ci`）；`ffmpeg`；`lychee 0.24.2`（已安装于 `%USERPROFILE%\.local\bin`，脚本会自动发现；缺失或版本不符时，纯文档改动的链接检查按“未验证”处理）。
- `scripts/local_ci.py` 目前只跟随本地分支，尚未合入 `upstream/dev`；从纯上游新建分支时需要从本地分支复制该脚本，或先把本地脚本提交带入。
- 本机 `gsv-tts-lite` 必须对齐 CI 的 `0.4.7`（`pip install --no-deps gsv-tts-lite==0.4.7 py3langid==0.4.0`）；0.3.9 会让 `test_production_recovery` 因缺少 `LangSegment._lang_classify_full` 假失败。
- Windows 已知限制：`server-tests` 无法收集 `tests/integration/deployment/test_resource_layout.py`（迁移脚本 `import fcntl`），依赖 `pwd` 或 Linux 启动器／systemd 的部署用例也会失败；必须先与纯 `upstream/dev` 同基线对照，确认属既有平台差异后，只把可执行范围的通过记为证据，并在 PR 中写明排除项与未验证项。
- 版本必须对齐 CI：Python、ruff、black、Node 版本与 CI 不一致时，本地通过不能等同于 CI 通过，须按 CI 版本复跑或在 PR 中注明差异。
- 本机缺少 `lychee` 时，纯文档改动的 Markdown 链接检查无法复刻，必须在 PR 中写“未在本地验证”，不得写成通过。
- 平台差异（Windows 对比 CI 的 `ubuntu-24.04`）导致的失败不得忽略：先在本地定位，确认属于环境差异才可放行，并在 PR 的验证一节写明。
- 本地全绿只是前置拦截，仍须等待远端 CI 的真实结果，不能用本地结果替代远端证据。
