# 安装与上手

## 系统要求

- 本机已安装 **Git**（Windows 建议 Git for Windows，含凭据管理）
- **Windows**：安装包内嵌 WebView2；若仍提示缺少运行时，按安装程序提示补装
- **Linux**：Ubuntu 22.04+ / Debian 12+（需 `libwebkit2gtk-4.1-0`）

## Windows

1. 下载 `qingzhi_<版本>_x64-setup.exe`
2. 退出正在运行的青枝后安装（可自选路径）
3. 从开始菜单打开「青枝」

旧版会被自动卸载再装新版；不支持用旧包降级覆盖新版。

## Linux（Debian / Ubuntu）

```bash
sudo apt update
sudo apt install ./qingzhi_<版本>_amd64.deb
```

启动：应用菜单，或终端执行 `qingzhi`。卸载：`sudo apt remove qingzhi`。

请用 `apt install ./xxx.deb`，不要只用 `dpkg -i`（依赖可能不全）。

## 第一次打开

1. **打开文件夹**：选择本地项目；若还不是 Git 仓库，可确认后初始化（默认分支 `main`）
2. 或 **克隆**：填写远程地址，可选分支 / 浅克隆深度，再选空目录
3. 需要 GitHub / Gitee 写操作时，到 **设置 → 账号** 登录，并在 **权限** 中打开对应能力（如 Release、Wiki）

用户数据（最近打开、设置、壁纸、令牌等）保存在系统用户目录，卸载一般不会清空。

更细的按钮说明见源码根目录 `使用说明书.md`（随发行包 / 源码提供），或应用内「说明书」。
