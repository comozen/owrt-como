# owrt-como

个人自定义文件包（OpenWrt / ImmortalWrt 25.12）。把 `files/` 下的内容原样安装进固件
rootfs，不编译任何源码。

## 目录结构

```
owrt-como/                     # 仓库根 = 包目录（UPDATE_PACKAGE 克隆后直接可用）
├── Makefile
├── README.md
└── files/                     # 这里的路径 = 固件里的绝对路径
    ├── lib/upgrade/keep.d/owrt-como   # sysupgrade 保留 /etc/honk、/etc/honkloom
    ├── etc/
    │   ├── apk/
    │   │   ├── keys/
    │   │   │   ├── vantage-signing.pem
    │   │   │   └── dllkids-feed.pub.pem
    │   │   └── repositories.d/
    │   │       └── vantage.list
    │   ├── init.d/
    │   │   └── honkloom        # HonkLoom 服务
    │   ├── rc.d/
    │   │   └── S96honkloom -> ../init.d/honkloom
    │   └── uci-defaults/
    │       └── 99-honk
    ├── usr/
    │   ├── bin/honkloom        # 6.8 MB 静态二进制
    │   ├── sbin/honk-update       # 合并后的更新入口
    │   ├── share/luci/menu.d/luci-app-honkloom.json
    │   ├── share/rpcd/acl.d/luci-app-honkloom.json
    │   └── share/owrt-como/apk/   # 随固件分发的离线 apk
    └── www/luci-static/resources/view/honkloom/panel.js
```

- `files/etc/apk/keys/vantage-signing.pem`：vantage 主题的 apk 签名公钥
  （SHA256 `c8a6c83eeb49ca2407932fb5e95785776128cef87db75ebaea0fe4171eee2157`）
- `files/etc/apk/repositories.d/vantage.list`：vantage 的 apk 仓库地址
- `files/etc/apk/keys/dllkids-feed.pub.pem`：kenzok8（dllkids）源公布的公钥，ECDSA P-256 PEM。
  目前**不挂源**，留作备用（见下面「为什么不挂 dllkids 源」）

## 加新文件

直接在 `files/` 下按固件里的路径建文件即可，例如：

```
files/etc/uci-defaults/99-owrt-como
files/etc/sysctl.d/99-owrt-como.conf
files/usr/libexec/owrt-como/xxx.sh
```

脚本记得 `chmod +x`，权限会随 `cp -pR` 保留。

## 构建集成（当前采用）

CI 仓库 `comozen/OpenWRT-CI` 的 `Scripts/Packages.sh` 里已有：

```bash
UPDATE_PACKAGE "owrt-como" "comozen/owrt-como" "main"
```

它会把本仓库 clone 到 `./package/owrt-como/`，包根目录的 Makefile 会被
buildroot 直接识别为 `owrt-como` 包。

`Config/PRIVATE.txt` 里已有：

```
CONFIG_PACKAGE_owrt-como=y
```

以后改包只需要 push 到本仓库，CI 每次构建都会重新 clone 最新提交。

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
| `honk` | 上游 `daeuniverse/honk` v0.1.0-beta.7 源码 + `config validate` 补丁（139 行），交叉编译成 aarch64 二进制；带 `/usr/share/honk/*.sh` 控制脚本、`system.dae` / `secrets.dae` 和 UCI 段 `honk.main` |
| `luci-app-honk` | 完整 LuCI 界面（概览 / 配置 / 日志 / 维护），中文内置；同时装 Doona 前端到 `/usr/share/doona` |

- 版本：`honk-2026.12.04.3-r1`、`luci-app-honk-2026.12.04.3-r1`（跟着上游 tag 走）
- 菜单：LuCI「服务 → Honk」，首次进入按面板提示启用（或 `uci set honk.main.enabled=1`）
- Doona：`honk` 在 `127.0.0.1:9527` 提供，需要 SSH 隧道访问
  （`ssh -L 9527:127.0.0.1:9527 root@路由器`）

### 离线打包与安装

`files/usr/share/owrt-como/apk/` 里放两个 apk，首次开机由 `99-honk` 离线安装：

