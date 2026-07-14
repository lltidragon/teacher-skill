# 排版、图配与 PDF 导出（typesetting-export）

覆盖：Markdown+LaTeX 混排规范、示意图工作流、pandoc 导出命令与常见渲染坑。
技术栈：Markdown → pandoc(xelatex) → PDF；图用 XML → Python → SVG → PNG。

---

## 一、排版规范

### 1. 题号 + 来源 + 题干一段式
全部挤在一段，不换行分块，用全角逗号分隔：

```markdown
**1.**（引入题·空间四边形）如图，正方形 $ABCD$ 与正方形 $ABEF$ 不共面（公共棱为 $AB$），$M$、$N$ 分别为 $BD$、$AE$ 的中点。求证：$MN \parallel$ 平面 $BCE$。
```

### 2. 多问用 `(1)(2)(3)`
```
（1）证明：BD ⊥ PC；
（2）求直线 PC 与平面 PBD 所成角的正弦值。
```

### 3. 正文禁用 `---` 横线
pandoc 把 `---` 渲染成又长又丑的全宽水平线。

- ❌ 题与题之间插 `---` 分隔
- ✅ 题号 + 题干自然分隔；空白靠 `\vspace` 控制
- 自查：`grep -n '^---$' 文件.md`，除 frontmatter 首尾两个外，正文应为 0 个

批量清理历史文件：
```bash
awk 'BEGIN{c=0} /^---$/{c++; if(c<=2){print; next} else next} {print}' "$f" > "$f.tmp" && mv "$f.tmp" "$f"
```

### 4. 原卷版留白与分页
- 每题之间用 `\newpage` 强制分页，不要用 `\vspace` 凑
- 证明/解答题留 `\vspace{16em}` 以上（学生要写 15 行+）
- 题目 → 图 → "证明：" → 留白，四件事必须在同一页

### 5. 符号规范（数学）
- 垂直 $\perp$、平行 $\parallel$（不是 `||`）、属于 $\in$/$\subset$、不属于 $\not\subset$
- 字母统一数学斜体 `$ABCD$`，不要写成中文正文里的裸字母
- 下标 `A_1` 自动正体，正确

### 6. 常见渲染坑（实测踩过）

**坑 1：闭合 `$` 前有空格 → 渲染成字面 `$`**

| 写法 | 结果 |
|------|------|
| `$E(X) = $ ______` | ❌ 字面 `$E(X) = $` |
| `$E(X)=$ ______` | ✅ |
| `$E(X)$ = ______` | ✅（= 移到 `$` 外） |

**坑 2：同一行 `**粗体**` 与 raw LaTeX 混排 → 第二对 `**` 配对失败**

错例：
```markdown
**姓名：** \underline{\hspace{4cm}} \quad **日期：** \underline{\hspace{3cm}}
```
→ "日期"渲染成字面 `** 日期: **`。

规则：**一行里只要有 raw tex，加粗一律用 `\textbf{}`**：
```markdown
\noindent\textbf{姓名：}\underline{\hspace{4cm}}\quad\textbf{日期：}\underline{\hspace{3cm}}
```

---

## 二、示意图工作流（XML → SVG → PNG）

不要直接手写 SVG（除非一次性极简图）。统一流程：

1. `figN_xxx.xml` — **纯数据**（节点、坐标、标签）
2. `xml2svg_xxx.py` — Python 读 XML 拼 SVG（纯文本）
3. `cairosvg.svg2png(url=..., write_to=..., output_width=900)` 转 PNG
4. 全部文件存 `讲义/images/` 或 `课前小测/images/`

**好处**：改标签/位置只动 XML；脚本跨题复用；SVG 可用 Inkscape 手改；中文字体稳定。

### 图配规则
- **CJK 字体必须显式指定**：`font-family="Noto Serif CJK SC, Heiti SC, sans-serif"`，否则中文渲染成豆腐块
- **立体几何虚实线**：后方顶点的三条边全画虚线；外轮廓与可见边实线；辅助线蓝/灰虚线；目标线（要证的）红色实线
- **宽度**：单题配图 5.5–6 cm；首页知识框架大图 10–12 cm；禁止 `width=100%`（会跨页）
- **左对齐不居中**：`\noindent\includegraphics[width=6cm]{...}`；唯一例外是首页知识框架大图可居中
- **图的字母必须与题干一致**：题干 $P\text{-}ABCD$，图上不能是 $S\text{-}ABCD$。做完图**再读一遍题干核对**
- **不画整图外框矩形**

---

## 三、PDF 导出（pandoc）

### 标准命令
```bash
pandoc "源文件.md" -o "output.pdf" \
  --from=markdown+tex_math_dollars+raw_html+raw_tex \
  --pdf-engine=xelatex \
  -V documentclass=ctexart \
  -V mainfont="Noto Serif CJK SC" \
  -V CJKmainfont="Noto Serif CJK SC" \
  -V geometry:a4paper -V geometry:margin=2cm \
  -V fontsize=12pt -V linestretch=1.25 \
  -V header-includes='\usepackage{graphicx}' \
  --metadata title=""
```

### 注意事项
- `--metadata title=""` 必加，否则 frontmatter 的 title 会被自动渲染成大标题
- raw LaTeX 的 `\includegraphics{images/xxx.png}`：**必须从 MD 所在目录执行 pandoc**（`cd 讲义/ && pandoc ...`）；`--resource-path` 对 raw LaTeX **无效**（只对 markdown `![](...)` 有效）
- 用了 raw `\includegraphics` 必须加 `-V header-includes='\usepackage{graphicx}'`，否则报 `Undefined control sequence`

### 导出后自查
```bash
pdfinfo output.pdf | awk '/Pages|Page size/'
# Page size: 595.28 x 841.89 pts (A4)
```
再至少预览第 1 页和一道例题的页面（抬头字段、图不跨页、留白足够）。
