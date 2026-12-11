# 第 1 章：π——一个永远写不完的数字

## 核心问题

圆周率是什么？为什么它的小数永远写不完，人类又如何不断提高计算精度？

## 开篇入口

从测量一个圆的周长与直径入手，让读者发现不同大小的圆共享同一个比例。

## 历史叙事主线

古代测圆需求 → 巴比伦与埃及近似值 → 阿基米德内接/外切多边形逼近 → 中国刘徽割圆术与祖冲之 → 无理数与超越数 → 级数和现代计算。

## 关键人物（初步名单）

阿基米德、刘徽、祖冲之、欧拉、兰伯特、林德曼。

正式写作时逐一核实姓名译法、年代、具体贡献和原始资料，不把人物名单直接写成正文。

## 知识分层

基础：圆周率定义、近似值和误差；深入：多边形逼近、无理数；再深入：超越数、级数、计算算法。

## 当前状态基线

π 的无理性和超越性已经证明；人类仍在计算更多位数。π 的数字是否满足正规性等问题尚未解决，不能把数字看起来无规律说成已经证明随机。

**核查要求：** 上述状态是选题阶段的写作基线，不是最终出版表述。正式撰写时必须重新查阅权威资料，记录核查日期，并区分定理证明、实验观测、理论解释和开放问题。

## 插图初步计划

圆的周长与直径；阿基米德割圆术；刘徽割圆术；π 的小数位与计算规模。

## 主要风险与核查重点

不要把“无限不循环”误说成“完全随机”；区分数值精度与数学证明；核查刘徽、祖冲之数据和年代。

## 章节写作建议

建议成稿篇幅：17—20 页（参考，允许在 12—30 页内按内容调整）。篇幅可根据样章阅读测试和内容需要调整。建议按“问题入口—历史背景—学者接力—难点解释—关键突破—当前进展—开放思考”的逻辑组织。

## 正文初稿与研究档案（2026-12-09）

本章叙事以“测量—严格夹逼—级数计算—数的本性—现代计算与未知”为线索，兼顾中、希、印和中亚数学史。开篇使用可复现测量建议，不虚构实测数据。正文覆盖 10 节，深层推导集中于深入框。新增 5 幅原理图、1 幅原创概念插画及 12 条参考资料。

| 时期 | 人物/来源 | 关键贡献及限制 |
|---|---|---|
| 古代 | 巴比伦、埃及 | 实用近似；埃及面积规则换算为 256/81，不倒置现代符号 |
| 公元前 3 世纪 | 阿基米德 | 96 边形，223/71 < π < 22/7；现代三角函数数值不冒充原始计算 |
| 263 年 | 刘徽 | 九章算术注释，内接多边形及面积误差思想；避免将不同史料中的具体边数混同 |
| 5 世纪 | 祖冲之 | 3.1415926 < π < 3.1415927，355/113 为分数近似而非上界内的精确值；《缀术》失传，不虚构具体算法 |
| 约 1400 年 | 马达瓦及喀拉拉学派 | 无穷级数；依据后续文献传统归属 |
| 15 世纪 | 卡希 | 多边形高精度计算 |
| 17–18 世纪 | 格雷戈里、莱布尼茨、梅钦 | 反正切级数及快速计算 |
| 1761/1768 | 兰伯特 | 无理性；区分获得结果与发表时间 |
| 1882 | 林德曼 | 超越性与尺规化圆为方不可能 |
| 1873 及后续 | 尚克斯 | 707 位公布结果，前 527 位正确 |
| 2025-11 | StorageReview / Micron | 吉尼斯官方记录页 314 万亿位；记录会变化，采用带日期的案例，不宣称无条件最新 |

### 核查来源及作用

