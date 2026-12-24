https://mp.weixin.qq.com/s/3rq10SW31-ysOhfm7jvrEQ

AI 写代码越来越快，交付却不一定同步提速。需求是否贴合业务、改动是否安全、关键场景是否验到，仍需要有人确认。我把需求对齐、实现、自审、部署和验收串成一套前端工作流：人把住开工与交付两端，Agent 在明确的约定和证据要求下接力完成中间工作。
# 01

AI 写代码更快了，为什么需求交付还是快不起来？

Plan 模式、BMAD、Superpowers 等工具已经能帮 AI 很快写出结构完整的 Spec 和 Plan。到了实际项目里，交付还会卡在四个地方。

- Spec 难以贴合项目（定不准）： 每个项目的业务背景、技术架构和历史约定都不同，通用模板生成的 Spec 看起来结构完整，却未必覆盖当前项目真正需要的内容。
    
- 代码审查跟不上产出（审不快）： AI 生成代码的速度越来越快，改动范围也可能很大。人工逐行审查耗时，难以及时确认每处改动是否符合预期。
    
- 页面自测难以覆盖全面（测不全）： 页面行为受状态、权限和异常情况影响，覆盖全面需要准备不同数据并逐条验证。时间有限时，容易遗漏边界场景；只验证主流程，也难以确认异常路径是否符合预期。
    
- 任务跨环节难以自动推进（接不上）： 实现、审查和页面验证之间需要持续分派任务、跟进进度和确认结果；相关问题、证据和待办又分散在不同会话中。人需要反复整理和转述上下文，既耗时，也容易在交接中损失信息。
    
为了解决这些问题，我给前端项目搭了一套工作流。
# 02
这套前端开发流程是怎么跑的？
##   

这套工作流从一张 htalk 工单开始。htalk 是腾讯内部的一款多 Agent 协同产品。我用它打通了人与 Agent、Agent 与 Agent 之间的协作，从企微群里的需求沟通，到开发过程中的任务委派、结果回传和进度跟踪，都可以围绕同一张工单展开。

人主要在两头介入：开工前确认需求、方案和验法，交付前核对证据、决定是否验收。中间的实现、Code Review、修复和页面自测由 Agent 自动接力，构建部署和预发布也在获得授权后由 Agent 执行。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr4NKcKtbicmLO12lJAZNVOxiam02PCfcVvHRIMkUGicziamCWBmZSebLCb7e2iaHic2AHX9jMGrCBUVKFBkerAKEQ73735pgU50A19mg/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=3)

   **2.1 人和 Agent 怎么分工**

###  

开工前，人确认业务和验法。 主 Agent 查项目、对齐产品和后台，整理 Spec 和 Plan。负责人确认范围、取舍和验收口径后批准开工。

开工后，Agent 自动接力。 主 Agent 负责实现、修复和调度，独立审查 Agent 负责 Code Review，浏览器验证 Agent 负责通过浏览器访问页面、验证交互和实际请求，并留存证据。主 Agent 准备验证环境，收到回单后按规则推进。目标环境和范围获准后，Agent 也可以执行部署。

交付前，人根据证据决定。 负责人确认真实联调范围，判断哪些场景已经验证、哪些风险还要处理，再作交付决定。出现新的业务取舍，或者按约定复验后仍然阻塞，Agent 带着证据交回给人。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr7orGC67e9dd0klYW6jZuQoJB7fYrAzZ7iaxseb5WMw03rzzaOEFL108qibGS0C6w3JicDstm9tClP4VXtjXrtUvpA3ibnLvOWic1os/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=4)

   **2.2 要让 Agent 跑下去，需要哪些工程条件？**
###   

要让 Agent 接过中间的工作，它得查得到项目约定，收得到任务，还要能在指定环境里运行并交回证据。这里的 Harness 不是某一个工具，而是项目上下文、执行规则、协作通道和验证环境的组合：让 Agent 知道去哪里找依据、按什么约定做、怎样验证并交回证据。

- 查需求、业务和代码。 需求管理平台保留需求范围和缺陷记录，业务知识库补充业务规则及外部系统的约定，代码知识库提供主干的模块结构、页面入口和调用关系。主 Agent 先按主题查代码知识库，再到需求分支核对实际行为。仓库里的规范、历史 Spec、Bug 记录和 ADR 则保存项目特有的约束、过去的取舍和踩过的坑。这些资料让 Agent 不必每次从零摸索项目背景，而能带着已有依据开始调研。
    
