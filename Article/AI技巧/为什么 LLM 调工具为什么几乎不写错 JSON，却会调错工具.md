-   大家用 Claude Code 或 Cursor 干活时应该注意过，一个任务下来，Agent 会连着调几十次工具，读文件、grep、跑测试、改代码。每次调用背后都是一段 JSON，几十次下来，很少见到少一个括号、多一个逗号的情况。

可同一个 Agent 偶尔也会犯错，比如去 Read 一个根本不存在的路径，或者把 `old_string` 填成了文件里没有的内容。

所以「LLM 工具调用为什么不会出错」这个问题，要先拆成两半。格式几乎不会错，这是真的。选哪个工具、参数填什么，是会错的。伯克利有个专门考工具调用的评测榜 BFCL（Berkeley Function Calling Leaderboard），V4 版上排第一的 Claude Opus 4.5，总分也只有 77.47%。这两半靠的是两套不同的机制。

## 工具调用就是模型写出来的一段文字

模型本身什么都执行不了，它能做的只有一件事，根据前面的文字预测下一个 token。token 是模型读写文字的最小单位，大致是一个词或半个词。所谓「调用工具」，是模型按约定的格式写出一段文字，外面负责执行的程序（叫 harness，Claude Code 就是一种）认出这段文字，解析里面的 JSON，替它去调 API、读文件，再把结果作为新的一段文字塞回上下文，模型接着往下写。

