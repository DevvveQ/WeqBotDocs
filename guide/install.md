# 下载与安装

## 下载发布包

在 [GitHub Releases](https://github.com/weq-devs/WeqBot/releases) 选择与你的系统和架构匹配的压缩包。
目前提供 Windows x64、macOS x64 / arm64、Linux x64 / arm64。每个包都包含对应平台的完整
`nt_helper` 原生组件和 WebUI 静态资源。

| 文件名 | Node.js 要求 |
| --- | --- |
| 带 `-with-node` | 包内自带 Node.js，解压即可启动 |
| 普通包 | 本机需安装 Node.js ≥ 22.12.0 |

解压前可计算压缩包的 SHA-256，与同一发布页的 `SHA256SUMS.txt` 比对。Windows 可用
`Get-FileHash <压缩包路径>`，macOS 可用 `shasum -a 256 <压缩包路径>`，Linux 可用
`sha256sum <压缩包路径>`。

进入解压后的目录，Windows PowerShell 运行 `.\weqbot.cmd`，macOS / Linux 运行 `./weqbot`。
终端会打印登录链接，打开后即可在[控制台](console.md)选择账号登录。

## 从源码运行

### 环境要求

| 项 | 要求 |
| --- | --- |
| Node.js | ≥ 22.12.0 |
| pnpm | 与根 `package.json` 的 `packageManager` 一致（`pnpm@12.8.1`） |
| 原生组件 | `nt_helper` 构建产物（`pnpm native:fetch` 取，或本地 cargo 构建） |

### 一键跑起来（推荐）

```bash
git clone https://github.com/weq-devs/WeqBot.git
cd WeqBot
pnpm dev
```

`pnpm dev`（`scripts/dev.mjs`）按顺序做四件事，已经就绪的步骤会跳过：

1. `node_modules` 不完整 → `pnpm install --frozen-lockfile`；
2. 原生组件缺 `openSession` / `attachPushSink` → 优先装本地 `nt_helper` 构建
   （同级的 `../nt_helper` 或 `NT_HELPER_DIR`），没有才回落 release 产物；
3. `packages/webui/dist` 缺失或比源码旧 → `build:webui`；
4. 起控制台，参数原样透传给 CLI。

后面的参数照常传：`pnpm dev -- --account <uin> --config <cfg>`。开关有 `--rebuild`
（强制重建前端）、`--no-build`（不构建前端）、`--release`（强制 release 产物）。

### 手动安装

想一步步来，或者要看每一步的原始输出：

```bash
git clone https://github.com/weq-devs/WeqBot.git
cd WeqBot
pnpm install
```

如果还要构建文档站，克隆时加上 `--recurse-submodules`，或在已有仓库中运行
`git submodule update --init --recursive`，然后运行 `pnpm install` 和 `pnpm docs:build`。

### 准备原生组件

原生组件是**唯一**需要按平台区分的部分。按查找顺序（`packages/node/src/loader.ts`）：

1. `--native-dir <dir>` 显式指定；
2. `WEQBOT_NATIVE_DIR` 环境变量；
3. `<repo>/native/<platform>/<arch>/`（与 WeQ 同布局）。

目录里要有 `nt_helper.node`（`native:fetch` 的落点名；旧布局的 `weqbot.node` 也认）。

```bash
pnpm native:fetch            # 本机平台，取 native/pinned.json 锚定的 tag
pnpm native:fetch --all      # 五个平台
pnpm native:fetch --check    # 只比对，不下载
pnpm native:fetch --verify   # 装完在隔离子进程里 require 一次，看 getInitStatus()
```

::: tip 使用本地构建

一般用 `pnpm native:fetch` 安装 `native/pinned.json` 锁定的构建。用
`pnpm dev:cli --print-capabilities` 可以确认当前构建是否具备 `openSession`、`pushSink` 和
`statusSink`。如果对应平台的发布资产不可用、缺少需要的能力，或正在开发 `nt_helper`，可以使用本地构建。
`pnpm dev` 会尝试从同级的 `../nt_helper` 或 `NT_HELPER_DIR` 查找现有构建，也可以手动安装：

```bash
pnpm native:fetch --from-file <本机平台的.node文件路径>
```

`--from-file` 不写版本锚、不写安装记录（下次 `--check` 会如实说「本地没装过」），
并在装之前检查有没有 `openSession`，没有会明确警告。

:::

::: tip 时效

WeqBot 的加载器**不自己计算有效期**，也不许写死天数：天数只在 nt_helper 的 Rust 里定义一处
（`common::BUILD_VALIDITY_SECS`，当前 60 天），二进制通过 `getInitStatus()` 给结论、
通过 `getBuildInfo()` 自报 `buildTime` / `expireTime` / `validitySecs`。
加载时会检查 `getInitStatus()`：过期就明确提示更新，而不是等到第一次 native 调用才报
`Environment validation failed`。本地 cargo 构建是 `isDev: true`，不带时间戳、不过期；
`pnpm native:fetch` 会把剩余时间打印出来，`--require-fresh` 只是发版前的临时门禁。
按 2026-11-16 的口径，今后统一取消时效。

:::

### 用源码直接跑

`pnpm dev:cli` 通过 `tsx` 运行 CLI 源码。手动启动控制台前，先运行 `pnpm build:webui` 生成前端静态资源。

```bash
pnpm dev:cli --help                                  # 看全部参数
pnpm dev:cli --account <uin> --check                 # 只做 native 自检，不连网
pnpm dev:cli --account <uin> --config <path>         # 起 bot（含 OneBot）
```

`--check` 只加载原生组件、打印能力报告，**不联网也不读凭据**，适合第一次确认环境。

### 自检与诊断

```bash
pnpm dev:cli --print-capabilities                    # 打印原生组件能力清单
pnpm dev:cli --print-capabilities --qq-pid <pid> --account <uin>
```

第二条会额外打印从 QQ 进程内存里读到的 `secToken` **来源与剩余 TTL**（不打印 token 本身
—— 终端输出经常被贴进日志）。需要 root 或 `CAP_SYS_PTRACE`。

### QQ 安装在哪里（自动探测顺序）

控制台需要两个目录：**安装根**（含 QQ 可执行文件）和**数据根**（`login.db` / `nt_msg.db` 所在）。
两者没有固定关系（Windows 上可以分别在 `C:` 和 `D:`），所以各自独立探测：

| 顺序 | 安装根 | 数据根 |
| --- | --- | --- |
| 1 | 设置页 / 配置 `qq.installDir` | 设置页 / 配置 `qq.dataDir` |
| 2 | `WEQBOT_QQ_INSTALL_DIR` | `WEQBOT_QQ_ROOT` |
| 3 | `WEQBOT_QQ_EXE` | — |
| 4 | Windows：`tencent://` / `mqqapi://` 协议处理器（`HKCR\...\shell\open\command`） | Windows：`UserDataInfo.ini` 的 `UserDataSavePath` |
| 5 | Windows：注册表 `Uninstall\QQ` 的 `UninstallString` | Windows：`~/Documents/Tencent Files`、`~/Tencent Files`、`~/Admin*/Documents/Tencent Files` |
| 6 | macOS：`/Applications/QQ.app`、`~/Applications/QQ.app`、Spotlight（`mdfind`） | macOS：`~/Library/Containers/com.tencent.qq/Data/Library/Application Support/QQ` |
| 7 | Linux：`/opt/QQ/qq`、`/usr/share/QQ/qq`、`/usr/lib/QQ/qq`、`~/NapCat/opt/QQ/qq` | Linux：`$XDG_CONFIG_HOME/QQ`（默认 `~/.config/QQ`） |

都找不到时不会报错 —— 控制台的设置页会显示「未找到」，在那里手动填即可（见 [控制台](/guide/console)）。
路径可以填得「不精确」：填到 `resources/app`、`versions/<version>`、或者某个账号目录，
服务端会自动归一到正确的那一层。

### 校验安装

```bash
pnpm verify
```

跑架构护栏（依赖方向 + 原生加载限制）、全包类型检查、OneBot 文档快照一致性，以及全量测试。

## Docker（尚未实现）

规划形态：单进程、非 root、配置与凭据目录挂载进容器。

```bash
# 尚未实现，下面是预期的用法
docker run -d \
  -v ./config.json:/etc/weqbot/config.json:ro \
  -v weqbot-accounts:/var/lib/weqbot/accounts \
  -p 6700:6700 \
  ghcr.io/weq-devs/weqbot:latest --account <uin> --config /etc/weqbot/config.json
```

需要先解决的三件事（这也是它还没做的原因）：

1. **原生组件要进镜像**：镜像构建时用 `pnpm native:fetch --all` 预置，不在运行时下载；
2. **凭据目录的所有权**：Linux 下 vault 是 `0600` 文件，容器内 uid 必须与挂载目录属主一致；
3. **优雅下线**：`stop()` 要发 `UnRegister`，容器必须给它留出时间。进程已经接
   `SIGTERM`（Docker 默认信号）并等待 `closeSession` 完成，但 `docker stop` 的默认
   10 秒超时对慢网络偏紧。

## 下一步

装好之后看[登录与凭据](login.md)——bot 需要一个 a1 才能上线。
