
chord 和 dp2 共享一套函数库，函数库采用 submodule 方式存储。

## 如何为一个 repo 加入 submodule

可参考：
https://chrisjean.com/git-submodules-adding-using-removing-and-updating/

https://segmentfault.com/a/1190000003076028

最后在 VS2017 里面，给应用程序的 .sln 添加来自 submodule 的 .proj。然后将更新 commit 和 push 到应用程序的 repo 即可。

以 TestGitHub 引用 TestLibrary1 为例。

1) 先修改 TestLibrary1 中的文件，然后 commit 和 push 修改。
2) 在 TestGitHub 中如下操作 Git:
```
PS C:\test\TestGitHub>
git submodule add --force https://github.com/DigitalPlatform/TestLibrary1.git TestLibrary1
git submodule init
git submodule update
git commit -a -m 'update submodule to new version'
git push
```

*（注：Git CMD工具针对message需要半角双引号括起来，GitHub公司的Git Shell可以使用单引号。）*


## 当 submodule 的更新后，如何让引用它的 repo 引用最新版本

https://stackoverflow.com/questions/5828324/update-git-submodule-to-latest-commit-on-origin
```
PS C:\dp2> cd dp-library
PS C:\dp2\dp-library> git checkout master
Already on 'master'
Your branch is up to date with 'origin/master'.
PS C:\dp2\dp-library> git pull
remote: Enumerating objects: 7, done.
remote: Counting objects: 100% (7/7), done.
remote: Compressing objects: 100% (1/1), done.
remote: Total 4 (delta 3), reused 4 (delta 3), pack-reused 0
Unpacking objects: 100% (4/4), done.
From https://github.com/DigitalPlatform/dp-library
   7223dde..25f5174  master     -> origin/master
Updating 7223dde..25f5174
Fast-forward
 DigitalPlatform.Core/ByteArray.cs | 338 +++++++++++++++++++++++++++++++++++++-
 1 file changed, 337 insertions(+), 1 deletion(-)
PS C:\dp2\dp-library> cd ..
PS C:\dp2> git commit -am "update submodule"
[dev e46146c1] update submodule
 1 file changed, 1 insertion(+), 1 deletion(-)
PS C:\dp2> git push
Counting objects: 2, done.
Delta compression using up to 8 threads.
Compressing objects: 100% (2/2), done.
Writing objects: 100% (2/2), 244 bytes | 244.00 KiB/s, done.
Total 2 (delta 1), reused 0 (delta 0)
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
To https://github.com/DigitalPlatform/dp2.git
   92cce5f2..e46146c1  dev -> dev
PS C:\dp2>
```

***
下面再以dp3仓库引用dp-library为例，介绍同步公共库的git命令。

C:\0-d\code\dp3>**cd dp-library**

C:\0-d\code\dp3\dp-library>**git checkout master**
```
Previous HEAD position was 9d34b8e... 添加 DigitalPlatform.LibraryRestClient 函数库
Switched to branch 'master'
Your branch is up-to-date with 'origin/master'.
```

由于看到上面返回的内容不是直接是`Already on 'master'`，所以又执行了一下`git checkout master`
C:\0-d\code\dp3\dp-library>**git checkout master**
```
Already on 'master'
Your branch is up-to-date with 'origin/master'.
```

C:\0-d\code\dp3\dp-library>**git pull**

如果是刚克隆后的dp3代码，但dp3引用的dp-library是代码，拉取时显示如下
```
Already up-to-date.
```

如果公共repo修改后，本地dp3拉取dp-library，显示如下
```
remote: Enumerating objects: 6, done.
remote: Counting objects: 100% (6/6), done.
remote: Compressing objects: 100% (6/6), done.
remote: Total 6 (delta 0), reused 1 (delta 0), pack-reused 0
Unpacking objects: 100% (6/6), done.
From https://github.com/DigitalPlatform/dp-library
   e422378..d248f71  master     -> origin/master
Updating e422378..d248f71
Fast-forward
 DigitalPlatform.LibraryRestClient/RestChannel.cs | 24 ++++++++++++++++++++++++
 1 file changed, 24 insertions(+)
```
C:\0-d\code\dp3\dp-library>**cd..**

C:\0-d\code\dp3>**git commit -am "update submodule"**
```
[master e28fc69] update submodule
 1 file changed, 1 insertion(+), 1 deletion(-)
```
C:\0-d\code\dp3>**git push**
```
fatal: HttpRequestException encountered.
   发送请求时出错。
Username for 'https://github.com': renyh@dp2003.com
Password for 'https://renyh@dp2003.com@github.com':
Counting objects: 2, done.
Delta compression using up to 8 threads.
Compressing objects: 100% (2/2), done.
Writing objects: 100% (2/2), 268 bytes | 268.00 KiB/s, done.
Total 2 (delta 1), reused 0 (delta 0)
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
To https://github.com/DigitalPlatform/dp3.git
   df20913..e28fc69  master -> master
```
C:\0-d\code\dp3>

***

特别注意，如果要修改公共repo(如 dp-library） 代码，需要单独把公共repo克隆到本地，然后修改代码，然后提交 PR。就是说公共repo和 引用它的仓库（如dp2 repo） 没有任何关系，公共库是个独立的 repo。

公共repo修改后，引用这个公共 repo的目标仓库 要再 pull下来公共repo的 最新代码。而不能反过来，这也是 submodule 方式特别麻烦的地方，一定要小心。

不能在自己的 repo 里面直接修改公共repo的修改代码。如上所说的要在独立克隆的公共repo dp-library 中做修改。如果修改了自己 repo 里面复制过来的 dp-library 代码，可能后面你pull 拉取刷新的时候会遇到麻烦。

如果在引用公共库的repo中修改了公共库的文件，在同步公共库的时候会提示有修改（如下提示），同步很麻烦。那么这个时候需要先重新克隆整个项目代码，再用上面git命令同步公共库。
```
C:\0-d\code\dp3\dp-library>git checkout master
Already on 'master'
M       DigitalPlatform.LibraryRestClient/RestChannel.cs
Your branch is up-to-date with 'origin/master'.
```

## 已有的克隆，本地文件刷新后，DigitalPlatform.Core Project 无法加载的问题

进入 Git Console，执行
```
git submodule init
git submodule update
```

If you have an existing clone, make sure to run git submodule sync to update your local clone with the new locations for the submodules.

## 参考文献：

https://stackoverflow.com/questions/5828324/update-git-submodule-to-latest-commit-on-origin

https://stackoverflow.com/questions/1777854/how-can-i-specify-a-branch-tag-when-adding-a-git-submodule