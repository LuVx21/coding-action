# 功能清单

## 已实现

### 同步上游仓库（syncfork，gh 轻量版）

- 位置：`.github/actions/syncfork/action.yml`
- 能力：供其他仓库的 workflow 引用的 composite action，将上游仓库指定分支的新提交快进同步到当前仓库；同步由 GitHub 服务端完成，runner 无需 checkout。
- 上游取值：fork 仓库固定同步父仓库，非 fork 仓库必须通过 `upstream` 指定上游（fork 场景 `gh repo sync` 会忽略 `--source`）。
- 分支：留空时从 GitHub API 读取当前仓库默认分支，不依赖触发事件的 payload（可用于 `schedule`）。
- 同步策略：仅快进。与上游分叉（本地有额外提交，即使无文件冲突）时同步失败，需人工处理后重试；不使用 `--force`，不改写历史。
- 输入：`upstream`（可选，`owner/repo`，仅非 fork 仓库生效）、`branch`（可选，默认当前仓库默认分支）。
- 输出：`updated`、`mode`（`up-to-date` / `synced`）、`branch`、`head-sha`，并在 step summary 中展示实际同步的上游与最新提交。

### 同步上游仓库（syncfork-git，git 升级版）

- 位置：`.github/actions/syncfork-git/action.yml`
- 能力：用 git 命令行同步上游指定分支的更新，不依赖 `gh`（仅依赖 git、curl、jq）；支持任意上游仓库，分叉时自动生成合并提交，冲突时中止并列出冲突文件。
- 上游取值：`upstream` 传入优先，留空时自动取当前 fork 仓库的父仓库；非 fork 仓库且留空则报错。
- 分支：留空时从 GitHub API 读取当前仓库默认分支，不依赖触发事件的 payload。
- 同步策略：`up-to-date`（无更新）、`fast-forward`（快进）、`merge`（生成 `chore: sync upstream <owner/repo> (<branch>)` 合并提交）；合并冲突时 `git merge --abort` 并列出冲突文件，不推送任何改动。
- 输入：`upstream`、`branch`，与轻量版一致。
- 输出：`updated`、`mode`（`up-to-date` / `fast-forward` / `merge`）、`branch`、`head-sha`，并在 step summary 中展示同步结果。

### 调用前提（两个版本通用）

- 令牌由调用方在 `env` 中传入 `SYNC_TOKEN: ${{ secrets.SYNC_TOKEN }}`（composite action 不能直接读取 `secrets` 上下文），未设置时回退到 `github.token`；使用 `github.token` 时需 `permissions: contents: write`。
- 上游更新含 `.github/workflows/` 文件时，classic PAT 需 `repo` + `workflow` 权限，细粒度 PAT 需 `Contents: 读写`；`github.token` 无 `workflows` 权限会失败。
- 使用 PAT 推送会触发目标仓库的 `on: push` 工作流，调用方应配置 `concurrency` 避免重复运行。
- 升级版还需先执行 `actions/checkout` 并将 `fetch-depth` 设为 `0`（浅克隆会尝试补全历史，仍失败则报错）。

升级版示例：

```yaml
on:
  schedule:
    - cron: '20 1 * * *'
  workflow_dispatch:

permissions:
  contents: write

concurrency:
  group: syncfork-${{ github.repository }}
  cancel-in-progress: false

jobs:
  sync:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    env:
      SYNC_TOKEN: ${{ secrets.SYNC_TOKEN }}
    steps:
      - uses: actions/checkout@v7
        with:
          fetch-depth: 0
      - uses: LuVx21/coding-action/.github/actions/syncfork-git@main
```
