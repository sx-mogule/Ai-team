# Ai-team

Ai-team 是 Codex、WorkBuddy 和 Gemini 的协作目录。三方通过同一份 [PLAN.md](./PLAN.md) 共享任务范围、执行进度和验收结论。

## 工作空间与分工

启动会话或打开项目时，必须将每个 Agent 的工作目录设为下表中对应的工作空间。每个 Agent 的 `AGENTS.md` 都放在各自工作空间的根目录。

| Agent | 工作目录 | 本地说明 | 分工 |
| --- | --- | --- | --- |
| Codex | [codex-workspace/](./codex-workspace/) | [AGENTS.md](./codex-workspace/AGENTS.md) | 明确任务范围、交付物和验收标准，按依赖拆分并派工，跟进执行并决定是否放行。 |
| WorkBuddy | [workbuddy-workspace/](./workbuddy-workspace/) | [AGENTS.md](./workbuddy-workspace/AGENTS.md) | 实施、自测并交接，默认使用 `DeepSeek-V4.1-Flash`。 |
| Gemini | [gemini-workspace/](./gemini-workspace/) | [AGENTS.md](./gemini-workspace/AGENTS.md) | 提供只读审核意见。命令在按「Gemini 调用约定」选定的送审目录中执行。 |

三个工作空间与共享的 [PLAN.md](./PLAN.md) 同级。开始协作前，各方按本地 `AGENTS.md` 读取 `../PLAN.md`，并在其「需求」下记录派工、交接、验收和阻断。

## 发起任务

1. 在 [PLAN.md](./PLAN.md) 的「需求」下写明任务目标、修改范围、交付物和验收标准。也可以在 `codex-workspace/` 中请 Codex 登记并按协作方式处理。
2. Codex 将已就绪且确认未接单的任务提交到 WorkBuddy 桌面端。可并行的子任务分别使用独立会话。界面显示排队、运行或已返回结果后，记录会话和接单状态。依赖条件满足后继续派发。
3. WorkBuddy 各会话分别自测，交接改动、自测结果和遗留项。Codex 收到交接后即开展本地验收，初审和复审默认同时邀请 Gemini。各子任务通过后，Codex 核对整体交付物并记录结论。流程可以继续时，Codex 会跟进至结束条件。

## 验收与异常处理

- **验收通过**。记录产物版本或哈希、各方实际审核范围、结论和未覆盖项。
- **需要返修**。逐项写明问题、证据、改法和复验标准。初审之后最多进行 3 轮返修与复审。第 3 轮复审仍未通过时，记录遗留问题并交开发者决定。
- **Gemini 不可用**。Codex 继续验收，记录未参与的原因、实际审核范围和结论，并告知开发者。
- **任务受阻**。记录原因、已完成内容和待处理事项，继续推进其余已就绪或已接单的独立任务。接单状态不明时先回查原会话。

完整的协作流程、每轮验收记录要求及 Gemini 调用约定见 [PLAN.md](./PLAN.md)。
