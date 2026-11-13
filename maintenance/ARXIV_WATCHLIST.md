# 预印本与待定出版状态追踪表

维护流程见 [MAINTENANCE.md](../MAINTENANCE.md)。按 arXiv ID 或 DOI 去重；同一论文在多个分类或 README 中的出现位置需要一起更新。

## 初始化说明

- 建表日期：2026-09-11。来源：仓库提交 `f4518392e92e467157f06cd137fe363f9ca4d1e9` 的 PAPERS.md。
- 本表仅提取 venue 列为 `arXiv YYYY` 的条目，未联网核验，核验日期为空；“原索引标注”不代表当前真实发表状态。
- 共 20 篇唯一论文；首次执行仍须扫描 README 独有条目、其他预印本平台以及已有 venue 但缺少官方证据的条目，并加入需要跟踪的候选。
- 2026-11-13 复核后：15 篇活跃（14 篇 arXiv、1 篇已提前上线待最终版本的论文），17 篇归档。原 16 个活跃身份均有本周检查记录；S-OBI 已确认 ICIG 2026 正式出版并归档，新增收录的 SPEAR 也直接归档。JieZi 的 ACM 正式出版核验仍受阻，FROD 等待 proceedings，Relational 等待最终版本。初始 20 篇的历史身份全部保留。
- PD-OBS 的两行分别指数据集和方法；以同一个 arXiv ID 跟踪。Chronicles-OCR 也跨分类出现；重复次数只统计 PAPERS.md。
- 本表按 ID 排序方便检查旧论文；实际每周检查全部活跃条目。证据列可链接至本周记录中的详细核验依据。

## 活跃条目

