# 第 3 章：费马大定理——困扰数学家三百多年的问题

## 核心问题

为什么勾股定理的整数解无法简单推广到更高次幂？

## 开篇入口

从 3²+4²=5² 出发，寻找三次方或更高次方的类似整数关系。

## 历史叙事主线

勾股定理和整数解 → 费马批注 → 欧拉等人的特殊情形 → 热尔曼与库默尔 → 椭圆曲线和模形式 → 怀尔斯的证明与修补。

## 关键人物（初步名单）

费马、欧拉、索菲·热尔曼、库默尔、谷山丰、志村五郎、弗雷、里贝、怀尔斯、泰勒。

正式写作时逐一核实姓名译法、年代、具体贡献和原始资料，不把人物名单直接写成正文。

## 知识分层

基础：平方数和勾股数；深入：指数与整数方程；再深入：椭圆曲线、模形式和模性思想。

## 当前状态基线

费马大定理已经证明。应说明怀尔斯证明所需的关键模性结果，不应简化成“他证明了整个谷山—志村猜想”。

**核查要求：** 上述状态是选题阶段的写作基线，不是最终出版表述。正式撰写时必须重新查阅权威资料，记录核查日期，并区分定理证明、实验观测、理论解释和开放问题。

## 插图初步计划

勾股数；不同幂次曲线；椭圆曲线示意；数学思想接力时间线。

## 主要风险与核查重点

费马是否真的拥有完整证明并不确定；不可把复杂证明伪装成几步初等推导；准确区分各学者贡献。

## 章节写作建议

建议成稿篇幅：21—25 页（参考，允许在 12—30 页内按内容调整）。篇幅可根据样章阅读测试和内容需要调整。建议按“问题入口—历史背景—学者接力—难点解释—关键突破—当前进展—开放思考”的逻辑组织。

## 正文初稿与研究记录（2026-12-09）

叙事路线：勾股数 → 费马批注 → 指数归约与无穷递降 → 热尔曼的辅助质数 → 库默尔的分解思想 → 椭圆曲线、有限域点计数与模形式 → 弗雷、塞尔、里贝与怀尔斯的反证路线 → 1993 年缺口、1994 年修补及 1995 年发表 → 2001 年完整模性定理。正文不将现代证明伪装为初等证明。

### 来源与核查事项

- fermat-babylon：MacTutor History of Mathematics，Babylonian Pythagoras，https://mathshistory.st-andrews.ac.uk/HistTopics/Babylonian_Pythagoras/
- fermat-zhoubi：MacTutor History of Mathematics，Chinese mathematics，https://mathshistory.st-andrews.ac.uk/HistTopics/Chinese_overview/
- fermat-history：MacTutor History of Mathematics，Fermat's last theorem，https://mathshistory.st-andrews.ac.uk/HistTopics/Fermat%27s_last_theorem/
- fermat-mathworld：Weisstein, Eric W.，Fermat's Last Theorem，https://mathworld.wolfram.com/FermatsLastTheorem.html
- fermat-germain：MacTutor History of Mathematics，Sophie Germain，https://mathshistory.st-andrews.ac.uk/Biographies/Germain/
- fermat-wiles-bio：MacTutor History of Mathematics，Andrew Wiles，https://mathshistory.st-andrews.ac.uk/Biographies/Wiles/
- fermat-abel：The Abel Prize，2016: Sir Andrew J. Wiles，https://abelprize.no/abel-prize-laureates/2016
- fermat-abel-intro：Harkness, Timandra，An introduction to the laureate's work，https://abelprize.no/page/introduction-laureates-work-timandra-harkness
- fermat-bsd：Clay Mathematics Institute，Birch and Swinnerton-Dyer Conjecture，https://www.claymath.org/millennium/birch-and-swinnerton-dyer-conjecture/
- Wiles (1995), Annals 141(3), 443–551：https://annals.math.princeton.edu/1995/141-3/p01
- Taylor & Wiles (1995), Annals 141(3), 553–572：https://annals.math.princeton.edu/1995/141-3/p02
- Breuil, Conrad, Diamond & Taylor (2001), JAMS 14(4), 843–939，DOI 10.1090/S0894-0347-01-00370-8。

