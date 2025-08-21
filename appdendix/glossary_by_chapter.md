## 术语表（按章节分类）

本页根据 happy-llm 文档章节对术语进行分类整理，并提供可跳转目录：

- [快速导航](#快速导航)
- [第1章 NLP基础概念](#第1章-nlp基础概念)
- [第2章 Transformer架构](#第2章-transformer架构)
- [第3章 预训练语言模型](#第3章-预训练语言模型)
- [第4章 大语言模型](#第4章-大语言模型)
- [第5章 动手搭建大模型](#第5章-动手搭建大模型)
- [附加章节 Extra](#附加章节-extra)
- [返回顶部](#术语表按章节分类)

---

### 快速导航

章节直达：

- [第1章 NLP基础概念](#第1章-nlp基础概念)
- [第2章 Transformer架构](#第2章-transformer架构)
- [第3章 预训练语言模型](#第3章-预训练语言模型)
- [第4章 大语言模型](#第4章-大语言模型)
- [第5章 动手搭建大模型](#第5章-动手搭建大模型)
- [附加章节 Extra](#附加章节-extra)

---

### 第1章 NLP基础概念

- **NLP**: Natural Language Processing（自然语言处理）。
- **NLU**: Natural Language Understanding（自然语言理解）。
- **NLG**: Natural Language Generation（自然语言生成）。
- **CWS**: Chinese Word Segmentation（中文分词）。
- **Subword**: 子词切分（BPE / WordPiece / Unigram / SentencePiece）。
- **POS**: Part-of-Speech Tagging（词性标注）。
- **NER**: Named Entity Recognition（命名实体识别）。
- **RE**: Relation Extraction（关系抽取）。
- **Text Summarization**: 文本摘要（抽取式/生成式）。
- **MT**: Machine Translation（机器翻译）。
- **QA**: Question Answering（自动问答）。
- **VSM**: Vector Space Model（向量空间模型）。
- **TF / TF-IDF**: 词频 / 词频-逆文档频率。
- **SVD**: Singular Value Decomposition（奇异值分解）。
- **N-gram**: 统计语言模型（Uni/bi/tri-gram）。
- **Word2Vec（CBOW/Skip-Gram）**: 分布式词向量。
- **ELMo**: Embeddings from Language Models（上下文词向量）。

---

### 第2章 Transformer架构

- **Attention / Q-K-V**: 注意力机制与三要素。
- **Self-Attention / Masked Self-Attention**: 自注意力 / 掩码自注意力。
- **MHA**: Multi-Head Attention（多头注意力）。
- **FFN / MLP**: 前馈网络 / 多层感知机。
- **Residual Connection**: 残差连接。
- **LayerNorm（LN）/ BatchNorm（BN）**: 层/批归一化。
- **Positional Encoding（PE）**: 位置编码（正余弦）。
- **RoPE**: Rotary Positional Encoding（旋转位置编码）。
- **Encoder-Decoder**: Transformer 编解码结构。
- **Embedding**: 嵌入层。
- **SDPA / Flash Attention**: 缩放点积注意力 / 高效注意力实现。

---

### 第3章 预训练语言模型

- **PLM**: Pre-trained Language Model（预训练语言模型）。
- **BERT**: Bidirectional Encoder Representations from Transformers（Encoder-only）。
- **MLM**: Masked Language Model（掩码语言模型）。
- **NSP**: Next Sentence Prediction（下一句预测）。
- **RoBERTa**: 去 NSP、动态遮蔽、更大语料的 BERT 改进。
- **ALBERT / SOP**: 轻量 BERT 与句序预测。
- **T5**: Text-to-Text Transfer Transformer（统一文本到文本）。
- **GPT / CLM**: Generative Pre-trained Transformer（Decoder-only）/ 因果语言模型。
- **LLaMA（1/2/3）**: Meta 开源 LLM 系列。
- **GQA / MQA**: 分组查询注意力 / 多查询注意力。
- **ChatGLM / GLM**: 智谱中文 LLM 与自回归空白填充。
- **GLUE / MultiNLI**: 评测与数据集。
- **预训练语料**: CommonCrawl, C4, OpenWebText, Wikipedia, BooksCorpus, ArXiv, StackExchange, CC-NEWS, RedPajama, SlimPajama, SkyPile-150B。

---

### 第4章 大语言模型

- **LLM**: Large Language Model（大语言模型）。
- **Emergent Abilities（涌现能力）**: 随规模出现的能力跃迁。
- **ICL**: In-Context Learning（上下文学习）。
- **Zero-shot / Few-shot**: 无样本 / 少样本提示范式。
- **Instruction Following**: 指令遵循能力。
- **CoT**: Chain-of-Thought（思维链）。
- **长上下文**: RoPE / AliBi 等外推能力。
- **多模态**: 文本-图像对齐与扩展。
- **Hallucination（幻觉）**: 与事实不符的生成。

---

### 第5章 动手搭建大模型

- **RMSNorm**: Root Mean Square LayerNorm。
- **GQA / MQA / RoPE**: 注意力与位置编码工程实践。
- **Tokenizer / BPE / WordPiece / Unigram / SentencePiece**: 训练与评估分词器。
- **预训练与SFT流程**: 数据集（预训练/SFT）、损失掩码、采样生成（temperature / top-k）。
- **分布式/并行**: DeepSpeed, Megatron-LM, ColossalAI, ZeRO（1/2/3）, DP/MP/TP/3D, CPU-offload。
- **RLHF / DPO**: 偏好对齐（RM, PPO, KL 正则, Actor/Critic/Ref）。

---

### 附加章节 Extra

- **Transformer 结构补充**: 组件细节与可视化。
- **文本数据处理**: 清洗、去重、质量筛选与管线化处理。
- **vLLM / 思维预算**: 推理与调度相关话题（如思维链预算等）。

---

[返回顶部](#术语表按章节分类) · [跳到快速导航](#快速导航)


