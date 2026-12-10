# Contributing

欢迎为 lcz 大模型评估贡献案例、运行结果或文档改进。项目地址：<https://lcz.me>

## 新增案例

1. 取下一个可用序号 `NNN`，文件名格式为 `cases/<NNN>_<short_name>.txt`。
2. 文件名用小写字母、数字和下划线 `_` 分隔。
3. 文件内容只写提示词本身，保持用户给出的原文。
4. 在 `README.md` 的目录结构和案例表中同步加入新案例。
5. 提交 PR 时说明案例考察的能力点。

## 运行案例

1. 测试前清空 `results/`。
2. 从 `cases/<case>.txt` 读取提示词，原样发给被测 agent。
3. 用你自己的 agent（pi、opencode、codex 等均可）运行案例。
4. 把产物保存到 `results/<case-name>/`：目录名由案例文件名去掉 `.txt` 后把 `_` 换成 `-`。
5. 生成 `results/report.md`，每个案例一节：先放提示词代码块，下面放表格。

报告表格列：

| Agent | 使用模型 | 输入 token | 输出 token | 缓存 token | 费用 (USD) | 耗时 (s) | 结果 | 备注 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |

模型、token、费用取 agent 自身提供的用量数据；耗时取实际运行时间；「结果」列填写产物在 `results/<case-name>/` 下的路径。

## PR 检查清单

- 案例 ID 唯一且序号递增。
- 提示词文件命名使用 `_`，内容只有提示词。
- `README.md` 已同步更新。
- 报告格式与现有案例一致。
- 提交内容集中在 `cases/` 与文档，`results/` 保留在本地由 agent 生成。

贡献即表示你同意按仓库的 [MIT License](LICENSE) 使用你的提交。