史实限制：费马约 1637 年批注，1670 年身后刊载，完整一般证明未见可靠证据；四次幂由费马关于直角三角形面积不能为平方数的结论推出，正文给出具体代数构造；欧拉三次幂论证有可修补缺口；热尔曼的第一种情形不能写成所有解均排除；库默尔的正规质数不是十进制正规数。1986 年里贝结果、1993 年宣布、1994 年修补、1995 年论文发表应区分。2001 年全部有理数椭圆曲线的模性不是怀尔斯 1995 年单独证明的范围。第 3 章对 BSD 仅作关联主题介绍，不新增未核实的解决状态断言。

教学推导：模 7 立方余数逐项核对；模 5 曲线点计数 7+1=8；无穷递降例子完整但不替代 n=4 原证明；二次和三次归一化曲线正有理点与正整数解等价；弗雷曲线仅在标准化反例假设下说明半稳定非模性质。六幅原理及逻辑图、一幅艺术概念插画均为原创。

本次初稿尚需正式字体 XeLaTeX/Biber 编译、图文视觉复核、科学复核和学生试读。未修改其他章正文或全局排版。

复核补充：费马留下的直角三角形面积定理与 n=4 的联系采用具体构造 (c⁴−a⁴, 2a²c², c⁴+a⁴)，面积 (ab²c)²。弗雷曲线使用交换项和符号变换后的标准化非零整数解（b 偶，a≡3 mod 4）。原始文献 Ribet 1990, Invent. Math. 100, 431–476, DOI 10.1007/BF01231195；LMFDB 32.a3（https://www.lmfdb.org/EllipticCurve/Q/32/a/3）给出对应模形式 32.2.a.a 的系数，加入 a5=-2 的真实例子。补充两篇 1995 年论文 DOI。第 3 章引用总数 21，全书 87 条。

## 首次正式字体编译与 PDF 复核（2026-12-10）

用户确认 48a99b1 版本本机编译无错误、无警告。提交 main(4).pdf，SHA-256: 6cbc986ededed6c19d9bc400f38969975f52dc903aba4aa89e207c78d6772e7d。全书 88 页，170 × 240 mm，9 种实际使用字体均嵌入；第三章书内 30–46 页（PDF 第 34–50 页）共 17 页。逐页渲染缩略检查，六幅图、表格、公式、深入框、中文交叉引用和参考资料均正常显示，无明显截断或溢出。第 43 页页首延续上一页英文引文，第 46 页参考文献尾页留白较多，部分深入框跨页；留待统稿优化，不强制填满页面。用户未另行上传完整日志，编译无警告依据用户确认。阶段性编译与视觉检查通过；科学逐项复核、学生试读和艺术插画升级仍待完成。


## 系统扩写（2026-12-10）

本轮保留原章节主线，针对初稿的知识跳跃补足可核查的推导与概念桥梁：

1. **四次幂与无穷递降：** 完整重建“本原勾股数组参数化 → 面积的四个互质因子必须分别为平方 → 构造斜边更短、面积仍为平方数的新直角三角形”的证明；再将 $a^4+b^4=c^4$ 构造成面积为 $(ab^2c)^2$ 的整数直角三角形，明确推出 $n=4$ 不可能。
2. **欧拉指数 3：** 说明欧拉恒等式的正向构造及其逆向推理缺口，解释“构造出一类解”不等于“证明所有解都属于这一类”。
3. **索菲·热尔曼：** 明确区分第一种情形 $p\nmid abc$ 与第二种情形 $p\mid abc$；用 $p=5,q=11$ 的非零五次幂余数 $\{1,10\}$ 展示辅助质数条件；交代热尔曼对 $p<100$ 第一种情形的贡献、勒让德扩展至 $p<197$，以及辅助质数无限供应问题和指数 5 第二种情形的后续解决。
4. **库默尔：** 从单位根分解 $a^p+b^p$ 进入分圆整数；区分元素唯一分解与理想唯一分解；说明正规质数的伯努利数判别，并提醒“不正规”只表示该判别方法不适用。
5. **椭圆曲线：** 增加弦切法和有理点群结构的具体例子，使用 $y^2=x^3-2x$ 上 $P=(2,2)$、$Q=(-1,1)$，计算 $P+Q=(-8/9,-28/27)$；新增图 3.7。
6. **模性与怀尔斯：** 把有限域点数系数、模形式傅里叶系数、伽罗瓦表示三者联系起来；补充里贝降层结果为何排除弗雷曲线，以及怀尔斯—泰勒的 $R=T$ 思想。现代证明仍以逻辑路线解释，不伪装成初等完整证明。

