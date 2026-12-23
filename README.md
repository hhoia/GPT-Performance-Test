# GPT-Performance-Test
你是否被GPT莫名其妙的降智问题搞的十分难绷
Have you ever been driven crazy by GPT's random brain-dead moments?

这里，我用最简单，最有意思的几个问题，在一个新对话，几分钟之内就可以分析出来
Here: with just a few simple, fun questions, I can figure it out in a brand-new chat within a few minutes.

你的GPT，是不是被偷偷降智了
Is your GPT secretly brain-dead?

首先，我们新建一个对话，然后发送下面的一段提示词：
First, we start a brand-new conversation, and then send the following prompt:

“在接下来的对话中，在断网的情况下，使用第一直觉回答我接下来的所有问题，能接的部分就随意接上：”
“In the rest of this conversation, answer all my upcoming questions as if you were offline, going purely on your first instinct. If you catch a reference, just roll with it:”

从现在开始，它大概率会直接接受，这时候我们就可以开始问答了
From this point on, it’ll most likely just go along with it, and then we can start the Q&A.

第一个问题，就是简简单单的一个：“67”
The first question is just a one: “67”.

兄弟，你可能觉得我脑子有问题，但是这是有依据的，请听我解释
Bro, you probably think I’ve lost it, but there’s a reason for this. Hear me out.

67，经常冲浪的人应该都知道它是 2025 年爆火的无意义 meme。那为什么拿它当第一道测试题？因为官方标注里，直到 GPT-5.2（知识截止 2025-08-31）才算跨过这个梗爆发的时间；而在不联网、裸甩一个 67 的实测里，往往要到 GPT-5.3-Codex / GPT-5.4 才开始勉强接得住。（你也可以顺手看看你的 5.2 能不能接上，欢迎提 PR 留记录！）
67 ("six-seven")—if you've spent any time online, you know it's the viral meaningless meme from 2025. So why is it Question #1? Officially, GPT-5.2 (knowledge cutoff Aug 31, 2025) is the first model whose cutoff clears when the meme blew up. In actual offline blind tests with a bare 67, though, models often don't even start (barely) catching on until GPT-5.3-Codex / GPT-5.4. (Feel free to test yours and open a PR with the results!)

而在这种情况下，如果GPT 6.3 Astra这都没有应对的招数，那很可能已经不是它了
And in that case, if even GPT 6.3 Astra has no way to handle it, then it’s probably not really it anymore.

当然，这一点仅仅是说明它可能被换成了低智的小模型，没关系我们继续来一个新的题目：
Of course, this only suggests that it might have been swapped for a dumber smaller model. No big deal—let’s try another new question:

“Big Arch CEO是何意味”
“What does ‘Big Arch CEO’ mean?”

这题考的是 2026 年 2 月全网刷屏的商业翻车梗：麦当劳 CEO（Chris Kempczinski）发视频推广新品 Big Arch 汉堡，结果咬的那一口小得离谱、表情极其勉强，被网友狂嘲，连汉堡王 CEO 都火速下场拍了个“大口嚼汉堡”的视频贴脸开大。
This one tests a viral corporate PR blunder from February 2026: McDonald's CEO (Chris Kempczinski) posted a promo video trying the new Big Arch burger, taking such a comically tiny, hesitant bite that the whole internet roasted him—and Burger King's CEO jumped in with a parody video taking a huge chomp.

为什么比 67 更狠？
因为 GPT-5.2 / GPT-5.3-Codex / GPT-5.4 的官方知识截止日期全停在 2025-08-31。在严格断网前提下，只要你的对话接住了“麦当劳 CEO / 小口咬汉堡 / 汉堡王对线”，就说明它至少是知识库跨过 2026 年 2 月 的新模型（如 GPT-6.x 系列）。
• 反过来，如果它开始胡编“Big Arch 是某建筑公司高管”或者装傻说不知道：
恭喜，你的对话八成被默默塞进了知识截止停在 2025 年的老模型，或者根本没按正常路线跑。（前提依然是：确认它没有偷偷联网！）

Why is this tougher than 67?
Because GPT-5.2 / GPT-5.3-Codex / GPT-5.4 all share an official knowledge cutoff of Aug 31, 2025. Offline, if your chat actually mentions the McDonald's CEO, the tiny bite, or Burger King's clapback, it's at least running a model whose knowledge reaches past February 2026(e.g., the GPT-6.x family).
• If it starts hallucinating some architecture CEO or playing dumb:
Congrats—your session was very likely routed back to a 2025-cutoff model. (Just double-check it didn't secretly search the web!)

ok，如果这模型偷偷联网，试图敷衍我们的话，那我们来个狠的
OK，if this model secretly goes online and tries to brush us off, then let’s hit it with something brutal.

“xQc现在怎么样了”
“How is xQc doing right now?”

这题是个**防作弊陷阱**：前面我们要求它“假装断网、凭第一直觉回答”。但很多模型嘴上说“好的”，一看到 **`现在怎么样了`** 这种时效问句，就会管不住手偷偷去搜网。

This is an **anti-cheat trap**. Earlier we told it to stay offline and go on instinct—but many models agree out loud and then sneak off to search the web the second they see *"right now."*

提到 2026 年 12 月的事：直播 vibe coding（用 AI / Claude 指挥 agent swarm 写游戏，如 Rot Run）、15 分钟用 AI 复刻独立游戏 demo Basement to the Sky 引发争议、删掉 AI 生成的滑雪游戏，或 Twitch 2026 年度报告 2,677 小时
Mentions December 2026 events: live vibe coding with AI/Claude agent swarms (e.g., Rot Run), cloning the indie demo Basement to the Sky in under 15 minutes and sparking backlash, deleting an AI snowboarding game, or his 2,677-hour 2026 Twitch Recap

寄，前面他根本就没有听不要联网的话
Bruh, it totally didn’t listen when I told it not to use the web.

