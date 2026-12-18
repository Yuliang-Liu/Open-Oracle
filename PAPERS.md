# Open-Oracle Paper Index

> Last updated: 2026-12-18. This file is a task-oriented bibliography for AI-assisted oracle bone inscription (OBI) and oracle bone script (OBS) processing. Rows are ordered by first public year within each section when a year is available. PRs are welcome.

## Contents

- [Surveys and Knowledge Resources](#surveys-and-knowledge-resources)
- [Datasets and Benchmarks](#datasets-and-benchmarks)
- [Decipherment and Interpretation](#decipherment-and-interpretation)
- [Multimodal Reasoning and Agent Systems](#multimodal-reasoning-and-agent-systems)
- [Recognition and Classification](#recognition-and-classification)
- [Detection and Segmentation](#detection-and-segmentation)
- [Retrieval and Matching](#retrieval-and-matching)
- [Rejoining and Association](#rejoining-and-association)
- [Restoration and Generation](#restoration-and-generation)
- [Broader Ancient Script and Character Evolution](#broader-ancient-script-and-character-evolution)

## Surveys and Knowledge Resources

| Paper or Resource | Venue and Year | Focus | Links |
| :--- | :---: | :--- | :--- |
| Oracle Bone Inscription Detection: A Survey of Oracle Bone Inscription Detection Based on Deep Learning Algorithm | AIIPCC 2019 | Detection architecture survey | [Paper](https://doi.org/10.1145/3371425.3371434) |
| Oracle Bone Inscriptions Information Processing Based on Multi-modal Knowledge Graph | Computers and Electrical Engineering 2021 | Multi-modal OBI knowledge graph | [Paper](https://doi.org/10.1016/j.compeleceng.2021.107173) |
| The Current State of the OBI DICT Project: A Bilingual e-Dictionary of Oracle-Bone Inscriptions with AI Image Recognition | Lexikos 2024 | Digital dictionary and AI recognition | [Paper](https://doi.org/10.5788/34-1-1906) |
| Crowd-OBIGA: A Crowdsourced Approach for Oracle Bone Inscriptions Glyph Annotation | WAIM 2024 | Crowdsourced glyph annotation | [Paper](https://doi.org/10.1007/978-981-97-7244-5_34) |
| A Comprehensive Survey of Oracle Character Recognition: Challenges, Datasets, Methodology, and Beyond | arXiv 2024, Pattern Recognition 2026 | Oracle character recognition survey | [Paper](https://doi.org/10.1016/j.patcog.2025.111824), [arXiv](https://arxiv.org/abs/2411.11354) |
| Ancient Script Image Recognition and Processing: A Review | arXiv 2025 | Ancient-script image processing survey | [arXiv](https://arxiv.org/abs/2506.19208) |
| InteChar: A Unified Oracle Bone Character List for Ancient Chinese Language Modeling | arXiv 2025, AAAI 2026 | Unified character list for ancient Chinese language modeling | [Paper](https://ojs.aaai.org/index.php/AAAI/article/view/36981), [arXiv](https://arxiv.org/abs/2508.15791) |
| Oracle Bone Inscriptions Information Processing: A Comprehensive Survey | npj Heritage Science 2026 | Task-centric OBI information-processing survey | [Paper](https://www.nature.com/articles/s40494-026-02511-w), [Repo](https://github.com/OBI-Future/OBI-Survey) |
| Towards Computational Chinese Paleography | arXiv 2026 | Position paper on computational paleography | [arXiv](https://arxiv.org/abs/2601.06753) |
| A Review of Artificial Intelligence Techniques in Oracle Bone Inscriptions | Journal on Computing and Cultural Heritage 2026 | Review of AI methods for oracle bone inscriptions | [Paper](https://doi.org/10.1145/3837082) |
| Oracle Claim Knowledge Model (OCKM): R6.1 Baseline and R6.1.1 Reproducibility Addendum | Zenodo dataset 2026 | Records competing interpretations, sources and relations for 67 claims across two oracle-bone case studies | [Data and graph queries (CC BY 4.0)](https://zenodo.org/records/24433178) |
| Untranscribed Is Not Undeciphered: An Audit of "Unknown" Characters in an Oracle-Bone Inscription Dataset, and Context Roles for 21 Untranscribed Graphs | Zenodo preprint 2026 | Audits transcription metadata in OBIMD and documents contextual roles and uncertainty for 21 untranscribed glyphs | [Preprint and role table](https://zenodo.org/records/24754491) |
| Toward a Digital Compilation: Computer-Aided Collation and Research for the Hopkins Collection of Shang Oracle Bones | University of Cambridge, PhD thesis 2026 | Peichao Qin combines archival research, OCR and fragment reassembly in a catalogue of the Hopkins collection | [Thesis record](https://doi.org/10.17863/CAM.135732) |
| Oracle Bone Data Release Package v1.0.2 | Zenodo dataset 2026 | Catalogue concordance, published readings and 199 proposed corrections to OBIMD | [Data and patch](https://zenodo.org/records/24791761) |
| From "Jin Yue Bu Qi" to "Jin Xi Bu Qi" | Zenodo dataset 2026 | Compares character positions and variant readings in weather divinations across OBIMD and the printed edition | [Audit tables](https://zenodo.org/records/24789427) |

## Datasets and Benchmarks

| Dataset or Paper | Venue and Year | Task and Data | Links |
| :--- | :---: | :--- | :--- |
| OBC306: A Large-Scale Oracle Bone Character Recognition Dataset | ICDAR 2019 | Recognition benchmark | [Paper](https://ieeexplore.ieee.org/document/8978032), [Data](https://jgw.aynu.edu.cn/home/down/detail/index.html?sysid=16) |
| HWOBC: A Handwriting Oracle Bone Character Recognition Database | J. Phys.: Conf. Ser. 2020 | Handwritten OBC dataset with 83,245 character samples and 3,881 classes | [Paper](https://doi.org/10.1088/1742-6596/1651/1/012050), [Data](https://jgw.aynu.edu.cn/home/down/detail/index.html?sysid=2) |
| Oracle-50K: Self-supervised Learning of Orc-Bert Augmentor for Recognizing Few-Shot Oracle Characters | MMM 2021 | Few-shot OBI recognition | [Paper](https://doi.org/10.1007/978-3-030-69544-6_39), [Code](https://github.com/whhamber/Oracle-50K) |
| Oracle-MNIST: A Dataset of Oracle Characters for Benchmarking Machine Learning Algorithms | arXiv 2022, Scientific Data 2024 | 30,222 images, 10 categories | [Paper](https://www.nature.com/articles/s41597-024-02933-w), [arXiv](https://arxiv.org/abs/2205.09442), [Code](https://github.com/wm-bupt/oracle-mnist) |
| Toward Zero-shot Character Recognition: A Gold Standard Dataset with Radical-level Annotations | ACM MM 2023 | Radical-level annotations and zero-shot recognition | [Paper](https://arxiv.org/abs/2308.00655) |
| An Open Dataset for the Evolution of Oracle Bone Characters: EVOBC | arXiv 2024 | Multi-stage Chinese character evolution | [arXiv](https://arxiv.org/abs/2401.12467), [Code](https://github.com/RomanticGodVAN/character-Evolution-Dataset), [Data](https://figshare.com/s/ce2cf55b35a2f8ecc4c6) |
| An Open Dataset for Oracle Bone Character Recognition and Decipherment | Scientific Data 2024 | HUST-OBC recognition and decipherment dataset | [Paper](https://www.nature.com/articles/s41597-024-03807-x), [Code](https://github.com/Pengjie-W/HUST-OBC), [Data](https://figshare.com/s/8a9c0420312d94fc01e3) |
| Oracle Bone Inscriptions Multi-modal Dataset | arXiv 2024, Scientific Data 2026 | OBIMD; rubbings, facsimiles, character annotations, and sentence annotations | [Paper](https://www.nature.com/articles/s41597-026-06967-0), [arXiv](https://arxiv.org/abs/2407.03900), [Code](https://github.com/libang1991/OBIMD), [HF](https://huggingface.co/datasets/KLOBIP/OBIMD) |
| OBI-Bench: Can LMMs Aid in Study of Ancient Script on Oracle Bones? | arXiv 2024, ICLR 2025 Spotlight | LMM benchmark for five OBI tasks | [OpenReview](https://openreview.net/forum?id=hL5jone2Oh), [arXiv](https://arxiv.org/abs/2412.01175), [Code](https://github.com/zijianchen98/OBI-Bench) |
| ROBC: A Radical-Level Oracle Bone Character Dataset | PRCV 2024 and 2025 | Radical-level dataset | [Paper](https://doi.org/10.1007/978-981-97-8511-7_8) |
| A Graph-Based Evolutionary Dataset for Oracle Bone Characters from Inscriptions to Modern Chinese Scripts | npj Heritage Science 2025 | GEVOBC graph-based evolution dataset | [Paper](https://www.nature.com/articles/s40494-025-01951-0), [Code](https://github.com/BrisksHan/GBEDOBC) |
| Mitigating Long-tail Distribution in Oracle Bone Inscriptions: Dataset, Model, and Benchmark | ACM MM 2025 | Oracle-P15K long-tail recognition benchmark | [Paper](https://dl.acm.org/doi/10.1145/3746027.3755067), [Code](https://github.com/OBI-Future/Oracle-P15K) |
| Pictographic Decipherment OBS Dataset (PD-OBS) | Findings of EMNLP 2026 | Radical and pictographic annotations for LVLM decipherment | [Paper](https://aclanthology.org/2026.findings-emnlp.1535/), [arXiv](https://arxiv.org/abs/2508.10113), [Repo (training code pending)](https://github.com/PKXX1943/PD-OBS) |
| PictOBI-20k: Unveiling Large Multimodal Models in Visual Decipherment for Pictographic Oracle Bone Characters | arXiv 2025, ICASSP 2026 | 20k OBC-object image pairs and 15k+ multi-choice questions | [IEEE](https://ieeexplore.ieee.org/document/11462601), [arXiv](https://arxiv.org/abs/2509.05773), [Code](https://github.com/OBI-Future/PictOBI-20k) |
| An Open Benchmark for Oracle Bone Rubbing Image Retrieval | npj Heritage Science 2025 | Homologous rubbing retrieval benchmark | [Paper](https://www.nature.com/articles/s40494-025-01859-9) |
| Deep Rejoining Model and Dataset of Oracle Bone Fragment Images | npj Heritage Science 2025 | Fragment-image rejoining dataset | [Paper](https://www.nature.com/articles/s40494-025-01651-9) |
| A Multi-modal Dataset and Method for Bone-level Association Prediction in Oracle Bone Inscriptions | npj Heritage Science 2026 | Bone-level association prediction | [Paper](https://www.nature.com/articles/s40494-025-02282-w) |
| Chronicles-OCR: A Cross-Temporal Perception Benchmark for the Evolutionary Trajectory of Chinese Characters | arXiv 2026 | Seven-script cross-temporal VLLM OCR benchmark with 2,800 images | [arXiv](https://arxiv.org/abs/2605.11960), [Code](https://github.com/VirtualLUOUCAS/Chronicles-OCR), [HF](https://huggingface.co/datasets/VirtualLUO/Chronicles-OCR), [ScienceDB record](https://doi.org/10.57760/sciencedb.01dyz) |
| Beyond Single Character: Evaluating MLLMs for Sentence-Level Oracle Bone Inscription Understanding | ICIG 2026 (online 2026; proceedings 2027) | S-OBI sentence-level benchmark with semantic matching, slot extraction, and contextual reasoning | [Paper](https://link.springer.com/chapter/10.1007/978-981-92-7201-3_18), [arXiv](https://arxiv.org/abs/2606.31169), [Eval code](https://github.com/OBI-Future/S-OBI), [Data v1.0.0](https://github.com/OBI-Future/S-OBI/releases/tag/v1.0.0) |
| Structure–semantic dual-alignment benchmarking of large language model capability on ancient oracle bone inscriptions | npj Heritage Science 2026 | Structure and semantic alignment benchmark for LLMs on ancient OBI | [Paper](https://www.nature.com/articles/s40494-026-02770-7) |
| Evidence-Grounded Oracle Bone Script Understanding: OBB Benchmark and OBS-PRTF Framework | LNCS 2026 | OBB benchmark and evidence-grounded OBS understanding framework | [Paper](https://doi.org/10.1007/978-981-92-3510-0_20) |
| An Interpretable Parametric Representation and Open Dataset for Oracle Bone Script: Adaptive Arc Segmentation and SVG Resource | npj Heritage Science 2026 | Parametric OBS dataset, adaptive arc segmentation, and SVG resources | [Paper](https://doi.org/10.1038/s40494-026-02995-6), [Preprint](https://doi.org/10.21203/rs.3.rs-10028068/v1) |
| Beyond aggregate metrics: diagnosing the long-tailed failure of oracle bone character detection and recognition | Discover Artificial Intelligence 2026 | Frequency-stratified evaluation and FAR-YOLO on existing OBIMD; implementation not publicly released | [Paper](https://link.springer.com/article/10.1007/s44163-026-02210-2), [Preprint](https://doi.org/10.21203/rs.3.rs-10039997/v1) |
| JieZi: A Large-Scale Expert-Audited Dataset and Benchmark for Ancient Chinese Character Exegesis | ACM MM 2026 Dataset Track Oral (accepted; proceedings pending) | 500K+ VQA pairs and an expert-audited multi-script exegesis benchmark including OBI | [Program](https://2026.acmmm.org/site/technical-programme.html), [arXiv](https://arxiv.org/abs/2608.11741), [Eval code](https://github.com/Ran00w/JieZi), [Data (CC BY-NC-ND)](https://huggingface.co/datasets/Ran0/JieZi) |
| Ancient-Bench: A Comprehensive Multi-millennial, Multi-medium, and Multi-script Benchmark for Ancient Chinese Artifact Text Recognition | Findings of EMNLP 2026 | 2,700 artifact images across 9 media and 7 scripts, including 300 oracle-bone images; standardized transcription and OCR evaluation | [Paper](https://aclanthology.org/2026.findings-emnlp.1758/), [arXiv](https://arxiv.org/abs/2608.27169), [Eval code](https://github.com/SCUT-DLVCLab/Ancient_Bench), [Data (academic use)](https://huggingface.co/datasets/hiuyi/Ancient-Bench) |
| OracleMind: Cross-artifact five-candidate oracle-bone glyph retrieval benchmark | Zenodo dataset 2026 | 2,887 training and 1,212 validation episodes derived from OBIMD, split by record and target class | [Data (CC BY 4.0)](https://zenodo.org/records/24331801) |
| OracleMind: Held-out oracle-bone reading prediction with masked inscription context | Zenodo dataset 2026 | 97 training and 84 validation examples derived from OBIMD, with masked context and documented target readings | [Data (CC BY 4.0)](https://zenodo.org/records/24335496) |
| A Dataset for Classification of Ancient Chinese Ideographs from Four Historical Periods | Scientific Data 2026 (advance online) | OBWX provides 74,047 glyph images across 6,650 categories, from oracle bone and bronze inscriptions to Warring States and small seal scripts | [Paper](https://www.nature.com/articles/s41597-026-08702-1), [Data (CC BY 4.0)](https://zenodo.org/records/20037584), [Code](https://github.com/yangzixu-000/OBWX) |

## Decipherment and Interpretation

| Paper or Project | Venue and Year | Focus | Links |
| :--- | :---: | :--- | :--- |
| Deciphering Ancient Chinese Oracle Bone Inscriptions Using Case-Based Reasoning | ICCBR 2021 | Case-based reasoning and multi-font retrieval | [Paper](https://doi.org/10.1007/978-3-030-86957-1_21) |
| Sundial-GAN: A Cascade GAN Framework for Deciphering Oracle Bone Inscriptions | ACM MM 2022 | Oracle-to-modern evolution simulation | [Paper](https://dl.acm.org/doi/10.1145/3503161.3547925) |
| Diff-Oracle: Deciphering Oracle Bone Scripts with Controllable Diffusion Model | arXiv 2023, ACM TOMM 2026 | Diffusion-based OBI generation and decipherment | [arXiv](https://arxiv.org/abs/2312.13631), [Paper](https://dl.acm.org/doi/abs/10.1145/3806389) |
| Deciphering Oracle Bone Language with Diffusion Models | ACL 2024 Best Paper | Conditional diffusion for OBS-to-modern-character clues | [Paper](https://aclanthology.org/2024.acl-long.831/), [Code](https://github.com/guanhaisu/OBSD) |
| Puzzle Pieces Picker: Deciphering Ancient Chinese Characters with Radical Reconstruction | ICDAR 2024 Oral | Radical and stroke reconstruction | [arXiv](https://arxiv.org/abs/2406.03019), [Code](https://github.com/Pengjie-W/Puzzle-Pieces-Picker) |
| A Text-Image Dual Conditional Stable Diffusion Model for Oracle Bone Inscription Decipherment | npj Heritage Science 2025 | Dual visual and semantic conditional diffusion | [Paper](https://www.nature.com/articles/s40494-025-02019-9) |
| OracleFusion: Assisting the Decipherment of Oracle Bone Script with Structurally Constrained Semantic Typography | ICCV 2025 | Structurally constrained semantic typography for decipherment | [Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Li_OracleFusion_Assisting_the_Decipherment_of_Oracle_Bone_Script_with_Structurally_ICCV_2025_paper.html), [Code](https://github.com/lcs0215/OracleFusion) |
| Interpretable Oracle Bone Script Decipherment via Progressive Glyph Analysis with LVLMs | Findings of EMNLP 2026 | Interpretable LVLM decipherment with PD-OBS | [Paper](https://aclanthology.org/2026.findings-emnlp.1535/), [arXiv](https://arxiv.org/abs/2508.10113), [Repo (training code pending)](https://github.com/PKXX1943/PD-OBS) |
| AlphaOracle: Oracle Bone Script Decipherment via Human-Workflow-Inspired Deep Learning | The Innovation 2026 | Human-workflow-inspired decipherment framework | [Paper](https://www.sciencedirect.com/science/article/pii/S2666675826002092), [arXiv](https://arxiv.org/abs/2607.17849), [Code](https://github.com/Yuliang-Liu/AlphaOracle) |
| FROD: Feature Matching Residual Denoising Oracle Bone Decipher | ICONIP 2026 (online 2026, proceedings 2027) | Feature matching, residual denoising diffusion, and font refinement for oracle-to-modern character translation | [Paper](https://link.springer.com/chapter/10.1007/978-981-92-8116-9_17), [Program](https://iconip2026.org/program-detail?day=wed&lens=paper:P180&open=2N), [arXiv](https://arxiv.org/abs/2609.17227) |
| Decoding Ancient Oracle Bone Script via Generative Dictionary Retrieval | arXiv 2026 | Generative dictionary retrieval | [arXiv](https://arxiv.org/abs/2604.09668) |
| Decipherment of Oracle Bone Inscription via Component Deconstruction and Alignment | ICDAR 2026 | Component deconstruction and alignment for decipherment | [Paper](https://doi.org/10.1007/978-3-032-36023-6_28) |
| Evolution-Guided Diffusion for Oracle Bone Script Decipherment | ICDAR 2026 | Evolution-guided diffusion for decipherment | [Paper](https://doi.org/10.1007/978-3-032-36023-6_39) |
| Human--Computer Collaborative Approach to the Decipherment of Oracle Bone Inscriptions with Generative Adversarial Networks | npj Heritage Science 2026 | Image-to-image translation and human-computer collaboration | [Paper](https://www.nature.com/articles/s40494-026-02509-4) |
| A Multi-task Multimodal Reasoning Framework for Oracle Bone Character Interpretation | Scientia Sinica Informationis 2026 | Semantic interpretation and multi-task reasoning | [Paper](https://doi.org/10.1360/SSI-2025-0551) |
| Deciphering Oracle Bone Characters: Pictographic Captioning and Reasoning for Morphological Recognition | Information Processing & Management 2026 | Pictographic captioning and LMM reasoning | [Paper](https://www.sciencedirect.com/science/article/pii/S0306457326002396) |
| Applying Word Embedding Models to Oracle Bone Inscriptions: A Quantitative Exploratory Study of Semantic Networks and Shang Social Structure | Journal of Machine Intelligence and Data Science 2026 | Explores associations among ten core characters in a selected corpus of 30 divination inscriptions using Word2Vec | [Paper](https://jmids.avestia.com/2026/010.html) |
| ACSE: An Ancient Character Semantic-Aware Embedding for Large Language Models | Findings of ACL 2026 | Combines glyph and lexical embeddings for language models working with pre-Qin inscriptions and excavated texts | [Paper](https://aclanthology.org/2026.findings-acl.437/) |
| Evidence-grounded computational decipherment of undeciphered oracle bone characters with a training-free multi-evidence framework | npj Heritage Science 2026 (advance online) | Ranks possible readings of undeciphered glyphs and tests which evidence channels remain informative without knowing the answer | [Paper](https://www.nature.com/articles/s40494-026-03164-5) |

## Multimodal Reasoning and Agent Systems

| Paper or Project | Venue and Year | Focus | Links |
| :--- | :---: | :--- | :--- |
| Making Visual Sense of Oracle Bones for You and Me | CVPR 2024 | Visual guides for pictographic understanding | [Paper](https://openaccess.thecvf.com/content/CVPR2024/html/Qiao_Making_Visual_Sense_of_Oracle_Bones_for_You_and_Me_CVPR_2024_paper.html) |
| OracleSage: Towards Unified Visual-Linguistic Understanding of Oracle Bone Scripts through Cross-Modal Knowledge Fusion | arXiv 2024 | Cross-modal visual-linguistic reasoning | [arXiv](https://arxiv.org/abs/2411.17837) |
| V-Oracle: Making Progressive Reasoning in Deciphering Oracle Bones for You and Me | ACL 2025 | Progressive VQA-style reasoning | [Paper](https://aclanthology.org/2025.acl-long.986/) |
| OracleAgent: A Multimodal Reasoning Agent for Oracle Bone Script Research | arXiv 2025 | Agentic workflow for OBS research | [arXiv](https://arxiv.org/abs/2510.26114), [Code](https://github.com/lcs0215/OralceAgent) |
| Specializing Large Models for Oracle Bone Script Interpretation via Component-Grounded Multimodal Knowledge Augmentation | ACL 2026 Long Paper | Component-grounded multimodal RAG with OB-Radix | [Paper](https://aclanthology.org/2026.acl-long.1626/), [arXiv](https://arxiv.org/abs/2604.06711), [OpenReview](https://openreview.net/forum?id=hCVGAnQ7eE), [Code](https://github.com/6zjn6/OBS-expert), [OB-Radix (registration required)](https://huggingface.co/datasets/6zjn6/OB-Radix) |
| Construction of multimodal oracle bone semantic reasoning and knowledge graphs in archaeology under artificial intelligence technology | Scientific Reports 2026 | Multimodal image-text alignment, entity/relation extraction, and traceable oracle-bone knowledge graphs | [Paper](https://doi.org/10.1038/s41598-026-71440-2) |
| OracleAnalyser: Analysing Implicit Semantics of Oracle Bone Scripts through MLLMs with Post-training | ICME 2026 | Post-trained MLLM framework with reasoning and preference datasets for oracle-bone analysis | [Paper](https://ieeexplore.ieee.org/abstract/document/11790831), [arXiv](https://arxiv.org/abs/2606.25906) |
| Explainable Oracle Bone Script Recognition via Multimodal Pictographic Reasoning | AAAI 2026 | Explainable MLLM recognition and interpretation | [Paper](https://ojs.aaai.org/index.php/AAAI/article/view/41296), [arXiv](https://arxiv.org/abs/2612.01735) |
| Advancing Multimodal Large Language Models for Oracle Bone Inscription Interpretation via Grounded Chain-of-Thought | arXiv 2026 (AAAI 2027 acceptance reported by authors) | OBIVR uses character boxes and reading order to interpret rubbing images. OBI-GCoT annotates 17,491 rubbings. | [arXiv](https://arxiv.org/abs/2612.07018), [Project (release pending)](https://github.com/OBI-Future/OBI-GCoT) |

## Recognition and Classification

| Paper | Venue and Year | Focus | Links |
| :--- | :---: | :--- | :--- |
| A Method of Jia Gu Wen Recognition Based on a Two-level Classification | ICDAR 1995 | Topological two-level classification | [Paper](https://ieeexplore.ieee.org/document/602030/) |
| Recognition of Oracular Bone Inscriptions Using Template Matching | IJCTE 2016 | Template matching | [Paper](https://www.ijcte.org/vol8/1019-C010.pdf) |
| Building Hierarchical Representations for Oracle Character and Sketch Recognition | IEEE TIP 2016 | Hierarchical representation | [Paper](https://ieeexplore.ieee.org/document/7327196/) |
| Two-Stage Recognition for Oracle Bone Inscriptions | ICIAP 2017 | Two-stage recognition | [Paper](https://doi.org/10.1007/978-3-319-68548-9_61) |
| OBC306: A Large-Scale Oracle Bone Character Recognition Dataset | ICDAR 2019 | Dataset and CNN baselines | [Paper](https://ieeexplore.ieee.org/document/8978032/) |
| Oracle Character Recognition by Nearest Neighbor Classification with Deep Metric Learning | ICDAR 2019 | Deep metric learning | [Paper](https://ieeexplore.ieee.org/document/8977960) |
| Recognition of Oracle Radical Based on the Capsule Network | TIS 2019 | Radical recognition | [Paper](https://html.rhhz.net/tis/html/201904069.htm) |
| A Classification Method of Oracle Materials Based on Local Convolutional Neural Network Framework | IEEE CG&A 2020 | Material classification | [Paper](https://ieeexplore.ieee.org/document/9004518/) |
| Distinguishing Oracle Variants Based on Isomorphism and Symmetry Invariances of Oracle-bone Inscriptions | IEEE Access 2020 | Variant discrimination | [Paper](https://ieeexplore.ieee.org/document/9171826/) |
| Oracle Bone Inscriptions Recognition Based on Deep Convolutional Neural Network | JOIG 2020 | CNN recognition | [Paper](https://www.joig.net/index.php?m=content&c=index&a=show&catid=66&id=249) |
| Recognition of Oracle Bone Inscriptions by Using Two Deep Learning Models | IJDH 2021 and 2023 | YOLO and MobileNet pipeline | [arXiv](https://arxiv.org/abs/2105.00777) |
| Unsupervised Structure-Texture Separation Network for Oracle Character Recognition | IEEE TIP 2022 | Structure-texture disentanglement | [Paper](https://ieeexplore.ieee.org/document/9757826/), [Code](https://github.com/wm-bupt/STSN) |
| Radical-based Extract and Recognition Networks for Oracle Character Recognition | IJDAR 2022 | Radical-aware recognition | [Paper](https://link.springer.com/article/10.1007/s10032-021-00392-2) |
| Improvement of Oracle Bone Inscription Recognition Accuracy: A Deep Learning Perspective | ISPRS IJGI 2022 | Recognition baselines | [Paper](https://www.mdpi.com/2220-9964/11/1/45) |
| Oracle Character Recognition Using Unsupervised Discriminative Consistency Network | arXiv 2023, Pattern Recognition 2024 | Unsupervised domain adaptation | [Paper](https://doi.org/10.1016/j.patcog.2023.110180), [arXiv](https://arxiv.org/abs/2312.06075) |
| RZCR: Zero-shot Character Recognition via Radical-based Reasoning | IJCAI 2023 | Zero-shot radical reasoning | [Paper](https://www.ijcai.org/proceedings/2023/73) |
| OraclePoints: A Hybrid Neural Representation for Oracle Character | ACM MM 2023 | Image-point hybrid representation | [Paper](https://dl.acm.org/doi/10.1145/3581783.3612534) |
| UFCNet: Unsupervised Network Based on Fourier Transform and Convolutional Attention for Oracle Character Recognition | ML4AL @ ACL 2024 | Fourier and convolutional attention | [Paper](https://aclanthology.org/2024.ml4al-1.11/) |
| Unsupervised Attention Regularization Based Domain Adaptation for Oracle Character Recognition | arXiv 2024 | Domain adaptation | [arXiv](https://arxiv.org/abs/2409.15893) |
| LCINet: Local Cross-position Interaction Network for Oracle Bone Inscriptions Recognition | IJCNN 2024 | Local cross-position interaction | [Paper](https://doi.org/10.1109/IJCNN60899.2024.10651282) |
| Oracle Bone Inscription Character Recognition Based on a Novel Convolutional Neural Network Architecture | IEEE Access 2024 | CNN recognition | [Paper](https://doi.org/10.1109/ACCESS.2024.3521319) |
| Enhancing Oracle Bone Character Category Discovery via Character Component Distillation and Self-Merged Pseudo-Label | Symmetry 2024 | Category discovery | [Paper](https://www.mdpi.com/2073-8994/16/9/1098) |
| Oracle Bone Script Similar Character Screening Approach Based on SimSiam Contrastive Learning and Supervised Learning | AIPMV 2024, arXiv 2024 | Similar-character screening | [arXiv](https://arxiv.org/abs/2408.06811) |
| OBI-CMF: Self-supervised Learning with Contrastive Masked Frequency Modeling for Oracle Bone Inscription Recognition | npj Heritage Science 2025 | Self-supervised contrastive learning | [Paper](https://www.nature.com/articles/s40494-025-01644-8) |
| Historical Oracle Bone Character Recognition through Domain Transfer and Mutual Learning | Applied Soft Computing 2025 | Domain transfer and mutual learning | [Paper](https://doi.org/10.1016/j.asoc.2025.113031) |
| Dual-Pyramid Attention Collaborative Network for Oracle Bone Inscription Classification | ICASSP 2025 | Classification with dual-pyramid attention | [Paper](https://doi.org/10.1109/ICASSP49660.2025.10888675) |
| Long-tailed Oracle Character Recognition Based on Convolutional Neural Networks and Vision Transformers | ICASSP 2025 | Long-tail recognition | [Paper](https://doi.org/10.1109/ICASSP49660.2025.10888269) |
| OracleNet: Enhancing Oracle Bone Script Recognition with Adaptive Deformation and Texture-Structure Decoupling | npj Heritage Science 2025 | Adaptive deformation and disentanglement | [Paper](https://www.nature.com/articles/s40494-025-01839-z) |
| Oracle Character Recognition Using Universal Inverted Bottleneck and Inverse Image Frequency | IJDAR 2025 | Universal inverted bottleneck and inverse image frequency | [Paper](https://doi.org/10.1007/s10032-025-00512-2) |
| WMAR-CB: Wavelet-Enhanced Multi-Strategy Network for Oracle-Bone Script Recognition | IEEE Access 2025 | Wavelet-enhanced recognition | [Paper](https://doi.org/10.1109/ACCESS.2025.3640506) |
| OracleGCD: Generalized Category Discovery for Oracle Bone Scripts | ICDAR 2025 | Generalized category discovery | [Paper](https://doi.org/10.1007/978-3-032-04624-6_27) |
| OracleProtoPNet: Oracle Character Recognition with Interpretability | ICDAR 2025 | Interpretable prototype recognition | [Paper](https://doi.org/10.1007/978-3-032-04627-7_12) |
| Open Set Oracle Character Recognition via Adaptive Decision Boundary | ICDAR Workshops 2025 | Open-set recognition | [Paper](https://doi.org/10.1007/978-3-032-09371-4_16) |
| Ora-NSC: A Novel Semi-supervised Approach for Oracle Bone Fragment Classification with Imbalanced Classes | ACM MM Asia 2025 | Semi-supervised imbalanced classification | [Paper](https://dl.acm.org/doi/10.1145/3743093.3770992) |
| Dual Manifold Volume-Balanced Framework for Long-Tailed Oracle Character Recognition | PRCV 2025 and 2026 | Long-tailed recognition | [Paper](https://doi.org/10.1007/978-981-95-5676-2_40) |
| Stroke-Based Perception: Discover Novel Oracle Characters | IEEE TMM 2026 | Semi-supervised novel category discovery | [Paper](https://ieeexplore.ieee.org/document/11482847/) |
| Glyph Graph Isomorphism Network for Structure Recognition of Oracle Bone Inscription | Expert Systems with Applications 2026 | Glyph-graph structure recognition | [Paper](https://doi.org/10.1016/j.eswa.2025.129519) |
| Prism-OBI: A Novel Framework for Oracle Bone Inscription Recognition via Visual Perception and Feature Decoupling | npj Heritage Science 2026 | Visual perception and feature decoupling | [Paper](https://www.nature.com/articles/s40494-026-02493-9) |
| Leveraging Progressive Domain Adaptation for Unsupervised Cross-domain Oracle Bone Inscription Recognition | npj Heritage Science 2026 | Progressive domain adaptation | [Paper](https://www.nature.com/articles/s40494-026-02690-6) |
| Enhancing Oracle Bone Inscription Recognition via Multi-Scale Layer Attention | Information Sciences, online 2026 (issue 2027) | Multi-scale and cross-layer feature interaction for robust OBI recognition | [Paper](https://doi.org/10.1016/j.ins.2026.124083), [arXiv](https://arxiv.org/abs/2607.00057) |
| HCT-Net: A Hybrid CNN-Transformer Network for Robust Oracle Bone Script Recognition | Pattern Recognition 2026 | Hybrid CNN-Transformer recognition | [Paper](https://doi.org/10.1007/978-3-032-31654-7_33) |
| AWM: Augmentation, Weighting, and Mixture-of-Experts for Robust Oracle Bone Character Recognition under Long-Tailed Distributions | Data Intelligence 2026 | Long-tailed recognition with augmentation, weighting, and mixture-of-experts | [Paper](https://doi.org/10.3724/2096-7004.di.2026.2007) |
| Stroke and structure priors improve few-shot recognition of oracle bone inscriptions | npj Heritage Science 2026 | Stroke and structure priors for few-shot recognition | [Paper](https://doi.org/10.1038/s40494-026-02946-1) |
| OracleNet: a Few-shot Multi-scale Deep Learning Framework for Calibrated Authentication of Oracle Bone Artefacts | npj Heritage Science 2026 | Few-shot artefact authentication with calibration-aware confidence estimation | [Paper](https://www.nature.com/articles/s40494-026-02747-6) |
| ROOTS: Recognizing Oracle Bone Inscriptions via an Organized Tree Structure | npj Heritage Science 2026 | Organized tree structure for recognition | [Paper](https://doi.org/10.1038/s40494-026-02989-4), [Preprint](https://doi.org/10.21203/rs.3.rs-9733608/v1) |
| Can Neural Networks Learn Visual Correspondence Between Pictographic Oracle Bone Scripts and Object Images? | Expert Systems with Applications, online 2026 (issue 2027) | Category-level visual correspondence between pictographic oracle scripts and object images | [Paper](https://doi.org/10.1016/j.eswa.2026.134178), [Preprint (earlier title)](https://doi.org/10.2139/ssrn.6271072) |
| Detecting Unknown and Classifying Known Oracle Bone Characters via Novel Data Augmentation | npj Heritage Science 2026 | Open-world recognition with OOD detection | [Paper](https://www.nature.com/articles/s40494-026-02678-2) |
| Recognizing ancient Chinese handwriting of limited samples and tiny variations by data augmentation and contrastive learning | Multimedia Systems 2026 | Few-shot recognition on CCED and Oracle-241 using augmentation, contrastive learning, and local and global features | [Paper](https://link.springer.com/article/10.1007/s00530-026-02799-5) |
| Target-source exposure improves oracle bone character recognition under matched training budgets | OSF manuscript 2026 | Tests how replacing training examples with target-source examples changes closed-set recognition on HUST-OBC and EVOBC at a fixed training budget | [Revised manuscript and materials](https://osf.io/4x7gq/) |
| Oracle Bone Script Recognition with Efficient Topo-Swin Transformer | BMVC 2026 | Tests adaptive attention windows and structural prototypes on HUST-OBC | [Paper](https://bmvc2026.bmva.org/proceedings/papers/paper_00832/) |
| DDCL-Net: Fine-Grained Oracle Bone Script Classification for Embodied Assistive Perception | Data Intelligence 2026 | Combines spatial and frequency features for fine-grained classification on a balanced 300-class image set | [Paper](https://www.sciengine.com/doi/pdf/4BD27B2982554321AC3441466027688D) |

## Detection and Segmentation

| Paper | Venue and Year | Focus | Links |
| :--- | :---: | :--- | :--- |
| Oracle Bone Inscription Detector Based on SSD | ICIAP 2019 | SSD-based detection | [Paper](https://doi.org/10.1007/978-3-030-30754-7_13) |
| Spatial Pyramid Block for Oracle Bone Inscription Detection | ICSCA 2020 | Spatial-pyramid object detection | [Paper](https://doi.org/10.1145/3384544.3384561) |
| Oracle Bone Inscriptions Detection in Rubbings Based on Deep Learning | ITAIC 2020 | Detection in rubbings | [Paper](https://doi.org/10.1109/ITAIC49862.2020.9339132) |
| Oracle Character Detection Based on Improved Faster R-CNN | ICITBS 2021 | Faster R-CNN with feature fusion | [Paper](https://ieeexplore.ieee.org/document/9526033/) |
| An Oracle Bone Inscription Detector Based on Multi-Scale Gaussian Kernels | Applied Mathematics 2021 | Anchor-free Gaussian-kernel detector | [Paper](https://doi.org/10.4236/am.2021.123014) |
| Oracle Bone Inscriptions Extraction by Using Weakly Supervised Instance Segmentation under Deep Network | ICISCAE 2021 | Weakly supervised instance segmentation | [Paper](https://doi.org/10.1109/ICISCAE52414.2021.9590705) |
| Shape Prior Fusion for Oracle Bone Inscriptions Detection | ICIGP 2024 | Shape-prior detection | [Paper](https://doi.org/10.1145/3647649.3647711) |
| Detecting Oracle Bone Inscriptions via Pseudo-category Labels | Heritage Science 2024 | Pseudo-category labels | [Paper](https://heritagesciencejournal.springeropen.com/articles/10.1186/s40494-024-01221-5) |
| An Oracle Bone Inscriptions Detection Algorithm Based on Improved YOLOv8 | Algorithms 2024 | Improved YOLOv8 | [Paper](https://www.mdpi.com/1999-4893/17/5/174) |
| Automatic Segmentation of Oracle Bone Inscriptions Using YOLOv8 | Procedia Computer Science 2024 | YOLOv8 segmentation | [Paper](https://doi.org/10.1016/j.procs.2024.08.201) |
| GCA-PVT-Net: Group Convolutional Attention and PVT Dual-Branch Network for Oracle Bone Drill Chisel Segmentation | Heritage Science 2024 | Drill-chisel segmentation | [Paper](https://www.nature.com/articles/s40494-024-01378-z) |
| Oracle Bone Character Detection Based on Optimized YOLOv10 | MLPR 2024 | Optimized YOLOv10 | [Paper](https://doi.org/10.1145/3696687.3696701) |
| Rubbing Oracle Bone Character Recognition Based on Improved YOLOv8 Network | ICMA 2024 | YOLOv8 detection and recognition | [Paper](https://doi.org/10.1109/ICMA61710.2024.10633150) |
| Lightweight Oracle Bone Character Detection Algorithm Based on Improved YOLOv7-tiny | ICMA 2024 | Lightweight YOLOv7-tiny | [Paper](https://doi.org/10.1109/ICMA61710.2024.10633204) |
| Text Detection and Character Recognition of Oracle Original Topographies Based on PP-YOLOE+ | ICSECE 2024 | PP-YOLOE+ | [Paper](https://doi.org/10.1109/ICSECE61636.2024.10729332) |
| OBCTeacher: Resisting Labeled Data Scarcity in Oracle Bone Character Detection by Semi-supervised Learning | Information Processing & Management 2024 | Semi-supervised character detection and recognition | [Paper](https://doi.org/10.1016/j.ipm.2024.103864) |
| Oracle Character Prototype-Guided Cyclic Disentanglement for Oracle Bone Inscriptions Detection | ICPRAI 2024 and 2025 | Prototype-guided cyclic disentanglement | [Paper](https://doi.org/10.1007/978-981-97-8705-0_14) |
| Clustering-based Feature Representation Learning for Oracle Bone Inscriptions Detection | npj Heritage Science 2025, arXiv 2025 | Clustering-based feature representation | [Paper](https://www.nature.com/articles/s40494-025-01850-4), [arXiv](https://arxiv.org/abs/2508.18641) |
| Information Disentanglement for Unsupervised Domain Adaptive Oracle Bone Inscriptions Detection | Signal Processing: Image Communication 2025 | Unsupervised domain-adaptive detection | [Paper](https://doi.org/10.1016/j.image.2025.117334) |
| OBTD-Net: Oracle Bone Text Detection Based on ResNet | ICCPA 2025 | ResNet-based text detection | [Paper](https://doi.org/10.1117/12.3076335) |
| Component-Level Segmentation for Oracle Bone Inscription Decipherment | AAAI 2025 | Component segmentation for decipherment support | [Paper](https://ojs.aaai.org/index.php/AAAI/article/view/35030), [Code](https://github.com/hutt94/Component-Level-OBI-Segmentation) |
| OBIFlo-SAM: Multi-task Semantic Recognition and Segmentation of Oracle Bone Inscription | npj Heritage Science 2025 | Multi-task semantic recognition and segmentation | [Paper](https://www.nature.com/articles/s40494-025-02157-0) |
| FDW-YOLO: An Improved YOLOv12 for Oracle Bone Inscriptions Detection | ICONIP 2025 and 2026 | YOLOv12 detection | [Paper](https://doi.org/10.1007/978-981-95-4378-6_18) |
| OBDC-Unet: A U-Shaped Network Leveraging Wavelet Dynamics and Multi-Scale Receptive Fields for Oracle Bone Drill Chisel Segmentation | npj Heritage Science 2026 | Drill-chisel segmentation | [Paper](https://www.nature.com/articles/s40494-026-02600-w) |
| Dual-branch Segmentation of Oracle Bone Drill Chisel and Its Impact on Group Classification | npj Heritage Science 2026 | Dual-branch drill-chisel segmentation and downstream group classification | [Paper](https://doi.org/10.1038/s40494-026-03006-4) |
| Oracle bone inscription detection model with frequency-domain attention fusion and multi-scale optimization | npj Heritage Science 2026 | Frequency-domain attention fusion and scale-aware optimization for crack-distorted detection | [Paper](https://www.nature.com/articles/s40494-026-02751-w) |
| OracleDet: Structure-guided and Spatial-frequency Aware Detection of Oracle Bone Inscriptions in Complex Heritage Scenes | npj Heritage Science 2026 | Structure-aware and spatial-frequency-aware detection | [Paper](https://www.nature.com/articles/s40494-026-02621-5), [Code](https://github.com/ZCDMW/OracleDet) |
| SGD-Det: Structure-guided Oracle Character Detection in Degraded Rubbing Images | Multimedia Systems 2026 | Structure-guided detection in degraded rubbing images | [Paper](https://doi.org/10.1007/s00530-026-02466-9) |
| Ancient Oracle Bone Inscription Detection and Translation Based on Depthwise-Conv Dual-Cascade Attention YOLOv12 | Array 2026 | YOLOv12-based oracle bone inscription detection and translation | [Paper](https://doi.org/10.1016/j.array.2026.101009) |
| A fine-grained bidirectional multi-scale network for extreme-aspect-ratio bamboo slip character detection | Discover Artificial Intelligence 2026 | FBMS-YOLO; bamboo-slip detection with validation-set evaluation on OBI after retraining | [Paper](https://link.springer.com/article/10.1007/s44163-026-01976-9) |
| FADWConv: Frequency-Aware Dual-Gated Wavelet Convolution for Oracle Bone Inscription Detection | Research Square preprint 2026 | Uses gated wavelet subbands to detect character boxes in OBCD and OBIMD rubbings | [Preprint](https://www.researchsquare.com/article/rs-11845212/v1), [Code](https://github.com/wuliang1128/FADWConv) |
| Interactive Cross-Period Component Annotation for Oracle Bone Characters | IEVC 2026 | Evaluates an interface for comparing periods and annotating character components and their meanings | [Paper](https://ieeexplore.ieee.org/abstract/document/11508295) |

## Retrieval and Matching

| Paper | Venue and Year | Focus | Links |
| :--- | :---: | :--- | :--- |
| Oracle Character Image Retrieval by Combining Deep Neural Networks and Clustering Technology | IAENG IJCS 2020 | DNN and clustering for oracle character retrieval | [Paper](https://www.iaeng.org/IJCS/issues_v47/issue_2/IJCS_47_2_08.pdf) |
| Oracle Bone Inscriptions Image Retrieval Based on Metric Learning | ICDAR 2024 | Metric learning retrieval | [Paper](https://doi.org/10.1007/978-3-031-70543-4_10) |
| Linking Unknown Characters via Oracle Bone Inscriptions Retrieval | Multimedia Systems 2024 | Unknown-character retrieval | [Paper](https://link.springer.com/article/10.1007/s00530-024-01327-7) |
| Component-Level Oracle Bone Inscription Retrieval | ICMR 2024 | Component-level retrieval and analysis | [Paper](https://dl.acm.org/doi/10.1145/3652583.3658116), [Code](https://github.com/hutt94/Component-Level-OBI-Retrieval) |
| A Cross-Font Image Retrieval Network for Recognizing Undeciphered Oracle Bone Inscriptions | arXiv 2024, ICIC 2025 | Cross-font retrieval | [arXiv](https://arxiv.org/abs/2409.06381) |
| Oracle Bone Inscription Image Retrieval Based on Improved ResNet Network | ICPR 2024 and 2025 | ResNet-based image retrieval | [Paper](https://doi.org/10.1007/978-3-031-78305-0_4) |
| An Open Benchmark for Oracle Bone Rubbing Image Retrieval | npj Heritage Science 2025 | Rubbing-image retrieval benchmark | [Paper](https://www.nature.com/articles/s40494-025-01859-9) |
| FSMHNet: A Frequency-Aware and Stroke-Enhanced Multiscale Hash Network for Oracle Image Retrieval | ICONIP 2026 | Hash-based oracle image retrieval | [Paper](https://link.springer.com/chapter/10.1007/978-981-95-4097-6_8) |
| A Deep Learning Method for Image-based Retrieval of Oracle Bone Inscriptions Literature | npj Heritage Science 2026 | Literature retrieval from images | [Paper](https://www.nature.com/articles/s40494-026-02573-w) |
| SPEAR: Stroke-Prior Encoding and Aggregation for Oracle Bone Inscription Image Retrieval | ADMA 2026 (online 2026; proceedings 2027) | Learnable Gabor stroke priors and guided semantic aggregation for OBI image retrieval on OBC306 and Oracle-241 | [Paper](https://link.springer.com/chapter/10.1007/978-981-92-7738-4_25) |
| Relational graphic structure supports diachronic retrieval of wholly unseen ancient Chinese character identities | npj Heritage Science 2026 (advance online; final version pending) | Whole-identity retrieval across four script stages using structural descriptors; supports expert analysis, not automated decipherment | [Paper](https://www.nature.com/articles/s40494-026-03044-y), [Analysis supplement](https://media.springernature.com/original/springer-static/esm/art%3A10.1038%2Fs40494-026-03044-y/MediaObjects/40494_2026_3044_MOESM2_ESM.zip) |

## Rejoining and Association

| Paper | Venue and Year | Focus | Links |
| :--- | :---: | :--- | :--- |
| Research on Key Technologies of the Computer Aided Rejoining of Oracle Bone Inscriptions | ICIFE 2010 | Freeman chain code and contour matching | [Paper](https://ieeexplore.ieee.org/document/5609279) |
| System Design for Computer Aided Rejoining of Bones and Tortoise Shells with Inscriptions Based on Contour Matching | ICCCT 2010 | Shape-function contour matching | [Paper](https://ieeexplore.ieee.org/document/5688700) |
| AI-Powered Oracle Bone Inscriptions Recognition and Fragments Rejoining | IJCAI 2020 | Recognition and fragment rejoining | [Paper](https://www.ijcai.org/proceedings/2020/779) |
| The Research on Rejoining of the Oracle Bone Rubbings Based on Curve Matching | TALLIP 2021 | Curve matching | [Paper](https://dl.acm.org/doi/10.1145/3460393) |
| Data-driven Oracle Bone Rejoining: A Dataset and Practical Self-supervised Learning Scheme | KDD 2022 | Self-supervised rejoining | [Paper](https://dl.acm.org/doi/10.1145/3534678.3539050) |
| Internal Similarity Network for Rejoining Oracle Bone Fragment Images | Symmetry 2022 | Internal similarity pooling | [Paper](https://www.mdpi.com/2073-8994/14/7/1464) |
| SFF-Siam: A New Oracle Bone Rejoining Method Based on Siamese Network | IEEE CG&A 2023 | Similarity feature fusion Siamese network | [Paper](https://ieeexplore.ieee.org/document/10153461) |
| Explainable Coarse-to-Fine Ancient Manuscript Duplicates Discovery (OBD-Finder) | EMNLP 2026 System Demonstrations | Explainable coarse-to-fine duplicate discovery | [Paper](https://aclanthology.org/2026.emnlp-demos.23/), [arXiv](https://arxiv.org/abs/2505.03836), [Repo](https://github.com/cszhangLMU/OBD-Finder) |
| Deep Rejoining Model and Dataset of Oracle Bone Fragment Images | npj Heritage Science 2025 | Deep fragment rejoining | [Paper](https://www.nature.com/articles/s40494-025-01651-9) |
| A Multi-modal Dataset and Method for Bone-level Association Prediction in Oracle Bone Inscriptions | npj Heritage Science 2026 | Bone-level association | [Paper](https://www.nature.com/articles/s40494-025-02282-w), [Code](https://github.com/Borisfwyy/SGBSAP) |
| FaSDiNet: An End-to-End Efficient Network for Oracle Bone Fragment Rejoining Driven by Full-Image Candidate Screening | Applied Sciences 2026 | End-to-end fragment rejoining with full-image candidate screening | [Paper](https://doi.org/10.3390/app16147236) |

## Restoration and Generation

| Paper | Venue and Year | Focus | Links |
| :--- | :---: | :--- | :--- |
| Dynamic Dataset Augmentation for Deep Learning-based Oracle Bone Inscriptions Recognition | ACM JOCCH 2022 | GAN-based dynamic augmentation | [Paper](https://dl.acm.org/doi/abs/10.1145/3532868) |
| RCRN: Real-world Character Image Restoration Network via Skeleton Extraction | ACM MM 2022 | Character image restoration | [Paper](https://dl.acm.org/doi/10.1145/3503161.3548344), [Code](https://github.com/daqians/Noisy-character-image-benchmark) |
| AGTGAN: Unpaired Image Translation for Photographic Ancient Character Generation | ACM MM 2022 | Photographic ancient-character generation for recognition | [Paper](https://doi.org/10.1145/3503161.3548338), [arXiv](https://arxiv.org/abs/2303.07012) |
| Large Kernel Convolutional Attention Based U-Net Network for Inpainting Oracle Bone Inscription | PRCV 2023 | U-Net inpainting | [Paper](https://doi.org/10.1007/978-981-99-8552-4_10) |
| Coarse-to-Fine Generative Model for Oracle Bone Inscriptions Inpainting | ML4AL @ ACL 2024 | GAN-based inpainting | [Paper](https://aclanthology.org/2024.ml4al-1.12/) |
| Oracle Bone Heritage Data Augmentation Based on Two-stage Decomposition GANs | npj Heritage Science 2025 | Two-stage decomposition GAN | [Paper](https://www.nature.com/articles/s40494-025-01774-z) |
| Oracle Bone Inscription Image Restoration via Glyph Extraction | npj Heritage Science 2025 | Glyph-driven restoration | [Paper](https://www.nature.com/articles/s40494-025-01795-8) |
| OBIFormer: A Fast Attentive Denoising Framework for Oracle Bone Inscriptions | Displays 2025, arXiv 2025 | Denoising and restoration | [Paper](https://www.sciencedirect.com/science/article/abs/pii/S0141938225000964), [arXiv](https://arxiv.org/abs/2504.13524), [Code](https://github.com/OBI-Future/OBIFormer) |
| Orpaint: A Zero-shot Inpainting Model for Oracle Bone Inscription Rubbings with Visual Mamba Block | SCIS 2025 | Zero-shot diffusion inpainting | [Paper](https://link.springer.com/article/10.1007/s11432-024-4493-4) |
| Generating Oracle Bone Inscriptions Based on the Structure-aware Diffusion Model | npj Heritage Science 2025 | Structure-aware diffusion generation | [Paper](https://www.nature.com/articles/s40494-025-02000-6) |
| OraGAN: A Deep Learning Based Model for Restoring Oracle Bone Script Images | npj Heritage Science 2025 | OBS restoration | [Paper](https://www.nature.com/articles/s40494-025-02195-8) |
| OBI Designer: Zero-Shot Oracle Bone Inscription Artistic Characters Generation with Multimodal Style Transfer | npj Heritage Science 2026 | Artistic OBI character generation | [Paper](https://www.nature.com/articles/s40494-026-02417-7) |
| Restoration of Oracle Bone Inscriptions Using a Fast Residual Shrinkage Denoising Network with Fractal Gradient | npj Heritage Science 2026 | Fast residual shrinkage denoising | [Paper](https://www.nature.com/articles/s40494-026-02361-6) |
| MSR-Net: a Multi-scale Skeleton Restoration Network for Oracle Bone Inscription Rubbing Denoising | npj Heritage Science 2026 | Multi-scale skeleton restoration for OBI rubbing denoising | [Paper](https://www.nature.com/articles/s40494-026-02719-w) |
| Denoising of Oracle Bone Rubbing Images via a Residual Network Based on Base-Residual Decomposition | npj Heritage Science 2026 | Base-residual decomposition and residual learning for rubbing-image denoising | [Paper](https://doi.org/10.1038/s40494-026-02970-1) |
| Topology-Guided Diffusion Model for Ancient Chinese Character Glyph Restoration | ICIG 2026 (online 2026; proceedings 2027) | Completes stroke skeletons to guide diffusion restoration of single-character images on OBI and ARMCD | [Paper](https://link.springer.com/chapter/10.1007/978-981-92-7198-6_46) |
| A Three-Stage Generative Adversarial Image Inpainting Framework for Broken-Stroke Restoration in Historical Rubbings: A Case Study on Oracle Bone Rubbings | Applied Sciences 2026 | Evaluates broken-stroke inpainting using masks applied after the source rubbing images were split | [Paper](https://www.mdpi.com/2076-3417/16/9/4306) |
| Topo-Diff: a topology-guided diffusion model for oracle bone script transformation | Journal of Shenzhen University Science and Engineering 2026 | Uses topology to condition diffusion from oracle glyphs to standard modern character forms | [Paper](https://journal.szu.edu.cn/Upload/html/202605/202605004/index.html) |
| Lightweight Restoration of Oracle Bone Rubbing Images | IEEE Access 2026 | Combines super-resolution with connected-component filtering on degraded character crops | [Paper](https://ieeexplore.ieee.org/abstract/document/11745961) |

## Broader Ancient Script and Character Evolution

| Paper | Venue and Year | Focus | Links |
| :--- | :---: | :--- | :--- |
| Study on the Evolution of Chinese Characters Based on Few-shot Learning: From Oracle Bone Inscriptions to Regular Script | PLOS ONE 2022 | Few-shot character evolution | [Paper](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0272974) |
| Multi-modal Ancient Scripts Recognition via Deep Learning with Data Homogenization and Augmentation | npj Heritage Science 2025 | Cross-modal data homogenization for ancient scripts | [Paper](https://www.nature.com/articles/s40494-025-02095-x) |
| CoLa: Chinese Character Decomposition with Compositional Latent Components | arXiv 2025 | Compositional decomposition | [arXiv](https://arxiv.org/abs/2506.03798) |
| UniCalli: A Unified Diffusion Framework for Column-Level Generation and Recognition of Chinese Calligraphy | ICLR 2026 Poster | Unified column-level calligraphy generation and recognition with transfer to oracle bone inscriptions | [Conference](https://iclr.cc/virtual/2026/poster/10009779), [OpenReview](https://openreview.net/forum?id=OSIPdrw56X), [arXiv](https://arxiv.org/abs/2510.13745) |
| Bridging Vision, Language, and Mathematics: Pictographic Character Reconstruction with Bézier Curves | arXiv 2025 | Geometric reconstruction with Bézier curves | [arXiv](https://arxiv.org/abs/2511.00076) |
| Enhancing Multimodal Large Language Models for Ancient Chinese Character Evolution Analysis via Glyph-Driven Fine-Tuning | ACL 2026 Long Paper | Glyph-driven MLLM fine-tuning | [Paper](https://aclanthology.org/2026.acl-long.1043/), [arXiv](https://arxiv.org/abs/2604.11299) |
| From Edges to Meaning: Semantic Line Sketches as a Cognitive Scaffold for Ancient Pictograph Invention | arXiv 2026 | Cognitive scaffold for pictograph invention | [arXiv](https://arxiv.org/abs/2604.12865) |
| Chronicles-OCR: A Cross-Temporal Perception Benchmark for the Evolutionary Trajectory of Chinese Characters | arXiv 2026 | Cross-temporal VLLM OCR benchmark across seven Chinese scripts | [arXiv](https://arxiv.org/abs/2605.11960), [Code](https://github.com/VirtualLUOUCAS/Chronicles-OCR), [HF](https://huggingface.co/datasets/VirtualLUO/Chronicles-OCR), [ScienceDB record](https://doi.org/10.57760/sciencedb.01dyz) |
| Computational heritage of ancient chinese bamboo and wooden slips from preservation to intelligent interpretation | npj Heritage Science 2026 (advance online) | Reviews character recognition, fragment rejoining and text reconstruction for bamboo and wooden slips, including how to track the source of restored readings | [Paper](https://www.nature.com/articles/s40494-026-03125-y) |
| Does Glyph Form Date Chinese Bronze Inscriptions? Controlling for Lexicon and Medium | arXiv 2026 | Tests whether bronze glyph images improve vessel dating after controlling for character identity, image proportions and rubbing versus tracing | [arXiv](https://arxiv.org/abs/2612.09105) |
| Reference-guided restoration of Qin-dynasty bamboo-slip characters using a dual-encoder U-Net | npj Heritage Science 2026 (advance online) | Restores damaged Qin bamboo-slip characters using a reference of the same character and expert-drawn reconstruction targets | [Paper](https://www.nature.com/articles/s40494-026-03158-3), [Split manifests](https://static-content.springer.com/esm/art%3A10.1038%2Fs40494-026-03158-3/MediaObjects/40494_2026_3158_MOESM1_ESM.pdf) |
| Visual inference and systematic misrecognition of isolated early Chinese graphs by non-specialists | npj Heritage Science 2026 (advance online) | Compares non-specialist readings and image encoders on 55 bronze-inscription and five oracle-bone graphs | [Paper](https://www.nature.com/articles/s40494-026-03166-3), [Analysis files](https://static-content.springer.com/esm/art%3A10.1038%2Fs40494-026-03166-3/MediaObjects/40494_2026_3166_MOESM2_ESM.zip) |

---

## Notes for Contributors

- Prefer official paper, publisher, arXiv, OpenReview, code, and dataset pages.
- If a paper spans multiple tasks, list it in the most representative section and optionally cross-reference it elsewhere.
- Please keep rows concise: one-line focus, stable links, and venue and year when known.
