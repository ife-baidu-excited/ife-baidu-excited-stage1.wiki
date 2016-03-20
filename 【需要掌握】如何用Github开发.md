## 流程

你需要 fork 一份 upstream（`ife-baidu-excited/ife-baidu-exceted-stage1`），然后在自己的 fork（`yourname/ife-baidu-exceted-stage1`）上开发，开发完毕后通过 Pull Request 向 upstream 提交代码。

1. fork（参见： [how to fork a repo]( https://help.github.com/articles/fork-a-repo  )）  

2. Clone（请使用Github for Windows）:  

3. Fetch 保持和上游的同步（参见： [Syncing a fork]( https://help.github.com/articles/syncing-a-fork/  )）

4. Branch ： 也许你想开一个分支
>
 git branch issue007  
 git checkout issue007  

5. Commit （请使用Github for Windows）
>
尽量多的commit：做好一个修改，可以跑了马上先commit ；改不出来可以先commit，然后回滚（revert），排除bug之后也许可以再滚回来（revert revert）

6. Fetch Again 再次检查和上游的同步，如果有冲突，你需要手动修改，可以 google 一下 merge conflict，很烦。
>
所以：1、写代码之前最好先 fetch 一下，2、最好不要修改别人负责的文件，3、做小的 pull，使开发周期小而频繁。

7. Pull Request 
打开 https://github.com/yourname/ife-baidu-exceted-stage1 ，提交一个Pull Request

## 注意

所有冲突在自己的 repo 和分支上解决，然后通过 Pull Request 提交回 upstream ，不要搞的很烦。

尽可能把改动切成小块，零散地提交回 upstream，可以大大减少冲突和合并所带来的成本。

## Git 教程

Github 开发流程： http://blog.csdn.net/five3/article/details/9307041

Try Git： http://try.github.com/

图解 Git： http://marklodato.github.io/visual-git-guide/index-zh-cn.html

[推荐] 一堆实用技巧，让你爱上命令行： http://blog.jobbole.com/25808/  

## 工具

Github 官方客户端：Windows 和 Mac 平台都有，上手很简单。 https://desktop.github.com/

命令行：有一些操作无法通过客户端，可以用客户端配套的shell来做，需要了解一下。

IDE： Git 集成。

>
感谢 https://github.com/zpbx 给我的启发和文档架构