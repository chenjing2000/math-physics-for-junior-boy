# 从一个问题开始：数学与物理的探索之旅

面向 10—14 岁读者的数学与物理科学史科普书项目。全书以重要科学问题的发展历程为主线，讲述问题如何产生、学者如何接力探索、关键思想如何形成，以及今天人类已经知道什么、仍然不知道什么。

## 已确认的编辑方案

- 读者：10—14 岁；以初中知识为基础，适当引入高中和大学思想。
- 规模：第一版 15 个专题，历次局部正文合计约395页；最终篇幅以整书PDF为准，不设扩写或压缩目标。
- 叙事：科学问题发展史为主线，人物、数学/物理解释和现代研究现状为支撑。
- 插图：科学原理图采用严谨矢量图；历史与概念场景采用艺术插画。
- 参考资料：每章末尾列出参考资料与延伸阅读，正文适当标注。
- 排版：XeLaTeX；中文宋体 SimSun，英文 Source Serif 4（等高数字），数学字体 Latin Modern Math。

## 目录

### 第一部分：数学——数字与逻辑的边界
1. π——一个永远写不完的数字
2. 质数——数字世界隐藏着什么规律？
3. 费马大定理——困扰数学家三百多年的问题
4. 四色定理——一张地图需要多少种颜色？
5. 无穷大——无限究竟有多大？
6. 哥德尔——数学能证明所有正确的事情吗？
7. P 与 NP——找到答案和验证答案一样容易吗？

### 第二部分：物理——自然界隐藏的规律
8. 光——它究竟是波还是粒子？
9. 时间——时间真的会变慢吗？
10. 量子世界——微观世界为什么如此奇怪？
11. 湍流——为什么水流和空气会变得如此混乱？

### 第三部分：宇宙——人类尚未解开的谜题
12. 黑洞——宇宙中真的存在一个逃不出来的地方吗？
13. 暗物质——宇宙中大部分物质为什么看不见？
14. 宇宙——它为什么一直在膨胀？
15. 统一理论——能否用一套理论解释整个宇宙？

## 项目结构

- main.tex：全书唯一编译入口。
- config/：字体、页面、颜色、提示框和排版设置。
- chapters/：每章独立的 LaTeX 正文。
- figures/chXX-*/：每章独立的插图资源目录。
- docs/：编辑方案、逐章研究提纲、写作规范和工作流程。
- bibliography/references.bib：全书 BibLaTeX 数据库，各章分别输出参考资料。
- frontmatter/、backmatter/：前言及书末内容。

## 编译

需要安装 XeLaTeX、Biber，以及 SimSun（宋体）、SimHei（黑体）、Source Serif 4、Source Han Sans SC、Source Sans 3、Latin Modern Math、JetBrains Mono 字体。SimSun 和 SimHei 使用 Windows 系统字体，Latin Modern Math 通常随 TeX 发行版安装。

含参考文献时执行 XeLaTeX → Biber → XeLaTeX → XeLaTeX。具体说明见 docs/LATEX_AND_BUILD.md。

截至2026-12-12，15章正文、R0—R5审查修订及R6前言、结语、96条术语表已完成源码阶段。R7已恢复整书编译入口；275条文献键、180个标签、128次交叉引用及159次插图调用路径通过静态检查。正式整书编译、图源复核、PDF验收及读者试读仍待完成。详细进度见HANDOFF.md。

## 项目文档

- [docs/HANDOFF.md](docs/HANDOFF.md)：当前进度与后续交接

- docs/PROJECT_PLAN.md：总体策划
- docs/CONTENT_OUTLINE.md：正式目录
- docs/EDITORIAL_GUIDELINES.md：编辑与写作规范
- docs/RESEARCH_AND_REFERENCES.md：资料研究与引用规范
- docs/ILLUSTRATION_GUIDELINES.md：插图规范
- docs/LATEX_AND_BUILD.md：排版与编译说明
- docs/WORKFLOW.md：章节制作流程
- docs/DECISIONS.md：已确认决策
- docs/chapter-plans/：逐章研究提纲
