# 行业主题研究：半导体与 AI 算力产业链 2026-2028 V1

信息更新时间：2026-05-23

## 1. 主题一句话总结

未来 2-3 年，半导体投资研究的主线不应只看“谁做 AI 芯片”，而要看 AI 算力扩张如何持续挤压上游供给瓶颈：HBM / DDR5 / 企业级 SSD、先进封装、先进制程、ABF / 高速 PCB / 基板、光互联、电源散热、半导体设备和材料。

## 2. 产业判断

### 2.1 核心判断

AI 算力的产业链机会正在从单点 GPU 扩散到“算力系统供应链”。

```text
大模型训练和推理需求
  -> GPU / ASIC / XPU 出货和算力集群扩张
  -> HBM、DDR5、eSSD、先进封装、先进制程、光互联、PCB、基板需求上升
  -> 产能瓶颈从芯片本身外溢到封装、材料、设备、测试、散热、电力
  -> 相关公司收入、毛利率、订单、资本开支和估值重估
```

### 2.2 这次和过去半导体周期的区别

过去半导体周期主要看手机、PC、消费电子补库存；这轮更像“AI 数据中心资本开支周期 + 供应链再定价周期”。

关键变化：

1. AI 加速器不是单颗芯片，而是“GPU / ASIC + HBM + 先进封装 + 网络 + 电源散热 + 软件生态”的系统；
2. HBM 和先进封装决定 AI 芯片能否出货，不只是配套环节；
3. 推理需求上升后，算力从训练集群扩展到 AI 工厂、企业私有集群、边缘和终端；
4. 存储涨价不只来自消费复苏，而来自 HBM 挤占 DRAM 产能、服务器 DDR5 与 eSSD 需求提升；
5. 国产算力和国产存储的逻辑不是简单替代，而是“受限制环境下的体系化补链”。

## 3. 触发事件与证据

| 触发事件 | 产业含义 | 来源 |
|---|---|---|
| NVIDIA 2026 年 5 月公布 Q1 FY2027 收入 816 亿美元，Data Center 收入 752 亿美元 | AI 数据中心需求仍在强扩张，且网络收入同比高增长 | NVIDIA |
| TrendForce 指出 AI 需求造成 3nm-2nm 晶圆和 2.5D / 3D 先进封装瓶颈，CoWoS 短缺延伸到设备、基板、封装材料、PCB、HBM、SSD | 瓶颈已经从 GPU 扩散到全供应链 | TrendForce |
| TSMC 2026 技术论坛强调扩大 CoWoS，并规划更大 reticle 的 CoWoS，支持更多计算 die 和 HBM stack | 先进封装成为 AI 芯片系统扩展核心 | TSMC |
| SK hynix 2025 年创纪录业绩，称 HBM 收入翻倍，并提到 AI 推理和分布式架构提升整体 memory 重要性 | 存储从周期品变成 AI 系统核心资产 | SK hynix |
| Micron 指出 2026 HBM 供应的价格和数量已完成协议，预计 HBM TAM 从 2025 年约 350 亿美元增长到 2028 年约 1000 亿美元 | HBM 进入中期供需紧平衡周期 | Micron |
| Samsung 2026 年开始 HBM4 量产和商业出货 | HBM4 竞争进入量产阶段，三星重新争夺高端 AI 内存份额 | Samsung |
| PwC 2026 报告指出 HBM 受 TSV、interposer、advanced bumping、base-logic die 等瓶颈制约，紧供给和溢价可能持续 | HBM 不是单纯扩 DRAM 晶圆就能解决，封装基础设施也是瓶颈 | PwC |

## 4. 未来 2-3 年重点方向排序

### 方向一：HBM / DDR5 / 企业级 SSD

优先级：S

核心逻辑：

AI 算力首先消耗的是高带宽和大容量存储。训练端需要 HBM，推理端需要更大内存、更高带宽、更低延迟，AI 数据中心还需要大容量 eSSD 存储模型权重、向量库、缓存和训练数据。

受益链条：

```text
AI GPU / ASIC 出货
  -> HBM stack 用量提升
  -> DRAM die、TSV、base die、interposer、封装测试需求提升
  -> HBM 挤占 DRAM 产能
  -> DDR5 / server DRAM / eSSD 价格和订单改善
```

重点观察环节：

1. HBM：SK hynix、Samsung、Micron；
2. HBM 周边：interface、buffer、测试、封装、材料；
3. server DRAM：DDR5、MRDIMM、SOCAMM 等；
4. NAND / eSSD：企业级 SSD、QLC、PCIe 5.0 / 6.0；
5. 国内线索：澜起科技、兆易创新、江波龙、佰维存储、深科技、北京君正、聚辰股份。

