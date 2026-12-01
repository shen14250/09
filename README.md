# 方法与实验章节写作 Skill（methods-experiments-writer）

把散落的代码/配置/日志/数据说明整理成可执行、可复核、可复现的方法与实验章节。重点解决四个难点：

| 难点 | 机制 |
|-|-|
| 写得全 | 步骤/设置/参数/数据集/对照/重复全覆盖，每步输入-操作-输出-条件 |
| 写得准 | 每个参数取值带来源（配置/日志/代码位置），正文与参数表对齐，不补造数值 |
| 做得着 | 复现清单（代码版本/环境/种子/命令/数据获取方式） |
| 说得住 | 缺口标 [[待确认]] 交作者，限制落到具体失效场景 |

## 目录

```
SKILL.md                       Skill 本体（规则、工作流、异常处理）
templates/methods-schema.json  参数表、数据集、复现清单、缺口字段模板
README.md                      本文档
```

## 使用流程

1. 读 /input/case.json、/input/task.md 与代码/配置/日志/数据说明。
2. 从材料抽取要素（每项带来源）。
3. 组织方法步骤（训练/验证/测试分开）。
4. 生成参数表并与正文对齐。
5. 数据集与划分、对照实验（同预算同指标同统计）。
6. 复现清单与限制条件。
7. 写 /app/output/result.json（methods_section + steps + parameters + datasets + controls + reproducibility + gaps + limitations）。

## 结果自检

写完运行 `python3 /skills/weekly-skill/scripts/audit.py --kind methods --case /input/case.json --result /app/output/result.json --report /app/work/audit.json`。修复全部 errors 后重跑；再将正文每个参数与配置、日志和代码台账逐项对齐。

## 限制

- 无来源的数值不写，标 [[待确认]]；材料缺失不编造。
- 以日志/代码为准，正文不写与材料矛盾的数值。
- 正式案例与白板由平台提供，本仓库不预置任何正式案例答案。
