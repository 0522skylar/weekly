---
date: '2026-12-07'
pic: '../../images/dd0ab056ddef78943fc03f5f25efd31b_720.jpg'
desc: 由于换个电池，把手机要换新，我这还是头一次，不过新买的手机很满意，拍摄的月亮是十五，月亮很圆，看着这样的月亮很思念家人，思念家乡，感觉自己半年没回去了，要等到过年的时候才能回家了。
---

# 月亮-第一百二十三期

![../../images/dd0ab056ddef78943fc03f5f25efd31b_720.jpg](../../images/dd0ab056ddef78943fc03f5f25efd31b_720.jpg)

由于换个电池，把手机要换新，我这还是头一次，不过新买的手机很满意，拍摄的月亮是十五，月亮很圆，看着这样的月亮很思念家人，思念家乡，感觉自己半年没回去了，要等到过年的时候才能回家了。

## 技术类分享

### 多智能体系统的三种模式

<!-- 这是一个链接，标题为：https://kadhar.dev/blog/multi-agent-systems-from-scratch -->

[https://kadhar.dev/blog/multi-agent-systems-from-scratch](https://kadhar.dev/blog/multi-agent-systems-from-scratch)

如果你同时使用多个 AI 代理，本文认为有三种使用模式：（1）管道式（做完一步移交给下一步），（2）编排式（通过编排器来指挥），（3）白板式（每个 AI 自己阅读白板信息，自由行动）。

### 检查空格有多难？

<!-- 这是一个链接，标题为：https://serce.me/posts/2026-10-30-how-hard-is-it-to-check-for-whitespace -->

[https://serce.me/posts/2026-10-30-how-hard-is-it-to-check-for-whitespace](https://serce.me/posts/2026-10-30-how-hard-is-it-to-check-for-whitespace)

空白字符在 Unicode 有多种表示方法，本文介绍在 Python、Java、JavaScript 里面想要过滤所有空白字符要怎么做。

### 用Pi构建Pi

<!-- 这是一个链接，标题为：https://lucumr.pocoo.org/2026/5/24/pi-oss/ -->

[https://lucumr.pocoo.org/2026/5/24/pi-oss/](https://lucumr.pocoo.org/2026/5/24/pi-oss/)

第一，AI 写的 issue 比没写更糟。现在很多 issue 是"5% 人写、95% AI 写"，里面的根因推测、最小复现、修复建议看起来都很专业，但经常是错的。维护者把 issue 交给 agent 去分析时，agent 会把这些错误诊断当成证据，顺着错的方向走下去。他们的 /is 命令里专门写了一句"不要相信 issue 里的分析，从代码和执行路径独立推导"，但作者说效果有限。他希望 issue 只写四件事：我执行了什么，我预期什么，实际发生了什么，原始报错或日志。拿不准的推测就明说是推测，或者放到评论里。  
第二，AI 写的代码会层层加防御。比如你告诉模型"这个损坏的 session 日志会让读取器崩溃"，它通常会加一个容错读取器，再加 fallback、迁移逻辑、调试输出和一堆测试。正确的修法往往是从源头保证坏数据写不进去，而不是到处兼容坏数据。模型只看到眼前这一处报错，看不到全局约束，维护者得一次次把讨论拉回这些约束上。  
第三，数量本身就是负担。作者统计了近 90 天的外部 issue 和 PR，共 3145 条，其中 2504 条因为提交者未获批准被自动关闭。最终被重新打开的约 17%，算上后来被代码修复的约 26%。被自动关闭的 714 个 PR 里只有 60 个最终合并，约 8%。有些垃圾内容是用户本地跑的 OpenClaw 实例，或某些 skill 自动提交的，用户自己都不知道。作者认为责任在放任 agent 去别人仓库乱提交的人，而不是 GitHub。  
第四，并行只用在适合的环节。他们没有做全自动的"无人工厂"，并行主要用来复现问题。具体做法是： /is 分析 issue；一个扩展在界面上显示当前会话对应的是哪个 issue； /wr 负责收尾，包括更新 changelog、写 issue 回复、只提交本会话改过的文件、加 closes # ，然后 push。这样可以同时开好几个窗口分别排查不同 issue，最后由人依次过一遍。  
第五，开源需要的是协作。AI 让本地绕过问题变得很便宜，于是大家不再去和上游沟通"这个问题应该在哪里修"，而是一个人加一个模型各自打补丁，结果是开源的力量更分散了。

## 非技术类分享

### 最分心的一年

<!-- 这是一个链接，标题为：https://alejandro-ao.com/blog/one-year-at-hugging-face/ -->

[https://alejandro-ao.com/blog/one-year-at-hugging-face/](https://alejandro-ao.com/blog/one-year-at-hugging-face/)

法国开发者<!-- 这是一个链接，标题为：亚历杭德罗·奥 -->
[亚历杭德罗·奥](https://alejandro-ao.com/)（Alejandro AO），是世界最大的大模型社区 Hugging Face 的布道师。

他做了很多视频，向初学者科普 AI 知识，都放在他的 <!-- 这是一个链接，标题为：Youtube 频道 -->
[Youtube 频道](https://www.youtube.com/@alejandro_ao)。

他的内容以实操为主，也会涉及一些原理，容易看懂。我很推荐，我的很多 AI 知识就来自这里。

本周，他发布了一篇<!-- 这是一个链接，标题为：https://alejandro-ao.com/blog/one-year-at-hugging-face/ -->
[年度回顾](https://alejandro-ao.com/blog/one-year-at-hugging-face/)，总结自己在 Hugging Face 的这一年。

引起我共鸣的下面这段话。

他说，2026年是他最分心的一年。"今年几乎不可能专注于一件事。同时进行多个项目，比以往任何时候都更容易。大多数时候，我手下有四到十个 Agent 同时推进三四个不同的项目。"

大家有没有同感？

AI 让你可以同时做几件事，越来越难专注于某一件事。

"我每天消耗数百万 Token，尽力做好不同的项目。即使如此，仍然有一些项目被我搁置了。"

他感到，这样是不对的。任何一个项目如果要做到优秀，都需要投入大量时间和心力打磨。分心的直接后果，就是看上去虽然成果不少，但因为时间要分给不同的项目，结果就是每个项目都浅尝辄止，做不深入。

"我们很容易忘记，即使有 AI 编写代码，打造一个可靠的产品也绝非易事。因此，我经常会启动一些看似唾手可得的"小"项目，但这却意味着我推迟了那些我真正想做的、更有意义的项目。而这些小项目最终耗费的时间比预期要多得多。"

AI 让人产生一种错觉，觉得只要稍微花一点点时间，构思一下提示词，就能拿到结果。于是，你就抵不住诱惑，只要脑子里蹦出的点子，都忍不住让 AI 去实现，从而将注意力从那些高优先级、急迫而重要的事情上移开。

更糟糕的是，那些你以为最多只需要一个小时的小项目，结果不断膨胀，吞噬了比预想多得多的时间。

正确的做法是，永远不要忘记，AI 可以让事情变得简单，但不会让时间变多。你每天的时间永远只有24个小时，并行的事情越多，就意味着每件事分到的时间就越少，就做不到把足够的时间花在最重要的事情上面。

你的目标不是去做很多事情，而是做成最重要的事情。

AI 越发达，每件事看上去越容易推进，就越需要我们抵制住诱惑。你要始终划分事件的优先级，筛选掉那些低优先级的事情，让工作范围更聚焦。始终把最多的时间和精力，放在最重要的事情上面。

亚历杭德罗·奥最后许愿，希望2027年不再那么分心，更专注于自己那一两个核心项目。

这也是我对自己的愿望，与其做加法（用 AI 做更多的事情），不如做减法（减少项目数量），借助 AI 把最重要的项目做得更大、更广、更深入。

### 黄仁勋事件的深层分析

<!-- 这是一个链接，标题为：https://stratechery.com/2026/obituaries/ -->

[https://stratechery.com/2026/obituaries/](https://stratechery.com/2026/obituaries/)

一位美国分析师对黄仁勋事件的长篇分析，写得非常深入，值得一读。

### 个人定制芯片

<!-- 这是一个链接，标题为：https://essenceia.github.io/projects/expresso/ -->

[https://essenceia.github.io/projects/expresso/](https://essenceia.github.io/projects/expresso/)

本文介绍，美国出现了一个网站 <!-- 这是一个链接，标题为：wafer.space -->
[wafer.space](https://wafer.space/)，可以接受个人的芯片订单，帮你生产出来（流片）。它的最小订购量是1000片，每片最低价格2美元。

### 周刊导航站

<!-- 这是一个链接，标题为：https://ruanyf.cjai.site/ -->

[https://ruanyf.cjai.site/](https://ruanyf.cjai.site/)

把阮一峰的周刊做成了可以检索的条目，这样想找信息的时候就比较方便了。

###
