# owrt-como

个人自定义文件包（OpenWrt / ImmortalWrt 25.12）。把 `files/` 下的内容原样安装进固件
rootfs，不编译任何源码。

honk / luci-app-honk / honkloom 已经不在这里打包了——它们由 buildroot 直接构建进镜像
（见「构建集成」一节）。本仓库只提供：apk 公钥、vantage 源、sysupgrade 保留列表、
开机清理聚合源的脚本、构建标记文件。

## 目录结构

```
owrt-como/                     # 仓库根 = 包目录（UPDATE_PACKAGE 克隆后直接可用）
├── Makefile
├── README.md
└── files/                     # 这里的路径 = 固件里的绝对路径
    ├── lib/upgrade/keep.d/owrt-como   # sysupgrade 保留 /etc/honk、/etc/honkloom 等
    ├── etc/
    │   ├── apk/
    │   │   ├── keys/
    │   │   │   ├── vantage-signing.pem
    │   │   │   └── dllkids-feed.pub.pem
    │   │   └── repositories.d/
    │   │       └── vantage.list
    │   └── uci-defaults/
    │       └── 98-honk-feed-clean  # 只清聚合源，保留子源
    └── usr/share/owrt-como/
        └── build-info              # CI 构建时写入实际提交，便于核对固件版本
```

- `files/etc/apk/keys/vantage-signing.pem`：vantage 主题的 apk 签名公钥
  （SHA256 `c8a6c83eeb49ca2407932fb5e95785776128cef87db75ebaea0fe4171eee2157`）
- `files/etc/apk/repositories.d/vantage.list`：vantage 的 apk 仓库地址
- `files/etc/apk/keys/dllkids-feed.pub.pem`：kenzok8（dllkids）源的公钥，留作备用

## 加新文件

直接在 `files/` 下按固件里的路径建文件即可，例如：

```
files/etc/uci-defaults/99-owrt-como
files/etc/sysctl.d/99-owrt-como.conf
files/usr/libexec/owrt-como/xxx.sh
```

脚本记得 `chmod +x`，权限会随 `cp -pR` 保留。

## 构建集成（当前采用）

CI 仓库 `comozen/OpenWRT-CI` 的 `Scripts/Packages.sh` 里做了三件事：

```bash
UPDATE_PACKAGE "owrt-como" "comozen/owrt-como" "main"

# honk 套装：两个包目录都在 openwrt-honk 仓库根下
UPDATE_PACKAGE "honk" "kenzok8/openwrt-honk" "main" "pkg" "honk luci-app-honk"

# honkloom：包装在 deploy/openwrt，单独克隆后拷成 ./package/honkloom
```

`Config/PRIVATE.txt` 里已打开：

```
CONFIG_PACKAGE_owrt-como=y
CONFIG_PACKAGE_honk=y
CONFIG_PACKAGE_luci-app-honk=y
CONFIG_PACKAGE_honkloom=y
```

构建时的实际情况：

| 包 | 构建方式 |
| :--- | :--- |
| `honk` | Makefile 从 `openwrt-honk` 的 GitHub release 下载预编译的 honk-core 归档（**不是**编 Rust/eBPF），再装控制脚本与默认配置 |
| `luci-app-honk` | 下载 doona 压缩包 |
| `honkloom` | v0.4.0 起 Makefile 改用 `golang-package.mk`，**从 Go 源码编译** |

所以构建期需要能访问 GitHub（拉核心归档、doona、Go 源码），且 `feeds/packages`
里的 `lang/golang` 要被包含。

以后改 owrt-como 只需要 push 到本仓库，CI 每次构建都会重新 clone 最新提交。

## 备选：作为自定义 feed

`scripts/feeds` 扫描时使用 `find -mindepth 1`，**不会识别仓库根目录的 Makefile**。
如果以后想改成 feed 方式（源码 fork 的 `feeds.conf.default` 加一行 `src-git`），
需要把 `Makefile` 和 `files/` 放进一层子目录（例如 `owrt-como/`），再调整 feed 配置。

## honk（kenzok8 套装）

