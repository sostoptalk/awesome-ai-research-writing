# Research Pipeline 设计框架

> 适用范式：实证社科 / ML实验 / RL实验 / 智能驾驶 / 具身智能
> 工具栈：VSCode + Claude Code + Git + GitHub + Zotero + Overleaf

---

## 总体结构与反馈回路

```
┌─────────────────────────────────────────────────────────────────┐
│  阶段 0  文献管理       →  发现 gap，确定研究方向                 │
│  阶段 1  项目初始化     →  目录 + Git + CLAUDE.md                │
│  阶段 2  基础设施准备   →  计算资源 + 环境 + 框架（ML/RL专属）     │
│  阶段 3  研究设计       →  假设 + 数据方案 + 模型方案              │
│  阶段 4  数据准备       →  获取 + 清洗 + EDA                      │
│  阶段 5  实验           →  复现baseline → 主实验 → 消融实验       │
│  阶段 6  写作           →  LaTeX + 图表 + 引用                   │
│  阶段 7  反馈与修订     →  导师意见 + 审稿人意见 + Rebuttal        │
│  阶段 8  交付           →  投稿 / 答辩 / 代码开源                 │
└─────────────────────────────────────────────────────────────────┘
```

### 反馈回路（研究不是线性的）

```
触发条件                              退回到          类型
──────────────────────────────────────────────────────────────
调参后结果仍不达预期                  阶段5内部循环   微调回路
实验方向根本性错误 / 假设不成立       阶段3           重设计回路
数据质量问题导致结论不可靠            阶段4           重设计回路
Baseline 复现偏差过大，理解有误       阶段0           重定向回路
写作时发现逻辑漏洞，需要补实验        阶段5           微调回路
审稿人质疑核心假设                    阶段3 或 阶段5  重设计回路
根本性失败，方向需推翻重来            阶段0           重定向回路
```

**原则**：每次退回时，在 `06_docs/exp-log.md` 记录退回原因。
退回不是失败，是研究过程的正常组成部分，Git 分支记录了每次尝试。

---

## 阶段 0：文献管理

**工具**：Zotero

**流程**：
1. 用 Zotero 收集 PDF，按主题建文件夹
2. 读文献时在 Zotero 内做高亮 + 笔记
3. 发现值得深读的文章，在 `06_docs/notes/` 下写精读笔记
4. 整理 gap 和研究方向候选，写入 `literature-gap.md`

**输出物**：
- `06_docs/notes/literature-gap.md`：研究空白与方向候选
- `06_docs/notes/paper-xxx.md`：关键文献精读笔记

---

## 阶段 1：项目初始化

**工具**：VSCode + Git + Claude Code

**流程**：
1. 创建项目目录（见标准目录结构）
2. `git init` + 连接 GitHub 远程仓库
3. 写 `CLAUDE.md`：项目背景、变量定义、注意事项
4. 写 `06_docs/research-question.md`：一段话陈述研究问题，全程不轻易修改

**输出物**：
- 标准目录结构（见文末）
- `CLAUDE.md`
- `06_docs/research-question.md`

---

## 阶段 2：基础设施准备（ML/RL 专属）

> 实证社科研究可跳过此阶段

**工具**：conda / Docker / 云服务器

**流程**：
1. 申请计算资源（实验室集群 / AutoDL / 云GPU）
2. 配置 conda 环境，固定依赖版本，生成 `environment.yml`
3. 确定框架选型（PyTorch / JAX / Isaac Gym / CARLA / MuJoCo）
4. 搭建仿真环境（智能驾驶 / 具身智能需要）
5. 配置实验追踪工具（WandB / TensorBoard）

**注意**：
- 大文件（模型权重、数据集）不入 Git，用 `.gitignore` 排除
- 环境配置完成后立即 commit `environment.yml`，确保可复现

**输出物**：
- `environment.yml` 或 `requirements.txt`
- `.gitignore`（含模型权重、大数据文件的排除规则）
- `06_docs/infra-log.md`：环境配置记录，踩过的坑

---

## 阶段 3：研究设计

**工具**：VSCode + Claude Code

**流程**：
1. 明确因果识别策略（实证）或模型架构方案（ML/RL）
2. 定义所有变量 / 评估指标，写进 `CLAUDE.md`
3. 设计实验方案：主实验 + 消融实验 + 稳健性检验
4. 确认数据来源与可行性

**关键原则**：
- 先在 `06_docs/exp-design.md` 把逻辑写清楚，导师或同学确认后再动手
- 评估指标在实验开始前就确定，不能跑完结果再选对自己有利的指标

**输出物**：
- `06_docs/exp-design.md`：实验设计文档

---

## 阶段 4：数据准备

**工具**：Python / R + Claude Code

**流程**：
1. 数据获取（公开数据集 / 购买 / 爬取 / 标注）
2. 数据清洗与合并
3. 探索性分析（EDA）：描述统计、分布检验、异常值处理
4. 生成最终分析数据集，存入 `02_processed_data/`

**关键原则**：
- `01_raw_data/` 只读，任何情况不修改原始数据
- 每个清洗步骤都有代码记录，确保可复现

**ML/RL 额外步骤**：
- 数据集标注（如需）
- Train / Val / Test 划分，固定随机种子
- 数据增强方案确认

**输出物**：
- `04_code/01_data_prep/` 下的数据处理代码
- `02_processed_data/` 下的干净数据集
- `06_docs/data-log.md`：数据质量说明与处理决策记录

---

