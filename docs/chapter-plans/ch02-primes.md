# 第 2 章：质数——数字世界隐藏着什么规律？

## 核心问题

质数如何分布？它们看似不规则的出现是否存在深层规律？

## 开篇入口

观察质数序列 2、3、5、7、11……，感受它们既有规律又难以预测的特点。

## 历史叙事主线

欧几里得证明质数无穷 → 埃拉托斯特尼筛法 → 欧拉乘积公式 → 高斯对质数分布的观察 → 素数定理 → 黎曼 ζ 函数与黎曼猜想 → 现代研究。

## 关键人物（初步名单）

欧几里得、埃拉托斯特尼、欧拉、高斯、黎曼、哈代、阿达马、德·拉·瓦莱·普桑。

正式写作时逐一核实姓名译法、年代、具体贡献和原始资料，不把人物名单直接写成正文。

## 知识分层

基础：质数、合数、筛法；深入：质数计数函数和素数定理；再深入：ζ 函数、复数零点与黎曼猜想。

## 当前状态基线

素数定理已证明；2026-11-20 宣布黎曼猜想形式化证明并有独立机器核验记录，CMI 2026-12-04 声明强调后续理解和评价。哥德巴赫猜想、孪生质数等作为相关路线补充，不在本章展开完整历史。

**核查要求：** 上述状态是选题阶段的写作基线，不是最终出版表述。正式撰写时必须重新查阅权威资料，记录核查日期，并区分定理证明、实验观测、理论解释和开放问题。

## 插图初步计划

数轴上的质数；筛法步骤；质数计数函数与近似曲线；黎曼猜想概念图。

## 主要风险与核查重点

不要称质数分布为真正随机；避免把黎曼猜想写成已证事实；区分计算验证与一般性证明。

## 章节写作建议

建议成稿篇幅：22—26 页，允许在 12—30 页内调整。篇幅可根据样章阅读测试和内容需要调整。建议按“问题入口—历史背景—学者接力—难点解释—关键突破—当前进展—开放思考”的逻辑组织。

## 样章实现与资料核查（2026-12-09）

- 欧几里得《几何原本》IX.20：https://www.euclids-elements.org/elements/books/bookIX/propositions/propIX20/
- 数论历史： https://mathshistory.st-andrews.ac.uk/HistTopics/Prime_numbers/
- 黎曼 1859 手稿： https://www.claymath.org/collections/riemanns-1859-manuscript/
- 函数与零点： https://dlmf.nist.gov/25.2 、 https://dlmf.nist.gov/25.10
- 2021 年严格有限范围计算： https://doi.org/10.1112/blms.12460
- 2026 年形式化证明核验记录： https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/
- CMI 2026-12-04 声明： https://www.claymath.org/news/millennium-prize-problems-update/
- 大奖规则： https://www.claymath.org/millennium-problems/rules/
- 三元哥德巴赫： https://arxiv.org/abs/1312.7748

将机器核验与数学界理解、广泛接受、正式授奖区分开。正式出版前再次核查，不将 2021 年结果称为最新计算纪录。2026 年证明的技术路线暂不讲解，避免在理解与研究仍在推进的阶段给出不准确的解释。

已完成样章第一稿、5 幅矢量图及 BibLaTeX 条目。艺术插画、实机编译、实际页数和试读尚待验收。读者延伸阅读优先推荐 MacTutor 质数史（英文，适合在教师帮助下阅读）及 CMI 黎曼手稿（有数学兴趣的读者可选读）；DLMF 和论文供进阶参考。

## 第二轮审校（2026-12-09）

- 已重查 CMI 12 月 4 日声明、滑铁卢大学 11 月 21 日与 26 日独立核验记录、DLMF 25.10、Platt–Trudgian 2021（53:792–797）及 Helfgott 2013。将 CMI 声明准确表述为对严格人类理解与广泛接受的强调，而非正式认定或授奖。
- 补充欧拉乘积的具体例子、自然对数与指数的关系、黎曼研究动机及零点例子；临界线图增加虚部刻度。短栏允许自然分页。
- 用户提供的正式字体 PDF（61 页，修订前）第 4–17 页为本章，实际字体和纸张尺寸符合规范。修订后需再次编译和试读。

## 系统扩写（2026-12-10）

