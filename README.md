# DYSM-installer

大意失码 · 三角洲改枪码工具箱 —— PC 安装程序与在线更新发布仓库。

## 这个仓库放什么

| 文件 | 说明 |
|---|---|
| `DYSM-installer_v<版本>.exe` | PC 安装包（文件名里的版本号 = 主程序版本） |
| `大意失码卸载程序.exe` | 卸载程序，文件名固定不带版本号 |
| `version.json` | 在线更新清单，安装程序启动时读它判断有没有新版 |

本仓库只放安装包与更新清单，不放源码。安卓包在同账号的 `dysm-android` 仓库。

## 下载

- 最新安装包：见右侧 **Releases**，或在根目录直接点 `DYSM-installer_v<版本>.exe`
- 更新清单：`https://raw.githubusercontent.com/Momozawayuki/DYSM-installer/main/version.json`

## 在线更新怎么走

1. 安装程序打开后会静默检查一次，有新版就在欢迎页提示，可直接点着下载
2. 检查顺序：**GitHub raw 的 version.json → Gitee 同仓库（兜底）→ GitHub Releases**
3. `version.json` 字段：`channel` / `version` / `url` / `sha256` / `size` / `notes`
4. 下载完成会算 sha256 校验，和清单里不一致直接丢弃，不会装坏

## 安装与升级

- 双击 exe 走五页向导，默认安装目录 `D:\大意失码`（第 2 页可改）
- 升级直接覆盖安装：旧版程序文件被替换，**用户数据不覆盖**（强度榜、改枪码分诊清单、导出 docx、验证台配置）
- 卸载用安装目录里的 `大意失码卸载程序.exe`，会顺带清快捷方式和开机项

## 说明

- 安装包是单文件 exe，载荷（主程序、启动器、卸载程序、说明文档）已内嵌，不需要联网安装
- 只有「检查更新 / 下载新版」这一步走网络，连不上时按无新版处理，不影响正常安装