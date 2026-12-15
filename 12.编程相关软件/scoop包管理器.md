# scoop

## 概述

+ Scoop 是一个专为 Windows 设计的命令行安装工具，灵感类似 macOS 的 Homebrew。

  + 核心优势：无需管理员权限，不写注册表，自动管理 PATH 环境变量，保持系统干净。

  + 多版本管理：支持同时安装多个版本（如 Python、Java），通过 scoop reset 命令即可一键切换。

  + 安装方式：在 PowerShell 中运行安装脚本即可

## 安装方法 scoop

+ 在 普通（非管理员）PowerShell 中依次运行以下两条命令：

  ```powershell
  Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
  Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression
  ```

+ 默认安装路径为 `C:\Users\<你的用户名>\scoop`

## 常用命令速查

+ 搜索软件：scoop search <软件名>

+ 安装软件：scoop install <软件名>

+ 卸载软件：scoop uninstall <软件名>

+ 查看已装列表：scoop list

+ 更新所有软件：scoop update *

+ 清理旧版本：scoop cleanup *

+ 添加扩展仓库：scoop bucket add extras（常用仓库还有 versions、java）

## 国内网络提示

+ 如果下载缓慢或超时，可配置代理

  ```powershell
  scoop config proxy 127.0.0.1:端口号
  ```

+ 取消代理用 scoop config rm proxy 或 scoop config proxy none