```sh
apk add --no-network --allow-untrusted /usr/share/owrt-como/apk/*.apk
```

装完执行一次包自带的 `90-honk`（启用 init 脚本）。服务本身还要 `honk.main.enabled=1`
才会启动；2026.12.04 起 `initialized` 不再是前置条件，未初始化时会自动适配 LAN 并写回配置。

### 配置保护（升级不丢配置）

sysupgrade 默认只保留 **conffiles** 和 `/etc/sysupgrade.conf`、`/lib/upgrade/keep.d/*`
里列出的路径，其余 overlay 文件全部丢弃。`/etc/honk` 下的几个文件是包的 conffile
（能留下），但 `/etc/honkloom`（HonkLoom 的 state）不是，默认会被清掉。

所以本包额外放了 `/lib/upgrade/keep.d/owrt-como`：

```
/etc/honk
/etc/honkloom
/etc/config/honk
```

让这两个目录整体跨 sysupgrade 保留。

`99-honk` 在装包前后做了三件事：

1. **装之前**把 `/etc/honk` 和 `/etc/config/honk` 备份到
   `/root/honk-backup/<时间戳>/`（`honk/` + `honk.uci`），只保留最近 3 份
2. 装完把备份**整份还原**回去，再用 `honk-core config validate` 校验并写日志
3. 旧版官方包的迁移分支里，备份失败就**不删**原目录，宁可 apk 报冲突

这样无论 apk 是否遵守 conffile、是升级还是降级重装，`config.dae` 都不会被包内模板顶掉。

查看备份：

```sh
ls -l /root/honk-backup/
logread | grep owrt-como
```

> 注意：这层保护只管**固件升级**。HonkLoom 面板的「应用」会按它自己的
> `state.json` 整份重写 `config.dae`，那条路径固件管不到 —— 所以配置只用一个面板管。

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

`vmlinux-btf-builtin` 不再需要：内核已带 BTF，且 kenzok8 的包不依赖 `vmlinux-btf`。

### 从旧固件升级

旧固件装的是官方 daeuniverse 包。`99-honk` 会检测到（`/usr/share/honk/control.sh`
不存在即为官方版），自动停服务 → 备份 `/etc/honk` 到 `/etc/honk.pre-kenzok8`、
`/etc/config/honk` 到 `/etc/config/honk.pre-kenzok8` → 卸载官方包 → 装新的一套。

- 两套的 `config.dae` 结构不同，**节点不会自动迁移**，需要在新面板里重新导入或粘贴分享链接；
  旧的 `node { }` 块可以从 `/etc/honk.pre-kenzok8/config.dae` 里手工抄。
- 若 sysupgrade 保留分区后仍显示旧菜单，先 `apk del honk luci-app-honk` 再重启。

### 手动更新

```sh
honk-update honk
```

它不经过软件源：读子源的 `manifest-honk.txt`，先和 `apk list --installed` 里的已装版本比对，
**已是最新就直接退出**；需要更新时按清单里的 SHA256 下载对应 apk 校验，
再 `apk add --allow-untrusted --no-network` 本地安装，安装前会先清掉
`/etc/apk/world` 里的版本锁定。

### dllkids 源：子源可用，聚合源不挂

上游（HonkLoom v0.4.0 起）已经修好了索引签名，`honk` 和 `honkloom` 两个子源都能正常验签，
`openwrt-feed-setup.sh` 也支持只挂子源：

