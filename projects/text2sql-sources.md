# Text2SQL · 指标与实验条件

[返回项目](text2sql.md)

## 评价定义

| 指标 | 定义 |
| --- | --- |
| EX | 预测 SQL 与标准 SQL 执行结果一致的比例 |
| VES | 仅对结果一致的 SQL，按标准与预测执行耗时比的平方根计分 |
| NSR | 全体问题中，召回的目标模式元素数量占目标元素总量的比例 |
| SRR | 所需模式元素被完整召回的问题比例 |

## 实验条件

交通子集共 343 题：铁路 40、汽车 84、货运 106、共享单车 113。完整 BIRD 开发集结果单独报告。同模型 DIN-SQL 对照采用 DeepSeek-Chat；输入、输出 Token 为整组实验累计量。

分阶段“一致”计数依次为 222、224、226、231、238、240，分母为全部 343 题。238 的阶段归属以自纠错阶段的报告为参照。分阶段加入组件的增益不等同于各组件独立因果效应。

240 个执行一致预测中有 5 个语义错误，人工复核结果为 235/343。VES 反映 SQL 执行效率，不是模型服务吞吐或端到端延迟。

## 技术参考

[Contextual information-enhanced large language model for traffic data query](https://doi.org/10.1093/tse/tdag025)，Transportation Safety and Environment, 2026, 8(2), tdag025。

[RSL-SQL](https://github.com/Laqcce-cao/RSL-SQL) 提供双向模式链接、信息增强、候选选择与多轮自纠错的方法和实现基础。本项目开展交通领域适配、提示校准及实验研究。5.54 个百分点的对照对象为 DIN-SQL。