- 让任务和证据能交接。 htalk 工单保留推进状态和原消息引用，Spec 写业务约定和验收标准，Plan 记录实施步骤。独立审查 Agent 和浏览器验证 Agent 通过 htalk 收到清楚的范围，回单会唤起主 Agent。它可以用对应的分支、提交和验收编号继续修复、复验或回填。Spec、Plan 和结构化回单让不同 Agent 接续同一套已确认的约定。
    
- 让验证能复现，发布能核对。 独立 worktree 和依赖把需求同其他开发隔开。开发环境提供页面访问地址，主 Agent 在委派前确认浏览器验证 Agent 能够访问。固定 Mock 和 Playwright 路由拦截补足特定数据，让浏览器验证 Agent 能按相同前置条件复现验证。需要发布时，负责人先确认分支和环境，Agent 再通过构建平台 MCP 触发流水线，核对实际构建提交、结果与目标环境，最后把联调证据和代码合并请求交给验收人。
    

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr6nibcKZicNakerpwq8STxWYREAG5ua8Y0zFzXw5nFDShpkue7nyy2QDDJ1ic5D8icnk5YSSovaDsWhAics4Rfja5QZW17XiaQMSialwo/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=5)
# 03

一份 Spec 要过几轮，才能放心开工？
##   

交互细节有歧义、和旧功能冲突，或者接口字段需要调整，都是开工前常见的情况。一个交互调整可能同时影响前端行为、后台接口和验收方法，需要产品、后台和开发来回确认几轮。

几轮沟通里，结论常常散落在不同的群消息中。每次决定有变化，我都要先把产品和后台的回复转述给 Agent，再找到 Spec 中受影响的交互、协议和验收项逐一更新。来回几轮后，既耗时间，也容易漏改。htalk 把 Agent 接入企微沟通，主 Agent 可以在群里 @产品或后台提问，也能直接读取对方的原始回复。问题、回复和上下文直接到达 Agent，我不用再把群消息复制、转述给它。

确认有变化后，主 Agent 先更新同一张工单，再把受影响的交互、接口协议和验收项回填到 Spec，并附上原消息引用。后续查某项约定为什么调整，可以从 Spec 追到当时的讨论原文；工单和 Spec 也能保持一致。

等这一轮的结论都写回 Spec，我先确认方案，主 Agent 再拆 Plan。拆任务时还能再查一遍漏项。假如某个旧入口要保留，Plan 却还没安排回归，就回到 Spec 补清约定，再把对应任务和验收项补齐。等交互、协议和验法都能落实到 Plan，我再批准开工。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr5GuLUIWfzd0uTW7kMckGdccFxJNlNhvmWOfjUqpRX4tAuc0fuJFTyBAVPqHehdBWcupdEr7vb59W6cY3zfeib0WhicW7rlOmLU4/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=6)
# 04

开工后，怎么确认代码写得对？
##   

方案定下来以后，自审要回答两个问题：实现有没有偏离需求，关键场景有没有缺陷。我让主 Agent 先拿实际改动和 Spec、Plan 对账，再跑类型检查和相关单测，按需要构建。接下来把代码审查和页面验证交给两位独立 Agent。

代码审查按项目规则来。 主 Agent 把本次 diff、验收标准和要重点看的问题交给独立审查 Agent。审查者在新的上下文里只读核对。例如共享组件新增的校验，除了看新入口能不能用，还要检查旧调用方会不会被误拦。项目规则放在仓库里，后续需求可以沿用和更新；审查中新发现的问题，经负责人确认后再补入规则，避免把一次性的判断固化成项目约定。问题由主 Agent 接回修复，修完再跑页面。

页面通过要有证据。 主 Agent 先确认服务、链接和数据，再派单写清入口、前置条件、操作和判据。浏览器验证 Agent 用 Playwright 访问页面，按验收场景操作并检查交互表现；它可以模拟失败响应，也能核对实际请求。例如用户取消操作时，除了检查页面状态，还需要确认没有发出写请求。截图和请求记录由浏览器验证 Agent 留存，主 Agent 接回关键证据。