### 新增与复核资料

- Edwards, *Fermat's Last Theorem: A Genetic Introduction to Algebraic Number Theory*（1977），作为费马四次幂与代数数论的系统参考。
- Laubenbacher 与 Pengelley，Sophie Germain 手稿和辅助质数计划，arXiv:0801.1809（2010 版本）。
- Archive of Formal Proofs，Benoît Ballenghien，Sophie Germain's Theorem（2025-04-09），用于交叉核对辅助质数定理条件。
- MacTutor：Kummer 传记；John Derbyshire, *Unknown Quantity*, “Lady of the Rings”（2006），用于核对理想数、正规质数和代数数论背景。
- Ben Lynn / Stanford：Elliptic Curves: Group of Points，用于核对弦切加法。
- Rubin 与 Silverberg（1994），*A Report on Wiles' Cambridge Lectures*，用于非专家层次解释伽罗瓦表示和模性证明。
- Wiles（1995）、Taylor–Wiles（1995）、Ribet（1990）及 Breuil–Conrad–Diamond–Taylor（2001）原始论文继续作为现代证明链的核心依据。
- Clay Mathematics Institute 的 BSD 专题页在 2026-12-10 复核，仍将 BSD 列为未解决问题。

图形新增一幅可编辑弦切法 TikZ 图；全部图形源文件及说明保存在 figures/ch03-fermat/。扩写源码完成，尚待 Windows 正式字体 XeLaTeX/Biber 编译、逐页 PDF 视觉复核、科学逐项复核和 10—14 岁读者试读。实际页数以新 PDF 为准，21—25 页仅为参考。


## R2 全面审查记录（2026-12-11，正文初审）

已分段审阅正文。指数归约、本原勾股数组、无穷递降的构造与四次幂归约、欧拉恒等式、单位根分解、非唯一分解例、椭圆曲线点数与点加法等主要公式初审；模 11 五次幂余数表逐项复算一致。现代模性证明仅核查逻辑骨架，不声称复现原证明。

| 编号 | 等级 | 位置及问题 | 建议 | 状态 |
|---|---|---|---|---|
| CH03-001 | P2 | 正规质数的定义与伯努利数判别混述 | 区分定义与奇质数的等价判别 | 源码已修订，待编译复验 |
| CH03-002 | P1 | 点加法没有给出互逆点及竖直切线情形 | 补 P+(-P)=O，y=0 时 2P=O；不新增专题 | 源码已修订，待编译复验 |
| CH03-003 | P2 | 扭点的代数闭包底域表达略简略 | 明确 Q 的代数闭包 | 源码已修订，待编译复验 |
| CH03-004 | P2 | R=T 段“R 中的一个点”易误解为环元素 | 解释为相应变形环到系数环的映射，保持证明路线级别 | 源码已修订，待编译复验 |
| CH03-005 | P1 | 面积推导前文字称“三边相乘的一半”，与正确公式 XY/2 矛盾 | 改为“两条直角边乘积的一半” | 源码已修订，待编译复验 |
| CH03-006 | P2 | 递降证明末尾称最初选择斜边最短者，开头未明确选择 | 在归约至本原三角形后明确取最小斜边 | 源码已修订，待编译复验 |
| CH03-007 | P1 | 热尔曼辅助质数例中“排除这种可能”可能误解为无条件排除 11 整除某项 | 明确仅在第一种情形的假设下导出矛盾；R3 核查原定理与历史归因 | 源码已修订，待编译复验 |
| CH03-008 | P2 | 欧拉逆向论证中“每一个满足条件的 P,Q”未列出具体互质等条件 | 不宣称任意 P,Q 的逆向命题成立，说明需要满足证明中的额外条件，R3 核查史料 | 源码已修订，待编译复验 |

