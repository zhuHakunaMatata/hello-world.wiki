# JSP简介
JSP 的作用是在HTML中内嵌JSP代码；
JSP程序由JSP Engine先把它转为Servlet代码(.java)，再接着将它编译为.class文件载入执行；
这些文件保存在服务器端的.\work\Catalina\localhost\test\org\apache\jsp目录下面   
   
所以JSP 本质上是Servlet；
只用当客户端第一次请求JSP是，才需要将其转换，编译；