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

教学推导：模 7 立方余数逐项核对；模 5 曲线点计数 7+1=8；无穷递降例子完整但不替代 n=4 原证明；二次和三次归一化曲线正有理点与正整数解等价；弗雷曲线仅在标准化反例假设下说明半稳定非模性质。五幅原理及逻辑图、一幅艺术概念插画均为原创。

本次初稿尚需正式字体 XeLaTeX/Biber 编译、图文视觉复核、科学复核和学生试读。未修改其他章正文或全局排版。

复核补充：费马留下的直角三角形面积定理与 n=4 的联系采用具体构造 (c⁴−a⁴, 2a²c², c⁴+a⁴)，面积 (ab²c)²。弗雷曲线使用交换项和符号变换后的标准化非零整数解（b 偶，a≡3 mod 4）。原始文献 Ribet 1990, Invent. Math. 100, 431–476, DOI 10.1007/BF01231195；LMFDB 32.a3（https://www.lmfdb.org/EllipticCurve/Q/32/a/3）给出对应模形式 32.2.a.a 的系数，加入 a5=-2 的真实例子。补充两篇 1995 年论文 DOI。第 3 章引用总数 14，全书 49 条。

## 首次正式字体编译与 PDF 复核（2026-12-10）

用户确认 48a99b1 版本本机编译无错误、无警告。提交 main(4).pdf，SHA-256: 6cbc986ededed6c19d9bc400f38969975f52dc903aba4aa89e207c78d6772e7d。全书 88 页，170 × 240 mm，9 种实际使用字体均嵌入；第三章书内 30–46 页（PDF 第 34–50 页）共 17 页。逐页渲染缩略检查，六幅图、表格、公式、深入框、中文交叉引用和参考资料均正常显示，无明显截断或溢出。第 43 页页首延续上一页英文引文，第 46 页参考文献尾页留白较多，部分深入框跨页；留待统稿优化，不强制填满页面。用户未另行上传完整日志，编译无警告依据用户确认。阶段性编译与视觉检查通过；科学逐项复核、学生试读和艺术插画升级仍待完成。
