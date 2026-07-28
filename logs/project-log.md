# 项目推进日志

## 2026-05-21

完成第一版项目骨架：

1. 建立 `PROJECT_CONTEXT.md` 作为项目入口；
2. 建立 `AGENTS.md` 固化 Friday 多 Agent 协同模式；
3. 建立 `config/` 下的市场、数据源、评分、风控和观察池规则；
4. 建立 `templates/` 下的主题研究、公司研究、数据质量复核、每日雷达、每周周报模板；
5. 建立 `watchlist/` 观察池文件；
6. 建立首批 5 个主题任务卡；
7. 建立 Agent 角色说明和常用 prompt。

下一步建议：

1. 从 `tasks/theme-ai-storage.md` 开始；
2. 使用 `templates/theme-research-template.md` 生成 `reports/themes/ai-storage.md`；
3. 初筛候选公司；
4. 做数据质量复核；
5. 更新观察池。

## 2026-05-23

根据用户要求，暂停 Friday / Hermes / 多 Agent 并行协作，项目后续默认由 Sunday / Codex 直接推进。

完成：

1. 更新 `AGENTS.md`、`PROJECT_CONTEXT.md`、`README.md`、`tasks/current-focus.md`；
2. 将 `agents/friday.md` 改为暂停使用说明；
3. 生成可控核聚变主题研究 V1：`reports/themes/controlled-fusion-v1.md`；
4. 新增可控核聚变主题任务卡：`tasks/theme-controlled-fusion.md`。

可控核聚变 V1 当前结论：

1. 进入主题线索池；
2. 暂不进入高优先级公司观察池；
3. 下一步优先核验 A 股候选公司的聚变收入占比、订单金额和公告真实性。

同日根据用户反馈，重新按 README 的产业研究逻辑执行半导体/算力测试任务，聚焦 2026-2028 年的产业方向，而不是泛主题报告。

完成：

1. 生成 `reports/themes/semiconductor-ai-compute-2026-2028-v1.md`；
2. 新增 `tasks/theme-semiconductor-ai-compute.md`；
3. 将主题拆成 AI 存储、先进封装、国产算力补链三条后续研究线；
4. 明确下一步优先做 8 家代表公司的公司级复核。

继续完成第一批公司级初筛复核：

1. 新增 `reports/companies/semiconductor-ai-compute-first-batch-v1.md`；
2. 将澜起科技、中际旭创、沪电股份列为核心观察池候选；
3. 将长电科技列为重点观察池方向；
4. 将通富微电列入财报验证池；
5. 下一步建议优先做澜起科技单公司深度报告。

继续完成澜起科技单公司深度报告：

1. 新增 `reports/companies/montage-technology-688008-v1.md`；
2. 将澜起科技从核心观察池候选推进为核心观察池；
3. 当前评分 77，数据完整性评分 83，结论置信度中高；
4. 下一步建议做沪电股份或中际旭创单公司深度报告。

继续收束半导体/算力研究线，完成完整交付物：

1. 新增 `reports/final/semiconductor-ai-compute-complete-report-2026-2028.md`；
2. 新增 `output/semiconductor-ai-compute-complete-report-2026-2028.html`；
3. 将沪电股份、中际旭创推进为核心观察池；
4. 将北方华创、长电科技列入重点观察池；
5. 将通富微电、佰维存储、雅克科技列入财报验证池；
6. 后续进入月度跟踪和 2026 半年报复盘阶段。

根据用户反馈，原 HTML 和总报告仍偏摘要化，继续升级为 README 标准 V2 正式版：

1. 新增 `reports/final/semiconductor-ai-compute-complete-report-2026-2028-v2.md`；
2. 新增 `output/semiconductor-ai-compute-complete-report-2026-2028-v2.html`；
3. 补齐 MLCC、电源、散热、连接器等算力硬件配套环节；
4. 补齐供需变化、公司映射、财务验证、估值复核框架、风险和观察池规则；
5. V2 数据完整性评分 86，结论置信度中高。

继续根据用户要求，基于 README 全部产业范围生成全产业带地图：

1. 新增 `reports/final/future-industry-global-core-stocks-report-2026.md`；
2. 新增 `output/future-industry-global-core-stocks-report-2026.html`；
3. 新增 `tasks/theme-global-industry-map.md`；
4. 覆盖 AI 算力、半导体、电力设备、智能汽车、机器人、新能源、创新药、医疗器械、出海品牌、军工、先进制造、SaaS、金融科技、数字资产等产业带；
5. 映射 A 股、港股、美股核心股票；
6. 标记该报告为全产业观察池地图，后续需要分行业做深度估值复核。

继续基于全产业带地图，生成未来 3-10 年“宁德时代式”行业龙头判断备忘：

1. 新增 `reports/final/future-catl-like-leaders-cycle-analysis-2026.md`；
2. 将 AI 算力基础设施与半导体国产替代、AI 数据中心电力液冷、智能汽车与机器人、创新药出海、全球化先进制造列为核心对比方向；
3. 初步结论：3-5 年优先跟踪半导体设备 / AI 算力硬件、数据中心电力液冷；5-10 年重点跟踪机器人和创新药出海；
4. 明确该备忘仅用于确定专题优先级，后续进入观察池前必须补充单公司财务、估值、公告和风险复核。

根据用户补充判断，进一步把 AI 应用层整合进“宁德时代式”行业龙头备忘：

1. 将原有框架扩展为“基建层 + 应用层”双主线；
2. 新增 AI 原生应用与 Agent 工作流平台章节；
3. 将 AI 搜索、AI 编程、企业 Agent、医疗法律垂直应用、内容生成、个人助理 / Agent OS 纳入候选方向；
4. 明确后续新增“AI 应用层潜在 BAT 专题”，并需要单独建立未上市公司线索池。

继续完成 AI 应用层潜在 BAT 专题报告：

1. 新增 `reports/final/ai-application-layer-potential-bat-report-2026.md`；
2. 新增 `output/ai-application-layer-potential-bat-report-2026.html`；
3. 新增 `watchlist/ai_application_private_watchlist.md`；
4. 按 AI 搜索、AI 编程、企业 Agent、AI 医疗法律、AI 内容、AI 个人助理 / Agent OS 拆解应用层机会；
5. 建立 OpenAI、Anthropic、Cursor、Perplexity、Harvey、Abridge、Sierra、DeepSeek 生态、月之暗面、智谱、MiniMax 等未上市公司线索池；
6. 明确该主题进入主题观察池，但暂不直接进入股票核心观察池，后续需要补 ARR、留存、企业合同、融资估值、推理成本和监管风险复核。

根据用户要求，将公开网页从单一 AI 应用层专题扩展为全产业带综合报告：

1. 新增 `reports/final/future-next-leaders-complete-report-2026.md`；
2. 新增 `docs/index.html` 作为 GitHub Pages 首页；
3. 新增 `output/future-next-leaders-complete-report-2026.html` 作为本地跳转入口；
4. 综合覆盖 AI 算力、半导体设备与先进封装、AI 数据中心电力液冷、AI 应用、智能汽车与机器人、创新药出海、出海制造、端侧 AI、数字资产基础设施；
5. 暂停 GitHub 发布动作，先完成内容范围修正；仓库仍未配置 GitHub 远端。

继续完成 GitHub 发布：

1. 新建公开 GitHub 仓库：`https://github.com/zhangkedong886-sys/future-investment-research`；
2. 将本地 `main` 分支推送到 `origin/main`；
3. 配置 GitHub Pages 从 `main` 分支的 `/docs` 目录发布；
4. 验证公开页面可访问：`https://zhangkedong886-sys.github.io/future-investment-research/`。
