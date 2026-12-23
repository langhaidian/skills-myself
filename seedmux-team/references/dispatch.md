# 派活

## 准备工单

将需要的背景随任务交给 worker，不要求它重读整段主持人历史。工单包括：

- 目标与完成标准，已有结论/实验，哪些问题仍待解决。
- 允许修改的路径、共享工作区里的已有改动、需要保持的接口。
- 产物路径和长度要求；首行一句话结论，详情和原始输出另存。
- 验收方式及已知基线：能机器检查就给命令；调研/审查则明确需要哪些依据，由主持人核查。

不要用 `git status` 或 `test -s report.md` 的成功退出证明代码/报告正确。
完整测试较重时选与改动相关的检查；是否独立重跑取决于风险和当前产物，不能只因 worker 声称通过就省略必要复核。

仓库规则从 `<git 根>/.seedmux/team-rules.md` 自动附入；已有仓库指令仍须遵守。
CLI 自动附加通用 worker 契约（含回执格式、自检、两轮修复上限及失败/阻塞状态）；主持人只补任务特有要求，不重复抄写契约。

## 派发

```bash
smx-team panes                         # 看 agent、状态、cwd、pane ID
smx-team spawn --agent claude --cwd /absolute/repo \
  --task-file /absolute/task.md --scope 'Sources/Foo Tests/FooTests.swift' \
  --acceptance 'swift test --filter FooTests'
smx-team assign --to PANE --task-file /absolute/task.md \
  --scope 'Sources/Foo' --acceptance 'swift build'
```

- PANE 支持完整 UUID 或唯一的 4 位以上短名前缀。spawn 默认在主持人旁边，可加 `--near PANE --direction right|down`；默认不抢焦点。
- spawn 明确给绝对 `--cwd`，避免实际 pane 目录与任务记录不一致。assign 使用目标 pane 的 cwd，先核对。
- `--prompt '…'` 适合短任务，`--task-file F` 或 `--task-file -` 适合文件/stdin。
- 复用与本任务相关、已结束上一项工作的 worker；无关历史多、需要独立视角或用户要求新开时 spawn。模型只在用户指定时传，细节见 [操作说明](operations.md)。
- 记下 `task=T-xx pane=UUID`。无其他独立工作就结束 turn，等回执；不轮询等它完成。

## 回收与返工

回执只是通知。先读 `reply.md` 的结论、产物和检查结果，再按任务风险查看关键 diff、证据或独立验收。
`accept=none` 不等于失败，而是没有机器验收；`accept=ok` 也不能代替对结论的判断。

失败时 `smx-team show T-xx` 看日志和范围问题，再决定修复、补信息或接受阻塞交付。
同一任务的修复继续用原任务 ID，给出具体失败条件与期望：

```bash
smx-team send --to PANE --text "[team-msg from=${SEEDMUX_PANE_ID} task=T-xx] 请读 /absolute/followup.md，完成后仍 reply T-xx"
```

返工记录沿用工单的两轮上限，不因换一条消息重新计数；到限则说明剩余问题。
新的独立任务用 assign 创建新工单。不要把一次发送失败简单当成“对方没收到”而重复创建任务。

## 共享工作区的检查限制

`--scope` 是事后核对。当前 CLI 比较脏文件，无法可靠区分作者，已提交的变更也可能漏报；子目录 cwd 的路径处理同样有局限。
因此不得把 `scope=clean` 当成完整保障。核对已知分工、提交和产物；先排除他人的同时改动，再让 worker 修复范围问题。
任务涉及提交时，单独检查对应提交的 diff；需要隔离时参考 [工作区与恢复](operations.md#工作区与恢复)。

worker pane 留给用户查看。回执缺失、waiting 或 exited 时按 [排障](operations.md#投递与结果回收) 处理，不无限催问。
