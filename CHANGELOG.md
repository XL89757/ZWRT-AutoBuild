# 插件变更记录

本文件记录固件插件清单的人工调整历史。每次构建发布 Release 时，以下内容会写入该次 Release 的说明中，方便追溯每个版本相比此前新增/移除了哪些插件。

条目按时间倒序排列，精确到日，格式：`## YYYY-MM-DD` + 变更列表。

## 2026-12-19

- 移除 `luci-app-openclash`：OpenClash 代理下线
- 添加 `luci-app-passwall2`：PassWall2 透明代理（外部源 `Openwrt-Passwall/openwrt-passwall2` + 依赖源 `openwrt-passwall-packages`，均由 `packages.extra.conf` 版本化拉取）
- `luci-app-zte-iptv` 保持不变

## 2026-12-17

- 移除 `luci-app-passwall2`：PassWall2 及其外部依赖源（openwrt-passwall2、openwrt-passwall-packages）整体下线
- 添加 `luci-app-openclash`：OpenClash 代理（上游 `fxfall/luci` feed 内置 0.48.002；TUN 依赖由上游 `kmod-npu-tun` 以 `PROVIDES:=kmod-tun` 提供，其余依赖由 Kconfig 自动选中）
- `luci-app-zte-iptv` 已于 2026-12-16 添加，本次保持不变

## 2026-12-16

- 添加 `luci-app-zte-iptv`：ZTE 专用 IPTV 管理（桥接 / OMCProxy / MSD Hub），上游 `package/zte`
- 添加 `luci-app-zte-audit`：ZX279133/ZX279132 NPU 行为审计，上游 `package/zte`
- 添加 `luci-app-fwupdate`：固件在线升级，配合本仓库 Releases 使用，上游 `package/utils`

> 说明：以上三个插件均为上游 `fxfall/ZWRT` 源码树内置包，其传递依赖（zte-iptv-omcproxy、zte-iptv-msd、zte-audit、fwupdate 等）由 Kconfig 自动选中，无需额外外部源。