未来 2-3 年验证指标：

1. HBM4 / HBM4E 客户认证和量产节奏；
2. 三大存储厂 HBM 产能分配和长期协议；
3. server DRAM 和 eSSD 价格是否持续；
4. 存储公司毛利率、存货和应收账款；
5. 国内存储公司是否进入服务器、AI 模组、企业级 SSD 供应链。

主要风险：

1. 存储价格过快上涨压制下游消费需求；
2. 2027-2028 产能集中释放导致周期反转；
3. 国产存储技术进度被市场过度提前定价；
4. 模组厂利润被上游芯片涨价挤压。

### 方向二：先进封装和 Chiplet

优先级：S

核心逻辑：

AI 芯片性能提升越来越依赖先进封装，而不是单纯制程微缩。HBM 要靠 2.5D interposer 和 CoWoS 类技术贴近计算 die；多 die GPU、ASIC、CPU、CPO 也依赖 Chiplet、hybrid bonding、SoIC、EMIB、Foveros 等路线。

受益链条：

```text
AI 芯片 die 面积变大
  -> 单芯片制造良率和成本压力上升
  -> Chiplet 和 2.5D / 3D 封装需求上升
  -> CoWoS / SoIC / EMIB / Foveros / I-Cube 扩产
  -> TCB、bumping、interposer、substrate、测试设备和封装材料受益
```

重点观察环节：

1. 代工厂封装：TSMC CoWoS / SoIC、Intel EMIB / Foveros、Samsung I-Cube / X-Cube；
2. OSAT：ASE、Amkor、长电科技、通富微电、华天科技、甬矽电子；
3. 设备：ASMPT、BESI、K&S、国内键合/电镀/清洗/测试设备；
4. 材料：ABF 载板、T-glass、封装基板、EMC、Underfill、CMP、临时键合材料；
5. 国内线索：长电科技、通富微电、华天科技、甬矽电子、深科技、华海诚科、雅克科技、兴森科技、深南电路。

未来 2-3 年验证指标：

1. CoWoS 月产能和客户锁单；
2. OSAT 是否拿到 AI / HBM / Chiplet 增量订单；
3. 封装材料和基板是否出现持续缺货；
4. 2.5D / 3D 封装收入占比；
5. 资本开支是否真正投向先进封装，而不是传统封测。

主要风险：

1. 市场把传统封测公司全部当先进封装标的；
2. CoWoS 扩产后价格和毛利率回落；
3. 国内企业技术验证和客户认证周期较长；
4. 高端设备和材料受出口管制影响。

### 方向三：先进制程与 AI ASIC / XPU

优先级：A+

核心逻辑：

GPU 仍是主线，但未来 2-3 年，云厂商自研 ASIC / XPU 会持续扩张。Google TPU、AWS Trainium / Inferentia、Meta MTIA、OpenAI / Broadcom 定制芯片等，会让先进制程和先进封装资源变成 CSP 之间的“供应链军备竞赛”。

受益链条：

```text
云厂商 AI 资本开支
  -> GPU + 自研 ASIC 并行
  -> 3nm / 2nm / 4nm / 5nm 先进制程需求
  -> 代工、EDA、IP、封装、网络芯片共同受益
```

重点观察环节：

1. 先进代工：TSMC，Samsung Foundry，Intel Foundry；
2. AI GPU：NVIDIA、AMD；
3. 定制 ASIC / 网络：Broadcom、Marvell；
4. EDA/IP：Synopsys、Cadence、Arm；
5. 国内线索：寒武纪、海光信息、龙芯中科、芯原股份、华大九天。

未来 2-3 年验证指标：

1. 3nm / 2nm 产能利用率；
2. AI ASIC 量产客户数量；
3. CSP 自研芯片占 AI 加速器采购比例；
4. 先进制程涨价和长期锁单；
5. 中国市场受出口限制后的国产算力替代节奏。

主要风险：

1. AI 资本开支回报率被质疑；
2. 大客户自研芯片进度不及预期；
3. 先进制程产能集中，估值已经反映较多；
4. 地缘和出口管制导致收入结构变化。

### 方向四：高速互联、光模块、CPO、PCB

优先级：A

核心逻辑：

AI 集群规模扩大后，瓶颈从单卡算力转向集群通信效率。训练集群需要高速东西向流量，推理集群需要低延迟、高可靠连接。800G、1.6T、硅光、CPO、高速 PCB、交换芯片和 retimer 都会变成算力系统的刚需。

