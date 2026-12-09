# 两篇样章审校记录（2026-12-09）

## 基线与范围

源码基线 a27816e（正式字体源码 2f316f4），用户提交 main(1).pdf。PDF 61 页，170 × 240 mm，XeLaTeX/xdvipdfmx。抽取字体清单：SimSun、SimHei、Source Serif 4 regular/bold/italic、Source Han Sans SC regular/bold、Source Sans 3 bold、Latin Modern Math，均嵌入；JetBrains Mono 未在实际内容中出现，不作嵌入验收。第 2 章书内 4–17 页，第 8 章 29–40 页。检查了两章所有页面的缩略渲染和重点页面，非完整编译日志验收。

## 修订

第 2 章：排除开篇定义歧义；补足欧拉乘积展开、自然对数、黎曼研究动机和零点例子；核准 CMI 措辞和独立核验日期；临界线图补刻度；允许哥德巴赫短栏分页。第 8 章：增加杨早期薄卡片实验，说明波前、相位、同相照明、逸出功及概率振幅；加入 NIST 单光子实验原始论文记录；现状框允许分页。

## 重要资料核查

- https://www.claymath.org/news/millennium-prize-problems-update/ （2026-12-04）：强调理解、正确性、广泛接受以及评估过程，不是授奖公告。
- https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/ ：11 月 21 日原始证明、26 日缩短证明的独立核验结果。
- https://dlmf.nist.gov/25.10 ：ζ 零点及素数定理相关性质。
- https://doi.org/10.1112/blms.12460 ：2021 年有限范围严格核验，页码 792–797。
- https://arxiv.org/abs/1312.7748 ：三元哥德巴赫证明。
- https://www.aps.org/apsnews/2008/05/this-month-in-physics-history ：杨的早期干涉实验。
- https://www.nist.gov/publications/time-resolved-double-slit-interference-pattern-measurement-entangled-photons ：2014 年单光子累积实验。
- https://www.claymath.org/news/navier-stokes-announcement/ ：网页日期 2026-09-11，12 月 4 日声明称原声明发布于 9 月 10 日。第 11 章成稿前继续核查，不把数学证明主张与湍流物理问题混同。

## 尚待完成

长章标题自然换行改善、历史插画艺术品质提升、参考文献尾页协调（统稿阶段）、全部图形逐项科学审查、全部文献逐项核实、本轮修改后的 XeLaTeX/Biber 日志与 PDF 验收、学生试读。禁止把修订前 PDF 的成功生成当作修订后编译通过。未更改全局排版参数。

## 修订版 PDF 复核（2026-12-09）

- 用户提交 main(2).pdf，生成时间 2026-12-09 23:24:58 +08:00；SHA-256：f3b8a4a72d5120cf139538641d91ca246d8c2438c663580438efe9ecb16c1a4a。正文及新增引用与 a684070 的修订特征一致（PDF 本身没有嵌入 Git SHA）。
- 61 页，170 × 240 mm，9 个实际字体均已嵌入，与修订前字体一致；第 2 章书内 4–17 页，第 8 章 29–40 页。渲染复查两章全部 26 页，无明显截断、框体溢出或图形缺失；新增引用正常显示。
- 第 2 章第 5 页原单独的“本身。”已消除；第 13 页临界线图新增刻度，但“非平凡零点”文字与 20 刻度距离过近。第 4 页长标题末尾仅“规律？”，第 37 页页首孤立“件。”；图 8.1 插入跨页句子之间。列入统稿与分页优化，不改变正式全局字体和自然留白原则。
- 2014 年单光子实验的原始论文：https://doi.org/10.1038/srep04685（Scientific Reports 4, 4685），与 NIST 记录一致。后续文献全面复核时宜将机构网页引用升级为原始论文作者及期刊条目。
- 判定：本轮 PDF 视觉复核通过，可作为后续章节的排版与写作基线。完整 XeLaTeX/Biber 日志未提供，不判定为无警告编译；学生试读、全部文献及插图逐项审查和最终统稿仍待完成。
