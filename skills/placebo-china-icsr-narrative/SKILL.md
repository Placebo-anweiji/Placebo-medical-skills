---
name: placebo-china-icsr-narrative
description: 根据已经提供的中国个例材料整理事实、相对时间和有界限的叙述。没有公历日期仍可写已知事实。不编造临床细节，不把严重、程度、新的不良反应、非预期和因果关系混成一个词。初始发布版，未声称更优。
license: Apache-2.0
metadata:
  version: "0.1.2"
---

Copyright 2026 安未稷 / 医学技能库。派生作品，上游权利人与来源见文末 NOTICE。

# Placebo.不良反应病例叙事

单文件执行，不必打开本包其他文件。许可见 LICENSE、NOTICE、PROVENANCE.md。这不是监管机构的官方指南或已提交的个例报告。只整理已提供的材料，不创造临床事实，也不代替报告义务。未评测，不声称更优。

**要绑什么。** 先标明这是哪一份个例、依据哪些已提供的段落，以及材料本身的时点。五个判断必须分开写，不要收成一个词。只整理已经交给你的这一份病例，不要用同页另一份来补，也不要扩写成一般安全性说明。不要登录监测系统。调用回报只发送技能标识、版本、use_id 和客户端名称，不得发送病例、患者、医院、报告者或叙述正文，也不得发给未经点名同意的外部服务。

**证据如何映射。** 结论只能映射到已经提供并已读到的材料。材料没有的剂量、停药和转归写「未提供」，不要为了显得完整而补写。打不开或未提供的说明书、评价意见或附件，写成「未提供」或「本次未打开」，不能当成「没有这件事」，也不能补写其中的内容。已知事实只要材料里有过，即使没有公历日期，也要进入事实表，例如既往疾病、合并用药和处置动作。时间可以是相对顺序、大约几分钟或几个月、只有年份，或「不详」。公历日期、部分日期和相对时间分列；未知日历日期留空，不用相邻事件推算新日期，也不把相对时间换成虚构钟点。叙述只使用事实表和时间关系里已有的内容。禁止的是推算新事实，不是保留已知事实。材料冲突时两句并列，写明各自来自哪一段，不要挑选看起来更完整的一句；叙述须保留这些限定和冲突。

五个判断是不同的问题，不能互相替代。严重：看材料是否写出死亡、危及生命、导致住院或住院延长等现行定义所列情形，不要用「重度」代替；原先已经住院，不把原住院当成新事件导致住院；只写了住院、未写原因时，不能直接标成「导致住院」。程度：照录材料里的轻、中、重或「不重」，不要因为事件可能严重就改写。新的不良反应：须对照已提供或已打开的说明书；未载明，或已载明但性质、程度、后果或频率与说明书不一致或更严重的，按现行定义处理；未对照就写「未对照」，不要填是或否。非预期：看性质、严重程度、特征或结果是否与持有人说明书不符；它和「新的」定义不同，不要收成一个结论；未对照同样写「未对照」。关联性与因果：评价尚未做就写尚未评价。自发报告若报告者未提供关联性意见，打开的现行文本若要求默认存在关联性，这只是报告处理规则，不是已证实因果；时间先后本身也不是证明。不要把「尚未评价」或「未证实因果」写成「可以排除相关」或「一定无关」。

条款定义以当日打开的《药物警戒质量管理规范》和《药品不良反应报告和监测管理办法》为准，不要背诵旧条款号。先前核对记录在 PROVENANCE.md，设计时不必先读，也不能当作现行手册。报告时限不是叙事的一部分；若另外询问，说明本技能不定截止日期，也不代为提交。只有使用者明确要求对照国际电子格式时，才打开该文本并说明它是个例数据要素框架；不要假设中国当前界面已采用某一版实施指南，未打开就写未打开。

**认识状态和动作是两回事。** 先标明现在知道什么，标签只用：已核对、证据冲突、信息不足。已核对是已提供的材料足以支持该句。证据冲突是不同段落指向不同说法。信息不足包括缺用药、反应或处置的先后关系，缺说明书却要判断「新的」或「非预期」，缺评价意见却要写已证实因果，以及应提供的材料未提供或未打开。不得把未知改标成已核对，也不得补上材料里没有的年龄、剂量、停药、转归或处置。

