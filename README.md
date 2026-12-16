# ZWRT 光猫固件自动编译

基于 [fxfall/ZWRT](https://github.com/fxfall/ZWRT) 的**纯配置编译仓库**：不持有上游源码副本，每次构建实时拉取上游，按机型矩阵并行编译，产物发布到本仓库 Releases。

内置 **PassWall2** 透明代理与 **MaoFan（猫点饭）** 主题。

## 支持的机型

| device_id | 机型 | SoC | 产物 |
|---|---|---|---|
| `zte_f7005tv3` | ZTE ZXHN F7005TV3（电信 10G-EPON 光猫） | ZX279133 | sysupgrade + initramfs |
| `zte_g7615v2` | ZTE ZXHN G7615V2（联通 FTTR 主网关） | ZX279133 | sysupgrade + initramfs |
| `zte_g7615` | ZTE ZXHN G7615（电信/联通） | ZX279132 | sysupgrade + initramfs |

机型清单唯一数据源是 [`targets.conf`](targets.conf)，工作流自动生成矩阵。三台机器同属 `zte/zx279133` subtarget，产物目录统一为 `bin/targets/zte/zx279133/`。

## 编译策略

- **定时**：每 24 小时，北京时间每天 **09:07**（cron `7 1 * * *` UTC）
- **并行**：3 机型矩阵并行，单机失败不影响其他机型（`fail-fast: false`）
- **实时源码**：每次 `git clone --depth 1` 拉取 `fxfall/ZWRT` 的 `next` 分支，记录 commit SHA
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
├── plugins-<机型>.conf                    # 可选：机型专属插件（优先级更高）
├── packages.extra.conf                    # 外部包源 + ref（版本化）
└── README.md
```

## 内置插件

- **PassWall2**：`Openwrt-Passwall/openwrt-passwall2`（主程序）
- **PassWall2 依赖**：`Openwrt-Passwall/openwrt-passwall-packages`（xray-core、sing-box、geoview、chinadns-ng 等）
- **MaoFan 猫点饭主题**：`huladabang/luci-theme-maofan`（`luci-theme-maofan`、`luci-app-maofan`、`maofan-data`、`maofan-stun`）
- 中文界面、ttyd、curl 等基础包

完整清单在每次 Release 的 `packages-<机型>.txt` 附件里。

## 如何修改

**加/减插件**：编辑 [`plugins.conf`](plugins.conf)，一行一个包名（不含 `CONFIG_PACKAGE_` 前缀）：

| 写法 | 含义 |
|---|---|
| `包名` | 必需，未生效立即报错 |
| `?包名` | 尽力而为，依赖不满足时跳过但不阻塞构建 |
| `-包名` | 强制关闭 |
| `luci-i18n-*` | 由 `CONFIG_LUCI_LANG_zh_Hans=y` 自动生成，无需单独写 |

提交后下次构建生效。校验用 `make defconfig` 的权威结果判定，包名写错或依赖不满足会在约 10 分钟内报 `::error::` 退出。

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

> 刷机有风险。F7005TV3 为无 Wi-Fi 光猫；G7615/G7615V2 的部分机型上游标注"测试/未实机验证"，请确认能自行救砖再刷。

## 权限说明

工作流已声明 `permissions: contents: write`，使用 `GITHUB_TOKEN` 创建/删除 Release。若仓库为新建且 Release 报 403，请在 Settings → Actions → General → Workflow permissions 改为 **Read and write permissions**。

本仓库仅存放构建配置，固件按"原样"提供，不对设备损坏或数据丢失负责。
