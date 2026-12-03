# FocusLog · Agent 入口

项目级执行合同以 `CODEBUDDY.md` 为准。本文件只提供最短定位，不复制其目录职责和红线。

- 功能、用户入口与隐私模型见 `README.md`。
- 目录职责、禁止事项和分任务入口见 `CODEBUDDY.md`。
- 快速验证：`python 工具\检查面板.py`。
- 历史日志兼容性：`python tests\selftest.py`。
- 改过 Python 后可运行 `工具\build.bat` 重新打包三个 exe。
- `专注记录` 中的用户数据只追加，不手工修改、覆盖或删除。
- 发版只走 `python 工具\发版.py`，带 `--push` 前必须获得用户当次授权。

<!-- workspace-context:start -->
## 跨项目工作区合同
- 上下文层级固定为 `global → workspace → project → restricted`；近目录规则只追加约束，不能放宽工作区安全边界。
- 项目命名空间：`个人工具/focuslog`；当前可见性：`project`；读取层级：`global`、`workspace`、`project`。
- 跨项目访问模式：`index-only`；允许引用的项目摘要：无。默认只读能力索引或脱敏摘要，不读取其他项目正文。
- `restricted` 覆盖凭据、招聘材料、家庭资料、真实联系方式和私有路径；默认拒绝跨项目读取。受限路径规则：`.codebuddy/memory/**`、`credentials/**`、`secrets/**`、`当前/**`、`私有/**`、`资料/**`。
- 跨项目读取前如不能确定边界，先运行 `node "<WS>\60_知识库\.tools\workspace-context-access.mjs" --from "<当前项目>" --target "<目标>" --action read|metadata --json`；deny 或 metadata-only 不得绕过。
- 项目记忆只记本项目流水，不承接跨项目硬口径或当前队列。
- 开工按 `<WS>\60_知识库\10_主题\10_Agent工作流\WORKFLOW.md` §1.1 的任务档阅读矩阵读取。默认读 `<WS>\00_记忆中枢\HANDOFF.md` 与项目任务档；身份、求职或偏好再读 `<WS>\00_记忆中枢\MEMORY.md`；写记忆或提升经验再读 `<WS>\00_记忆中枢\PROMOTE.md`；部署、规则、Hook、索引或边界不清时读 WORKFLOW 对应章节并升级，定位不到章节时读 §1–§8。
- 动手前先查已有能力：`node "<WS>\60_知识库\.tools\lookup.mjs" <关键词>`。
- 知识库通过 `kb` MCP 或 `60_知识库` 下的 Markdown 文件读写；Obsidian 未运行不影响检索、读取、索引、体检与备份，Obsidian 只承载 UI。
- `<WS>` 是向上找到同时含 `00_记忆中枢`、`05_Agent配置`、`60_知识库` 的目录；主力默认关键词 `D:\Desktop\Agent工作区`，后备 `E:\桌面\Agent工作区`，脚本不得无条件写死盘符。
<!-- workspace-context:end -->
