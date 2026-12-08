# 单章写作模板说明

每章正文位于 chapters/ 下；章节研究提纲位于 docs/chapter-plans/；图片位于对应 figures/chNN-*/。

## 建议结构

~~~latex
\begin{refsection}
\chapter{本章标题}
\label{ch:chapter-key}

\begin{storybox}
本章的开场问题。
\end{storybox}

\section{问题出现以前}
...

\section{问题是怎样产生的}
...

\section{科学家的接力}
...

\section{真正困难在哪里}
...

\section{关键突破与思想变化}
...

\section{今天，我们走到了哪里？}
\begin{statusbox}
注明研究状态和资料核查日期。
\end{statusbox}

\section{如果你是下一位探索者}
...

% 正文引用：\textcite{key} / \parencite{key}
% 延伸阅读：\nocite{key}
\chapterreferences
\end{refsection}
~~~

## 使用要求

- 章节文件只写本章内容，不重复定义全局字体、页面、颜色和宏包。
- 每章必须有自己的 label。
- 参考资料必须在本章的 refsection 中输出。
- 图片文件使用有意义的中文内容名称，图注和正文说明图的用途。
- 不要保留“待撰写”占位文字作为正式出版内容。
