# 更新日志

## 未发布

- 同步项目、插件元数据、Python 包和锁文件的 1.2.0 版本号；自动发布前必须通过锁文件、代码检查、测试和构建。

- 新增 main 分支 pyproject.toml 版本变动自动创建 GitHub Release 的工作流，并同步到 uv-project-template。

- 将 Ruff 本地 system 钩子替换为官方 pre-commit Python 钩子，修复 `Executable uv not found`。
- 将钩子 Ruff 固定为与当前 uv.lock 一致的 0.17.5，并在 CI 执行全部 pre-commit 钩子。
- 补充 pre-commit 安装及全量检查说明。

## v1.1.0 — 2026-11-17

- 新增 `minesweeper_start`、`minesweeper_stop` LLM 工具，支持自然语言开局和结束扫雷。
- 工具开局支持难度、自定义行列、雷数及皮肤，复用指令的会话、并发和参数校验。
- 工具结束复用真实发起者/管理员权限，不接受模型指定用户身份或目标会话。
- 移除 dashboard 页面、页面元数据及其后端接口。

## v1.0.0 — 2026-11-17

- 将 NoneBot 扫雷插件迁移为 AstrBot Star 插件，要求 AstrBot >=4.16,<5。
- 保留初级、中级、高级、自定义棋盘、18 套皮肤及命令别名。
- 支持批量挖开、标记切换、群聊共享游戏和私聊独立游戏。
- 保留首次挖开安全、挖开全部安全格或正确标记全部地雷获胜。
- 修复满雷棋盘导致布雷死循环，改为有界抽样及迭代展开。
- 增加超时回收、会话容量限制、可选结束权限和卸载清理。
- 增加文本棋盘及图片发送失败时的文本回退。
- 新增 dashboard 游戏概览、配置 Schema、LOGO.png、uv 开发工具和自动化测试。
