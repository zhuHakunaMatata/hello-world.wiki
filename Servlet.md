# Servlet
## 1. servlet is a program on server-side.
A servlet is a small Java program that runs within a Web server. Servlets receive and respond to requests from Web clients, usually across HTTP, the HyperText Transfer Protocol.   

## 2.servlet's Life-Circle:
**In memory there is only one servlet instance for each serlet class running at one time.**   
To implement this interface, you can write a generic servlet that extends javax.servlet.GenericServlet or an HTTP servlet that extends javax.servlet.http.HttpServlet.

This interface defines methods to initialize a servlet, to service requests, and to remove a servlet from the server. These are known as life-cycle methods and are called in the following sequence:

1. The servlet is **constructed**, then initialized with the **init** method.
2. Any calls from clients to the **service** method are handled.(service() calls the doGet() or doPost()...)
3. The servlet is taken out of service, then destroyed with the **destroy** method, then garbage collected and finalized.(it means you close the web.)   

In addition to the life-cycle methods, this interface provides the getServletConfig method, which the servlet can use to get any startup information, and the getServletInfo method, which allows the servlet to return basic information about itself, such as author, version, and copyright.      
``` java
public class LifeCircleServlet extends HttpServlet{

	public LifeCircleServlet() {
		super();
		System.out.println("constructor()");
	}

	public void init() throws ServletException {
		super.init();
		System.out.println("init()");
	}

	public void init(ServletConfig config) throws ServletException {
		// TODO Auto-generated method stub
		super.init(config);
		System.out.println("init(config)");
	}

	protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		// TODO Auto-generated method stub
		super.doGet(req, resp);
		System.out.println("doGet(...)");
	}

	public void destroy() {
		super.destroy();
		System.out.println("destroy()");
	}
	
```

when has deployed the sevlet and access the relative URL ,the servlet will run .In the Tomcat Server console, it results:   
``` xml
constructor()
init()
init(config)
doGet(...)
``` 
when keep refreshing the brouser for manny times: 
``` xml
constructor()
init()
init(config)
doGet(...)
doGet(...)
doGet(...)
doGet(...)
doGet(...)
```
## 3.Servlet works with Form(HTML)   
In Form element(HTML), there are some attributes relative to Servlet.
``` html
* method="get"  or "post"  :   doGet() or doPost();

* action="servlet/ThreeParameter" : it should be the same with web.xml
when the Form is submited ,the browser accesses the URL:..../servlet/ThreeParameter.
and then it can find the servlet class file accoding the web.xml.
<servlet>
        <servlet-name>ThreeParameter</servlet-name>
        <servlet-class>ThreeParameter</servlet-class>
   </servlet>

   <servlet-mapping>
        <servlet-name>ThreeParameter</servlet-name>
        <url-pattern>/servlet/ThreeParameter</url-pattern>
   </servlet-mapping>
* Form's sub-element ：   
java.lang.String	getParameter(java.lang.String name)
Returns the value of a request parameter as a String, or null if the parameter does not exist.
   i.e.:  <input name="param2" type="text" id="param2" value="0" />
	protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		PrintWriter pw= resp.getWriter();
		pw.println(req.getParameter("param1"));
		pw.println("<br>");
		pw.println(req.getParameter("param2"));
		pw.println("<br>");
		pw.println(req.getParameter("param3"));
		pw.println("<br>");
	}
```
 
## 4.Servlet :: Cookie
An HTTP cookie (also called web cookie, Internet cookie, browser cookie or simply cookie), is a small piece of data sent from a website and stored in the user's web browser while the user is browsing it. Every time the user loads the website, the browser sends the cookie back to the server to notify the user's previous activity.
[HTTP cookie Wikipedia](https://en.wikipedia.org/wiki/HTTP_cookie)

1. Cookie 是Server 向 client端 写的 内容:一般保存在 browser 的文件夹下
2. 只能是文本内容：(不能是.exe等。。。)
3. client端可以阻止server写入。(可以在browser里设置i.e. IE设置 工具->Internet选项->隐私->阻止手游cookies)  
4. server端 只能拿自己webapp写入的东西；
5. Cookie：   
   Session cookie ：属于窗口或子窗口(放在内存中)   
   Persistent cookie：属于文本(有生命周期)
6. 一个servlet/jsp设置的cookie能够被同一个“路径”下的servlet/jsp读到，这里的“路径”是指URL，而不是服务器端真实的文件目录路径；
   
``` java
public class SetCookies extends HttpServlet {

	/* (non-Javadoc)
	 * @see javax.servlet.http.HttpServlet#doGet(javax.servlet.http.HttpServletRequest, javax.servlet.http.HttpServletResponse)
	 */
	@Override
	protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		resp.setContentType("text/html");
		PrintWriter pw = resp.getWriter();
		String str = "<html> <head> <title> set cookies</title>	</head>	<body>" +
		"<a href=" + "ShowCookies"+ "> click here : you will </a>	</body> </html>";
		pw.println(str);
		for(int i=0;i<3;i++) {
			Cookie cookie = new Cookie("session-cookie-" + i,"cookie-value :"+ i);
			resp.addCookie(cookie);
			
			cookie = new Cookie("persistent-cookie-"+ i,"cookie-value :"+ i);
			cookie.setMaxAge(3600);
			resp.addCookie(cookie);
		}
		pw.close();
	}

	public SetCookies() {
		super();
		// TODO Auto-generated constructor stub
	}

}
```   

## 5.Servlet :: session   

[jobs4times.com/Session-Management](http://java.scwcd.jobs4times.com/Session-Management.html)

Session 是服务器端开辟的内存区块，一个Session和一个客户端浏览器对应，他们通过SessionId标识；   

通过HttpSession来读写Session   

如果浏览器支持Cookie，创建Session的时候会把SessionId保存在Cookie里   

如果浏览器不支持Cookie，必须自己编程使用URL重写的方式实现Session：在Jsp/Servlet中，把一些额外数据追加到标识Session的每个URL末尾，服务器在该标识符与其存储的有关Session建立关联。如http://localhost:8080/test/SessionInfoServlet;jsessionid=64C21484DE28625AF527935A9CD5BF9B   
response.encodeURL(); 转码；URL后面加上SessionId   
Session没有路径访问问题
   
## 6.Servlet :: application   
  Defines a set of methods that a servlet uses to communicate with its servlet container, for example, to get the MIME type of a file, dispatch requests, or write to a log file.

There is one context per "web application" per Java Virtual Machine. (A "web application" is a collection of servlets and content installed under a specific subset of the server's URL namespace such as /catalog and possibly installed via a .war file.)

In the case of a web application marked "distributed" in its deployment descriptor, there will be one context instance for each virtual machine. In this situation, the context cannot be used as a location to share global information (because the information won't be truly global). Use an external resource like a database instead.

The ServletContext object is contained within the ServletConfig object, which the Web server provides the servlet when the servlet is initialized.

在JAVA EE API表现为 接口 ：ServletContext   
通过HttpServlet的getServletContex()方法可以拿到；   
通过ServletContext的get/setAttribute方法取得/设置相关属性    
ie。TestServletContext.java分别使用IE 和FireFox(不同客户端)可以访问相同的区域，即accessCount增加；   
   ShowSession.java只有使用同一个客户端(IE or FireFox )，accessCount增加；
对比 ：ShowSession.java 和 TestServletContext.java