---
title: Git Bundle：没有网络时也能安全传输与备份仓库
date: 2026-12-12 03:02:44
tags:
  - Git
  - 版本控制
  - 备份
categories:
  - 工程实践
---

![离线传输 Git 仓库](/images/git-bundle-offline-transfer/cover.jpeg)

有些构建机位于隔离网络，现场设备只能通过 U 盘交换文件，或者临时网络不允许访问远端 Git 服务。此时可以把仓库打包成一个可验证的 bundle 文件，在另一台机器上继续 fetch、查看历史和合并分支。它保留 Git 对象和引用关系，比复制工作目录更适合传输与备份。

<!-- more -->

## Bundle 解决了什么问题

普通压缩包只包含当前目录里的文件，`.git` 被遗漏后就失去了提交历史。直接复制整个 `.git` 又容易带上无关的缓存和临时引用。`git bundle` 按提交可达性收集对象，并把指定引用写入文件，接收方可以像访问一个只读远端一样使用它。


## 创建完整 bundle

最简单的完整备份包含所有本地引用：

```bash
git bundle create repo.bundle --all

git bundle verify repo.bundle
```

`verify` 会检查文件格式、对象完整性以及 bundle 声明的前置条件。创建前可以用 `git show-ref` 查看是否有意外的临时分支被包含。若只想发布主分支，明确写出引用更容易审查：

```bash
git bundle create release.bundle main v2.4.0
```

接收方可列出引用并克隆：

```bash
git bundle list-heads release.bundle
git clone release.bundle checkout
```

也可以将它加入已有仓库作为临时远端：

```bash
git remote add offline ../release.bundle
git fetch offline main
```

![创建 Bundle 的提交对象](/images/git-bundle-offline-transfer/create.jpeg)

## 用增量 bundle 减少传输量

完整 bundle 适合第一次交付，后续更新可以只传输新提交。关键是让接收方提供一个已知基线，例如上一次交付的提交哈希：

```bash
git bundle create update.bundle base..main
git bundle verify update.bundle
```

`base..main` 表示只打包基线之后的新提交；接收方必须已有 `base` 对象。

接收方先执行 `sha256sum -c SHA256SUMS`，再运行 `git bundle verify`。

## 恢复、审计与轮换

收到 bundle 后，先在临时目录恢复：

```bash
mkdir review && cd review
git clone ../repo.bundle .
git log --oneline --decorate -20
git fsck --full
```

![校验并恢复 Bundle](/images/git-bundle-offline-transfer/verify-restore.jpeg)

## 常见误区清单

- 未提交文件不会进入 bundle，传输前检查 `git status`。
- 增量基线要记录准确哈希：`git rev-parse main`。
- `--all` 可能包含敏感分支，发布时显式指定引用。


当网络不可用时，Bundle 把“复制目录”变成一套可验证的 Git 交付流程：先定义引用范围，再记录基线，最后在隔离环境恢复检查。配合清单和定期演练，它既能应急传输，也能成为离线备份的一环。
