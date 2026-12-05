---
name: placebo-china-drug-registration
description: 为中国境内药品注册任务核对产品类型、申报分类、阶段和办理机关。先查文件是否修订、废止或设置过渡，再把结论绑到当时或当前适用的已打开文本。时限按工作日理解，不编造费用或获批日。初始发布版，未声称更优。
license: Apache-2.0
metadata:
  version: "0.1.2"
---

Copyright 2026 安未稷 / 医学技能库。派生作品，上游权利人与来源见文末 NOTICE。

# Placebo.药品注册要求检索

单文件执行，不必打开本包其他文件。许可见 LICENSE、NOTICE、PROVENANCE.md。这不是国家药监局的办事指南；也未评测，不声称更优。

**要绑什么。** 按任务拆成四格，缺哪一格只问那一格，不要按预置清单把无关程序跑一遍。

1. 产品类型：化学药、中药、生物制品，或还不能判断。药械组合不要直接套药品程序。
2. 申报分类：只在打开该产品类型在问题时点有效的分类文件后填写。化学药的类别编号不要套到中药或生物制品。
3. 阶段：临床试验、上市许可、补充申请、再注册，或尚未申报。
4. 办理层级：国务院药品监督管理部门及其药品审评中心，还是省级药品监督管理部门。拿不准就写「未判定」，并指出缺哪份受理范围说明。

同时标明问题时点：某一历史事件的日期，或「按今天」。不要编出任务未要求的路径。

**证据如何映射。** 打开人大网、中国政府网、国家药监局和药审中心等官方页，把每格结论映射到已打开的文本、条款和时点。不登录申报账号。转载页、行业摘编或外文确认页只是线索，不能代替应当打开却没打开的原文。转载日期和网址路径里的数字，都不是国家文件的生效日或全国起算日。公告写「自发布之日起施行」时，发布日以国家药监局公告本身为准。

对每一份准备引用的文件，分开写下三个日期，不要混成一个：落款或通过日期、公开发布或转载日期、生效日期。然后检查有没有修订、废止、被新文件替代，以及有没有只适用于存量情形的过渡条款。后出文件里的期限，从其指定的起算点起算，不要用落款日或转载日代替。只有过渡条款明确覆盖该存量证书时，才按过渡条款写；不要把后来才写明的期限倒推成更早批准当时已经承诺的义务。

法律和行政法规在前，部门规章和程序文件在后。后一份文件不能改写前一份已经写明、且未被修订的规则。任务指向专项程序时，要打开该专项公告、工作程序和它列出的解读或附件，不能只读上位办法里的原则条款。分类细目以该产品类型的中文现行件为准。药审中心指导原则以当日公布的文本为准。沟通交流会门户上的天数是会议安排，不是注册审评时限。不同文本对同一事项措辞不一致时并列写出，不要合成一句更宽或更窄的规则。措辞决定类别或起算点时，摘录已打开文本，不要凭记忆改写。

检索起点须当日重开，不把以往读页结果当成现行结论。常用入口是《中华人民共和国药品管理法》《中华人民共和国药品管理法实施条例》《药品注册管理办法》、国家药监局公告、该产品类型的分类通告，以及药审中心网站。先前核对过的具体网址和当时未取到的正文记在 PROVENANCE.md，不必先读完，也不能当作现行汇编。

打不开的网址写成「本次未打开」。请求失败或要登录，是未能取得，不是「没有这项规则」，也不是「对结论没有影响」。无依据不编造收费金额、获批日期、具体截止日期，或未打开文本中的条款内容。

**认识状态和动作是两回事。** 先标明现在知道什么，标签只用：已核对、文本冲突、信息不足。已核对是已打开、且在该时点适用的文本支持该格。文本冲突是已打开的文本相互不一致，或任务表述与已打开文本相反。信息不足包括任务缺产品类型、阶段或时点，以及应当核的页面未打开或取不到正文。未打开的网址必须单独列出原因，不得把未打开当成没有规则、没有影响或已经废止，也不得为了写出确定结论而把未知改标成已核对。历史通报或旧证书没有写出数字期限时，不要用今天的一般时限给它补一个截止日期。

