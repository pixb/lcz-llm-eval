# AGENTS.md

本仓库用于 lcz 大模型评估（<https://lcz.me>）。贡献指南见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 核心约定

- `cases/` 下**每个案例就是一个 `.txt` 文件**，文件名即案例 ID，格式为 `<NNN>_<short_name>.txt`（如 `004_svg_pelican_bicycle.txt`），序号递增且唯一，名称用小写下划线。
- txt 文件里**只写提示词本身**。
- 用户给出提示词时，**原样写入**；提示词语种跟随用户原文（中英文均可）。

## 结果报告

- 每次测试前清空 `results/`，由执行测试的 agent 生成 `results/report.md`。
- 测试结果集中在 `results/report.md`，每个案例一节，节名与案例文件名一致（去掉 `.txt`）。
- 每节先用代码块放该案例的提示词，下面接一张表。
- 每节一张表，列为：Agent、使用模型、输入 token、输出 token、缓存 token、费用 (USD)、耗时 (s)、结果、备注。
- 案例产物放在 `results/<case-name>/` 目录，目录名由案例文件名去掉 `.txt` 后把 `_` 换成 `-`，例如 `001_bagua_webpage.txt` → `results/001-bagua-webpage/`；表格「结果」列填写产物路径。
- 执行案例时由 agent 直接在对应表格新增一行，填入自身运行信息：使用的模型、token 用量、费用、实际耗时和结果。

## 新增案例流程

1. 取下一个可用序号 `NNN`，按 `<NNN>_<short_name>.txt` 命名。
2. 在 `cases/` 下创建该文件，内容只有用户给出的提示词。
3. 在 `results/report.md` 增加同名小节和一张空表（该文件由每次测试的 agent 生成）。
4. 测试时在 `results/` 下建立用 `-` 分隔的案例目录，把产物放进去。
5. 同步更新 `README.md` 中的目录结构和案例列表。

## 常用命令

```bash
ls cases                      # 查看所有案例
cat cases/<case>.txt          # 查看某个提示词
git status --short            # 查看变更
```
