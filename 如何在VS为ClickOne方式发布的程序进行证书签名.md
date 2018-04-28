在项目的“属性”页，打开“签名”标签页，勾中“为ClickOnce清单”签名，选择经过认证的*.pfx证书文件。
公司申请的是Thawte代码签名证书，有对应的证书文件，如需要请联系数字平台负责人。

下方的时间戳服务器URL填写：`http://timestamp.comodoca.com/rfc3161`。

最后编译生成程序，如果签名不成功，可能是通讯问题，多编译几次。

![clickonce签名](http://dp2003.com/img/vs-clickonce-pfx.png)