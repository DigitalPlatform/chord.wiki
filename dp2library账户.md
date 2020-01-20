点对点API调用的时候，需要为请求数据结构中的LoginInfo成员设置适当的dp2library账户信息，以便dp2Capo能以适当的dp2library账户针对dp2library进行业务操作。例如，要求使用读者身份进行操作，那么dp2library的操作日志中将会记载下读者证条码号作为操作者。


下面是LoginInfo的结构：
```
    public class LoginInfo
    {
        public string UserName { get; set; }    // 用户名。指 dp2library 的用户名
        public string UserType { get; set; }    // 用户类型。patron 表示读者，其他表示工作人员
        public string Password { get; set; }    // 密码。如果为 null，表示用代理方式登录
        public string Style { get; set; }       // 登录方式
```
可按下列几种方式提供登录信息：   
1) 默认管理账户。dp2Capo在安装的时候，会创建一个管理用的dp2library账户，一般账户名为capo。如果要直接使用这个账户进行操作，保持UserName和UserType均为空即可，Password保持为null。   
2) 工作人员账户。UserName中设置工作人员dp2library账户名，UserType保持为空，Password保持为null。注意此时dp2capo会使用代理方式登录dp2library，UserName中的账户名是被代理账户名。   
3) 读者身份。UserName中设置读者的证条码号，UserType设置为”patron”，Password保持为null。注意此时dp2capo会使用代理方式登录dp2library，UserName中的账户名是被代理账户名。   
4) 工作人员账户，使用密码。UserName中设置工作人员dp2library账户名，UserType保持为空，Password中设置工作人员dp2library账户的密码。这种方式下，dp2capo才是真正用UserName中的账户名来直接登录、不使用代理登录方式。   
5) 读者身份，使用密码。UserName中设置读者的证条码号，UserType设置为”patron”，Password中设置读者的密码。这种方式下，dp2capo才是真正用UserName中的账户名来直接登录、不使用代理登录方式。   

其中前三种都是不需要提供密码的方式。   
最好使用LoginInfo类的构造函数来初始化它。若Password和Style成员不使用，保持为空即可。   
