# ZWRT-AutoBuild 项目完整交接文档

> 换电脑后照本文档操作即可直接接手。最后更新：2026-12-16。

---

## 一、项目是什么

一个**纯配置型 GitHub 仓库**：不放固件源码，只放编译配置。每次构建实时拉取上游 `fxfall/ZWRT`，按 3 个机型矩阵并行编译，把固件发布到本仓库 Releases。

- **上游源码**：https://github.com/fxfall/ZWRT （`next` 分支）
- **本项目仓库**：https://github.com/XL89757/ZWRT-AutoBuild （公开，main 分支）
- **产出**：每机型 `squashfs-sysupgrade.bin` + `initramfs.itb` + `SHA256SUMS.txt`
- **内置**：PassWall2 透明代理 + MaoFan 猫点饭主题 + 3 个 ZTE 功能插件
- **定时**：北京时间每天 02:07，另支持手动触发

---

## 二、关键信息速查

| 项 | 值 |
|---|---|
| GitHub 账号 | `XL89757` |
| GitHub Token | `<YOUR_GITHUB_TOKEN_LOCAL>` |
| Token 权限 | repo（含 workflow） |
| 仓库 | `XL89757/ZWRT-AutoBuild`（main） |
| 工作流文件 | `.github/workflows/build-firmware.yml` |
| 工作流名 | `Build ZWRT Firmware` |
| 定时 cron | `7 18 * * *`（UTC，= 北京 02:07） |
| 机型 | `zte_f7005tv3`、`zte_g7615v2`、`zte_g7615` |
| subtarget | `zte/zx279133`（三机型统一） |

> **Token 安全提示**：这是个人访问令牌，等同账号密码。仅放在你自己的本地环境，不要提交到公开仓库、不要发给他人。如怀疑泄露，去 GitHub Settings → Developer settings → Personal access tokens 撤销重建，并同步更新本文档和 Actions Secrets。

---

## 三、换电脑后的完整上手步骤

### 1. 安装工具

需要 `git`、`curl`、`python3`。校验工作流 YAML 可选装 PyYAML：`pip install pyyaml`。

### 2. 克隆项目仓库

```bash
git clone https://github.com/XL89757/ZWRT-AutoBuild.git
cd ZWRT-AutoBuild
git config user.name "XL89757"
git config user.email "147528796+XL89757@users.noreply.github.com"
git config core.autocrlf false   # 关键：避免 CRLF 破坏 Actions 里的 shell 脚本
```

### 3. 配置推送凭证（二选一）

**方式 A — HTTPS + token（推荐）**

```bash
git remote set-url origin "https://x-access-token:<YOUR_GITHUB_TOKEN_LOCAL>@github.com/XL89757/ZWRT-AutoBuild.git"
git push origin main   # 验证能推送
```

**方式 B — 用 GitHub API 更新文件**（git push 走 443 连不上时的备选，见第六节）

### 4. 验证仓库状态

```bash
# 确认工作流被 GitHub 识别（state: active）
curl -sS -H "Authorization: Bearer <YOUR_GITHUB_TOKEN_LOCAL>" \
  https://api.github.com/repos/XL89757/ZWRT-AutoBuild/actions/workflows
```

看到 `Build ZWRT Firmware | .github/workflows/build-firmware.yml | active` 即正常。

### 5. 触发一次验证（可选但推荐）

用 `check_only` 模式跑一次（只校验配置不编译，约 10 分钟），确认插件包名、外部源、矩阵都正常：

```bash
python3 - <<'PY'
import urllib.request, json
T="<YOUR_GITHUB_TOKEN_LOCAL>"
url="https://api.github.com/repos/XL89757/ZWRT-AutoBuild/actions/workflows/build-firmware.yml/dispatches"
payload=json.dumps({"ref":"main","inputs":{"upstream_ref":"next","release":False,"check_only":True}}).encode()
req=urllib.request.Request(url,data=payload,method="POST",
    headers={"Authorization":f"Bearer {T}","Accept":"application/vnd.github+json",
             "Content-Type":"application/json","User-Agent":"wb"})
with urllib.request.urlopen(req,timeout=25) as r: print("HTTP",r.status)  # 204 = 成功
PY
```

---

## 四、文件结构与职责