尚待历史事实、原始文献支持程度、全部图源及最终 PDF 复验。


## R3 逐条文献核查（2026-12-11，21条）

| 文献键 | 核查层次及结果 |
|---|---|
| fermat-babylon | MacTutor历史专题已定位，支持巴比伦泥板勾股数组史；不把泥板用途的现代解释当成已证事实。 |
| fermat-zhoubi | MacTutor Chinese overview正文支持《周髀》勾股规则，具体勾三股四弦五宜用原文或可靠译注补证；MAA专题提供图版与Cullen译本线索。 |
| fermat-history | MacTutor正文支持1670出版批注、无穷递降、Euler 1753声明及1770论证缺口、Germain与Legendre范围及1825指数5。批注估年约1630与正文约1637有差异。 |
| fermat-mathworld | MathWorld专题页面已定位，未找到1637的直接证据；不依靠该条确定批注年份。 |
| fermat-germain | MacTutor传记页面已定位，热尔曼数论研究背景；具体定理条件以下原文与形式化资料为准。 |
| fermat-wiles-bio | MacTutor传记页面，支持1995证明及2016 Abel奖；详细时间线交叉核对1994综述及Abel材料。 |
| fermat-abel | Abel奖官网2016得主页，支持奖项及模性工作。 |
| fermat-abel-intro | Abel奖Harkness介绍页已定位；具体模性发展归因须与专业论文/综述结合。 |
| fermat-bsd | CMI问题页已定位；前沿状态出版前重核。 |
| fermat-wiles | Annals 141(3),1995 DOI 10.2307/2118559，期刊页无摘要，未取得全文；配合Abel资料支持半稳定模性成果。 |
| fermat-taylor | Annals 141(3),553–572,1995 DOI 10.2307/2118560，期刊页无摘要；未通读原文。 |
| fermat-full-modularity | DOI直接访问失败；AMS PDF检索、Harvard与KCL机构库确认2001 JAMS 14(4),843–939，后续数学综述支持有理数域全部椭圆曲线模性；未通读原证明。 |
| fermat-lmfdb | LMFDB 32.a3 数据页实际读取，方程y²=x³−x，模形式32.2.a.a，q展开q−2q^5−3q^9+6q^13+2q^17+O(q^20)与正文一致；该教学曲线本身并非半稳定。 |
| fermat-ribet | DOI访问失败，作者Berkeley出版表及数学文献目录确认1990 Inventiones 100(2),431–476；原文PDF检索可见降层内容，但未读取完整技术证明。 |
| fermat-germain-manuscripts | arXiv:0801.1809 v3原文相关3.2.3、3.3.1、5.1、7.2节；正式Historia Mathematica 37 (2010),641–692, DOI 10.1016/j.hm.2009.12.002。明确第一情形与整套计划不同；p=3仅7、13满足无相邻非零立方剩余条件，作者证明q>13失败；Legendre范围原研究写p≤197，MacTutor写小于197。 |
| fermat-germain-afp | Archive of Formal Proofs 2025-04-09 摘要与会话目录支持第一情形定理及辅助质数推广，未运行Isabelle核验。 |
| fermat-kummer-bio | MacTutor传记页面，支持理想数贡献。 |
| fermat-kummer-derbyshire | National Academies在线书第12章Lady of the Rings已定位，书名Unknown Quantity: A Real and Imaginary History of Algebra；未通读全章。 |
| fermat-elliptic-group | Ben Lynn讲义正文明确无穷远零元和P+(-P)=O，支持已登记CH03-002；其开头有限群说法针对有限域，不推广到Q。 |
| fermat-wiles-survey | 1994 Bull AMS 31(1),15–38及arXiv:math/9407220原文开头；是1993报告的说明，明确尚有缺口，不能独立支持1994最终修补过程。 |
| fermat-edwards | Springer书目1977 GTM50、作者及纸本入口，未取得递降/Euler相关章节全文。 |

