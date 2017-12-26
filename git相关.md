my git hub:

git config --global user.email email

git config --global user.name name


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

11.亚创push提交

git push origin HEAD:refs/for/dev