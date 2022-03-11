* git config --global user.name "名称"
* git config --global user.email "email@example.com"
* git config --local user.name "名称"
* git config --local user.email "email@example.com"

* git config --global --list
* git config --local --list
* git config --unset --global 要删除的配置项
* git config --unset --local 要删除的配置项
# 分支操作
* git branch //查看当前工作及本地分支
* git branch -v //查看当前工作及本地分支
* git branch -r //查看远程分支
* git branch -rv //查看远程分支
* git branch -a #查看本地及远程分支
* git branch -av #查看本地及远程分支

* get merge 分支
* get merge A分支  B分支
* get rebase 分支
* get rebase A分支  B分支
* git reset 文件1 文件2
* git reset --hard
***

* git diff
* git diff 文件
* git diff --cached
* git diff --cached 文件
* git diff HEAD 文件
* git difftool 提交1 提交2
* git branch 分支名称
* git branch 新分支 指定分支
* git branch 新分支 某个commit的id
* git branch -d 分支名称
* git branch -D 分支名称

* git checkout 文件1 文件2
* git checkout 分支名称
* git checkout -b 新分支名称
***
git ls-files --others

git commit --amend

***
**日志**
* git log
* git log 文件
* git log -n
* git log --online
* git log --online --graph -all

***

**标签**
* git tag
* git tag v1.0
* git push origin v1.0
* git push origin --tags
* git tag -d v1.0
* git push origin :refs/tags/v1.0

* git remote add url
* git remote remove remote的名称
* git remote -v
* git remote prune origin
* git pull origin 分支
* git push origin 分支
* git fetch remote
* git remote rename 旧名称 新名称
**删除远程分支**
* git push remote :分支
* git push remote --delete 分支
* git push origin --delete 分支

* git blam 文件
**常用**
* git status
* git add .
* git add -u
* git add -A
* git add file
* git add file1 file2 file3
* git stash
* git stash pop
* git stash pop stash@{数字n}
* git stash apply
* git stash list

