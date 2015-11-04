from _[Issue #9](https://github.com/MadDonkeySoftware/RAG-Report/issues/9):_
> Create a new wiki page that contains the information needed for a new developer to get their local environment set up. To start with this should include the following.
> * Links to download pycharm `section: Software`
> * Links to configuring Git Bash with git hub `section: configuration`
> * Any useful macros `section: Macros`
> * How to fork this repo, pull down the source and configure "origin" and "upstream" remotes in git `section: basic operations`
> * Where to download PyCharm and how to configure this app to run `section: Software`
> * Git Bash cheat sheet (Frito has this) `section: Command Line Reference`

***

# Software
[JetBrains Pycharm IDE](https://www.jetbrains.com/pycharm/)  
[Git for Windows](https://git-scm.com/download/win)  
[Git for Mac](https://git-scm.com/download/mac)

# Configuration
## Installing and Configuring Git Bash
+ [Wiki info on Creating and Installing SSH keys](https://github.com/jbarganier/RAG-Report/wiki/Create-and-Install-SSH-keys)
+ [Generating SSH keys](https://help.github.com/articles/generating-ssh-keys/)

# Basic Operations
## fork
## pull source
## configure origin and upstream remotes

# Useful Macros
## Frito's git config and alias block
>Here's my git config / alias block
>```
>[user]
>	name = {removed}
>	email = {removed}
>[core]
>	autocrlf = true
>	excludesfile = {path/to/file}/.gitignore
>	safecrlf = false
>[difftool "sourcetree"]
>	cmd = 'C:/Program Files (x86)/Beyond Compare 4/BComp.exe' \"$LOCAL\" \"$REMOTE\"
>[mergetool "sourcetree"]
>	cmd = 'C:/Program Files (x86)/Beyond Compare 4/BComp.exe' \"$LOCAL\" \"$REMOTE\" \"$BASE\" \"$MERGED\"
>	trustExitCode = true
>[alias]
>	latest = !echo "git checkout master + git fetch upstream + git rebase upstream/master"
>	tree = log --graph --decorate --pretty=oneline --abbrev-commit --all
>	checkprunelocal = "!git branch --merged | grep -v \"\\*\" | egrep -v \"master\""
>	prunelocal = "!git branch --merged | grep -v \"\\*\" | egrep -v \"master\" | xargs -n 1 git branch -d"
>[merge]
>    tool = sourcetree
>[diff]
>	tool = sourcetree
>```

# Command Line Reference
source: https://docs.google.com/document/d/1kX7IeC-258lWLOelxwZ9goMWnA6P6HxXlT1Hxp5TEmg/edit?usp=sharing

# Other Resources
+ [good-resources-for-learning-git-and-github](https://help.github.com/articles/good-resources-for-learning-git-and-github/)
+ [Github cheatsheet](https://training.github.com/kit/downloads/github-git-cheat-sheet.pdf)



