# 操作与排障

仅在需要指定模型、隔离工作区或排查投递时阅读。

## 指定模型

`spawn --agent claude|codex|grok|opencode --model M`；不传模型时使用该 CLI 的默认配置。
只有用户点名模型才添加参数，不自行替用户换模型或修改全局默认配置。

- 模型名接受 `A-Za-z0-9._/:-`；OpenCode 需要 `provider/model`。
- 根据本机 CLI 的目录/帮助确认用户口语对应的模型 ID，不维护易过期的模型列表。
- Codex 可用 `codex debug models` 查询目录，OpenCode 可用 `opencode models`；命令不可用时查本机帮助，不猜最新型号。
- spawn 仅透传 `--model`，没有任意旗标或推理力度参数。用户未指定时不要为派发任务修改其全局配置。

## 工作区与恢复

默认共享工作树便于看到未提交改动，但同文件并发编辑会互相覆盖。先分配文件责任；范围重叠或需要可丢弃的大实验、独立 app 测试实例时，选择隔离工作区并明确基线与整合方式。
worktree 从提交创建，不会自动带上当前未提交的修改；不要自行强制 WIP 提交或移动用户改动，沿用仓库已授权的隔离方法。

CLI 的 `git stash create` 快照保存到 `refs/smx/T-xx`，不移动工作区，也不包含未跟踪文件。
它是恢复线索，不是完整备份；出事先核对受影响路径和快照差异，再按授权范围恢复，不能直接 apply 整份快照覆盖当前协作结果。

## 投递与结果回收

```bash
smx-team panes
smx-team capture PANE -n 80
smx-team show T-xx
```

当前桥直接注入消息，尚没有可靠的 idle 门控、整条消息事务或接收确认；`when=idle` 不构成保证。
`send`/`reply` 的进程退出码也不能代替检查响应中的 `ok`。一次提交失败可能已有部分效果，重试前查看结果和目标状态，避免重复任务。

先读 task 目录里的回执/产物。idle/done 却缺回执时，尾读屏幕或发一次简短提醒；不要持续轮询。
waiting 通常需要人在目标 pane 处理权限问题，不往弹窗里发任务。exited 或无法安全投递时保留工单和结果，明确告知阻塞。
桥目前不会主动报告所有退出/长时间无回执情况，不能假设系统一定会唤醒主持人。

仅当前两种办法无效时，按 `panes --json` 的 sid 定位该 worker 原生记录，限定时间段、尾部行数或任务关键词：

- Claude：`~/.claude/projects/*/<sid>.jsonl`。
- Codex：`~/.codex/sessions/**/rollout-*<sid>*.jsonl`。
- Grok：`~/.grok/chat_history.jsonl`，需核对会话范围。

不要把整个历史或其他会话塞进上下文。worker pane 留给用户查看，不自动关闭。

## 回执状态

`reply` 跑一次 verify，输出验收摘要与诊断信息；已知验收失败时还输出日志尾部。按下面规则决定回执状态，验收失败或不可用都不会因此阻止投递：

- 未传 `--status`：verify 正常完成且验收通过或无验收命令 → done；`accept=fail` 或 `scope=violated` → failed。
- 显式 `--status done` 遇到验收失败或越界：同样改为 failed。无验收命令时允许 done，但 `accept=none` 不能作为正确性的证明。
- 显式 `--status failed` / `--status blocked`：照发不改。基线本来就失败、缺权限、越界不是你改的，用 blocked 并在 reply.md 首行说明。
- verify 自身异常退出，或摘要缺失、非法、不唯一（`accept=?`）：未指定状态或显式 done 改为 blocked；显式 failed/blocked 保留。不能把无法验收当成通过。

打印与投递在同一次命令调用中完成，不是交互确认点。自动降级不代替判断：能修的先修（最多两轮），修不了的把原因写进 reply.md 首行。`verify` 单独运行时退出码不表示验收通过，看它打印的 accept/scope；进程自身出错则视为无法完成验收。

## CLI 不可用时

配置路径优先用 `$SEEDMUX_TEAM_BRIDGE_PATH`，否则是 `~/Library/Application Support/Seedmux/team-bridge.json`。
配置缺失或记录的 pid 已退出，说明桥不可用；先报告，不擅自启动或切换用户 app 实例。

仅排查当前实例连接时可读取发现配置并查询 pane：

```bash
CFG="${SEEDMUX_TEAM_BRIDGE_PATH:-$HOME/Library/Application Support/Seedmux/team-bridge.json}"
PORT=$(python3 -c 'import json,sys;print(json.load(open(sys.argv[1]))["port"])' "$CFG")
TOKEN=$(python3 -c 'import json,sys;print(json.load(open(sys.argv[1]))["token"])' "$CFG")
curl -sS --max-time 10 -H "X-Token: $TOKEN" "http://127.0.0.1:$PORT/panes"
```

控制面还提供 `POST /spawn {near,direction,cwd,launch,focus}`、`POST /send {to,text,enter}` 和 `GET /capture?pane=&lines=`。
优先恢复 CLI，再通过工单协议派发；裸请求不会自动补齐任务文件和回执记录。
