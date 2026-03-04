---
name: git-work-tree
description: 当使用git的gitworktree功能进行项目开发的时候按照这个文档的规范来使用
---

# Git-Work-Tree 使用规范

## Git克隆
我们本地Git Clone的项目统一放在该目录下: `/Users/pengmd/c`, 其中`c`代表code, 是我们统一管理项目的本地目录!

我们按照下面的流程进行Git-Work-Tree项目的Git开发和目录结构准备, 假设我们要克隆的项目是`poco-agent`,他的GitHub地址是: `git@github.com:poco-ai/poco-agent.git`, 我们的Git Clone的流程是:

1. 创建并进入本地项目目录:
```
mkdir -p /Users/pengmd/c/poco-agent/ && cd /Users/pengmd/c/poco-agent/
```

2. 克隆项目

- 如果项目地址已经在剪贴板中, 可以直接使用该通用命令, 我们使用的zsh:
```
git clone --bare $(pbpaste) .git
```

- 如果项目地址不在剪贴板中, 要吧使用下面的命令, 将<repo-url>替换成真正的目录地址:
```
git clone --bare <repo-url> .git
```
在我们的例子项目`poco-agent`中, 该命令替换后是:
```
git clone --bare git@github.com:poco-ai/poco-agent.git .git
```

3. 创建GitWorkTree, 一个分支对应一个GitWorkTree, 例如master分支, 我们创建master目录和工作区
```
git worktree add master
```

4. 最终目录结构
以`poco-agent`这个例子, 他只有一个master分支, 最终我们创建的目录结构是:
```
/Users/pengmd/c/poco-agent/.git/
/Users/pengmd/c/poco-agent/master/
```
