### 1. 为dp2library打开rest协议

在服务器上打开dp2Installer安装实用工具，点击菜单“dp2Library/配置实例"，双击打开对应的实例，检查是否配置了rest协议，如果没有配置，点击右侧按钮...，打开“协议绑定”页面，选择REST协议。

**注意**：rest默认地址是 `rest.http://localhost/dp2library/rest/实例名/ `，**但router功能要求rest协议末尾地址一定是rest**，所以要把地址改为`rest.http://localhost/dp2library/实例名/rest/`。 

### 2. 配置dp2MServer地址和capo_XXX帐户，并且义务需包含webCall:router
在chordInstaller里打开dp2mserver的参数配置。

如果尚未配置dp2mserver服务器和capo_xxx帐号，按下面说明配置：   
1）dp2MServer服务器URL：填写`http://dp2003.com:8083/dp2MServer`     
2）创建capo_XXX帐户   
用户名：填写一个新的账户名，格式为：capo_xxx （这个用户名会是穿透登录地址的一部分）         
密码和再次输入密码：输入该capo_XXX帐户的密码。     
3）点击【创建】按钮，弹出“确认身份”页面，此时输入的dp2mserver服务器地址，管理员用户名和密码（管理员帐户信息请咨询数字平台服务人员）。然后点击【确定】按钮，弹出“请指定图书馆名”，输入 图书馆名称，点确定。最后弹出提示框【是否允许webCall（通过dp2Router访问dp2Library）？】，选择【是】，这步骤是确保capo_***账户的义务里加上webCall:router。


如果前期已经配置好了dp2MServer地址和capo_XXX帐户，需要在内务的固定面板“分享”界面，登录dp2mserver用户管理（需先在“消息/参数配置的'属性'页配置好dp2mserver服务器url为`http://dp2003.com:8083/dp2MServer`，超级管理员帐号和密码请联系数字平台服务人员”），为capo_***的义务加上webCall:router这个配置。

### 3. 设置dp2router参数

在服务器上打开ChordInstaller安装实用工具，点击菜单“dp2Capo-配置实例”，双击打开对应实例。
点击 dp2Library服务器 右侧按钮...，打开"设置针对dp2Library的参数"页面，在dp2Router属性页进行如下配置：   

**用于 dp2Router 的，dp2library 服务器 URL**：这是一个 URL 列表，可以填写多行内容，每行一个 URL。   
例如`rest.http://localhost/dp2library/demo/rest/`

注:当内务等前端利用 dp2Router 穿透访问连接到 dp2mserver 的 dp2library 服务器的时候，由于 dp2Router 仅支持 Restful 和 basic.http 协议，所以需要在这里配置 dp2Capo 所连接的 Restful 和 basic.http 类型的协议 URL，这两种 URL 可以在 dp2Installer 里面查到。这里配置的多行 URL 都应该是同一个 dp2library 服务器(也是前面 dp2library 服务器参数指向的同一个服务器)的 URL，它们之间只是协议类型不同。   


**在 dp2library 上创建 dp 账户** 按钮：dp2Router 穿透访问的时候，是用 dp2library 服务器中一个名为 dp 的专用账户进行的，目的是为了让用户单位可以控制和审计这些访问行文。需要创建这个账户。这个按钮可以在相关 dp2library 服务器中快速创建这个账户。

点击按钮【在dp2library上创建dp账户...】    
输入服务器地址，输入管理员帐户和密码（需要图书馆老师们配合输入）。然后弹出出“创建dp账户”页面    
用户名：dp    
密码：输入特定密码(咨询数字平台管理员)    
ip地址：IP地址列表(每行一个)：这里填出绑定的ip地址，即输入后面希望通过dp2router访问的前端电脑出口ip地址。也可以输入星号，表示支持所有前端通过穿透地址登录。


系统会自动给dp帐号设置下面权限：
`order,searchreader,getreaderinfo,listbibliodbfroms,listdbfroms,getoperlog,getcalendar,getuser,changeuser,getsystemparameter,setsystemparameter,getres,writeres,managedatabase,getchannelinfo,managechannel`

配置完毕点击下方【确定】按钮，再次点击下方【确定】按钮，返回实例管理页面。

### 4. 为帐号绑定router_ip或员工的手机号
在用户界面的绑定字段设置格式为`router_ip:ip地址1|ip地址2|*sms,sms:手机号1|手机号2|*router_ip`
例如`router_ip:58.240.197.146|*sms,sms:13862157150|*router_ip`

router_ip是前端电脑的出口ip地址，设置好IP之后，这个IP的前端电脑可以直接穿透登录服务器。
如果前端电脑的ip地址不固定，可以使用绑定手机号，登录时通过手机号接收短信验证码，输入验证码登录。   
router_ip或手机号是或的方式，配置其一就可以。

**注：也可以将router_ip的值设为星号（即`router_ip:*`)，则支持所有前端通过穿透地址登录服务器。**


### 5. 在前端内务测试通过穿透方式登录dp2library服务器
在dp2内务，登录时地址输入`rest.http://dp2003.com:8888/capo_***/rest`，输入dp账号和密码 检查是否能访问。
参考[如何通过穿透方式访问dp2服务器](https://github.com/DigitalPlatform/chord/issues/238)



***
参考 https://github.com/DigitalPlatform/chord/issues/223