# 内部业务需求的 AI 九步协作

面向产品经理的 Agent Skill。从内部业务背景、需求调研和原型设计，一路支持到 PRD、评审交付与上线培训。每次执行用户指定的步骤，所有产物的修正与确认都在当前对话中衔接。

## 在 Codex 中使用

将 `skills/pm-tob-workflow/` 整个目录复制到 Codex 的用户技能目录，或放到项目的 `.agents/skills/` 下。也可以在仓库发布后用 Codex 的 skill-installer 从 GitHub 安装 `skills/pm-tob-workflow`。

在对话里输入以下任一请求。

- 「用 $pm-tob-workflow 做第 2 步，先整理这份会议记录。」
- 「用 $pm-tob-workflow 只做第 7 步。以我刚保存的 PRD 为准，撤回权限还在等业务确认。」
- 「这张状态图是业务确认版。以它为依据做第 4 步，我会在右侧预览里逐页确认。」

其他兼容 Agent Skills 的工具可按各自的方式加载同一技能目录。预览、可编辑文件与线上同步依赖工具和项目已有的能力。
