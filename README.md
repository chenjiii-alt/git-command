# Git 常用命令总结

## 基础命令

### 配置
```bash
git config --global user.name "Your Name"       # 设置用户名
git config --global user.email "your@email.com"  # 设置邮箱
git config --global core.editor vim              # 设置编辑器
git config --list                                # 查看所有配置
```

### 仓库操作
```bash
git init                        # 初始化本地仓库
git clone <url>                 # 克隆远程仓库
git clone <url> <dir>           # 克隆到指定目录
```

### 基本工作流
```bash
git status                      # 查看工作区状态
git add <file>                  # 将文件加入暂存区
git add .                       # 添加所有改动到暂存区
git commit -m "message"         # 提交暂存区到本地仓库
git commit -am "message"        # 跳过暂存区，直接提交已跟踪文件的改动
git rm <file>                   # 删除文件
git mv <old> <new>              # 移动/重命名文件
```

### 查看历史
```bash
git log                         # 查看提交历史
git log --oneline               # 单行显示提交历史
git log --graph                 # 图形化显示分支历史
git log -p <file>               # 查看文件的详细改动历史
git log --author="name"         # 查看指定作者的提交
git log --since="2024-01-01"    # 查看某个日期后的提交
git blame <file>                # 查看文件每行的最后修改者
git diff                        # 工作区 vs 暂存区
git diff --staged               # 暂存区 vs 上次提交
git diff HEAD                   # 工作区 + 暂存区 vs 上次提交
git show <commit>               # 查看某个提交的详细信息
```

### 撤销操作
```bash
git restore <file>              # 撤销工作区修改（丢弃更改）
git restore --staged <file>     # 将文件从暂存区移出（保留工作区修改）
git reset --soft HEAD~1         # 撤销上次提交，改动留在暂存区
git reset --mixed HEAD~1        # 撤销上次提交，改动留在工作区（默认）
git reset --hard HEAD~1         # 彻底撤销上次提交，丢弃改动（危险）
git revert <commit>             # 通过新提交撤销指定提交（安全）
git clean -fd                   # 删除所有未跟踪文件
```

### 分支管理
```bash
git branch                      # 查看本地分支列表
git branch -r                   # 查看远程分支列表
git branch -a                   # 查看所有分支列表
git branch <name>               # 创建新分支
git branch -d <name>            # 删除分支
git branch -D <name>            # 强制删除未合并的分支
git checkout <name>             # 切换分支
git switch <name>               # 切换分支（新版 Git）
git checkout -b <name>          # 创建并切换到新分支
git switch -c <name>            # 创建并切换到新分支（新版 Git）
git merge <name>                # 合并指定分支到当前分支
```

### 远程操作
```bash
git remote -v                   # 查看远程仓库地址
git remote add origin <url>     # 添加远程仓库
git remote remove origin        # 移除远程仓库
git fetch                       # 拉取远程更新（不合并）
git fetch --prune               # 拉取并清理已删除的远程分支引用
git pull                        # 拉取并合并（fetch + merge）
git pull --rebase               # 拉取并变基（fetch + rebase）
git push                        # 推送到远程
git push origin <branch>        # 推送指定分支到远程
git push -u origin <branch>     # 推送并建立上游跟踪
git push origin --delete <name> # 删除远程分支
```

### 标签
```bash
git tag                         # 查看标签列表
git tag <tagname>               # 创建轻量标签
git tag -a <tagname> -m "msg"   # 创建附注标签
git push origin <tagname>       # 推送指定标签到远程
git push origin --tags          # 推送所有标签到远程
```

---

## 进阶命令

### 暂存（Stash）
```bash
git stash                       # 暂存当前工作区改动
git stash save "message"        # 暂存并添加描述
git stash list                  # 查看暂存列表
git stash pop                   # 恢复最近暂存并删除
git stash apply                 # 恢复最近暂存但不删除
git stash apply stash@{n}       # 恢复指定暂存
git stash drop stash@{n}        # 删除指定暂存
git stash clear                 # 清空所有暂存
```

