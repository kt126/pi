<p align="center">
  <a href="https://pi.dev">
    <img alt="pi logo" src="https://pi.dev/logo-auto.svg" width="128">
  </a>
</p>
<p align="center">
  <a href="https://discord.com/invite/3cU7Bz4UPx"><img alt="Discord" src="https://img.shields.io/badge/discord-community-5865F2?style=flat-square&logo=discord&logoColor=white" /></a>
  <a href="https://www.npmjs.com/package/@earendil-works/pi-coding-agent"><img alt="npm" src="https://img.shields.io/npm/v/@earendil-works/pi-coding-agent?style=flat-square" /></a>
</p>

> 新贡献者提交的 issue 和 PR 默认会被自动关闭。维护者会每天审查自动关闭的 issue。详见 [CONTRIBUTING.md](CONTRIBUTING.md)。

# Pi

Pi 是一个极简、可扩展的智能体（agent）运行框架（harness），你可以把它改造成完全属于自己的形态。

让 Pi 适应你的工作流，而不是反过来。你可以用[扩展](packages/coding-agent/docs/extensions.md)、[技能](packages/coding-agent/docs/skills.md)、[提示词模板](packages/coding-agent/docs/prompt-templates.md)和[主题](packages/coding-agent/docs/themes.md)来定制 Pi。也可以把它们打包成 [Pi 包](packages/coding-agent/docs/packages.md)，通过 npm 或 git 分享。

Pi 自带强大的默认配置，但刻意省略了子智能体（sub-agents）和计划模式（plan mode）这类功能。你可以直接让 Pi 帮你构建想要的功能，或安装一个按你需要的方式实现的包。

