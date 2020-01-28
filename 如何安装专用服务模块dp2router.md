### 1. 为dp2library打开rest协议

注意dp2installer安装实例时，rest默认地址是 `rest.http://localhost/dp2library/rest/实例名/ `，但router功能要求rest协议末尾地址一定是rest，所以要把地址改为`rest.http://localhost/dp2library/实例名/rest/`。 
操作步骤：在服务器上打开dp2安装实用工具，点击菜单“dp2Library/配置实例",双击打开对应的实例，检查是否配置了rest协议，如果没有配置，占击右侧按钮【...】，打开“协议绑定”页面，选择REST协议。将REST协议修改为rest.http://localhost/dp2library/实例名/rest/。


2. 在dp2capo的dp2router标签页配置dp2library的rest地址	例`rest.http://localhost/dp2library/实例名/rest/`

3. 在dp2router标签页，点击 在dp2library创建dp帐号，ip地址列表中处填绑定的router_ip。这个时候需要输入管理员账号密码，需要图书馆老师们配合输入。
系统会自动给dp帐号设置下面权限：
order,searchreader,getreaderinfo,listbibliodbfroms,listdbfroms,getoperlog,getcalendar,getuser,changeuser,getsystemparameter,setsystemparameter,getres,writeres,managedatabase,getchannelinfo,managechannel

4. 确保capo_***账户的义务里加上webCall:router，这一步也可在创建capo_***帐号时，按提示进行设置。（如果创建capo_***时没有设置webCall:router，可通过dp2内务，登录dp2mserver用户管理，为capo_***的义务加上该值）

5. 在dp2内务，登录时地址输入`rest.http://dp2003.com:8888/capo_***/rest`，输入账号和密码 检查能访问。

6. 绑定服务人员的手机号，在用户界面的绑定字段设置格式为`router_ip:ip地址1|ip地址2|*sms,sms:手机号1|手机号2|*router_ip`
例如`router_ip:58.240.197.146|*sms,sms:13862157150|*router_ip`

7. 前端访问测试
在外网，测试用内务前端通过穿透方式访问服务器是否正常。