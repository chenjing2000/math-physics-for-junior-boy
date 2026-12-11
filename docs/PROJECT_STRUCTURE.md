# 仓库目录结构

## 全书入口与配置
- main.tex：唯一编译入口。
- config/preamble.tex：宏包、字体、数学字体、参考文献。
- config/layout.tex：纸张、页边距、行距、标题和页眉页脚。
- config/boxes.tex：全书统一提示框。

## 章节正文

- chapters/mathematics/ch01-pi.tex
- chapters/mathematics/ch02-primes.tex
- chapters/mathematics/ch03-fermat.tex
- chapters/mathematics/ch04-four-color.tex
- chapters/mathematics/ch05-infinity.tex
- chapters/mathematics/ch06-godel.tex
- chapters/mathematics/ch07-p-np.tex
- chapters/physics/ch08-light.tex
- chapters/physics/ch09-time.tex
- chapters/physics/ch10-quantum.tex
- chapters/physics/ch11-turbulence.tex
- chapters/cosmos/ch12-black-holes.tex
- chapters/cosmos/ch13-dark-matter.tex
- chapters/cosmos/ch14-universe.tex
- chapters/cosmos/ch15-unification.tex

每章只有一个主 LaTeX 文档。章节正文不重复定义全局格式。

## 每章插图目录

- figures/ch01-pi/
- figures/ch02-primes/
- figures/ch03-fermat/
- figures/ch04-four-color/
- figures/ch05-infinity/
- figures/ch06-godel/
- figures/ch07-p-np/
- figures/ch08-light/
- figures/ch09-time/
- figures/ch10-quantum/
- figures/ch11-turbulence/
- figures/ch12-black-holes/
- figures/ch13-dark-matter/
- figures/ch14-universe/
- figures/ch15-unification/

每个目录内的 README 维护该章插图计划和来源记录。需要时可在章目录下增加 tikz、artwork、photos 等子目录。

## 编辑资料
- docs/HANDOFF.md：当前进度、编译目标、下一阶段任务及历次验收记录（新会话优先阅读）。
- docs/PROJECT_PLAN.md：总体策划。
- docs/CONTENT_OUTLINE.md：正式目录。
- docs/EDITORIAL_GUIDELINES.md：写作规范。
- docs/RESEARCH_AND_REFERENCES.md：资料研究和引用规范。
- docs/ILLUSTRATION_GUIDELINES.md：插图规范。
- docs/LATEX_AND_BUILD.md：排版与编译说明。
- docs/WORKFLOW.md：章节制作、全书统稿与最终验收流程。
- docs/DECISIONS.md：已确认决策。
- docs/chapter-plans/：逐章研究提纲。

## 前后文与参考文献
- frontmatter/：书名页和前言。
- backmatter/：结语和术语表。
- bibliography/references.bib：全书参考文献数据库，章节使用独立 refsection 输出。
