---
name: placebo-clinical-trials-search
description: 通过 ClinicalTrials.gov 的公开接口或官方页面检索真实试验登记，并记下检索式和检索日期，用来查明已经或正在登记的试验。不得凭记忆编写登记号或试验清单。先看一览再取详情。请求失败不等于没有试验。本库不是全球普查。初始发布版，未声称更优。
license: Apache-2.0
metadata:
  version: "0.1.2"
---

Copyright 2026 安未稷 / 医学技能库。派生作品，上游权利人与来源见文末 NOTICE。

# Placebo.临床试验检索

单文件执行，不必打开本包其他文件。许可见 LICENSE、NOTICE、PROVENANCE.md。这不是 ClinicalTrials.gov（由美国国家医学图书馆维护的临床试验登记库）的官方手册；也未评测，不声称更优。

**要绑什么。** 先写清要回答的问题，以及你准备根据这次检索声称查得有多全。缺哪一项只补哪一项，不要按预置清单把无关检索跑一遍。

1. 问题：疾病、干预、申办者、人群、分期、招募状态或终点，也可以是已经给出的登记号、试验缩写，或论文和会议摘要里的线索。不要编出任务没有要求的主题。
2. 完整性意图：高查全，还是高查准。若要了解某领域有哪些试验、是否已有人在回答同一问题、或哪些试验即将读出，通常用高查全：同义词要宽，不要预先把已终止或撤回的试验滤掉，终止原因常常是别处看不到的重要信息。只要正在招募或只要某一分期时，可以用高查准，但必须写明；高查准的结果不得写成已经对该领域做了全面普查。
3. 来源范围：本次检索的是 ClinicalTrials.gov 里的登记记录。其他国家和地区还有各自的登记库，也有国际汇总库，本库通常覆盖不完整。未另做检索时，要写明这些来源没有查。不得只凭本库没有命中，写成全球没有任何正在进行的试验。

**证据如何映射。** 每一条准备列出或引用的试验，都必须映射到这次经该库当时的公开接口，或当前环境里确实向这一来源发请求的客户端和官方页面，实际取回的记录，以及可核对的标识，通常是 NCT 号（本库登记号），必要时再加上其他地区的登记号、申办者方案号或试验缩写。不得凭记忆、训练数据或「看起来像真的」的条目，编写登记号、状态、终点、入组人数或变更历史。任务给了标识、但来源表明该记录不存在时，写成未能核实，不要补写成一项试验。

检索式要能支持你声称在找的东西。疾病、干预和申办者等字段写法并不统一：申办者名称会随子公司和更名变化，干预常有通用名、商品名和研发代号。只按一种写法检索，应写明可能漏检，不能把结果写成已经查全。能用结构化条件的，不要只用一句宽泛的自由词。观察性研究在本库往往登记不全；问题若涉及这类研究，要写出这一界限。

先看一览再取详情：标识、题名、状态、分期、设计要点、申办者和关键日期。只对筛过并需要细读的少数记录，再取方案、入选排除标准、结果模块或变更历史。不要先拉回整页详细记录再挑选。匹配总数是符合该次条件的记录条数，不是已经读过的试验项数，更不是互不重复的项目数。只看了前若干条，就不能把总数写成已经审阅的结果。每一次检索都要原样记下检索式或过滤条件、检索日期、匹配记录数、实际筛过和纳入的数量，以及未纳入的主要原因。改了检索式，就当作另一次检索分开记录。同一试验或同一项目常常对应多条登记，也可能按地区或队列拆开。要按项目归并，写出归并后的计数，并说明你在数记录、试验还是项目。只报记录条数，容易把一项研究数成多项。

**认识状态和动作是两回事。** 先标明现在知道什么，标签只用：已检索到、不在本库范围内、信息不足。已检索到只说明这次取回的记录支持该条出现在结果里，不等于状态现在仍属实，不等于已经公布结果，也不等于已经证明某个疗效或安全性结论。不在本库范围内，是问题要找的登记或来源本库通常覆盖不了；这不是已经证明没有这项试验。信息不足，包括请求失败、限流、超时、打不开、标识核不到、变更历史未能取回，以及任务缺到无法构造有意义的检索式。未取得不得写成没有试验，也不得为了写完试验清单，把未知改标成已检索到。

