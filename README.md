<img src="docs/banner.jpg" alt="lcz LLM Eval — 面向大模型 Agent 的提示词评测" width="100%">

<h1><img src="docs/logo.png" alt="lcz logo" width="28" valign="middle"> lcz LLM Eval</h1>

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)
[![Cases](https://img.shields.io/badge/cases-5-blue.svg?style=flat-square)](cases/)
[![Site](https://img.shields.io/badge/site-lcz.me-6366f1.svg?style=flat-square)](https://lcz.me)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-success.svg?style=flat-square)](CONTRIBUTING.md)

A lightweight prompt benchmark for LLM agents · 面向大模型 agent 的轻量提示词评测集。

本项目用于 **lcz 大模型评估**（<https://lcz.me>）：`cases/` 存放测试案例（每个案例是一个只含提示词的 txt 文件），`results/report.md` 用表格汇总各案例的测试结果。

## Quick start

```bash
git clone git@github.com:pixb/lcz-llm-eval.git
cd lcz-llm-eval
cat cases/001_bagua_webpage.txt
```

把提示词发给你的 agent，将产物保存到 `results/<case-name>/`，并在 `results/report.md` 中填写运行信息。详见 [使用流程](#使用流程) 和 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 目录结构

```text
lcz-llm-eval/
├── README.md                       # 本说明
├── AGENTS.md                       # 仓库约定（供 AI agent 阅读）
├── CONTRIBUTING.md                 # 贡献指南
├── LICENSE                         # MIT 许可证
├── .gitignore                      # 忽略 results/
├── docs/                           # 文档配图
│   ├── banner.jpg                  # 项目 banner
│   └── logo.png                    # 网站图标
├── cases/                          # 测试案例：每个案例一个 txt 文件
│   ├── 001_bagua_webpage.txt       # 提示词：生成一个网页表达中国传统八卦文化
│   ├── 002_svg_schrodinger_cat.txt # 提示词：生成SVG表达薛定谔的猫思想实验
│   ├── 003_svg_thorium_msr.txt     # 提示词：生成一个SVG表达钍基熔盐堆运行原理
│   ├── 004_svg_pelican_bicycle.txt # 提示词：HTML 中 SVG 绘制鹈鹕骑自行车的 2D 动画
│   └── 005_happiness_constraint.txt # 提示词：描述幸福的感觉，50-80 字，禁用「幸福」「快乐」
└── results/                        # 每次测试前清空
    ├── report.md                   # 测试报告：每案例一节，提示词代码块 + 表格
    └── <case-name>/                # 案例结果目录，用 `-` 分隔，存放该案例产物
        └── result.*
```

## `cases/` 案例组织形式

- 每个案例就是一个 `.txt` 文件，文件名即案例 ID（如 `001_bagua_webpage.txt`）。
- 文件里只有提示词本身。

当前案例：

| 案例文件 | 提示词 |
| --- | --- |
| `001_bagua_webpage.txt` | 生成一个网页表达中国传统八卦文化 |
| `002_svg_schrodinger_cat.txt` | 生成SVG表达薛定谔的猫思想实验 |
| `003_svg_thorium_msr.txt` | 生成一个SVG表达钍基熔盐堆运行原理 |
| `004_svg_pelican_bicycle.txt` | 创建一个 HTML，内容是 SVG 绘制一个鹈鹕骑自行车的 2D 动画。 |
| `005_happiness_constraint.txt` | 写一段话描述幸福的感觉，50-80 字，禁用「幸福」「快乐」 |

## `results/` 报告组织形式

- 每次测试前清空 `results/`，由执行测试的 agent 生成 `results/report.md`。
- 测试结果集中在 `results/report.md`，每个案例一节，节名与案例文件名一致（去掉 `.txt`）。
- 每节先用代码块放该案例的提示词，下面接一张表。
- 每节一张表，列为：Agent、使用模型、输入 token、输出 token、缓存 token、费用 (USD)、耗时 (s)、结果、备注。
- 每个案例的产物放在 `results/<case-name>/` 目录：目录名由案例文件名去掉 `.txt` 后把 `_` 换成 `-` 得到，例如 `001_bagua_webpage.txt` → `results/001-bagua-webpage/`；表格「结果」列填写产物在该目录下的路径。
- 执行案例的 agent 直接在对应表格中新增一行，填写自身提供的模型与用量数据，以及实际运行耗时和结果。

## 使用流程

1. 取 `cases/<case>.txt` 中的提示词，原样发给被测模型。
2. 把产物保存到 `results/<case-name>/`（目录名用 `-` 分隔）。
3. 在 `results/report.md` 对应案例的表格里新增一行，填写 Agent、使用模型、token、费用、耗时与结果路径。`results/` 每次测试前清空。

## 新增案例

1. 在 `cases/` 下新建 `<NNN>_<short_name>.txt`，内容只写提示词。
2. 在 `results/report.md` 中增加同名小节和一张空表（该文件由每次测试的 agent 生成）。
3. 测试时在 `results/` 下建立用 `-` 分隔的案例目录存放产物。
4. 同步更新 `README.md` 中的目录结构和案例列表。

## Contributing

欢迎新增案例、提交运行结果或改进文档，详见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## License

本项目采用 [MIT License](LICENSE)。
