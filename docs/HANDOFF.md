# 项目交接说明（2026-12-09）

## 当前基线

- 项目：《从一个问题开始：数学与物理的探索之旅》。
- 仓库：https://github.com/chenjing2000/math-physics-for-junior-boy
- 开发分支：docs/project-foundation；PR #1 尚未合并：https://github.com/chenjing2000/math-physics-for-junior-boy/pull/1
- 正式字体源码基线：2f316f4；本次交接提交仅更新文档。开始工作前读取该分支最新 HEAD。
- 目标读者 10—14 岁，15 章，约 160—220 页；以数学和物理问题的发展历史为主线，正文通俗，深入内容以初中知识为基础，适当引入高中及大学思想。

## 已完成

- 全书目录、15 份章节研究提纲、15 个 LaTeX 章节文件和独立插图目录。
- 第 2 章“质数”与第 8 章“光”的正文初稿，各有 5 幅原创原理图和 1 幅历史概念插画；共享数据库目前有 22 项参考文献条目。其余 13 章为占位骨架。
- LaTeX 排版整改：自然页底留白、目录仅显示篇和章、短框分页、参考文献断行及日期、中文斜体与数学粗体等。用户报告整改版本编译无错误、无警告。
- 用户已确认采用原方案 B 字体：中文正文 SimSun，中文正文粗体 SimHei；英文正文 Source Serif 4（等高数字）；中文标题 Source Han Sans SC，英文标题 Source Sans 3；数学 Latin Modern Math，等宽 JetBrains Mono。
- 页面 170 × 240 mm，11 pt 正文，约 1.42 倍行距，双面单栏，页底自然留白；参考文献小字号、1.15 倍行距、左对齐。
- .gitignore 忽略根目录 build/、_build/、output/ 及 LaTeX 构建产物。

## 工程及编辑规范

根目录 main.tex 为唯一编译入口；config/ 管理全局格式；chapters/ 保存章节正文；figures/chNN-*/ 保存相应插图及来源记录；docs/chapter-plans/ 保存研究资料；bibliography/references.bib 为共享文献库，每章独立 refsection。

先阅读 PROJECT_PLAN.md、CONTENT_OUTLINE.md、EDITORIAL_GUIDELINES.md、RESEARCH_AND_REFERENCES.md、ILLUSTRATION_GUIDELINES.md、LATEX_AND_BUILD.md、WORKFLOW.md 和 DECISIONS.md。科学图使用 TikZ/PGFPlots 等严谨矢量图，历史和概念场景采用艺术插画并明确标注。关键事实、历史归属和当代进展要重新查阅权威来源并记录日期，不能把旧大纲或既有样章的研究状态直接当作最终结论。优先确保科学准确性、阅读体验和整体协调，必要时允许系统性调整。

## 后续工作

1. 核对正式字体版本完整编译日志与样章 PDF；学生试读、科学内容复核和最终版面验收仍未单独记录。
2. 特别复核第 2 章黎曼猜想与第 11 章 Navier–Stokes 方程有关近期证明主张的原始资料、验证状态与正式认定，不把已有表述视为最终核查结论。
3. 样章审读通过后，按每批 2—3 章推进其余 13 章。建议下一批从第 1 章圆周率、第 3 章费马大定理开始（写作顺序可调整）。
4. 每章交付正文、研究提纲、插图及来源说明、真实参考文献，并完成整书编译和跨章一致性审查。最终统稿、术语表、前言与结语仍待完成。
5. 阶段性工作完成后进行人工审阅，再决定 PR #1 的合并安排。

本次仅确认字体规范和更新交接文档，未修改正文或实际 LaTeX 配置。正式字体方案已经获得用户同意，但没有收到该版本独立的完整编译日志，不将其表述为已完成全部验收。
