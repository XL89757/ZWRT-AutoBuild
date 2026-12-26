# ZWRT 光猫固件自动编译

基于 [fxfall/ZWRT](https://github.com/fxfall/ZWRT) 的**纯配置编译仓库**：不持有上游源码副本，每次构建实时拉取上游，按机型矩阵并行编译，产物发布到本仓库 Releases。

**编译固定追踪上游 `next` 分支**（活跃开发线；`master` 已停更，不作为编译源）。内置 **OpenClash 代理** + **OpenClash Mihomo(Meta) 内核**，界面使用**系统默认主题**（bootstrap/argon，不打包第三方主题）。

## 支持的机型

| device_id | 机型 | SoC | 产物 |
|---|---|---|---|
| `zte_f7005tv3` | ZTE ZXHN F7005TV3（电信 10G-EPON 光猫） | ZX279133 | sysupgrade + initramfs |
| `zte_g7615v2` | ZTE ZXHN G7615V2（电信/联通 FTTR 主网关，电信版已实机验证） | ZX279133 | sysupgrade + initramfs |
| `zte_g7615` | ZTE ZXHN G7615（电信/联通） | ZX279132 | sysupgrade + initramfs |

机型清单唯一数据源是 [`targets.conf`](targets.conf)，工作流自动生成矩阵。三台机器同属 `zte/zx279133` subtarget，产物目录统一为 `bin/targets/zte/zx279133/`。

## 编译策略

- **定时**：每天 2 次，北京时间 **00:23 与 12:26**（cron `23 16 * * *` 与 `26 4 * * *` UTC，避开整点）
- **并行**：3 机型矩阵并行，单机失败不影响其他机型（`fail-fast: false`）
- **实时源码**：固定追踪 `fxfall/ZWRT` 的 `next` 分支，每次 `git clone --depth 1 --branch next` 拉取当次最新 commit 并记录 SHA（`master` 已停更，不作为编译源）
- **插件校验**：编译前逐包校验，包名写错约 10 分钟内 `::error::` 退出，不会白等一小时
- **产物**：每机型产出 `*-squashfs-sysupgrade.bin` 与 `*-initramfs.itb`，附 `SHA256SUMS.txt`
- **Release**：tag 格式 `<机型>-<yymmdd-HHMM>`，**每机型自动只保留最近 2 次**，更早的连同 tag 一起删除
- **Artifact**：保留 30 天，便于 Release 之外的临时取用

## 仓库结构

```
ZWRT-AutoBuild/
├── .github/workflows/build-firmware.yml   # 唯一构建流程
├── targets.conf                           # 机型矩阵（唯一数据源）
├── plugins.conf                           # 通用插件清单（版本化）
├── plugins-<机型>.conf                    # 机型专属插件（自动合并到通用清单之后）
├── packages.extra.conf                    # 外部包源 + ref（版本化）
├── CHANGELOG.md                           # 当前固件配置基准（不含历史变更）
└── README.md
```

## 内置插件（完整清单）

插件清单的唯一数据源是 [`plugins.conf`](plugins.conf) + 机型专属 `plugins-<机型>.conf` + [`packages.extra.conf`](packages.extra.conf)。所有 `luci-app-*` 均带 LuCI 管理界面。当前内置如下：

| 类别 | 插件 / 包 | 来源 | 说明 |
|---|---|---|---|
| 基础 | `luci` | 上游 | LuCI 管理界面 |
| 基础 | `luci-i18n-base-zh-cn`、`luci-i18n-firewall-zh-cn` | 上游 | 中文界面（由 `CONFIG_LUCI_LANG_zh_Hans` 生成） |
| 工具 | `luci-app-ttyd`、`curl`、`ca-bundle` | 上游 | 网页终端、下载工具、CA 证书 |
| 代理 | `luci-app-openclash` | 上游 luci feed（`fxfall/luci`） | OpenClash 代理（LuCI「服务 → OpenClash」，内置，无需外部源） |
| 代理内核 | `/etc/openclash/core/clash_meta` | `vernesong/OpenClash` core 分支 `master/meta/clash-linux-arm64.tar.gz` | Mihomo(Meta) 预编译 arm64 内核随固件内置，版本与 `core_version` 一致，刷机后离线即可启动 |
| IPTV/媒体 | `xupnpd` | 上游 packages feed（源码 `clark15b/xupnpd`） | 轻量 DLNA/UPnP 媒体服务器，配合 `luci-app-zte-iptv` 把 IPTV 组播/单播经 udpxy 转成内网可播放的流；依赖 `liblua + libopenssl` |
| IPTV/媒体 | `luci-app-xupnpd` | `Kuron88/luci-app-xupnpd`（main） | XUPnPD 的 LuCI 管理界面（"服务 → XUPNP IPTV"），可开关服务、编辑 M3U 列表、跳转自带 web 页面（端口 4044） |
| IPTV/媒体 | `luci-app-udpxy` | 上游 luci feed | 组播转 HTTP 单播，与 IPTV / XUPnPD 配套 |
| ZTE 功能 | `luci-app-zte-iptv` | 上游 `package/zte` | IPTV 组播/桥接管理 |
| ZTE 功能 | `luci-app-zte-audit` | 上游 `package/zte` | NPU 行为审计 |
| ZTE 功能 | `luci-app-zte-pon` | 上游 `package/zte` | ZX279133 原生 PON v3.0 光链路/光功率管理 |
| ZTE 功能 | `luci-app-zte-sqm` | 上游 `package/zte` | ZX279133/279132 NPU 硬件 SQM v6.1 限速 |
| ZTE 功能 | `luci-app-fwupdate` | 上游 `package/utils` | 固件在线升级，配合本仓库 Releases |
| ZTE 功能 | `zmesh-agent` | 上游 `package/fxfall/zmesh-agent` | ZMesh 受控端微代理（零外部依赖、静态编译） |
| ZTE 功能 | `luci-app-zmesh` | 上游 `package/fxfall/zmesh` | ZMesh LuCI 管理界面（主控端） |
| DNS / 运维 | `luci-app-lumen` | 上游 `package/fxfall/luci-app-lumen` | 纯 C11 的 DDNS / 证书 / 反代 / 端口转发 / 备份一体面板 |

**机型专属插件**（`plugins-<device_id>.conf`，自动合并到通用清单之后）：

| 机型 | 专属插件 | 说明 |
|---|---|---|
| `zte_f7005tv3` | 无 | 仅使用通用清单 |
| `zte_g7615v2` | `luci-app-zte-fttr` | FTTR 下行与光拓扑管理（依赖 `zte-fttrd`） |
| `zte_g7615` | `luci-app-zte-fttr` | 同上 |

**本地补丁**（构建时由 workflow 注入，见 `.github/workflows/build-firmware.yml`）：
- `zte_g7615v2` 电信版（vid=77）DTS 灯位修正（上游 issue [#414](https://github.com/fxfall/ZWRT/issues/414)）：电源灯 `gpio1.6`、无线灯 `gpio1.13`、WPS 灯 `gpio0.6`，依据社区实机验证修正上游沿用联通版导致的电源/无线互换与 WPS 引脚无灯问题。

> 两套代理可共存：依赖由 Kconfig 自动解析，任意时刻只运行一个。
> 每次构建的精确包清单见该次 Release 的 `packages-<机型>.txt` 附件。

> 主题：使用 LuCI 系统默认主题（bootstrap/argon），不打包第三方主题。

## Release 说明与版本变更记录

基准版本的 Release Notes 只写**当前固件介绍**（含完整插件清单、主题、代理与机型兼容性），不含历史变更记录。

**从下一次编译起**，构建流程会自动下载同机型上一版本 Release 的 `packages-<机型>.txt` 与 `build-info.txt`，对比插件增删与上游源码提交，在 Release Notes 中生成「本次变更（相对 <上一版本>）」段落；若无任何变化，则写「与上次编译无更改内容」。

## 如何修改

**加/减插件**：编辑 [`plugins.conf`](plugins.conf)，一行一个包名（不含 `CONFIG_PACKAGE_` 前缀）：

| 写法 | 含义 |
|---|---|
| `包名` | 必需，未生效立即报错 |
| `?包名` | 尽力而为，依赖不满足时跳过但不阻塞构建 |
| `-包名` | 强制关闭 |
| `luci-i18n-*` | 由 `CONFIG_LUCI_LANG_zh_Hans=y` 自动生成，无需单独写 |

提交后下次构建生效。校验用 `make defconfig` 的权威结果判定，包名写错或依赖不满足会在约 10 分钟内报 `::error::` 退出。

**机型专属插件**：新建 `plugins-<device_id>.conf`（`device_id` 与 `targets.conf` 一致），写法同上，构建时自动追加到通用清单之后并一并校验。例如 `plugins-zte_g7615v2.conf` 只对 G7615V2 生效。

> 无需手工维护变更记录：下次构建起 Release Notes 会自动与上一版本对比生成变更段落。

**升级外部插件版本**：编辑 [`packages.extra.conf`](packages.extra.conf) 里的 `ref`（建议固定 tag/commit 以复现），提交即可。

**加机型**：在 [`targets.conf`](targets.conf) 加一行 `device_id|中文名|SoC|产物前缀`，`device_id` 必须与上游 `define Device/<名字>` 完全一致。写错会在「写入基础配置」步骤报 `机型未生效`。

**固定上游版本**：手动触发时填 `upstream_ref` 为某个 commit（默认 `next` 跟随最新）。

## 手动触发

Actions → `Build ZWRT Firmware` → `Run workflow`：

- `upstream_ref`：上游 ref，默认 `next`
- `release`：是否发布 Release
- `check_only`：只校验配置不编译（约 10 分钟，验证包名用）

## 刷机要点

1. 核对文件名里的机型与你的设备一致
2. 备份原厂固件与当前配置（`sysupgrade -b`）
3. `*-squashfs-sysupgrade.bin` → 系统内升级（LuCI 或 `sysupgrade`）
4. `*-initramfs.itb` → U-Boot 首次刷入 / 救砖（内存引导，不写闪存）
5. 刷后首次登录**立即修改密码**（默认 `192.168.1.1`，root，空密码）

> 代理仅内置 OpenClash（2026-12-25 已移除 Nikki）；其 Mihomo(Meta) 内核已随固件内置。
>
> OpenClash 的 Mihomo(Meta) 内核已随固件内置于 `/etc/openclash/core/clash_meta`，无需在 LuCI 首次联网下载；后续内核大版本更新可在 LuCI → OpenClash 页面手动检查更新。
>
> **G7615V2 电信版与联通版通用**：同一 `zte_g7615v2` 固件 profile，上游刷机文档明确记载中国电信版（原厂 `V3.0.0P1N7`）已实机完整五步刷机验证通过，中国联通版（`V3.0.5P1N25`）分区与引导结构一致。两版仅原厂 `mtdparts` 中 `0x01100000` 处分区命名（`dbus` / `preplugin`）及 U-Boot 版本不同，前 23 MiB 与尾部 1 MiB BBT 只读保护红线、ZWRT 重划的 `kernel 16 MiB + ubi 216 MiB` 完全一致。刷机前务必以本机 `printenv` 与 `mtd list` 实测为准，**严禁刷写 `mtd0`（u-boot）**，建议先用 `initramfs.itb` 内存启动验证。
>
> 刷机有风险。F7005TV3 为无 Wi-Fi 光猫；G7615 上游标注"测试中"，请确认能自行救砖再刷。

## 权限说明

工作流已声明 `permissions: contents: write`，使用 `GITHUB_TOKEN` 创建/删除 Release。若仓库为新建且 Release 报 403，请在 Settings → Actions → General → Workflow permissions 改为 **Read and write permissions**。

本仓库仅存放构建配置，固件按"原样"提供，不对设备损坏或数据丢失负责。
