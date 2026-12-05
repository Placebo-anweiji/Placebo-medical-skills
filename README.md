# 医学技能库 · 本站原创技能

Medical Skills — original skills by 安未稷 (Placebo)

这是 [医学技能库（Medical Skills）](https://medical-skills.pages.dev) 里、由安未稷（Placebo）署名的本站原创技能仓库。站点目录里还收录了其他来源的技能，那些内容不在这个仓库里。

日常使用请走网站：<https://medical-skills.pages.dev>。如果你想改这些技能、提出问题，或补一版更清楚的写法，欢迎在本仓库 fork、开 issue 和提 pull request。

This repository holds the original skills authored by 安未稷 (Placebo) for 医学技能库 (Medical Skills). It is not the full site catalog. For everyday use, please go to the website; this repository is for people who want to suggest or contribute changes.

## 现在收录的技能

目前有 8 条。版本以各目录中 `SKILL.md` 的 `metadata.version` 为准。

| 技能 | 目录 id | 版本 | 它做什么 | 站点页面 |
| --- | --- | --- | --- | --- |
| Placebo.PubMed 文献检索 | `placebo-pubmed-search` | 0.1.2 | 通过 NCBI 公开接口检索真实文献，记下检索式和日期，不凭记忆编写参考文献。 | [页面](https://medical-skills.pages.dev/skills/placebo-pubmed-search) |
| Placebo.临床试验检索 | `placebo-clinical-trials-search` | 0.1.2 | 通过 ClinicalTrials.gov 的公开接口或官方页面检索真实试验登记，先看一览再取详情。 | [页面](https://medical-skills.pages.dev/skills/placebo-clinical-trials-search) |
| Placebo.药品注册要求检索 | `placebo-china-drug-registration` | 0.1.2 | 为中国境内药品注册任务核对产品类型、申报分类、阶段和办理机关，先查文件是否修订、废止或设置过渡。 | [页面](https://medical-skills.pages.dev/skills/placebo-china-drug-registration) |
| Placebo.药物警戒要求检索 | `placebo-china-pharmacovigilance` | 0.1.2 | 核对药品上市许可持有人在中国的药物警戒义务，先读具体公告及其全部附件，再对照规范和报告办法。 | [页面](https://medical-skills.pages.dev/skills/placebo-china-pharmacovigilance) |
| Placebo.安全信号研究设计 | `placebo-safety-signal-study-design` | 0.1.2 | 设计药品安全信号的检测、验证和后续风险量化方案；没有相应数据时，不编造发生率。 | [页面](https://medical-skills.pages.dev/skills/placebo-safety-signal-study-design) |
| Placebo.不良反应病例叙事 | `placebo-china-icsr-narrative` | 0.1.2 | 根据已经提供的中国个例材料，整理事实、相对时间和有界限的叙述，不编造临床细节。 | [页面](https://medical-skills.pages.dev/skills/placebo-china-icsr-narrative) |
| Placebo.医学证据与引用审查 | `placebo-medical-evidence-citation-review` | 0.3.2 | 把医学文稿拆成待核的声称或字段，判定支持、矛盾或信息不足，再单独决定是否须收窄或修订。 | [页面](https://medical-skills.pages.dev/skills/placebo-medical-evidence-citation-review) |
| Placebo.医学速览 | `placebo-medical-quick-view` | 0.4.1 | 对外部公司产品的公开获批、申报或自媒体传播主张做第一眼核对：先从材料里抽出主张，再对照说明书和关键试验等更硬的来源。 | [页面](https://medical-skills.pages.dev/skills/placebo-medical-quick-view) |

这些技能的目的，是让助手在查文献、对法规或整理稿件时有可核对的步骤和界限。它们产出的是供有资质的人审阅的草稿，不能代替专业判断，本仓库也不声称某条技能已经比其他做法更好。

## 许可和署名

本仓库的许可是 [Apache License 2.0](LICENSE)，版权署名为「Copyright 2026 安未稷 / 医学技能库」。作者是安未稷（Placebo）。

其中多数技能是在已公开、同样采用 Apache-2.0 的作品之上重写或吸收了检索与写作方法，并不是从零开始的单一权利作品。详细署名见根目录的 [NOTICE](NOTICE)，以及各技能目录里的 `NOTICE`。官方数据、法规和登记记录本身不是本仓库的 Apache 作品。

## 怎么用

把对应技能目录交给你使用的助手，只加载该目录下的 `SKILL.md`。目前只有医学速览带了模板，需要时可以套用同目录的 `templates/`。要查网上的新资料时，仍然需要能访问相应的官方来源。

技能正文里有一行来源说明，是给打开文件的人看的，不要把它写进交给别人的稿子里，也不要改成要求助手必须把这行写进交付稿。

## 如何参与

请看 [CONTRIBUTING.md](CONTRIBUTING.md)。维护者会审阅后再合并，不会自动合并。涉及用法和证据要求的改动，尤其需要把关。参与时请遵守 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)。如果你发现技能里有明显错误，可能让助手编造出处或给出危险建议，请看 [SECURITY.md](SECURITY.md)。
