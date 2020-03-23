穿透功能主要用于部署在没有公网IP服务器上，或者服务器网络不是完全开放的情况（有些单位由于保密性要求，服务器可以从Internet访问外部，但外部无法访问到服务器），让数字平台技术人员可以通过穿透功能访问到用户的服务器，便于了解服务器中的数据情况，便于维护。

穿透访问涉及的几个模块包含：dp2Libray,dp2Capo, dp2MServer,dp2Router,dp2内务前端。dp2内务等前端利用 dp2Router 穿透访问连接到 dp2mserver 的 dp2library 服务器.

***

# 一. 为dp2library打开rest协议

在服务器上打开dp2Installer安装实用工具，点击菜单“dp2Library/配置实例"，双击打开对应的实例，检查是否配置了rest协议，如果没有配置，点击右侧按钮...，打开“协议绑定”页面，选择REST协议。

**注意**：rest默认地址是 `rest.http://localhost/dp2library/rest/实例名/ `，**但router功能要求rest协议末尾地址一定是rest**，所以要把地址改为`rest.http://localhost/dp2library/实例名/rest/`。 

# 二. 在dp2library所在的服务器上，通过chordInstaller安装工具配置dp2capo实例，并配置【dp2Library服务器】和【dp2MServer服务器】 

详细操作参见文档[dp2Capo 安装配置](https://github.com/DigitalPlatform/chord/wiki/dp2Capo-%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE)的“环境准备”、“利用 chordInstaller 安装 dp2Capo 模块”、“配置 dp2library 服务器参数”、“配置 dp2mserver 服务器参数”相关章节。

在【一个实例】对话框，设置好【实例名】和【实例目录】后（实例名可以根据需要自定义，目录不可更改），

## 1.配置【dp2Library服务器】相关参数

【dp2Library服务器】需要配置【capo代理账户】、【消息队列】、【dp2Router】三个属性页的参数。

### 1.1【capo 代理账户】属性页参数设置

dp2library 服务器的 URL：可以利用部署dp2Lirary服务器的dp2Installer 模块中的相关功能查看获得；一般情况下chordinstaller和dp2installer部署在同一台服务器电脑上，这是选择使用net.pipe协议速度会更快一些。

代理账户的用户名和密码：所谓代理账户，就是当 dp2capo 要针对上述 dp2library 服务器做某些管理操作的时候所需要的账户。这个账户应该在 dp2library 服务器中已经存在，或者在当前安装界面上临时创建，系统默认的用户名为capo。

用户可以通过点击“检测”按钮来检测这个代理账户是否存在，如果该账户不存在，可以点击“创建”按钮来创建，也可以通过“重设密码”来修改密码。

【消息队列】（要验证技术员手机号码是否需要设置该项待确认）
直接点击【消息队列路径】文本框右侧的【获得】按钮即可。消息队列设

### 1.2【dp2router】属性页参数设置

【用于 dp2Router 的，dp2library 服务器 URL】：这是一个 URL 列表，可以填写多行内容，每行一个 URL。   
例如`rest.http://localhost/dp2library/demo/rest/`

**注:**由于 dp2Router 仅支持 Restful 和 basic.http 协议，所以需要在这里配置 dp2Capo 所连接的 Restful 和 basic.http 类型的协议 URL，这两种 URL 可以在 dp2Installer 里面查到。这里配置的多行 URL 都应该是同一个 dp2library 服务器(也是前面 dp2library 服务器参数指向的同一个服务器)的 URL，它们之间只是协议类型不同。   

【在 dp2library 上创建 dp 账户】：dp2Router 穿透访问的时候，是用 dp2library 服务器中一个名为 dp 的专用账户进行的，目的是为了让用户单位可以控制和审计这些访问行文。需要创建这个账户。这个按钮可以在相关 dp2library 服务器中快速创建这个账户。

点击【在dp2library上创建dp账户...】按钮，输入服务器地址，输入管理员帐户和密码（需要图书馆老师们配合输入）。然后弹出出“创建dp账户”页面    
用户名：dp    
密码：输入特定密码(咨询数字平台管理员)    
ip地址：IP地址列表(每行一个)：这里填出绑定的ip地址，即输入后面希望通过dp2router访问的前端电脑出口ip地址。也可以输入星号，表示支持所有前端通过穿透地址登录。

系统会自动给dp帐号设置下面权限：
`order,searchreader,getreaderinfo,listbibliodbfroms,listdbfroms,getoperlog,getcalendar,getuser,changeuser,getsystemparameter,setsystemparameter,getres,writeres,managedatabase,getchannelinfo,managechannel`

配置完毕点击下方【确定】按钮，再次点击下方【确定】按钮，返回实例管理页面。

## 2.配置【dp2MServer服务器】相关参数

【dp2MServer服务器】需要配置的有dp2MServer地址和capo_XXX帐户，并且需包含webCall:router

在【一个实例】里点击【dp2MServer服务器】 右侧的【...】按钮，打开dp2mserver的参数配置。
   
1）dp2MServer服务器URL：填写`http://dp2003.com:8083/dp2MServer`     
2）创建capo_XXX帐户   
用户名：填写一个新的账户名，格式为：capo_xxx （这个用户名会是穿透登录地址的一部分）         
密码和再次输入密码：输入该capo_XXX帐户的密码。     
3）点击【创建】按钮，弹出“确认身份”页面，此时输入的dp2mserver服务器地址，管理员用户名和密码（管理员帐户信息请咨询数字平台服务人员）。然后点击【确定】按钮，弹出“请指定图书馆名”，输入 图书馆名称，点确定。最后弹出提示框【是否允许webCall（通过dp2Router访问dp2Library）？】，选择【是】，这步骤是确保capo_***账户的义务里加上webCall:router。


如果前期已经配置好了dp2MServer地址和capo_XXX帐户，需要在内务的固定面板“分享”界面，登录dp2mserver用户管理（需先在“消息/参数配置的'属性'页配置好dp2mserver服务器url为`http://dp2003.com:8083/dp2MServer`，超级管理员帐号和密码请联系数字平台服务人员”），为capo_***的义务加上webCall:router这个配置。

# 三. 为帐号绑定router_ip或员工的手机号
在用户界面的绑定字段设置格式为`router_ip:ip地址1|ip地址2|*sms,sms:手机号1|手机号2|*router_ip`
例如`router_ip:58.240.197.146|*sms,sms:13862157150|*router_ip`

router_ip是前端电脑的出口ip地址，设置好IP之后，这个IP的前端电脑可以直接穿透登录服务器。
如果前端电脑的ip地址不固定，可以使用绑定手机号，登录时通过手机号接收短信验证码，输入验证码登录。   
router_ip或手机号是或的方式，配置其一就可以。

**注：也可以将router_ip的值设为星号（即`router_ip:*`)，则支持所有前端通过穿透地址登录服务器。**

### 四. 在前端内务测试通过穿透方式登录dp2library服务器
在dp2内务，登录时地址输入`rest.http://dp2003.com:8888/capo_***/rest`，输入dp账号和密码 检查是否能访问。
参考[如何通过穿透方式访问dp2服务器](https://github.com/DigitalPlatform/chord/issues/238)



***
参考 https://github.com/DigitalPlatform/chord/issues/223