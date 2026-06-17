# 数学分析经典教材中文翻译项目

本仓库收录对 **Tom M. Apostol《Mathematical Analysis》**（第二版）部分章节的中文翻译整理稿，旨在为中文读者提供参考，便于学习数学分析中的高级主题。

---

## 项目内容

| 目录 | 原书页码 | 内容概要 |
|------|----------|----------|
| `Apostol-Mathematics Analysis/` | 第 388–433 页 | 第 14 章《重黎曼积分》、第 15 章《重勒贝格积分》 |

### 翻译章节详情

**第 14 章 重黎曼积分（Multiple Riemann Integrals）**

- 14.1 引言：从一维积分到多维推广
- 14.2 $\mathbb{R}^n$ 中有界区间的测度
- 重黎曼积分的定义与性质
- 富比尼定理（Fubini's Theorem）

**第 15 章 重勒贝格积分（Multiple Lebesgue Integrals）**

- 勒贝格测度在多维空间中的推广
- 重积分的勒贝格理论

---

## 文件说明

- **`.tex` 文件**：LaTeX 源文件，使用 `ctexart` 文档类，支持中文排版。
- **`.pdf` 文件**：编译好的 PDF 成品，可直接阅读。

---

## 编译方法

若需自行从源文件编译 PDF，需要安装支持中文的 LaTeX 发行版（如 TeX Live 或 MiKTeX），然后运行：

```bash
xelatex apostol_p388_p433_zh.tex
```

> 依赖宏包：`ctex`、`amsmath`、`amssymb`、`amsthm`、`mathtools`、`bm`、`mathrsfs`、`geometry`、`hyperref`、`enumitem`、`longtable`

---

## 关于原书

- **书名**：*Mathematical Analysis*（第二版）
- **作者**：Tom M. Apostol
- **出版社**：Addison-Wesley
- **特点**：以严格的公理化方式讲授数学分析，覆盖实分析、多元微积分、勒贝格积分等核心内容，是数学专业研究生的经典参考书之一。

---

## 声明

本翻译仅供个人学习与学术交流使用，数学公式尽量忠实原文，图形部分仅保留文字说明。如有翻译错误，欢迎提交 Issue 或 Pull Request 指正。

版权归原书作者及出版社所有。
