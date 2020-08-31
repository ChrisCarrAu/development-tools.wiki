# Overview

These are my favourite development tools together with links.

# Prerequisites

## Brew
https://docs.brew.sh/Homebrew-on-Linux

## WSL2
https://www.omgubuntu.co.uk/how-to-install-wsl2-on-windows-10

# TOOLS

## Fluent Terminal
You can install Fluent Terminal from the Microsoft Store

## oh-my-zsh
A better terminal shell
![](https://medium.com/@shivam1/make-your-terminal-beautiful-and-fast-with-zsh-shell-and-powerlevel10k-6484461c6efb)
Not sure: ![](https://cloud.githubusercontent.com/assets/2618447/6316862/70f58fb6-ba03-11e4-82c9-c083bf9a6574.png)

https://blog.nillsf.com/index.php/2020/02/17/setting-up-wsl2-windows-terminal-and-oh-my-zsh/

```
sudo apt update
sudo apt install git zsh -y

sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

## zsh plugins
### Power10k
Power10k for oh-my-zsh: https://github.com/romkatv/powerlevel10k#oh-my-zsh

```
git clone --depth=1 https://github.com/romkatv/powerlevel10k.git ${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/themes/powerlevel10k

Set 
ZSH_THEME="powerlevel10k/powerlevel10k" 
in ~/.zshrc
```

### zsh-autosuggestions
```
git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions
```
Add into ~/.zshrc
```
plugins=(zsh-autosuggestions)
```
### zsh-syntax-highlighting
```
git clone https://github.com/zsh-users/zsh-syntax-highlighting.git ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting
```	
Add into ~/.zshrc
```
plugins=( [plugins...] zsh-syntax-highlighting)
```

## UBUNTU Utilities
### tree
![](https://vitux.com/wp-content/uploads/2019/02/word-image-55.png?ezimgfmt=ng:webp/ngcb2)

```
brew install tree
```
### ctx
```
sudo git clone https://github.com/ahmetb/kubectx /opt/kubectx
sudo ln -s /opt/kubectx/kubectx /usr/local/bin/kubectx
sudo ln -s /opt/kubectx/kubens /usr/local/bin/kubens
```

### k9s
![](https://golangexample.com/content/images/2019/02/k9s.jpg)
https://github.com/derailed/k9s

### tmux
Tmux is a Linux application that allows multitasking in a terminal window. It stands for Terminal Multiplexing, and is based around sessions. Users can start a process, switch to a new one, detach from a running process, and reattach to a running process.

https://phoenixnap.com/kb/tmux-tutorial-install-commands
```
sudo apt-get install tmux
```	
To start using tmux, type 
```
tmux
```	
Commands
```
Ctrl-b %           Split horizontally
Ctrl-b "           Split vertically
Ctrl-b o           Tab to next window
Ctrl-b q           Show window numbers - quickly hit number to change to that one
```
### colorls
I want my ls to be readable

    sudo apt install ruby ruby-dev ruby-colorize 
    sudo gem install colorls  
    alias ls="colorls --sd -A"   