# Meta DTC 泳装广告 Q1 分析与素材 A/B 测试
Python 作品集项目 | Pandas、Matplotlib、双比例 Z 检验

## 项目概述
本项目使用匿名化的 Q1（1—3 月）广告记录，对某 DTC 泳装品牌的 Meta 广告数据做完整季度复盘。
清洗后的数据集包含 3,588 条广告记录和 40 项业务指标。
三个核心分析模块：
1. 多维度表现复盘：按时间、国家和素材维度拆解 ROAS、Spend 与 GMV，识别高价值市场和低效广告组。
2. 用户转化漏斗：构建 6 阶段对数刻度漏斗，定位从展示到最终购买过程中流失最严重的环节。
3. 素材 A/B 显著性检验：使用双比例 Z 检验比较视频素材与静态图片的 CTR，区分真实表现差异与随机波动。

月度复盘：spend 与 Meta 归因 GMV 的月度对比，以及 ROAS 与 CTR 的月度走势。

![月度花费、GMV、ROAS 与 CTR](assets/readme/monthly-performance.png)

## 技术栈
Python | Pandas | Matplotlib | NumPy | SciPy
- 数据清洗：去重、过滤异常样本、处理缺失值，并计算派生指标（ROAS、CTR、转化率）。
- 可视化：自定义转化漏斗图、市场 ROAS 对比图，以及带 95% 置信区间和合理布局间距的素材 CTR 柱状图。
- 统计分析：使用双比例 Z 检验验证 CTR 差异的统计显著性。

## 关键发现
1. 市场表现：澳大利亚的 ROAS 最高。德国的广告花费低效问题更明显，但所有主要市场的 ROAS 均高于盈亏平衡点。

各国 spend 与 ROAS 分布及 ROAS 排名（AU 最高、DE 最低）。

![国家花费与 ROAS 表现](assets/readme/country-roas.png)

2. 转化瓶颈：用户流失最严重的环节是 Landing Page → Add-to-Cart，转化率仅为 9.69%。这是核心优化目标。

6 阶段对数刻度转化漏斗，逐步标注阶段转化率。

![六阶段转化漏斗](assets/readme/conversion-funnel.png)

3. 素材洞察：视频素材的 CTR 为 2.250%，静态图片为 2.151%，差异具有统计显著性（$p < 0.05$），视频表现更优。

视频与静态素材 CTR 对比（含 95% 置信区间）。

![素材 A/B 测试 CTR 对比](assets/readme/creative-ab-test-ctr.png)

## 业务建议
✅ 将更多预算转向澳大利亚，以扩大盈利回报。
✅ 暂停或迭代德国的低效广告组，尽量节省浪费的花费。
✅ 后续 Campaign 优先使用视频素材，同时降低静态广告的占比。
✅ 优化商品详情页、尺码指南和用户生成内容，提升 Landing-Page-to-ATC 转化率。

## 项目局限
本 A/B 分析属于回顾性观察研究，而非正式的在线随机对照实验（RCT）。受众分配、预算波动和季节性混杂变量无法完全排除。结论体现的是强相关性，而非严格因果关系。如需完成最终因果验证，建议开展正式的在线随机实验。

## 文件说明
- Meta_Ads_Swimwear_Q1_Analysis.ipynb：完整分析 Notebook，包含代码、可视化调整和详细的 Markdown 说明。
- To C meta ads Swimsuit Q1.xlsx：匿名化原始广告数据集。