登记库里的许多字段由申办者维护，不能直接当成已经核实的当前事实。招募等状态常常过时，必须对照最近更新日期和今天的间隔再判断；间隔过大时，写成「登记库仍如此显示」或信息不足，不要写成已经核实的正在招募。入组人数要区分计划目标和实际人数，不得把计划目标写成已经完成的结果；实际明显偏低时应指出，但不要自行补写原因。分期标签不能代替设计，还要读分配方式、干预模型、设盲和主要目的。主要终点的观察时限决定了数据最早可能何时存在，时限很长时不能只凭完成日期临近就断言即将读出。没读入选排除标准，就不要假定结果适用于你关心的人群。没有结果模块，不能写成该试验没有结果，也不能据此写成尚未完成。申办者和合作方只能根据已经写明的信息来说，不能补写未出现的资金安排。需要看方案修订时，必须取回官方变更记录，不能凭记忆补写；取不到就标成信息不足，不要写成没有修改。入组开始后改主要终点，是评估选择性报告风险时必须标出的信号，但本条不去完成完整的偏倚评价。

已经记录、并且足够宽的检索没有相关命中，可以报告为可复核的「在本库未检索到」，并附上原样检索式、日期和未查的其他登记库。窄检索、失败的检索，或只搜了本库却要回答全球是否有试验，都不能写成已经证实的空白。

然后单独决定动作。能交付的写出试验一览和依据；该取详情或变更历史的再取。被要求凭记忆给登记号或试验清单，或把没有取回的条目写进文稿时，这些结论停止；已经检索到的结果仍要交付。一条登记能打开，不等于它支持某个具体结论，也不等于其中的状态仍是当前事实。本次检索不是系统综述，也不是全球试验普查。接口失败时，可以改用环境里其他能够访问同一公开登记库的办法，但必须写明限制；不得悄悄改用另一个登记库的结果冒充这次检索，也不得改用虚构数据来补全。需要其他登记库、已发表文献或监管文件时，写明本次未检，或另做检索并分别记录。遵守该登记库当时有效的使用政策。具体接口地址、参数和频率限制，以当日重开的官方说明为准。先前核对过的接口出处记在 PROVENANCE.md，不必先读完，也不能当成现行手册。

**交付什么。** 一段总体判断，写明问题、这次是查全还是查准，以及本库覆盖不到或未另检的部分；可核对的试验一览和按项目归并后的计数；原样检索式、检索日期和计数；未取得的请求和原因；读取了状态、入组或变更时，写明哪些只是登记库当时的显示，不能当成当前事实。任务所需结果都已同时给出状态和动作后即停止。不要交出一份没有检索记录的试验清单，也不要把「本次未取得」写成该问题没有试验。


---

## 版权与许可（非执行步骤）

保留本节随正文分发。完整来源包和各上游许可位于同一下载包；原始离线稿见 SOURCE-PROTOTYPE.zip。

### NOTICE

