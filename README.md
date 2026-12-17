![ASUKAAAAA1204 · Agent systems and mathematical modeling](assets/field.svg)

**简体中文**　/　[English](README.en.md)

**正在寻找 AI 产品与智能体应用开发实习**　·　Python / TypeScript

我在两个团队项目中负责统筹，并参与了各后端模块的开发。下面选了两个可以直接复核的例子：一次智能体调用缺少证据时，如何定位问题？调度策略让更多任务准时完成时，又牺牲了什么？

## 代表项目

### [天序明衡 · TemisGuard](https://github.com/ASUKAAAAA1204/2026OPENJIUWEN)　智能体审计

一次工具调用，从意图、依据到执行结果，都能沿账本追溯。TemisGuard 用内容指纹串联记录，再把证据缺失、来源冲突和规格偏差映射为 **8 项读数**。离线引擎通过 **71 项回归测试**，同一组合成输入两次运行生成了字节级一致的报告。

[查看演示脚本](https://github.com/ASUKAAAAA1204/2026OPENJIUWEN/blob/main/scripts/b_v27_demo.py) · [查看计量逻辑](https://github.com/ASUKAAAAA1204/2026OPENJIUWEN/tree/main/src/assurance_ledger/engine/v27)

### [数维杯 C 题 · 随机调度](https://github.com/ASUKAAAAA1204/2026shuweic)　轨迹预测与序贯决策

**450 个回放实例 · 5,334 次决策 · 0 次无效动作**

每次调度，策略都在 64 组联合场景中模拟候选动作，按截止时间评估后续任务。在第三问名义验证集上，加权按时率达到 **90.96%**，加权完成率达到 **95.28%**。

与上一版本地基线相比，按时率提高了 **0.28 个百分点**，完成率降低了 **1.45 个百分点**。因此，选择策略前要先判断任务更看重准时交付还是最终完成。

[对照实验数据](https://github.com/ASUKAAAAA1204/2026shuweic/blob/main/C题工作区/正式方案/results/comparison.csv) · [回放核验记录](https://github.com/ASUKAAAAA1204/2026shuweic/blob/main/C题工作区/正式方案/results/q3/b_k64/verification.json)

## 更多作品

| 项目 | 可以从这里看起 |
| --- | --- |
| [天枢 · 低空运行](https://github.com/ASUKAAAAA1204/tianshu) | 在地图上查看航线冲突，从告警追溯到人工确认和任务回放 |
| [Phalanx](https://github.com/ASUKAAAAA1204/Phalanx) | 将题目拆解、实验设计、论文生成与多模型评审串成 10 个核心模块 |
| [TeamMindHub](https://github.com/ASUKAAAAA1204/TEAMMINDCORE) | 在桌面应用内通过原生桥接让 React 调用 Python 服务 |
| [剩磁衰减建模](https://github.com/ASUKAAAAA1204/2026CQUPTmathematical-modeling) | 基于 1,380 条模拟观测反演初始剩磁，独立复算 22 份结果表 |
| [Asuka](https://github.com/ASUKAAAAA1204/asuka) | 在本地提取文档内容、关键词并检索文件 |
| [wxwordtool](https://github.com/ASUKAAAAA1204/caojievsmax) | 在移动端检索 15,003 个离线词条，用自动化测试检查词库质量 |
