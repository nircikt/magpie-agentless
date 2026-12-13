# magpie-agentless-repair

`agentless-repair` skill：Agentless / OpenAutoCoder 的「层级定位 → 多候选补丁 → 复现/回归测试重排序」三段式修 bug 工作流，本机落地版。

## 内容

- `skills/agentless-repair/SKILL.md`

## 安装到 DSH / magpie

```powershell
git clone https://github.com/nircikt/magpie-agentless-repair.git
cd magpie-agentless-repair
Copy-Item -Recurse skills\agentless-repair <DSH_HOME>\skills\
```
