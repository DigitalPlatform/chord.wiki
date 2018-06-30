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

## 配置 dp2library 服务器参数

进入 dp2library 服务器参数配置对话框。需要顺次填写下列参数：

### “capo 代理账户”属性页

* dp2library 服务器 URL。这里需要输入一个 dp2library 服务器，或者单机版/小型版 dp2libraryxe 服务器的 URL。如果不知道 dp2library 服务器的 URL 是什么，可以利用 dp2Installer 模块中的相关功能查看获得；如果不知道 dp2libraryxe 的 URL 是什么，可以从 dp2library 菜单命令“帮助/设置监听 URL”中查看获得，注意这是一个分号间隔若干 URL 的字符串，只需要取其中一个 URL 即可。

* 代理账户的用户名和密码。所谓代理账户，就是当 dp2capo 要针对上述 dp2library 服务器做某些管理操作的时候所需要的账户。这个账户应该在 dp2library 服务器中已经存在，或者在当前安装界面上临时创建。(Z39.50 服务功能一般不会用到这个账户，不过 Z39.50 服务安装的阶段可能会用到这个账户名)

可以用检测按钮来检测这个代理账户是否存在，密码是否正确。

### “消息队列”属性页

这个属性页的参数，只在打算配置 dp2mserver 服务器参数的情况下需要配置。如果 dp2capo 仅仅需要启用 Z39.50 服务而不打算连接 dp2mserver，这个属性页的参数不需要配置。

* 消息队列路径。一般是直接点“获得”按钮，自动从刚才配置的 dp2library 服务器获得这个消息队列路径。有可能会弹出一个对话框要求输入 dp2library 服务器的管理员账户，一个较高权限的账户名和密码，使得安装程序可以获得这个消息队列路径，按提示操作即可。

### “微信”属性页

* “为工作人员添加微信公众号权限”按钮。这个按钮的作用是，给 dp2library 的工作人员账户添加在微信公众号“我爱图书馆”中进行管理所需的一系列 dp2library 权限。如果不打算连接到 dp2mserver，则不必要使用这个功能。

### “dp2Router”属性页

* “用于 dp2Router 的，dp2library 服务器 URL”。这是一个 URL 列表，可以填写多行内容，每行一个 URL。当内务等前端利用 dp2Router 穿透访问连接到 dp2mserver 的 dp2library 服务器的时候，由于 dp2Router 仅支持 Restful 和 basic.http 协议，所以需要在这里配置 dp2Capo 所连接的 Restful 和 basic.http 类型的协议 URL，这两种 URL 可以在 dp2Installer 里面查到。这里配置的多行 URL 都应该是同一个 dp2library 服务器(也是前面 dp2library 服务器参数指向的同一个服务器)的 URL，它们之间只是协议类型不同。

* “在 dp2library 上创建 dp 账户”按钮。dp2Router 穿透访问的时候，是用 dp2library 服务器中一个名为 dp 的专用账户进行的，目的是为了让用户单位可以控制和审计这些访问行文。需要创建这个账户。这个按钮可以在相关 dp2library 服务器中快速创建这个账户。