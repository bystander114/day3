# 实验3 配置管理 实验记录

- 操作人：Liut-guanyj
- GitHub 用户名：Liut-guanyj
- 仓库地址：https://github.com/bystander114/day3
- 实验日期：2026-12-02
- 配置项：01-需求规格说明书.md、02-概要设计说明书.md、03-测试计划.md、readme.txt

## 任务1 环境搭建

安装 Git for Windows，在 Git Bash 中完成全局配置：

```bash
git --version
# git version 2.55.0.windows.3

git config --global user.name "Liut-guanyj"
git config --global user.email "2826776154@qq.com"
git config --global core.autocrlf true
```

说明：`core.autocrlf true` 用于 Windows 换行符 CRLF 与仓库内 LF 的自动转换，避免多人协作时整文件被标记为修改。通过 `git config --global --list` 验证配置生效。

## 任务2 Git 仓库创建及工作流

本地仓库的修改沿「工作区 → 暂存区 → 本地仓库」三阶段流转：

```bash
mkdir 教学工作量管理系统 && cd 教学工作量管理系统
git init
git status                  # 文件为未跟踪状态（红色）
git add .                   # 提交到暂存区
git status                  # 变为待提交（绿色）
git commit -m "docs: 新增需求规格说明书、概要设计说明书、测试计划"
git log --oneline
```

提交信息统一采用 `类型: 描述` 的规范，常用类型为 `docs`（文档）、`feat`（功能）、`fix`（缺陷）、`merge`（合并）。每次提交只做一件事，便于回溯与回退。

## 任务3 Git 远程仓库

远程仓库用于配置项的集中管理与共享。本地仓库已关联远程 origin：

```bash
git remote -v
# origin  https://github.com/bystander114/day3.git (fetch)
# origin  https://github.com/bystander114/day3.git (push)

git pull --rebase origin main    # 先同步他人提交，避免历史分叉
git push -u origin main          # 首次推送并建立跟踪关系
```

说明：多人向同一分支推送时，若远程已有他人新提交，直接 push 会被拒绝（non-fast-forward）。此时先用 `git pull --rebase` 把本地提交接到远程最新提交之后，再推送，保持提交历史为一条直线。

## 任务4 克隆仓库

在另一目录克隆远程仓库，验证版本历史被完整复制：

```bash
git clone https://github.com/bystander114/day3.git lab3
cd lab3
git log --oneline --graph
git remote -v
```

克隆得到的仓库自带 origin 远程与全部提交历史，可直接在其上继续修改、提交与推送，这是团队协作时获取配置项的标准方式。

## 任务5 标签管理和分支管理

### 5.1 标签管理（基线）

标签用于给配置项某一稳定状态打上不可变的标记，即形成一条基线：

```bash
git tag -a v1.2 -m "配置管理实验基线 v1.2（Liut-guanyj）"
git tag
git push origin v1.2
```

`-a` 表示创建附注标签，会记录打标签人、时间与说明；轻量标签（不带 `-a`）只是一个提交引用，不适合作为基线标识。标签默认不随 `git push` 推送，需显式 `git push origin v1.2` 或 `git push --tags`。

### 5.2 分支管理

新需求在独立分支上开发，验证通过后再合并回 main，避免未完成的修改影响主线：

```bash
git switch -c feature/doc-update      # 从 main 创建并切换到功能分支
# 修改 03-测试计划.md，补充用例6、用例7
git commit -am "docs: 测试计划补充并发填报与汇总一致性用例"
git push -u origin feature/doc-update
```

### 5.3 合并与清理

```bash
git switch main
git merge --no-ff feature/doc-update -m "merge: 合并测试计划更新"
git log --oneline --graph --all
```

`--no-ff` 强制生成合并提交，保留分支曾经存在的痕迹，便于日后追溯该批修改来自哪个分支。合并完成后分支即可删除，Git 只删除分支指针，提交对象仍保留在 main 的历史中：

```bash
git branch -d feature/doc-update
git push origin --delete feature/doc-update
```

### 5.4 执行记录

| 操作 | 结果 |
|---|---|
| 创建标签 v1.2 | 已在 main 上创建附注标签并推送至远程（v1.0、v1.1 已被其他组员占用，故基线顺延为 v1.2） |
| 创建分支 feature/doc-update | 基于 main，补充测试用例6、用例7 后提交 |
| 合并至 main | 使用 `--no-ff` 生成合并提交，历史中可见分支分叉与汇合 |
| 删除分支 | 本地与远程分支指针删除，提交历史完整保留 |

### 5.5 并发修改冲突及解决

实验过程中，同组成员 HWF 向 main 推送了“测试计划补充回归测试策略”，我本地也修改了同一文件 `03-测试计划.md`，推送时被拒绝：

```
! [rejected]  main -> main (fetch first)
hint: Updates were rejected because the remote contains work that you do not have locally.
```

执行 `git pull --rebase origin main` 时，Git 在 `03-测试计划.md` 的末尾产生冲突标记：

```
<<<<<<< HEAD
## 5. 回归测试策略
- 每次合并前对登录、工作量录入、统计三个主流程做冒烟测试
=======
用例6 并发填报：……
>>>>>>> 5bec9f0 (docs: 测试计划补充并发填报与汇总一致性用例)
```

处理方式：不采用“我的覆盖你的”或“你的覆盖我的”，而是**两边内容合并保留**——先保留我补充的用例6、用例7，再接入 HWF 的回归测试策略一节，然后：

```bash
git add 03-测试计划.md
git rebase --continue
git push origin main
```

结论：冲突本身不可怕，危险的是用 `git push -f` 强行覆盖他人提交——那会直接销毁别人的配置项。配置管理要求变更可追溯，所以必须人工合并、把双方的修改都保留下来。