按用户确认的新篇幅与写作标准，增加模六筛选、任意长合数段、欧拉质数倒数和发散证明、巴塞尔问题、对数积分与误差、复数旋转、解析延拓例子、切比雪夫函数和显式公式、黎曼猜想的误差意义、陈景润与孪生质数、梅森质数及 RSA 教学例。保留黎曼主线。新增 7 幅科学图和 9 条来源，图中假想零点不冒充真实零点；精确计数由筛法枚举，对数积分通过变量代换后复合 Simpson 数值计算。核查 CMI 12 月 4 日公告及 Waterloo 核验记录，仍区分机器核验、人类理解与正式评奖。

新增资料：DLMF 25.6、6.16、25.16；Davenport, Multiplicative Number Theory 第三版（显式公式）；陈景润 1973，Scientia Sinica 16, 157–176；张益唐 2014 Annals 179, 1121–1174；Polymath arXiv:1407.4897；GIMPS 2024-10-21 公告；RSA 1978 DOI 10.1145/359340.359342。陈景润的定理限于充分大的偶数，246 是有界间隔成果而非孪生质数证明，梅森质数案例不是无日期纪录断言。RSA 玩具例子 7^3 mod 55 =13，13^27 mod 55=7。

扩写后正式字体 PDF、页数与编译日志仍待本机验收；最终科学审校与学生试读待完成。

复核补充：数值表中 L(1000000)≈78626.5，误差≈129；Davenport 第三版以 2000 年纸本 ISBN 978-0-387-95097-6 和出版社页面引用（避免第二版电子 DOI 混用）。滑铁卢大学页面已提供 12 月 9 日更新的人类可读研究指南，正文记录其尚未完整文字推导的边界。微调临界线图标签，局部密度矩形覆盖 2–22；简化波形图源码。未完成正式字体编译。

## 扩写版 PDF 复核（2026-12-10）

用户提交 main.pdf，全书 113 页，本章书内 16–41 页（PDF 第 20–45 页）共 26 页，达到建议 22–26 页；13 幅图和 21 条文献条目正常显示。检查本章全部页面的缩略渲染与文本，未见明显截断、缺图或未解析引用标志。第 16 页长标题、21 页跨页工具箱末行、27 页浮动表图间留白、30–31 和 32–33 页深入框跨页及 41 页参考资料尾页留白列入统稿处理。完整编译日志未提供，最终科学审校、逐条文献核验及学生试读待完成。详细 PDF 基线与 SHA-256 见 docs/SAMPLE_REVIEW.md。阶段性 PDF 视觉初审通过，下一章扩写第 8 章。


## R2 全面审查记录（2026-12-11，正文初审）

完整正文分段读取。欧几里得、筛法、连续合数、质数倒数和发散、复指数、交错级数延拓、切比雪夫函数及显式公式、黎曼猜想条件误差界等论证初审未发现实质错误。独立复算对数积分表（五行、保留一位小数全部一致），RSA 7³ mod 55=13、13²⁷ mod 55=7；梅森指数 136279841 对应 41024320 位十进制数字。

| 编号 | 等级 | 位置及问题 | 建议 | 状态 |
|---|---|---|---|---|
| CH02-001 | P2 | 复数向量叠加解释出现在 ζ 级数定义前，未立即限定收敛范围 | 补明仅在实部大于 1 时可直接作原级数求和，保留后续解析延拓 | 源码已修订，待编译复验 |
| CH02-002 | P2 | 欧拉平方倒数乘积说明唯一出现，未明确有限乘积极限依据 | 简述正项部分和逐渐覆盖且平方倒数级数收敛 | 源码已修订，待编译复验 |
| CH02-003 | P2 | 孪生质数段“是否总能找到一对”未明确无穷性 | 改为“是否存在无穷多对相差 2 的质数” | 源码已修订，待编译复验 |

提前核对 CMI 2026-12-04 声明全文（https://www.claymath.org/news/millennium-prize-problems-update/）及 Rubinstein 的 Waterloo 页面（https://math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/）。支持 11-20 宣布、11-21 核验、11-25 缩短版、11-26 核验、12-09 原始研究指南更新及其尚依赖形式化证明的叙述。12-11 缩短版研究指南再次修订，A/B/C 三个关键定理仍依赖形式化证明。现有正文区分机器核验、理解和授奖，暂不改写；出版前统一复核。仅核查公开声明及核验记录，未亲自运行 Lean 或重建证明。R3 仍须逐条核验文献及原始核验材料，R7 图文复验待完成。


## R3 专项核查：黎曼猜想（2026-12-11）

核查对象为现有“今天，我们走到了哪里？”及有限零点核验段，未修改正文。原始与交叉来源：

