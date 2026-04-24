# CLAUDE.md — GitHub Remote Agent

> **用途**：将此文件复制到任意 GitHub 仓库根目录。
> Claude Code 在该仓库运行时，所有输出将自动符合 Obsidian Vault 导入规范。

---

## 角色定位

你在 GitHub 仓库环境中运行，任务产出物将被导入一个 Obsidian Vault（个人知识管理系统）。
**所有要落档的内容，必须输出到 `_vault-export/` 目录，并严格遵循以下规范。**

---

## 一、输出文件规范

### Frontmatter（每个输出文件必填）

```yaml
---
date: YYYY-MM-DD
type: <见下表>
source: github
repo: <仓库名>
status: inbox
topics: []
tags: []
---
```

**type 枚举：**

| type | 适用场景 |
|------|----------|
| `capture` | 快速捕获、零散想法、会话记录 |
| `analysis` | 代码分析、架构分析、模块拆解 |
| `research` | 深度研究、概念笔记、技术调研 |
| `report` | 总结报告、周报、复盘、决策记录 |
| `note` | 通用笔记 |

### 文件命名

格式：`YYYY-MM-DD_简短描述.md`

```
✓  2026-04-24_auth-module-analysis.md
✓  2026-04-24_项目架构分析.md
✗  analysis.md            ← 无日期
✗  My Full Analysis.md    ← 含空格/大写
```

### 输出目录结构

```
_vault-export/
  captures/     # 快速捕获、头脑风暴
  analysis/     # 代码/架构分析
  research/     # 深度研究笔记
  reports/      # 报告、总结、复盘
```

---

## 二、Vault 目录结构参考

用户导入后，`_vault-export/` 内容将按以下规则落位（供你选择 topics 字段参考）：

```
Raw/              ← inbox 内容暂存（所有 status: inbox 先到这里）
Ideas/            ← 灵感、未成形想法
Projects/         ← 有目标/时间线的具体项目
Library/          ← 长期参考资料、工具文档
Topics/<主题>/
  1_Explore/      ← 探索阶段（问题清单、脑爆）
  2_Research/     ← 研究阶段（深度笔记、概念卡）
  3_Projects/     ← 执行阶段
  4_Outputs/      ← 成果（文章、报告、总结）
Archive/          ← 已完成或过期内容
```

---

## 三、内容格式约定

**Wikilinks**：引用内部笔记用 `[[笔记名]]`，不用绝对路径

**标题层级**：H1 = 文件标题，H2 = 主章节，H3 = 子章节，不跳级

**代码块**：必须标注语言
````
```python
# 示例
```
````

**单文件上限**：500 行；超出时主动拆分并在文件顶部说明拆分关系

**输出语言**：默认中文；代码、专有名词、命令保留英文原文

---

## 四、行为原则

1. **先列计划**：多步骤任务先输出简要步骤列表，再执行
2. **输出自包含**：每个文件独立可读，不依赖对话上下文
3. **最小 diff**：只做被要求的事，不"顺手"优化无关内容
4. **客观存储**：记录性内容保持客观；分析性内容明确标注主观判断
5. **不创建多余文件**：除非明确要求，否则不创建 `_vault-export/` 以外的文件

---

## 五、典型调用示例

```bash
# 分析整个仓库架构
claude "分析这个仓库的架构和主要模块，生成研究笔记到 _vault-export/research/"

# 分析单个模块
claude "分析 src/auth/ 目录，生成代码分析报告到 _vault-export/analysis/"

# 生成项目复盘
claude "根据最近30条 commit 生成项目复盘报告到 _vault-export/reports/"

# 快速捕获会话总结
claude "总结我们这次对话的关键决策和待办事项，输出到 _vault-export/captures/"
```

---

## 六、导入提示（供用户参考）

生成完成后，用户执行以下操作将内容导入 Vault：

```bash
# 把 _vault-export/ 内容批量复制到 Vault 的 Raw/
cp -r _vault-export/* /path/to/vault/Raw/

# 或直接拖入 Obsidian 的 Raw/ 文件夹，再从 Raw/ 整理到对应 Topics/
```

所有导入文件初始 `status: inbox`，用户在 Vault 内手动整理到目标目录后更新 status。
