最近无意中在家里瞧见了大学时候看的书《人月神话》，一个问题突然就掉到了脑袋里：AI时代，还有人月神话吗？ 带着这个问题，我又翻来了这本书...

我们依次来温故一下作者精彩的观点
# 01
定律一：这事，加人搞不定

《人月神话》的起源实际上是作者对自己**失败经历的一次复盘**…

1964 年，布鲁克斯接手了大型操作系统的开发，上千人参与导致项目严重延期。

**十年后**，他把这次失败的经历写成了书：《人月神话》。

书中最著名的洞见是：

> **面对一个紧急项目，我们会下意识的通过加人去解决问题，但往往会适得其反。**

这就是著名的**人月定律**，通过“人”去交换“时间” 。布鲁克斯说：这是一个**神话**。

通过加人 的方式 加速项目的进度，是否可行？需要**分类讨论**：

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr5JqV8xiaj2Gz6R0hkQycGd3lLC2GJiaCYqnOtWNtUKDKnSxn5Q86ViaD39tHnWcAf37eib3TsMBKlEWAVMNke7I0Iar1iaDNo6ucrg/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=3)

而对于**软件开发**，实际上对应d图，过了最佳点后，**沟通成本急剧上升。**

![图片](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr6L6MsPxDc6y2MP1Es1spnGBG3bRiaLoIMw85gbkXIia41YrRFTibiaxFpp5coVlxJebDUvImIOsdiaMbZPibichdwY99arg5Oye78HiaY/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=4)

  

很不幸，这是一个二次函数，沟通成本 比 人数 跑的快的多。

![图片](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr4gYwKkAet7v6WEFlVePxxCKlqokwH9sWjrQOhbbUqPa3wKticqtH3CxodoOhz81GaqNlfGuwrW5QAMg4fKqiavhTH9icqSftMzeg/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=5)

  
   **1.1 问题来了：把人换成Agent，沟通成本就没了吗？**

Agent**不需要培训，不需要开会**，我一次可以同时开十个，**AI貌似打破了人月神话**？

但细想，实际上并不是这样：

1. **智能体有软件领域****共性**的东西，但是没有项目**个性**的东西，每次开一个Agent，每一次都要重新讲清楚。
    
2. **沟通开销没有消失，转移到了一个人身上。** 智能体的所有输出内容，最终都要汇到同一个地方：负责的那个人的大脑。
    
3. **串行依赖完全没有变。** 一个问题可以被有效的拆分，才可以并行处理，如何拆分？本来就是难事。
    

所以真实的项目中，往往效能可能会**更慢**。

![图片](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr6DsNKf72FI2LnnItib0joNaHgpkXPdsrD5hUBrENm8ibyQx7gJtWJhHnCXyjZyfrqCN2f5sSLYI3S3oqDIR2HFibcyxtywXxzIS0/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=6)

   **1.2 范式转移：从“人月”到“注意力月”**

我们做一个假想实验：

把一个**八人团队** 变成 **一个人** 加 **八个智能体**，会怎么样？

会发现：所有的**沟通线**收敛到了一个人的**注意力**上，这点也解释了我们为什么越来越累了！每天和一堆智能体聊，谁能不累！

![图片](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr63YjniaDRZWltFfibVfR3IYdagCePubVzv83zXQtjiaILGK2iaScv7ibQWqRXYTMAoku8woNtpTCfBdxiadEATplfLeS4eUYWOdCFoU/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=7)

  

管理学里的约束理论（Goldratt，《目标》）说得很直白：

> 在一条流水线上，提升**非瓶颈**环节的速度，不会增加整条线的产出，只会让瓶颈前面的库存堆得更高。

换在软件场景，就是：

> **今天，写代码不再是瓶颈，审查和理解才是**，**AI 输出代码的背后是 等量的注意力资源。**

直觉上，AI时代 **人月的定律**发生了转移：

![图片](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr4VZHojGianbKJu4Xl7MO9b6PjrQjyyXJpBn6iceicMoRCx10iazDP0QajcpppLhcGAHcn99myHVs5GyyDmDZCdJ0EhG0qFWV70fvU/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=8)