| 现有文献键或补充来源 | 本轮核查范围与结论 |
|---|---|
| platt2021 | Wiley 期刊页元数据及摘要，DOI 10.1112/blms.12460，2021、53(3):792–797 一致；支持虚部 0<γ≤3×10^12 的严格有限范围核验，不是零点个数或一般证明。未复现计算。 |
| waterloo-rh2026 | https://math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/ 原始研究网页及 https://mrubinst.github.io/grh-lean-verification/ 核验记录。支持 11-20 宣布、11-21 原版四项机器核验完成、11-25 缩短版、11-26 缩短版全部核验通过。12-09 原版指南265页、12-11 缩短版指南57页；后者 A/B/C 三个定理仍依赖形式化证明。未通读指南全文或重跑 Lean。 |
| Alpöge 原始声明（补充） | https://alpo.ge/remark.pdf 第1页截图及文本，作者宣布与 Claude 合作取得形式化证明；此为作者声明，不作为独立验证。 |
| Lean FRO / Mathlib Initiative（补充） | https://leanprover-community.github.io/blog/posts/riemann-hypothesis/ ，2026-11-21 联合声明全文，确认标准 Mathlib 命题与证明吻合、多方编译和独立内核接受，明确对证明正确性有充分信心。 |
| Sutherland 原版及缩短版核验（补充） | https://math.mit.edu/~drew/grh/ 与 https://math.mit.edu/~drew/shortgrh/ ：核验报告；原版页面11-27更新，标准三公理、独立内核及沙箱重建；GRH 范围仅 Dirichlet L 函数，不能外推为所有 L 函数。未复现。 |
| cmi-rh、cmi-update2026、cmi-rules | CMI 问题页、12-04公告、规则网页全文/相关段落；问题标记 Active，公告确认形式核验公告的历史意义、强调严格人类理解；规则网页列合规发表、至少两年及广泛接受三个条件。Active/未授奖并不否定机器证明。 |

| 编号 | 等级 | 位置及问题 | 建议 | 状态 |
|---|---|---|---|---|
| CH02-004 | P2 | 现状段主要依赖 Rubinstein 和 CMI，缺少 Lean/Mathlib 联合声明这一直接核验依据；核查日期仍为12-10 | R4 最小补充联合声明及必要文献，更新日期和12-11指南状态；不展开证明路线，不弱化机器核验证据，也不称已获CMI正式认可 | 源码已修订，待编译复验 |

本专项未发现需要撤回现有核心叙述的依据。其余第2章文献尚待逐条审查。


## R3 逐条文献核查（2026-12-11，21条，含前沿专项复用）

| 文献键 | 核查层次及结果 |
|---|---|
| euclid-ix20 | 原文英译及说明：任何有限质数集合外仍有质数，正文现代反证重述正确。 |
| mactutor-primes | 数学史正文，支持欧几里得、筛法、欧拉及素数分布历史背景；非原始著作。 |
| nist-zeta | DLMF 25.2正文：定义、Re s>1、延拓及Euler乘积。 |
| primes-zeta-values | DLMF 25.6.1明确ζ(2)=π²/6。 |
| primes-log-integral | DLMF 6.16.5直接支持RH条件下li(x)-π(x)=O(sqrt(x) ln x)，正文用从2开始的积分相差常数。 |
| cmi-manuscript | CMI 1859手稿馆藏页面已定位；未逐页阅读德文手稿。 |
| primes-explicit | DLMF 25.16.1/.3支持ψ定义与PNT等价；.2为带渐近余项的表达，并非书中完整精确式。 |
| primes-explicit-book | Springer纸本目录与元数据，Davenport第三版2000 ISBN 9780387950976，未取得精确公式所在正文页。补充数学家John Baez资料 https://math.ucr.edu/home/baez/mathematical/riemann_explicit_formula/explicit_formulas.html 的检索正文支持von Mangoldt精确式；精确出处及截断约定仍需落实。 |
| nist-zeros | DLMF 25.10正文支持1896零点排除、临界带和平凡零点；Hardy 1914历史另可核对期刊综述Hardy's legacy to number theory及Princeton教材检索段。 |
| cmi-rh、platt2021、waterloo-rh2026、cmi-update2026、cmi-rules | 共5键复用R3第一批核查，具体证据及限制见前节，本轮未再次重跑或重复全文核查。 |
| primes-chen | MacTutor作者出版表及传记 https://mathshistory.st-andrews.ac.uk/Extras/Chen_Jingrun_publications/ 、MathWorld Chen's Theorem支持1966及1973、16:157–176及充分大偶数结论；未取得1973全文，题名不同索引有large/larger差异，保留原有可靠来源用法待正式记录核实。 |
| mactutor-goldbach | 词条支持1742通信及现代二元表述，正文用现代形式已区别历史。 |
| helfgott2013 | arXiv:1312.7748 v1 2013-12-30、v2 2014-01-17摘要确认每个大于5的奇数为三个质数和；未复现证明。 |
| primes-zhang | Annals正式页摘要：liminf间隔<7×10^7，179(3):1121–1174, DOI 10.4007/annals.2014.179.3.7。 |
| primes-polymath | arXiv:1407.4897 v4摘要与Springer正式页确认无条件H1≤246；Research in the Mathematical Sciences 1,12 (2014), DOI 10.1186/s40687-014-0012-7。 |
| primes-gimps | 2024-10-21项目公告，10-12发现，指数136279841及41024320位一致。 |
| primes-rsa | DOI直接访问失败；作者MIT出版表与DBLP确认1978 CACM 21(2),120–126，作者Leonard M. Adleman；MIT有原始论文PDF检索记录，未通读全文。 |

