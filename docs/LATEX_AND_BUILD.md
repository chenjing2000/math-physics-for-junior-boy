# LaTeX 排版与编译说明

## 编译路线

- 文档类：ctexbook。
- 编译引擎：XeLaTeX。
- 数学字体：unicode-math + STIX Two Math。
- 参考文献：BibLaTeX + Biber。
- 矢量绘图：TikZ、PGFPlots。
- 彩色提示框：tcolorbox。

全书唯一入口是根目录 main.tex。章节文件不应各自定义页面尺寸、字体和全局颜色。

## 字体

| 用途 | 字体 |
|---|---|
| 中文正文 | Source Han Serif SC（思源宋体） |
| 英文正文 | Source Serif 4 |
| 中文标题 | Source Han Sans SC（思源黑体） |
| 英文标题 | Source Sans 3 |
| 数学公式 | STIX Two Math |
| 等宽文字 | JetBrains Mono |

字体需安装在编译机器上。若 XeLaTeX 报字体不存在，应先检查系统字体名称和安装状态，不要悄悄改用不一致的替代字体。不同操作系统的字体内部 family name 可能不同，必要时在 config/preamble.tex 中统一调整。

## 页面与排版基线

- 页面：170 × 240 mm。
- 正文：11 pt。
- 正文行距：约 1.42 倍。
- 单栏排版。
- 双面印刷页边距：内侧 22 mm、外侧 18 mm；上 20 mm、下 22 mm。
- 正文段首缩进 2 个汉字。
- 标题、图注、页眉页脚和提示框由 config/ 统一管理。

这些参数是第一版基线，样章试排后允许基于实际阅读效果调整。

## 文件职责

- main.tex：文档类、配置调用、前言/正文/后记的组织。
- config/preamble.tex：宏包、字体、数学字体、参考文献和超链接。
- config/layout.tex：纸张、页边距、行距、标题、页眉页脚。
- config/boxes.tex：故事、概念、历史、思考、深入和现状提示框。
- chapters/：每章独立的正文文件。
- figures/chNN-*/：对应章节的插图源文件与导出文件。
- bibliography/references.bib：全书 BibLaTeX 数据库，章节使用独立 refsection。

## 编译命令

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

## 章节参考文献

每个章节在自己的 refsection 中编写，正文使用 \textcite{key} 或 \parencite{key}。章末调用 \chapterreferences。只作为延伸阅读的资料可使用 \nocite{key} 加入本章列表。

不要在章节中重新加载 BibLaTeX，也不要为每章复制一份独立 .bib 文件。

## 插图调用

- TikZ 原理图可直接写在章节中，也可保存在该章 figures/chNN-*/ 目录中作为独立源文件。
- 独立图形优先导出为 PDF/SVG 等矢量格式；需要位图时使用足够的分辨率。
- 正文引用图片时使用相对项目根目录的明确路径。
- 每幅图都应有 \label，正文使用 \cref 引用。
- 不把临时截图、未核查图片或来源不明图片放入正式正文。

## 常见问题

- **找不到字体：** 检查字体安装状态及 family name，确保 XeLaTeX 进程可以访问字体。
- **参考文献不显示：** 检查 cite key、BibLaTeX 条目和 Biber 是否执行。
- **中文字体突然变化：** 检查章节是否自行重定义字体或加载了冲突宏包。
- **插图找不到：** 检查相对路径、文件名大小写和文件是否已提交。
- **版面溢出：** 优先调整句子、图片宽度和段落结构，不要先压缩全书字号。

LaTeX 中间文件不提交到 Git。最终 PDF 可在本地生成；如需发布发行版，再另行决定是否将 PDF 作为 GitHub Release 附件或归档文件。
