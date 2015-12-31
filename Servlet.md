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
 