受益链条：

```text
GPU / ASIC 集群规模扩大
  -> 节点间通信流量上升
  -> 800G / 1.6T 光模块、交换芯片、CPO、铜缆、PCB 需求上升
  -> 光器件、PCB、CCL、连接器、交换芯片受益
```

重点观察环节：

1. 光模块：中际旭创、新易盛、天孚通信、Coherent、Lumentum；
2. 交换和网络芯片：Broadcom、Marvell、NVIDIA networking；
3. PCB / CCL：沪电股份、胜宏科技、深南电路、生益科技、Mektec、Ibiden；
4. 连接器/铜缆：高速铜缆、背板连接、retimer；
5. CPO：TSMC COUPE、Broadcom optical connectivity、硅光平台。

未来 2-3 年验证指标：

1. 800G 到 1.6T 切换节奏；
2. 交换芯片和 GPU 平台代际升级；
3. CPO 是否从样品进入实际规模应用；
4. 光模块厂商毛利率能否维持；
5. PCB/CCL 公司 AI 服务器订单占比。

主要风险：

1. 光模块价格竞争；
2. 客户集中度过高；
3. 平台切换导致库存和产品迭代风险；
4. CPO 量产节奏不及预期。

### 方向五：半导体设备和材料国产化

优先级：A

核心逻辑：

存储、先进封装、国产算力扩产，最终都会转化为设备和材料订单。中国链条里，短期更容易看到订单的不是最先进逻辑制造，而是存储扩产、先进封装、成熟制程、功率/模拟和材料替代。

受益链条：

```text
国产算力和国产存储扩产
  -> 晶圆制造、封装、测试产线建设
  -> 刻蚀、薄膜、清洗、CMP、测试、量测、封装设备需求
  -> 光刻胶、电子气体、前驱体、CMP 材料、封装材料需求
```

重点观察环节：

1. 设备：北方华创、中微公司、拓荆科技、华海清科、芯源微、盛美上海、精测电子；
2. 材料：雅克科技、鼎龙股份、安集科技、华特气体、金宏气体、沪硅产业、江丰电子、华海诚科；
3. 封装材料：EMC、Underfill、ABF、基板、临时键合胶；
4. 测试：长川科技、华峰测控、精测电子；
5. 国产存储链：长鑫、长江存储相关供应链。

未来 2-3 年验证指标：

1. 国产存储和先进封装新增资本开支；
2. 设备中标和验收收入；
3. 国产替代率提升是否反映到毛利率；
4. 应收账款和存货是否异常；
5. 是否依赖单一大客户或政策订单。

主要风险：

1. 扩产节奏低于市场预期；
2. 高端设备材料仍受技术瓶颈限制；
3. 半导体设备公司估值提前反映；
4. 客户验收周期拉长影响收入确认。

## 5. 产业链全景

| 层级 | 核心环节 | 未来 2-3 年重点 | 代表公司/线索 |
|---|---|---|---|
| 需求端 | 云厂商、AI 工厂、企业推理、主权 AI | Capex 持续性、推理变现、GPU/ASIC 采购 | Microsoft、Google、Meta、Amazon、OpenAI、CoreWeave |
| 芯片端 | GPU、ASIC、CPU、交换芯片 | Blackwell / Rubin、MI 系列、自研 XPU、以太网/InfiniBand | NVIDIA、AMD、Broadcom、Marvell |
| 存储端 | HBM、DDR5、eSSD、NAND | HBM4/HBM4E、server DRAM、QLC eSSD | SK hynix、Samsung、Micron、澜起科技、佰维存储、江波龙、兆易创新 |
| 制造端 | 3nm、2nm、先进逻辑 | 先进制程紧缺、客户锁单、价格 | TSMC、Samsung、Intel |
| 封装端 | CoWoS、SoIC、EMIB、Foveros、HBM 封装 | 2.5D/3D、Chiplet、hybrid bonding、TCB | TSMC、ASE、Amkor、长电科技、通富微电、ASMPT、BESI |
| 材料端 | ABF、T-glass、硅中介层、EMC、Underfill、电子气体 | 先进封装材料和存储材料 | Ibiden、Unimicron、欣兴、兴森科技、深南电路、华海诚科、雅克科技 |
| 设备端 | 刻蚀、薄膜、清洗、CMP、封装测试 | 国产存储/封装扩产订单 | ASML、AMAT、Lam、KLA、北方华创、中微公司、拓荆科技、华海清科 |
| 互联端 | 光模块、CPO、交换、PCB、连接器 | 800G/1.6T、CPO、高速 PCB | 中际旭创、新易盛、天孚通信、Broadcom、Marvell、沪电股份、胜宏科技 |
| 配套端 | 电源、散热、液冷、机柜 | AI 服务器功耗上升 | 台达电、Vertiv、英维克、申菱环境、曙光数创 |