```
ZWRT-AutoBuild/
├── .github/workflows/build-firmware.yml   # 唯一构建流程（矩阵/插件校验/发布/清理）
├── targets.conf                           # 机型矩阵唯一数据源
├── plugins.conf                           # 通用插件清单（必改项）
├── plugins-<device_id>.conf               # 可选：机型专属插件（优先级更高）
├── packages.extra.conf                    # 外部包源 + ref（版本化）
├── CHANGELOG.md                           # 插件变更记录 → 自动写入 Release Notes
├── README.md                              # 项目说明
└── PROJECT-HANDOVER.md                    # 本文档
```

**修改原则**：加机型只动 `targets.conf`；加插件只动 `plugins.conf` + `CHANGELOG.md`；升级外部插件只动 `packages.extra.conf`。改完提交即可，下次构建自动生效。

---

## 五、日常操作手册

### 5.1 加 / 减插件（最常用）

1. 编辑 `plugins.conf`，一行一个包名（**不含** `CONFIG_PACKAGE_` 前缀和 `=y`）。写法：
   - `包名`：必需，未生效立即报错
   - `?包名`：尽力而为，依赖不满足时跳过但不阻塞构建
   - `-包名`：强制关闭
   - `luci-i18n-*`：由 `CONFIG_LUCI_LANG_zh_Hans=y` 自动生成，不用单独写
   - ⚠️ **不能写行内注释**（解析只跳过行首 `#`，行内注释会被当成包名）。注释单独占一行。
2. **同步登记**：在 `CHANGELOG.md` 顶部按 `## YYYY-MM-DD` 写一条（形如「2026-MM-DD 起添加 XXX 插件」）。该记录会自动写进后续每次 Release Notes。
3. 更新 `README.md` 的「内置插件完整清单」表格。
4. 提交推送。建议先跑 `check_only` 验证包名有效再正式编译。

### 5.2 加机型

编辑 `targets.conf`，加一行 `device_id|中文名|SoC|产物前缀`。`device_id` 必须与上游 `define Device/<名字>` 完全一致，写错会在「写入基础配置」步骤报「机型未生效」。注意新机型若属不同 subtarget，需相应调整工作流里的 `CONFIG_TARGET_*` 和产物目录。

### 5.3 改定时

编辑 `build-firmware.yml` 顶部 `on.schedule.cron`。北京时间 = UTC+8，例如北京 02:07 → UTC 前一日 18:07 → `7 18 * * *`。分钟用 7 而非 0，避开整点拥堵。

### 5.4 升级外部插件版本

编辑 `packages.extra.conf` 的 `ref`（建议固定 tag/commit 保证可复现，`main` 表示跟随最新）。

### 5.5 触发构建

GitHub 网页：Actions → `Build ZWRT Firmware` → `Run workflow`，参数：
- `upstream_ref`：上游 ref，默认 `next`
- `release`：是否发布 Release
- `check_only`：只校验不编译

也可用 5.5 节的 Python 脚本改参数触发。`release=true, check_only=false` 即完整正式编译。

---

## 六、故障排查记录（踩过的坑）

这些是本项目实际遇到并已修复的问题，换电脑后若改配置可能复现：

1. **notice 污染 GITHUB_OUTPUT**：prepare 步骤的 Python 把 `::notice::` 写进输出文件导致 "Invalid format"。→ 改为 `print(..., file=sys.stderr)`。
2. **i18n 误报**：中文语言包无独立包目录，grep 校验误报。→ 跳过 i18n 单独校验。
3. **源码 grep 校验误判**：`luci-app-ttyd` 等因正则差异被误判不存在。→ 改用 `make defconfig` 权威判定：不存在的符号被丢弃、依赖不满足被关闭，据此逐个检查 `CONFIG_PACKAGE_x=y` 是否存活。
4. **行内注释污染包名**：`plugins.conf` 解析只跳过行首 `#`。→ 注释必须独占一行。
5. **git push 走 443 失败**（`Recv failure: Connection was reset`）：此环境常见。→ 用 GitHub Contents API 直接 PUT 文件（见下）。

### API 更新文件的可靠写法（git push 失败时用）

