Welcome to the hello-world wiki!
# Tomcat 配置servlet   

## 1.Tomcat的安装设置   

1. Set CATALINA_HOME (required) and CATALINA_BASE (optional)
The CATALINA_HOME environment variable should be set to the location of the
root directory of the "binary" distribution of Tomcat.   
The CATALINA_BASE environment variable specifies location of the root directory of the "active configuration" of Tomcat. It is optional. It
defaults to be equal to CATALINA_HOME.

2.Set JRE_HOME or JAVA_HOME (required)   

## 2.Tomcat目录结构   

> in CATALINA_BASE:
  * bin  - Only the following files:   

           * setenv.sh (*nix) or setenv.bat (Windows),   

           * tomcat-juli.jar   

          The setenv scripts were described above. The tomcat-juli library
          is documented in the Logging chapter in the User Guide.   

>  * conf - Server configuration files (including server.xml)   

>  * conf - Server configuration files (including server.xml)   

>  * lib  - Libraries and classes, as explained below   

>  * logs - Log and output files   

>  * webapps - Automatically loaded web applications   
>            * ROOT: 根目录 /   
>            * other webapp:   
>             *******WEB-INF: 
              ************* *web.xml   
              ************* *classes: 本webapp or web.xml 需要用到的class文件 i.e. Testserlet.class   
              *******other files ：HTML，jsp...
>  * work - Temporary working directories for web applications   

>  * temp - Directory used by the JVM for temporary files (java.io.tmpdir)   
> In CATALINA_HOME:
> * bin  - Startup and shutdown scripts

          The following files will be used only if they are absent in
          CATALINA_BASE/bin:

          setenv.sh (*nix), setenv.bat (Windows), tomcat-juli.jar
> * lib  - Libraries and classes, as explained below   
>   

## 3. Tomcat deploy servlet
1. 把servlet 对应的class文件放在webapps/webapp/WEB-INF/classes
2. 修改webapps/webapp/WEB-INF/web.xml:   
``` xml
   <servlet>
        <servlet-name>HelloWorldServlet</servlet-name>
        <servlet-class>HelloWorldServlet</servlet-class>
   </servlet>

   <servlet-mapping>
        <servlet-name>HelloWorldServlet</servlet-name>
        <url-pattern>/abc</url-pattern>
   </servlet-mapping>
```
