# LaTeX 排版与编译说明

## 编译路线

- 文档类：ctexbook。
- 编译引擎：XeLaTeX。
- 数学：amsmath + unicode-math，数学字体 Latin Modern Math；没有实际依赖时不加载 mathtools。
- 参考文献：BibLaTeX + Biber。
- 矢量绘图：TikZ、PGFPlots。
- 彩色提示框：tcolorbox。

全书唯一入口是根目录 main.tex。章节文件不应各自定义页面尺寸、字体和全局颜色。

## 字体

| 用途 | 字体 |
|---|---|
| 中文正文 | SimSun（Windows 宋体） |
| 英文正文 | Source Serif 4（Numbers=Lining，等高数字） |
| 中文正文粗体 | SimHei（Windows 黑体） |
| 中文标题 | Source Han Sans SC（思源黑体） |
| 英文标题 | Source Sans 3 |
| 数学公式 | Latin Modern Math |
| 等宽文字 | JetBrains Mono |

当前字体搭配（原方案 B）已于 2026-12-09 经用户确认，作为全书正式字体规范。SimSun 和 SimHei 使用 Windows 系统字体；Latin Modern Math 通常由 TeX Live 或 MiKTeX 提供。正文普通数字仍由 Source Serif 4 排印，数学模式数字由 Latin Modern Math 排印，不将正文数字批量改成数学模式。

字体需安装在编译机器上。若 XeLaTeX 报字体不存在，应先检查系统字体名称和安装状态，不要悄悄改用不一致的替代字体。不同操作系统的字体内部 family name 可能不同，必要时在 config/preamble.tex 中统一调整。

## 页面与排版基线

- 页面：170 × 240 mm。
- 正文：11 pt。
- 正文行距：约 1.42 倍。
- 单栏排版。
- 双面印刷页边距：内侧 22 mm、外侧 18 mm；上 20 mm、下 22 mm。
- 正文段首缩进 2 个汉字。
- 标题、图注、页眉页脚和提示框由 config/ 统一管理。

- 双面排版允许正文底部高度不同（\raggedbottom），不强制纵向拉伸。
- 目录只显示篇和章（tocdepth=0），正文小节编号不受影响。
- 中文正文采用 SimSun 常规正体；中文粗体显式使用 SimHei，不使用合成粗体、仿斜体或无原生字形的斜体。英文书名等仍可使用真正的英文斜体。
- 矢量使用 unicode-math 的 \symbf{E} 等数学粗体正体命令，标量仍用数学斜体。
- 提示框默认允许跨页，首段至少预留四行；已知能够在单页容纳的短框可局部使用 unbreakable。研究现状框不重复小节标题。

上述设置为当前全书统一排版基线；后续若确有阅读体验或整体协调方面的改进需求，可经讨论后统一调整。

## 文件职责

- main.tex：文档类、配置调用、前言/正文/后记的组织。
- config/preamble.tex：宏包、字体、数学字体、参考文献和超链接。
- config/layout.tex：纸张、页边距、行距、标题、页眉页脚。
- config/boxes.tex：故事、概念、历史、思考、深入和现状提示框。
- chapters/：每章独立的正文文件。
- figures/chNN-*/：对应章节的插图源文件与导出文件。
- bibliography/references.bib：全书 BibLaTeX 数据库，章节使用独立 refsection。

## 单章编译与 PDF 审阅（VSCode）

日常开发默认只审阅一个章节；用户指定时可联合编译数章（包括不连续章节），并分别审查。根目录 main.tex 仍是唯一编译入口，使用 LaTeX 的 \includeonly 选择当前章节，不单独编译章节 .tex 文件，也不注释其他章节的 \include 调用。

开发分支 main.tex 的导言区由章节提交者设置当前目标：

```latex
% 开发分支单章审阅：由章节提交者设置目标，整书验收前注释此行。
\includeonly{chapters/mathematics/ch01-pi}
```

每轮提交时默认设置一个章节路径，例如：

- 第 1 章：chapters/mathematics/ch01-pi
- 第 2 章：chapters/mathematics/ch02-primes
- 第 3 章：chapters/mathematics/ch03-fermat
- 第 4 章：chapters/mathematics/ch04-four-color
- 第 8 章：chapters/physics/ch08-light

多章联合编译时，路径以逗号分隔，例如 \includeonly{chapters/mathematics/ch06-godel,chapters/mathematics/ch07-p-np}；每个连续目标组只在首个目标 include 前设置章计数器（此例为 5），后续连续章自然递增。若另选第 9 章而跳过第 8 章，须在第 9 章 include 前另设 chapter=8，不依赖跳过章节的 aux。路径不带 .tex 后缀。开发分支提交启用状态；用户同步后在 VSCode 中直接编译根目录 main.tex，不需要自行编辑。合并前恢复整书模式。

\includeonly 会跳过未选章节的正文，并读取这些章节已有的辅助文件；封面、目录、篇标题和其他前后置内容仍可能出现在 PDF 中。单章编译适合检查本章文字、公式、图片、提示框、参考文献和局部分页；如果改动影响章节顺序、全局编号、标签或跨章引用，最终仍须完整编译核对。

