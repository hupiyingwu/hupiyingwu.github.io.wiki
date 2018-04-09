BitHive应用程序由HTML网页与MEScript（以下简称MES）。MES是一种能够在矿工节点上运行的脚本语言。
矿工节点会在打开网页前运行MES。如果‘text’为网页中的字符串，那么MES运行结束后就会把“text”替换为计算结果。

插入MES：

<MEScript>

代码

</MEScript>

<HTML>

</HTML>

**MES的用法**

1. 读取BitHive网络中的文件：text=file.read abc.txt,
2. 获取网页源码：text=getURL http://www.abc.com,
3. 执行BitHive指令：api 指令,
4. 网页跳转：shell https://abc.com,
5. 保存coockie至BitHive：Cookie 变量:值,
6. 读取coockie：text=getCookie 变量,

每条语句用英文逗号隔开

建议脚本开发者在网页运行结果中加入copyright 收款地址.