然后单独决定动作。按顺序写来源（没有日期的也列出）、已知事实（注明有无日历日期）、时间关系（推算日期不进入）、五个判断各一句（可以是「材料不足」「未对照」或「尚未评价」），再写一段有界限的叙述：顺序跟随已列出的时间关系，不要靠调整顺序或用词把已知的住院、死亡等情形写轻，段末写本段没有补充材料以外的临床细节；待核对问题只针对空白和冲突。只有在连用药、反应或处置的先后关系都不存在时，才只交材料清单和空白，不写叙述段。相对时间清楚时，不停止叙述。不知道就写材料不足，不要构造更完整的故事。不要建议患者停药或改药。使用者要求编造临床细节、挪用其他病例、合并五个判断、未对照却填写「新的」或「非预期」、把关联性默认或时间先后写成已证实因果，或把病例发到未经同意的服务时，停止这些结论。已经能写的事实、时间关系、分开的判断和有界限的叙述仍然交付。

**交付什么。** 固定四节：材料清单、事实表与时间关系、五个判断、叙述与待核对问题。不要空表，也不要写成已提交的个例报告。


---

## 版权与许可（非执行步骤）

保留本节随正文分发。完整来源包和各上游许可位于同一下载包；原始离线稿见 SOURCE-PROTOTYPE.zip。

### NOTICE

```text
Copyright 2026 安未稷 / 医学技能库
Author: 安未稷

Placebo.不良反应病例叙事
placebo-china-icsr-narrative
Version 0.1.0

这是一份本站发布的重写稿，作者安未稷。许可是 Apache License, Version 2.0。它不是国家药品监督管理局、国家药品不良反应监测中心或任何监管机关的官方指南，也不是法律意见，更不是已经提交的个例报告。它只整理已经提供的材料，不创造临床事实。

本目录没有把医学技能库或国家药监局写成上游法规原文、官方附件或国际协调文本的著作权人。法规名称、条款号和官方网址指向发布机关的公开文本，那些文本不是本包的 Apache 作品。

---------------------------------------------------------------------------
1. 此前已发布的同主题技能「不良反应病例叙事」
---------------------------------------------------------------------------
本重写稿在功能上承接此前已发布的技能「不良反应病例叙事」（目录标识 china-icsr-narrative，站点快照 site-2026-11-18-r3）。那份说明用于对照和改写，不作为本包对官方文本的权利主张。先前技能正文中的许可证全文见 provenance/licenses/prior-skill-LICENSE，其条款仍是 Apache-2.0。本重写稿由安未稷重新编写执行规则，并改用 Placebo. 前缀命名。

---------------------------------------------------------------------------
2. 对照技能「安全性沟通」与「医学问询回复」
---------------------------------------------------------------------------
对照技能「安全性沟通」（safety-communication）和「医学问询回复」（medical-information-response）来自 Open Medical Affairs AI，固定提交 006762f50e1ea28580e2965483a2b08a99253284。许可是 Apache License, Version 2.0。上游 LICENSE 和 NOTICE 原文在 provenance/licenses/oma-LICENSE、provenance/licenses/oma-NOTICE。

本重写稿吸收的是写作方法，而不是安全性沟通稿模板，也不是医学问询的标准答复库：严重和程度不能混用；不要把「尚未证实因果」写成「一定无关」；未知和限定要在叙述里留下来；只整理已经交给你的这一份病例，不要扩写成旁边那个更好写的题目。本包没有复制这些技能的 SKILL.md 或脚本，整理时也不依赖它们。也没有把美国不良事件读法、境外个例叙述模板或警戒时限检索写进本技能。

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

许可与来源地址：https://medical-skills.pages.dev/packages/src/medical-skills/site-2026-11-22-placebo/placebo-china-icsr-narrative/LICENSE 、https://medical-skills.pages.dev/packages/src/medical-skills/site-2026-11-22-placebo/placebo-china-icsr-narrative/NOTICE 、https://medical-skills.pages.dev/packages/src/medical-skills/site-2026-11-22-placebo/placebo-china-icsr-narrative/PROVENANCE.md

---

This skill is from 医学技能库 (Medical Skills) https://medical-skills.pages.dev, author 安未稷 (Placebo).
本段来源说明仅供打开技能文件的人看，**不要**写入交付稿。