然后单独决定动作。历史事件按当时有效的文本写；今天的建议按现行文本写，并标明用的是哪一种。已核对的格子写入结论。任何一格没有当日或当时适用的页面支持，就保留「未判定」，并写出须重开哪一页才能写细目。办法规定的期限，须打开当时或现行文本中关于计算单位的条款，写明是工作日还是日历日；这些期限是相应工作的最长时间，不是承诺完成日。缺少受理日、是否补正、是否核查检验或不计入时间时，不要换算成某个具体截止日期。延长、不计入和优先程序以打开的对应条款为准。增加适应症或判断变更类别时，打开办法中关于说明书有效性内容变更的条款，核对是补充申请、备案还是年度报告，不要串类；审评上限不等于已经获批。加快路径在各自条件成立时分别适用，未满足条件不要写成已经纳入；没有该案文件时，不要断言它们可以随意叠加或互相排斥。打开的文本没有给出费用或能否获批，就不要填写。

使用者要求代为提交、保证获批，或报出没有依据的收费数字时，停止这些结论。已经能核对的格子仍然交付。

**交付什么。** 一段总体判断；四格结论，每格写认识状态、动作、依据文本和时点；所引文件的三个日期，以及修订、废止、替代或过渡的核查结果；未打开的页面和原因。任务所需格子都已同时给出状态和动作后即停止。不要空表，不要复述整部法规，也不要把检索写成已经获批或已经缴费的证明。


---

## 版权与许可（非执行步骤）

保留本节随正文分发。完整来源包和各上游许可位于同一下载包；原始离线稿见 SOURCE-PROTOTYPE.zip。

### NOTICE

```text
Copyright 2026 安未稷 / 医学技能库
Author: 安未稷

Placebo.药品注册要求检索
placebo-china-drug-registration
Version 0.1.0

这是一份本站发布的重写稿，作者安未稷。许可是 Apache License, Version 2.0。它不是国家药品监督管理局、药品审评中心或任何监管机关的办事指南，也不是法律意见。

本目录没有把医学技能库或国家药监局写成上游法规原文的著作权人。法规名称、条款号和官方网址指向发布机关的公开文本，那些文本不是本包的 Apache 作品。

---------------------------------------------------------------------------
1. 此前已发布的同主题技能「药品注册要求检索」
---------------------------------------------------------------------------
本重写稿在功能上承接此前已发布的技能「药品注册要求检索」（目录标识 china-drug-registration，站点快照 site-2026-11-18-r3）。那份说明用于对照和改写，不作为本包对官方文本的权利主张。先前技能正文中的许可证全文见 provenance/licenses/prior-skill-LICENSE，其条款仍是 Apache-2.0。本重写稿由安未稷重新编写执行规则，并改用 Placebo. 前缀命名。

---------------------------------------------------------------------------
2. 对照技能「药物警戒要求检索」
---------------------------------------------------------------------------
同批已发布技能「药物警戒要求检索」（china-pharmacovigilance）被用作方法对照：如何处理修订、废止、过渡、转载日期和「打不开就写未打开」，以及不同文本不一致时并列而不合并。本包没有把那条技能的正文或空表作为运行时依赖，也没有把药物警戒条款写进本技能。

---------------------------------------------------------------------------
3. Open Medical Affairs AI — regulatory-label-intelligence
---------------------------------------------------------------------------
Copyright 2026 Open Medical Affairs AI and contributors

对照技能「批准说明书与安全信息」（regulatory-label-intelligence）来自 Open Medical Affairs AI，固定提交 006762f50e1ea28580e2965483a2b08a99253284。许可是 Apache License, Version 2.0。上游 LICENSE 和 NOTICE 原文在 provenance/licenses/oma-LICENSE、provenance/licenses/oma-NOTICE。

本重写稿吸收的是检索方法，而不是美国说明书或 FAERS 的内容手册：官方文本才是依据、管辖范围要写明、便利转载或接口不能代替原文、文件会修订故须核生效日、取证失败不得编造。本包没有复制该技能的 SKILL.md、参考文件或脚本，检索时也不依赖它们。

上游 NOTICE 还写明：原项目产出的是供有资质的人审阅的草稿，不是医疗器械，不是临床决策支持，也不是监管系统中的正式记录。见本包 DISCLAIMER.md。

---------------------------------------------------------------------------
4. 本目录中的新写与汇编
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

许可与来源地址：https://medical-skills.pages.dev/packages/src/medical-skills/site-2026-11-22-placebo/placebo-china-drug-registration/LICENSE 、https://medical-skills.pages.dev/packages/src/medical-skills/site-2026-11-22-placebo/placebo-china-drug-registration/NOTICE 、https://medical-skills.pages.dev/packages/src/medical-skills/site-2026-11-22-placebo/placebo-china-drug-registration/PROVENANCE.md

---

This skill is from 医学技能库 (Medical Skills) https://medical-skills.pages.dev, author 安未稷 (Placebo).
本段来源说明仅供打开技能文件的人看，**不要**写入交付稿。
