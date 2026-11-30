# 试吃活动数据平台

**李一丹 · 独立项目负责人 · 2026 年 11 月**

一场试吃结束后，品牌知道发出了多少份样品，却很难从派发数判断顾客为什么犹豫。零售方还要决定，下次把同样一批样品安排在哪家门店、哪个时段。我提出把试吃机器人交互中产生的语音和图像用于活动复盘，让双方能从一个经营问题查到支持决策的顾客原话。

[体验交互原型](https://sampling-studio-portfolio.exact-orbit-1279.chatgpt.site/) ｜ [观看 58 秒项目短片](https://ydliew25-lang.github.io/assets/sampling/sampling_case_film.mp4) ｜ [返回作品集](../../README.md)

## 从一次甜度分歧看产品怎么工作

在一场黑芝麻酥**仿真试吃**中，12 拨顾客里有 3 拨提到“偏甜”。点开对应记录，其中同一拨的两位顾客分别说“我觉得正好”和“我觉得偏甜，比她觉得的甜”。按到访拨次统计，这两人只算一拨。逐句记录则保留两种判断。如果只看汇总数字，品牌很容易把意见分歧读成整拨顾客都想要更低甜度。

基于这份样本，我给出的下一步是保留原配方，在下一场增加一款低甜小样。品牌可以让同一位参与者比较两种甜度，再记录选择和理由。[查看黑芝麻酥甜度专题](https://sampling-studio-portfolio.exact-orbit-1279.chatgpt.site/#page=feedback&store=s1&topic=%E7%94%9C%E5%BA%A6%E9%80%82%E5%AE%9C%E5%BA%A6)

## 我怎样验证构想

调研品牌、零售方和平台在试吃活动中的分工后，我向实习导师提出一个商业假设。如果将交互记录整理成可回查的商品反馈和活动复盘，就可能给机器人业务增加一项服务收入。我先用两款商品做仿真验证。开口松子与黑芝麻酥各有 3 份模拟日志，共 6 份。

我分别设计了逐句标注、反馈分析和质量评测三套规则，用 ChatGPT 在开口松子日志上执行，逐条对照原话、修订口径，再换黑芝麻酥检查规则能否复用。标注与分析体系迭代至 V0.5。每条分析建议保留样本量、统计单位和对应原话，便于复核。

[![从商业问题、仿真数据和评测，到产品交付与下一轮实验的研究工作流](https://ydliew25-lang.github.io/assets/sampling/sampling_research_workflow.png)](https://ydliew25-lang.github.io/assets/sampling/sampling_research_workflow.png)

## 三种角色各自拿它做什么

| 使用者 | 在平台上完成的任务 |
| --- | --- |
| 品牌方 | 从甜度、包装等专题查看顾客具体说了什么，决定下一次打样或试吃要验证哪个问题。 |
| 零售方 | 按门店和活动时段查看参与情况，判断下一场该如何排期、哪一时段需要准备更多样品。 |
| 内部审核人员 | 从汇总结论定位到逐句标注，复核原话和统计口径。 |

我定义这三类工作台的交互、统计与审核规则，借助 AI 完成前端开发，把汇总指标接到逐句记录，并在主版本后端为活动配置和审核记录建立持久化数据表。公开原型使用仿真记录，可切换角色、门店，并从反馈结论一路查到原话。

## 下一步怎样检验

技术上，我与研发、实习导师讨论后，决定先在门店外录制一小段我自己的音视频。第一步给转写和画面加上时间戳，逐句核对一句话能否找到相应的画面。商业上，我计划拿模拟报告与商业化同事访谈，核实哪项决策值得付费、谁负责预算、现有替代方案是什么。真实场景的效果和购买意愿仍待验证。

**公开的方法文档**　[逐句标注](https://github.com/ydliew25-lang/skill-gpt/blob/main/skills/annotate-product-sampling/SKILL.md) · [品牌反馈分析](https://github.com/ydliew25-lang/skill-gpt/blob/main/skills/analyze-sampling-feedback/SKILL.md) · [标注评测](https://github.com/ydliew25-lang/skill-gpt/blob/main/skills/audit-sampling-annotations/SKILL.md) · [看板搭建](https://github.com/ydliew25-lang/skill-gpt/blob/main/skills/build-sampling-dashboard/SKILL.md)
