# git分支操作

请在本地项目根目录下进行：

* 分支查看

> git branch --list

其中绿色的是当前分支

* 创建新分支

> git checkout -b [branch_name]

* 删除分支

> git branch -D [branch_name]

* 切换当前本地分支

> git checkout [branch_name]

* 拉取远程主分支(请在main分支下进行)

> git pull --prune

* 拉取远程其他分支并在本地创建对应的新分支

> git checkout -f [remote_branch_name]

# git工作流

在开发之前，请先**将远程main分支pull到本地！**

在进行新的修改之前，请**建立新分支！**

## 工作流

> 进行新分支的创建，并在新分支上进行修改。

> git add [进行过修改的文件]

请将所有需要提交的文件使用git add添加到本地暂存区。

> git commit -m "[commit_name]"

如果远程已经存在将要提交的commit所在的分支，请使用：

> git push origin [branch_name]

否则，请使用：

> git push -u origin [branch_name]

然后请在github.com上查看pr并填写相关信息，申请合并。