但实际生产中，情况会更加复杂。

因为团队内**人与人**的沟通并没有消失，在这个基础了还**叠加**了人与Agent的沟通。

每一次**信息的传递**，如何保证信息不失真？实际上挑战更大。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr6zw74BbrkxVTCfPIodBDouB0qk8aqictN4yMUgXZEP7gLic7nDof1WelAZvsqcjYPCdbveB6vSmAhjjByLqSvLiaQABQtWrBDODY/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=9)
# 02

定律二：没有银弹

1986 年，布鲁克斯发表了一篇论文，叫《没有银弹》（No Silver Bullet）。其中一个观点就是：

> 无论是技术还是管理方法，十年之内都不会出现任何一项单独的进展，能让软件的生产率、可靠性或简洁性提高哪怕一个数量级。

他把软件开发的困难分为两类：**本质复杂性** 与 **偶然复杂性。**

打个比方：
我要写一篇文章，想清楚要说什么、怎么论证，是**本质的难，**打字、排版、改错别字，是**偶然的难**

换一台更好的电脑，打字会快很多，但想不清楚的地方，照样想不清楚。

这就和AI很强，上天入地，但是你说不清你要干嘛，没辙。

   **2.1 AI可以消除复杂性了吗？**

如果把AI当成当一个**提效工具**，那也只能解决偶然复杂度的问题，本质复杂度并没有消失。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr4EUMdEibr03lwAFE15JPwHkib1LB3Nb80BicMG5ukw9cHRZQVayFb5YjVCHzJJL6J0GZQCnmrsIFBoPtX63AF1oicMhhFtZmOTYlo/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=10)

但如果把AI当成**智力的延伸**，那情况又不一样了。

我们会发现，有一个绕不开的问题：**我真的说清楚了吗？AI真的懂了吗？**

如下图：

人懂但是说不出来（第三象限），AI就会开始猜，猜的背后是后续的**返工成本**

人也不懂AI也不懂（第四象限），慢慢就变成了**认知负债，**可能程序还在跑，不知道什么时候就炸了，没人敢动；线上查问题，只能问AI！没一个人懂，我们看似每次需求都是认真评估的，但是**"做了什么"**这个事的**记忆**在脑里越来越模糊！最后的代码，就是一个**大黑盒！！！**

![图片](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr6UFaM9fVjP7CltWLNgs7jQHLfCJbvetn0Hib0nUdC17pRquEwib3YeRxRTB6KxRpqAeOtWlk4Bndsr8xEp5l4vtml3aKsYxicEDg/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=11)

软件开发中，我们的目标应该是：**人讲得清楚，AI也看的懂**（下图绿色区）

有两种解法：

解法一：把人脑中的东西**显性化**，比如：通过**领域建模**把**概念结构**表达出来。

解法二：**定期反讲项目**，十分警惕当代码生成过于快的时候，人逐渐失去了代码的掌控权。（让健康区掉落到危险区）

![图片](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr4RUia4BbqibWgfxZZnOV2PGq0yGBBmx3TMicicrLc0y2tsib7gTHASqhd6637JtkHWaDoWkT2sVib8IVywXjFVK941rhPtqJZjticfxQ/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=12)
# 03

定律三： 概念完整性

布鲁克斯在书中说：

> 概念完整性是系统设计中最重要的考虑。

设计的一个目标应该是：**整个系统看起来像是一个人设计的。同一类问题，在系统的每个地方都用同一种办法解决。**

如下图所示，系统的各个流程中、概念 语义应该都是完整的：

![图片](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr5jHjvNorkgtpicQagvNUZWlVPXaQMdjQg5SgwdWPicvQl6xJLzia3YOg4uWEku6NFUibXDibVafEagVT6ug0jqt6UX5WxGCib9ffGkU/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=13)
判断一个系统有没有概念完整性，有一个简单的办法：**看懂一处，能不能猜中另一处。**

能猜中，说明系统背后有一套统一的设计思路；

