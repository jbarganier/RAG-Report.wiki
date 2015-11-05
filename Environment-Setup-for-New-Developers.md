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

<table>
	<tr>
		<th>I want to...</td>
		<th>git command</td></tr>
	<tr>
		<td>know about changes in a remote</td>
		<td>git fetch <remote></td></tr>
	<tr>
		<td>know about changes in all remotes</td>
		<td>git fetch --all</td></tr>
	<tr>
		<td>switch between branches</td>
		<td>git checkout <branch name></td></tr>
	<tr>
		<td>create a new branch</td>
		<td>git checkout -b <branch name></td></tr>
	<tr>
		<td>see what changes I have locally</td>
		<td>git status</td></tr>
	<tr>
		<td colspan=2>commit the changes I have locally</td></tr>
	<tr>
		<td>&nbsp;&nbsp;&nbsp;&nbsp;First we "stage" our changes</td>
		<td>git add -i or git add -A or git add .</td></tr>
	<tr>
		<td>   Then we commit our changes</td>
		<td>git commit -m "<message>"</td></tr>
	<tr>
		<td colspan=2>add a file we missed to our last commit</td></tr>
	<tr>
		<td>&nbsp;&nbsp;&nbsp;&nbsp;First we "stage" our changes</td>
		<td>git add -i or git add -A or git add .</td></tr>
	<tr>
		<td>&nbsp;&nbsp;&nbsp;&nbsp;Then we amend our commit</td>
		<td>git commit --amend</td></tr>
	<tr>
		<td>&nbsp;&nbsp;&nbsp;&nbsp;(If in bash) Then we write the changes</td>
		<td>:w [enter]</td></tr>
	<tr>
		<td>&nbsp;&nbsp;&nbsp;&nbsp;(If in bash) Lastly we close the window</td>
		<td>:q [enter]</td></tr>
	<tr>
		<td>see differences of unstaged changes</td>
		<td>git diff</td></tr>
	<tr>
		<td>see differences of staged changes</td>
		<td>git diff --cached</td></tr>
	<tr>
		<td>see summary of differences</td>
		<td>git diff (option) --stat</td></tr>
	<tr>
		<td>see differences between recent commit and commit before it</td>
		<td>git diff HEAD~1 HEAD</td></tr>
	<tr>
		<td>change the parent of my branch</td>
		<td>git rebase <commit hash> or git rebase <branch name></td></tr>
	<tr>
		<td colspan=2>create a file of my changes without making a commit</td></tr>
	<tr>
		<td>&nbsp;&nbsp;&nbsp;&nbsp;If I don’t have a binary file</td>
		<td>git diff (options) > fileName.patch</td></tr>
	<tr>
		<td>&nbsp;&nbsp;&nbsp;&nbsp;If I have a binary file</td>
		<td>git format-patch <branch> --stdout > fileName.patch</td></tr>
</table>
# Other Resources
+ [good-resources-for-learning-git-and-github](https://help.github.com/articles/good-resources-for-learning-git-and-github/)
+ [Github cheatsheet](https://training.github.com/kit/downloads/github-git-cheat-sheet.pdf)



