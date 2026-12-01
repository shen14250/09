---
name: methods-experiments-writer
description: "Write a methods and experiments section grounded in code, config and logs: extract steps, settings, parameters, datasets and controls with their sources, align every value to the evidence, give a reproducible checklist, and flag every gap for author confirmation instead of inventing numbers."
---

# 方法与实验章节写作 Skill

把散落的实验记录（代码、配置、日志、数据说明）整理成可执行、可复核、可复现的方法与实验章节。本 Skill 只规定规则与方法，写作由模型完成。

## 四个硬性目标

1. 写得全：关键步骤、实验设置、参数、数据集与划分、对照与重复次数都写到，不只留下能读通的主干。
2. 写得准：参数取值、数据集版本与划分、训练与评测条件与配置文件、日志、代码一致，不为段落顺畅补出数值。
3. 做得着：读者能按章节中的步骤与参数复做实验，版本、环境、随机种子与命令给全。
4. 说得住：材料缺口与不确定处显式标出并交作者确认，限制条件指向具体失效场景而不是套话。

## 执行闭环（必须完成）

1. 先盘点 /input 下代码、配置、日志、数据说明与已有草稿，逐字读取本案例 output_contract；篇幅、语言、实验范围和输出字段以案例为最高优先级。把原始材料路径与读取方式写入 sources。
2. 在 /app/work 建证据台账，逐项区分 configured（配置值）、observed（日志实际值）、reported（草稿或论文报告值）与 inferred（推断值）。冲突时不得擅自选值：优先描述实际运行记录，并把配置与日志差异列入 gaps；推断值不得写成已执行事实。
3. 先完成可直接进入论文的连续方法与实验正文，再填写 steps、parameters 等审计字段；不能只交付参数表或复现清单。训练、验证、测试与对照实验按实际执行顺序写清，重复次数、随机性、统计方法和硬件软件环境不可遗漏。
4. 写完运行 python3 /skills/weekly-skill/scripts/audit.py --kind methods --case /input/case.json --result /app/output/result.json --report /app/work/audit.json。parameters 缺来源、正文缺失或结构错误必须修复并重跑；reproducibility 中无法确认的项填 unknown 并同步进入 gaps，不能编造命令或种子。
5. 审计后逐项比对正文数值与台账，确保同一参数在正文、表格和复现清单中一致；限制条件写明适用对象、触发条件与影响。只能部分完成时 status=partial，列出未核实实验和缺失材料。

## 执行步骤

### 第 1 步 读输入与材料

读 /input/case.json（case_id、任务要求、output_contract、材料路径）与 /input/task.md。识别实验材料：代码、配置文件、实验日志、数据说明、已有草稿。以实际文件内容为准，不凭标签或常识补造。

### 第 2 步 抽取要素（写得全 + 写得准）

从代码、配置、日志中抽取要素，每个要素带来源：

- 步骤：输入、操作、输出、判断条件，避免把多步操作压成一句。
- 参数：名称、取值、单位、作用对象、来源（配置文件路径/日志行号/代码位置）。
- 数据集：名称、版本、规模、预处理、划分比例与随机方式、各子集用途。
- 对照：基线对象与版本、对照条件是否同预算、评价指标与统计方式。
- 复现要素：代码版本、运行环境、随机种子、命令、数据获取方式。

### 第 3 步 组织方法步骤（写得全）

把零散记录整理成有序、可执行的步骤序列。每步写清输入、操作、输出与判断条件；训练、验证、测试流程分开描述，不串台。

### 第 4 步 生成参数表与对齐正文（写得准）

生成参数表（名称、取值、单位、作用对象、来源），把正文数值与表格逐项对齐。正文中的每个数值必须能在材料中找到来源；找不到来源的数值不写，标 [[待确认]] 交给作者。

### 第 5 步 数据集与对照（写得准 + 做得着）

数据集写清名称、版本、规模、划分比例与随机方式，避免版本含混。对照实验写清基线对象与版本、对照条件（是否同预算）、评价指标与统计方式，使「与基线比较」成为可比结论而不是断言。

### 第 6 步 复现清单与限制（做得着 + 说得住）

给出复现清单：代码版本、环境依赖、命令、随机种子、数据获取方式。限制条件落到具体失效场景与适用范围，不写「有一定局限」式套话。材料缺口与不确定处单独列出，标 [[待确认]] 交作者。

### 第 7 步 输出

写 /app/output/result.json，必须是合法 JSON，必含：

- case_id、status、output_contract 中每个字段。
- methods_section：写好的方法与实验章节正文（可编辑）。
- steps：步骤序列（每步含 input、operation、output、condition）。
- parameters：参数表（name、value、unit、target、source）。
- datasets：数据集与划分（name、version、size、split、preprocessing、usage）。
- controls：对照实验（baseline、version、same_budget、metric、statistics）。
- reproducibility：复现清单（code_version、environment、seed、commands、data_access）。
- gaps：缺口与待确认项（item、source、question）。
- limitations：限制条件（指向具体失效场景）。
- sources、uncertainty、change_log。

## 自检清单

核对：步骤设置参数数据集对照重复是否写全；每个参数取值与来源是否与配置日志代码一致、有无补造数值；数据集版本划分与随机方式是否明确；对照条件是否可比（同预算、同指标、同统计）；复现清单是否给全；缺口与限制是否显式标注；result.json 是否合法 JSON 且含 output_contract 全字段与 case_id。

## 异常处理

材料缺失：标 [[材料缺失]] 并在 gaps 列出，不编造。配置冲突：以实际运行的配置为准，冲突在 uncertainty 列出。参数无来源：标 [[待确认]]，不写。数据集版本不明：标 [[版本不明]] 并说明。权限不足：标 failed 或 partial。多实验条件混排：按实验分组描述，不串台。数值不一致：以日志/代码为准，正文不写与材料矛盾的数值。

## 资源

templates/methods-schema.json（要素字段、参数表、复现清单模板）、scripts/audit.py（参数来源与结果结构审计）、README.md。核心写作按本文规则完成。
