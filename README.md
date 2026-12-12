# paper-story-skills

两个论文写作 Skill：先为整篇论文定故事，再写标题、摘要和引言开头。适合用 AI 辅助写经管、公共管理论文的人。

AI 起草的论文常把摘要写成一串数字和稳健性检验，读起来像审计报告，编辑和审稿人读完一分钟也看不出头条。这两个 Skill 先借一个读者已经认识的"壳"（理论或事件），讲清楚"大家以为什么，但是我们发现了什么"，再据此写钩子区。检验工作留在后台，用来给主张定上限。

| Skill | 什么时候用 | 产出 |
| --- | --- | --- |
| `paper-story-card` | 动笔前、结果出来后不知道怎么讲、要重构主线，或成稿后核对正文是否兑现 | `STORY_CARD.md`：壳、默认预期、"但是"、一句话创新、证据链、主张上限 |
| `paper-hook-zone` | 写或改标题、摘要、Highlights 或 Evidence for Practice、引言首段和贡献段、图 1 图注、投稿信 | 成稿，加一张承诺—兑现表 |

体例：中文以《管理世界》为锚，附《公共管理学报》《中国工业经济》的差别；英文以 *Public Administration Review* 为锚，附 JPAM、JPART 的差别。

## 安装

```bash
npx -y skills add dangkhoa2508518-a11y/paper-story-skills -g --all
```

一条命令装好两个 Skill。

## 使用

先定故事：

> 使用 $paper-story-card 根据我的研究结果和目标期刊，为整篇论文定故事并生成故事卡。

再写钩子区：

> 使用 $paper-hook-zone 按故事卡为我的论文写标题、摘要和引言开头，并做承诺兑现检查。

在 Claude Code 里也可以输入 `/paper-story-card`、`/paper-hook-zone`，或者直接说"帮我定这篇论文的故事""改一下摘要"。主线还没定就要写摘要时，`paper-hook-zone` 会先让你补故事卡。

## 运行依赖

- 支持 Agent Skills 的客户端，例如 Claude Code、Codex；
- 没有脚本，不需要联网。

## 理论来源

- Swales（1990）的 CARS 引言结构；
- Olson（2015）的 ABT 叙事结构（And, But, Therefore）；
- Davis（1971）在 "That's Interesting!" 中对有趣理论的界定；
- Alvesson 和 Sandberg（2011）对"找空白"和"问题化"的区分；
- Locke 和 Golden-Biddle（1997）对文献构造方式的分析；
- Gopen 和 Swan（1990）关于读者期待的写作原则。

各 Skill 的 `references/` 写明了这些理论分别用在哪一步。

## 内容说明

仓库只包含运行两个 Skill 所需的文件，本地评测样本、预期答案和运行记录没有公开。体例档案中的范文观察只概述已发表论文的写作结构，不含原文。
