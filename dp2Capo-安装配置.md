dp2Capo 模块是一个用于桥接 dp2library 和外部系统的模块。它具有以下功能：

* 提供 Z39.50 服务功能，让 dp2library 中的数据能通过 Z39.50 协议发布，提供给各种 Z39.50 前端检索；

* 和 dp2MServer 点对点服务器连接，让 dp2library 服务器加入“我爱图书馆”微信公众号分布式网络，和共享检索网络。

# dp2Capo 安装配置

利用 chordInstaller (chord安装实用工具)可以在一台服务器机器上安装 dp2Capo 模块。

chordInstaller 的安装包下载地址为：

[http://dp2003.com/chordinstaller/v1/publish.htm](http://dp2003.com/chordinstaller/v1/publish.htm)


启动 chordInstaller 时，如果以前用它安装过 dp2Capo 模块，它会检查 dp2Capo 模块是否有更新，有更新会提示，按照提示操作即可。

chordInstaller 的 'dp2Capo' 菜单里面的命令，是用于安装和维护 dp2Capo 模块的命令。

## 安装

用 chordInstaller 的菜单“dp2Capo/安装 dp2Capo”命令，可以安装 dp2Capo 模块。在复制完必要的程序文件以后，它会弹出一个实例管理对话框，我们需要在里面创建一个或多个实例。每个实例负责和一个特定的 dp2library 和 dp2mserver 服务器连接。

在创建实例的对话框里面，我们需要依次配置如下参数：

* 实例名。每个实例需要有一个唯一的名字。可以沿用安装程序提供的默认名字，也可以修改为更合适的名字。

* 实例目录。每个实例的配置信息存储在 dp2capo 数据目录下的一个专门的子目录中。这个目录名目前是安装程序自动确定的，界面上无法直接修改。

* dp2library 服务器。配置 dp2capo 所连接的 dp2library 服务器参数。这个 dp2library 模块要先于 dp2capo 安装好。点配置界面这里右边的“...”按钮，可以进行具体配置。在稍后介绍。

* dp2mserver 服务器。配置 dp2capo 所连接的 dp2mserver 服务器参数。这个 dp2mserver 服务器一般是位于 dp2003.com 这台公共服务器上，由数字平台提供维护，安装 dp2capo 的时候需要和数字平台的维护工程师取得联系，从维护工程师那里获得可用的 dp2mserver 账户和相关信息。点配置界面这里右边的“...”按钮，可以进行具体配置，在稍后介绍。

* Z39.50 服务。配置 dp2capo 本实例的 Z39.50 服务参数。点配置界面这里右边的“...”按钮，可以进行具体配置，在稍后介绍。

上面的一些配置参数之间有互相连带的关系。如果要连接 dp2mserver，那么 dp2library 服务器参数和 dp2mserver 服务器参数都必须配置。如果要启用 Z39.50 服务，则 dp2library 服务器参数和 Z39.50 服务参数需要配置，但 dp2mserver 服务器参数不用配置。

