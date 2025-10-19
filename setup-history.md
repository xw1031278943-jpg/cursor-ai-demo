# 我的开发环境快照（自动生成）
生成时间：$(date)

## 机器与 Shell
- 用户：$USER
- 电脑名：$(scutil --get ComputerName 2>/dev/null || hostname)
- Shell：$SHELL

## 关键工具版本
- $(brew -v | head -n1)
- $(git --version)
- Python：$(/opt/homebrew/bin/python3 --version 2>/dev/null || python3 --version 2>/dev/null)
- pip：$(/opt/homebrew/bin/pip3 --version 2>/dev/null || pip3 --version 2>/dev/null)
- Node：$(node -v 2>/dev/null)
- npm：$(npm -v 2>/dev/null)
- nvm：$(command -v nvm >/dev/null && nvm --version || echo '未检测到（在非交互 Shell 可能显示为空）')

## 使用的镜像与 PATH
- HOMEBREW_BOTTLE_DOMAIN：${HOMEBREW_BOTTLE_DOMAIN:-未设置}
- NVM_NODEJS_ORG_MIRROR：${NVM_NODEJS_ORG_MIRROR:-未设置}
- PATH 片段（前 3 段）：$(echo "$PATH" | tr ':' '\n' | head -n 3 | paste -sd ':' -)

## .zshrc 中的 nvm 配置片段
\`\`\`zsh
$(sed -n '/# >>> nvm init >>>/,/# <<< nvm init <<</p' ~/.zshrc)
\`\`\`

## 当前项目
- 目录：$(pwd)
- GitHub：https://github.com/xw1031278943-jpg/cursor-ai-demo
- 主要文件：
$(ls -1 | sed 's/^/  - /')

## 我个人偏好（来自对话）
- 使用 Cursor，习惯一步一步、少出错
- 希望命令可复制粘贴，自动化为主
- 需要时再加功能，避免一次装太多
