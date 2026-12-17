![ASUKAAAAA1204 · Agent systems and mathematical modeling](assets/field.svg)

**简体中文**　/　[English](README.en.md)

我用 Python 做数学建模和智能体工具，用 TypeScript 做交互界面。做项目时，我最常追问两件事：别人能不能复核这个结果？一个指标变好时，代价是什么？

## 代表项目

### [天序明衡 · TemisGuard](https://github.com/ASUKAAAAA1204/2026OPENJIUWEN)　智能体审计

智能体调用工具前，先记录意图和依据；调用后，再追加结果。复核时，可以沿账本查到哪些证据缺失、哪些来源互相矛盾、哪些操作偏离了约定。合成示例中，6 项问题解决了 3 项，未解决问题的加权总值从 **11 降至 5**。

[查看演示脚本](https://github.com/ASUKAAAAA1204/2026OPENJIUWEN/blob/main/scripts/b_v27_demo.py) · [查看计量逻辑](https://github.com/ASUKAAAAA1204/2026OPENJIUWEN/tree/main/src/assurance_ledger/engine/v27)

### [数维杯 C 题 · 补货决策](https://github.com/ASUKAAAAA1204/2026shuweic)　数学建模

赶在截止时间前完成更多任务，是否会牺牲总完成率？在第三问的名义验证集上，与上一版本地基线相比，最终策略的加权按时率**提高 0.28 个百分点**，加权完成率却**降低 1.45 个百分点**。仓库保留了逐指标对比和 450 个实例的回放核验记录。

[对照实验数据](https://github.com/ASUKAAAAA1204/2026shuweic/blob/main/C题工作区/正式方案/results/comparison.csv) · [回放核验记录](https://github.com/ASUKAAAAA1204/2026shuweic/blob/main/C题工作区/正式方案/results/q3/b_k64/verification.json)

## 更多作品

| 项目 | 可以从这里看起 |
| --- | --- |
| [天枢 · 低空运行](https://github.com/ASUKAAAAA1204/tianshu) | 在地图上查看航线冲突，从告警追溯到人工确认和任务回放 |
| [Phalanx](https://github.com/ASUKAAAAA1204/Phalanx) | 用 Next.js 和 Python 工作流组织数学竞赛协作 |
| [TeamMindHub](https://github.com/ASUKAAAAA1204/TEAMMINDCORE) | 在桌面应用内通过原生桥接让 React 调用 Python 服务 |
| [剩磁衰减建模](https://github.com/ASUKAAAAA1204/2026CQUPTmathematical-modeling) | 结合气象记录拟合衰减曲线，用留一样品验证检查误差 |
| [Asuka](https://github.com/ASUKAAAAA1204/asuka) | 在本地提取文档内容、关键词并检索文件 |
| [wxwordtool](https://github.com/ASUKAAAAA1204/caojievsmax) | 在移动端使用离线词典，检查词条分类和释义质量 |