- pi-history：MacTutor History of Mathematics，A history of Pi，https://mathshistory.st-andrews.ac.uk/HistTopics/Pi_through_the_ages/
- pi-mathworld：Eric W. Weisstein，Pi，https://mathworld.wolfram.com/Pi.html
- pi-liuhui：MacTutor History of Mathematics，Liu Hui，https://mathshistory.st-andrews.ac.uk/Biographies/Liu_Hui/
- pi-zuchongzhi：MacTutor History of Mathematics，Zu Chongzhi，https://mathshistory.st-andrews.ac.uk/Biographies/Zu_Chongzhi/
- pi-madhava：MacTutor History of Mathematics，Madhava，https://mathshistory.st-andrews.ac.uk/Biographies/Madhava/
- pi-lambert：MacTutor History of Mathematics，Johann Heinrich Lambert，https://mathshistory.st-andrews.ac.uk/Biographies/Lambert/
- pi-lindemann：MacTutor History of Mathematics，Ferdinand von Lindemann，https://mathshistory.st-andrews.ac.uk/Biographies/Lindemann/
- pi-formulas：Eric W. Weisstein，Pi Formulas，https://mathworld.wolfram.com/PiFormulas.html
- pi-normal：Eric W. Weisstein，Normal Number，https://mathworld.wolfram.com/NormalNumber.html
- pi-guinness：Guinness World Records，Most accurate value of pi，https://www.guinnessworldrecords.com/world-records/66179-most-accurate-value-of-pi
- pi-ycruncher：Alexander J. Yee，Records set by y-cruncher，https://www.numberworld.org/y-cruncher/records.html
- pi-nasa：NASA/JPL Education，How Many Decimals of Pi Do We Really Need?，https://www.jpl.nasa.gov/edu/news/how-many-decimals-of-pi-do-we-really-need/

吉尼斯新闻页标题出现 340 万亿而正文及独立记录页为 314 万亿，采用独立记录页并与 y-cruncher 记录交叉对照，不引用矛盾标题。NASA 页面 2026-03-04 更新；15 位精度仅用于文中指定导航及理想圆例子。正规性定义及未证状态依据 MathWorld 专题，并明确有限统计结果非证明。全部数学图为现代原创示意，不是古代原始图。正多边形表使用 n sin(π/n)、n tan(π/n)，部分和图按 4Σ(-1)^(k-1)/(2k-1) 计算。

### 验收状态

正文、图形、文献与研究记录已完成初稿；需 Windows 正式字体 XeLaTeX/Biber 完整编译、图文逐页检查、学生试读。参考文献与历史细节出版前再次核查。暂不更新其他章节正文或全局排版配置。

源码复核：6 个插图输入均存在，12 个引用键均在共享文献库中，正文环境配对通过；全书实际文献总数 35。当前审校环境虽有 XeLaTeX、latexmk 与 Biber，但未检测到正式字体族，不使用替代字体冒充正式版编译验证。实际编译及页数留待 Windows 本机验收。

## 首次正式字体 PDF 验收（2026-12-09）

用户提供 main(3).pdf（74 页，170 × 240 mm；SHA-256: 68b82a5165ed79d7b9d3923f40876e124cb3cf771aaa2e91e0a3268789826286），第一章书内第 2–16 页共 15 页，6 幅图、表格、数学公式、12 条参考资料正常显示，9 个实际使用字体均嵌入。逐页渲染检查通过，无明显截断；第 6 页非浮动图注触发用户截图所示 caption hypcap=true 警告，第 2、4、7、9 页交叉引用使用英文 figure。已改为局部 captionsetup type=figure 后使用 caption，并在全局设置中文图表交叉引用名称。独立 XeLaTeX/latexmk 最小测试（tcolorbox + caption + hyperref + cleveref）退出码 0、无警告且引用解析正常；不是正式全书编译。另润色计算机段落、缩短延伸阅读指引以减少孤行与文献尾页留白。修订后实际分页和完整编译日志待用户核查。历史插画升级、最终科学审校及学生试读仍待完成。

## 图注整改验收（2026-12-09）

用户确认拉取 9baa1c4 后重新编译无错误、无警告，同意进入第 3 章写作。第一章阶段性编译验收通过；修订版 PDF 与完整日志未另行提供，最终视觉复核、学生试读和统稿仍待完成。

## 后续 PDF 复核（2026-12-10）

main(4).pdf 中第一章书内 2–15 页，共 14 页；中文图引用正常，原先仅一条文献的尾页消除。正式版分页整改生效。


## 系统扩写（2026-12-10）

本轮在保留原有叙事结构的基础上，重点补足两个数学桥梁，并增加一个连接几何与概率的历史问题：