## 6. 推荐跟踪的“方向组合”

### 组合一：AI 存储主线

适合跟踪周期：2026-2028

核心抓手：

1. HBM 供需；
2. server DRAM；
3. 企业级 SSD；
4. 存储接口和模组；
5. 上游存储设备和材料。

观察池候选：

- 全球：SK hynix、Samsung、Micron；
- A 股：澜起科技、兆易创新、佰维存储、江波龙、北京君正、深科技；
- 上游：北方华创、中微公司、拓荆科技、雅克科技、安集科技。

进入观察池条件：

1. 公司收入与 AI 存储直接相关；
2. 财报已体现量价齐升；
3. 存货和应收账款没有明显恶化；
4. 估值未完全透支 2027-2028 增长。

### 组合二：先进封装主线

适合跟踪周期：2026-2028

核心抓手：

1. CoWoS / SoIC / Chiplet；
2. HBM 堆叠和 TSV；
3. 先进封装设备；
4. ABF / T-glass / 基板；
5. 封装测试和良率。

观察池候选：

- 全球：TSMC、ASE、Amkor、Intel、Samsung、ASMPT、BESI；
- A/H：长电科技、通富微电、华天科技、甬矽电子、深科技、ASMPT、兴森科技、深南电路、华海诚科。

进入观察池条件：

1. 先进封装收入占比明确提升；
2. 资本开支投向 2.5D/3D，而不是传统封测；
3. 订单来自 AI / HBM / Chiplet；
4. 毛利率能够改善。

### 组合三：国产算力补链主线

适合跟踪周期：2026-2028

核心抓手：

1. 国产 GPU / NPU / CPU；
2. 国产存储；
3. 国产先进封装；
4. 国产设备和材料；
5. 国产高速互联和服务器整机。

观察池候选：

- 芯片：寒武纪、海光信息、龙芯中科、芯原股份；
- 封测：长电科技、通富微电、华天科技；
- 设备：北方华创、中微公司、拓荆科技、华海清科、芯源微；
- 材料：雅克科技、安集科技、鼎龙股份、江丰电子、华特气体、华海诚科；
- 互联/PCB：沪电股份、胜宏科技、生益科技、深南电路。

进入观察池条件：

1. 不是单纯政策概念，而是有明确客户和订单；
2. 财报能体现收入增长；
3. 供应链地位不是可替代低壁垒环节；
4. 估值与兑现节奏匹配。

## 7. 当前不应高估的方向

1. 只做消费级存储模组，但缺少企业级 SSD / AI 服务器客户的公司；
2. 传统封测公司，但先进封装占比很低；
3. 只沾边“半导体材料”，但未进入 HBM / 先进封装 / 存储扩产供应链；
4. 仅因参股或概念被炒作，但业务收入没有体现；
5. AI 服务器整机公司中毛利率被压缩、客户集中度高、应收账款恶化的公司。

## 8. 当前市场定价程度

初步判断：海外龙头的 AI 逻辑已被充分认知，但供应链二阶机会仍有分化。

1. NVIDIA、TSMC、SK hynix 等龙头确定性高，但估值和预期也高；
2. Broadcom / Marvell 代表的自研 ASIC 和网络芯片链条，可能是 GPU 之外的第二条算力主线；
3. 存储和先进封装的 A 股映射较多，但需要严格区分“实质订单”与“概念关联”；
4. 设备材料的机会更偏订单验证型，不能只看行业景气，要看进入哪个客户、哪个产线、哪个节点。

## 9. 数据完整性评分

评分：82 / 100

理由：

1. 已使用 NVIDIA、TSMC、SK hynix、Samsung、Micron 等公司官方信息，以及 TrendForce、PwC、Deloitte 等行业资料；
2. 产业链逻辑覆盖从需求端到芯片、存储、封装、材料、设备和互联；
3. 还没有逐家公司核验最新财报、估值、公告和订单；
4. A 股候选公司仍是主题线索，需要下一步做公司级研究。

## 10. 结论置信度

结论置信度：中高

理由：

1. AI 算力扩张对 HBM、先进封装、先进制程和互联的拉动已有多来源验证；
2. 供给瓶颈从单一 GPU 扩散到全产业链，产业逻辑清晰；
3. 未来 2-3 年最确定的方向不是“泛半导体”，而是存储、先进封装、先进制程、互联和设备材料；
4. 公司层面仍需逐一验证收入占比、订单、毛利率和估值。

