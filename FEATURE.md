# 功能清单

## 同步上游仓库（syncfork）

将上游仓库指定分支的更新同步到当前仓库，提供两个版本，按需选用。

### 轻量版（syncfork）

- 位置：`.github/actions/syncfork/action.yml`
- 能力：供其他仓库的 workflow 引用的 composite action，将上游仓库指定分支的新提交快进同步到当前仓库；同步由 GitHub 服务端完成，runner 无需 checkout。
- 上游取值：fork 仓库固定同步父仓库，非 fork 仓库必须通过 `upstream` 指定上游（fork 场景 `gh repo sync` 会忽略 `--source`）。
- 分支：留空时从 GitHub API 读取当前仓库默认分支，不依赖触发事件的 payload（可用于 `schedule`）。
- 同步策略：仅快进。与上游分叉（本地有额外提交，即使无文件冲突）时同步失败，需人工处理后重试；不使用 `--force`，不改写历史。
- 输入：`upstream`（可选，`owner/repo`，仅非 fork 仓库生效）、`branch`（可选，默认当前仓库默认分支）、`token`（可选，留空回退 `env.SYNC_TOKEN` / `github.token`）。
- 输出：`updated`、`mode`（`up-to-date` / `synced`）、`branch`、`head-sha`，并在 step summary 中展示实际同步的上游与最新提交。

### 升级版（syncfork-git）

- 位置：`.github/actions/syncfork-git/action.yml`
- 能力：用 git 命令行同步上游指定分支的更新，不依赖 `gh`（仅依赖 git、curl、jq）；支持任意上游仓库，分叉时默认生成合并提交、可选 rebase 变基，冲突时中止并列出冲突文件；当前仓库尚无目标分支时从上游创建。
- 上游取值：`upstream` 传入优先，留空时自动取当前 fork 仓库的父仓库；非 fork 仓库且留空则报错。
- 分支：留空时从 GitHub API 读取当前仓库默认分支，不依赖触发事件的 payload。
- 同步策略：`up-to-date`（无更新）、`fast-forward`（快进）、`merge`（默认，生成 `chore: sync upstream <owner/repo> (<branch>)` 合并提交）、`rebase`（将本地提交变基到上游后以 `--force-with-lease` 强推）。冲突时中止并列出冲突文件，不推送任何改动；rebase 会改写本地提交 SHA，有协作者或开放 PR 时强推会打断对方，分支保护也可能拒绝。
- 输入：`upstream`、`branch`、`token`（与轻量版一致），另增 `strategy`（可选，`merge` / `rebase`，默认 `merge`）。
- 输出：`updated`、`mode`（`up-to-date` / `fast-forward` / `merge` / `rebase`）、`branch`、`head-sha`，并在 step summary 中展示同步结果。

### 调用前提（两版通用）

- 令牌优先级：`inputs.token` > `env.SYNC_TOKEN` > `github.token`（`env.SYNC_TOKEN` 为旧传参，保留兼容）；composite action 不能直接读取 `secrets` 上下文，需由调用方通过 `with.token` 或 `env` 传入 `${{ secrets.SYNC_TOKEN }}`；使用 `github.token` 时需 `permissions: contents: write`。
- 上游更新含 `.github/workflows/` 文件时，classic PAT 需 `repo` + `workflow` 权限，细粒度 PAT 需 `Contents: 读写`；`github.token` 无 `workflows` 权限会失败。
- 使用 PAT 推送会触发目标仓库的 `on: push` 工作流，调用方应配置 `concurrency` 避免重复运行。
- 升级版还需先执行 `actions/checkout` 并将 `fetch-depth` 设为 `0`（浅克隆会尝试补全历史，仍失败则报错）。

### 调用示例（升级版）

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
    steps:
      - uses: actions/checkout@v7
        with:
          fetch-depth: 0
      - uses: LuVx21/coding-action/.github/actions/syncfork-git@main
        with:
          token: ${{ secrets.SYNC_TOKEN }}
```

## 通用下载（download）

- 位置：`.github/actions/download/action.yml`
- 能力：从指定仓库的 Release 按文件名精确下载资产，自动识别 `.tar.gz` / `.tgz` / `.tar.bz2` / `.tbz2` / `.tar.xz` / `.txz` / `.zip` 并解压；若解压结果只有单一顶层文件或目录，最多自动下钻两层，方便调用方直接使用；普通文件自动赋予可执行权限（非 Windows）。
- 输入：
  - `repo`（必填，`owner/repo`）：目标仓库。
  - `tag`（可选，默认 `latest`）：Release 标签，`latest` 表示最新 Release。
  - `fileName`（必填）：Release 中的资产文件名，必须精确匹配，不允许路径分隔符。
  - `token`（可选）：访问 GitHub API 的令牌，留空使用 `github.token`；下载私有仓库 Release 时需传入有读取权限的令牌。
- 输出：`file-path`，下载并解压后的文件或目录绝对路径；下载文件保存在 `${{ github.workspace }}/.downloaded/<fileName>`。
- 调用前提：runner 需具备 curl、jq、tar、unzip；所有输入经环境变量传入脚本，避免命令注入。

### 调用示例

```yaml
- uses: LuVx21/coding-action/.github/actions/download@main
  with:
    repo: owner/repo
    tag: latest
    fileName: tool-linux-amd64.tar.gz
```

## 磁盘扩容（maximize）

- 位置：`.github/actions/maximize/action.yml`
- 能力：在 Linux runner 上删除预装的大体积组件（.NET、Android、Haskell、CodeQL），借助 `easimon/maximize-build-space@v10` 扩展可用磁盘空间，并在清理前后打印 `df -hT` 便于对比。
- 输入：`rootReserveMb`（可选，默认 `1536`），根分区保留空间（MB）；`swapSizeMb`（可选，默认 `2048`），Swap 大小（MB）。
- 调用前提：仅适用于 Linux（Ubuntu）runner。

### 调用示例

```yaml
- uses: LuVx21/coding-action/.github/actions/maximize@main
  with:
    rootReserveMb: '1536'
    swapSizeMb: '2048'
```
