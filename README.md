# Agent 盲测审计闭环 · agent-blind-audit

AI 帮你开发完一个项目，交付第一版之后，让几个**没有参与过开发**的子 Agent 盲测挑刺，生成结构化审计报告，回灌给开发 Agent 修复，修完再复测验证。

解决的问题：开发 Agent 有上下文包袱，按自己的意图检查产物，改来改去改不好。盲测者没有意图滤镜，看到的和真实用户一样。

## 怎么用

把 `SKILL.md` 装进支持技能的 Agent（Claude Code、Codex 等），或把流程发给你的主 Agent。交付第一版后说一句：

> 对这个版本做一轮盲测审计闭环

流程四步：冻结交付物准备盲测包 → 3–5 个角色并行盲测（互不知情）→ 主 Agent 汇总裁决排优先级 → 回灌修复并复测。

## 内容

- `SKILL.md` — 技能本体：流程、参数建议、常见坑
- `references/roles.md` — 盲测角色库 + 角色提示词模板
- `references/workbuddy-expert-team.md` — WorkBuddy 专家团适配（主专家+子专家）
- `templates/audit-report.md` — 结构化审计报告模板
- `examples/case-study-two-games.md` — 真实案例：两款游戏两轮盲测闭环全记录（已脱敏）

## 案例一句话

两款单文件 HTML 游戏 v0.3.0 盲测抓出站桩敌人、提示直给答案、无障碍门槛、加载无降级等问题；两轮回灌+复测后到 v0.4.1 才进入公开测试。复测还发现"号称修好只修一半"的情况——没有复测，就没有闭环。

## License

MIT