## 11. 是否进入观察池

建议进入主题线索池，并拆成三个子主题继续研究：

1. `AI 存储：HBM / DDR5 / eSSD`
2. `先进封装：CoWoS / Chiplet / HBM 封装`
3. `国产算力补链：设备 / 材料 / 封测 / PCB`

暂不直接把单家公司放入核心观察池。下一步应选择 5-8 家代表公司做公司级复核。

## 12. 下一步公司级研究优先级

第一批建议核验：

| 优先级 | 公司 | 市场 | 核验重点 |
|---|---|---|---|
| P0 | 澜起科技 | A 股 | DDR5 / MRDIMM / CXL 与 AI 服务器相关性，收入和估值 |
| P0 | 长电科技 | A 股 | 2.5D / 3D 先进封装收入占比和客户 |
| P0 | 通富微电 | A 股 | AMD / AI 芯片封测、先进封装真实弹性 |
| P0 | 沪电股份 | A 股 | AI 服务器 PCB 收入占比、毛利率和客户集中度 |
| P0 | 中际旭创 | A 股 | 800G/1.6T 光模块订单和毛利率持续性 |
| P1 | 佰维存储 | A 股 | 企业级 SSD、AI 存储订单、存货和现金流 |
| P1 | 北方华创 | A 股 | 存储和先进封装扩产带来的设备订单 |
| P1 | 雅克科技 | A 股 | 存储材料和先进封装材料供应链位置 |

## 13. 主要风险

1. AI 数据中心资本开支放缓；
2. GPU / ASIC 出货延迟导致 HBM 和 CoWoS 需求错配；
3. 存储价格过热后下游需求受压；
4. 2027-2028 产能集中释放导致周期反转；
5. A 股概念炒作提前透支业绩；
6. 出口管制、地缘政治和客户限制；
7. 技术路线切换导致部分材料、封装和互联环节被替代；
8. 公司应收账款、存货和资本开支扩张过快。

## 14. 需要人工复核的问题

1. A 股候选公司的最新财报和订单是否真实支撑 AI 算力逻辑；
2. HBM 供需紧平衡能持续到 2027 还是 2028；
3. CoWoS / advanced packaging 扩产是否会在 2027 后缓解；
4. 国内先进封装公司的技术平台是否进入核心客户；
5. 存储模组公司是否被上游涨价挤压利润；
6. 光模块、PCB、封装材料是否已经出现价格竞争；
7. 估值是否已经提前反映未来 2-3 年增长。

## 15. 主要来源

- TrendForce：AI demand tightens 3nm, 2.5D/3D packaging, CoWoS and upstream materials  
  https://www.trendforce.com/presscenter/news/20260430-13028.html

- TrendForce：AI to reshape 2026 technology landscape, HBM and optical communications as AI cluster breakthroughs  
  https://www.trendforce.com/presscenter/news/20251127-12805.html

- NVIDIA：Q1 FY2027 financial results  
  https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Announces-Financial-Results-for-First-Quarter-Fiscal-2027/default.aspx

- TSMC：2026 North America Technology Symposium, CoWoS expansion and advanced packaging roadmap  
  https://pr.tsmc.com/english/news/3302

- SK hynix：FY2025 results, HBM and AI memory demand  
  https://news.skhynix.com/sk-hynix-announces-fy25-financial-results/

- Samsung：HBM4 mass production and commercial shipment  
  https://news.samsungsemiconductor.com/global/samsung-ships-industry-first-commercial-hbm4-with-ultimate-performance-for-ai-computing/

- Micron：FQ1 2026 financial presentation, HBM supply agreements and HBM TAM outlook  
  https://investors.micron.com/static-files/530bd7ed-a8c8-4687-af4a-8c129f740e09

- PwC：Semiconductor and beyond 2026, HBM and advanced packaging bottlenecks  
  https://www.pwc.com/gx/en/industries/technology/pwc-semiconductor-and-beyond-2026-full-report.pdf

- Deloitte：2026 global semiconductor industry outlook  
  https://www.deloitte.com/content/dam/assets-zone1/cn/zh/docs/industries/technology-media-communications/2026/2026-global-semiconductor-industry-outlook-zh-260325.pdf

- 中国经济网：存储芯片板块投资机遇与 A 股链条线索  
  https://www.ce.cn/cysc/newmain/yc/jsxw/202605/t20260519_2974465.shtml

- 证券时报：先进封装订单、产能和 A 股产业链线索  
  https://www.stcn.com/article/detail/3910097.html
