# 当前证据审计

审计记录最近更新于 2026-12-28

## 当前状态

- 案例总数：130
- Datawhale：24
- Palantir：45
- OpenAI：34
- 企业原始材料：18
- IBM / Microsoft / AWS / Google Cloud：9
- 深度案例：42
- 标准案例：78
- 概览案例：10
- A级案例级直接来源：113
- B级官方汇总来源：17
- C/D级：0
- 已记录独立核验：0
- 技术方案参考：20

A级表示案例可直接定位，不代表数字经过独立审计。

## 2026-12-28 修订

- Oscar Health（openai-011）原条目仅列出企业报告，并推演了床位管理流程。现按报告第 21 页重写为会员保险权益咨询。OpenAI 披露 58% 的权益问题获即时答复，39% 的权益消息无需转人工即可处理。两项指标采用不同统计单位，未披露准确率。证据 B → A，详细度 4 → 10。[Oscar Health 专题](https://cdn.openai.com/pdf/7ef17d82-96bf-4dd1-9df2-228f7f377a29/the-state-of-enterprise-ai_2025-report.pdf#page=21)

## 2026-12-14 修订

- 原 Intercom 条目（openai-008）只提及汇总报告。本次定位到报告第 17 页的 Fin Voice 电话产品案例，并补入 12 月新旧版本对照：数万通客服电话中，平均满意度由 3.42 升至 4.21（满分 5），接通后首次回应的中位时间由 1.97 秒降至 1.30 秒。两项结果由 Fin 披露。证据 B → A，详细度 5 → 10。[报告第 17 页](https://cdn.openai.com/pdf/7ef17d82-96bf-4dd1-9df2-228f7f377a29/the-state-of-enterprise-ai_2025-report.pdf#page=17) · [12 月测试](https://fin.ai/blog/more-natural-conversations-fin-voice)
- 新增 Intercom 自有客服团队的部署，记录从部分客户试点到知识维护、按技能转人工的过程。3 月复盘披露 Fin 解决超过 81% 的自有客服咨询；5 月案例以总咨询量为分母报告 83% 自动化率。证据 A，详细度 11。[内部复盘](https://www.intercom.com/blog/automate-customer-service-while-improving-customer-experience) · [自用案例](https://fin.ai/customers/fin-support-team)

## 2026-12-07 修订

- 新增 daa International 机场咨询案例。顾问用 Copilot 整理历史项目资料、起草报告并逐份核实后向客户交付。一名员工估计例行事务每周节省数小时；团队平均值与工期收益未知。证据 A，详细度 9。[微软访谈](https://news.microsoft.com/source/emea/features/designing-tomorrows-airport-journeys-with-the-help-of-microsoft-copilot/) · [官方 X 帖](https://x.com/Microsoft/status/2128949965774884868)

- Lowe’s（openai-009）原条目仅提及企业报告。本次补入顾客端与员工端的实际用法、超过 1,700 家门店的上线范围，以及截至 2026 年 5 月 20 日员工端累计超过 500 万次提问。累计使用量来自管理层电话会第 6 页，单次回答的准确率和节省工时仍待核实。证据 B → A，详细度 6 → 10。[公司上线公告](https://corporate.lowes.com/newsroom/press-releases/lowes-deploys-first-scale-ai-assistant-retail-associates-05-05-25) · [财报电话会第 6 页](https://corporate.lowes.com/sites/lowes-corp/files/Quaterly-results/low-usq-transcript-2026-05-20-1.pdf#page=6)

## 2026-11-30 修订

- Moderna（openai-007）从报告汇总入口改为逐案例访谈，并补入股东信。采用企业版两个月内有 750 个 GPT，40% 的周活用户创建过 GPT。2025 年股东信披露公司累计编写超过 4,000 个，持续活跃数量未知。移除原条目中缺乏原文支持的向量检索架构。证据 B → A，详细度 6 → 11。[案例访谈](https://openai.com/index/moderna/) · [股东信](https://www.modernatx.com/media-center/all-media/blogs/moderna-2025-shareholder-letter)
- Chip Ganassi Racing（openai-005）从客户故事首页改为车队专题。旧条目的单车超过 200 个传感器、每小时近十亿个数据点已定位到早期专题，保留为输入规模。各工具的上线范围改为未明确。11 月公布的扫描件转 CAD 为研发测试，按独立用途标注。证据 B → A，详细度 7 → 9。[车队专题](https://openai.com/index/chip-ganassi-racing/) · [研发进展](https://openai.com/index/accelerating-engineering-for-the-physical-world/)

## 2026-11-23 修订

- 新增 Stripe Minions。Stripe 于 2 月 19 日披露每周合并超过 1,300 个由助手编写、经工程师评审的 PR。记录了隔离开发机、固定检查和最多两轮 CI。数量属于当时的工程团队自报。[工程复盘](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2) · [官方 X 帖](https://x.com/stripe/status/2024574740417970462)
- 修订 Indeed（openai-010）。原条目仅列为企业报告代表案例，未记录实验数字。现改用 Invite to Apply 专题，补入相对传统邀请的申请开始量提升 20%、下游成功指标提升 13%，以及独立一项模型对比中 token 用量下降 60%。证据 B → A，详细度 4 → 12。上述结果均由项目参与方披露。[案例原文](https://openai.com/index/indeed/)

## 已完成

- Datawhale 从20条补齐到官方首批24条。
- 原有20条 Datawhale 案例改用官方逐案例链接。
- 厂商案例统一标记为“厂商或客户披露”。
- 为每条案例增加来源账本、字段边界、证据等级和查阅日期。
- 页面支持按一级行业和证据等级筛选。
- 数据从单一HTML拆分为可校验JSON。
- 增加六维详细度评分，首页优先按深度、标准、概览分类。
- 新增11条跨厂商深度案例，覆盖银行、电信、零售、航空制造、医疗器械、临床研究、制造与软件工程。
- 新增8条企业自述深度案例，覆盖Uber、Grab、Bosch、BMW、McKinsey、Block、Telstra和DoorDash；优先采用企业工程博客、内部平台复盘及投资者原始材料。
- 用BBVA自有材料替换原OpenAI汇总入口，并补充用例漏斗、专业复核、内部推广网络和采用结果。
- 收录拜耳与Thoughtworks的PRINCE案例：技术复盘作为主来源、合著论文作为补充来源，记录有限用户反馈与未独立审计的边界。
- 收录Nubank五类生产客服Agent：记录SOP/工具/评测/A-B上线链路；区分百分点改善、对照组和仍低于人工的场景。
- 收录Meta特定合规领域专家知识系统：记录知识文件、recipe、人工检查点与回归测试；不外推为全公司部署。
- 收录Doctolib共享AI平台：记录评测、网关、Agent模板及单个生产beta周期；不外推为所有产品的平均交付速度。

## 当前主要缺口

### 1. Palantir 官网首页复用

11条案例仍共同指向 `https://www.palantir.com/new-homepage/`。页面上可以找到客户引述，但应逐条替换为案例演示、报告、视频或可定位章节。

### 2. Oscar Health 指标口径

原汇总入口已定位至报告第 21 页。仍需补充样本量、观察周期及人工转接规则。

### 3. 独立证据缺失

当前130条均未记录独立核验材料。后续可优先寻找：

- 客户财报与监管文件；
- 客户自己的技术博客或新闻稿；
- 学术、政府或行业研究；
- 第三方审计、评估或公开招投标材料。

### 4. 模板化分析

部分旧案例仍复用相同的架构、FDE动作和可迁移方法。下一阶段应优先重写高价值案例，而不是继续增加数量。

## 下一批优先核验

1. GE Aerospace：区分公司产量增长与Palantir系统贡献。
2. PG&E：避免把整体野火影响面积下降直接归因于单一平台。
3. Airbus：核对33%生产加速与17亿美元节省的具体时期和口径。
4. Oscar Health 的即时答复及无需转人工指标，优先寻找客户自己的统计说明。
5. Palantir首页中的United Airlines、Fujitsu、Walgreens、Lowe's、AT&T、Parexel等案例深链接。