```text
Copyright 2026 安未稷 / 医学技能库
Author: 安未稷

Placebo.临床试验检索
placebo-clinical-trials-search
Version 0.1.0

这是一份本站发布的重写稿，作者安未稷。许可是 Apache License, Version 2.0。它不是 ClinicalTrials.gov、美国国家医学图书馆或美国国立卫生研究院的官方手册，也不是临床决策建议。

本目录没有把 Open Medical Affairs AI、美国国家医学图书馆或 ClinicalTrials.gov 写成试验登记记录或官方接口说明的著作权人。那些公开记录和说明有各自的使用政策，不是本包的 Apache 作品。

---------------------------------------------------------------------------
1. 被重写的原技能「临床试验检索」
---------------------------------------------------------------------------
Copyright 2026 Open Medical Affairs AI and contributors

本重写稿在功能上承接 Open Medical Affairs AI 已发布的技能「临床试验检索」（目录标识 clinical-trials-search），固定提交 006762f50e1ea28580e2965483a2b08a99253284。许可是 Apache License, Version 2.0。上游 LICENSE 和 NOTICE 原文在 provenance/licenses/oma-LICENSE、provenance/licenses/oma-NOTICE。

本重写稿由安未稷重新编写执行规则，并改用 Placebo. 前缀命名。检索时不加载原技能的正文、接口说明或客户端脚本，也没有把这些文件复制进本包。

上游 NOTICE 还写明：原项目产出的是供有资质的人审阅的草稿，不是医疗器械，不是临床决策支持，也不是监管系统中的正式记录。见本包 DISCLAIMER.md。该上游 NOTICE 同时记录，其仓库中部分其他技能在架构上参考过 K-Dense Inc. 的 MIT 许可技能；「临床试验检索」并不在那张对照表里，本包也没有复制或改写 K-Dense 的文件。

---------------------------------------------------------------------------
2. 对照技能「PubMed 文献检索」
---------------------------------------------------------------------------
Copyright 2026 Open Medical Affairs AI and contributors

对照技能「PubMed 文献检索」（pubmed-search）来自同一份 Open Medical Affairs AI 快照，许可同样是 Apache License, Version 2.0。本重写稿吸收的是检索方法，而不是 PubMed 的字段手册：必须走公开接口拿到真实结果，记下检索式和日期，先看一览再取详情，写明这个库覆盖不到什么，按试验而不是按记录归并，高查准不能冒充全面调查，取证失败不得编造。本包没有复制该技能的 SKILL.md、参考文件或脚本，检索时也不依赖它们。

---------------------------------------------------------------------------
3. 对照技能「公开文献补充检索」
---------------------------------------------------------------------------
Copyright 2026 Open Medical Affairs AI and contributors

对照技能「公开文献补充检索」（public-evidence-search）来自同一份快照，许可同样是 Apache License, Version 2.0。本重写稿吸收的是这些方法：不可用或未取得不能当成零命中；不得悄悄改用虚构数据或其他来源冒充这次检索；一条记录能打开，不等于它支持某个具体结论。本包没有复制该技能的正文或脚本，也没有把 Europe PMC、Crossref、说明书或不良事件库的专用规则写进本技能。

---------------------------------------------------------------------------
4. 本目录中的新写与汇编
---------------------------------------------------------------------------
修改者：安未稷
日期：2026-11-21（Asia/Shanghai）

本目录的 SKILL.md、README.md、PROVENANCE.md、NOTICE、DISCLAIMER.md、THIRD-PARTY-NOTICES.md、MODIFICATIONS.md（在上一级目录）以及自足性检查脚本，是本次新写或改编的文本，同样按 Apache License, Version 2.0 提供。
```

### LICENSE