猜不中，说明系统是由许多互不商量的局部解法拼起来的。

**现在的问题是：** 当一个系统的代码由很多人、每个人再带着若干 AI 快速生成，而 **AI 又天然倾向于就地解决眼前的问题时**，谁来守护这个系统的统一设计？

![图片](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr6AUiaPVKkPKqhSrQKNyFFM0gWLWkrVp0Y3caLYP18iaajic4uw7Z3cScick6QGwDfEqhMEcmyaodcZUuia5du32KW13gVKyHib8XXOI/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=14)

所以AI时代，布鲁斯克的概念完整性定律依旧适用！

在AI时代，依旧需要一个**“主刀”**的团队，这个团队的作用就是维护一个领域模型，执行层面，只要不突破模型的限制，实际上就是可控的，而涉及到模型的改动，需要大家**一致表决**
![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr7WuiaHOgcbGGcmWedhI1Tk4exDkicaEQlf3DwKDRUUcwvfFIr3g9QZw22yj3DYJpkgjumQzZYvZkBfOIGdgRnebszicSe4iamGvlI/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=15)
# 04

软件的本质是：概念结构

布鲁克斯说，软件的本质是一个**概念结构（本质复杂度的来源）**。我们AI的基础上，再进一步推演：

> **AI 时代，研发效率取决于概念结构被显式化的程度。**

在研发流程的所有环节都应该围绕着“概念结构”展开，如：测试、开发、CR、发布、维护…..

更加通俗的说，我们应该：

从概念结构推导测试、

从概念结构演绎开发

从概念结构里去理解CR

…

以及维护他们的一致性。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr51GK7EWmiap6ugafDibfyFnGSuib4lhPM3LwCRQtfdTHcKN4aLcV8mqhcmsL682nakbMADfTxVhDzMAT5NYZ05LiaOPCehoxNxNA4/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=16)

从这个方面看，VibeCoding实际上跳过了**“概念结构”**。

![图片](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr5Uib89ZUDwQeJVRjf7QltILIFJ09FM5NkciajxZzZCbYUDwhRBNmYWKxq0czuuA08icsXWjVPEAYpTziavyZ04EjWGl4rhaRVATEU/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=17)

   **4.1 加上建模，在回头看看 6 个月的需求**

如果我们加上了建模这一步，我们短期会发现确实增加了一些时间，但返工的时间大大减少，并且在多轮迭代中，可以复用之前的模型信息，无形中产生了**复利效应**。

![图片](https://mmbiz.qpic.cn/mmbiz_png/ZRhjO8xAWr6HibCWRJd7TFEFia2lOSL8hXLzPUic7jwmW91efLq2R1Kcap7icHzXDuvYxj95kIQcuObFnpNv5FWac7UTMcKiaCicZuy3ykh60R1UE/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=18)

   **4.2 领域建模是AI时代的好解法**

过去，提高研发效率的主要办法是让写代码更快：更好的语言、更好的框架、更好的工具。

AI 把这条路几乎走到了尽头，写代码已经快到不再是瓶颈。

今天，效率取决于另外三件事：

能不能把要做的东西讲清楚；

能不能让所有人和智能体按同一个设计工作；

能不能快速判断做得对不对。

这三件事，分别对应布鲁克斯的三条定律，而领域建模同时作用于这三件事。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/ZRhjO8xAWr4vOTJsNN8zKnvMwLNrAr8A3CnRuYrgxA0QWsNmaHxztN8QrHibia0ORRibHicy7f2DwnbHqlnrERHMZhl2vaFuGm2HCdwtYgv1omU/640?wx_fmt=png&from=appmsg&tp=wxpic&wxfrom=5&wx_lazy=1#imgIndex=19)
# 05

写在最后

作为一个普通人，如何面对AI浪潮？有三点建议，供参考：

1. 保护自己的**注意力**，守住身体这个底座，健康的体魄才是创造力的根本来源。
    
2. 给**深度工作**留出整块时间，把心流的体验找回来。
    
3. 不要当Agent的**信息分发器**，保留自己“想”的部分。