你可以[交互式](packages/coding-agent/docs/usage.md)使用 Pi，用[打印模式或 JSON 模式](packages/coding-agent/docs/cli.md)将其自动化，通过 [RPC](packages/coding-agent/docs/rpc.md) 控制它，或者用 [Pi TypeScript SDK](packages/coding-agent/docs/sdk.md) 构建应用。真实世界的集成案例可参考 [OpenClaw](https://github.com/OpenClaw/OpenClaw)。

## 快速开始

安装命令行工具：

```bash
curl -fsSL https://pi.dev/install.sh | sh
```

Windows 上：

```shell
powershell -c "irm https://pi.dev/install.ps1 | iex"
```

该安装脚本会锁定所有依赖版本，后续可通过 `pi update` 更新 Pi。另一种方式是直接用 npm 安装，但这种方式不会锁定传递依赖：

```bash
npm install -g --ignore-scripts @earendil-works/pi-coding-agent
```

Pi 需要 Node.js 22.19 或更高版本。macOS、Linux 和 Windows 的安装脚本会在需要时自动安装 Node.js。在常规的 npm 安装场景下，Pi 不需要执行依赖的生命周期脚本。

在你希望 Pi 工作的目录中启动它：

```bash
cd /path/to/project
pi
```

若要使用内置的 AI 提供商，请在 Pi 中运行 `/login` 来连接订阅账号或 API 密钥。之后就可以给 Pi 派任务了。

完整的安装与使用说明见[文档](https://pi.dev/docs/latest)，演示视频请[访问 pi.dev](https://pi.dev)。

## 使用 Nix 运行

```bash
nix run github:earendil-works/pi/stable
```

`stable` 指向最新发布版本。可用 `nix profile add github:earendil-works/pi/stable` 安装，用 `nix profile upgrade pi` 升级。可通过发布标签（如 `github:earendil-works/pi/v1.0.0`）锁定版本，或用 `github:earendil-works/pi` 获取 `main` 分支上未发布的变更。Nix 会从源码构建 Pi。

支持 Linux 和 macOS 上的 ARM64 与 x86-64。使用 `nix build .` 或 `nix run .` 可以构建或运行你本地的检出副本。

Nix 构建是离线的，因此内置的模型数据来自 `nix/model-catalog.json` 中锁定的某个 pi.dev 模型目录修订版本。运行时，Pi 仍会像往常一样叠加 pi.dev 上更新的目录数据。当锁定的版本与本地检出不再匹配时（例如新增了某个提供商或某个新模型类型），Nix 工作流会在 `main` 上自动替换这个锁定版本。手动刷新方式如下：

```bash
npm run update:model-catalog-pin
```

## 包结构

本 monorepo 包含 Pi CLI 及其支撑库。

| 包 | 说明 |
|---------|-------------|
| **[@earendil-works/chord](packages/chord)** | 类型化的宿主运行时，支持热重载插件、契约、复制状态，以及基于 JSON 链路的 RPC |
| **[@earendil-works/pi-telemetry](packages/telemetry)** | 厂商中立的遥测契约、参考适配器、一致性测试与类型化 schema |
| **[@earendil-works/pi-ai](packages/ai)** | 统一的多提供商 LLM API（OpenAI、Anthropic、Google 等） |
| **[@earendil-works/pi-durable](packages/durable)** | 持久化的会话、任务与文档运行时 |
| **[@earendil-works/pi-agent-core](packages/agent)** | 具备工具调用与状态管理能力的智能体运行时 |
| **[@earendil-works/pi-coding-agent](packages/coding-agent)** | 交互式编码智能体 CLI |
| **[@earendil-works/pi-tui](packages/tui)** | 支持差分渲染的终端 UI 库 |

Slack/聊天机器人与工作流相关功能见 [earendil-works/pi-chat](https://github.com/earendil-works/pi-chat)。

## 权限与容器化

Pi 不内置用于限制文件系统、进程、网络或凭据访问的权限系统。默认情况下，它以启动它的用户和进程所具有的权限运行。

如果你需要更强的边界隔离，请将 Pi 容器化或放入沙箱。三种方案见 [packages/coding-agent/docs/containerization.md](packages/coding-agent/docs/containerization.md)：

- **Gondolin 扩展**：`pi` 与提供商认证保留在宿主机上，同时将内置工具和 `!` 命令路由到本地 Linux 微型虚拟机中执行。
- **纯 Docker**：在本地容器中运行完整的 `pi` 进程，实现简单隔离。
- **OpenShell**：在受策略控制的沙箱中运行完整的 `pi` 进程。

## 参与贡献

贡献规范见 [CONTRIBUTING.md](CONTRIBUTING.md)，项目专属规则（面向人类与智能体）见 [AGENTS.md](AGENTS.md)。Pi 的长期规划可在 [RFCs](https://rfc.earendil.com/keyword/pi/) 中查阅。

## 开发

```bash
npm install --ignore-scripts  # 安装所有依赖，不执行生命周期脚本
npm run build         # 刷新模型数据，然后构建所有包
npm run build:offline # 使用现有模型数据重新构建，不访问网络
npm run check         # 代码检查、格式化与类型检查
./test.sh            # 运行测试（无 API 密钥时跳过依赖 LLM 的测试）
./pi-test.sh         # 从源码运行 pi（可在任意目录执行）
```

### 在 monorepo 外部使用本地包

将所有公开包构建成一套协调一致的本地产物集：

```bash
npm run pack:packages -- --out .artifacts/pi-packages
```

该命令会在构建 `pi-ai` 之前刷新模型数据。若模型数据已就绪并希望避免访问网络，可传入 `--offline-model-data`。

然后配置一个外部项目来使用某个包，并从同一套产物集中解析它的所有 Pi 依赖。默认使用 npm：

```bash
node scripts/use-local-packages.mjs \
  --manifest .artifacts/pi-packages/manifest.json \
  --consumer ../my-project \
  --package @earendil-works/pi-durable \
  --package @earendil-works/pi-agent-core
cd ../my-project
npm install --ignore-scripts
```

若消费方是 pnpm 项目，把 `--consumer` 指向工作区根目录：

```bash
node scripts/use-local-packages.mjs \
  --manifest .artifacts/pi-packages/manifest.json \
  --consumer ../my-project \
  --package @earendil-works/pi-agent-core \
  --package-manager pnpm
cd ../my-project
pnpm install --ignore-scripts
```

每个直接依赖重复传入一次 `--package`。该命令会以内容寻址的本地 `file:` 引用更新消费方的 `package.json`。传递依赖的覆盖项：npm 写入 `package.json`，pnpm 写入 `pnpm-workspace.yaml`。在安装或更新消费方的整个过程中，产物目录需保持可用。修改 Pi 源码后，需要重新执行这两条命令。

## 从发布源码构建独立二进制

GitHub 发布版本包含一个带版本号的源码归档，其完整性由该版本的 `SHA256SUMS` 文件覆盖校验。解压后运行与官方独立二进制相同的构建脚本：

```bash
VERSION="<release-version>"
tar -xzf "pi-${VERSION}-source.tar.gz"
cd "pi-${VERSION}"
./scripts/build-binaries.sh --offline-model-data --platform linux-x64 --out "$PWD/out"
```

该归档包含发布版模型数据与原生预编译产物。`--offline-model-data` 表示直接使用这份模型数据，不刷新提供商目录。脚本会先安装依赖，再连同运行时资源一起构建可执行文件；如果依赖已就绪，可传入 `--skip-install`。

## 供应链加固

我们将 npm 依赖变更视为需要审查的代码变更。

- 直接的第三方依赖锁定为精确版本；内部工作区包仍使用版本范围。
- `.npmrc` 设置了 `save-exact=true` 和 `min-release-age=2`，避免 npm 解析时用到当天刚发布的依赖版本。
- `package-lock.json` 是依赖的唯一事实来源。除非设置 `PI_ALLOW_LOCKFILE_CHANGE=1`，否则 pre-commit 会阻止误提交 lockfile。
- `npm run check` 会校验直接依赖是否已锁定、原生 TypeScript 导入是否兼容，以及生成的 coding-agent 安装锁。
- pi.dev 安装脚本从 `packages/coding-agent/install-lock/` 安装（该目录由根 lockfile 生成），以此锁定传递依赖。npm 包本身不锁定传递依赖。
- 本地发布冒烟测试与 npm 发布使用同一个 tarball 打包器；npm 发布的是经过校验的 tarball，而不是重新打包工作区目录。
- 本地发布安装、文档中给出的 npm 安装，以及 `pi update --self`，在支持的情况下都使用 `--ignore-scripts`。
- CI 使用 `npm ci --ignore-scripts` 安装；另有一个定时 GitHub 工作流运行 `npm audit --omit=dev` 和 `npm audit signatures --omit=dev`。
- 安装锁的生成对依赖生命周期脚本设有显式允许清单；新增带生命周期脚本的依赖在通过审查前会导致检查失败。

## 分享你的开源编码智能体会话

如果你用 Pi 或其他编码智能体从事开源工作，请分享你的会话。

公开的开源会话数据，能借助真实任务、工具使用、失败与修复过程来改进编码智能体，而不是依赖玩具级基准测试。

完整说明见[这条 X 帖子](https://x.com/badlogicgames/status/2037811643774652911)。

要发布会话，请使用 [`badlogic/pi-share-hf`](https://github.com/badlogic/pi-share-hf)，其 README.md 中有配置说明。你只需要一个 Hugging Face 账号、Hugging Face CLI 和 `pi-share-hf`。

也可以观看[这个视频](https://x.com/badlogicgames/status/2041151967695634619)，其中演示了我是如何发布自己的 `pi-mono` 会话的。

我会定期在这里发布自己的 `pi-mono` 工作会话：

- [badlogicgames/pi-mono on Hugging Face](https://huggingface.co/datasets/badlogicgames/pi-mono)

## 许可证

MIT

<p align="center">
  <a href="https://pi.dev">pi.dev</a> 域名由
  <br /><br />
  <a href="https://exe.dev"><img src="packages/coding-agent/docs/images/exy.png" alt="Exy mascot" width="48" /><br />exe.dev</a> 慷慨捐赠
</p>
