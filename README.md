# 💤 LazyVim

A starter template for [LazyVim](https://github.com/LazyVim/LazyVim).
Refer to the [documentation](https://lazyvim.github.io/installation) to get started.
# nvim-config

我的 Neovim 配置，基于 [LazyVim](https://www.lazyvim.org/)。

## 环境要求

- Neovim >= 0.9.0（推荐 0.10+）
- Git >= 2.19.0（lazy.nvim 需要）
- 可选：ripgrep、fd、lazygit（Telescope / LazyGit 用得上）
- 一个 Nerd Font（图标显示）

## 安装

```bash
# 备份旧配置
mv ~/.config/nvim ~/.config/nvim.bak
mv ~/.local/share/nvim ~/.local/share/nvim.bak

# 拉取
git clone git@github.com:dfugxh/nvim-config.git ~/.config/nvim

# 启动，插件会自动安装
nvim

init.lua          # 入口，加载 lua/config 和 lua/plugins
lua/config/       # options / keymaps / autocmds / lazy
lua/plugins/      # 插件配置，一个文件一组
lazy-lock.json    # 插件版本锁定，保证环境一致

•  :Lazy  插件管理
 
•  :Lazy sync  按 lock 文件同步到一致状态
 
•  :Lazy update  升级插件（升级后记得提交 lazy-lock.json）
 
•  :Mason  管理 LSP / DAP / linter
 
许可
 
Apache-2.0
