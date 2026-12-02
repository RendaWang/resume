# 综述生成 · 指标与实验条件

[返回项目](literature-review.md)

## 分阶段评价

| 环节 | 样本与定义 |
| --- | --- |
| 检索 | 131 源综述、1,358 查询。Recall@K 以可映射的唯一目标引用为分母，Macro 按查询等权平均 |
| 筛选 | 25 查询 × 10 对；人工 Gold 为纳入 61、排除 163、不确定 26。Accuracy 为三分类一致率，Macro-F1 对三类等权 |
| 证据抽取 | 61 对抽取、30 对匿名双人核验；Facet Coverage 为 74.72% → 79.17%，pooled 完全支持为 205/218 → 208/223，两者分别解释 |
| 聚焦短稿 | 两主题六稿；发现清单为 15 条与 21 条，先逐题计算再宏平均；稿件长度不同 |

检索中 525 个查询具有完整图，833 个回退文本。完整图样本非随机，主结果采用全体查询。筛选两组同为 deepseek-flash；Generic 在前 91 条后恢复执行，属于分批运行。

## 生成与核验

Finding Coverage 为独立发现清单覆盖率；Fully Supported Claim Rate 为完全受来源支持的论断比例；Citation Correctness 仅评价已引的实质论断。

程序校验检查 ID 格式、引用池、摘句和输入一致性。模型辅助评分与人工盲评分别报告。B2 后置修改未形成经过完整人工复核的稳定修复结论。长稿与反馈扩展采用保守停止规则，质量收益仍需独立来源核验。

## 技术基础

SurGE 提供语料与检索任务；[FAISS](https://github.com/facebookresearch/faiss)、[BGE](https://github.com/FlagOpen/FlagEmbedding)、[Semantic Scholar](https://www.semanticscholar.org/) 和 DeepSeek 为基础工具或服务。AutoSurvey、SurveyGen 等作为研究参考或适配对照。

旧版研究：*From Manual Synthesis to Automated Insight: An LLM-Based Literature Review Framework in Human–Intelligent Cockpit Interaction Research*，CVCI 2026。两代使用不同数据、任务和评价口径。
