Welcome to the notes wiki!
# git notes
1. git和 svn不同，仅仅跟踪文件的变动，不跟踪目录

> [Currently the design of the Git index (staging area) only permits files to be listed, and nobody competent enough to make the change to allow empty directories has cared enough about this situation to remedy it.](https://git.wiki.kernel.org/index.php/Git_FAQ#Can_I_add_empty_directories.3F)

2. Git中的工作区(Working Directory)、暂存区(stage)和历史记录区(history)

> ![Git中的工作区(Working Directory)、暂存区(stage)和历史记录区(history)](https://images2015.cnblogs.com/blog/615450/201701/615450-20170117230845671-1342846017.jpg)

3. [staging area工作原理](https://blog.csdn.net/hughgilbert/article/details/70473348)
> Stage 赋予 Git 更多灵活性。stage 就是这么精彩的玩意，以下看起来比较束手无策的场景，只要理解 stage,用好相应命令，都能轻易解决：
> * 修改了4个文件，在不放弃任何修改的情况下，其中一个文件不想提交，如何操作？（没add : git add 已经add: git reset –soft ）
> * 修改到一半的文件，突然间不需要或者放弃修改了，怎么恢复未修改前文件？ (git checkout)
> * 代码写一半，被打断去做其他功能开发，未完成代码保存？(git stash)
> * 代码写一半，发现忘记切换分支了？(git stash & git checkout)
> * 代码需要回滚了？（git reset）
> * 等等