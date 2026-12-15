在 AI 决策驱动规则执行引擎的业务场景中，我们面临一个看似简单却困扰工程团队的问题：如何让模型在有限候选中做出可靠的选择。本文记录了一次将"生成式任务"转变为"选择性任务"的实践——用 TypeSafe AI 发布的 System One 模型 Jev 替代传统大语言模型（LLM），在"形参绑定"这一特定场景下，将调用耗时从 23 秒压低至 1.7 秒，提速 14 至 21 倍，且输出 token 恒为 0。这一转变不仅解决了 LLM 做选择题时输出不可控、无置信度、延迟高的三重痛点，更沉淀出一套可复用的"判断层"工程方法论。

# 01

前言：背景与痛点

   **1.1 背景：规则集里的"形参绑定"**

业务运营人员在配置规则集时，习惯使用中文形参来描述业务含义，例如"风险等级"、"交易金额"等。这些形参本质上是规则引擎中的函数参数占位符，真正执行时需要将它们映射到业务接口返回的真实字段上（如 `risk_level`、`pay_money`）。这个映射过程被称为"形参绑定"。

一个典型的绑定场景是：业务接口返回几十个字段，AI 需要从中为每个中文形参选出语义最匹配的那一个。最初我们使用生成式 LLM 来完成这项任务，但很快暴露出严重问题——用户点击"AI 自动关联"后需要等待 17 至 24 秒，而且返回结果没有任何置信度信号，业务人员仍然需要逐行人工复核。AI 在这里非但没有节省人力，反而因为"慢"和"不可信"变成了负担。

   **1.2 痛点：LLM 做选择题的三层断裂**

深入分析后，我们发现用生成式 LLM 处理形参绑定存在三层结构性断裂。

![图片](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr7ueSoDhVOKib5HjVZurhGM5gQiaSSk8g3vHDwic4ozEUgW4YGYzM5Kk5Z1vshticY4oEsVK8iaNMiao8SJnibbkxW3GGHMOldkkV2mHw/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=3)

**第一层：输出不可控。** LLM 返回的是 JSON 数组，代码需要做复杂的剥离、截取和解析，任何一个环节的格式偏差都会导致整体失败。更棘手的是，模型可能编造出字段清单中根本不存在的字段名，而生成式架构在协议层面无法阻止这种行为。

**第二层：对与错一个样。** LLM 的输出不携带"把握程度"信号。当模型给出一个错误答案时，它的语气和格式与正确答案完全一致，业务人员无法区分模型是"有依据的判断"还是"随机的猜测"。这意味着即便模型准确率尚可，人工复核的成本依然无法消除。

**第三层：慢且成本不可预期。** 一次处理 20 个形参需要 22 秒以上，输出 token 高达 1510 至 1723 个——远超答案本身所需的信息量。即便关闭推理功能，延迟也没有明显改善，因为瓶颈在于自回归解码的逐 token 生成过程本身。

这三层断裂指向同一个根源：**我们要的是"选择"，却拿"生成"在做**。形参绑定本质上是在有限清单里做选择题，而生成式 LLM 是为开放式内容创作设计的，用错了工具。
# 02

整体思路：把"判断"从"生成"里拆出来

认识到根源之后，解决方案的轮廓就清晰了：将 AI 能力做**双层抽象**，让不同的模型各司其职。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr7wLuGiaIuvicDBuO6iaomccOELjzAhdFw2qicpePOl6CovjZl7uwTRAr9sWT3GER8niaoFloa4fCDAJ5r16wR4pwZ78RTEARq0OpOQ/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=4)

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr6Ax8XeBEP2XZPib6Emibll0F6Opp7tEXGRydRARscP6xDqXXRpb32KNr2zkJbOh61VGsEcwX0LpX6lcNNdnrgmsAZZcElSq4DOo/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=5)

整个架构遵循一条明确的原则：**Jev 优先、LLM 回落、启发式兜底**。请求到达后优先走 Jev 路径，利用其低延迟和强类型输出快速完成判断；若 Jev 不可用或调用失败，自动回落至 LLM 路径；若 AI 服务整体故障，则由后端本地启发式算法做最终兜底，保证用户体验不中断。

这一分层的关键洞察在于：**判断和生成是两种本质不同的认知任务**。生成需要模型"创造"新的 token 序列，而判断只需要模型在给定候选中"打分"。将两者混在一个模型里处理，既浪费了生成能力，又牺牲了判断的可靠性。
# 03

认识 Jev：技术背景与原理

Jev 是 TypeSafe AI 发布的 System One 模型，专为软件内部决策场景设计。与传统 LLM 不同，Jev 不生成自由文本，而是只返回**类型化答案**，这从协议层面杜绝了编造的可能性。

Jev 提供三种核心原语：

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr4loMnXLOuCIUBvGC34pMk9W52tMt0k8iad84Eib9L6wbEO9Xib81KrB4icK3ibmhOxaLCYgRwwfRBne0pDGJGuLrUac6iasjKDicx4yM/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=6)