1. **刘徽的圆面积思想与误差控制**
   - 补充《九章算术》“半周乘半径”的圆面积关系及扇形交错排列的几何解释。
   - 用内接正多边形面积的极限关系推导 \(A=\pi r^2\)。
   - 以现代内接/外切多边形的面积夹逼式解释严格误差上界，并明确这只是现代教学补充，不冒充刘徽原文算法。
   - 更正刘徽的历史数值：正 192 边形计算给出约 3.14；更精细的分数为 \(3927/1250=3.1416\)，并谨慎说明现存史料没有完整保留修正步骤。祖冲之的 \(3.1415926<\pi<3.1415927\) 与 \(355/113\) 仍单独叙述。
2. **反正切级数的推导桥梁**
   - 从等比级数 \(1/(1+t^2)\) 出发，结合 \(\arctan x\) 的导数与积分，解释奇数分母的来源。
   - 对 \(x=1\) 的端点收敛作单独说明，不把 \(|x|<1\) 的逐项积分直接套用到端点。
   - 用倍角公式和两角差公式验证梅钦恒等式，解释小参数为何提高级数收敛速度。
3. **蒲丰投针**
   - 补充 1777 年历史背景、随机位置和方向的模型假设、相交条件、概率推导及用实验频率估计 \(\pi\) 的方法。
   - 明确随机的是投针位置与方向，不是圆周率数字；说明统计波动及方法效率限制。
4. **插图**
   - 新增圆扇形重排示意图和蒲丰投针几何示意图，均为原创 TikZ。
5. **资料**
   - 新增 Lam Lay-Yong 与 Ang Tian-Se 的中国古代圆测量研究，以及 MAA、MathWorld 的蒲丰投针资料。
   - 重新核对吉尼斯公开记录页，正文将 314 万亿位表述为页面当前列出的纪录，并保留纪录可能尚未即时更新的限制。

本轮不改变正式字体、字号、页面尺寸、行距或全局提示框样式。目标篇幅仍为 17—20 页，是否达到以用户单章编译后的实际 PDF 为准。

### 本轮新增资料

- Lam, Lay-Yong and Ang, Tian-Se, “Circle Measurements in Ancient China,” *Historia Mathematica* 13(4), 1986, pp. 325–340, DOI: 10.1016/0315-0860(86)90055-8。用于核查刘徽面积公式、192 边形计算、3.14 与 3.1416 的历史叙述，以及祖冲之方法已失传这一限制。
- Klyve, Dominic, “How to Calculate π: Buffon's Needle (Calculus Version),” Mathematical Association of America, 2022-05-23。用于核查布丰投针的 1777 年背景及几何概率教学推导。
- Weisstein, Eric W., “Buffon's Needle Problem,” MathWorld。用于交叉核查短针条件 \(\ell\leq d\)、相交概率 \(2\ell/(\pi d)\) 及统计估计的适用条件。

## 扩写版 PDF 视觉复核（2026-12-10）

main(3).pdf 共 28 页，本章 21 页（书内 2–22），8 图及 15 条文献正常显示，用户报告无错误、无警告。已逐页检查缩略图。原图 1.6 仅画近似矩形，修订为真实扇形交错排列；同时区分刘徽割圆论证与现代扇形拼图，并注明 3927/1250 记载归属存在历史讨论（Lam 与 Ang 1986）。布丰研究的原问题是相交概率，不是计算圆周率（MAA Convergence, DOI 10.4169/convergence20220501）。局部修订及参考文献分页待复编。

2026-12-10：用户确认局部整改后复验正常（all ok now）。未上传修订后 PDF，因此保留上一版 21 页作为已实测参考；最终图文及篇幅在统稿时复核。已进入第 4 章。


## R2 全面审查记录（2026-12-11，正文初审）

基线为取消扩写后的现有正文；仅记录问题，R4 集中修订。已阅读正文，复算表中 6—192 边形周长比（全部与六位小数一致）、投针 10000/3183≈3.1416902；倍边、面积夹逼、反正切、梅钦、无理性示例及投针公式的主要推导未发现错误。已注意正文区分真实史料与现代重建、随机实验与数学证明。

