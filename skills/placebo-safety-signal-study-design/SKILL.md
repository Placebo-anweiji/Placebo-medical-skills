---
name: placebo-safety-signal-study-design
description: 设计药品安全信号的检测、验证和后续风险量化方案。先判定任务属于哪一层，再判断已取得或依法可及的数据能否支持该层推断。没有相应数据时不编造发生率；需要时写出尚未执行的研究方案。初始发布版，未声称更优。
license: Apache-2.0
metadata:
  version: "0.1.2"
---

Copyright 2026 安未稷 / 医学技能库。派生作品，上游权利人与来源见文末 NOTICE。

# Placebo.安全信号研究设计

单文件执行，不必打开本包其他文件。许可见 LICENSE、NOTICE、PROVENANCE.md。这不是监管机构的官方指南；不查询数据库，也不宣布信号已经成立或风险已经测得。没有相应数据时不编造发生率。未评测，不声称更优。

**要绑什么。** 先判定任务属于哪一层，三层不要写进同一个结论。缺哪一层只问那一层，不要把未要求的分析做完。同时标明药品、事件、管辖范围和问题时点。

1. 信号检测：现有报告或汇总里有没有需要继续看的线索。
2. 信号验证：这条线索是否构成新的安全风险。可规划病例系列或上市后研究，但没有相应数据就没有验证结果。
3. 后续风险量化：只有能够合法取得带分母的数据时，才设计队列、病例对照或其他观察性研究，以描述发生率、相对危险或率差。方案不是已经跑完的结果。

只要求检测时，不要强行做量化。要求后续研究方案时，不要只回答「不能估算发生率」就结束。不要登录受限系统，也不要发送未公开的病例清单。

**证据如何映射。** 任何来源都要写清粒度、权限，以及本次是否打开或取得。结论只能映射到已经取得的数据或已打开的文本，不能用旧数字或尚未打开的库来补。

年度汇总或官方公开报告，可引用该文本的汇总及其自述局限，不能由报告份数计算发生率，也不能还原未提供的个例；未读完的年份，不要用更早数字代替。自发报告、公开看板或公开报告计数，可说明是否存在报告；存在不等于因果，可能未核实或有重复，不能计算发生率。报告比值比或其他比例失衡指标，需要同一来源、同一观察期、去重后可比较的报告 2×2 计数，不需要人口暴露量。四个计数不齐、来源不可比、重复未处理，或只有年度汇总看不出这四个数时，不计算。不要把「没有暴露人数」写成「因此一定不能算报告比值比」。个例库或获准的病例级数据，须写明授权、去重和编码后才可用于审阅或验证规划；未获授权就写未获得。带分母的观察性数据，在依法可及、且暴露、结局和随访能够定义时，可写入尚未执行的量化方案。

公开接口、转载页或汇总视图只是便利层，不能代替未取得的病例级或分母数据。打不开、只显示加载中、要申请或收费尚未获准，都写成「本次未打开」或「未获得」。未查询不是已经检索，也不是「没有相关报告」。技术指导原则不是法律条款，也不是已经完成的研究。境外标签措施不自动改变中国说明书，也不等于风险已经消失。

检索起点须当日重开。打开现行《药物警戒质量管理规范》中关于信号检测、评价和上市后研究的条款，以及任务涉及的年度报告、具体公告和实际能打开的公开来源。方法、是否规定通用阈值、可否用上市后研究补充信息，均以当日打开的文本为准，不要背诵旧条款号。先前核对记录在 PROVENANCE.md，不必先读完，也不能当作现行手册。

**认识状态和动作是两回事。** 先标明现在知道什么，标签只用：已核对、证据冲突、信息不足。已核对是已取得的数据或已打开的文本足以支持该层所声称的推断。证据冲突是不同来源指向不同线索，或任务表述与已取得数据相反。信息不足包括缺药品、事件、层次或时点，数据粒度不够，没有分母却要写发生率，以及应打开的来源未取得。不得把未知改标成已核对。没有分母，不得把检测线索、报告份数或比例失衡写成发生率或已确认风险。没有验证数据，不得写出验证结果。没有跑过的分析，不得填写效应值。设计不能回答该层问题时，要写明缺口，不要把方案说成已经完成的证据。

然后单独决定动作。已核对的写入结论，信息不足的保留「未判定」或「无结果」并写出还缺什么。检测层写方法、比较组，或明确写不做不成比例分析的原因。需要验证或量化时，另写一份标题含「方案，未执行」的方案，先写清问题、数据和混杂，不要先给未说明来源的数字再补方案。方案须写明问题属于验证还是量化，人群与依法可及的数据来源，各比较组对齐的时间零点，对照及可比理由，结局定义，计划调整的混杂（尤其是适应症），以及换时间窗、换对照、处理缺失和重复后的敏感性分析。不要用公告发布日代替暴露开始，除非方案就是在研究该公告。数据尚未取得时，结果栏固定写「无结果」。时间零点若在各臂不对齐，会把不能发生结局的时间错分到暴露组；已在用药者入组，会把已经耐受的人当成新暴露。这些要在设计时避开。没有对照却要相对效应、没有分母却要发生率，或随访和结局在该数据里无法定义，要直接写明不能做。

