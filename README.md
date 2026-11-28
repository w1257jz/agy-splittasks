# agy-splittasks

给 **Google Antigravity** 用的一份项目级规则文件，用来在它频繁 `unexpected EOF`
断流期间，让 Agent 把大任务拆成小块、一块一块推进，减少单次生成负担和中断后的返工。

## 这是什么

`AGENTS.md` 是 Antigravity 读的项目级规则文件。这份规则的用途：

- 让 Agent 自动把大任务拆成可独立检查的逻辑单元，按依赖顺序推进
- 控制单次模型生成与工具参数的总量，降低触发断流的概率
- 断流发生后，从已完成的单元继续，而不是从头再来

## 适用症状

Antigravity 日志里出现：

```
run.go:308] Run: attempt N failed (stream reading error: unexpected EOF), retrying in Xs
```

且 `streamGenerateContent` 请求在约 45-90 秒内被掐断。

## 怎么用

把 `AGENTS.md` 放到你的项目根目录。

如果项目已有 `AGENTS.md`，把这 8 条规则**合并**进去，不要覆盖原有的项目约束。

规则生效后需要**新开一个对话**（不是重启客户端）才会被读取。

## 关闭时机

实际验证断流恢复正常后，删掉这一段即可，其他项目规则保留。

## 声明

- 这份规则**不修复底层连接**，只降低单次生成负担、减少中断后的返工成本。
- 断流根因尚未确认。上游静默超时、客户端恢复机制、代理链路都可能参与。
- 规则不能拦截客户端内部的自动重试。

## License

MIT
