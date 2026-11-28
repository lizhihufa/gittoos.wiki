# 常见问题

## 安装后打不开 / 提示缺少运行时

- **Windows**：确认 WebView2 已安装；用官网安装包重装运行时后再开青枝
- **Linux**：用 `apt install ./qingzhi_….deb` 安装，确保 WebKitGTK 依赖齐全；系统建议 Ubuntu 22.04+ / Debian 12+

## 没有 Git / 命令失败

本机需可用的 `git`。Windows 首次启动可能尝试自动安装 Git for Windows；Linux 请自行 `sudo apt install git`。

## 推送或 Wiki 写入失败

1. 设置中确认已登录对应平台
2. 设置 → **权限** 打开 Release / Wiki 等所需开关
3. Token / OAuth 需具备仓库读写（Wiki 还需平台已开启 Wiki 功能）
4. 看右侧 **终端** 页的详细输出

## Wiki 同步后主仓库出现一堆文件？

正常情况下青枝会把 `.wiki/` 写入 `.gitignore`。若仍被跟踪，检查 `.gitignore` 是否包含 `.wiki/`，且不要把该目录 `git add` 进主仓。

## 操作卡住很久

耗时 Git 在后台跑；约 90 秒后界面可能恢复可点，请到 **终端** 查看进度或点 **刷新**。写操作会串行，避免 index 锁冲突。

## 卸载后设置还在？

用户数据刻意保留在系统用户目录。若要彻底清理，需手动删除应用数据目录（见说明书「常见问题」相关说明）。

## 反馈

邮箱：lizhihufa@163.com（设置 → 关于 也可查看）
