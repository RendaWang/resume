# 综述生成：实验来源与技术参考

[返回项目页](literature-review.md)

## 版本与来源

- 旧版：CVCI2026_207 论文，*From Manual Synthesis to Automated Insight: An LLM-Based Literature Review Framework in Human–Intelligent Cockpit Interaction Research*。第 2 页 Fig. 1 为框架图；第 3–4 页为实验设计；第 4–5 页 Table I–IV 为检索、排序、证据卡和草稿结果。框架图直接提取自论文。
- 新版：三阶段研究系统，以 2026-11-25 方法锁定和实验报告为结果范围；两代项目以方法与任务划分，不对应已发布的软件产品版本号。
- 新版检索、筛选、证据管理、生成与评估均由本人完成。人工评价包含独立评价者及分歧裁决，具体样本见下表；底层模型、语料及第三方方法保持原有来源归属。

## 新版实验索引

以下为研究记录中的相对位置标识，不是本公开仓库的文件链接。

| 实验 | 记录位置 | 样本与解释 |
| --- | --- | --- |
| 检索 | `StageI_Retrieval/results/citation_test/h5_final_test/H5_final_test_report.md` | 131 源综述、1,358 Query；525 完整图、833 回退。完整图样本非随机，主结果采用包含回退的全 TEST |
| 筛选 | `StageII_Screening/formal_llm_comparison_preparation/formal_llm_validation_report.md` | 25 Query × 10 对；人工 Gold 为 include 61、exclude 163、uncertain 26。两组均用 deepseek-flash；Generic 在前 91 条后中断恢复，属于分批执行，不是单次不中断运行 |
| 证据抽取 | `docs/EXPERIMENT_RESULTS.md`，Stage II Evidence Curation | 61 对抽取、30 对双人核验；Facet Coverage 74.72% → 79.17%。字段完全支持的 pooled 分数为 Generic 205/218、Guided 208/223，不能仅凭覆盖增益宣称证据支持全面改善 |
| 聚焦短稿 | `docs/EXPERIMENT_RESULTS.md`，Stage III 正式主稿双人盲评 | 两主题六稿；Q1690 的发现清单 15 条、Q429 为 21 条，先按题计算再宏平均。B0/B1/B2 稿件长度不同 |
| 后置核验 | `StageIII_ReviewSynthesis/formal_test_run01/verification_effect_audit_v1/verification_effect_report.md` | 34 处实质修改；原缺句级引文的 37 行中，32 行后稿仍缺对应句级 ID。后稿不能作为人工确认的修复结果 |
| 长稿与方法选择 | `docs/FRAMEWORK_METHOD_LOCK_2026-11-25.md`、`docs/FINAL_FRAMEWORK_EXPERIMENT_REPORT_2026-11-25.md` | 五题 Protocol / 简单组完成配对，前者约多用 8% Token；关系抽样检查为模型辅助评价，不能替代人工 Gold 或同条件质量排名 |

## 指标定义

- Recall@K：Top-K 命中的唯一目标文献 ID 占该查询目标文献 ID 的比例；Macro 为查询等权平均。目标为源任务中可映射引用，不代表完整相关文献集合。
- 筛选 Accuracy：三分类预测与人工 Gold 一致的比例；Macro-F1 为三个类别 F1 的等权平均。
- Finding Coverage：对预先固定的独立发现清单计算覆盖，按主题等权平均。
- Fully Supported Claim Rate：人工判定完全受到来源支持的论断比例。
- Citation Correctness：已引用的实质论断中，引用正确的比例；不能等同于全文全部论断的支持率。
- 程序检查、模型辅助评价、人工 Gold 与人工盲评分开报告；不将池外 ID 为 0 写成幻觉率为 0。

## 关键实现入口

| 模块 | 实现位置与职责 |
| --- | --- |
| 引用图 | `StageI_Retrieval/src/fetch_citation_graph_test.py`：请求、分页缓存与限流；`eval_clean_citation_test_h5.py::preflight`：冻结路由及文本回退校验 |
| 筛选与证据 | `StageII_Screening/formal_llm_comparison_preparation/run_screening_llm.py`：Protocol 输入、三类输出校验与请求日志；`StageII_Screening/run_evidence_curation.py::validate`：字段与摘句校验；`StageII_Screening/build_evidence_repository.py`：构建证据库 |
| 生成与恢复 | `StageIII_ReviewSynthesis/run_stage3_formal_test.py::preflight`：输入 / Prompt 哈希、Paper / Evidence ID、摘句和同池检查；`load_or_call`：缓存模型与完成状态检查；`check_citations`：章节和引用形式校验；`run_topic`：分步输出与异常记录 |

## 基础方法与外部项目

[Semantic Scholar](https://www.semanticscholar.org/)、[FAISS](https://github.com/facebookresearch/faiss)、[BGE](https://github.com/FlagOpen/FlagEmbedding) 为基础服务或工具。SurGE 为新版研究语料与任务来源。外部综述生成项目仅按实验中的参考或适配角色使用，不将其原生能力、数据或结果归为个人原创。

本页为方法与结果索引；完整代码、第三方语料、论文全文及原始人工标注不随作品集发布。
