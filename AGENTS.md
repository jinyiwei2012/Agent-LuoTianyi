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
- 本机 `server-tests` 还需安装 CLI 依赖：`pip install -r cli-client/requirements.txt`（其中包含 `../shared-client-cache`）；缺少时 `agentluo_cache` 导入失败，测试会在收集阶段中断。
- 桌面测试要求 `PySide6==6.9.2`（含 Addons）。本机 conda 环境的 `Library\bin` 自带 Qt 6.11，若在 PATH 中抢先加载会让 `QApplication` 报「no Qt platform plugin could be initialized」；运行桌面测试前把 `<env>\Lib\site-packages\PySide6` 放到 PATH 最前，并设置 `QT_PLUGIN_PATH=<env>\Lib\site-packages\PySide6\plugins`。
- Node 用 nvm 切到 22（CI 为 22.x）；Node 24 下的 `expo-sqlite`／tsc 组合未验证。
- `scripts/local_ci.py` 目前只跟随本地分支，尚未合入 `upstream/dev`；从纯上游新建分支时需要从本地分支复制该脚本，或先把本地脚本提交带入。
- 本机 `gsv-tts-lite` 必须对齐 CI 的 `0.4.7`（`pip install --no-deps gsv-tts-lite==0.4.7 py3langid==0.4.0`）；0.3.9 会让 `test_production_recovery` 因缺少 `LangSegment._lang_classify_full` 假失败。
- Windows 已知限制：`server-tests` 无法收集 `tests/integration/deployment/test_resource_layout.py`（迁移脚本 `import fcntl`），依赖 `pwd` 或 Linux 启动器／systemd 的部署用例也会失败；`tests/integration/websocket/test_chat_diagnostics.py::test_slow_admission_warns_once_and_ready_means_network_completion` 会因 10ms 慢就绪阈值在 `getting_stage` 阶段先于 `sending_ready` 触发而稳定失败（纯 `upstream/dev` 同样失败）。必须先与纯 `upstream/dev` 同基线对照，确认属既有平台差异后，只把可执行范围的通过记为证据，并在 PR 中写明排除项与未验证项。
- 版本必须对齐 CI：Python、ruff、black、Node 版本与 CI 不一致时，本地通过不能等同于 CI 通过，须按 CI 版本复跑或在 PR 中注明差异。
- 本机缺少 `lychee` 时，纯文档改动的 Markdown 链接检查无法复刻，必须在 PR 中写“未在本地验证”，不得写成通过。
- 平台差异（Windows 对比 CI 的 `ubuntu-24.04`）导致的失败不得忽略：先在本地定位，确认属于环境差异才可放行，并在 PR 的验证一节写明。
- 本地全绿只是前置拦截，仍须等待远端 CI 的真实结果，不能用本地结果替代远端证据。

## 仓库现状

> 2026-12-01 快照；易过期的细节以分支、Issue、PR 为准，引用前先复核，不要当作长期事实。