回单齐了再收口。 htalk 在结果回来时唤起主 Agent。主 Agent 先核对每个验收场景的结论和证据是否齐全；如果回单只有截图、缺少逐项结论或请求记录，主 Agent 就在原会话请对方补齐，避免重复验证已经完成的场景。确有代码缺陷才修复，只重派失败项，最多一轮。最后，主 Agent 把对账、检查和验证结果逐项写回 Spec，真实后端场景留到联调验证。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr6ZhBlTDm4zKl1qOicFOPLBfWbasAVMJiciaQSLJBtlnb7icONAibEtdoRMO38hGzkFanBVZMyNicG9uvQmYibdlhoqVd2ImyibJG3iaomc/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=7)

![图片](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr5teKKMYwQUgvw1NDSgqrwydokBuBVooAmM1YfAUeoNWs0JWoHGn0RpBHOdD1JIfDibicQywv37hAaUhicgMqN2qIeiaUsov9hPOyE/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=8)

# 05

为什么每一步都要回到同一份 Spec？
##   

前面几次交接能接得上，是因为方案、改动和验收用的是同一份 Spec。开工前的业务决定，审查时可以拿来跟实际改动对账，浏览器验证 Agent 也可以按对应的验收项使用准备好的数据，执行操作并回传证据。模板怎么写，取决于后面哪一步要用它。

   **5.1 先让方案贴合业务**
###   

背景与目标、现状分析、方案与决策、Task 清单连起来，才能把需求从一句话变成可以评审的方案。背景和目标解释业务要解决什么；现状分析对照真实的入口、接口、权限和复用点；方案与决策写清本期动作、依据和待确认的问题；Task 清单再说明这些决定怎么落成改动和验证。

模板里有些要求是从实际问题里长出来的。一次需求的两个配置项名称相同，早期方案就假定它们可以共用字段。复核发现，它们的业务含义和重置规则不同，共用可能误清相邻配置。后来我要求把同名字段按业务维度拆开，并写清谁负责清理、缺省怎么处理、保存是覆盖还是增量。有些答案必须问产品或后台，代码相似只能作为调研线索。

   **5.2 让实现和验收能逐项对上**
###   

覆盖矩阵把 Task、改动位置和验收标准连起来。 开工前，能看出哪项需求还没有任务或验证方式。实现结束后，可以对照 diff 检查哪些任务漏做了、哪些改动超出了方案范围。独立审查 Agent 拿到同一版 Spec、Plan 和 diff，也能据此判断实现是否符合已批准的方案。

覆盖矩阵说明了哪些项要验，验收标准还要写到能直接派单。 每项写清前置数据、操作、可观察的结果和要交回的证据，明确归单测、浏览器还是真实联调。我们曾因为页面入口写错、异常数据拦住保存，页面验证发生空转，迟迟不能结束。现在开工前先核实真实页面路径，设计合法和异常场景的数据；派单前再补准控件位置、提示原文、接口和请求字段。浏览器验证 Agent 拿到之后，可以直接复现指定场景。这个设计既提高了覆盖面，也减少了猜入口、临时换数据和整轮重跑。

   **5.3 让做过的需求给下次留下依据**

验收证据写回以后，这份 Spec 就不只是本次需求的方案，也成为下一轮工作的项目上下文。后续需求涉及同一模块或相关业务时，团队可以通过之前的 Spec 了解需求背景、改动范围和方案决策，再从代码审查、页面验证和真实联调记录中查找已知风险、缺陷成因和有效验法。遇到有多个可行方案、改回代价高、代码又表达不了选型原因的决策，我会另记到 ADR（架构决策记录），并在 Spec 里保留入口。

这些记录会让后续 Agent 看见项目怎么走到现在、某条规则当初在防什么、以前的验法在哪儿卡过。但有记录不等于经验就可靠：一次偶发判断、未经复核的建议，甚至错误结论，都可能被 Agent 当成项目约定反复沿用。

所以每轮结束后，我会先核对结果和证据，再决定哪些经验值得固化：把确认有效的业务约定和历史决策留在 Spec、ADR 与项目文档中；把反复出现的审查问题补进项目规则；把稳定、可重复的验收步骤沉淀为覆盖矩阵、测试数据或脚本。只有经过人确认的内容，才进入 Harness，成为下一轮 Agent 可以依赖的依据。

