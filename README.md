# 课程讲义 LaTeX 模板

一套用来整理课程讲义的 XeLaTeX 样式：每讲一章，定义、定理、例题、注和算法各有一种颜色的盒子，自动编号并可交叉引用。样式都在 `notes.sty` 一个文件里，正文只管写内容。

<p>
  <img src="preview/page-1.png" width="48%" alt="示例第 1 页">
  <img src="preview/page-2.png" width="48%" alt="示例第 2 页">
</p>

完整的示例见 [example.pdf](example.pdf)，它由本仓库里的 `main.tex` 原样编译得到。

## 文件

| 文件 | 作用 |
|---|---|
| `notes.sty` | 样式：页面、字体、颜色、章节标题、各种盒子、常用记号 |
| `main.tex` | 主文件：载入样式，按顺序加入各讲 |
| `chapters/lec01.tex` | 示例讲：演示各环境的写法，正式使用时换成自己的内容 |
| `example.pdf` | 示例讲编译出的 PDF |
| `preview/` | 上面两张预览图 |

## 编译

需要 XeLaTeX 和较新的 TeX 发行版（TeX Live 2021 或更新，MacTeX、MiKTeX 亦可）。样式用到的宏包都在完整安装的 TeX Live 里。

```bash
xelatex main.tex
xelatex main.tex
```

第二遍用来生成交叉引用和书签。也可以用 `latexmk -xelatex main.tex` 一次完成。

在 Overleaf 上使用时，上传全部文件后把编译器改成 XeLaTeX。

## 字体

西文和数学用 Latin Modern（TeX 发行版自带）。中文按下面的顺序，找到哪个用哪个：

1. Noto CJK（思源宋体、思源黑体），已安装时优先使用；
2. macOS 自带的宋体和苹方；
3. Windows 自带的宋体、黑体、楷体和微软雅黑；
4. TeX 发行版自带的 Fandol，任何系统上都有。

因此不装额外字体也能编译，只是不同系统上的中文字形略有不同。`example.pdf` 和预览图用的是第 4 种。

要固定使用某一种字体，修改 `notes.sty` 里“中文字体”那一段即可。

## 新增一讲

1. 在 `chapters/` 里新建 `lec02.tex`，以 `\chapter{本讲标题}\label{ch:lec02}` 开头；
2. 在 `main.tex` 里加一行 `\include{chapters/lec02}`。

章标题显示为“第 2 讲”加标题，页眉自动带上讲次和当前小节。

## 环境

| 环境 | 用途 | 颜色 | 引用前缀 |
|---|---|---|---|
| `definition` | 定义 | 深蓝 | `def:` |
| `theorem` | 定理 | 砖红 | `thm:` |
| `proposition` | 命题 | 砖红 | `prop:` |
| `example` | 例 | 墨绿 | `ex:` |
| `algo` | 算法 | 灰 | `alg:` |
| `remark` | 注 | 暗金 | 不编号 |
| `proof` | 证明 | — | 不编号 |

前五种的写法相同：第一个参数是标题（可以留空），第二个参数是标签。引用时在标签前加上表里的前缀。

```latex
\begin{definition}{凸集}{convexset}
设 $C\subseteq\R^n$. 若对任意 $x,y\in C$ 及 $\theta\in[0,1]$ 都有
$\theta x+(1-\theta)y\in C$, 则称 $C$ 为\textbf{凸集}.
\end{definition}

由定义 \ref{def:convexset} 可以直接验证……
```

定义、定理、命题、例在每讲内共用一个编号（定义 1.1、命题 1.2、例 1.3……），算法单独编号。

注可以带一个标题，证明可以换一个名字：

```latex
\begin{remark}
凸集的并一般不是凸集.
\end{remark}

\begin{remark}[关于步长]
步长取得过大时迭代可能发散.
\end{remark}

\begin{proof}
任取 $x,y$ ……
\end{proof}

\begin{proof}[证明思路]
先证明单调性, 再证明有界性.
\end{proof}
```

算法盒子里用 `algpseudocode` 的写法，“输入”“输出”已改成中文：

```latex
\begin{algo}{梯度下降法}{gd}
\begin{algorithmic}[1]
\Require 初始点 $x^0$, 步长 $\alpha>0$
\Ensure 近似解 $x^k$
\For{$k=0,1,2,\dots$}
  \State $x^{k+1}=x^k-\alpha\nabla f(x^k)$
\EndFor
\end{algorithmic}
\end{algo}
```

所有盒子都可以跨页。

## 常用记号

| 命令 | 结果 | 命令 | 结果 |
|---|---|---|---|
| `\R` | 实数集 ℝ | `\argmin` | arg min（下标写在正下方） |
| `\E` | 期望 𝔼 | `\argmax` | arg max |
| `\P` | 概率 ℙ | `\norm{x}` | 范数 ‖x‖，自动伸缩 |
| `\dom` | dom | `\inner{x}{y}` | 内积 ⟨x, y⟩，自动伸缩 |
| `\rank` | rank | `\Diag`、`\diag` | Diag、diag |
| `\tr` | tr | `\st` | s.t. |

另有两个正文里用的命令：

- `\emphk{文字}`：加粗，用于强调关键词；
- `\abbrlabel{SGD}` 和 `\abbrref{SGD}`：前者在缩写第一次出现的地方做记号，后者在别处写出这个缩写并链接回去。

注意 `\P` 被重新定义成了概率记号，原来的段落符号 ¶ 不再可用。

## 待核标记

整理时遇到拿不准的地方，可以用 `\tocheck{原因}` 标出来，它会显示成红色的“[待核: 原因]”：

```latex
这里的常数\tocheck{听不清是 $2k$ 还是 $k$}.
```

定稿时在 `main.tex` 里取消 `\hidetocheck` 那一行的注释，所有标记一次隐藏。

## 图、表和代码

样式已经载入下列宏包，可以直接使用：

- 表格：`booktabs`、`array`、`tabularx`、`multirow`、`longtable`；
- 绘图：`tikz`（含 `arrows.meta`、`calc`、`patterns`、`decorations.pathreplacing`）和 `pgfplots`；
- 浮动体：`caption`、`float`；
- 代码：`listings`（已设成带浅色底的等宽样式）；
- 列表：`enumitem`（已收紧行距）；
- 链接和书签：`hyperref`。

## 修改样式

- **颜色**：`notes.sty` 里的 `main`（主色）、`key`（定理）、`exam`（例）、`note`（注）四组颜色，各有一个深色和一个对应的浅色底。
- **版心**：`geometry` 那一行，默认 A4、左右 2.2 cm、上下 2.5 cm。
- **章的叫法**：`\ctexset` 里的 `name={第,讲}`，改成 `{第,章}` 即为“第 1 章”；页眉里的 `\chaptermark` 要一并修改。
- **字号和行距**：字号在 `main.tex` 的文档类选项里（`zihao=5` 为五号），行距是 `notes.sty` 里的 `\linespread{1.25}`。

## 已验证的环境

- macOS、TeX Live 2026、XeLaTeX：用系统自带字体和用 Fandol 字体各编译通过。
- Noto CJK 和 Windows 字体的两个分支尚未实际验证；LuaLaTeX 和 Overleaf 也没有测试过。遇到问题欢迎提 issue。

## 许可证

尚未指定。
