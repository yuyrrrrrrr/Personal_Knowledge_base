> 整理自斯坦福 **CS329Z: Engineering AI Agents** 第 2 讲《LLMs for Agent Builders: Context Engineering》（主讲人：Michael Ryan，斯坦福计算机系博士生、DSPy 核心贡献者）。原视频：[YouTube — LLMs for Agent Builders: Context Engineering](https://www.youtube.com/watch?v=Vr1NzH8bT44)。

做 AI Agent 开发时，很多人把大模型当成黑盒 API 用：拼好提示词，挂上几十个工具，把文档全塞进百万级上下文窗口，然后指望它稳定干活。真实项目里很快会遇到问题：长对话延迟突然变高，费用翻倍，窗口没满但检索准确率掉得厉害，或者一次上下文压缩把关键的安全指令挤掉了。

Michael Ryan 这节课大约 80 分钟，他把大语言模型分成三层：**底层 LLM 工程**（分布式训练、GPU 算子、架构、扩展律、后训练，对应斯坦福 CS336）、**中间适配层**（微调、蒸馏、LoRA、上下文学习，对应 CS224N）和**顶层应用层**（Agent、RAG、对话系统，对应 CS329Z）。

![LLM 三层技术栈与斯坦福课程边界](https://pic.code-nav.cn/post_picture/1608460212774109186/HSjGgQBgco0Ome64.webp)

Agent 工程师工作在最顶层，但需要了解下面一层。知道注意力机制、训练数据配比、Prefill/Decode 的硬件瓶颈和 KV Cache 是怎么回事，大家在选模型、设计脚手架、安排上下文时才有依据。

## 一、语言模型的本质与解码采样

语言模型在数学上做的事是估计一段 Token 序列的联合概率，并把它拆成逐个 Token 的条件概率相乘：

![联合概率的链式分解，以及工程上为什么改成对数求和](https://pic.code-nav.cn/post_picture/1608460212774109186/nPNhCniqijDzRuXn.webp)

很多个小概率连乘会让浮点数下溢，所以实际计算时都改成**对数概率求和**。

课上 Michael 问了一个问题：语言模型是**生成式（Generative）**还是**判别式（Discriminative）**？每一步看起来是在词表（现代模型通常约 128k 个 Token）里做多分类，但它能对任意输入序列建模概率分布，并从中采样生成新文本，所以归为生成式模型。

拿到下一个 Token 的概率分布后，怎么选词由**解码（采样）策略**决定：

|策略|机制|典型场景与代价|
|:--|:--|:--|
|**Greedy（贪心）**|每步固定取概率最大的 Token|确定性强，适合数学与代码，但容易陷入重复或局部最优|
|**Top-k**|只在概率最高的前 k 个 Token 中重新归一化采样|截断长尾噪声，但 k 固定，分布很尖或很平时不够自适应|
|**Top-p（Nucleus）**|从高到低累加概率，凑够阈值 p（如 0.3 或 0.9）后在集合内采样|动态适应分布形状，是目前最常用的多样性控制手段|
|**Temperature（温度 T）**|Softmax 前将所有 logits 除以 T 再归一化|T 越低分布越尖锐（趋近贪心），T 越高分布越平滑（发散）|
|**Beam Search（束搜索）**|同时维护多条候选路径，向前看多步再择优|需保存多份中间状态，时间和显存开销高，常配合外部验证器使用|

![Temperature 参数对下一 Token 概率分布的平滑效果](https://pic.code-nav.cn/post_picture/1608460212774109186/4oSSXH0JSuP0ABn3.webp)

课堂问答里还讲到三点：

- **Temperature 没有固定的 `[0, 1]` 边界**。它只是 logits 的缩放因子，设成 2.0 或更高在数学上也合法，只是分布会很快接近均匀随机。
- **推理中途可以切换 Temperature**。比如同一会话里前几轮用低温度做工具调用，后面换高温度写文案，这样**不会让 KV Cache 失效**，因为温度只作用在最后对 logits 采样的那一步。
- **预训练不用 Temperature，强化学习（RL）要用**。预训练靠交叉熵直接算梯度，不需要采样；RL 要让模型采样多条 rollout 轨迹来探索，温度会影响探索效率。

## 二、[Transformer](https://www.mianshiya.com/bank/1821834692534505473) 架构、线性注意力与混合设计

**Decoder-only Transformer 的计算流。** 现代大语言模型基本都是 Decoder-only Transformer，也就是去掉了 2017 年原论文左侧的 Encoder。以序列 `The class was about` 为例，数据经过一个标准注意力层的过程如下：

1. **Embedding + Positional Embedding**：把离散 Token 查表映射为向量，再叠加位置编码，堆成形状为 `(序列长度 n, 隐藏维度 d)` 的矩阵。
2. **Layer Norm 与 Q/K/V 投影**：归一化后分别右乘三组可学习权重矩阵 W_Q、W_K、W_V，得到 Query、Key、Value 激活矩阵。
3. **缩放点积与因果掩码（Causal Mask）**：计算 Q 乘 K 的转置，得到 n×n 的注意力分数矩阵；上三角（未来位置）全部置为负无穷，这样「The」看不到后面的「class」和「about」，训练和自回归推理的行为保持一致；再除以 √dₖ，防止数值过大让 Softmax 梯度消失；按行做 Softmax 后乘以 V，最后经过输出投影 W_O，与残差相加。

![缩放点积注意力公式：QKᵀ 打分、除以 √dₖ、加因果掩码](https://pic.code-nav.cn/post_picture/1608460212774109186/Axh4sdia8UfkqJHI.webp)

![Multi-Head Causal Self-Attention 完整矩阵计算流程](https://pic.code-nav.cn/post_picture/1608460212774109186/8U0QDTadUxnHyMiu.webp)

实际模型会并行放多组 Q/K/V 权重，组成**多头注意力（Multi-Head Attention）**，让模型在同一位置同时关注语法、指代、语义等不同关系。后面再接一层 Feed-Forward（MLP）和残差连接，就是一个 Transformer Block。堆 N 层后，用 LM Head 把隐藏维度映射回词表大小，输出下一个 Token 的分布。

> **课堂问答：因果掩码已经体现了先后顺序，为什么还要加位置编码？** 因果掩码确实是网络里唯一隐含顺序的地方，但这个信号很弱。模型要靠掩码推出位置，得自己做「前面有 1 个词所以我排第 2，前面有 2 个词所以我排第 3」这样的递归计数，网络很难自然学会。直接把位置编码加到输入里要省事得多。

**Attention 与 Recurrence，以及线性注意力的代价。** _Attention Is All You Need_ 原论文里有一张复杂度对比表：

![Attention Is All You Need 表 1：Self-Attention、RNN、卷积的复杂度对比](https://pic.code-nav.cn/post_picture/1608460212774109186/EyFijttxGYc906dk.webp)

RNN 要逐个 Token 串行传递隐藏状态，顺序操作数是 O(n)，GPU 利用率上不去；Self-Attention 一次前向传播就能并行处理整段序列（顺序操作数 O(1)）。代价是**计算量随上下文长度 n 按 O(n²) 增长**，推理时 KV Cache 也随 n 线性增长。

**线性注意力（Linear Attention）**的做法是去掉 Softmax，整个公式就只剩矩阵连乘。再利用矩阵乘法结合律，把先算 (QKᵀ)V 改成先算 Q(KᵀV)：

![线性注意力换乘法顺序：中间矩阵从 n×n 缩成 d×d 的状态 S](https://pic.code-nav.cn/post_picture/1608460212774109186/P1jRtTwhzJklAL8U.webp)

- KᵀV 是一个 d×d 的状态矩阵 S，大小与序列长度 n 无关。
- 每来一个新 Token，把它的 Kᵀ 乘 V 累加进上一步的 S，再用当前的 Q 乘 S 得到输出，旧的 Key/Value 可以马上释放。
- 计算量从 O(n²) 降到 O(n)，**显存占用变成常数 O(1)**。

但线性架构在 **RULER** 长上下文基准的大海捞针测试（S-NIAH / MK-NIAH / MV-NIAH）上表现明显更差：

![RULER 基准对比：标准注意力 Llama2-7b 与线性注意力 RWKV、Mamba 在长上下文检索上的表现](https://pic.code-nav.cn/post_picture/1608460212774109186/WzCAJNzS5rubGvtv.webp)

- 标准注意力的 `Llama2-7b` 在训练长度内（1K–4K）准确率约 96%→86%，到 8K 时跌到 0%，原因是超出了它训练时见过的位置编码长度。
- 线性注意力的 `RWKV-v5-7b` 从 1K 到 8K 持续下降（约 88% → 75% → 53% → 15%），`Mamba-2.8b-slimpj` 则从约 63% 掉到 20% 再到 0%。

标准注意力回答「文中的特殊数字是多少」时，可以回头精确查看历史 Token；线性注意力要把几万字的历史压进一个固定大小的 d×d 矩阵，信息一定会丢。

> **关于上下文长度**：标准 Transformer 和线性注意力在架构上都没有写死「最大长度」。模型实际能处理多长，取决于**位置编码在训练阶段见过多长的文本**。

**混合注意力（Hybrid Attention）与 Kimi K3。** 全注意力太贵，纯线性又记不住细节，所以现在业界常见的做法是两者混用：大部分层用线性注意力（如 `DeltaNet`）省吞吐和显存，每隔几层插一层**滑动窗口注意力（SWA）**或**全局注意力（Global Attention）**，负责远距离的精确召回。

![DeltaNet 与滑动窗口注意力/全局注意力的混合堆叠结构（Songlin Yang）](https://pic.code-nav.cn/post_picture/1608460212774109186/HGffFLXGU3HQj3ZP.webp)

课程拿开源模型 **Kimi K3**（arXiv:2607.24653）举例：它的主体宏块按 **3:1** 混合，连续 3 层 `KDA（Kimi Delta Attention，带门控的线性注意力）+ Stable LatentMoE`，再接 1 层 `Gated MLA（多头潜在注意力）+ Stable LatentMoE`。

![Kimi K3 混合注意力与 LatentMoE 架构图](https://pic.code-nav.cn/post_picture/1608460212774109186/N9YY8yNa5XUdA9xC.webp)

Agent 工程师看这类架构图，主要用来选模型。如果任务是高吞吐的流式处理，线性或混合架构成本更低；如果任务要在几十万 Token 里精确跨段检索，就要看模型里全局注意力层占多少，以及它的长上下文实测曲线。

## 三、训练流程：数据漏斗、中训练与编程 Agent 的 RLVR

模型的基础能力来自**交叉熵损失（Cross-Entropy Loss）**：给真实下一个 Token 的概率越高，负对数损失越低。而模型能不能当好 Agent，主要看**预训练、中训练、后训练**三个阶段的数据和奖励怎么设计。

**预训练：98.6% 的网页文本被扔掉了。** 开源数据项目 **DCLM（DataComp-LM，arXiv:2406.11794）** 公开了从 Common Crawl 原始网页到最终训练集 `DCLM-Baseline` 的清洗过程：

1. **HTML 提取与启发式清洗**：用 `resiliparse` 抽正文，经过语言识别（只保留英文这一项就筛掉 **50.8%**）、URL、页长、重复度和词删除率等规则过滤后，剩 **19.9%**。
2. **去重（Deduplication）**：Bloom Filter 全局去重再去掉 6.2%，剩 **13.7%**。
3. **模型质量过滤**：用 FastText 分类器再筛掉 12.3%，**最后只留下原始抓取数据的 1.4%**。

![DCLM-Baseline 数据清洗与过滤漏斗：从 Common Crawl 到最终保留 1.4%](https://pic.code-nav.cn/post_picture/1608460212774109186/TcYfnxbA3fWveOtv.webp)

清洗得这么严，Michael 课上随机抽出来的几条样本内容依然很杂：有动漫论坛的求番帖，有美国烹饪学院的介绍，还有汇编语言 `EOSHIFT` 的文档。网页数据的价值就在于覆盖面广。除此之外，团队还会混入学术论文、GitHub 代码等语料（如 The Pile），并用小模型做实验来调各个数据源的比例。

**中训练（Mid-training / Cooldown）：为什么要提前混入目标领域数据？** 预训练后期通常伴随学习率退火（Cooldown），这时实验室会调整数据配比，提高代码、数学、长上下文和高质量数据的权重。例如 OpenAthena 在 Cooldown 阶段把高质量档位 `Q0–Q4` 中目标领域的比例提高了不少。

为什么不等预训练结束后再靠 SFT 微调？论文 _The Finetuner's Fallacy_（arXiv:2603.16177）做了对比实验：

![The Finetuner's Fallacy：预训练混入 33× 领域数据在微调阶段同时降低领域测试损失与通用遗忘](https://pic.code-nav.cn/post_picture/1608460212774109186/h33hsRKxub8inNIU.webp)

在 200B Token 的底座训练中，提前混入 **33× 目标领域数据**再微调（实线），比纯通用底座微调（虚线）的领域测试 Loss 更低（约 1.47 vs 1.49），**通用能力 Loss 也更低（约 2.60 vs 2.72）**，也就是灾难性遗忘更少。

**后训练：SFT、RLHF 与 RLVR。**

- **SFT（监督微调）**：用高质量的指令-回答对，教模型按助手的格式回答。
- **RLHF（基于人类反馈的强化学习）**：即 InstructGPT（arXiv:2203.02155）的三步流程：SFT、人工排序训练奖励模型、PPO 策略优化。Michael 指出人类反馈有四个问题：同一个标注者前后标准不一致（隔几周再问，可能选相反的答案）；不同人的偏好本来就冲突；容易让模型变得**谄媚（Sycophancy）**；标注工人的待遇和工时也有伦理争议。
- **RLVR（可验证奖励强化学习）**：不用主观打分，只用能自动判对错的信号作奖励，比如**单元测试通过、Lean 形式化证明通过、精确匹配、系统环境状态校验**。配合 DeepSeekMath 提出的 **GRPO** 算法：同一个问题采样一组输出 o₁…o_G，用组内的相对奖励计算优势 A₁…A_G，不用再单独训练一个很大的 Value Model。

![RLVR 可验证奖励与 DeepSeekMath GRPO 组相对策略优化流程](https://pic.code-nav.cn/post_picture/1608460212774109186/yn0NHh3owB6IYEMC.webp)

**怎么训练编程 Agent：SWE-smith 的数据。** 把 RLVR 用到真实软件工程环境里，代表工作是 **SWE-smith**（arXiv:2504.21798）。流程是：抓取开源 GitHub 仓库，让现有 Agent 自动配好环境打包成 Docker 镜像，用程序回滚 PR 或在函数里注入 Bug，自动生成任务描述，再让模型修 Bug，跑真实单元测试判分。

![SWE-smith 基准对比：仅用 5k 合成轨迹即可将 32B 开源模型拉升至 SWE-bench Verified 40.2%](https://pic.code-nav.cn/post_picture/1608460212774109186/2Ddt9H2SdsN5MPwP.webp)

基于 Qwen 2.5 32B，只用 **5,000 条**合成轨迹训练出的 `SWE-agent-LM-32B`，在 **SWE-bench Verified** 上从约 9% 提高到 **40.2%**。作为对照，同期闭源的 `Claude 3.7 Sonnet + SWE-agent` 是 58.2%，`Llama3-SWE-RL-70B` 用了 1,100 万级训练样本，得分 41.0%。

> **课堂问答里的三个问题**：
> 
> 1. **持续几天甚至几周的长程任务，训练数据从哪来？** 现在有一批公司专门做 RL 环境，收入很可观。核心是基于真实代码库，人工或合成地构造难度很高的可验证环境。除了最成熟的代码领域，业界也在往 GDPval 这类通用职场任务扩展。
> 2. **互联网数据是不是已经用完了？** 目前开源模型的预训练总量大致在 36 万亿 Token 以内。按全球每天的算力，其实已经可以把整套预训练数据都合成出来；之所以没这么做，是因为互联网数据的多样性很难替代。等网页数据挖到头，继续提升上限多半要靠 RL 环境。
> 3. **预训练、中训练、后训练怎么区分？** Michael 的定义很简单：**预训练**时不知道数据集里装了什么；**中训练**时大概知道里面混了不少好的数学和代码数据，但量太大看不过来；**后训练**时清楚喂给模型的每一类样本长什么样。

## 四、推理系统与测试时扩展：Prefill、Decode 与可控推理

想把 Agent 的延迟和成本降下来，需要先了解推理系统的硬件瓶颈。

**Roofline 模型：为什么 Prefill 受算力限制，Decode 受带宽限制？** CPU 把大量芯片面积用在复杂的控制单元和分支预测上，GPU 则把大部分面积留给并行计算单元（ALU）。判断一段代码在 GPU 上跑得快不快，可以用 **Roofline（屋顶线）性能模型**：

- 横轴是**算术强度（Arithmetic Intensity，每搬运 1 字节显存数据能做多少次浮点运算）**，纵轴是能达到的算力（FLOP/s）。
- 算术强度低时，瓶颈在**显存带宽（Bandwidth-bound）**，计算单元大多在空等数据；算术强度超过拐点后，瓶颈才变成**芯片峰值算力（Compute-bound）**。

![GPU Roofline 性能模型：Prefill 位于算力受限区，Decode 位于显存带宽受限区](https://pic.code-nav.cn/post_picture/1608460212774109186/erAX8dNYOtHpU0YD.webp)

大模型推理分成两个阶段：

- **Prefill（预填充）**：把用户发来的整段 Prompt（几千到几十万 Token）一次性并行送进网络，做密集的矩阵乘法。权重加载一次就能算完一整批 Token，算术强度很高，属于**算力受限（Compute-bound）**，决定 **TTFT（Time to First Token，首字延迟）**。
- **Decode（自回归解码）**：模型开始逐个输出 Token。每生成一个新 Token，都要把之前所有 Token 缓存的 Key 和 Value 矩阵（也就是 **KV Cache**）和模型权重一起从显存搬进计算单元，却只为这 1 个新 Token 做计算。搬运量远大于计算量，属于**显存带宽受限（Bandwidth-bound）**，决定 **TPOT（Time Per Output Token，单 Token 生成耗时）**。

**投机解码（Speculative Decoding）。** Decode 阶段 GPU 算力大量闲置，**投机解码**（arXiv:2302.01318）就是利用这部分算力：先用一个很小的草稿模型（Draft Model）串行猜出 K 个候选 Token，再把这 K 个 Token 一次交给大模型**并行验证**，相当于把受带宽限制的串行解码变成类似 Prefill 的并行计算。大模型逐位核对概率，猜对的部分直接保留，从第一个猜错的位置开始由大模型重新生成。数学上可以保证输出分布和直接跑大模型一致。

原论文在 128 Token 采样上的数据：代码基准 `HumanEval` 上，草稿长度 K=7 时平均采样耗时从约 **1800ms 降到约 670ms**，接受率约 0.68；新闻摘要 `XSum` 上，最佳点是 K=3（约 930ms），K=7 时接受率降到约 0.46。代码比自然语言更容易预测，所以编程 Agent 从投机解码中获益最多。

**推理模型与测试时扩展（Test-Time Scaling）。** 从早期的 Chain-of-Thought（CoT）提示，到现在经过 RLVR 训练的推理模型，模型已经能在长链思考中自我纠错。例如做「`$80` 的夹克先涨 25% 再降 25%」这道题时，模型中途写出 `Wait...`，意识到涨跌并不抵消，最后得出正确答案 `$75`。

预训练扩大参数动辄要花几千万美元，测试时扩展则让应用开发者自己决定花多少算力换多少准确率。在 `Agents' Last Exam` 的成本-得分前沿图上，同一个 `GPT-6 Astra` 模型，推理档位从 `Low` 调到 `Medium` 再到 `Max`，单任务成本从约 `$3` 升到 `$6`，准确率从约 **52% 提高到约 59%**：

![Agents' Last Exam 测试时扩展前沿：GPT-6 Astra 随推理档位从 Low 到 Max 提升得分](https://pic.code-nav.cn/post_picture/1608460212774109186/P6JosnGl9em7JDUC.webp)

「Low / Medium / High」这种推理档位是怎么训练出来的？课程讲了两家实验室的做法：

![可控推理预算的两种训练范式：Inkling 的 Token 惩罚项与 Kimi K3 的 3×3 多教师蒸馏](https://pic.code-nav.cn/post_picture/1608460212774109186/iaXdYLrfFcoJ2LKd.webp)

- **Inkling（Thinking Machines）**：在 RLVR 奖励函数里减去一个长度惩罚项（见下图）。低档位用较大的 λ，逼模型少写；高档位用较小的 λ，允许多想。
- **Kimi K3（Moonshot）**：用不对称的预算奖惩，**答对 +1，答错 0，答错且超预算 -1**。也就是说，为了答对可以适当多想，但想得多又答错要扣分。然后在「通用任务、通用 Agent、编程 Agent」三类任务 ×「高、中、低」三档预算下分别训练出 **9 个教师模型**，最后通过 **3×3 多教师蒸馏**合并成一个学生模型发布。

![Inkling 的长度惩罚奖励函数：Low 档与 High 档只差一个 λ（数值示意）](https://pic.code-nav.cn/post_picture/1608460212774109186/vw0Kg0Vs5TRqYyG6.webp)

如果推理预算充足，还可以增加采样次数：有客观验证器（如单测）时用 **Best-of-N**，挑出能通过的那一条；没有验证器时用 **Self-Consistency**（arXiv:2203.11171），独立采样多条推理路径后多数投票。比如三次采样得到 `$18 / $26 / $18`，取众数 `$18`。

## 五、结构化输出、上下文工程与递归语言模型

最后回到 Agent 系统设计本身：输入怎么组织，输出怎么保证程序能稳定解析。

**结构化 I/O 与受限解码（Constrained Decoding）。** 在复合 AI 系统里，模型输出要遵守严格的接口格式，比如 JSON Schema 或工具调用格式。**SGLang**（arXiv:2312.07104）把目标格式编译成**压缩有限状态机（Compressed FSM）**：

- 普通解码每输出一个 `{`、`"`、`summary`、`"`，都要完整跑一次大模型前向传播；
- 压缩 FSM 会识别出格式里确定的固定前缀，通过 **Jump-forward Decoding** 跳过模型计算直接填入；只有遇到需要模型做选择的位置，才把词表掩码限制在合法候选内再调用 LLM。这样格式一定合规，解码也更快。

![SGLang 压缩有限状态机：通过 Jump-forward 跳过确定性格式 Token 加速受限解码](https://pic.code-nav.cn/post_picture/1608460212774109186/5jCuwXrKYJiQWGEU.webp)

在应用框架层，**DSPy Signatures** 让开发者用声明式的类型签名定义输入输出，比如 `Extract(message -> name, email, intent: Literal["meeting", "intro", "follow-up"])`，框架会自动生成提示词，也能和 SGLang 这类受限解码引擎配合使用。

如果任务只是在有限动作里做快速选择（情感判断、工具路由、游戏里的左/右/跳），课程还提到了 **System One Models**：用类似 CLIP 的对比学习，把「当前状态」和「候选动作描述」分别编码成向量，算点积后做 Softmax 分类，不需要逐字自回归生成。不过 Michael 也说，在通用工具调用上，目前最有效、最常见的做法往往不是专门设计的协议，而是让模型写代码、调 Bash。

**Context Rot：为什么不能把所有东西塞进大窗口。** 一个 Agent 的上下文通常包括五类内容：System Prompt、多轮对话历史、检索出的记忆、工具调用返回值、用户附加的文件。现在窗口有 50 万甚至 100 万 Token，但把资料全塞进去并不可行。

除了前面说的 O(n²) 计算量和费用，更严重的问题是 **Context Rot（上下文腐烂）**。**OOLONG** 基准（arXiv:2511.02817）专门测超长上下文下的推理和聚合能力，例如让模型读几百篇新闻，统计「9 月和 8 月哪个月关于经济的报道更多」。几乎所有前沿模型的得分都随上下文变长而下降：

![OOLONG-synth 与 OOLONG-real 实测：9 款前沿模型在 8K 到 512K 上下文长度下的 Context Rot 退化曲线](https://pic.code-nav.cn/post_picture/1608460212774109186/C0R9LCzEBa9iXAMC.webp)

- 在 `OOLONG-synth` 上，头部模型 8K 时得分约 **0.85**，到 256K 时降到约 **0.40**，少了一半多。
- 在更接近真实分布的 `OOLONG-real` 上，`gemini-2.5-pro` 从 64K 时的约 **0.60** 降到 512K 时的约 **0.30**，`gpt-5`、`o3`、`claude-sonnet-4`、`deepseek-r1-0528` 等多数模型降到 **0.15–0.25** 之间。

**四条上下文工程原则。** 没有一套适用于所有场景的上下文模板，Michael 给了四条有数据支撑的原则。

第一，**避免膨胀（Avoid Bloat）**，有时 4 个基础工具就够了。Arena AI 的研究 _The Harness Tax_ 在 `Terminal-Bench 2` 上固定模型、只换 Agent 脚手架，对比了开源的极简脚手架 **Pi**（只有 `read`、`write`、`edit`、`bash` 四个工具）和功能更多的 `Codex`、`Claude Code`：

![The Harness Tax：Terminal-Bench 2 上 Pi、Codex 与 Claude Code 在同底座模型下的成本与成功率对比](https://pic.code-nav.cn/post_picture/1608460212774109186/6qjTTT6K8ULbLeC2.webp)

|底座模型|Pi（4 工具）|Codex|Claude Code|
|:--|:-:|:-:|:-:|
|**Claude Fable 5**|71.1%（`$1.08`）|72.2%（`$0.98`）|**75.6%**（`$1.55`）|
|**Claude Opus 4.8**|**72.2%**（`$0.76`）|**72.2%**（`$0.85`）|68.9%（`$0.90`）|
|**Claude Sonnet 4.6**|**65.6%**（`$0.61`）|63.3%（`$0.55`）|62.2%（`$0.67`）|
|**Claude Haiku 4.5**|**47.8%**（`$0.25`）|31.1%（`$0.21`）|41.1%（`$0.25`）|

四个模型里有三个，`Pi` 的成功率持平或更高，单次成本也更低。往系统提示词里塞几十个工具，多出来的开销就是所谓的「脚手架税」。

第二，**用按需检索（Retrieval）代替全量注入**。只把和当前子任务最相关的记忆、文件片段召回到窗口里。

第三，**按顺序追加内容（Add Sequentially），保住 KV Cache**。这一条和前面讲的 Prefill、KV Cache 直接相关。很多开发者在多轮对话中途把用户新上传的文档插到上下文最前面，觉得重要信息放前面模型看得更清楚。但只要在序列开头插入哪怕一个词（比如 `Actually`），后面所有 Token 的位置编码都会后移，已经算好的 KV Cache 全部作废，推理引擎得把整段历史重新 Prefill 一遍。

![在上下文开头插入内容会导致后续所有位置编码偏移，瞬间使整个 KV Cache 失效](https://pic.code-nav.cn/post_picture/1608460212774109186/KgWZIvnIS6C1qnNU.webp)

第四，**用评测数据做决策，并小心上下文压缩（Compaction）**。提示词用 Markdown 还是 YAML，工具描述写长还是写短，跑一个小规模基准看结果，不要凭感觉。另外，对话长到触发自动压缩时，最大的风险是把早期的关键约束压掉。课程里讲了一个真实案例：用户交代「可以删邮件，但删之前必须问我」，然后整个收件箱被读进上下文，马上触发了压缩，「先问我」这句话被压没了，模型把收件箱删空了。

**递归语言模型（Recursive Language Models, RLM）。** 有没有办法不把超长材料塞进上下文，也就不用做有损压缩？课程最后介绍了 **递归语言模型（RLM，arXiv:2512.24601）**：

![递归语言模型（RLM）架构：将超长 Prompt 存入代码环境变量，通过递归派生子模型按需切片处理](https://pic.code-nav.cn/post_picture/1608460212774109186/oZglJNWU0FNEHPgE.webp)

做法是不把超长 Prompt 直接交给 LLM，而是把它作为一个字符串变量放进 Python 代码环境。根模型（`depth=0`）只看到任务指令和代码环境，自己写代码看前 100 个字符（`prompt[:100]`）、按章节切分（`prompt.split("Chapter 2")`），再通过 `llm_query(...)` 调用子模型（`depth=1`）并行阅读和统计各个片段，最后汇总子模型返回的结构化结果，输出 `FINAL_ANSWER`。

在前面那些前沿模型得分都不高的 `OOLONG trec_coarse`（**263k Token**）评测上，RLM 的结果如下：

|模型 / 方法|OOLONG（263k Token）得分|
|:--|:-:|
|`GPT-5-mini`（直接长上下文）|23.2%|
|`ReACT + GPT-5 + BM25`|30.7%|
|`GPT-5`（直接长上下文）|34.2%|
|`RLM(GPT-5)`（仅代码环境，无子模型递归调用）|40.9%|
|**`RLM(GPT-5-mini)`（完整递归子模型调用）**|**51.1%**|

用更小的 `GPT-5-mini` 搭 RLM，得分是原生 `GPT-5-mini` 的两倍多，也比直接处理长上下文的 `GPT-5` 高出近 17 个百分点。

回头看整节课，Agent 开发中遇到的很多问题都能在底层找到原因。选模型时要看注意力是标准、线性还是混合结构；控制成本和延迟时，Prefill 和 Decode 的瓶颈不同，所以上下文要按顺序追加，保住 KV Cache；输出格式可以交给 SGLang 或 DSPy 来保证，工具集也不是越多越好。至于超长任务，Context Rot 是实测出来的退化，窗口再大也不能全塞进去，按需检索、谨慎压缩，或者像 RLM 那样把长文本放在代码环境里分块处理，通常比换一个更大的模型更有效。