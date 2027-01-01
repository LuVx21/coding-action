# 功能清单

## 分支整合（sync-branch）

将源仓库（`source-repo`）指定分支的更新整合到目标仓库（`target-repo`）的指定分支，既支持跨仓库的 fork 同步，也支持同一仓库内的分支整合（如 `main` → `luvx/sync`），支持多种整合策略。

- 位置：`.github/actions/sync-branch/action.yml`
- 能力：先用参数检查步骤校验输入，再读取目标仓库信息确定源仓库与分支。跨仓库且满足 fork 条件（源仓库是目标仓库的父仓库、两者属不同所有者、源/目标分支同名）时，用 GitHub compare API 判断目标分支与源分支的关系，仅源分支有新提交时走服务端 `gh repo sync` 快进，**无需 checkout、无需 clone**（runner 未安装 gh 时自动从 cli/cli 最新 Release 下载二进制到临时目录使用，安装失败或平台不支持时降级为 git 路径完成同样的快进）；其余情况（与源分支分叉且策略为 merge/rebase、同仓库分支整合、分支名不同、同属一个所有者、目标尚无该分支）按需 `git init` + fetch 到 `$RUNNER_TEMP` 下的临时目录完成合并/变基与推送，不依赖也不污染调用方工作区，结束后自动清理临时目录与凭据。workflow 可放在任意仓库中运行；同仓库分支整合始终走 git 路径。
- 仓库与分支参数：
  - `target-repo`：目标仓库（`owner/repo`），留空默认当前运行 workflow 的仓库。
  - `source-repo`：源仓库，留空自动取 `target-repo` 的父仓库；目标仓库不是 fork 且留空则报错。显式指定非父仓库的源仓库时跳过 gh 通道直接走 git；同仓库分支整合时必须显式指定为目标仓库自身。
  - `target-branch`：目标分支，留空取 `target-repo` 的默认分支（不是运行 workflow 的仓库的默认分支）。
  - `source-branch`：源分支，留空与 `target-branch` 相同。支持不同名分支整合（如 `main` → `luvx/sync`、`master` → `main`）；分支名不同时 `gh` 的 `merge-upstream` 不支持，自动走 git 路径。
  - 同仓库整合时 `source-branch` 与 `target-branch` 不能相同，参数检查阶段直接报错。
  - `target-repo` 与当前运行 workflow 的仓库不同时，`github.token` 不可用（它只授权当前仓库本身，同属一个用户也不跨仓库授权），必须通过 `token` 或 `env.SYNC_TOKEN` 传入对 `target-repo` 有写入权限的 PAT，否则参数检查阶段直接报错；源仓库为私有仓库时该令牌还需有源仓库读权限；同仓库整合可直接使用 `github.token`（需 `permissions: contents: write`）。
  - workflow 放在源仓库时，跨仓库同步会把这份 workflow 文件推入目标仓库的默认分支，目标仓库也会按同样的触发条件运行它；需加 `if: github.repository == '<源仓库 owner/repo>'` 只让源仓库那份生效，或把 workflow 放到第三方仓库。
- 整合策略：`fast-forward`（默认，能快进则快进，分叉即拒绝且不推送）、`merge`（生成合并提交，提交信息为 `chore: sync from <source-repo> (<target-branch>)`，不同名分支时为 `(<source-branch> -> <target-branch>)`）、`rebase`（将目标分支提交变基到源分支后以 `--force-with-lease` 强推）。另有 `up-to-date`（源分支无新提交、目标分支领先源分支）状态；merge/rebase 冲突时中止并列出冲突文件，不推送任何改动；rebase 会改写目标分支提交 SHA，有协作者或开放 PR 时强推会打断对方，分支保护也可能拒绝；目标分支与源分支没有共同祖先时明确报错，不会尝试合并无关历史。
- 输入：`target-repo`、`source-repo`、`target-branch`、`source-branch`、`strategy`（`fast-forward` / `merge` / `rebase`，默认 `fast-forward`）、`token`，均可选。
- 输出：`updated`、`mode`（`up-to-date` / `fast-forward` / `merge` / `rebase`）、`target-repo`、`target-branch`、`source-branch`、`head-sha`，并在 step summary 中展示整合结果。
- 错误处理：参数检查步骤先校验仓库/分支格式（owner 不以 `-` 结尾、repo 不以 `.git` 结尾）、同仓库时源/目标分支不同、策略取值、分支名合法性、令牌不含空白，以及跨仓库时的令牌要求（禁止把 `github.token` 通过 `with.token` 或 `env.SYNC_TOKEN` 传入）；所有 GitHub API 调用在失败时输出 HTTP 状态码与接口返回的错误信息（网络超时另作提示）；权限不足、分支不存在、网络错误等直接失败，不会被误判为「分叉」而降级。临时目录兼容 Windows runner 的 `RUNNER_TEMP` 路径，退出时清理凭据环境变量与 git 认证配置。

### 调用前提

- 令牌优先级：`inputs.token` > `env.SYNC_TOKEN` > `github.token`；composite action 不能直接读取 `secrets` 上下文，需由调用方通过 `with.token` 或 `env` 传入 `${{ secrets.SYNC_TOKEN }}`；使用 `github.token` 时需 `permissions: contents: write`。
- 源分支更新含 `.github/workflows/` 文件时，classic PAT 需 `repo` + `workflow` 权限，细粒度 PAT 需 `Contents: 读写` 与 `Workflows: 读写`；`github.token` 无 `workflows` 权限会失败。
- 使用 PAT 推送会触发目标仓库的 `on: push` 工作流，调用方应配置 `concurrency` 避免重复运行。
- 无需 `actions/checkout` 或 `fetch-depth: 0`：跨仓库快进在服务端完成，仅分叉/跨分支/同仓库整合时在 `$RUNNER_TEMP` 临时目录拉取所需分支。
- runner 需具备 `curl`、`jq`、`git`、`base64`；`gh` 仅服务端快进路径使用，未安装时自动从 cli/cli 最新 Release 下载对应平台二进制到 `$RUNNER_TEMP`（不改系统环境），安装失败或平台不支持时降级为 git 路径（GitHub 托管 runner 默认自带）。

### 调用示例

workflow 放在目标仓库（同步自身默认分支 ← 父仓库同名分支）：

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
  group: sync-branch-${{ github.repository }}
  cancel-in-progress: false

jobs:
  sync:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: LuVx21/coding-action/.github/actions/sync-branch@main
        with:
          strategy: ${{ inputs.strategy || 'fast-forward' }}
          token: ${{ secrets.SYNC_TOKEN || github.token }}
```

workflow 放在第三方仓库，指定目标仓库并跨分支同步（源 `o/A:master` → 目标 `o/B:main`）：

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
      - uses: LuVx21/coding-action/.github/actions/sync-branch@main
        with:
          target-repo: o/B
          source-repo: o/A
          target-branch: main
          source-branch: master
          token: ${{ secrets.SYNC_TOKEN }}
```

workflow 放在仓库自身，同仓库分支整合（`main` → `luvx/sync`，`target-repo` 留空即当前仓库，`token` 留空走 `github.token`）：

```yaml
on:
  schedule:
    - cron: '0 8 * * *'
  workflow_dispatch:

permissions:
  contents: write

concurrency:
  group: sync-branch-${{ github.repository }}
  cancel-in-progress: false

jobs:
  sync:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: LuVx21/coding-action/.github/actions/sync-branch@main
        with:
          source-repo: LuVx21/coding-action
          source-branch: main
          target-branch: luvx/sync
          strategy: merge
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