Jev 的性能优势源于其底层原理：它**跳过自回归解码**，不逐 token 生成文本，而是直接在隐状态上对候选 token 进行打分。这意味着输出 token 恒为 0，延迟不再随"答案长度"增长，而只取决于"候选数量"和"问题数量"。

这一原理差异带来的工程意义是深远的。传统 LLM 的延迟由"生成多少字"决定，而 Jev 的延迟由"评估多少候选"决定。对于形参绑定这类"答案很短、候选有限"的任务，Jev 的架构天然匹配。

![图片](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr54FWooHD4zYxVmdP8b6an98adBcxsmR7LibHu7TVFF73LHTbGmVvrDLvxib4mG90gEuaibTv5WF6J8afRGH8XDia3ABlbxg7hiaRiaE/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=7)

> 呼应主题：让模型写字的，交给 LLM；让模型做选择题的，交给 Jev。
# 04
应用 Jev： 使用与实现落地

   **4.1 调用时序：请求完整链路**

![图片](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr73kdGLF8XuNticibvPZkhfvl98ya4gVBcX8XdqYichNgX24FZia2kwo6pR45EU1TxDGDqO94QrsXu6mcltia3998EqgSW4pGP9zTxc/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=8)

将 Jev 引入生产环境，核心工作在于封装一套可控的调用组件，确保"快"的同时也"稳"。

   **4.2 通用客户端：智能重试与超时控制**

我们实现了一个通用客户端，其重试策略遵循一个朴素但重要的原则：**只重试值得重试的错误**。

**挑战**：外部服务一定会限流、过载、抖动，但盲目重试会把 401、422 这类永远不会成功的请求放大成风暴。

**解决方案**：只对限流（429）、过载（529）、网关类（502 503 504）和网络错误做指数退避，服务端给了 `Retry-After` 则以它为准。

![图片](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr6BREOlibDDibr3JUXfNKo8N8ryETuuVDiay8RHlzf3tpLcL1loqnRcXP4RELn3qibCE82rQztskZ3EcUDW0uU4Dkoppic3QSLcAMg8/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=9)

实现细节：

```
	var lastErr error    
	for attempt := 0; attempt <= c.cfg.MaxRetries; attempt++ {    
		resp, retryAfter, err := c.do(ctx, body)        
		if err == nil {            
			return resp, nil        
		}        
		lastErr = err        
		if !retryable(err) || attempt == c.cfg.MaxRetries {            
			break        
		}        
		if err := sleep(ctx, backoff(attempt, retryAfter)); err != nil {            
			return nil, err        
		}    
	}    
	return nil, lastErr
	...   
	
	func retryable(err error) bool {        
	var apiErr *APIError        
	if !errors.As(err, &apiErr) {            
	return !errors.Is(err, context.Canceled) && !errors.Is(err, context.DeadlineExceeded)        }        
	switch apiErr.StatusCode {        
	case http.StatusTooManyRequests, 529, http.StatusBadGateway, http.StatusServiceUnavailable, http.StatusGatewayTimeout:            
		return true        
	}        
	return false    
}
```

   **4.3 批量选择封装：兜底项与置信度闸门**

在 Jev 的 `choice` 原语之上，我们封装了批量选择能力，并加入两道关键的安全门控。

![图片](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr6AljLRMSv24C2uEIRpoYyd7tpcrr472SVoUKHmYmmM52SwibVNLq86v5iaicLOxNhWb5cZIBwN0hVDg0ticUVtGb2HrziaiaXsVgBlA/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=10)

**第一道门：兜底项。** 在候选清单中强制追加一个"都不匹配"选项。这个设计的用意是给模型一个"体面的出口"——当所有真实候选都不符合形参语义时，模型可以选择"都不匹配"而非在错误选项中强行挑选。这看似简单，实则解决了选择题场景中最隐蔽的失败模式：模型"被迫选错"。

**第二道门：置信度闸门。** Jev 的每次选择都会返回一个置信度分数。我们在代码中设置硬阈值（默认 0.6），只有当模型选中了真实候选**且**置信度达标时，结果才会被采纳；否则该形参留空，交由人工处理。这意味着系统对"不确定"的回答保持诚实——宁可留白，也不给出一个看似确定实则可疑的答案。

**请记住**：置信度不是正确率，所以闸门必须长在代码里，而不是信模型的自觉。

   **4.4 三级回落：保证体验的底线**

完整的调用链路遵循"Jev 优先、LLM 回落、启发式兜底"的三级策略。Jev 路径失败时自动切换至 LLM 路径，通过提示词生成结构化结果并解析；若 AI 服务整体不可用，后端本地启发式算法接管，给到人工，确保功能不中断。每一级回落都有明确的触发条件和日志记录，便于线上问题定位。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr72BHEQKYZmLp052y9ogm602xNDwIhiabDO26icDEDxNicdqsLeOL9p7eI435jK5ajfXdDhSggicDsZUNK6s7ics0FnhUphFv2x1RBc/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=11)
# 05

对比实测：Jev 与 LLM