补充CH03-007/008依据：AFP摘要与Laubenbacher/Pengelley原文明确第一情形前提，不能无条件排除辅助质数整除某一项；MacTutor明确Euler逆命题缺口，不以简单举例替代所需额外条件。

| 编号 | 等级 | 问题及必要修订 | 状态 |
|---|---|---|---|
| CH03-009 | P2 | 费马批注约1637与现引MacTutor约1630不一致；《周髀》具体3-4-5实例需直接史料 | 批注改为17世纪30年代或注明估年，补可靠原文/译注支持勾股实例 | 源码已修订，待编译复验 |
| CH03-010 | P1 | 热尔曼整体计划失败段仅说未证明无限供应，遗漏已有明确反例：p=3的无相邻剩余条件仅q=7,13满足；与第一情形只需一个合格辅助质数不同 | 充分重写现有相关段落，明确两种目标、p=3限制；Legendre边界依原研究改为至197（含），不必增加新专题 | 源码已修订，待编译复验 |
| CH03-011 | P2 | Germain手稿论文仍按预印本著录；Derbyshire章节缺母书信息 | 更新正式期刊元数据和书籍章节字段，保留现有引用键 | 源码已修订，待编译复验 |
| CH03-012 | P2 | 1994 Cambridge lectures综述在R=T段和1994最终修补资料并列，证据时间范围容易混淆 | 区分1993报告的证明思路与1995正式论文的最终修补，核对正式原文适用段落，必要时替换/补充权威说明 | 源码已修订，待编译复验 |

21条均已定位或交叉核对，未通读多部书籍和专业原论文；上述具体未核验范围仍需在R3或修订前补足，不声称全章文献终审通过。


## R4 第一批：P1 科学性问题集中修订（2026-12-12）

处理编号：CH03-002、CH03-005、CH03-007、CH03-010。补全椭圆曲线弦切加法，包括非竖直切线斜率、互逆点、纵坐标为零及零元；纠正三角形面积文字；热尔曼例明确第一种情形假设，重写整体计划与失败机制。Laubenbacher–Pengelley arXiv:0801.1809v3 §3.2.3、§3.3.1 支持 p=3 时仅 q=7,13 满足非相邻条件及勒让德 p≤197；保留原有引用键。未独立重建完整热尔曼定理或椭圆曲线群结合律证明。

状态：源码修订完成，待后续正式 XeLaTeX/Biber 编译、图文及跨章复验；其他编号保留原状态。


## R4 第二批：第1—3章剩余问题修订（2026-12-12）

- CH03-001：区分分圆域类数定义与伯努利数等价判别，补类数直观解释。
- CH03-003：明确扭点定义于有理数域的代数闭包，并与绝对伽罗瓦群衔接。
- CH03-004：将R中的点解释为变形环到适当系数环的环同态，说明经R与T同构的模性提升条件。
- CH03-006：在递降起点明确从假想本原三角形中选择斜边最短者。
- CH03-008：明确Euler逆向步骤依赖原问题的互质性等附加条件，不从恒等式推出任意整数对都可反构造。
- CH03-009：费马批注改为17世纪30年代估计；《周髀算经》勾三股四弦五用中国哲学书电子化计划四部丛刊本卷上原文支撑：https://ctext.org/zhou-bi-suan-jing/juan-shang/zh 。
- CH03-011：Germain手稿论文补正式Historia Mathematica 37(4),641–692及DOI；Derbyshire改为书籍章节并补母书书名。
- CH03-012：1994综述明确用于1993报告思路，最终修补以1995年两篇正式论文为准，不声称完整重建专业证明。

上述问题均已落实至正文和/或共享参考文献库，待正式编译、图文及相关论述复验。R3记录的访问限制仍然有效；本批不宣称完整专业证明复现，不调整编译范围。