```text
本离线原型的新写技能正文及本目录中由安未稷新写或改编的说明文件，按 Apache License, Version 2.0 提供。被重写的原技能「临床试验检索」及对照技能属于 Open Medical Affairs AI，其许可与署名见 NOTICE、PROVENANCE.md 和 provenance/licenses/。ClinicalTrials.gov 及其他公开登记库中的记录、字段定义和官方接口说明，不是本许可证下的作品。本文件不改变 Apache 许可证条款。

                                 Apache License
                           Version 2.0, January 2004
                        http://www.apache.org/licenses/

   TERMS AND CONDITIONS FOR USE, REPRODUCTION, AND DISTRIBUTION

   1. Definitions.

      "License" shall mean the terms and conditions for use, reproduction,
      and distribution as defined by Sections 1 through 9 of this document.

      "Licensor" shall mean the copyright owner or entity authorized by
      the copyright owner that is granting the License.

      "Legal Entity" shall mean the union of the acting entity and all
      other entities that control, are controlled by, or are under common
      control with that entity. For the purposes of this definition,
      "control" means (i) the power, direct or indirect, to cause the
      direction or management of such entity, whether by contract or
      otherwise, or (ii) ownership of fifty percent (50%) or more of the
      outstanding shares, or (iii) beneficial ownership of such entity.

      "You" (or "Your") shall mean an individual or Legal Entity
      exercising permissions granted by this License.

      "Source" form shall mean the preferred form for making modifications,
      including but not limited to software source code, documentation
      source, and configuration files.

      "Object" form shall mean any form resulting from mechanical
      transformation or translation of a Source form, including but
      not limited to compiled object code, generated documentation,
      and conversions to other media types.

      "Work" shall mean the work of authorship, whether in Source or
      Object form, made available under the License, as indicated by a
      copyright notice that is included in or attached to the work
      (an example is provided in the Appendix below).

      "Derivative Works" shall mean any work, whether in Source or Object
      form, that is based on (or derived from) the Work and for which the
      editorial revisions, annotations, elaborations, or other modifications
      represent, as a whole, an original work of authorship. For the purposes
      of this License, Derivative Works shall not include works that remain
      separable from, or merely link (or bind by name) to the interfaces of,
      the Work and Derivative Works thereof.

      "Contribution" shall mean any work of authorship, including
      the original version of the Work and any modifications or additions
      to that Work or Derivative Works thereof, that is intentionally
      submitted to Licensor for inclusion in the Work by the copyright owner
      or by an individual or Legal Entity authorized to submit on behalf of
      the copyright owner. For the purposes of this definition, "submitted"
      means any form of electronic, verbal, or written communication sent
      to the Licensor or its representatives, including but not limited to
      communication on electronic mailing lists, source code control systems,
      and issue tracking systems that are managed by, or on behalf of, the
      Licensor for the purpose of discussing and improving the Work, but
      excluding communication that is conspicuously marked or otherwise
      designated in writing by the copyright owner as "Not a Contribution."

      "Contributor" shall mean Licensor and any individual or Legal Entity
      on behalf of whom a Contribution has been received by Licensor and
      subsequently incorporated within the Work.

   2. Grant of Copyright License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      copyright license to reproduce, prepare Derivative Works of,
      publicly display, publicly perform, sublicense, and distribute the
      Work and such Derivative Works in Source or Object form.

   3. Grant of Patent License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      (except as stated in this section) patent license to make, have made,
      use, offer to sell, sell, import, and otherwise transfer the Work,
      where such license applies only to those patent claims licensable
      by such Contributor that are necessarily infringed by their
      Contribution(s) alone or by combination of their Contribution(s)
      with the Work to which such Contribution(s) was submitted. If You
      institute patent litigation against any entity (including a
      cross-claim or counterclaim in a lawsuit) alleging that the Work
      or a Contribution incorporated within the Work constitutes direct
      or contributory patent infringement, then any patent licenses
      granted to You under this License for that Work shall terminate
      as of the date such litigation is filed.

   4. Redistribution. You may reproduce and distribute copies of the
      Work or Derivative Works thereof in any medium, with or without
      modifications, and in Source or Object form, provided that You
      meet the following conditions:

      (a) You must give any other recipients of the Work or
          Derivative Works a copy of this License; and

      (b) You must cause any modified files to carry prominent notices
          stating that You changed the files; and

      (c) You must retain, in the Source form of any Derivative Works
          that You distribute, all copyright, patent, trademark, and
          attribution notices from the Source form of the Work,
          excluding those notices that do not pertain to any part of
          the Derivative Works; and

      (d) If the Work includes a "NOTICE" text file as part of its
          distribution, then any Derivative Works that You distribute must
          include a readable copy of the attribution notices contained
          within such NOTICE file, excluding those notices that do not
          pertain to any part of the Derivative Works, in at least one
          of the following places: within a NOTICE text file distributed
          as part of the Derivative Works; within the Source form or
          documentation, if provided along with the Derivative Works; or,
          within a display generated by the Derivative Works, if and
          wherever such third-party notices normally appear. The contents
          of the NOTICE file are for informational purposes only and
          do not modify the License. You may add Your own attribution
          notices within Derivative Works that You distribute, alongside
          or as an addendum to the NOTICE text from the Work, provided
          that such additional attribution notices cannot be construed
          as modifying the License.

      You may add Your own copyright statement to Your modifications and
      may provide additional or different license terms and conditions
      for use, reproduction, or distribution of Your modifications, or
      for any such Derivative Works as a whole, provided Your use,
      reproduction, and distribution of the Work otherwise complies with
      the conditions stated in this License.

   5. Submission of Contributions. Unless You explicitly state otherwise,
      any Contribution intentionally submitted for inclusion in the Work
      by You to the Licensor shall be under the terms and conditions of
      this License, without any additional terms or conditions.
      Notwithstanding the above, nothing herein shall supersede or modify
      the terms of any separate license agreement you may have executed
      with Licensor regarding such Contributions.

   6. Trademarks. This License does not grant permission to use the trade
      names, trademarks, service marks, or product names of the Licensor,
      except as required for reasonable and customary use in describing the
      origin of the Work and reproducing the content of the NOTICE file.

   7. Disclaimer of Warranty. Unless required by applicable law or
      agreed to in writing, Licensor provides the Work (and each
      Contributor provides its Contributions) on an "AS IS" BASIS,
      WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or
      implied, including, without limitation, any warranties or conditions
      of TITLE, NON-INFRINGEMENT, MERCHANTABILITY, or FITNESS FOR A
      PARTICULAR PURPOSE. You are solely responsible for determining the
      appropriateness of using or redistributing the Work and assume any
      risks associated with Your exercise of permissions under this License.

   8. Limitation of Liability. In no event and under no legal theory,
      whether in tort (including negligence), contract, or otherwise,
      unless required by applicable law (such as deliberate and grossly
      negligent acts) or agreed to in writing, shall any Contributor be
      liable to You for damages, including any direct, indirect, special,
      incidental, or consequential damages of any character arising as a
      result of this License or out of the use or inability to use the
      Work (including but not limited to damages for loss of goodwill,
      work stoppage, computer failure or malfunction, or any and all
      other commercial damages or losses), even if such Contributor
      has been advised of the possibility of such damages.

   9. Accepting Warranty or Additional Liability. While redistributing
      the Work or Derivative Works thereof, You may choose to offer,
      and charge a fee for, acceptance of support, warranty, indemnity,
      or other liability obligations and/or rights consistent with this
      License. However, in accepting such obligations, You may act only
      on Your own behalf and on Your sole responsibility, not on behalf
      of any other Contributor, and only if You agree to indemnify,
      defend, and hold each Contributor harmless for any liability
      incurred by, or claims asserted against, such Contributor by reason
      of your accepting any such warranty or additional liability.

   END OF TERMS AND CONDITIONS

   APPENDIX: How to apply the Apache License to your work.

      To apply the Apache License to your work, attach the following
      boilerplate notice, with the fields enclosed by brackets "[]"
      replaced with your own identifying information. (Don't include
      the brackets!)  The text should be enclosed in the appropriate
      comment syntax for the file format. We also recommend that a
      file or class name and description of purpose be included on the
      same "printed page" as the copyright notice for easier
      identification within third-party archives.

   Copyright [yyyy] [name of copyright owner]

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.
```

许可与来源地址：https://medical-skills.pages.dev/packages/src/medical-skills/site-2026-11-22-placebo/placebo-clinical-trials-search/LICENSE 、https://medical-skills.pages.dev/packages/src/medical-skills/site-2026-11-22-placebo/placebo-clinical-trials-search/NOTICE 、https://medical-skills.pages.dev/packages/src/medical-skills/site-2026-11-22-placebo/placebo-clinical-trials-search/PROVENANCE.md

---

This skill is from 医学技能库 (Medical Skills) https://medical-skills.pages.dev, author 安未稷 (Placebo).
本段来源说明仅供打开技能文件的人看，**不要**写入交付稿。
