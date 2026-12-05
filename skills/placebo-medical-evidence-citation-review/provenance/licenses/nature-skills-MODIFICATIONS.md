# 相对上游 a65a8364 的修改

修改者：医学技能库。日期：2026-11-20。未改的文件保持上游字节或只在文首加了 relocation 说明。

## 改了什么

- `skills/nature-statistics/SKILL.md` 和 `skills/nature-ref-verifier/SKILL.md` 改成面向中国药企医学部的中文。上游原文分别留在各自的 `upstream/SKILL.md`。
- 前台名称用「统计报告审查」和「参考文献逐项核验」。技能 id 仍是 nature-statistics、nature-ref-verifier。
- 默认不再绑定 Nature 或 Nature Machine Intelligence。只有使用者点名该期刊时，才打开对应的上游清单。
- 不假定 Zotero、pyzotero、zotero-mcp、kimi-datasource 或 kimi-webbridge 可用，也不假定已经登录知网或万方。
- 中文文献改为公开可核查路径：Crossref、doi.org、出版方或期刊的公开页、PubMed、OpenAlex。登录墙后面的记录只有使用者自己贴出时才用来对照。
- 删去把「35 条里 7/9」写成已验证发生率的句子。那是上游作者自报例子，本站没有复测。
- 写明与本站「引用核对」「临床证据评价」「科学文稿」「成稿自查」「真实世界研究设计」的分工。可以一起用，没有做过优劣评测。
- 每份 SKILL.md 文末附上 Apache-2.0 全文，并给出参考文件的本站绝对地址。

## 没改什么

- LICENSE 全文。
- 统计技能的 source-basis、statistical-reporting、common-failure-modes、figure-statistics、reviewer-checklist、nature-article-requirements。
- 参考文献技能的 common-patterns.md 和两份 manifest.yaml。
- `upstream-consistency-sweep.md`、`upstream-nmi-format.md` 只在文首增加 relocation 说明，正文来自 nature-shared 的对应文件。

## 2026-11-20 路径一致性

上线对照时，`nature-statistics/manifest.yaml` 仍指向 `../nature-shared/core/consistency-sweep.md`，发布目录里没有该路径。现改为本包内已经存在的副本：

- `references/upstream-consistency-sweep.md`
- `references/upstream-nmi-format.md`

中文 `SKILL.md` 里的 Nature 与 Nature Machine Intelligence 清单也改成 `references/` 相对路径。`upstream/SKILL.md` 仍是上游原文，不按其中的 `../nature-shared/` 打开。

两份搬迁副本正文里指向 `scripts/`、`terminology-ledger.md`、`nature-response/`、`../core/` 的句子仍保留，并在文首标明这些路径不在本包。

`references/common-patterns.md` 文首写明：知网、万方和付费库建议是上游历史说明，操作以 `nature-ref-verifier/SKILL.md` 为准，不登录。

## 不包含

上游仓库里的其他技能、安装脚本、宣传图和第三方绘图组件没有放进这个目录。
