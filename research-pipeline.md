# Research Pipeline 设计框架

> 适用范式：实证社科 / ML实验 / RL实验
> 工具栈：VSCode + Claude Code + Git + GitHub + Zotero + Overleaf

---

## 总体结构

```
阶段 0  文献管理        →  发现 gap，确定方向
阶段 1  项目初始化      →  目录 + Git + CLAUDE.md + 研究问题陈述
阶段 2  复现实验        →  验证自己理解正确，建立 baseline
阶段 3  主实验          →  实验设计 → coding → 结果记录
阶段 4  写作            →  LaTeX + 图表 + 引用
阶段 5  交付            →  投稿 / 答辩 / 代码开源
```

---

## 阶段 0：文献管理

**工具**：Zotero

**流程**：
1. 用 Zotero 收集 PDF，按主题建文件夹
2. 读文献时在 Zotero 内做高亮 + 笔记
3. 发现值得深读的文章，在 `06_docs/notes/` 下写精读笔记
4. 整理 gap 和研究方向候选

**输出物**：
- `06_docs/notes/literature-gap.md`：记录发现的研究空白
- `06_docs/notes/paper-xxx.md`：关键文献精读笔记

---

## 阶段 1：项目初始化

**工具**：VSCode + Git + Claude Code

**流程**：
1. 创建项目目录（见标准目录结构）
2. `git init` + 连接 GitHub 远程仓库
3. 写 `CLAUDE.md`：告诉 Claude Code 这个项目的背景、变量定义、注意事项
4. 写 `06_docs/research-question.md`：用一段话陈述研究问题，在整个研究过程中保持不变

**输出物**：
- 标准目录结构
- `CLAUDE.md`
- `06_docs/research-question.md`

---

## 阶段 2：复现实验

**工具**：VSCode + Claude Code + Git（分支：`reproduce/paper-name`）

**流程**：
1. 开新分支 `reproduce/xxx`，不污染主线
2. 找到原文代码或按方法部分手动复现
3. 记录复现结果与原文的差异（偏差分析）
4. 复现成功后，将 baseline 结果存档，合并回 main

**关键原则**：
- 复现不是目的，是验证自己理解正确的手段
- 偏差本身可能是新的研究方向

**输出物**：
- `04_code/reproduce/` 下的复现代码
- `06_docs/reproduce-log.md`：复现过程记录与偏差分析

---

## 阶段 3：主实验

**工具**：VSCode + Claude Code + Git（分支：`exp/idea-name`）

**流程**：
1. 每个试验性想法开一个分支 `exp/xxx`
2. 实验设计先写在 `06_docs/exp-design.md`，确认逻辑再动手
3. 代码结构遵循标准目录
4. 每次有意义的结果立即 commit，附上结果数值
5. 确认方向有效后合并进 main，无效分支保留不删（留作研究记录）

**commit 信息规范**：
```
实验：[实验名] β1=0.092, p=0.06（显著）
实验：[实验名] 无显著结果，原因分析见 exp-log.md
```

**输出物**：
- `04_code/` 下的实验代码
- `03_output/` 下的结果文件
- `06_docs/exp-log.md`：实验记录与结论

---

## 阶段 4：写作

**工具**：Overleaf（通过 Git 与本地同步）+ Claude Code

**流程**：
1. 在 Overleaf 创建论文项目，开启 Git 集成
2. 本地 clone Overleaf 项目，用 VSCode + Claude Code 辅助写作
3. 写完 push 到 Overleaf，在线预览编译效果
4. 图表在本地用代码生成（Python/R），导出为 PDF/PNG 后引入 LaTeX
5. 引用通过 Zotero 导出 `.bib` 文件管理

**写作分支策略**：
```
main（LaTeX主线）
  └── writing/chapter-2   ← 某章草稿
  └── writing/revision-1  ← 审稿意见修改
```

**输出物**：
- 完整 LaTeX 论文
- `05_paper/figures/` 下的所有图表源文件

---

## 阶段 5：交付

**投稿**：
- 整理最终版代码，确保可复现
- 写 `README.md`，说明如何运行代码
- GitHub 仓库设为公开（如需）

**答辩**：
- `07_defense/` 目录存放答辩材料
- 关键结果截图存档

---

## Git 分支策略总览

```
main                ← 干净的主线，只放确认有效的内容
reproduce/xxx       ← 复现某篇文献
exp/xxx             ← 某个试验性想法
writing/xxx         ← 论文写作
```

**规则**：
- main 始终保持可展示状态
- 实验分支不强制合并，无效的保留作为研究记录
- 每个分支的第一个 commit 写清楚"这个分支是为了做什么"

---

## 标准目录结构

```
project/
├── CLAUDE.md              # Claude Code 项目说明
├── README.md              # 项目简介
├── 01_raw_data/           # 原始数据，只读，不修改
├── 02_processed_data/     # 清洗后的数据
├── 03_output/             # 实验结果输出
├── 04_code/               # 所有代码
│   ├── 01_data_prep/
│   ├── 02_analysis/
│   └── 03_visualization/
├── 05_paper/              # LaTeX 论文（Overleaf Git 同步）
│   ├── figures/
│   └── main.tex
├── 06_docs/               # 研究过程文档
│   ├── research-question.md
│   ├── exp-log.md
│   ├── reproduce-log.md
│   └── notes/             # 文献精读笔记
└── 07_defense/            # 答辩材料（如有）
```

---

## 待完善

- [ ] CLAUDE.md 模板：新项目启动时应该写什么
- [ ] 实验记录模板（exp-log）
- [ ] 文献精读笔记模板
- [ ] Zotero + `.bib` 导出流程
- [ ] Overleaf Git 集成具体步骤