固件里用的是 [kenzok8/openwrt-honk](https://github.com/kenzok8/openwrt-honk) 那套，
**不是** daeuniverse 官方那套。两者包名相同（`honk` / `luci-app-honk`），文件和
UCI 布局都不一样，不能混装。

| 组件 | 说明 |
| :--- | :--- |
| `honk` | 上游 `daeuniverse/honk` 核心 + `config validate` 补丁（139 行）交叉编译的二进制；带 `/usr/share/honk/*.sh` 控制脚本、`system.dae` / `secrets.dae` 和 UCI 段 `honk.main` |
| `luci-app-honk` | 完整 LuCI 界面（概览 / 配置 / 日志 / 维护），中文内置；同时装 Doona 前端到 `/usr/share/doona` |

- 版本：跟着 `openwrt-honk` 的 main 分支走，包版本形如 `honk-2026.12.04.3-r1`；
  核心版本看面板/日志里的 `honk-core vX`（当前 `v0.1.0-beta.7`）
- 菜单：LuCI「服务 → Honk」，首次进入按面板提示启用（或 `uci set honk.main.enabled=1`）
- Doona：`honk` 在 `127.0.0.1:9527` 提供，需要 SSH 隧道访问
  （`ssh -L 9527:127.0.0.1:9527 root@路由器`）

### 配置保留（sysupgrade）

sysupgrade 默认只保留 **conffiles** 和 `/etc/sysupgrade.conf`、`/lib/upgrade/keep.d/*`
里列出的路径，其余 overlay 文件全部丢弃。`/etc/honk` 下的文件是包的 conffile，
但 `/etc/honkloom`（HonkLoom 的 state）不是，默认会被清掉。

所以本包放了 `/lib/upgrade/keep.d/owrt-como`：

```
/etc/honk
/etc/honkloom
/etc/config/honk
/etc/apk/repositories.d/customfeeds.list
```

前三项让配置与面板状态跨 sysupgrade 保留；最后一项保留用户手动挂的 apk 源
（`openwrt-feed-setup.sh` 写入的文件），避免每次刷机都要重挂。

> 注意：HonkLoom 面板的「应用」会按它自己的 `state.json` 整份重写 `config.dae`，
> 那条路径和固件无关 —— 配置只用一个面板管。

### 必须编进固件的依赖

`Config/PRIVATE.txt` 需要包含（`kmod` / BTF / Geo 那几条沿用原来的）：

```
CONFIG_KERNEL_DEBUG_INFO_REDUCED=n
CONFIG_KERNEL_DEBUG_INFO_BTF=y
CONFIG_PACKAGE_kmod-sched-bpf=y
CONFIG_PACKAGE_kmod-sched-core=y
CONFIG_PACKAGE_kmod-veth=y
CONFIG_PACKAGE_kmod-nft-queue=y
CONFIG_PACKAGE_kmod-nfnetlink-queue=y
CONFIG_PACKAGE_kmod-nf-conntrack=y
CONFIG_PACKAGE_v2ray-geoip=y
CONFIG_PACKAGE_v2ray-geosite=y
CONFIG_PACKAGE_flock=y
CONFIG_PACKAGE_ip-full=y
CONFIG_PACKAGE_sqlite3-cli=y
CONFIG_PACKAGE_usign=y
CONFIG_PACKAGE_coreutils-stat=y
CONFIG_PACKAGE_curl=y
CONFIG_PACKAGE_ucode-mod-socket=y
```

最后六个是 kenzok8 这套多出来的用户态依赖（官方那套没有）：
`ip-full`（服务脚本启停接口）、`sqlite3-cli`（状态库完整性检查）、`usign`（更新清单验签）、
`coreutils-stat`（`stat -c`）、`curl`（探测订阅 / 连通性）、`ucode-mod-socket`（节点测速）。

### 从旧固件升级

旧固件装的是官方 daeuniverse 包或旧版打包的 honk。切到 buildroot 版本后：

- 两个包的 UCI 都是 `honk.main.*`，配置基本兼容；两套官方/社区包的 `config.dae` 结构不同，
  **节点不会自动迁移**，需要在新面板里重新导入或粘贴分享链接
- 如果刷机后仍显示旧菜单，先 `apk del honk luci-app-honk` 再重启

### 更新

挂上 honk 子源后走 apk：

```sh
wget -qO- https://down.dllkids.xyz/openwrt-feed/openwrt-feed-setup.sh | sh -s honk
apk update
apk add -u honk luci-app-honk
```

buildroot 装进镜像的包在 apk 数据库里是普通条目（没有本地哈希锁定），
所以不需要再清 `/etc/apk/world`。

### dllkids 源：子源可用，聚合源不挂

上游（HonkLoom v0.4.0 起）已经修好了索引签名，`honk` 和 `honkloom` 两个子源都能正常验签，
`openwrt-feed-setup.sh` 也支持只挂子源：

```sh
# 只挂 honkloom 子源
wget -qO- https://down.dllkids.xyz/openwrt-feed/openwrt-feed-setup.sh | sh -s honkloom

# 只挂 honk 子源
wget -qO- https://down.dllkids.xyz/openwrt-feed/openwrt-feed-setup.sh | sh -s honk
```

但**全量聚合源仍然不建议挂**：`openwrt-feed/25.12/<arch>/` 里有几百个包，版本号是
`27.x`（构建时钟停在 2027），在版本比较里永远大于官方版本，会让 LuCI「软件包」
满屏提示"可升级"，`apk upgrade` 也可能用社区构建顶掉官方包。

所以 `/etc/uci-defaults/98-honk-feed-clean` 只做一件事：**删掉聚合源那一行**，
保留子源：

```sh
# 被删掉的（聚合源）
https://down.dllkids.xyz/openwrt-feed/25.12/aarch64_cortex-a53/packages.adb

# 保留的（子源）
https://down.dllkids.xyz/openwrt-feed/honk/25.12/aarch64_cortex-a53/packages.adb
https://down.dllkids.xyz/openwrt-feed/honkloom/25.12/aarch64_cortex-a53/packages.adb
```

日志：

```sh
logread | grep owrt-como
# removed dllkids aggregate feed (27.x pseudo-versions)
```

固件本身不预置任何 dllkids 源；想用 apk 原生更新时再按需只挂对应子源。

### 版本维护

- **构建时**：CI 从 `kenzok8/openwrt-honk` main 和 `kenzok8/HonkLoom` main 取源码/包，
  版本随上游分支走
- **刷机后**：版本就是构建时那一刻的；想追新就挂子源用 `apk add -u`

## 验证

固件里应存在：

```sh
ls -l /etc/apk/keys/vantage-signing.pem /etc/apk/keys/dllkids-feed.pub.pem
apk info -e honk luci-app-honk honkloom
apk update        # 不应再出现 dllkids 的 UNTRUSTED 警告
```

另外可以确认这版固件对应的提交：

```sh
cat /usr/share/owrt-como/build-info
# 例如：63e8f51 2026-12-08 12:41:07 +0800
```

CI 在克隆本仓库后会把 `git log -1` 的结果写进这个文件，排查"固件里为什么没有某个改动"时先看它。

## 在线更新一览

| 对象 | 命令 | 走什么 |
| :--- | :--- | :--- |
| 系统软件包 / vantage 主题 | LuCI「软件包」或 `apk add -u …` | 已配置的 apk 源 |
| honk 套装（`honk` + `luci-app-honk`） | `apk add -u honk luci-app-honk` | dllkids honk 子源 |
| HonkLoom 面板 | `apk add -u honkloom` | dllkids honkloom 子源 |

两个子源都不预置在固件里，用之前按需要挂：

```sh
wget -qO- https://down.dllkids.xyz/openwrt-feed/openwrt-feed-setup.sh | sh -s honk honkloom
```

## 注意

- 这个包里的文件会随固件分发；sysupgrade 后仍然存在，无需手动添加。
- 密钥只信任 anothaDev 签名的包，升级主题请定向执行：
  `apk add -u luci-theme-vantage`，不要全量 `apk upgrade`。
- 仓库路径里的 `25.12` 对应 apk 3.x 固件；将来主干升级记得同步修改
  `vantage.list` 和 CI 里的子源 URL。
- honk 与 dae 不能同时运行。

## HonkLoom（独立面板，随固件构建）

HonkLoom v0.4.0 由 buildroot 从 Go 源码编译进镜像（`deploy/openwrt/Makefile` 使用
`golang-package.mk`，`GO_PKG_BUILD_PKG=honkloom/cmd/honkloom`），文件归 `honkloom` 包所有。

| 项 | 值 |
| :--- | :--- |
| 服务 | `/etc/init.d/honkloom`，开机自启（`/etc/rc.d/S96honkloom`） |
| 监听 | `0.0.0.0:2027` |
| 状态 | `/etc/honkloom/state.json` |
| 目标配置 | `/etc/honk/config.dae`、核心 `/usr/bin/honk-core` |
| 菜单 | LuCI「服务 → HonkLoom」，iframe 内嵌 `:2027` |

### 服务启动条件

上游 2026.12.04 起去掉了 `honk.main.initialized` 门槛：现在只看 `honk.main.enabled`，
未初始化时 `control.sh` 会自动适配 LAN / 监听地址 / nfqueue 并写回配置。
所以只用 HonkLoom 时，置位一次即可：

```sh
uci set honk.main.enabled=1
uci commit honk
```

### 和 LuCI 那套面板的关系

两个面板管理**同一份** `/etc/honk/config.dae`，但模型不同：

- LuCI 那套：`honk.main.*` + `control.sh` 渲染配置，逐项改
- HonkLoom：`/etc/honkloom/state.json` 是唯一真源，点「应用」时整份重写 `config.dae` + `secrets.dae`

所以**别两边混着改**：在 LuCI 里改完再去 HonkLoom 保存，LuCI 的改动会被整份覆盖；
反之亦然。要长期用 HonkLoom，就用它接管配置；要留 LuCI，就把它停掉：

```sh
/etc/init.d/honkloom stop
/etc/init.d/honkloom disable     # 删掉 /etc/rc.d/S96honkloom，sysupgrade 后仍有效
```

### 安全

默认 `0.0.0.0:2027` 且**无密码**——能访问 LAN 的人就能改分流、看订阅、重启代理。
第一次进面板先设密码；不要把 2027 映射到公网。只想本机用就把 init 脚本里的
`-listen` 改成 `127.0.0.1:2027`（此时 LuCI 的 iframe 页签用不了，走 SSH 隧道）。

### 更新

挂上 honkloom 子源后走 apk：

```sh
wget -qO- https://down.dllkids.xyz/openwrt-feed/openwrt-feed-setup.sh | sh -s honkloom
apk update
apk add -u honkloom
```

也可以直接下 release 里对应架构的 apk 离线安装：

```sh
# 以 aarch64_cortex-a53 / 25.12 为例
apk add --allow-untrusted ./honkloom_0.4.0-r1_openwrt-25.12_aarch64_cortex-a53.apk
```