![模型只负责写出调用，执行的是 harness](https://pic.code-nav.cn/post_picture/1608460212774109186/px2I6SIo7vaoGGvm.webp)

约定的格式写在 **chat template** 里，它是一个模板，负责把对话和工具列表拼成模型实际读到的那段文字。以开源的 Qwen2.5 为例，大家传进去的工具列表会被拼进 system prompt，后面跟着这样一段说明：

```text
# Tools

You may call one or more functions to assist with the user query.

You are provided with function signatures within <tools></tools> XML tags:
<tools>
{"type": "function", "function": {"name": "get_weather", ...}}
</tools>

For each function call, return a json object with function name and arguments within <tool_call></tool_call> XML tags:
<tool_call>
{"name": <function-name>, "arguments": <args-json-object>}
</tool_call>
```

Claude 的 API 也是同一个思路，官方文档写明了，带上 `tools` 参数时，API 会用工具定义拼出一段专门的 system prompt。

模型要调用时，就写出用 `<tool_call>` 包着的 JSON；工具结果回来时，用 `<tool_response>` 包着放进下一条消息。在 Qwen2.5 的 tokenizer 里，`<tool_call>` 和 `</tool_call>` 各自是一个完整的 token，id 是 151657 和 151658，harness 看到这个 id 就知道一段调用开始了，不用去猜。

拿 Qwen2.5-7B-Instruct 的 tokenizer 把一次查天气的调用实际切一遍，一共 27 个 token。其中 2 个是特殊 token，17 个是 `{"`、`":`、`arguments` 这类每次都一样的固定格式，剩下 8 个才是这次任务真正要决定的东西，调哪个函数、传哪些参数、值是什么。

![一次工具调用的 27 个 token](https://pic.code-nav.cn/post_picture/1608460212774109186/FLs4O04wSh5dsxHx.webp)

这个比例决定了后面所有的设计。格式那部分是死的，可以用规则保证；内容那部分是活的，只能靠模型自己判断。

## 格式是从几万条轨迹里学出来的

一个只做过预训练的基座模型，见过网页和代码里大量的 JSON，也读过不少 API 文档，但它不知道 `<tool_call>` 这个约定，也不知道写完调用后该停下来等结果。这些要靠后面的训练补上。

![工具调用分几个阶段练出来](https://pic.code-nav.cn/post_picture/1608460212774109186/judyl78hbgxvtP2e.webp)

最早把这件事做成的是 Meta 2023 年的 Toolformer。当时的难点是没有现成的标注数据，没人告诉模型「这句话这里该调计算器」。论文的办法是让模型自己往文本里插 API 调用，插完真的去执行，把结果也放进去，再看模型预测后文时的 loss 有没有下降。loss 衡量模型猜下一个 token 猜得有多偏，越小说明后文越好猜。下降够多的调用才留下当训练数据。

**为什么要用 loss 下降来筛？** 一个调用有没有用，本来没有标准答案，loss 正好是现成的裁判。论文里有两个计算器的例子，正好一正一反：

```jboss-cli
... rather than 735 K which is <API> Calculator(735 / 499) → 1.47 </API> 1.47 (735 / 499) times hotter ...
    loss 下降 1.59，保留

85 patients (23%) were hospitalised alive ... Of them, <API> Calculator(85 / 23) → 3.70 </API>
    loss 下降 -0.02，丢弃
```

第一句后文要写 1.47，先算出来再写，后文就好预测多了。第二句拿病人数除以百分比，算出来的 3.70 对后文毫无帮助。

用这种数据做 **SFT**（监督微调）时，每条样本是一段完整的轨迹，大致长这样：

```
user:      北京今天多冷？
assistant: <tool_call>{"name": "get_weather", "arguments": {"city": "Beijing", "unit": "celsius"}}</tool_call>
tool:      <tool_response>{"temp": 3, "unit": "celsius"}</tool_response>
assistant: 北京今天 3 度，出门记得穿厚点。
```

训练时只在 assistant 说的部分算 loss，模型学的是「看到这样的问题和工具列表，下一步该写什么」。同一个格式在几万条数据里重复几万次，`<tool_call>` 后面跟 `{"name"` 就成了条件反射。

后来的工作主要在数据规模上发力。2023 年的 ToolLLM 从 API 平台上收集了一万六千多个真实 API，让 ChatGPT 出题、一步步去调这些 API，把最后调通的过程留下来当训练数据。

**为什么合成的数据还要真跑一遍？** 拿大模型批量生成调用数据很便宜，但生成出来的不一定对。Salesforce 2024 年的 APIGen 设了三道关，格式检查、真实执行、语义检查。让 DeepSeek-Coder-33B 生成 4 万条，格式这关只刷掉四千多条，真实执行这一关一下刷掉一万五千多条，最后只剩 34%。

![APIGen 三道关过滤后剩下多少](https://pic.code-nav.cn/post_picture/1608460212774109186/ABx00dBQrb9oS9dg.webp)

JSON 写得漂亮和调用真能跑通是两回事。不执行就拿来训练，模型会把那一万多条跑不通的调用也当成标准答案学进去。APIGen 最后公开了 6 万条过了三关的数据，用它训练的 7B 小模型在 BFCL 上一度排进前 6。

## 强化学习教它选对工具

SFT 学的是模仿，数据里写什么就学什么。可工具调用的正确答案往往不止一种写法，模型上线后碰到的问题也大多不在训练集里。**强化学习**（RL）换了个思路，不给标准写法，只给问题和工具列表，让模型自己生成几次调用，再按规则打分，得分高的写法被加强，得分低的被削弱。

工具调用很适合这么练，因为对错可以用程序判断，不需要人来打分。2025 年的 ToolRL 论文把奖励拆成两部分。格式分只有 0 和 1，必需的字段齐全、顺序正确就给 1。正确性分在 -3 到 3 之间，先看工具名对不对、参数名对不对、参数值有几个完全一致，算出匹配了满分的几成，再按这个比例落到区间里：什么都没对上是 -3，全对是 3。

拿查天气的例子算一下。标准答案是 `get_weather(city="Beijing", unit="celsius")`，匹配分满分是 1（工具名）+ 1（参数名）+ 2（两个参数值）= 4：

- 全对，正确性分 3，加上格式分 1，总分 4。
    单位写成了 `fahrenheit`，匹配 4 分里的 3 分，正确性分落在 -3 到 3 这段的四分之三处，是 1.5，总分 2.5。
- 调错了工具，什么都没匹配上，正确性分 -3，总分 -2。

只差一个参数值的回答拿 2.5，完全调错的拿 -2，模型能分清「差一点」和「完全不对」。论文用的训练算法叫 GRPO，做法是同一个问题让模型答几遍，几个回答互相比，比平均分高的写法被加强。这么练下来，Qwen2.5-7B-Instruct 在 BFCL 上的总分从 41.97 提到了 58.38。

**为什么 RL 还要教它「不调用」？** 用户说「帮我写首诗」，工具列表里只有 `get_weather`，正确做法是不调。BFCL 专门有一项 Irrelevance Detection 测这个，榜首的 Claude Opus 4.5 这一项是 84.72%。多轮对话里有一类叫 Miss Param，用户没给够参数，模型应该先追问，这一类它只有 58%。没追问的那些，多半是模型自己编了个参数填上。这种错误格式完全合法，下一节的约束解码一点办法都没有。

## 生成的时候再加一道锁

前两节的训练让模型自己就会写格式，但「会写」不等于「不会写错」。训练能把格式出错的概率压得很低，但压不到 0。假设每个 token 写对的概率是 p，连续 n 个都对的概率就是 p 的 n 次方。上面那次 27 个 token 的调用，p 为 99.9% 时全对的概率是 97.33%；如果是一次改代码的调用，`new_string` 里塞了 1,000 个 token，就只剩 36.77%。

![p 的 n 次方，连起来就一定会错](https://pic.code-nav.cn/post_picture/1608460212774109186/SECSJlEs1Ll7iMyP.webp)

所以 API 在生成阶段还会再加一层 **约束解码**（constrained decoding）。每个工具都有一份 JSON Schema，规定每个参数是什么类型、能取哪些值。做法是把这份 schema 编译成一套语法，模型每生成一个 token 之前，先按语法算出这个位置允许出现哪些 token，其它 token 的概率直接置 0，剩下的重新归一化后再采样。

![约束解码把不合 schema 的 token 概率置 0](https://pic.code-nav.cn/post_picture/1608460212774109186/Lcb1mnGI8ucX09CJ.webp)

OpenAI 发布 Structured Outputs 时公开过做法：

> we convert the supplied JSON Schema into a context-free grammar (CFG)

context-free grammar 可以理解成一套规定「哪些写法合法」的规则，和编译器检查代码语法用的是同一类东西。在他们的复杂 JSON Schema 评测里，开了 Structured Outputs 的 GPT-4o 得分 100%，只靠 prompt 的 GPT-4 不到 40%。Claude 的工具定义里也有对应的开关，在工具上设 `strict: true`，文档的说法是保证工具输入严格符合 schema。

**为什么新 schema 的第一次请求会慢一点？** 编译语法要花时间。OpenAI 在同一篇文章里说，语法会预先处理并缓存，所以换一个新 schema 时，第一次请求会多一些延迟，之后就快了。

图里那一步也能看出约束解码的边界。schema 规定 `unit` 只能是 `celsius` 或 `fahrenheit`，大写的 `C`、中文的「摄」都被屏蔽了，可 `f` 开头的 `fahrenheit` 是合法的，模型要是选了它，约束解码照样放行。

## 为什么要训练和约束一起上

要的东西有两条，一是格式百分之百能被 harness 解析，二是调的工具和参数是对的。把能想到的办法逐个过一遍：

1. **办法一：只写 prompt。** 在 system prompt 里把格式说清楚，再给几个例子。没专门训练过的模型会照着写，但 schema 一复杂就跑偏，GPT-4 在复杂 schema 上不到 40% 就是这种做法的水平。
2. **办法二：只靠训练。** SFT 加 RL 能把每个 token 的错误率压得很低，但 p 的 n 次方摆在那里，一个 Agent 任务几十次调用、上万个 token，总会碰上一次坏掉的 JSON。
3. **办法三：只做约束解码。** 格式百分之百合法，但它只管合不合法。一个没练过工具调用的模型被约束着写，写出来的是语法正确、内容没用的调用。
4. **办法四：事后修补加重试。** 用正则补括号，解析失败就让模型重写一次。括号能补上，选错的工具补不了，每次重试还多一轮延迟。

![几种办法各自卡在哪](https://pic.code-nav.cn/post_picture/1608460212774109186/W309xv7QvduBKAmO.webp)

回到那 27 个 token。2 个特殊 token 和 17 个固定格式由约束解码兜底，每一步都是确定的；剩下 8 个要做选择的 token 只能靠训练把概率往对的方向推，推得再好也还是概率。两种机制各管一段，谁也替代不了谁，所以格式错误几乎看不到，选择错误一直都在。

开头那个 Read 了不存在路径的 Agent，写出来的可能是 `{"file_path": "src/utlis.ts"}`。schema 只要求 `file_path` 是字符串，`utlis` 拼错了照样合法，约束解码放行，harness 执行后返回文件不存在，模型看到这条结果再改成 `utils`。出错的不是格式，是那 8 个 token 里的一个。