# Text2SQL 来源与实现边界

[返回项目页](text2sql.md)

## 论文

Baichuan Wang, Xuekai Cen, Liang Zheng. *Contextual information-enhanced large language model for traffic data query*. Transportation Safety and Environment, 2026, 8(2), tdag025. [DOI 与原文](https://doi.org/10.1093/tse/tdag025)。图 1、图 4 从用户提供的正式论文直接提取，按 CC BY 4.0 署名引用。

| 内容 | 位置 |
| --- | --- |
| 上下文、Few-shot、五阶段流程 | 第 3–5 页，第 3.1–3.2 节，Fig. 1 |
| 数据集、EX / VES / NSR / SRR | 第 6 页，第 3.3 节，式 (1)–(4) |
| 交通子集对照、Token 用量 | 第 6 页 Table 2 |
| 完整开发集 EX、模式链接与阶段结果 | 第 7 页 Table 3–5 |
| 240 个执行一致样本及 5 个语义错误 | 第 6–7 页，第 4.1 节 |
| 双层误差分析及提示校准 | 第 7–8 页，第 4.3 节，Table 6 |
| 本人作者贡献 | 第 9 页 Author contributions |

## 本地实验记录核对

以下汇总来自已完成的实验记录。交通目录 `dev.json` 共 343 题，四个数据库题数为 trains 40、cars 84、shipping 106、bike_share_1 113。

| 本地阶段位置 | 一致数 / 工作簿记录数 | 对应论文阶段 |
| --- | --- | --- |
| SQL1/query_results_final.xlsx | 222 / 343 | 初始 SQL |
| SQL1.5/query_results_final.xlsx | 224 / 343 | 双向模式链接 |
| SQL2/query_results_final.xlsx | 226 / 343 | 上下文增强 |
| 二元选择/query_results_final.xlsx | 231 / 343 | 二元选择 |
| 交通目录根部 query_results_final.xlsx | 238 / 343 | 与论文自纠错阶段计数吻合；文件名未明确阶段，阶段归属以论文 Table 5 为参照 |
| 校正提示后sql/query_results_final.xlsx | 240 / 343 | 提示校准 |
| din-sql/query_results_final.xlsx | 221 / 343 | DIN-SQL |

以上数值按“一致”标签计数，分母为全部 343 题。完整开发集 EX、VES、Token 和模式召回指标引用正式论文。历史个案分析包含问题方向与标准 SQL 条件不一致等情况，个案判断不能替代整体评价及人工语义复核。

## RSL-SQL 继承关系

上游：[Laqcce-cao/RSL-SQL](https://github.com/Laqcce-cao/RSL-SQL)。项目在其基础上开展交通领域适配和修改；以下链接为上游技术参考，不作为本项目修改版代码。

- [双向模式链接实现](https://github.com/Laqcce-cao/RSL-SQL/blob/main/src/bid_schema_linking.py)：读取 SQLite 结构，从预测 SQL 和 evidence 做字段字符串匹配，合并模型输出并过滤模式元素。
- [信息增强入口](https://github.com/Laqcce-cao/RSL-SQL/blob/main/src/step_2_information_augmentation.py)、[二元选择入口](https://github.com/Laqcce-cao/RSL-SQL/blob/main/src/step_3_binary_selection.py)：上游已有对应模块。
- [自纠错实现](https://github.com/Laqcce-cao/RSL-SQL/blob/main/src/step_4_self_correction.py)：已有执行反馈、循环修正和最多 5 次尝试的代码。该上限为上游代码配置，项目实验设置以论文描述为准。

本项目工作侧重交通领域实验、误差分析、提示校准及论文研究。EX 提升 5.54 个百分点的对照对象是论文 Table 2 中的 DIN-SQL，而非 RSL-SQL。