```bash
python3 - <<'PY'
import urllib.request, json, base64, time
T="<YOUR_GITHUB_TOKEN_LOCAL>"
REPO="XL89757/ZWRT-AutoBuild"
def api(url, method="GET", data=None):
    body=json.dumps(data).encode() if data is not None else None
    for a in range(5):
        try:
            req=urllib.request.Request(url,data=body,method=method,
                headers={"Authorization":f"Bearer {T}","Accept":"application/vnd.github+json",
                         "Content-Type":"application/json","User-Agent":"wb"})
            with urllib.request.urlopen(req,timeout=25) as r:
                raw=r.read(); return r.status, (json.loads(raw) if raw else {})
        except urllib.error.HTTPError as e: return e.code, e.read().decode()[:300]
        except Exception as e:
            if a==4: return None,str(e)
            time.sleep(3)
# 更新单个文件：本地内容 → base64 → PUT（需带当前 sha）
f="plugins.conf"
content=open(f,"rb").read()
s,d=api(f"https://api.github.com/repos/{REPO}/contents/{f}?ref=main")
payload={"message":f"update {f}","content":base64.b64encode(content).decode(),"branch":"main"}
if isinstance(d,dict) and d.get('sha'): payload["sha"]=d['sha']
print(api(f"https://api.github.com/repos/{REPO}/contents/{f}","PUT",payload)[0])  # 200 = OK
PY
```

> 注意：用 API 更新后，本地 git HEAD 可能与远端不一致。下次能 push 时先 `git pull --rebase` 对齐，不影响仓库实际内容。

---

## 七、工作流内部逻辑

1. **prepare job**：读 `targets.conf` 生成机型矩阵 JSON + 北京时间时间戳。
2. **build job（矩阵并行，fail-fast: false）**：
   - checkout 配置仓库到 `cfg/`
   - `git clone --depth 1 --branch next fxfall/ZWRT` → `zwrt/`，记录 commit SHA
   - 释放磁盘、装编译依赖
   - 按 `packages.extra.conf` 拉外部包到 `zwrt/package/extra/`
   - `./scripts/feeds update -a && install -a`
   - 写基础 `.config`（target/subtarget/机型/rootfs/中文），合并插件清单，`make defconfig` 后逐包校验
   - `make download` → `make -j$(nproc)`（失败串行重试）
   - 收集 `*-squashfs-sysupgrade.bin`、`*-initramfs.itb`、SHA256SUMS、packages 清单
   - 上传 artifact（保留 30 天）
   - 发布 Release：tag `<机型>-<yymmdd-HHMM>`，notes 含源码 SHA、插件清单、刷机提示、**CHANGELOG 变更记录**；每机型只保留最近 2 次，更早的连 tag 一起删。

---

## 八、验证历史

| 日期 | 内容 | 结果 |
|---|---|---|
| 2026-12-16 | 初始 `check_only`（run 49743418035）| 全部 success（修 3 个 bug 后）|
| 2026-12-16 | 加 3 插件后 `check_only`（run 49745672550）| 全部 success |
| 2026-12-16 | 首次完整正式编译（run 49748419787）| 进行中，结果见本节后续更新 |

---

## 九、固件刷机要点

1. 核对文件名机型与设备一致
2. 备份原厂固件与配置（`sysupgrade -b`）
3. `*-squashfs-sysupgrade.bin` → 系统内升级
4. `*-initramfs.itb` → U-Boot 首次刷入 / 救砖（内存引导，不写闪存）
5. 刷后首次登录立即改密码（默认 `192.168.1.1`，root，空密码）

> 刷机有风险。F7005TV3 无 Wi-Fi；G7615/G7615V2 部分机型上游标注「测试/未实机验证」，确认能自行救砖再刷。固件按「原样」提供，不对设备损坏负责。

---

## 十、外部依赖源清单

| 用途 | 仓库 | 说明 |
|---|---|---|
| 主程序 | `Openwrt-Passwall/openwrt-passwall2` | PassWall2 |
| 依赖 | `Openwrt-Passwall/openwrt-passwall-packages` | xray-core、sing-box、geoview、chinadns-ng 等 |
| 主题 | `huladabang/luci-theme-maofan` | 猫点饭主题（packages/ 下 4 包）|
| 上游 | `fxfall/ZWRT` | 固件源码 + ZTE 专属插件（iptv/audit/fwupdate 等）|
