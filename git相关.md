my git hub:

git config --global user.email email

git config --global user.name name


(1).流程：

git pull dev -> git branch dev_fun_name -> begin to devlope -> merge dev_fun_name to local dev -> push local dev to gerrit -> complete review code -> auto push to dev -> git tag -> give tag-name to qa to test


(2).git 命令:

1.clone代码到本地：

$git clone git@github.com:WadeLeng/hello-world.git
 
2.假如本地已经存在了代码，而仓库里有更新，把更改的合并到本地的项目：

$git fetch origin    //获取远程更新

$git merge origin/master //把更新的内容合并到本地分支

git pull

3.提交到本地分支

git commit -a -m "" //submit code to local git rep

-a: add files

-m: add comment

-a 和 -m必须都有


4.push到远程分支

git push <远程主机名> <本地分支名>:<远程分支名>

git push origin develop:develop

5.合并到远程分支

git push newbranch_name master //git 合并分支到远程。

6.查看远程分支

git branch -r

7.checkout远程分支

git checkout -b tzb_20140630_newspace remotes/origin/tzb_20140630_newspace 

8.合并远程分支到本地当前分支

git merge origin/develop

9.合并本地master分支，到本地hepenyuan分支

9.1.git branch hepengyuan

9.2.git merge master

10.创建本地分支

git branch 分支名，例如：git branch branch_abc

11.有review下的push提交

git push origin HEAD:refs/for/dev

12.reset后的操作提交

  git diff

  843  git log

  844  git reset ef93c2d239f98195e6835b427f6fb14ae0e754cd

  845  git diff

  846  git stash

  847  git pull

  848  git stash pop

  849  git commit -a -m "message"

  850  git push origin HEAD:refs/for/dev

13.打tag，进入工程的上一级目录执行

tag -p up_user -n express_bug

14.列出当前工程所有tag

git tag