| 编号 | 等级 | 位置及问题 | 建议 | 状态 |
|---|---|---|---|---|
| CH01-001 | P2 | 反正切推导首次出现 sec y | 改写为 1/cos²y 或就地解释，不增专题 | 待修订 |
| CH01-002 | P2 | 反正切级数在绝对值小于 1 的区间逐项积分，尚未说明依据 | 一句说明固定紧区间上一致收敛，或复用有限等比余项；端点已有独立论证，保留 | 待修订 |
| CH01-003 | P3 | 循环小数反向证明仅示范纯循环 | 如需严谨性，简述混循环可先移位；不另加例题 | 可选 |

仍待 R3 史实、文献及纪录核查，插图源文件与最终 PDF 视觉复验；未标记全面审查通过。


## R3 逐条文献核查（2026-12-11，15条）

| 文献键 | 核查层次及结果 |
|---|---|
| pi-history | MacTutor 正文相关段：古代估值、阿基米德96边形上下界、梅钦100位、尚克斯707位及前527位正确；历史综述非原始著作。 |
| pi-mathworld | MathWorld 正文：定义、阿基米德界、Lambert 1761、Lindemann 1882及正规性未知；古埃及方法主要由pi-history支持。 |
| pi-liuhui | MacTutor 正文：263为后世文献所记，非注文自署日期；割圆及面积思路。 |
| pi-zuchongzhi | MacTutor 正文引《隋书》：3.1415926<π<3.1415927、355/113及22/7；实际算法重建不确定。 |
| pi-liu-lam-ang | ScienceDirect索引及香港科技大学存档 https://www.math.hkust.edu.hk/~machiang/education/enhancement/circle.pdf 实际查看印刷页327–330、333–336。1986,13(4),325–340。p327给192边形面积、157/50，3927/1250的修正过程未详细说明，原文提出以1536边形边长推算3072边形面积验证；p333–334讨论归属争议；p335–336有祖冲之方法重建限制与刘徽注文英译。未通读全部16页。 |
| pi-buffon-maa | 原旧站直接打开失败，但出版检索索引确认Klyve、Convergence May 2022、DOI 10.4169/convergence20220501；存在同站长链接及教学PDF索引。未读教学PDF，不能宣称该文全文支持。 |
| pi-buffon-mathworld | 正文公式(2)–(8)、(9)–(15)及历史段支持1733提出、1777刊载解答、独立均匀条件、短针相交概率。 |
| pi-madhava | MacTutor正文转述后世Yukti-Bhasa支持约1400年喀拉拉传统的反正切级数；保留历史归因边界。 |
| pi-lambert | MacTutor正文支持1768论文与有理弧度角正切定理；pi-history支持1761年证明。 |
| pi-lindemann | MacTutor正文支持1882超越性、精确尺规化圆为方不可能。 |
| pi-formulas | MathWorld式(92)–(93)及相关段明确Chudnovsky级数每项约14位。 |
| pi-normal | MathWorld正文及pi-mathworld支持正规数定义与π正规性尚未证明，有限统计不构成证明。 |
| pi-guinness | 官网当日列314万亿位、2025-11-18、110天、纪录不一定即时更新。 |
| pi-ycruncher | 2026-10-25更新的验证纪录表列314万亿位及110天，表中完成日期11-19，与Guinness相差一天；正文明确归因Guinness，保留，不强行统一。 |
| pi-nasa | NASA/JPL官网正文支持15位小数及直径640亿千米误差约1.5厘米；网页署名NASA/JPL Edu、刊载2022-10-24，2026-03-04更新说明称原文写于2016、作者Marc Rayman。 |

| 编号 | 等级 | 问题及必要修订 | 状态 |
|---|---|---|---|
| CH01-004 | P2 | 刘徽263年日期和3072边形历史叙述应更准确；明确后世记载约263、3072边形用于验证的原文提议、计算重建与争议归属，不把重建写成确定史实 | 待修订 |
| CH01-005 | P2 | pi-nasa date目前为更新日期，补刊载日期、原文作者及更新说明；pi-buffon-maa旧URL本轮访问失败，核查可用稳定入口或保留DOI与替代链接，不能断言永久失效 | 待修订 |

15条均有来源定位或出版记录；已核查可取得的相关段落，MAA全文仍待核，Lam–Ang仅检查上述页；不标记为全部全文终审。
