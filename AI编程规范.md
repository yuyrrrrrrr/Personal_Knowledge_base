修Bug四步法
一.给整报错信息
二.描述步骤操作上下文
三.补齐环境信息
四.一次只修一个问题

只要规划设计到位没人会关心代码实现也毫无意义，测试阶段能跑通压测 并发和大数据量清洗该做冷热数据分离做该用中间件用，只要你需求表达明确了没一点问题，现在的ai编程能力已经是碾压人类的质量了

在做一个项目之前，先想好这个项目有什么用，你怎么验证这个项目有用，怎么量化评估这个项目带来的优化程度。现在AI已经大大降低coding成本，所以你单纯说我们做了什么什么，写了多少代码，毫无意义，要看量化后的成果。

①人际沟通表达 
②需求业务理解，做 bp 
③驾驭编排，榨干 ai 
④测试验收，保证质量

1. 需求设计 
In-your-own-words 让 AI 用自己的话复述需求，检查它是否理解准确。 
https://github.com/cursor/plugins/tree/main/pstack/skills/in-your-own-words 

Grill-me 通过持续追问，帮你把模糊的想法和方案想清楚。 
https://github.com/mattpocock/skills/tree/main/skills/productivity/grill-me 

Reframe 帮你掌握相关领域的专业概念，用更准确的语言描述需求。 
https://github.com/cursor/plugins/tree/main/pstack/skills/reframe 

Sharpen （提示词里使用delusional，妄想式提示词，如100x倍，50%减少等）： 把普通提示词打磨成更深入、方法明确、结果可验证的任务要求。 
https://github.com/cursor/plugins/tree/main/pstack/skills/sharpen 

To-spec 把已经讨论清楚的内容整理成正式规格文档。 
https://github.com/mattpocock/skills/tree/main/skills/engineering/to-spec 
To-tickets 把大需求拆成工作量合适、有明确依赖关系的开发任务。 
https://github.com/mattpocock/skills/tree/main/skills/engineering/to-tickets

2. 计划实施 
Create-Verification-skill (提示词里可加入empirical“实证主义”) 为当前项目建立一套可以重复执行的真实功能验证流程。 
https://github.com/cursor/plugins/tree/main/pstack/skills/create-verification-skill TDD 土豆姐的TDD 先稳定复现一个 Bug，再用验证结果证明修复有效。 https://github.com/cursor/plugins/tree/main/pstack/skills/tdd Matt的TDD 用失败测试逐步推动功能实现，建立有意义的行为验证。 https://github.com/mattpocock/skills/tree/main/skills/engineering/tdd Handoff 把当前工作整理成交接材料，让新会话或另一个 Agent 快速接手。 https://github.com/mattpocock/skills/tree/main/skills/productivity/handoff Bro 让 AI 把上一条回复用清楚、简洁的大白话重新解释。 https://github.com/cursor/plugins/tree/main/pstack/skills/bro

3. 复盘审核 
Correct 把 AI 反复犯的错误，转变成项目中可以强制执行的约束。 
https://github.com/cursor/plugins/tree/main/pstack/skills/correct 

Retro 复盘一次 AI 编程过程，找出怎样改善后续工作的环境和方法。
https://github.com/mattpocock/skills/tree/main/skills/engineering/retro 
No-prose 审查写给 AI 的说明文档，把能执行的规则变成程序约束，并清理无效文字。 
https://github.com/cursor/plugins/tree/main/pstack/skills/no-prose 

Improve-codebase-architecture 找到值得改进的代码结构，并帮助你选择、讨论具体重构方向。 
https://github.com/mattpocock/skills/tree/main/skills/engineering/improve-codebase-architecture