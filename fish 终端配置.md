> MacOs 
## 安装准备

- fish shell
- nerd font
- theme

```sh
# 通过 homebrew 安装 fish
brew install fish

# 或者输入 fish_config 会在浏览器打开本地 fish 配置页面
code ~/.config/fish/fish.config

# 找到 fish 的安装位置  -  /opt/homebrew/bin/fish
which fish

# 打开系统的 shell 列表，添加 fish 的路径后保存退出
sudo vi /etc/shells

# 设置 fish 为默认 shell, 
chsh -s /opt/homebrew/bin/fish

# 重启终端, 查看当前的 shell
echo $SHELL

# 将 vscode / cursor 默认终端配置为 fish. settings.json 中配置这两行

  "terminal.integrated.defaultProfile.osx": "fish",
  "terminal.integrated.profiles.osx": {
    "fish": {
      "path": "/opt/homebrew/bin/fish"
    }
  },
```


## 配置文件


```


# Path 
## PNPM
set -gx PNPM_HOME "/Users/keqing/Library/pnpm"
if not string match -q "*$PNPM_HOME*" $PATH
    set -gx PATH $PNPM_HOME $PATH
end

## Bun
set -gx BUN_INSTALL "$HOME/.bun"
set -gx PATH $BUN_INSTALL/bin $PATH

## pipx path
set -gx PATH $PATH /Users/keqing/.local/bin

# Run only in interactive sessions
if status is-interactive
    # Enable command auto-correction
    set -g fish_greeting ""  # Disable greeting message
    
    # Aliases
    # Python
    alias python "python3"
    alias pip "pip3"
    
    # Fish config
    alias fishconfig "code ~/.config/fish/config.fish"
    
    # npm scripts
    alias start "npm run start"
    alias dev "npm run dev"
    alias npmtest "npm run test"  # Changed from 'test' to 'npmtest'
    alias test:ui "npm run test:ui"
    alias build "npm run build"
    alias coverage "npm run coverage"
    
    # Git aliases
    alias gc "git clone"
    alias gs "git status"
    alias gsw "git switch"
    alias gd "git diff"
    alias ga "git add ."
    alias gap "git add -p"
    alias gcm "git commit -m"
    alias gca "git commit --amend"
    alias gco "git checkout"
    alias gcob "git checkout -b"
    alias gcom "git checkout master"
    alias gcp "git cherry-pick"
    alias gb "git branch"
    alias gba "git branch -a"
    alias gbd "git branch -d"
    alias gbr "git branch -r"
    alias gp "git pull"
    alias gpr "git pull --rebase"
    alias gpu "git push"
    alias gpf "git push --force"
    alias gpnv "git push --no-verify"
    alias gl "git log"
    alias glg "git log --graph"
    alias grl "git reflog"
    
    # WebStorm
    alias ws "open -a /Applications/WebStorm.app"
end
```