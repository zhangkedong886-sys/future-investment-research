# 未来投资方向研究

本项目是一个基于“主控 Agent + Friday 初级执行协作”模式的长期投资研究工作台，覆盖美股、港股、A 股。

项目目标不是自动交易，也不是荐股，而是建立一套可复盘、可验证、可持续更新的研究流程：

```text
产业趋势 -> 供需变化 -> 公司业绩 -> 估值定价 -> 投资机会 -> 风险复核 -> 观察池
```

## 快速入口

每次进入项目，按顺序读取：

1. `PROJECT_CONTEXT.md`
2. `AGENTS.md`
3. `future-investment-research-agent-README.md`
4. `tasks/current-focus.md`
5. `watchlist/high_priority.md`

## 当前阶段

第一阶段：基础研究框架。

当前重点是先跑通一条手动研究链路：

1. 选择一个主题；
2. 把资料整理、初筛和模板填充安排给 Friday；
3. 主控 Agent 复核 Friday 的输出；
4. 输出主题研究报告；
5. 筛选候选公司；
6. 做数据质量和风险复核；
7. 更新观察池。

## 首批研究主题

1. AI 存储；
2. 光模块；
3. AI 服务器；
4. 港股高股息；
5. 创新药出海。

## 重要文件

- `PROJECT_CONTEXT.md`：项目上下文和进入顺序；
- `AGENTS.md`：与 Friday 协同工作的规则；
- `tasks/current-focus.md`：当前推进任务；
- `templates/`：主题、公司、风控、日报、周报模板；
- `watchlist/`：观察池；
- `reports/`：研究报告输出目录；
- `config/`：市场、数据源、评分和风控规则；
- `future-investment-research-agent-README.md`：原始完整项目说明。

## 投资边界

本项目仅用于个人投资研究辅助，不构成投资建议、证券推荐或买卖建议。任何研究结论都需要人工复核。
