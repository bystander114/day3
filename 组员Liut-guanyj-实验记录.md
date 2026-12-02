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

（本次执行的命令与结果见下方“执行记录”）