Harness 的完善不是 Agent 自动积累记忆，而是团队根据真实结果持续校正它的上下文、规则和工具。 当项目知识可查、任务约束清楚、验证条件可复现，Agent 才能少猜测、少重复调研、少空转和重跑；同样的工作会越做越快，也能减少不必要的上下文和 Token 消耗。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr4g5Qf8zCVVubSzfiaaDSdSxOAZyoZzEQpzwbJyS14ttPjGnnZNMCDNRFe6qibeQZKWmVQwZZVtzCeHFqumyqsLMeY6fzULVT9Ig/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=9)

# 06

一次真实的需求开发实践

这次，我用这套工作流推进了一个中等复杂度的前端需求。第一轮从需求调研、方案确认，到实现、自审和本轮真实联调验收，各阶段的耗时如下。

需求调研与方案确认。 从启动调研、确认 Spec 到完善 Plan 和验法并批准开工，前期共历时 3 天 20 小时 39 分钟，包含周末和等待。期间，主 Agent 通过 htalk 直接读取产品和后台的回复，把确认结论及原消息引用写回工单与 Spec，省去了我反复转述消息、整理和更新文档的时间。

实现与自审。 批准开工后，Agent 接力完成实现、Code Review、修复和两组 Mock 页面验证，到自审收口，共用时 2 小时 32 分钟。

真实联调验收。 自审收口后，再用约 2 小时 52 分钟完成环境准备和人工验证，确认本轮联调结果。

从启动到本轮联调验收，自然时间跨度约 4 天 2 小时，扣除周末，整体推进不到三个工作日。按以往人工推进的经验，同等复杂度的需求至少需要一周；这次把周期压缩到不到三个工作日，整体效率接近翻倍。以下数据根据第一轮执行记录统计，不包含提测后的追加工作。

|做了什么|可核对的工作量与结果|
|---|---|
|实现与文档|完成实施计划的 9 项 Task。从批准开工前的提交到自审收口，变更 47 个文件，包括 22 个实现文件、18 个 Mock 文件、5 个新增测试文件和 2 份文档|
|单测和构建|新增 69 个单测用例，含独立审查后补充的 3 个。第一轮模块回归中，21 个测试套件、240 个用例全部通过|
|代码审查|收到独立审查回单后，主 Agent 完成并复验了 3 项修复，包括修正接口请求体的构造、补充异常场景的验证|
|Mock 页面实测|两组按路由派单，共通过 13 条浏览器验收标准，跨路由的重复标准按编号只计一次。覆盖状态筛选、多入口操作、状态变化、历史数据只读、异常保留现场和关联页面回归。Spec 记录两组分别留存 19 张和 17 张截图，关键场景还有请求字段、响应及次数记录|

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr6LwWFTKsO4sA15jelQBibKVRoBkWvBtPPAtL80afswRW6NtWslI2QfuyPGXichblIWPAVOnbv4IicBU39xgNeco3iaYJicRvp2q8MU/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=10)

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr6EsD32k4lJXJA0z2z9LYWBL7k34t3UnmiacToXAslkByIy1lIVccPZpicyhE7xvVxFvWXdHlkWC2szU6F5scKjYiaQ2XaNaHCm8U/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=11)

![图片](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr7nNKkMSyGJGJA5Ul2MeZVlcQfiaLpe1Rh2BO3DYlTYc5oLib36x5Nch5FYBqvwDnHaVCEly40kbg7WmnkAygwUeovDTfnH5OruU/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=12)

htalk 工单推进记录（脱敏节选）。从创建工单、开始推进到 Spec 确认，再到负责人批准 Spec 和 Plan，几个开工前的节点都留在同一张工单里。

![图片](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr6ibmX30gYoTcwWGXEBlTVv3ZibrY16S3wz2m51LiajGVib2ia61IpQ8ia4Pt8NGRBdiaTP7E18mGEPBmictFHKicKCrI8PPH2jaib7Q6j0A/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=13)

独立代码审查委派记录（脱敏节选）。实现、类型检查和本地构建完成后，主 Agent 发起独立 Code Review，等待回单。

![图片](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr7OrnHFlicLsMZJepcGGEXm7gdn8mygsum3PQmfy3dlGNTJ0uHiavC0SFflkcB2cVZVcVIVoht6Riag52ibw3PMQXHteaEfd1fwpfI/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=14)

Agent 委派与回单记录（脱敏节选）。第一组浏览器验证回传后，主 Agent 把结果写回 Spec，再派发第二组。第二组回单缺少逐项结论时，主 Agent 在原会话继续追补。