在形参绑定场景下，我们对 Jev（winnow-12b）与 LLM（hy3）进行了系统的对比测试。

   **5.1 速度与资源消耗**

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr4qeKsb8Ylvxr6icek8Mtiab75vHq8tQWbJeG1K4oakJ7r9WR5kATLlOtNz5YTiaLxoVZcCEG3oqgWvxPJtKWneN5YrTNHFiaGAx5Y/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=12)

在 10 个形参的场景下，Jev 将耗时从 17.1-19.6 秒压降至 0.87 秒，提速约 21 倍；在 20 个形参的场景下，从 21.9-23.8 秒压降至 1.57-1.86 秒，提速约 14 倍。

另外说明下为什么选 **Jev (winnow-12b)**

Venus 上不同模型的横评，用 2 个形参（【风险等级】应匹配 `risk_level`，【风险类型】应答"无匹配"）逐个探测文档列出的模型：

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr4rS1M8eia9ibwVb92tDEx2DN7D88WYoPbPoBeu6b1Q9QENMWWR0ibSspYY9x6Ob0R0N5R2CcPpQ9W6zlJ1UxPxVOCUHibHw0nXUWU/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=13)

   **5.2 准确率与可控性**

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr5L1PxfPQ0ic0hJyMqwhQQzTCzcXGL0ajXqXoMMTczNgngfg2N8goOzHVReF3bKTf8eBSJ1Xibc8Bn3bvDFUNFnfHjyXzzxMuR5Y/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=14)

在测试样本上，两者的准确率持平：10 题样本双方均全对，20 题样本（含 4 道"无匹配"陷阱题）双方也均全对。 但关键差异在于**可控性**——Jev 并非"更准"，而是在准确率持平的前提下，提供了 LLM 无法提供的协议级保障：**输出不可能编造字段、自带置信度信号、强类型直读无需解析**。

   **5.3 风险点：输入 Token 的线性膨胀**

![图片](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr73oRb7IKcEqqJjQNNWbM3YeWCf47yNPAf7DLtp2ZuHXYfAyQQYXS7YSJrE4XTpcj8kKhthNGuObe0F7vuVXgKFmXlJnrK59ib0/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=15)

Jev 并非没有代价。其输入 token 随"问题数 × 候选数"线性膨胀——每个问题都需要重复携带一遍完整的候选清单。在 20 个形参的测试中，Jev 的输入 token 为 6918，而 LLM 仅为 341，差距约 20 倍。这意味着大规模场景必须分批处理，将"问题数 × 候选数"控制在预算范围内。此外，实测发现不同 Jev 模型版本之间质量差异巨大，且**置信度高并不代表答案一定正确**，代码层面的置信度闸门不可省略。
# 06

价值跃升与方法论

这次实践的价值远不止于性能数字的提升，它带来了三个层面的跃迁。

**量化提效**是最直观的成果：21 倍的提速让"AI 自动关联"从"需要等待"变成"即时响应"，用户交互体验发生质变。**能力下沉**则体现在研发侧：批量选择、置信度门控、三级回落等能力被封装为可复用组件，后续类似场景可以直接接入。**模式升级**是最深层的收获：团队从"凭印象选模型"进化到"用决策树选型"——先判断任务是"生成"还是"判断"，再根据候选规模、数据安全等维度选择合适模型。

从这次实践中，我们提炼出五条可迁移的准则：

1. **选项即边界**：把答案限定在候选清单内，从协议层面杜绝编造。
    
2. **置信度即闸门**：模型给出的把握程度必须经过代码硬性校验，而非仅作参考。
    
3. **兜底项即诚实**：给模型一个"都不匹配"的出口，避免被迫选错。
    
4. **批量即预算**：输入 token 随问题数和候选数膨胀，批量处理前先核算成本。
    
5. **回落即底线**：任何单一模型都不是绝对可靠的，多级回落是体验保障的底线。
    
# 07

未来演进与适用边界

Jev 的能力正在向更多场景延伸。我们规划将其用于规则解析的**前置闸门**——在调用 LLM 解析规则之前，先用 Jev 判断"这条规则是否可解析"，避免无效的 LLM 调用；以及**后置验收**——对 LLM 生成的规则树做质量校验。这两个场景都是典型的"判断"任务，与 Jev 的能力高度匹配。

但必须清醒地认识到 Jev 的适用边界。它**不适合**以下场景：

1）**开放式生成任务**（如摘要、改写，这些需要"写"而非"选"）；

2）**需要推理过程解释的任务**（Jev 只给答案，不给理由）；

3）**候选集极大的场景**（输入 token 膨胀会吞噬性能优势）；

4）**数据严禁外传的场景**（需要评估模型部署方式）。

   **5.4 结语**

好的 AI 工程，不是把最强的模型用在所有地方，而是让每个问题落到"刚好够用、足够可控"的模型上。形参绑定这个案例告诉我们：**能被列成清单的选择题，就不应该让模型去"写"**。当我们将"判断"从"生成"中拆解出来，用对的工具做对的事，23 秒到 1.7 秒的跨越，不过是水到渠成的结果。