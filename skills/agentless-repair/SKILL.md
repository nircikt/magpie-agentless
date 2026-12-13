---
name: agentless-repair
description: 用 Agentless（OpenAutoCoder）的「层级定位 → 多候选补丁 → 复现/回归测试重排序」三段式修 bug；适合定位不清、反复改不对、修复后引入回归、想用确定性流水线替代自由摸索的场景。
whenToUse: 修复仓库缺陷、报错定位困难、同一 bug 反复修不好、修复需要回归验证，或要把修复流程改成确定性流水线时使用；一次能改对的小修不必套用。
---

# Agentless 三段式修复（本机落地版）

源码已在本机：`vendor/Agentless/`（clone 自 OpenAutoCoder/Agentless，MIT）。
核心思想：**把修 bug 拆成确定性流水线，而不是让模型自由探索**。定位、生成、验证各司其职，验证结果决定哪个补丁被采用。

## 什么时候用

- 只知道报错、不知道改哪里 → 用它的层级定位
- 一个 bug 改了几次都不对 → 用多候选补丁 + 测试重排序，而不是继续赌同一个补丁
- 修好了却引入新问题 → 用回归测试筛选
- 简单且已定位的小修：直接改 + 跑验收（走 `task-acceptance` 即可，不必套全流程）

## 三段流程

### 1. 层级定位（Localization）
按 **仓库 → 文件 → 类/函数 → 具体编辑行** 逐层收窄，每层都有明确输出，不许跳层：
- 先用目录结构 + `grep`/符号检索列出候选文件，说明每个文件与报错的关系
- 在候选文件内定位到具体类/函数
- 最后给出**行号区间**作为编辑位置
- 源码参考：`agentless/fl/`（`localize.py` 是文件级，`FL.py` 是层级实现）

### 2. 多候选补丁（Repair）
- 对同一编辑位置生成**多个**候选修复（不同思路，不是同一补丁换格式）
- 用统一 diff 格式，每个候选都能独立应用、独立回滚
- 不合并、不叠加候选；候选之间保持独立以便逐个验证
- 源码参考：`agentless/repair/repair.py`（`--max_samples` 控制采样预算）

### 3. 补丁验证与重排序（Patch Validation）
- **先写复现测试**：能在未修复代码上失败、在修复后通过，证明真的修的是这个 bug
- **再跑回归测试**：已有测试不许因为补丁而变红
- 按测试结果给候选排序，只提交通过复现 + 回归的那一个；全部失败则回到第 1 段重新定位，而不是硬交
- 源码参考：`agentless/test/`
- 汇报遵守 `task-acceptance`：贴真实测试输出，不写"应该修好了"

## 与 task-acceptance 的分工

- `agentless-repair`：怎么找、怎么改、怎么选补丁
- `task-acceptance`：每段 ≤15 步、段末验收、断点续跑、绕圈熔断
- 两者同时命中时：三段各自作为独立段，验收命令写进 `accept.md`，状态追加到 `task-state.jsonl`

## 可选：真跑 Agentless 本体（非必需）

日常修自己的仓库用上面的流程即可，**不需要安装**。要跑它的原始代码：

```powershell
# 依赖较重（requirements.txt 含 llama-index、datasets、swebench），建议独立 venv，别污染 DSH 运行时
py -3.11 -m venv vendor\Agentless\.venv
vendor\Agentless\.venv\Scripts\python.exe -m pip install -r vendor\Agentless\requirements.txt
# 环境变量：PYTHONPATH 指向仓库根
```

接本机 magpie 模型（已核对源码 `agentless/util/model.py` + `api_requests.py`）：
- `--backend openai` 时走 `openai.OpenAI(base_url=None)`，SDK 默认读 `OPENAI_BASE_URL`，模型名原样透传
- 因此设 `OPENAI_BASE_URL=http://127.0.0.1:3425/v1`，`--model` 填 magpie 里真实存在的 id（如 `group/never-stuck`）即可；本机网关当前不要求 Authorization
- `--backend deepseek` 是写死 `https://api.deepseek.com` 的，**不要**用它走本机网关
- 跑 SWE-bench 基准另需 Docker 与数据准备，见仓库 `README_swebench.md`

> 状态说明：流程部分可直接用；Agentless 本体在本机尚未实跑验证，首次运行如有报错按真实输出修。