![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr7fClMFSKt5WRPWTrTrPdhvfOqNCniawUbmMbD2wLoxW3rG09kD7e4DmUvGDfibMl2mnKiaCqDqhM1Pesq35sQonfhAZRRsCSD6dI/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=15)

自审收口与联调交接记录（脱敏节选）。代码审查和两组浏览器验证通过后，主 Agent 汇总结果，请负责人确认真实联调的范围和验法，再进入下一阶段。

第一轮自审完成后，我验证了真实后端的关键场景。已验收的范围内，没有发现需要返修的业务逻辑问题。

需求提测后，测试提出了一批原 Spec 未充分覆盖的场景和细节，也有需要重新确认的要求。我把反馈追加到同一份 Spec，补充方案决策、实施任务和验收标准；确认后，Agent 再次完成实现、代码审查和浏览器验证。第二轮 10 条浏览器验收标准全部通过，追加改动已完成自审并部署到测试环境；部分真实后端联调项仍待验证，最终测试回归结果尚待确认。

这一轮自审也发现了新增实现中的问题：一处代码对接口响应结构的理解有误，而单测使用的模拟数据没有暴露出来。审查发现后，主 Agent 修复了实现，并补充贴近真实响应结构的回归用例。

前期确认 Spec 能减少理解偏差，但难以一次发现所有遗漏。测试反馈出现后，工作流将新增约定和验收方式重新写回 Spec，再走一轮可追溯的实现与验证。

# 07

下一步：让 Harness 的完善也进入工作流

目前，Harness 的完善主要还是我手动完成的：从执行记录里找问题，判断哪些经验值得保留，再修改文档、模板和项目规则。后续希望把这部分工作也接进流程，让 Agent 自动收集证据、提出改进，并在人工确认后完成更新。以下是准备继续探索的方向。

- 自动发现问题，带着证据提出改进。 让 Agent 在每轮需求结束后分析审查、返工、环境阻塞和 htalk 回单，归类反复出现的问题。改进建议要落到具体位置：哪个 Spec 字段需要补充、哪条审查规则需要调整、哪个前置检查可以写成脚本，同时附上原始记录和适用范围，供人判断。
    
- 人工确认后更新，再用后续需求检验。 我确认建议的依据、适用范围和具体改动后，再由 Agent 更新文档、模板、规则或脚本，并保留变更记录。下一轮继续观察漏检、阻塞和返工是否减少；无效或引入新问题的改动，就调整或撤回。这样才能把有效经验留住，避免错误判断越积越多、逐渐偏离项目预期。
    
- 在质量保持的前提下减少消耗。 后续按阶段记录 Token、耗时和重试次数，尝试按需检索项目上下文、缩小派单信息范围、按任务选择模型，把稳定的检查和高频验收场景交给脚本。评估时同时看整条需求链路的成本和验收结果，确认省下的调用没有变成更多返工或漏检。
    

这条改进流程也需要明确分工：Agent 负责整理证据、提出修改、执行获准的更新；人负责判断哪些经验值得成为项目约定，再根据后续结果决定保留、调整还是撤回。

![图片](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr5bLhIb8FAQOFgrUJgmAYfGobnLzRQQPcTiakicPiawTh4R9AgibMK5Y1c8sgYEqpltQgkzPm9ke4kINiculGn5Am8lah92GQrVmIDM/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=16)

# 08

AI 已经能独立完成这么多，还需要程序员吗？

需要。 这次我把实现、Code Review 和自测交给了 Agent，到了真实联调，仍由我核对业务行为和验收结果。Agent 可以把定下来的约定变成代码，找出问题、复验并交回证据，也能按授权部署。程序员要判断约定本身对不对、现有证据够不够，以及哪些风险值得继续查。

所以开工前那几轮对齐值得花时间。AI 很快能给出一个看起来有 60 分的版本，但业务假设一旦偏了，方案、代码和测试可能会一起沿着错误方向展开。从 60 分改到 80 分，有时比重做还费力。程序员得知道哪些旧行为必须保留、遇到例外该怎么处理、什么样的结果才算通过。把这些写清楚，Agent 才有依据独立推进。

随着工具和环境变得更可靠，可以交给 AI 的执行环节还会增多。我判断一件事能不能交给 AI，会先看它有没有清楚的约定、可核对的结果，以及遇到例外时能不能交回来。

Agent 把约定的事做完，程序员决定什么值得做、做到什么程度算过，以及能不能交付。