若此前未编译整书或辅助文件被清理，跳过的章节可能没有计数器检查点，导致选中章节被编号为第 1 章。开发分支在选中章节的 include 之前明确设置正式章号。例如第 5 章：

```latex
\setcounter{chapter}{4}
\include{chapters/mathematics/ch05-infinity}
```

切换审阅目标时，为每个连续目标组的首章设置临时 setcounter，设为首章号减 1（直接写整数），移除不再需要的临时设置。其他章节调用不变。这样章号及从属于章的图表和小节编号不依赖旧 aux；整书页码和跨章引用仍以完整编译为准。

所有章节完成阶段性验收后，注释或移除 \includeonly 及所有临时 \setcounter，再通过 VSCode 编译完整 main.tex。最终整书验收以完整 XeLaTeX/Biber 日志和 PDF 为准。

## 编译命令（环境参考；日常由用户在 VSCode 编译）

安装 TeX Live 或 MiKTeX，并确保 XeLaTeX、Biber 可从终端调用。

若已安装 latexmk：

~~~powershell
latexmk -xelatex -interaction=nonstopmode -file-line-error main.tex
~~~

若手动编译：

~~~powershell
xelatex main.tex
biber main
xelatex main.tex
xelatex main.tex
~~~

第一次编译可能出现交叉引用尚未解析的提示；完成上述编译序列后再检查最终日志。

## 当前编译目标与整书复验门槛（2026-12-11）

当前开发分支仍启用 \includeonly{chapters/cosmos/ch14-universe,chapters/cosmos/ch15-unification}，在第 14 章前临时设置 \setcounter{chapter}{13}。用户同步后直接在 VSCode 编译 main.tex；日常交付仅说明目标章节，不重复提供终端编译命令。第 14 章图宽与章标题已局部整改，待 Windows 复验。进入整书验收之前不要擅自切换完整模式。

正式整书验收时移除 includeonly 和所有临时 chapter 计数器；清理旧辅助文件并通过完整编译链重建目录、书签、页码、图表号和文献。检查全部页面及最终日志。局部 PDF 中的累计页码与旧目录不可作为完整结果。

PGFPlots 的轴宽并不总等于最终外框宽度，长刻度标签、图例和轴标题需计入实际边界。溢出优先局部调整图宽或文字；长章标题必要时使用正文换行及不含换行的同文可选标题，保持目录和页眉一致。不通过抑制日志或替换正式字体掩盖问题。

## 章节参考文献

每个章节在自己的 refsection 中编写，正文使用 \textcite{key} 或 \parencite{key}。已有引用或延伸阅读的章节在章末调用 \chapterreferences；未完成且无文献的章节不调用该命令。只作为延伸阅读的资料可使用 \nocite{key} 加入本章列表。

不要在章节中重新加载 BibLaTeX，也不要为每章复制一份独立 .bib 文件。

参考资料采用独立的小字号（\small，约 10 pt）、1.15 倍行距、左对齐及与正文相同的 URL 字体。xurl 在 biblatex 后加载，允许长 URL 自然断行。作者名缩写使用 giveninits=true、uniquename=init。出版年份只取实际 date/year，缺失时显示无日期（n.d.），urldate 仅记录访问日期；不得补造年份。

最终验收以完整 XeLaTeX/Biber 编译日志和 PDF 为准：无编译错误、空文献、未定义引用、字体替代、宏包冲突或横向/纵向溢出。个别 underfull 提示结合视觉效果评估，不屏蔽警告。

## 插图调用

- TikZ 原理图可直接写在章节中，也可保存在该章 figures/chNN-*/ 目录中作为独立源文件。
- 独立图形优先导出为 PDF/SVG 等矢量格式；需要位图时使用足够的分辨率。
- 正文引用图片时使用相对项目根目录的明确路径。
- 每幅图都应有 \label，正文使用 \cref 引用。全局 cleveref 将 figure、table 分别命名为“图”“表”。
- 若图必须位于 tcolorbox 等非浮动环境中，在局部分组内、插图之前调用 \captionsetup{type=figure}，随后使用 \caption 与 \label；不要在图后直接使用 \captionof{figure} 触发 hypcap 锚点警告。不关闭全局 hypcap。
- 不把临时截图、未核查图片或来源不明图片放入正式正文。

## 常见问题

- **找不到字体：** 检查字体安装状态及 family name，确保 XeLaTeX 进程可以访问字体。
- **参考文献不显示：** 检查 cite key、BibLaTeX 条目和 Biber 是否执行。
- **中文字体突然变化：** 检查章节是否自行重定义字体或加载了冲突宏包。
- **插图找不到：** 检查相对路径、文件名大小写和文件是否已提交。
- **版面溢出：** 优先调整句子、图片宽度和段落结构，不要先压缩全书字号。

LaTeX 中间文件不提交到 Git。最终 PDF 可在本地生成；如需发布发行版，再另行决定是否将 PDF 作为 GitHub Release 附件或归档文件。
