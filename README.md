# 心理学论文写作 · psych-thesis-writing

面向心理学研究生的中文 Codex Skill。从选题、开题到论文修改，检查研究问题、理论预测、实验设计和结论之间的对应关系。

## 安装

在 Codex 中发送以下请求。

```text
$skill-installer 请从 https://github.com/Hunter-JJJ/psych-thesis-writing/tree/main/.agents/skills/psych-thesis-writing 安装 psych-thesis-writing
```

也可以下载仓库，把 [psych-thesis-writing](.agents/skills/psych-thesis-writing/) 整个目录复制到目标项目的 `.agents/skills/` 下。请保留其中的 `references/`。重启 Codex 后在项目中使用。

若希望项目默认采用这些标准，可将 [AGENTS.md](AGENTS.md) 的相关规则合并到项目说明中。已有项目说明请保留。仅安装技能无需复制该文件。

## 试一试

```text
$psych-thesis-writing 请阅读以下引言，指出从已有研究到假设之间缺少的推理，并在保留原意的前提下改写。
```

```text
$psych-thesis-writing 请把三个实验整理成“研究问题、关键比较、允许的结论、剩余疑问”对照表。
```

例如，原稿说“甲组显著，乙组不显著，因此两组效应不同”。审阅时应指出两组效应还需直接比较，建议报告交互检验或效应差及其区间。缺少检验结果时，保留不确定性。

## 内容与范围

- [技能说明](.agents/skills/psych-thesis-writing/SKILL.md) 提供分任务的写作与审稿规则。
- [写作指南](.agents/skills/psych-thesis-writing/references/guide.md) 包含开题表、段落改写、范文分析与交稿检查。
- 指南根据心理学论文写作课程学习笔记及 Yu 等（2024）、Shen 等（2023）、Hu 等（2026）的文章整理。页码对应学习时使用的 PDF，仓库未收录原课件或论文。使用时请核查原始文献和数据，并遵循所在学校或期刊的具体要求。

[MIT License](LICENSE) 适用于本仓库的原创内容。引用的第三方作品由各自权利人保留权利。