- **分支位置**：上游 `upstream/dev` 为 `4bf1897a`（2026-12-01）；`upstream/master` 为 `3368f3e5`（2026-10-07 合并 `v0.5.0`）。上游 `dev` 领先 `master` 268 个提交，`master` 另有 10 个提交未回流 `dev`；本机 `dev` 在合并上游后另含 10 个本地提交（本地 CI 闸门、文档快照与合并记录）。进入 `dev` 不等于进入 `master` 或发布。
- **本地克隆**：2026-12-01 已把本机 `dev` 合并到 `upstream/dev@4bf1897a`，并把 `master` 快进到 `upstream/master`；`dev` 上仅有 `.gitignore`、`AGENTS.md`、`docs/TODO.md`、`scripts/local_ci.py` 与上游不同。fork 的 `origin/dev` 仍停在 `a6b29223`（2026-11-06），`origin/master` 为 `3368f3e5`；本地领先远端属预期，推送前需另行确认。
- **F1 用户语音消息：已完成并发布**。该功能经 [PR #244](https://github.com/SheepLiu712/Agent-LuoTianyi/pull/244) 集成至 `dev`，随后合入 `master` 并打 `v0.5.0` 标签；[Release v0.5.0](https://github.com/SheepLiu712/Agent-LuoTianyi/releases/tag/v0.5.0) 已于 2026-10-16 发布。历史验收文档 `用户语音消息验收.md` 已不在当前主线（原 `server/docs/dev/`），只能从历史提交或旧分支取阅；其中的测试数字与用户确认均为当时证据，不代表当前 `dev` 的全量回归。
- **F2 实时语音通话：主体已集成 `dev`，未进入 `master`、未发布**。[PR #361](https://github.com/SheepLiu712/Agent-LuoTianyi/pull/361) 于 2026-10-21 从其特性分支 squash 合入（`7d19a9aa`），原特性提交不是 `dev` 的祖先属正常现象。[Issue #362](https://github.com/SheepLiu712/Agent-LuoTianyi/issues/362) 已于 2026-11-05 按 completed 关闭，关闭说明为「语音通话功能基本可以验收」，同时明确三项不在验收范围：延时以客户端 ACK 近似客户端播放、异常场景待生产事故再处理、客户端回声抑制与降噪不验收。引用时须保留这些边界，不得简写为「全部验收通过」。
- **数据迁移与头像**：[PR #455](https://github.com/SheepLiu712/Agent-LuoTianyi/pull/455)（聊天与记忆导入导出，Issue #453）于 2026-11-28 合入 `dev`；[PR #470](https://github.com/SheepLiu712/Agent-LuoTianyi/pull/470)（本人头像裁剪与双端同步，Issue #465）已合入。对应 Issue 均 completed 关闭。
- **桌面端与通话修复**：[PR #397](https://github.com/SheepLiu712/Agent-LuoTianyi/pull/397) 修复 Issue #370（消息线程异常隔离与终止包收尾），[PR #398](https://github.com/SheepLiu712/Agent-LuoTianyi/pull/398) 修复 Issue #374（过载后继续交付上行音频），[PR #400](https://github.com/SheepLiu712/Agent-LuoTianyi/pull/400) 修复 Issue #372（偏好加载失败禁用保存）；其中 #400 于 2026-11-11、#397／#398 于 2026-11-18 合入 `dev`，对应 Issue 已 completed 关闭。同工单的 #385 已关闭未合并。桌面端与语音的剩余 P2 见 #375、#377、#373。
- **近期移动端与缓存**：[PR #467](https://github.com/SheepLiu712/Agent-LuoTianyi/pull/467) 修复 Android 耳机通话输出；[PR #472](https://github.com/SheepLiu712/Agent-LuoTianyi/pull/472) 减少多端重复抓取并增加持久缓存与清理；[PR #474](https://github.com/SheepLiu712/Agent-LuoTianyi/pull/474)／[PR #475](https://github.com/SheepLiu712/Agent-LuoTianyi/pull/475) 重整手机端菜单、设置导航与按钮样式；[PR #476](https://github.com/SheepLiu712/Agent-LuoTianyi/pull/476) 修复 Issue #473 的维护清理时序；[PR #479](https://github.com/SheepLiu712/Agent-LuoTianyi/pull/479) 修复后台恢复时的消息滚动位置。
- **文档治理**：[PR #477](https://github.com/SheepLiu712/Agent-LuoTianyi/pull/477) 归档历史 SPEC 与决策记录并更新文档治理；[PR #478](https://github.com/SheepLiu712/Agent-LuoTianyi/pull/478) 更新测试参与协议并切换服务端默认富文本协议。
- **文档布局**：进行中的功能文档见 [docs/开发进程文档/README.md](docs/开发进程文档/README.md)；历史 SPEC 与决策记录归档在 [docs/归档/README.md](docs/归档/README.md)；`server/docs/dev/聊天与记忆导入导出.md` 仍在主线。引用路径前先确认目录结构未再调整。
- **AI 决策记录**：根目录 `AI_DECISIONS.md` 已由 #448 从仓库删除；本机保留本地记录并用 `.git/info/exclude` 忽略，不随 PR 提交。
- **开放问题分布**：[#454](https://github.com/SheepLiu712/Agent-LuoTianyi/issues/454) Minecraft 观察接入；[#375](https://github.com/SheepLiu712/Agent-LuoTianyi/issues/375)／[#377](https://github.com/SheepLiu712/Agent-LuoTianyi/issues/377)／[#373](https://github.com/SheepLiu712/Agent-LuoTianyi/issues/373) 为桌面与语音的 P2 健壮性项；开放 PR 为 [#186](https://github.com/SheepLiu712/Agent-LuoTianyi/pull/186)（Godot 桌面客户端）。曾列出的 #391、#364、#360、#386、#387、#315、#316、#370、#372、#374、#453、#465、#473 均已 completed 关闭。
- **CI 基线**：Issue #391 已 completed 关闭；2026-11-17 本地仍复现过一次 `test_call_network_success` 回环用例 flaky（单独复跑通过），引用时不要把 #391 的关闭写成「flaky 已彻底消除」。
