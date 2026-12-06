# The Alpöge–Claude proof of the Generalized Riemann Hypothesis for Dirichlet L-functions: an exposition

**Author:** Dabi Wei
**Version:** 1, 27 November 2026 (first complete draft: 03:49 UTC / 12:49 JST)
**File:** [`exposition_en_a4-narrow.pdf`](exposition_en_a4-narrow.pdf) (English, A4 with 2.5 cm margins, 211 pages)

**[⬇ Download the PDF](https://github.com/dabiwei-maker/alpoge-claude-grh-exposition/raw/main/exposition_en_a4-narrow.pdf)**

**Statements-only edition (4 December 2026):** [`exposition_en_statements-only_a4-narrow.pdf`](exposition_en_statements-only_a4-narrow.pdf) (169 pages). The same text as Version 1 with every proof omitted: each definition and result is stated with the name of its Lean declaration, and the proofs are those of the Lean development. Only the short running-text deductions of Theorems A and C from the results of their Parts are kept. **[⬇ Download](https://github.com/dabiwei-maker/alpoge-claude-grh-exposition/raw/main/exposition_en_statements-only_a4-narrow.pdf)**

**Outline of the proof (6 December 2026):** [`outline_en_a4.pdf`](outline_en_a4.pdf) (38 pages). *An outline of the proof of the generalized Riemann hypothesis for Dirichlet L-functions, after Alpöge and Claude.* The argument in ten sentences, then the proof in the order of its dependencies, with sixty key statements quoted from a complete written proof in eleven papers (cited as [1]–[11]; these are in preparation and not yet public). The outline records the status honestly: background results are stated with sources, and 252 steps that the Lean proof takes from the library are not yet written out in the eleven papers. **[⬇ Download](https://github.com/dabiwei-maker/alpoge-claude-grh-exposition/raw/main/outline_en_a4.pdf)**

[中文说明见下方](#中文说明)

## What this is

A human-readable account of the proof of the Riemann hypothesis and of the Generalized Riemann Hypothesis for Dirichlet *L*-functions due to Levent Alpöge, working with Claude (Anthropic). The proof exists as a Lean 4 development. This exposition follows the compact edition prepared by Luke Sernau (Anthropic), [lsernau/grh-lean](https://github.com/lsernau/grh-lean), directory `grh-compact`, commit `72fead10` (Lean v4.35.0, Mathlib commit `56a0058`), distributed under the Apache License 2.0.

Every definition and result stated in the text carries the name of the corresponding Lean declaration, and Appendix B indexes all of them. Results that the Lean development marks as known in the literature are collected in Appendix A and are cited, not reproved.

This paper explains the proof; it does not verify it. The Lean proof itself has been checked independently (see [Rubinstein's check](https://mrubinst.github.io/grh-lean-compact-check/) and [Sutherland's verification files](https://math.mit.edu/~drew/shortgrh/)). Alpöge's announcement: <https://alpo.ge/remark.pdf>.

## How it was prepared, and what has not been checked

- The exposition was prepared by the author with the assistance of Claude (Anthropic), working from the Lean source of the compact edition.
- Every statement was compared with the corresponding Lean declaration in two rounds; the discrepancies found were corrected to match Lean.
- The text has **not yet been reviewed by a mathematician** other than the author. Remaining errors of exposition are the author's.
- About 110 bibliography entries were taken from comments in the Lean source and have **not been checked against the original publications**; their notes say so.
- Statements of the form "this is known" or "this is new to the proof" follow the module comments of the Lean development and have not been compared with the literature.

Corrections and comments are welcome via issues.

## License

The text of this exposition is licensed under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/) (see `LICENSE`). The Lean development it describes is distributed separately under the Apache License 2.0 by its authors.

---

## 中文说明

**作者：** Dabi Wei　**版本：** 第 1 版，2026 年 11 月 27 日（第一稿完成于 03:49 UTC，东京时间 12:49）
**文件：** `exposition_en_a4-narrow.pdf`（英文，A4、四边 2.5 cm 页边，211 页）　[点此下载 PDF](https://github.com/dabiwei-maker/alpoge-claude-grh-exposition/raw/main/exposition_en_a4-narrow.pdf)
**省略证明版（2026 年 12 月 4 日）：** `exposition_en_statements-only_a4-narrow.pdf`（169 页）。内容与第 1 版相同，只是省略了全部证明：每条定义和结果都标出对应的 Lean 声明名，证明以 Lean 开发为准；只保留了定理 A、C 由各自部分的结果推出的那两段正文推导。[点此下载](https://github.com/dabiwei-maker/alpoge-claude-grh-exposition/raw/main/exposition_en_statements-only_a4-narrow.pdf)

**证明概要（2026 年 12 月 6 日）：** `outline_en_a4.pdf`（英文，38 页）。先用十句话讲证明主线，再按依赖顺序展开，引用了 60 条关键陈述。这些陈述取自写成十一篇论文的完整证明（文中记为 [1]–[11]，尚在准备中，未公开）。概要如实写明现状：背景结果附出处；Lean 证明从库中取用、而十一篇论文尚未写出的步骤共 252 处。[点此下载](https://github.com/dabiwei-maker/alpoge-claude-grh-exposition/raw/main/outline_en_a4.pdf)

本文是对 Levent Alpöge 与 Claude（Anthropic）合作得到的黎曼猜想及 Dirichlet *L* 函数广义黎曼猜想之证明的人类可读说明。该证明是一个 Lean 4 开发；本文依据 Luke Sernau（Anthropic）整理的精简版：[lsernau/grh-lean](https://github.com/lsernau/grh-lean) 的 `grh-compact` 目录，commit `72fead10`。文中每条定义和结果都标出对应的 Lean 声明名，附录 B 是全部声明的索引；Lean 开发中标为文献已知的结果收在附录 A，只引用、不重证。

本文是说明，不是验证。Lean 证明本身已由他人独立检查（见上方英文部分的链接）。

- 本文由作者在 Claude（Anthropic）的协助下，依据 Lean 精简版的源代码写成；每条陈述都与对应的 Lean 声明做过两轮对照。
- 本文**尚未经过作者以外的数学家审读**，阐述上的遗留错误由作者负责。
- 约 110 条参考文献取自 Lean 源代码中的注释，**尚未与原始文献核对**。
- "此为已知结果""此为本证明的新论证"一类说法依据的是 Lean 开发的模块注释，没有与文献比对。

本文以 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.zh-hans) 许可发布。欢迎通过 issue 指出错误或提出意见。