| 稳定 ID | 论文 / 项目（当前索引名称） | 原索引标注 | PAPERS 行数 | 最新核验日期 / 版本 | 当前结论 | 证据 / 下次动作 |
| --- | --- | --- | --- | --- | --- | --- |
| [2401.12467](https://arxiv.org/abs/2401.12467) | An Open Dataset for the Evolution of Oracle Bone Characters: EVOBC | arXiv 2024 | 1 | 2026-11-13 / v2 (2024-02-13) | 本轮未发现可核对的新录用或正式出版证据 | arXiv 元数据、Crossref/OpenAlex 标题检索及 OpenReview 检索已查；未绑定不匹配结果；[本周证据](weekly/2026-11-13.md#2-旧论文状态核验)；下周继续 |
| [2409.15893](https://arxiv.org/abs/2409.15893) | Unsupervised Attention Regularization Based Domain Adaptation for Oracle Character Recognition | arXiv 2024 | 1 | 2026-11-13 / v1 (2024-09-24) | 本轮未发现可核对的新录用或正式出版证据 | arXiv 元数据、Crossref/OpenAlex 标题检索及 OpenReview 检索已查；未绑定不匹配结果；[本周证据](weekly/2026-11-13.md#2-旧论文状态核验)；下周继续 |
| [2411.17837](https://arxiv.org/abs/2411.17837) | OracleSage: Towards Unified Visual-Linguistic Understanding of Oracle Bone Scripts through Cross-Modal Knowledge Fusion | arXiv 2024 | 1 | 2026-11-13 / v1 (2024-11-26) | 本轮未发现可核对的新录用或正式出版证据 | arXiv 元数据、Crossref/OpenAlex 标题检索及 OpenReview 检索已查；未绑定不匹配结果；[本周证据](weekly/2026-11-13.md#2-旧论文状态核验)；下周继续 |
| [2506.03798](https://arxiv.org/abs/2506.03798) | CoLa: Chinese Character Decomposition with Compositional Latent Components | arXiv 2025 | 1 | 2026-11-13 / v1 (2025-06-04) | 本轮未发现可核对的新录用或正式出版证据 | ICLR 2026 的对应 OpenReview 记录为 Rejected_Submission；不推断其他投稿结果；[本周证据](weekly/2026-11-13.md#2-旧论文状态核验)；下周继续 |
| [2506.19208](https://arxiv.org/abs/2506.19208) | Ancient Script Image Recognition and Processing: A Review | arXiv 2025 | 1 | 2026-11-13 / v1 (2025-06-24) | 本轮未发现可核对的新录用或正式出版证据 | arXiv 元数据、Crossref/OpenAlex 标题检索及 OpenReview 检索已查；未绑定不匹配结果；[本周证据](weekly/2026-11-13.md#2-旧论文状态核验)；下周继续 |
| [2510.26114](https://arxiv.org/abs/2510.26114) | OracleAgent: A Multimodal Reasoning Agent for Oracle Bone Script Research | arXiv 2025 | 1 | 2026-11-13 / v1 (2025-10-30) | 本轮未发现可核对的新录用或正式出版证据 | ICLR 2026 对应记录为 Withdrawn_Submission；这不等于 arXiv 论文撤回；[本周证据](weekly/2026-11-13.md#2-旧论文状态核验)；下周继续 |
| [2511.00076](https://arxiv.org/abs/2511.00076) | Bridging Vision, Language, and Mathematics: Pictographic Character Reconstruction with Bézier Curves | arXiv 2025 | 1 | 2026-11-13 / v1 (2025-10-29) | 本轮未发现可核对的新录用或正式出版证据 | arXiv 元数据、Crossref/OpenAlex 标题检索及 OpenReview 检索已查；未绑定不匹配结果；[本周证据](weekly/2026-11-13.md#2-旧论文状态核验)；下周继续 |
| [2601.06753](https://arxiv.org/abs/2601.06753) | Towards Computational Chinese Paleography | arXiv 2026 | 1 | 2026-11-13 / v2 (2026-01-29) | 本轮未发现可核对的新录用或正式出版证据 | arXiv Comments 仍为 position paper in progress；[本周证据](weekly/2026-11-13.md#2-旧论文状态核验)；下周继续 |
| [2604.09668](https://arxiv.org/abs/2604.09668) | Decoding Ancient Oracle Bone Script via Generative Dictionary Retrieval | arXiv 2026 | 1 | 2026-11-13 / v1 (2026-04-01) | 本轮未发现可核对的新录用或正式出版证据 | arXiv 仍称 under review at Nature Machine Intelligence；Crossref/OpenAlex/OpenReview 未找到可绑定录用记录；[本周证据](weekly/2026-11-13.md#2-旧论文状态核验)；下周继续 |
| [2604.12865](https://arxiv.org/abs/2604.12865) | From Edges to Meaning: Semantic Line Sketches as a Cognitive Scaffold for Ancient Pictograph Invention | arXiv 2026 | 1 | 2026-11-13 / v2 (2026-04-15) | 本轮未发现可核对的新录用或正式出版证据 | arXiv 元数据、Crossref/OpenAlex 标题检索及 OpenReview 检索已查；未绑定不匹配结果；[本周证据](weekly/2026-11-13.md#2-旧论文状态核验)；下周继续 |
| [2605.11960](https://arxiv.org/abs/2605.11960) | Chronicles-OCR: A Cross-Temporal Perception Benchmark for the Evolutionary Trajectory of Chinese Characters | arXiv 2026 | 2 | 2026-11-13 / v2 (2026-09-28) | 本轮未发现可核对的新录用或正式出版证据 | 仍为 v2（2026-09-28）；ICLR 2027 同题记录仅为 Submission，不能升级 venue；[本周证据](weekly/2026-11-13.md#2-旧论文状态核验)；下周继续 |
| [2606.25906](https://arxiv.org/abs/2606.25906) | OracleAnalyser: Analysing Implicit Semantics of Oracle Bone Scripts through MLLMs with Post-training | arXiv 2026 | 1 | 2026-11-13 / v1 (2026-06-24) | 本轮未发现可核对的新录用或正式出版证据 | arXiv 元数据、Crossref/OpenAlex 标题检索及 OpenReview 检索已查；未绑定不匹配结果；[本周证据](weekly/2026-11-13.md#2-旧论文状态核验)；下周继续 |
| [2608.11741](https://arxiv.org/abs/2608.11741) | JieZi: A Large-Scale Expert-Audited Dataset and Benchmark for Ancient Chinese Character Exegesis | ACM MM 2026 Dataset Track Oral (accepted; proceedings pending) | 1 | 2026-11-13 / v1 (2026-08-12) | 已录用，待出版：ACM MM 2026 Dataset Track Oral | [官方程序](https://2026.acmmm.org/site/program-data.json) / mds027 本周复核；[DOI 10.1145/3767308.3838650](https://dl.acm.org/doi/10.1145/3767308.3838650) 的 Crossref 出版日期 11 月 9 日现已过，但 ACM HTML/PDF 403、浏览器验证未通过，仍未确认正式出版；[本周证据](weekly/2026-11-13.md#2-旧论文状态核验)；继续核对正式页面和字体/任务口径 |
| [2609.17227](https://arxiv.org/abs/2609.17227) | FROD: Feature Matching Residual Denoising Oracle Bone Decipher | arXiv 2026 | 1 | 2026-11-13 / v1 (2026-09-15) | 已录用，待出版：ICONIP 2026 | [官方程序数据](https://iconip2026.org/data/iconip2026-program.json) 的 P180 与标题、七位作者一致；[本周证据](weekly/2026-11-13.md#2-旧论文状态核验)；跟踪正式 proceedings / DOI |
| [10.1038/s40494-026-03044-y](https://www.nature.com/articles/s40494-026-03044-y) | Relational graphic structure supports diachronic retrieval of wholly unseen ancient Chinese character identities | npj Heritage Science 2026 (advance online) | 1 | 2026-11-13 / Article in Press | 出版社已上线同行评审后接收稿，最终 Version of Record 待替换 | [Nature](https://www.nature.com/articles/s40494-026-03044-y) 明确 final version pending；[本周记录](weekly/2026-11-13.md#2-旧论文状态核验)；跟踪最终元数据和资源 |

## 补充候选与归档规则

新增跟踪对象沿用上表字段：非 arXiv 论文将 ID 列填写 DOI 或其他稳定键，注明来源平台。已录用的论文继续留在活跃区，直至正式出版证据和索引同步完成。不要因为年份久远或本周未查到新信息而移出活跃区。

## 已发表且已同步（归档）

| 稳定 ID | 论文 / 项目 | 正式发表状态 | 证据 |
| --- | --- | --- | --- |
| [2505.03836](https://arxiv.org/abs/2505.03836) | Explainable Coarse-to-Fine Ancient Manuscript Duplicates Discovery (OBD-Finder) | EMNLP 2026 System Demonstrations | 2026-10-30 核验：[ACL Anthology](https://aclanthology.org/2026.emnlp-demos.23/) 与正式 PDF，pp. 235–241；核心七位作者、同一项目、两级匹配方法和 63 对重片对应，正式版作者名单有调整；[本周证据](weekly/2026-10-30.md#2-旧论文状态核验) |
| [2508.10113](https://arxiv.org/abs/2508.10113) | Interpretable Oracle Bone Script Decipherment via Progressive Glyph Analysis with LVLMs (PD-OBS) | Findings of EMNLP 2026 | 2026-10-30 核验：[ACL Anthology](https://aclanthology.org/2026.findings-emnlp.1535/) 与正式 PDF，pp. 32654–32674；五位作者、PD-OBS、渐进式字形分析与项目链接对应；已同步两处 PAPERS 和 README，训练代码仍待发布；[本周证据](weekly/2026-10-30.md#2-旧论文状态核验) |
| [2608.27169](https://arxiv.org/abs/2608.27169) | Ancient-Bench | Findings of EMNLP 2026 | 2026-10-30 补录并归档：[ACL Anthology](https://aclanthology.org/2026.findings-emnlp.1758/) 与正式 PDF，pp. 37595–37626；12 位作者、2,700 图和官方项目对应；[本周审核](weekly/2026-10-30.md#3-新增论文与候选审核) |
| [2303.07012](https://arxiv.org/abs/2303.07012) | AGTGAN: Unpaired Image Translation for Photographic Ancient Character Generation | ACM MM 2022 | DOI [10.1145/3503161.3548338](https://doi.org/10.1145/3503161.3548338)，正式论文元数据已核对；arXiv 为后续预印本入口 |
| [2604.06711](https://arxiv.org/abs/2604.06711) | Specializing Large Models for Oracle Bone Script Interpretation via Component-Grounded Multimodal Knowledge Augmentation | ACL 2026 Long Paper | [ACL Anthology](https://aclanthology.org/2026.acl-long.1626/)；DOI [10.18653/v1/2026.acl-long.1626](https://doi.org/10.18653/v1/2026.acl-long.1626) |
| [2604.11299](https://arxiv.org/abs/2604.11299) | Enhancing Multimodal Large Language Models for Ancient Chinese Character Evolution Analysis via Glyph-Driven Fine-Tuning | ACL 2026 Long Paper | [ACL Anthology](https://aclanthology.org/2026.acl-long.1043/)；DOI [10.18653/v1/2026.acl-long.1043](https://doi.org/10.18653/v1/2026.acl-long.1043) |
| [2607.00057](https://arxiv.org/abs/2607.00057) | Enhancing Oracle Bone Inscription Recognition via Multi-Scale Layer Attention | Information Sciences, online 2026; issue 2027 | [Elsevier DOI](https://doi.org/10.1016/j.ins.2026.124083)；PII `S0020025526010145` |
| `10.1038/s41598-026-71440-2` | Construction of multimodal oracle bone semantic reasoning and knowledge graphs in archaeology under artificial intelligence technology | Scientific Reports 2026 | Paper [10.1038/s41598-026-71440-2](https://doi.org/10.1038/s41598-026-71440-2)；Crossref/OpenAlex/Nature 元数据已核对 |
| `10.1038/s40494-026-02989-4` | ROOTS: recognizing oracle bone inscriptions via an organized tree structure | npj Heritage Science 2026 | Paper [10.1038/s40494-026-02989-4](https://doi.org/10.1038/s40494-026-02989-4)；Nature 页面与作者身份已核对；Research Square 预印本保留在 PAPERS/README |
| `10.1038/s40494-026-02995-6` | An interpretable parametric representation and open dataset for oracle bone script: adaptive Arc segmentation and SVG resource | npj Heritage Science 2026 | Paper [10.1038/s40494-026-02995-6](https://doi.org/10.1038/s40494-026-02995-6)；Nature 页面与题目/作者已核对；Research Square 预印本保留 |
| `10.1038/s40494-026-02970-1` | Denoising of oracle bone rubbing images via a residual network based on base-residual decomposition | npj Heritage Science 2026 | Paper [10.1038/s40494-026-02970-1](https://doi.org/10.1038/s40494-026-02970-1)；Nature 页面、Crossref/OpenAlex 元数据已核对 |
| `10.1038/s40494-026-03006-4` | Dual-branch segmentation of oracle bone drill chisel and its impact on group classification | npj Heritage Science 2026 | Paper [10.1038/s40494-026-03006-4](https://doi.org/10.1038/s40494-026-03006-4)；Nature 页面、Crossref/OpenAlex 元数据已核对 |
| `10.1016/j.eswa.2026.134178` | Can neural networks learn visual correspondence between pictographic oracle bone scripts and object images? | Expert Systems with Applications, online 2026; issue 2027 | Paper [10.1016/j.eswa.2026.134178](https://doi.org/10.1016/j.eswa.2026.134178)；Elsevier API、Crossref/OpenAlex 和 OBI-Survey 交叉核对；2026-10-16 已将 SSRN 旧标题 Can Neural Networks Learn the Pictographic Nature of Oracle Bone Script?（[10.2139/ssrn.6271072](https://doi.org/10.2139/ssrn.6271072)）并入本身份；三位作者、OBS-VisSem、11 类和划分协议对应；[本周证据](weekly/2026-10-16.md#2-旧论文状态核验) |
| [2510.13745](https://arxiv.org/abs/2510.13745) | UniCalli: A Unified Diffusion Framework for Column-Level Generation and Recognition of Chinese Calligraphy | ICLR 2026 Poster | 2026-10-13 核验：[ICLR 官方会议页](https://iclr.cc/virtual/2026/poster/10009779)、[OpenReview](https://openreview.net/forum?id=OSIPdrw56X)；标题、七位作者和摘要对应；[本周证据](weekly/2026-10-13.md#2-旧论文状态核验) |
| [10.21203/rs.3.rs-10039997/v1](https://doi.org/10.21203/rs.3.rs-10039997/v1) | Beyond aggregate metrics: diagnosing the long-tailed failure of oracle bone character detection and recognition | Discover Artificial Intelligence 2026 | 2026-10-13 核验：[正式出版页](https://link.springer.com/article/10.1007/s44163-026-02210-2)，Published 12 October 2026；正式 DOI 10.1007/s44163-026-02210-2；四位作者、OBIMD 与 FAR-YOLO 对应；[本周证据](weekly/2026-10-13.md#3-收录与资源核对) |
| [2606.31169](https://arxiv.org/abs/2606.31169) | Beyond Single Character: Evaluating MLLMs for Sentence-Level Oracle Bone Inscription Understanding | ICIG 2026 (online 2026; proceedings 2027) | 2026-11-13 核验：[Springer](https://link.springer.com/chapter/10.1007/978-981-92-7201-3_18) / DOI 10.1007/978-981-92-7201-3_18；First Online 2026-11-08，LNCS 17181，pp. 245–257；四位作者、95 组原始卜辞和 695 组问答对应；[本周证据](weekly/2026-11-13.md#2-旧论文状态核验) |
| [10.1007/978-981-92-7738-4_25](https://link.springer.com/chapter/10.1007/978-981-92-7738-4_25) | SPEAR: Stroke-Prior Encoding and Aggregation for Oracle Bone Inscription Image Retrieval | ADMA 2026 (online 2026; proceedings 2027) | 2026-11-13 核验：官方 Springer 全文及 PDF；First Online 2026-11-06，LNAI 17288，pp. 310–325；六位作者、OBC306 / Oracle-241 检索协议对应；完成全文质量审核后新增收录；[本周证据](weekly/2026-11-13.md#3-新增候选与质量审核) |

归档条目仍保留在本表以便追溯；如发现题目、作者或出版状态冲突，应重新激活并在周记录中说明。