```sh
# 只挂 honkloom 子源（约 1 个包，体积最小）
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

固件本身仍不预置任何 dllkids 源：离线装包 + `honk-update` 已经够用；
想用 apk 原生更新（比如 `apk upgrade honkloom`）时，再按需只挂对应子源。

### 版本维护

- **构建时**：CI 的 `Scripts/Packages.sh` 从 dllkids 的 honk 子源拉
  `manifest-honk.txt`、按里面的 SHA256 下载并校验两个 apk，覆盖本仓库里的
  `files/usr/share/owrt-como/apk/`（失败则保留仓库里的版本，不影响构建）。
- **刷机后**：版本就是构建时那一刻的；想追新用 `honk-update`。

## 验证

固件里应存在：

```sh
ls -l /etc/apk/keys/vantage-signing.pem /etc/apk/keys/dllkids-feed.pub.pem
apk update        # 不应再出现 dllkids 的 UNTRUSTED 警告
```

## 在线更新一览

| 对象 | 命令 | 走什么 |
| :--- | :--- | :--- |
| 系统软件包 / vantage 主题 | LuCI「软件包」或 `apk add -u …` | 已配置的 apk 源 |
| honk 套装（`honk` + `luci-app-honk`） | `honk-update honk` | dllkids honk 子源，manifest + SHA256 校验后本地安装 |
| HonkLoom 面板 | `honk-update honkloom` | GitHub Releases，tar.gz + SHA256SUMS 校验 |
| 两个一起 | `honk-update all` | 上面两条依次执行 |

`honk-update` 装在 `/usr/sbin`（root 的 PATH 里），SSH 登录后任意目录直接敲。
不带参数且是交互终端时会给一个 1/2/3 菜单；非交互（脚本、cron）默认等于 `all`。

```sh
honk-update --check     # 只报版本：honk 已装 vs 源里，HonkLoom 当前 vs 最新
```

它们都不依赖 LuCI 的「软件包」页；那个页面只负责系统包。

## 注意

- 这个包里的文件会随固件分发；sysupgrade 后仍然存在，无需手动添加。
- 密钥只信任 anothaDev 签名的包，升级主题请定向执行：
  `apk add -u luci-theme-vantage`，不要全量 `apk upgrade`。
- 仓库路径里的 `25.12` 对应 apk 3.x 固件；将来主干升级记得同步修改
  `honk-update` 和 CI 里的下载地址。
- honk 与 dae 不能同时运行。

## HonkLoom（独立面板，已内置）

固件自带 [HonkLoom](https://github.com/kenzok8/HonkLoom) v0.4.0 的 arm64 二进制，
不联网、不装包，开机即用。

| 项 | 值 |
| :--- | :--- |
| 二进制 | `/usr/bin/honkloom`（6.8 MB，Go 静态链接，aarch64） |
| SHA256 | `e4ad0038db5186eb69833fe9c0bd817e70651a9231f61e742c3cf70cc1d749b8` |
| 服务 | `/etc/init.d/honkloom`，开机自启（`/etc/rc.d/S96honkloom`） |
| 监听 | `0.0.0.0:2027` |
| 状态 | `/etc/honkloom/state.json` |
| 目标配置 | `/etc/honk/config.dae`、核心 `/usr/bin/honk-core` |
| Geo | `/usr/share/v2ray`（honkloom 默认 `-assets`） |
| 菜单 | LuCI「服务 → HonkLoom」，iframe 内嵌 `:2027` |

来源：`honkloom_0.4.0_linux_arm64.tar.gz`（上游 `SHA256SUMS` 里的
`bca573decef7673c9809e15ba09934669559f14a4e95504cb1cbc4f01b748ff6`），只取其中的
`honkloom` 单文件，`honk-core` / geo 不重复打包。

> 上游发布的 OpenWrt apk 是 `aarch64_generic`，和本固件的 `aarch64_cortex-a53`
> 不是同一个架构标签，`apk add` 会直接判 `uninstallable`。所以这里取通用 Linux 的
> tar.gz 换成文件分发，绕开包管理器的架构校验。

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

### 在线更新

```sh
honk-update honkloom
```

不经过 apk 源：问 `releases/latest` 拿 tag → 按 `uname -m` 选 `arm64` / `amd64` 包
→ 用 `SHA256SUMS` 校验 → 解包后**先试跑**新二进制确认版本 → 停服务 → 原子替换
（写 `honkloom.new` 再 `mv`）→ 起服务。

```sh
honk-update honkloom --check   # 只报版本，不动文件
honk-update honkloom --force   # 版本相同也重装
```

所有网络请求都带超时和重试，不会无声卡住。GitHub 直连不通时：

```sh
GH_PROXY=https://ghfast.top/ honk-update honkloom
```

固件内置的版本仍由本仓库 `files/usr/bin/honkloom` 决定；在线更新写进 overlay，
sysupgrade 会保留，不会被内置版本盖回去。
