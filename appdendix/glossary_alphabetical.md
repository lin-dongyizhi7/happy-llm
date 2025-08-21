## 术语表（按字母顺序）

本页提供可搜索的术语表，并内置跳转导航：

- [快速跳转到字母分组](#字母索引)
- [返回顶部](#术语表按字母顺序)

---

### 字母索引

[A](#a) · [B](#b) · [C](#c) · [D](#d) · [E](#e) · [F](#f) · [G](#g) · [H](#h) · [I](#i) · [K](#k) · [L](#l) · [M](#m) · [N](#n) · [O](#o) · [P](#p) · [Q](#q) · [R](#r) · [S](#s) · [T](#t) · [U](#u) · [V](#v) · [W](#w) · [Z](#z)

> 说明：仅列出本词表中出现的首字母。

---

### A

- **AGI**: Artificial General Intelligence（通用人工智能）- 指通用于广泛任务的智能能力目标。
- **AliBi**: Attention with Linear Biases - 通过线性偏置支持长度外推的注意力位置方案。
- **ALBERT**: A Lite BERT - 通过参数分解与跨层共享降参，提出 SOP 句序预测任务。
- **ArXiv**: 学术论文预印本平台，常作为预训练语料来源之一。
- **Attention**: 注意力机制 - 基于相似度的加权汇聚，用于建模依赖关系。

### B

- **BatchNorm（BN）**: Batch Normalization（批归一化）- 在小批上归一化以稳定训练。
- **BERT**: Bidirectional Encoder Representations from Transformers - Encoder-only 预训练模型，使用 MLM+NSP。
- **BOS**: Beginning Of Sequence - 序列开始特殊标记。
- **BooksCorpus**: 英文书籍语料，常用于预训练。
- **BPE**: Byte Pair Encoding - 子词分词算法，合并高频字节对以构建词表。

### C

- **C4**: Colossal Clean Crawled Corpus - T5 使用的大规模清洗网页语料。
- **CC-NEWS**: CommonCrawl 新闻子集，英文新闻语料。
- **ChatGLM**: 智谱中文 LLM 系列，早期用 GLM 预训练，后续回归 CLM。
- **CLM**: Causal Language Model（因果语言模型）- 仅用历史预测下一个 token。
- **CNN**: Convolutional Neural Network（卷积神经网络）。
- **CoT**: Chain-of-Thought（思维链）- 暴露中间推理步骤以提升复杂推理。
- **CommonCrawl**: 开放大规模网页抓取语料来源。
- **CPU-offload**: 将参数/优化器状态等转移到 CPU 以节省 GPU 显存。
- **CWS**: Chinese Word Segmentation（中文分词）。

### D

- **DeepSpeed**: 分布式/显存优化训练框架，提供 ZeRO、CPU-offload 等能力。
- **DPO**: Direct Preference Optimization - 监督式偏好优化，无需显式 RL。
- **DP**: Data Parallel（数据并行）。

### E

- **ELMo**: Embeddings from Language Models - 上下文相关的动态词向量。
- **Embedding**: 嵌入层，将 token 映射为稠密向量。

### F

- **FFN**: Feed-Forward Network（前馈网络）- Transformer 子层中的前馈模块。
- **Few-shot**: 少样本提示推理范式。
- **Flash Attention**: 高效注意力实现，降低显存/提升吞吐。
- **FNN**: Feedforward Neural Network（全连接前馈神经网络）。

### G

- **GLM**: General Language Model - 自回归空白填充，融合 MLM 与 CLM 思想。
- **GLUE**: General Language Understanding Evaluation - NLU 标准评测集合。
- **GQA**: Grouped-Query Attention - 分组查询注意力，降低并发开销。
- **GPU**: 图形处理单元，用于加速训练/推理。
- **GPT**: Generative Pre-trained Transformer - Decoder-only，CLM 预训练。

### H

- **Hallucination（幻觉）**: 生成与事实不符内容的现象。

### I

- **ICL**: In-Context Learning（上下文学习）- 通过指令/示例在上下文中学习。
- **Instruction Following（指令遵循）**: 指令微调后理解/执行自然语言指令的能力。

### K

- **KL**: Kullback–Leibler Divergence - 约束策略不偏离基线的正则项。

### L

- **LayerNorm（LN）**: 层归一化- 在特征维上归一化以稳定训练。
- **LLaMA**: Meta 开源的 Decoder-only LLM 系列。
- **LLM**: Large Language Model（大语言模型）- 大参数/大数据下具涌现能力的语言模型。
- **LSTM**: Long Short-Term Memory - 具长依赖建模能力的 RNN 变体。

### M

- **MASK**: 掩码特殊标记，用于 MLM 等任务。
- **Megatron-LM**: 大模型分布式训练框架（张量并行等）。
- **MLM**: Masked Language Model（掩码语言模型）- 遮蔽预测 token。
- **MLP**: Multi-Layer Perceptron - 多层感知机/前馈网络。
- **MP**: Model Parallel（模型并行）。
- **MQA**: Multi-Query Attention - 多头共享单组 KV，降显存/通信。
- **MT**: Machine Translation（机器翻译）。
- **MultiNLI**: Multi-Genre Natural Language Inference - 跨域自然语言推理数据集。

### N

- **N-gram**: 基于马尔可夫假设的统计语言模型。
- **NER**: Named Entity Recognition（命名实体识别）。
- **NLG**: Natural Language Generation（自然语言生成）。
- **NLU**: Natural Language Understanding（自然语言理解）。
- **NLP**: Natural Language Processing（自然语言处理）。
- **NNLM**: Neural Network Language Model（神经网络语言模型）。
- **NSP**: Next Sentence Prediction（下一句预测）。

### O

- **OpenWebText**: 开源网页语料集合，复刻 GPT-2 语料构成思路。

### P

- **PE**: Positional Encoding（位置编码）。
- **PPO**: Proximal Policy Optimization（近端策略优化）。
- **POS**: Part-of-Speech Tagging（词性标注）。

### Q

- **QA**: Question Answering（自动问答）。
- **Q/K/V**: Query/Key/Value - 注意力的三要素。

### R

- **RE**: Relation Extraction（关系抽取）。
- **RedPajama**: 高质量预训练数据集复刻集合。
- **Ref**: Reference Model - RLHF 中不更新参数的参考策略模型。
- **RMSNorm**: Root Mean Square LayerNorm - 更轻量的归一化（如 T5 使用）。
- **RoBERTa**: Robustly Optimized BERT Approach - 去 NSP、动态遮蔽、更大语料。
- **RoPE**: Rotary Positional Encoding（旋转位置编码），支持长度外推。
- **RNN**: Recurrent Neural Network（循环神经网络）。

### S

- **SDPA**: Scaled Dot-Product Attention - 缩放点积注意力（PyTorch 内置实现）。
- **SFT**: Supervised Fine-Tuning（有监督微调）。
- **SiLU（Swish）**: 平滑激活函数，现代 LLM 的 MLP 常用。
- **SentencePiece**: 子词分词工具/算法集合。
- **SkyPile-150B**: 开源中英双语大规模预训练语料。
- **SlimPajama**: 在 RedPajama 基础上筛选清洗的高质量子集。
- **SOP**: Sentence Order Prediction（句序预测）。
- **SOTA**: State Of The Art（最优性能）。
- **StackExchange**: 问答社区语料来源之一。
- **SVD**: Singular Value Decomposition（奇异值分解）。

### T

- **T5**: Text-to-Text Transfer Transformer - 统一“文本到文本”的 Encoder-Decoder。
- **TF / TF-IDF**: 词频 / 词频-逆文档频率。
- **Tokenizer**: 分词器，文本转 token 的预处理器。
- **TP**: Tensor Parallel（张量并行）。
- **TPU**: Tensor Processing Unit（张量处理单元）。
- **Transformer**: 全注意力架构（Encoder/Decoder）。

### U

- **Unigram**: 子词分词概率模型（SentencePiece 支持）。

### V

- **VSM**: Vector Space Model（向量空间模型）。

### W

- **Wikipedia**: 预训练常用百科语料。
- **Word2Vec（CBOW/Skip-Gram）**: 分布式词向量学习算法。
- **WordPiece**: 基于最大似然/语言模型优化的子词分词。

### Z

- **ZeRO（1/2/3）**: Zero Redundancy Optimizer - 分片参数/梯度/优化器状态以省显存。
- **Zero-shot**: 无样本提示推理范式。

---

[返回顶部](#术语表按字母顺序) | [跳到字母索引](#字母索引)