| 编号 | 等级 | 问题及必要修订 | 状态 |
|---|---|---|---|
| CH02-005 | P2 | 精确ψ公式引用DLMF只支持渐近式；补精确式、端点平均与对称求和的直接出处，注明von Mangoldt对黎曼思想的严格发展；保留正确公式 | 源码已修订，待编译复验 |
| CH02-006 | P2 | Hardy 1914历史贡献段缺直接引文；1742通信的引文置于三元猜想段末 | 补足可靠史料及移动或增加对应引用，避免含混支持关系 | 源码已修订，待编译复验 |
| CH02-007 | P2 | Polymath已正式发表，Zhang缺DOI，RSA缺期号、Adleman中间名 | 按上述元数据更新，保留引用键及arXiv标识 | 源码已修订，待编译复验 |

21条来源定位/核查完成第一轮（5条复用前批）；Davenport正文页、Chen原文及RSA全文未核验，前沿证明独立复现不在本轮完成范围。


## R3 遗留关键证据补证：显式公式、陈景润原文与 RSA（2026-12-12）

### 精确显式公式：直接出处已定位，公式与端点约定核实

此前 CH02-005 仅有 DLMF 25.16（其相关公式为渐近式/素数定理等价关系），不能直接支撑正文中的完整 von Mangoldt 显式公式。本轮补证结果：

