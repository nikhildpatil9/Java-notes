Alright—this is a **from-zero to production-level, no-mystery explanation** of **Apache Tomcat**, with a **big mega diagram** and **inline comments** so you can *read it like code*.
Think of this as the diagram you wish Tomcat shipped with 😄

---

## 🧠 What is Apache Tomcat (1-minute mental model)

**Apache Tomcat = Java Web Container**

It does **NOT** do everything like a full Java EE server.

✔ Runs **Servlets**
✔ Runs **JSP**
✔ Manages **HTTP requests, sessions, threads**
✔ Hosts **WAR applications**

❌ No EJB
❌ No full Java EE stack
❌ Lightweight by design (why industry loves it)

---

## 🧩 Big Picture: How Tomcat Works Internally

![Image](https://miro.medium.com/0%2ACdg8CBPWokYfi9WV.png)

![Image](https://tomcat.apache.org/tomcat-9.0-doc/architecture/requestProcess/41_basic.png)

![Image](https://miro.medium.com/v2/resize%3Afit%3A1400/1%2AhyRBi4_yMOu0DNe2CdVp2w.png)

```
Browser
  |
  | HTTP Request (GET /login)
  v
+-----------------------+
|  Connector (Coyote)  |  <-- HTTP/1.1, HTTPS, AJP
+-----------------------+
            |
            v
+-----------------------+
|  Engine (Catalina)   |
+-----------------------+
            |
        +---+---+
        |       |
        v       v
   Host (vhost) Host
     |            |
     v            v
  Context       Context
 (Web App)     (Web App)
     |
     v
  Filters -> Servlet -> JSP
     |
     v
  Response
```

---

# 📁 Apache Tomcat Folder Structure (MEGA DIAGRAM)

Below is **REAL Tomcat layout**, explained **line-by-line like comments in code** 👇

```
TOMCAT_HOME/
│
├── bin/                        # 🚀 Startup / Shutdown scripts
│   ├── startup.bat             # Start Tomcat (Windows)
│   ├── startup.sh              # Start Tomcat (Linux/Mac)
│   ├── shutdown.bat            # Graceful shutdown
│   ├── shutdown.sh
│   ├── catalina.bat            # Core script used internally
│   ├── catalina.sh
│   ├── setenv.bat              # Optional: custom JVM options
│   └── setenv.sh
│
├── conf/                       # 🧠 Configuration brain of Tomcat
│   ├── server.xml              # 🔥 INTERNAL SERVER CONFIG (DO NOT TOUCH casually)
│   │                            # Ports, connectors, threads, protocol
│   │                            # Wrong edit = Tomcat won't start
│   │
│   ├── web.xml                 # 📜 Global default web.xml
│   │                            # Default servlets, filters, MIME mappings
│   │
│   ├── context.xml             # 🌍 Default Context config
│   │                            # DB connection pools, JNDI
│   │
│   ├── tomcat-users.xml        # 👤 Users & roles (manager-gui, admin)
│   │
│   ├── logging.properties      # 🪵 JUL logging configuration
│   │
│   └── catalina.properties     # ⚙ Classloader & JAR scanning rules
│
├── lib/                        # 📚 Tomcat INTERNAL libraries
│   ├── servlet-api.jar         # Servlet specification
│   ├── jsp-api.jar             # JSP spec
│   ├── catalina.jar            # Core container
│   └── many-more...
│
├── logs/                       # 🪵 Runtime logs
│   ├── catalina.out            # Main runtime logs (Linux)
│   ├── catalina.YYYY-MM-DD.log # Daily logs
│   ├── localhost.log           # App-specific logs
│   └── manager.log             # Manager app logs
│
├── temp/                       # 🧊 Temporary files
│   └── (safe to delete when stopped)
│
├── work/                       # ⚙ JSP compilation & cache
│   └── Catalina/
│       └── localhost/
│           └── myapp/
│               └── org/apache/jsp/
│                   └── login_jsp.java
│                   └── login_jsp.class
│
├── webapps/                    # 🌐 YOUR APPLICATIONS LIVE HERE
│   ├── ROOT/                   # Default application (http://localhost:8080/)
│   │
│   ├── manager/                # Tomcat admin UI
│   ├── host-manager/           # Virtual host admin
│   ├── docs/                   # Tomcat documentation
│   │
│   └── myapp/                  # Your deployed app
│       ├── index.jsp
│       ├── login.jsp
│       ├── META-INF/
│       │   └── context.xml
│       └── WEB-INF/
│           ├── web.xml
│           ├── classes/
│           │   └── com/example/LoginServlet.class
│           └── lib/
│               └── mysql-connector.jar
│
├── .bat / .sh                  # Misc helper scripts
└── README.md
```

---

# 🧠 Folder-by-Folder DEEP EXPLANATION

---

## 🔹 `bin/` — Life & Death of Tomcat

```text
startup.*   -> Creates JVM -> Loads Catalina -> Starts connectors
shutdown.*  -> Graceful stop (sessions saved)
catalina.*  -> Real engine (startup calls this internally)
setenv.*    -> JVM memory, GC, profiles
```

👉 **Production tip**

```bash
set JAVA_OPTS=-Xms1g -Xmx2g -XX:+UseG1GC
```

---

## 🔹 `conf/` — The Brain 🧠

### `server.xml` (Low-level)

```xml
<Connector port="8080" protocol="org.apache.coyote.http11.Http11NioProtocol"/>
```

🔴 Never put apps here
🔴 One syntax error = Tomcat won't boot

---

### `web.xml` (Global defaults)

```xml
<welcome-file-list>
    <welcome-file>index.jsp</welcome-file>
</welcome-file-list>
```

---

### `context.xml` (Database pools ❤️)

```xml
<Resource name="jdbc/mydb"
          auth="Container"
          type="javax.sql.DataSource"
          maxTotal="20"/>
```

Used via:

```java
DataSource ds = (DataSource) ctx.lookup("java:comp/env/jdbc/mydb");
```

---

## 🔹 `lib/` — Tomcat’s Own Classpath

⚠ **NOT** your app libs
⚠ Loaded by **Common ClassLoader**

Use when:
✔ Shared libraries
✔ JDBC driver for all apps

---

## 🔹 `logs/` — Debugging Heaven

| File          | Meaning           |
| ------------- | ----------------- |
| catalina.out  | JVM + server logs |
| localhost.log | App errors        |
| manager.log   | Admin actions     |

---

## 🔹 `work/` — JSP Magic (Auto-Generated)

JSP 👉 Servlet 👉 `.java` 👉 `.class`

Delete if:
✔ JSP weird behavior
✔ After deployment issues

---

## 🔹 `temp/` — Scratch Space

Used for:
✔ File uploads
✔ Temp buffering

Safe to delete **when stopped**

---

## 🔹 `webapps/` — Your Kingdom 👑

Each folder = one web application

```
/myapp
  |
  |ROOT = http://localhost:8080/
  myapp = http://localhost:8080/myapp
```

---

# 🧩 Inside a Web Application (Ultra-Clear)

```
WEB-INF/
│
├── web.xml             # App-level config
│
├── classes/            # Compiled .class files
│   └── com/example/
│       └── LoginServlet.class
│
├── lib/                # App-specific JARs
│   └── mysql.jar
│
└── (NOT accessible from browser)
```

✔ Anything outside `WEB-INF` → public
❌ Anything inside `WEB-INF` → protected

---

# 🔄 Complete Request Flow (End-to-End)

```
1️⃣ Browser sends request
2️⃣ Connector accepts HTTP
3️⃣ Engine routes to Host
4️⃣ Context selects WebApp
5️⃣ Filters execute
6️⃣ Servlet runs
7️⃣ JSP renders (if used)
8️⃣ Response returned
```

---

# 🏭 Production-Level Best Practices

✔ Never edit `server.xml` unless required
✔ Use `context.xml` for DB pools
✔ Use WAR files for deployment
✔ Clear `work/` on JSP issues
✔ Monitor `logs/` daily

---

## 🧭 What I Can Do Next For You

You clearly want **deep mastery**, so next best steps:

1️⃣ **Tomcat ClassLoader hierarchy diagram**
2️⃣ **Servlet vs Filter vs Listener flow (mega diagram)**
3️⃣ **Production WAR project (login, auth, DB, filters)**
4️⃣ **PowerShell script to auto-create Tomcat + app**
5️⃣ **Tomcat vs Spring Boot deployment comparison**

Just tell me **which one next** 👇


Servlet Introduction
Servlet API
Servlet Hierarchy
javax.servlet.Servlet
javax.servlet.ServletConfig
javax.servlet.GenericServlet
Javax.servlet.HttpServlet
Servlet Responsibilities
Java EE Complaint Directory Structure
Deployment Descriptor(DD)
Web Container(WC)
Web Container Responsibilities
Servlet Names


Servlet is a specification, created by Pavni Diwanji while she worked at Sun Microsystems.
tomcat/lib contains "servlet-api.jar" file which contains 		  implementation of Servlet specification.
A servlet is a web component hosted in a servlet container and generates dynamic content.
If we want to do servlet programming then we should import following packages:
javax.servlet
javax.servlet.http
java.io
Types declared in javax.servlet package:
Interface(s)
Servlet
ServletConfig
ServletContext
ServletRequest
ServletResponse
RequestDispatcher
SingleThreadModel
Classes
GenericServlet
Exception(s)
ServletException
Types declared in javax.servlet.http package:
Interface(s)
HttpServletRequest
HttpServletResponse
HttpSession
Classes
HttpServlet
Cookie
javax.servlet.Servlet
This interface defines methods to initialize a servlet, to service requests, and to remove a servlet from the server. These are known as life-cycle methods.
void init(ServletConfig config)throws SE

void service(ServletRequest req, ServletResponse res)throws SE, IOE 

void destroy()

javax.servlet.ServletConfig
It is an interface.
ServletConfig object is created by web container for each servlet to pass information to a servlet during initialization.
This object can be used to get configuration information from web.xml file.
ServletContext getServletContext()

String getInitParameter(String name)

Enumeration<String> getInitParameterNames()


javax.servlet.GenericServlet
Concept of servlet is protocol independant.
javax.servlet.GenericServlet is a abstract class contains protocol independent implementation of Servlet. 
It implements 3 interfaces:
Servlet
ServletConfig
Serializable
Except service(req, resp) method, it has overriden all the methods of Servlet and ServletConfig hence it is abstract.
public void init( )throws ServletException
public void log(String message)

javax.servlet.http.HttpServlet
"javax.servlet.http.HttpServlet" is abstract class contains HTTP protocol specific implementation of Servlet. 
It is a sub class of "javax.servlet.GenericServlet" class.
Methods declared in "javax.servlet.http.HttpServlet" class:
The HttpServlet class has one doXXX method to handle each of HTTP GET , POST , PUT , DELETE , HEAD ,OPTIONS, and TRACE requests. e.g
protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws SE, IOE
protected void doPost(HttpServletRequest req, HttpServletResponse resp) throws SE, IOE
protected void service(HttpServletRequest req, HttpServletResponse resp) throws SE, IOE

Servlet Responsibilities
Applet is a java class which runs in web browsers memory while Servlet is a java class which runs in web servers memory.
If we want to define servlet then we should extend it from HttpServlet class.	
Job of servlet:
Request processing.
Taking care of business logic
Taking care of page navigation
Generating dynamic response
Managing DAO.
In case of MVC(Model-View-Controller) application, Servlet is   	    designed to use as a controller.

Steps to compile and execute servlet from terminal.
create JEE complaint directory structure in tomcat/webapps.
Define and save HelloServlet class in WEB-INF/src
Configure servlet using either @WebServlet annotation or using web.xml file
To compile servlet from WEB-INF directory, Set classpath of servlet-api.jar
Compile servlet and save .class file inside WEB-INF/classes directory.
Start external tomcat server: ./catalina.sh run	
Open web browser and make request using URL:
Protocol://HostName:Port/WebApplicationName/URLPattern
e.g http://localhost:8080/TestWebApp/hello	

Deployment Descriptor
"web.xml" file is called deployment descriptor.
It contains deployment instructions for the servlet container.
There is only one web.xml file per web application.
Developer is responsible for defining web.xml.
It is always kept inside WEB-INF directory.
Web container/Servlet container read "web.xml" file during 		  deployment time and only once.

Web Container( WC )
Servlets do not have main() method. They are under the control of another java application called a container.
It is a component of web server that interacts with servlets.
It is runtime environment, which is responsible for managing execution of dynamic components such as servlet, jsp, filter etc.
In other words It is server side JRE.
Tomcat is a web container.

Following are the jobs of Web Container
To create, HttpRequest and HttpResponse objects.
Mapping URL to a particular servlet and ensuring that the URL requester has the correct access-rights. 
To manage the life cycle of Servlet, JSP and Filter.
To manage threads for every client request.
To manage session.
To support database connection pooling.

A servlet can have three names.
Public URL name - The name client knows.
Deployment/internal secret name.
File path name - F.Q. Class Name.
For the purpose of flexibility and improving security, we assign 3 names to servlet.
To configure servlet, either we can use Deployment Descriptor(DD) or WebServlet annotation.
Using DD to map URLs to servlet:
The two DD elements for URL mapping
<servlet> - map internal name to F.Q. Class Name
<servlet-mapping> - map internal name to URL name

Consider the following code snippet:
    <web-app ... >
        <servlet>
            <servlet-name>HelloServlet</servlet-name>
            <servlet-class>pages.HelloServlet</servlet-class>
        </servlet>
        <servlet-mapping>
            <servlet-name>HelloServlet</servlet-name>
            <url-pattern>/hello</url-pattern>
        </servlet-mapping>
    </web-app>
In previous code:
/hello : is URL name. It is also called URL pattern.
HelloServlet : is deployment name. It can be any name.
pages.HelloServlet : is F.Q class name.
Single servlet may have multiple URL patterns but it must have 		  at least one URL pattern.
    <servlet-mapping>
        <servlet-name>HelloServlet</servlet-name>
        <url-pattern>/hello1</url-pattern>
        <url-pattern>/hello2</url-pattern>
    </servlet-mapping>
If we try to deploy and execute servlet without url pattern then we will get "HTTP Status 404" error.
We can not use same url pattern for multiple servlets. In this case WC throws java.lang.IllegalArgumentException.
Using annotation to map URLs to servlet:
WebServlet is declared in javax.servlet.annotation package.
It is used to declare a servlet.
This annotation is processed by the container at deployment time, and the corresponding servlet made available at the specified URL patterns.
Consider the following code snippet.
        @WebServlet("/hello")
        public class TestServlet extends HttpServlet
        {	}
Using urlPatterns attribute, we can specify multiple url patterns for the servlet.
        @WebServlet(urlPatterns={"/h1","/h2"})	
        public class TestServlet extends HttpServlet
        {	}