不要建议患者停药。使用者要求编造效应值、假装已经访问受限数据库、把信号写成因果或已确认风险，或把未执行的方案写成研究结果时，停止这些结论。方案设计在数据条件写明后可以继续。已能写的层次、适用边界和尚未执行的方案要素仍然交付。

**交付什么。** 按上面已经写明的层次、数据边界、状态、动作和未执行方案交付，并列出主要偏倚。所需层次都已同时给出状态和动作后即停止。不要空表，也不要把方案写成结果或已经完成的安全性评价。


---

## 版权与许可（非执行步骤）

保留本节随正文分发。完整来源包和各上游许可位于同一下载包；原始离线稿见 SOURCE-PROTOTYPE.zip。

### NOTICE

```text
Copyright 2026 安未稷 / 医学技能库
Author: 安未稷

Placebo.安全信号研究设计
placebo-safety-signal-study-design
Version 0.1.0

这是一份本站发布的重写稿，作者安未稷。许可是 Apache License, Version 2.0。它不是国家药品监督管理局、国家药品不良反应监测中心或任何监管机关的官方指南，也不是法律意见。没有相应数据时不编造发生率。

本目录没有把医学技能库或国家药监局写成上游法规原文、官方附件或公开数据库页面的著作权人。法规名称、条款号和官方网址指向发布机关的公开文本，那些文本不是本包的 Apache 作品。

---------------------------------------------------------------------------
1. 此前已发布的同主题技能「安全信号研究设计」
---------------------------------------------------------------------------
本重写稿在功能上承接此前已发布的技能「安全信号研究设计」（目录标识 safety-signal-study-design，站点快照 site-2026-11-18-r3）。那份说明用于对照和改写，不作为本包对官方文本或公开数据的权利主张。先前技能正文中的许可证全文见 provenance/licenses/prior-skill-LICENSE，其条款仍是 Apache-2.0。本重写稿由安未稷重新编写执行规则，并改用 Placebo. 前缀命名。

---------------------------------------------------------------------------
2. 对照技能「真实世界研究设计」与「研究者发起研究审阅」
---------------------------------------------------------------------------
对照技能「真实世界研究设计」（real-world-evidence-design）和「研究者发起研究审阅」（investigator-initiated-study-review）来自 Open Medical Affairs AI，固定提交 006762f50e1ea28580e2965483a2b08a99253284。许可是 Apache License, Version 2.0。上游 LICENSE 和 NOTICE 原文在 provenance/licenses/oma-LICENSE、provenance/licenses/oma-NOTICE。

本重写稿吸收的是设计方法，而不是一般真实世界研究手册，也不是研究者发起研究的资助或合规规则：在写出数字之前先写清问题、数据和混杂；时间零点和对照要在设计时站得住；一份设计若不能回答它所声称的问题，要直接写明。本包没有复制这些技能的 SKILL.md 或脚本，设计时也不依赖它们。也没有把美国 FAERS 读法或警戒时限检索写进本技能。

上游 NOTICE 还写明：原项目产出的是供有资质的人审阅的草稿，不是医疗器械，不是临床决策支持，也不是监管系统中的正式记录。见本包 DISCLAIMER.md。

---------------------------------------------------------------------------
3. 本目录中的新写与汇编
---------------------------------------------------------------------------
修改者：安未稷
日期：2026-11-21（Asia/Shanghai）

本目录的 SKILL.md、README.md、PROVENANCE.md、NOTICE、DISCLAIMER.md、THIRD-PARTY-NOTICES.md、MODIFICATIONS.md（在上一级目录）以及自足性检查脚本，是本次新写或改编的文本，同样按 Apache License, Version 2.0 提供。
```

### LICENSE

```text
本离线原型的新写技能正文及本目录中由安未稷新写或改编的说明文件，按 Apache License, Version 2.0 提供。官方法规、公告、附件和政府网页不是本许可证下的作品。对照技能中属于 Open Medical Affairs AI 的原文，其许可与署名见 NOTICE、PROVENANCE.md 和 provenance/licenses/。本文件不改变 Apache 许可证条款。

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

许可与来源地址：https://medical-skills.pages.dev/packages/src/medical-skills/site-2026-11-22-placebo/placebo-safety-signal-study-design/LICENSE 、https://medical-skills.pages.dev/packages/src/medical-skills/site-2026-11-22-placebo/placebo-safety-signal-study-design/NOTICE 、https://medical-skills.pages.dev/packages/src/medical-skills/site-2026-11-22-placebo/placebo-safety-signal-study-design/PROVENANCE.md

---

This skill is from 医学技能库 (Medical Skills) https://medical-skills.pages.dev, author 安未稷 (Placebo).
本段来源说明仅供打开技能文件的人看，**不要**写入交付稿。