### 交互式变基（Rebase）
```bash
git rebase <branch>             # 将当前分支变基到目标分支
git rebase -i HEAD~n            # 交互式变基最近 n 个提交
git rebase -i <commit>          # 交互式变基到指定提交之前
```

交互式变基常用操作：
- `pick` — 保留该提交
- `reword` — 修改提交信息
- `squash` — 合并到上一个提交
- `fixup` — 合并到上一个提交，丢弃提交信息
- `drop` — 删除该提交
- `edit` — 暂停以修改该提交

### 高级撤销与修复
```bash
git commit --amend -m "new msg" # 修改上次提交信息
git commit --amend --no-edit    # 将暂存区改动追加到上次提交
git reflog                      # 查看所有 HEAD 移动记录（脱险救命）
# reflog 可以找到"丢失"的提交，然后用 reset 或 cherry-pick 恢复
```

### Cherry-pick
```bash
git cherry-pick <commit>        # 将指定提交应用到当前分支
git cherry-pick <A>..<B>        # 将 A 之后到 B 之间的提交应用到当前分支
git cherry-pick --continue      # 解决冲突后继续
git cherry-pick --abort         # 中止 cherry-pick
```

### 二分查找（Bisect）
```bash
git bisect start                # 开始二分查找
git bisect good <commit>        # 标记已知正常版本
git bisect bad <commit>         # 标记已知异常版本
# Git 会自动切换到中间版本，测试后标记：
git bisect good                 # 当前版本正常
git bisect bad                  # 当前版本异常
git bisect reset                # 结束查找，回到原分支
```

### 子模块
```bash
git submodule add <url> <path>  # 添加子模块
git submodule init              # 初始化子模块配置
git submodule update            # 更新子模块到配置版本
git submodule update --remote   # 更新子模块到最新版本
git clone --recurse-submodules  # 克隆仓库并初始化所有子模块
```

### 高级 Diff 与 Log
```bash
git log --all --graph --oneline --decorate  # 完整提交网络图
git log --follow <file>         # 查看文件所有改动（包括重命名后）
git shortlog -sn                # 按提交数排序的贡献者列表
git diff --word-diff            # 单词级别的 diff
git diff <branch1>...<branch2>  # 查看 branch2 有而 branch1 没有的改动
```

### 高级 Merge
```bash
git merge --no-ff <name>        # 禁用快进合并，保留分支历史
git merge --squash <name>       # 将分支所有提交压缩成一个提交再合并
git merge --abort               # 中止合并，回到合并前状态
```

### 清理与优化
```bash
git gc                          # 垃圾回收，优化仓库
git gc --aggressive             # 激进优化（仓库很大时使用）
git prune                       # 删除不可达对象
git fsck                        # 检查仓库完整性
```

### 工作区（Worktree）
```bash
git worktree add <path> <branch>    # 在另一目录检出新分支，无需切换当前工作区
git worktree list                   # 列出所有工作区
git worktree remove <path>          # 移除工作区
```

### 其他实用命令
```bash
git archive -o archive.zip HEAD     # 将当前 HEAD 打包为 zip
git count-objects -vH               # 查看仓库对象统计和体积
git verify-pack -v .git/objects/pack/*.idx | sort -k 3 -n | tail -10  # 查看最大的 10 个对象
```

---

## 常用场景速查

| 场景 | 命令 |
|------|------|
| 丢弃工作区所有改动 | `git restore .` |
| 修改最近一次提交信息 | `git commit --amend` |
| 把多个提交合并成一个 | `git rebase -i HEAD~n` → squash |
| 不小心提交了大文件想撤回 | `git reset --soft HEAD~1`，重新提交 |
| 想切到别的分支但工作区没清 | `git stash`，切完回来 `git stash pop` |
| 合并时冲突了想放弃 | `git merge --abort` |
| 删了分支但后悔了 | `git reflog` 找到 commit hash，`git branch <name> <hash>` |
| 想从远程同步但不要自动合并 | `git fetch` + 手动 merge/rebase |
| 想取消已 push 的提交 | `git revert <commit>` 再推送 |
| 提交错分支了 | `git cherry-pick <commit>` 到正确分支，原分支 `git reset HEAD~1` |
