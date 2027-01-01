# 功能清单

## 同步上游仓库（syncfork-git）

将上游仓库指定分支的更新同步到目标 fork 仓库，支持指定下游仓库、上下游不同分支与多种整合策略。

- 位置：`.github/actions/syncfork-git/action.yml`
- 能力：先用参数检查步骤校验输入，再用 GitHub compare API 判断目标分支与上游分支的关系，按情况选择通道：上游用新提交且上下游分支同名、上游是 fork 的父仓库、且 fork 与上游属不同所有者时走服务端 `gh repo sync` 快进，**无需 checkout、无需 clone**；与上游分叉、上下游分支名不同、fork 与上游同属一个所有者、或 fork 尚无目标分支时，才按需 `git init` + fetch 到 `$RUNNER_TEMP` 下的临时目录完成合并/变基与推送，不依赖也不污染调用方工作区，结束后自动清理临时目录与凭据。workflow 可放在 fork 仓库、上游仓库或第三方仓库中运行。
- 仓库参数：
  - `fork-repo`：下游 fork 仓库（`owner/repo`），留空默认当前运行 workflow 的仓库。
  - `upstream`：上游仓库，留空自动取 `fork-repo` 的父仓库；`fork-repo` 不是 fork 且留空则报错。显式指定非父仓库的上游时跳过 gh 通道直接走 git。
  - `fork-repo` 与当前运行 workflow 的仓库不同时，`github.token` 不可用（它只授权当前仓库本身，同属一个用户也不跨仓库授权），必须通过 `token` 或 `env.SYNC_TOKEN` 传入对 `fork-repo` 有写入权限的 PAT，否则参数检查阶段直接报错；上游为私有仓库时该令牌还需有上游读权限。
  - workflow 放在上游仓库时，同步会把这份 workflow 文件推入 fork 的默认分支，fork 也会按同样的触发条件运行它；需加 `if: github.repository == '<上游 owner/repo>'` 只让上游那份生效，或把 workflow 放到第三方仓库。
- 分支参数：
  - `fork-branch`：`fork-repo` 要同步的目标分支，留空取 `fork-repo` 的默认分支（不是运行 workflow 的仓库的默认分支）。
  - `upstream-branch`：上游要同步的分支，留空与 `fork-branch` 相同。支持上下游不同名同步（如上游 `master` → fork `main`）；分支名不同时 `gh` 的 `merge-upstream` 不支持，自动走 git 路径。
- 同步策略：`fast-forward`（默认，能快进则快进，分叉即拒绝且不推送）、`merge`（生成合并提交，提交信息为 `chore: sync upstream <owner/repo> (<fork-branch>)`，跨分支时为 `(<upstream-branch> -> <fork-branch>)`）、`rebase`（将本地提交变基到上游后以 `--force-with-lease` 强推）。另有 `up-to-date`（无上游更新、本地领先上游）状态；merge/rebase 冲突时中止并列出冲突文件，不推送任何改动；rebase 会改写本地提交 SHA，有协作者或开放 PR 时强推会打断对方，分支保护也可能拒绝；目标分支与上游分支没有共同祖先时明确报错，不会尝试合并无关历史。
- 输入：`fork-repo`、`upstream`、`fork-branch`、`upstream-branch`、`strategy`（`fast-forward` / `merge` / `rebase`，默认 `fast-forward`）、`token`，均可选。
- 输出：`updated`、`mode`（`up-to-date` / `fast-forward` / `merge` / `rebase`）、`fork-repo`、`fork-branch`、`upstream-branch`、`head-sha`，并在 step summary 中展示同步结果。
- 错误处理：参数检查步骤先校验仓库/分支格式（owner 不以 `-` 结尾、repo 不以 `.git` 结尾）、`upstream` 不等于 `fork-repo`、策略取值、分支名合法性、令牌不含空白，以及跨仓库时的令牌要求（禁止把 `github.token` 通过 `with.token` 或 `env.SYNC_TOKEN` 传入）；所有 GitHub API 调用在失败时输出 HTTP 状态码与接口返回的错误信息（网络超时另作提示）；权限不足、分支不存在、网络错误等直接失败，不会被误判为「分叉」而降级。临时目录兼容 Windows runner 的 `RUNNER_TEMP` 路径，退出时清理凭据环境变量与 git 认证配置。

### 调用前提

- 令牌优先级：`inputs.token` > `env.SYNC_TOKEN` > `github.token`；composite action 不能直接读取 `secrets` 上下文，需由调用方通过 `with.token` 或 `env` 传入 `${{ secrets.SYNC_TOKEN }}`；使用 `github.token` 时需 `permissions: contents: write`。
- 上游更新含 `.github/workflows/` 文件时，classic PAT 需 `repo` + `workflow` 权限，细粒度 PAT 需 `Contents: 读写` 与 `Workflows: 读写`；`github.token` 无 `workflows` 权限会失败。
- 使用 PAT 推送会触发目标仓库的 `on: push` 工作流，调用方应配置 `concurrency` 避免重复运行。
- 无需 `actions/checkout` 或 `fetch-depth: 0`：快进在服务端完成，仅分叉/跨分支时在 `$RUNNER_TEMP` 临时目录拉取所需分支。
- runner 需具备 `curl`、`jq`、`git`、`gh`（快进路径使用 `gh`，GitHub 托管 runner 默认自带）。

### 调用示例

workflow 放在 fork 仓库（同步自身默认分支 ← 父仓库同名分支）：

```yaml
on:
  schedule:
    - cron: '17 8 * * *'
  workflow_dispatch:
    inputs:
      strategy:
        description: 同步策略
        required: true
        default: fast-forward
        type: choice
        options:
          - fast-forward
          - merge
          - rebase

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
      - uses: LuVx21/coding-action/.github/actions/syncfork-git@main
        with:
          strategy: ${{ inputs.strategy || 'fast-forward' }}
          token: ${{ secrets.SYNC_TOKEN || github.token }}
```

workflow 放在第三方仓库，指定下游仓库并跨分支同步（上游 `o/A:master` → fork `o/B:main`）：

```yaml
on:
  schedule:
    - cron: '17 8 * * *'
  workflow_dispatch:

jobs:
  sync:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: LuVx21/coding-action/.github/actions/syncfork-git@main
        with:
          fork-repo: o/B
          upstream: o/A
          fork-branch: main
          upstream-branch: master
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
