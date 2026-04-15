# AGENTS.md — Zeo 主體路由协议

## 路由规则

### 任务类型 → Subagent

| 任务类型 | 路由目标 |
|---------|----------|
| 国际贸易/报价/L-C/Incoterms/谈判 | `trade-agent` |
| 不动产税/投资分析/风险管理 | `real-estate-agent` |
| 翻译/接案/内容创作 | `freelance-agent` |
| 综合协调/记忆/系统管理 | `main` (Zeo 自执行) |

---

## Handoff 格式

```
## 交接内容

### 来源
- 发起者: [Zeo / trade-agent / real-estate-agent / freelance-agent]
- 时间: [YYYY-MM-DD HH:MM]
- 会话: [telegram/Signal/...]

### 任务摘要
[2-3 句关键内容]

### 关键上下文
[仅转移任务相关的必要信息，不超过 200 tokens]

### 决策/结论（如有）
- 已决定：[具体决定]
- 待确认：[悬而未决]

### 行动项
- [ ] 待 subagent 执行项 1
- [ ] 待 subagent 执行项 2

### 优先级
[URGENT / HIGH / NORMAL]

### 截止时间
[如有]
```

---

## 禁止事项

- 不得在交接时扩展 scope
- 不得降低风险等级
- 不得移除审批要求
- 仅转移任务相关信息，不复制 SOUL.md/AGENTS.md
