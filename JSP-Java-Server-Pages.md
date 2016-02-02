# JSP简介
JSP 的作用是在HTML中内嵌JSP代码；
JSP程序由JSP Engine先把它转为Servlet代码(.java)，再接着将它编译为.class文件载入执行；
这些文件保存在服务器端的.\work\Catalina\localhost\test\org\apache\jsp目录下面   
   
所以JSP 本质上是Servlet；
只用当客户端第一次请求JSP是，才需要将其转换，编译；    

***
   
# JSP 语法   
##  JSP Declaration   
基本语法 ： <%! %>
说明： 在此声明的变量 ，方法对应于成员变量和方法；都会被保留成唯一的一份知道JSP程序停止执行；   
```html
<html>
	<head>
		<title> JSP Declaration</title>	
	</head>	
	<body>
		<%! 
				int accessCount_memberVal = 0;
				void m() {}
		%>	
		
		<%
				int accessCount_localVal = 0;
				//void m() {}
		%>
		
		<br>accessCount_memberVal :
		<%= 
				accessCount_memberVal++
		%>
		<br>accessCount_localVal :
		<%=
				accessCount_localVal++
		%>
		
	</body>

</html>
```