## 阶段 5：实验

**工具**：VSCode + Claude Code + Git（分支：`reproduce/xxx` 或 `exp/xxx`）

### 5.1 复现 Baseline

1. 开分支 `reproduce/paper-name`
2. 复现关键 baseline，记录与原文的偏差
3. 偏差 < 可接受范围 → 合并进 main；偏差过大 → 退回阶段0重读原文

### 5.2 主实验

1. 每个试验性想法开分支 `exp/idea-name`
2. 实验设计已在阶段3确认，直接按设计执行
3. 每次有意义的结果立即 commit，附上核心指标数值
4. 确认有效 → 合并进 main；无效 → 保留分支不删（研究记录）

### 5.3 消融实验（ML/RL）

- 逐一移除各模块，验证每个组件的独立贡献
- 多随机种子验证结果稳定性（建议 ≥ 3 个种子）
- 使用 WandB / TensorBoard 记录训练曲线

### commit 信息规范

```
实验：[实验名] acc=87.3%, loss=0.23（达预期）
实验：[实验名] 无显著提升，原因分析见 exp-log.md
消融：移除模块X后性能下降4.2%，确认模块X有效
```

**输出物**：
- `04_code/` 下的实验代码
- `03_output/` 下的结果文件
- `06_docs/exp-log.md`：实验记录、退回原因、结论

---

## 阶段 6：写作

**工具**：Overleaf（Git 同步）+ Claude Code + Zotero

**流程**：
1. 在 Overleaf 创建论文项目，开启 Git 集成，本地 clone
2. 用 VSCode + Claude Code 辅助写作，push 到 Overleaf 预览
3. 图表在本地用代码生成，导出 PDF/PNG 引入 LaTeX
4. 引用通过 Zotero 导出 `.bib` 文件管理

**写作顺序建议**（ML论文）：
```
方法 → 实验 → 引言 → 相关工作 → 结论 → 摘要
```

**可直接使用的写作提示词**：见本项目 `README.md`
- 中转英、润色、逻辑检查、去AI味、Reviewer视角等 18 个提示词

**写作分支策略**：
```
main
  └── writing/draft-v1      ← 初稿
  └── writing/revision-r1   ← 第一轮审稿修改
```

**输出物**：
- `05_paper/main.tex` 完整论文
- `05_paper/figures/` 图表源文件

---

## 阶段 7：反馈与修订

**工具**：Git（分支：`writing/revision-xxx`）

**导师反馈**：
1. 开分支 `writing/revision-xxx`
2. 针对每条意见逐一处理，commit 时注明对应的意见编号
3. 修改完成后与导师再次确认

**审稿人意见（Rebuttal）**：
1. 分类意见：事实性错误 / 实验不足 / 表述不清
2. 需要补实验的 → 退回阶段5，开 `exp/rebuttal-xxx` 分支
3. 用 README 中的"Reviewer视角"提示词提前自查

**输出物**：
- `07_defense/revision-log.md`：每条意见的处理记录

---

## 阶段 8：交付

**投稿**：
- 整理最终代码，确保从原始数据到结论完全可复现
- 写 `README.md`，说明环境配置与运行步骤
- GitHub 仓库设为公开（如需）

**答辩**：
- `07_defense/` 目录存放答辩材料与关键结果截图

**开源**：
- 清理代码注释，补充文档
- 确认 `LICENSE` 文件

---

## Git 分支策略总览

```
main                ← 干净的主线，只放确认有效的内容
reproduce/xxx       ← 复现某篇文献
exp/xxx             ← 某个试验性想法（含 rebuttal 补实验）
writing/xxx         ← 论文写作与修订
```

**规则**：
- main 始终保持可展示状态
- 分支的第一个 commit 写清楚"这个分支的目的"
- 无效实验分支保留不删，是研究过程的历史记录

---

## 标准目录结构

```
project/
├── CLAUDE.md                  # Claude Code 项目说明（必须）
├── README.md                  # 项目简介与运行说明
├── environment.yml            # 环境依赖（ML/RL项目）
├── .gitignore                 # 排除大文件、模型权重等
├── 01_raw_data/               # 原始数据，只读
├── 02_processed_data/         # 清洗后数据
├── 03_output/                 # 实验结果
├── 04_code/
│   ├── 01_data_prep/
│   ├── 02_analysis/
│   ├── 03_visualization/
│   └── reproduce/             # 复现代码单独存放
├── 05_paper/                  # LaTeX 论文（Overleaf Git 同步）
│   ├── figures/
│   ├── main.tex
│   └── references.bib
├── 06_docs/
│   ├── research-question.md   # 研究问题陈述（全程不轻易改）
│   ├── exp-design.md          # 实验设计
│   ├── exp-log.md             # 实验记录与退回记录
│   ├── reproduce-log.md       # 复现记录
│   ├── data-log.md            # 数据处理决策
│   ├── infra-log.md           # 环境配置记录（ML/RL）
│   └── notes/                 # 文献精读笔记
└── 07_defense/                # 答辩 / 投稿材料
```

---

## 待完善

- [ ] CLAUDE.md 模板：新项目启动时应该写什么
- [ ] exp-log.md 模板：实验记录的标准格式
- [ ] 文献精读笔记模板
- [ ] Zotero + `.bib` 导出流程
- [ ] Overleaf Git 集成具体步骤
- [ ] WandB 实验追踪配置（ML/RL）
- [ ] `.gitignore` 模板（含模型权重、数据集排除规则）
