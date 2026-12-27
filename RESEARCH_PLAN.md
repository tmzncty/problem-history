# 问题史研究计划

## 当前研究范围

**技术与劳动，1817—1966，英美三个情境。** [总论](studies/technology-labour/synthesis.md)、[三章](studies/technology-labour/README.md)和[史料表](studies/technology-labour/sources.md)第一版已成。日常研究只复核下表的判断，优先找能够推翻或缩小现有结论的原文。

| 编号 | 待查问题 | 可以怎样改变正文 | 状态 |
|---|---|---|---|
| B1 | 1928—1937 年美国职业乐师或其工会如何描述有声电影、广播或录音对演奏机会的影响？ | 对照参议院报告第 V 页的假设，补入一位有出处的当事人或组织。分清乐师、工会与委员会，不能拿行业宣传当个体经历 | 待查 |
| A1 | 1817—1848 年英国棉织工本人怎样在请愿原件或证词中解释工资下降？ | 对照卡莱尔、曼彻斯特、博尔顿的议会转述，检验机器归因及救济诉求 | 待查 |
| C1 | 1964—1966 年《三重革命》或其反对者有没有直接回应对方关于就业与收入的前提？ | 查听证、公开答复或同期评论原页，补强或修正第三章关于接收与反驳的判断 | 待查 |
| BC | 1964—1966 年委员会是否直接援引 1937 年研究对总量和个人处境的区分？ | 只查正文、注释、工作报告或听证中的明确引用与用途。若只继承测量技术，维持未定 | 待查 |
| B2 | 参议院报告罗马页 V、Green 第 60 页和 Commons 第 241 页的扫描件是否支持转写？ | 用原页核校三处定位及上下文，记录版本与勘误。仅重复 OCR 不算进展 | 待查 |

### 每次只处理一行

1. 读主分支、最近提交、相关未合并 PR 和上次查证记录。按表序选第一条可推进的待查项。已有 PR 的跳过，先前受阻的只有新馆藏、可访问原页或具体新线索出现时才重试。
2. 开始前指出要检验的章节与判断。沿引文查证时，只跟到能回答该判断的原文。就业法沿革、货币政策、印刷、标准、软件项目都已另列，不能从它们另起日更课题。
3. 每项最多形成一个小改动。有实质进展时，正文、史料表和本表一起更新。将状态改为“已核”“证据不足”或“受阻”，写明依据及重开条件。无有效证据不改正文，不把检索无果写成历史结论。
4. 一个判断得到处理即停。所有项已核、受阻、证据不足或在审时静默结束。不得自行加行、改研究范围或回到旧文末尾的待办。新的选题由维护者另定。

下列阶段保留原研究设计，供核对完成度。日更选题以上表为准。

## Phase 0 — Method calibration

- [x] `docs/METHOD.md`：Problem Episode、formulation、presupposition、answer-space、competition；
- [x] `docs/FAILURE-MODES.md`：至少 10 类后见之明/同词同问题/线性进步等错误，并配 AI 自检问题；
- [x] `schemas/problem-episode.schema.json`（Draft 2020-12 原型、虚构 fixtures 与 validator）；
- [x] 关系类型：continuous / reformulated / transformed_successor / split / merged / displaced / revived / analogy_only / unrelated / undetermined；
- [x] source citation 最小规范（见 `docs/DATA_MODEL.md`）；
- [x] [五段校准文本与参照答案](studies/m0-calibration/machine-intelligence/README.md)已备。
- [ ] 两份独立盲判和分歧复核记录。

验收：能稳定区分“明确问题 / 可支持前提 / 研究者推断”。若做不到，先改方法。

## Phase 1 — Pilot selection

[五题比较](research/pilot-selection.md)与[选题决议](research/pilot-decision.md)已完成。候选包括

1. 文学有什么用；
2. 知识与身份；
3. 机器能否思考；
4. 技术是否替代劳动；
5. 现代国家/现代化。

每个候选至少记录：重要研究 ≥2、可能历史断点 ≥3、一手材料可得性、跨 50 年可能性、最严重后见之明风险、与概念史/思想史重叠程度。

产物：`research/pilot-selection.md`。选择最适合验证方法的 pilot，而不是最宏大的题目。

## Phase 2 — Source pack

已建立[史料表](studies/technology-labour/sources.md)，转写、原页和沿用的考证分开标注。

- [x] 不同时点的历史文本；
- [x] 制度/教育/出版/技术语境材料（按题目需要）；
- [x] edition/page/date metadata；
- [x] 竞争群体材料；
- [x] 明确记录缺失与代表性偏差。

此阶段只证明材料基础，不急着写总论。

## Phase 3 — Three Problem Episodes

已完成[三章](studies/technology-labour/README.md)。每个包含：

- context；
- actor formulation；
- vocabulary/institutions；
- presuppositions；
- competing formulations；
- answer space；
- ≥3 条一手证据；
- predecessor/successor relation；
- hindsight risk；
- 为什么它不是“同一永恒问题换个人回答”的论证。

## Phase 4 — Synthesis

已完成[总论与分叉图](studies/technology-labour/synthesis.md)，重点解释 formulation 和可问范围如何改变。不得预设一定存在“旧问题被新问题取代”；只有材料支持时才这样判断。

同时生成一张问题变形图，允许分叉、竞争、断裂和 dormant，不强迫线性链。

## Phase 5 — Failure cases

建立 `studies/failure-cases/`，至少覆盖：

- 同词异问题；
- 异词近连续；
- 不同群体互不承认对方问题；
- 后人理论化实践困境；
- 问题无答案地消失。

用这些反例检验 schema 和 METHOD。

## Phase 6 — Computational assistance

只有 Phase 3–5 稳定后才做：关键词/搭配、semantic shift、context neighborhood、citation/co-occurrence、LLM candidate extraction。

所有结果只能标记 candidate/lead/anomaly，并附回到原文的核验链。

## Phase 7 — Multi-problem relations

成熟后才探索多个问题如何产生、阻塞、重构彼此。此阶段才值得做图谱/UI；可视化不得先于研究模型。

## 每阶段门禁

- 一手文本可定位；
- inference 显式；
- 主动找竞争框架和反例；
- 不按今天的问题强迫过去；
- 不以算法输出代替史料判断；
- 单次查证结束后按当前范围停笔。
