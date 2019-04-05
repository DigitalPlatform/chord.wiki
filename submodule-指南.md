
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

## 当 submodule 的更新后，如何让引用它的 repo 引用最新版本

https://stackoverflow.com/questions/5828324/update-git-submodule-to-latest-commit-on-origin
```
git submodule foreach git pull origin master
```

## 已有的克隆，本地文件刷新后，DigitalPlatform.Core Project 无法加载的问题

进入 Git Console，执行
```
git submodule init
git submodule update
```

If you have an existing clone, make sure to run git submodule sync to update your local clone with the new locations for the submodules.