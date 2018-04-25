# 一.安装Node环境
GitBook 是一个基于 Node 开发的命令行工具，所以需要先安装nodejs，以便能够使用 npm 来安装 gitbook。
## 1.下载安装包
从官网 https://nodejs.org/#download 下载Node.js安装包
下载完成，是一个msi文件。
## 2.安装
* 运行node-v8.11.1-x64.msi，按步骤next，直到安装完成。
* 完装完成后，在开始菜单有Node.js这个应用。
* 可以运行uninstall node.js卸载Node。
## 3.测试nodejs是否安装成功
这里用三种方式测试node环境，选其一就可以。
* 在命令行运行node -v

* 在命令行运行js语句

`输入命令：node`
`再输入：console.log("Hello,World!");`

* 写js文件，通过node搭建一个网页
在磁盘下建立一个app文件夹，app文件夹里面写一个test.js。
 
test.js代码如下：
`var http = require("http");`
`http.createServer(function(req, res) {`
  `res.writeHead( 200 , {"Content-Type":"text/html"});`
  `res.write("<h1>Node.js</h1>");`
  `res.write("<p>Hello World</p>");`
`}).listen(3000);`
`console.log("HTTP server is listening at port 3000.");`
再从命令行进入app的文件夹，在命令窗口执行【node test.js】

这样就可以在网页上访问你的js了。访问网址http://127.0.0.1:3000。如果你正常访问了，那么就安装成功了。
 