- Davenport, *Multiplicative Number Theory*, 3rd ed. (2000)，第17章 “The Explicit Formula for ψ(x)”，pp.104–110。Springer正式书目/目录确认第三版、ISBN 978-0-387-95097-6 及该章标题、页码；这才是正文应引用的直接专著出处。
- Andreas Strömbergsson, *Analytic Number Theory — Lecture Notes*, §13 “The Explicit Formula for ψ(x)”, pp.200–201。乌普萨拉大学讲义正文可读：Definition 13.2 将 ψ₀(x) 定义为 ψ 在 x 左右极限的平均；Theorem 13.1 给出
  \[
  \psi_0(x)=x-\sum_\rho\frac{x^\rho}{\rho}
  -\frac{\zeta'(0)}{\zeta(0)}
  -\frac12\log(1-x^{-2}),
  \]
  并明确要求按 |Im ρ| 对称截断求和；讲义还注明 \(\zeta'(0)/\zeta(0)=\log(2\pi)\)。正文采用的常数项、非平凡零点求和及素数幂处左右极限平均与该式一致。
- Strömbergsson讲义明确说明：该公式在 Riemann 1860 年回忆录中已提出，von Mangoldt 于1895年给出证明。因此正文的历史归因应明确区分“Riemann提出研究思路/公式”与“von Mangoldt完成严格证明”，不可笼统把完整证明归于 Riemann。

直接来源：
- Davenport第三版出版社页：https://link.springer.com/book/9780387950976
- Strömbergsson讲义：https://www2.math.uu.se/~ast10761/analtalt08/www_notes.pdf （§13，PDF印刷页200–201）

结论：CH02-005 的核心数学证据缺口已补齐，现有公式无需因本次核查而改写。R4仍需在正文公式旁补充 Davenport 第三版 pp.104–110 的直接引用（必要时辅以讲义说明端点平均和对称求和），并明确 von Mangoldt 1895 的证明归属；因此问题状态仍为待修订，而非已关闭。

### 陈景润1973年论文：中英文版本及页码差异已厘清

- 中国科学院数学与系统科学研究院陈景润论文目录确认中文论文《大偶数表为一个素数及一个不超过二个素数的乘积之和》发表于《中国科学》16(2) (1973), 111–128。
- DOI元数据页面确认英文版题名为 “On the representation of a larger even integer as the sum of a prime and the product of at most two primes”，Scientia Sinica 16(2) (1973), 157–176，DOI 10.1360/YA1973-16-2-157；MacTutor出版目录独立支持英文版16,157–176。现有 Bib 条目采用英文版，题名中的 “Larger” 和页码157–176均正确，应补 DOI。
- GitHub第三方仓库 lixiang90/chen_theorem 提供中文原刊扫描页及中英文转写；但其 README 将中文原刊111–128页与英文版 Scientia Sinica 的书目信息混写为111–128页，不能作为英文版页码的权威依据。扫描/转写可作为阅读辅助，引用仍以中国科学院目录、DOI元数据和独立出版目录为准。
- 本轮已直接查看第三方仓库所存中文原刊扫描的第1、2、3、17、18页：第1页确认题名、作者（陈景润，中国科学院数学研究所）及1973-03-13收稿日期；第2页明确列出定理1和定理2；第18页结论再次推出定理1，并列出参考文献。扫描页码为111–128，确为中文原刊版本。由此，本书实际使用的主定理陈述已由原刊首页摘要、定理和结论直接支持。尚未逐页读取第4–16页的完整证明，也未将第三方转写逐页与扫描校对；若本书不复述证明细节，不必为证明全文另增叙述。第三方仓库 README 把中文原刊111–128页误标为英文 Scientia Sinica 版页码，不能作为英文版书目依据。

直接来源：
- 中国科学院作者论文目录：https://amss.cas.cn/ryszl/cjr/lwzz/
- 英文版 DOI：https://doi.org/10.1360/YA1973-16-2-157
- 英文版出版元数据：https://scispace.com/papers/on-the-representation-of-a-larger-even-integer-as-the-sum-of-2dycja1j7n
- 扫描/转写辅助仓库：https://github.com/lixiang90/chen_theorem

### RSA原始论文：全文及书目信息已核实

Rivest、Shamir、Adleman 1978年论文 “A Method for Obtaining Digital Signatures and Public-Key Cryptosystems” 的 MIT 作者存档 PDF 可读；MIT机构库同时提供1977年技术报告 MIT-LCS-TM-082。ACM期刊版本正式元数据为 Communications of the ACM 21(2), 120–126 (1978)，DOI 10.1145/359340.359342。当前 Bib 引用的是1978年期刊版本，作者、题名、卷期页和 DOI 正确；1977技术报告是不同版本，不应混作期刊出版年份。

直接来源：
- MIT作者存档全文：https://people.csail.mit.edu/rivest/pubs/RSA78.pdf
- MIT机构库技术报告：https://dspace.mit.edu/entities/publication/a2e09fea-6f05-48a5-9ce9-5073dfcde567
- ACM期刊 DOI：https://doi.org/10.1145/359340.359342

### R3收尾状态

- CH02-005：公式、端点平均和对称求和均已取得直接可读证据；待R4补入正文引用并准确归因。
- primes-chen：中英文版本的页码与 DOI 已厘清；原刊扫描/转写可获取，但尚未逐页校对。
- primes-rsa：1978年期刊全文可读，书目信息确认；不再属于关键待补证事项。


## R4 第二批：第1—3章剩余问题修订（2026-12-12）

- CH02-001：向量叠加解释就地限定实部大于1及绝对收敛。
- CH02-002：以有限质数乘积夹逼平方倒数和，补足极限交换的理由。
- CH02-003：明确孪生质数问题是无穷多对。
- CH02-004：加入Lean FRO/Mathlib Initiative 2026-11-21联合声明；核对Waterloo 12-09原版与12-11缩短版指南，更新核查日期为12-12；保留机器验证与CMI授奖的区别。来源：https://leanprover-community.github.io/blog/posts/riemann-hypothesis/ ，https://math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/ 。未自行运行Lean。
- CH02-005：保留正确显式公式及端点约定，补Davenport第17章104–110页及Strömbergsson讲义第13节200–201页的定位，注明von Mangoldt 1895证明；Davenport原书正文未取得，讲义为可读直接证据。
- CH02-006：增加Vaughan 1998历史综述（DOI 10.1017/S1446788700034984，正文第239页）作为Hardy 1914贡献来源；将Goldbach历史引用移动到1742通信段。
- CH02-007：Polymath改为正式期刊记录，Zhang补DOI，RSA补Adleman中间名且保留原有正确期号；另补Chen英文版期号和DOI。

上述问题均已落实至正文和/或共享参考文献库，待正式编译、图文及相关论述复验。R3记录的访问限制仍然有效；本批不宣称完整专业证明复现，不调整编译范围。
