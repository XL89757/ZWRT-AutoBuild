# 当前固件配置

本文件只记录当前固件配置基准，不含历史变更记录。从下一次编译起，Release Notes 会自动对比上一版本生成变更记录。

## 当前配置

- 上游：fxfall/ZWRT `next` 分支（每次构建实时拉取）
- 代理：仅 OpenClash（LuCI「服务 → OpenClash」），内置 Mihomo(Meta) 内核；2026-12-25 已移除 Nikki（`luci-app-nikki`、`nikki`、`mihomo-meta`）
- OpenClash 内核：`vernesong/OpenClash` core 分支 `master/meta/clash-linux-arm64.tar.gz` 预编译 Mihomo(Meta) 内核随固件内置到 `/etc/openclash/core/clash_meta`，离线可直接启动
- 主题：系统默认（bootstrap/argon），不打包第三方主题
- 中文界面与基础工具：`luci`、`luci-i18n-base-zh-cn`、`luci-i18n-firewall-zh-cn`、`luci-app-ttyd`、`curl`、`ca-bundle`
- IPTV / 媒体：`xupnpd` + `luci-app-xupnpd`、`luci-app-udpxy`、`luci-app-zte-iptv`
- ZTE 功能：`luci-app-zte-audit`、`luci-app-zte-pon`、`luci-app-zte-sqm`、`luci-app-fwupdate`、`zmesh-agent` + `luci-app-zmesh`
- DNS / 运维：`luci-app-lumen`
- 机型专属：G7615V2 与 G7615 各加 `luci-app-zte-fttr`（F7005TV3 不加）
- 本地补丁：`zte_g7615v2` 电信版 DTS 灯位修正（#414，电源 `gpio1.6` / 无线 `gpio1.13` / WPS `gpio0.6`）
