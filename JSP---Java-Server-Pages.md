# JSP简介
JSP 的作用是在HTML中内嵌JSP代码；
JSP程序由JSP Engine先把它转为Servlet代码(.java)，再接着将它编译为.class文件载入执行；
这些文件保存在服务器端的.\work\Catalina\localhost\test\org\apache\jsp目录下面   
   
所以JSP 本质上是Servlet；
只用当客户端第一次请求JSP是，才需要将其转换，编译；    

***
   
# JSP 语法   
## JSP Comment
```html
<!--
html comment: client can see this
-->
<%--
JSP comment 1: client can't see it, bcs JSP Engine ignore this when convert  JSp to JAVA Servlet
--%>
<%
// JSP comment 2
/* 
 JSP comment 3
*/
%>
```
##  JSP Declaration   
基本语法 ： <%! %>
说明： 在此声明的变量 ，方法对应于成员变量和方法；都会被保留成唯一的一份直到JSP程序停止执行；   
```html
<html>
	<head>
		<title> JSP Declaration</title>	
	</head>	
	<body>
		<%! 
		    //为_JSP_Servlet_的成员变量和成员方法
                    int accessCount_memberVal = 0;
	            void m() {}
		%>	
		
		<%
		    //为_JSP_Servlet_中 do_get(...)方法的局部变量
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
## JSP Scriptlet   
语法 ：<%  java code  %>   
   
## JSP 表达式   
语法： <%= .... %>   
说明：=后面必须是字符串变量或者可以转为字符串的表达式，   
不需要以;结束，
只有一行。   
 
## JSP Directive 编译指令   
在编译期间执行的命令   
格式：   <%@Directive 属性=“属性值”%>   
常见的Directive : page , include , taglib   
### page     
指明与JSP Container的沟通方式   
 
```html
	<%@page language="scirpt language"|
		extends="classname"|
		import="import list"|
		buffer="none|kb size"|
		session="true|false"|是否使用session，默认true
		autoFlush="true|false"|缓冲buffer是否自动清除，默认true
		isThreadSafe="true|false"|
		info="infoText"|
		errorPage="true|false"|
		isErrorPage="true|false"|
		contentType="contentTypeInfo"|
	%>
```
### include   
将指定的JSP程序或者HTML文件包含进来   
格式 ：<%@include file="fileURL" %>   
JSP Engine 会在JSP程序的转换时期(转为.java)先把file属性设定的文件包含进来(在该位置展开)，然后开始执行转换及编译工作   
   
限制：不能向fileURL中传递参数   file="TestBar.jsp?user=you"
```html
<%@page contentType="text/html;charset=gb2312" %>
<html>
	<head>
		<title> TestBar.jsp</title>	
	</head>	
	<body>
		<table>
			<tr> <td><%@ include file="TitleBar.jsp"%></td></tr>	
			<tr><td><% out.println("user"); %></td></tr>
		</table>
	</body>
</html>
```  
```html
<%-- TitleBar.jsp --%>
<table>
	<tr><td> <% out.println(request.getParameter("user")); %></td></tr>	
</table>
```   
   
## JSP Action JSP运行期间的指令    
### <jsp:include   
运行期间，用于动态包含JSP程序或HTML文件等   
除非这个指令会被执行到，否则他不会被Tomcat等JSP Engine编译
```html
		<jsp:include page="divide.jsp" flush="true">
			<jsp:param name="operand1" value="<%= value1 %>"/>
			<jsp:param name="operand2" value="<%= value2 %>"/>
		</jsp:include>		
```
```html
<%@page import="java.util.*" %>
<h1> compute jsp
<%
	String value1= request.getParameter("operand1");
	String value2 = request.getParameter("operand2");
	
%>
<br>
<%= value1 %>
<br>
<%= value2 %>
<br>
<% 
	if(request.getParameter("compute").equals("divide")) {
%>
		<jsp:include page="divide.jsp" flush="true">
			<jsp:param name="operand1" value="<%= value1 %>"/>
			<jsp:param name="operand2" value="<%= value2 %>"/>
		</jsp:include>		
<%
	}else {
%>
<%@include file="multiply.jsp" %>
<%
}
%>
```   
### jsp:forward       
```html
	<jsp:forward page="forforward.jsp" />
```     
```html
<!--   forward1.jsp -->
			<jsp:forward page="forforward1.jsp" >
				<jsp:param name="name" value="Hello" />
				<jsp:param name="oldName" value='<%= request.getParameter("name")%>' />
				<jsp:param name="role" value="manager" />
			</jsp:forward>
``` 
jsp:forward主要用于页面跳转：   
  客户端请求 --服务器拿到X(request，response)--> forward1.jsp  --同一个X(request，response)--> forforward1.jsp --同一个X(request，response)-->返回客户端
对比response.sendRedirect("forforward1.jsp")也可用于页面跳转：   
客户端请求 --服务器拿到X(request，response)--> forward1.jsp(response.sendRedirect("forforward1.jsp")) --response--> 客户端   
客户端重新请求 --服务器拿到Y(request，response)--> forforward1.jsp   --(request，response)-->  返回客户端
```html
<%
		response.sendRedirect("forforward1.jsp");
%>
```      
### jsp:useBean 在JSP中使用已定义好的Bean   
jsp 使用的Bean ：不能使用裸体类，必须打包；该类必须有一个无参数构造器；类的成员属性必须private，且首字母小写；属性对应setter/getter;   
```html
<jsp:useBean id="beanName" class="package.BeanClass" scope="page|request|session|application" type="typeName"/>   

<jsp:useBean ...>
    <jsp:setProperty ...>
    <jsp:getProperty ...>
</jsp:useBean>
```   
   
#####jsp:useBean Scope 作用范围
page : 使用JavaBean的页面   

request：  使用JavaBean的请求   

session ： 整个session阶段   
application ： 整个application应用程序   

### jsp:setProperty/getProperty