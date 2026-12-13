# Git 完整使用手册

## 后缀

- `-v`：--verbose，git remote -v，查看远程仓库地址
- `-m`：--message，git commit -m "提交信息"，添加提交备注
- `-u`：--set-upstream，git push -u origin main，绑定本地分支与远程分支
- `-a`：--all，git commit -a，自动提交已跟踪文件（不含新建文件）
- `-f`：--force，git push -f，强制推送（谨慎使用）
- `-b`：--branch，git checkout -b 新分支名，创建并切换分支
- `-n`：--dry-run，git add -n，模拟执行，只预览不实际操作
- `-q`：--quiet，git clone -q，静默模式，减少输出
- `-t`：--track，git checkout --track origin / 分支名，检出并跟踪远程分支
- `-d`：--delete，git branch -d 分支名，删除本地分支

## 基础配置

```
# 设置用户名、邮箱（首次使用必做）
git config --global user.name "你的名字"
git config --global user.email "你的邮箱"

# 查看全部配置
git config --list

# 单独仓库配置（不带 --global）
git config user.name "仓库专用名"
```

## 仓库初始化 & 克隆

```
# 在当前文件夹新建 git 仓库
git init

# 克隆远程仓库
git clone https://xxx.git
# 克隆指定分支
git clone -b 分支名 https://xxx.git
```

## 工作区 / 暂存区 / 提交

```
# 查看状态（最常用）
git status

# 添加单个文件到暂存区
git add filename

# 添加全部变更到暂存区
git add .

# 提交，带备注
git commit -m "提交说明"

# 跳过 add，直接提交已经跟踪的文件（不推荐新增文件）
git commit -a -m "提交说明"

# 修改上一次提交备注
git commit --amend
```

## 查看日志、差异

```
# 查看提交记录
git log
# 简洁单行日志
git log --oneline
# 看分支图
git log --oneline --graph

# 对比工作区和暂存区
git diff
# 对比暂存区和上一次提交
git diff --staged
# 对比两个版本
git diff 提交id1 提交id2
```

## 分支操作

```
# 列出本地分支
git branch
# 本地 + 远程全部分支
git branch -a

# 创建分支（不切换）
git branch dev

# 创建并切换（旧写法）
git checkout -b dev
# 新版推荐
git switch -c dev

# 切换分支
git checkout dev
git switch dev

# 推送本地新分支到远程，建立关联
git push -u origin dev

# 拉取远程分支到本地
git switch -c dev origin/dev

# 删除本地分支（已合并）
git branch -d dev
# 强制删除未合并分支
git branch -D dev

# 删除远程分支
git push origin --delete dev
```

## 远程仓库

```
# 查看远程地址
git remote -v

# 添加远程仓库
git remote add origin https://xxx.git

# 修改远程地址
git remote set-url origin https://new-url.git

# 换成SSH密钥
git remote set-url learn-ai git@github.com:ZipuPjc/learn-ai-ZipuPjc.git

# 拉取远程更新（不自动合并）
git fetch origin

# 拉取 + 合并（等价 fetch + merge）
git pull origin main

# 推送本地提交到远程
git push origin main
```

## 合并、变基

```
# 合并 dev 到当前分支
git merge dev

# 变基（rebase，整理提交线）
git rebase dev

# 冲突后：解决文件，add，再继续
git add .
git rebase --continue
# 放弃本次 rebase
git rebase --abort
```

## 撤销、回滚（重点）

```
# 取消暂存（文件保留修改）
git reset HEAD filename

# 工作区文件恢复到上一版（危险！未保存修改丢失）
git checkout -- filename
git restore filename

# 软重置：回退提交，修改留在工作区
git reset --soft 提交id
# 混合重置：回退提交，放到工作区（默认）
git reset 提交id
# 硬重置：彻底丢弃所有改动（谨慎）
git reset --hard 提交id

# 生成一个新提交来回滚，不改动历史（公共分支优先用这个）
git revert 提交id
```

## 储藏（临时保存改动）

```
# 暂存当前改动，不提交
git stash
# 带备注储藏
git stash save "临时保存"

# 查看储藏列表
git stash list

# 恢复储藏（保留 stash）
git stash apply
# 恢复并删掉这条 stash
git stash pop

# 删除储藏
git stash drop
git stash clear
```

## 标签 tag

```
# 打轻量标签
git tag v1.0
# 附注标签
git tag -a v1.0 -m "版本1.0"

# 查看标签
git tag

# 推送标签到远程
git push origin v1.0
# 一次性推送全部标签
git push origin --tags

# 删除本地标签
git tag -d v1.0
# 删除远程标签
git push origin --delete v1.0
```

## 忽略文件

新建 `.gitignore`

```
# 示例
node_modules/
*.log
.DS_Store
dist/
```

## 常用流程示例

### 流程 1：新建分支开发

```
git pull
git switch -c feature/xxx
git add .
git commit -m "xxx"
git push -u origin feature/xxx
```

### 流程 2：合并到主分支

```
git switch main
git pull
git merge feature/xxx
git push origin main
```
