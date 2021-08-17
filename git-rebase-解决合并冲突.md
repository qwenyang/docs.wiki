当前testb合并到master时冲突了，那么需要解决冲突后在合并到master

状态：当前testb和master都已经在本地了

(1) 更新master到最新状态

 git checkout master

 git pull origin master

(2) 切换到testb 分支

 git checkout testb

(3) 解决冲突

 git rebase master

 开始解决已经冲突的文件

git rebase -continue 继续查看还没有解决冲突的文件

(4) 添加解决冲突的文件

 git add 冲突文件

(5) testb 推送到远程分支

 git push --force 强制推送

(6) 页面上操作 把testb 合并到master