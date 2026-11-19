Below is a **complete Basic → Advanced tutorial on JSP, Servlet, and Filter**, written the way **interviewers, real projects, and frameworks (Spring MVC / Spring Boot)** expect you to understand it.
I’ll explain **concepts → lifecycle → flow → code → real-world use cases** step-by-step.

---

## 🌐 Java Web Architecture (Big Picture)

![Image](https://existek3-838c.kxcdn.com/wp-content/uploads/2018/12/Java-based-web-application-architecture-schema-5-1.webp)

![Image](https://docs.oracle.com/cd/A97329_03/web.902/a95878/invfilt.gif)

![Image](https://logicmonitor.com/wp-content/uploads/2023/09/apache_tomcat_request_handling-1024x573.jpg)

![Image](https://media.geeksforgeeks.org/wp-content/uploads/20220110232620/flow5.jpg)

```
Browser
   |
   |  HTTP Request
   ▼
Web Server / Servlet Container (Tomcat)
   |
   ├── Filter(s)
   |      |
   |      ▼
   ├── Servlet
   |      |
   |      ▼
   ├── JSP (View)
   |      |
   ▼      ▼
Browser ← HTTP Response
```

---

# 1️⃣ SERVLET (Foundation of Java Web)

## What is a Servlet?

A **Servlet** is a **Java class** that:

* Handles HTTP requests
* Runs inside a **Servlet Container**
* Generates dynamic responses

📌 **Servlet = Controller (MVC)**

---

## Servlet Container Responsibilities

(Example: Apache Tomcat)

* Load & initialize servlets
* Manage lifecycle
* Handle threads
* Map URLs
* Provide request/response objects

---

## Servlet Lifecycle (VERY IMPORTANT)

![Image](https://media.geeksforgeeks.org/wp-content/uploads/20250205142106489023/State-of-sevlet-life-cycle.webp)

![Image](https://miro.medium.com/v2/resize%3Afit%3A1400/1%2AHPY2e4zf7ZIKCyCJXzEVnQ.png)

```
1. Load class
2. Instantiate servlet
3. init()       → once
4. service()    → for every request
   ├── doGet()
   ├── doPost()
   ├── doPut()
   └── doDelete()
5. destroy()    → once
```

---

## Basic Servlet Example

### 1️⃣ Servlet Class

```java
import jakarta.servlet.ServletException;
import jakarta.servlet.annotation.WebServlet;
import jakarta.servlet.http.*;
import java.io.IOException;
import java.io.PrintWriter;

@WebServlet("/hello")
public class HelloServlet extends HttpServlet {

    @Override
    public void init() {
        System.out.println("Servlet initialized");
    }

    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp)
            throws ServletException, IOException {

        resp.setContentType("text/html");
        PrintWriter out = resp.getWriter();

        out.println("<h1>Hello from Servlet</h1>");
    }

    @Override
    public void destroy() {
        System.out.println("Servlet destroyed");
    }
}
```

---

## URL Mapping (Old Style – web.xml)

```xml
<servlet>
    <servlet-name>hello</servlet-name>
    <servlet-class>com.example.HelloServlet</servlet-class>
</servlet>

<servlet-mapping>
    <servlet-name>hello</servlet-name>
    <url-pattern>/hello</url-pattern>
</servlet-mapping>
```

---

## Servlet Request & Response Objects

### Request (`HttpServletRequest`)

| Method         | Use          |
| -------------- | ------------ |
| getParameter() | Form data    |
| getHeader()    | HTTP headers |
| getSession()   | Session      |
| getAttribute() | Forward data |

### Response (`HttpServletResponse`)

| Method           | Use         |
| ---------------- | ----------- |
| setContentType() | MIME        |
| getWriter()      | HTML        |
| sendRedirect()   | Redirect    |
| setStatus()      | HTTP status |

---

# 2️⃣ JSP (JavaServer Pages)

## What is JSP?

* View technology
* Converts to Servlet internally
* Used for **UI rendering**

📌 **JSP = View (MVC)**

---

## JSP Lifecycle (Interview Favorite)

![Image](https://data-flair.training/blogs/wp-content/uploads/sites/2/2020/08/Phases-of-JSP-Life-Cycle.jpg)

![Image](https://www.oracle.com/a/tech/img/response-flow-calling.gif)

![Image](https://media.geeksforgeeks.org/wp-content/uploads/20230315174153/Untitledm.png)

```
.jsp
 ↓
Converted to Servlet
 ↓
Compiled
 ↓
jspInit()
 ↓
_jspService()
 ↓
jspDestroy()
```

---

## JSP Example

### home.jsp

```jsp
<%@ page contentType="text/html;charset=UTF-8" %>
<html>
<head>
    <title>Home</title>
</head>
<body>
    <h2>${message}</h2>
</body>
</html>
```

---

## JSP Scripting Elements (OLD – Avoid in real projects)

### Scriptlet

```jsp
<%
    String name = "Nikhil";
%>
```

### Expression

```jsp
<%= name %>
```

### Declaration

```jsp
<%! int count = 0; %>
```

❌ **Not used in modern applications**

---

## JSTL & EL (Modern JSP)

### Expression Language (EL)

```jsp
${user.name}
${sessionScope.user}
```

### JSTL Example

```jsp
<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c" %>

<c:if test="${age > 18}">
    Adult
</c:if>
```

---

# 3️⃣ Servlet + JSP (MVC Pattern)

![Image](https://visola.github.io/img/blog/simple-web-mvc-01.png)

![Image](https://media.geeksforgeeks.org/wp-content/uploads/20190703220101/model2-architecture.jpg)

![Image](https://docs.spring.io/spring-framework/docs/3.2.x/spring-framework-reference/html/images/mvc.png)

### Servlet (Controller)

```java
@WebServlet("/home")
public class HomeController extends HttpServlet {

    protected void doGet(HttpServletRequest req, HttpServletResponse resp)
            throws ServletException, IOException {

        req.setAttribute("message", "Welcome to MVC");
        req.getRequestDispatcher("home.jsp").forward(req, resp);
    }
}
```

---

# 4️⃣ FILTER (Advanced & Powerful)

## What is a Filter?

A **Filter** is a component that:

* Intercepts request/response
* Executes **before & after servlet**

📌 Used for:

* Authentication
* Authorization
* Logging
* CORS
* Compression

---

## Filter Lifecycle

![Image](https://media.geeksforgeeks.org/wp-content/uploads/20220119125852/Filter.png)

![Image](https://docs.oracle.com/cd/B12166_01/web/B10321_01/invfilt.gif)

![Image](https://docs.oracle.com/cd/A97329_03/web.902/a95878/invfilt.gif)

```
init()
 ↓
doFilter()
 ↓
destroy()
```

---

## Filter Chain Flow

```
Request
 ↓
Filter1
 ↓
Filter2
 ↓
Servlet
 ↓
JSP
 ↓
Filter2 (response)
 ↓
Filter1 (response)
 ↓
Response
```

---

## Basic Filter Example

```java
import jakarta.servlet.*;
import jakarta.servlet.annotation.WebFilter;
import java.io.IOException;

@WebFilter("/*")
public class LoggingFilter implements Filter {

    public void init(FilterConfig filterConfig) {
        System.out.println("Filter initialized");
    }

    public void doFilter(ServletRequest request, ServletResponse response,
                         FilterChain chain)
            throws IOException, ServletException {

        System.out.println("Before Servlet");
        chain.doFilter(request, response);
        System.out.println("After Servlet");
    }

    public void destroy() {
        System.out.println("Filter destroyed");
    }
}
```

---

## Authentication Filter Example

```java
@WebFilter("/secure/*")
public class AuthFilter implements Filter {

    public void doFilter(ServletRequest req, ServletResponse res,
                         FilterChain chain)
            throws IOException, ServletException {

        HttpServletRequest request = (HttpServletRequest) req;
        HttpSession session = request.getSession(false);

        if (session == null || session.getAttribute("user") == null) {
            request.getRequestDispatcher("/login.jsp").forward(req, res);
            return;
        }

        chain.doFilter(req, res);
    }
}
```

---

# 5️⃣ Sessions, Cookies & Security

## Session

```java
HttpSession session = request.getSession();
session.setAttribute("user", user);
```

## Cookie

```java
Cookie c = new Cookie("token", "abc123");
response.addCookie(c);
```

---

# 6️⃣ Real-World Best Practices

✅ Use Servlets as Controllers
✅ Use JSP only for UI
✅ Avoid scriptlets
✅ Use Filters for cross-cutting concerns
✅ Follow MVC strictly
✅ Prefer JSTL + EL
✅ Thread-safe servlets (no instance variables!)

---

# 7️⃣ How Spring MVC Uses This Internally

| Concept | Spring              |
| ------- | ------------------- |
| Servlet | DispatcherServlet   |
| Filter  | SecurityFilterChain |
| JSP     | View Resolver       |
| MVC     | Built-in            |

---

# 8️⃣ Interview Questions (Quick)

✔ Difference between forward & redirect
✔ Why servlets are multithreaded
✔ JSP vs Servlet
✔ Filter vs Interceptor
✔ How Spring MVC works internally

---

## ✅ What Next?

If you want, I can give you:
1️⃣ **Complete Mini Project ZIP (Login + Filter + MVC)**
2️⃣ **Servlet + JSP + JDBC integration**
3️⃣ **Migration path → Spring MVC → Spring Boot**
4️⃣ **Production-level folder structure**

Just tell me 👍

---

## 🔷 JAVA WEB – MEGA FLOW DIAGRAM (SERVLET + JSP + FILTER)

![Image](https://media.geeksforgeeks.org/wp-content/uploads/20220110232620/flow5.jpg)

![Image](https://docs.oracle.com/cd/E19226-01/820-7627/images/web-requestHandling.gif)

![Image](https://docs.spring.io/spring-framework/docs/3.2.x/spring-framework-reference/html/images/mvc.png)

---

```
┌──────────────────────────────────────────────────────────────┐
│                         CLIENT (BROWSER)                     │
│                                                              │
│  User enters URL / submits form                              │
│  Example: http://localhost:8080/app/login                    │
│                                                              │
└───────────────┬──────────────────────────────────────────────┘
                │
                │  HTTP REQUEST (GET / POST)
                │  ─ Headers
                │  ─ Cookies
                │  ─ Query Params / Form Data
                ▼
┌──────────────────────────────────────────────────────────────┐
│                WEB SERVER / SERVLET CONTAINER                │
│                (Apache Tomcat / Jetty)                       │
│                                                              │
│  Responsibilities:                                           │
│  - Manage lifecycle                                          │
│  - Thread handling                                           │
│  - URL mapping                                               │
│  - Security                                                  │
│                                                              │
└───────────────┬──────────────────────────────────────────────┘
                │
                │  Step 1️⃣  FILTER CHAIN STARTS
                ▼
┌──────────────────────────────────────────────────────────────┐
│                        FILTER 1                              │
│              (Logging / CORS / Encoding)                     │
│                                                              │
│  doFilter():                                                 │
│  // Pre-processing                                           │
│  log request                                                 │
│  validate headers                                            │
│                                                              │
│  chain.doFilter()  ──▶ next filter                           │
└───────────────┬──────────────────────────────────────────────┘
                │
                ▼
┌──────────────────────────────────────────────────────────────┐
│                        FILTER 2                              │
│              (Authentication / Authorization)                │
│                                                              │
│  if (session == null || user not logged in)                  │
│      → redirect to login.jsp                                 │
│                                                              │
│  else                                                        │
│      chain.doFilter()                                        │
└───────────────┬──────────────────────────────────────────────┘
                │
                ▼
┌──────────────────────────────────────────────────────────────┐
│                        SERVLET                               │
│                 (Controller – MVC)                           │
│                                                              │
│  Lifecycle (once):                                           │
│  - load class                                                │
│  - create instance                                           │
│  - init()                                                    │
│                                                              │
│  For EVERY request:                                          │
│  service()                                                   │
│   ├── doGet()                                                │
│   ├── doPost()                                               │
│                                                              │
│  Typical logic:                                              │
│  - read request params                                       │
│  - call business/service layer                               │
│  - DB / API calls                                            │
│  - set data in request/session                               │
│                                                              │
│  req.setAttribute("data", value)                             │
│                                                              │
│  forward → JSP                                               │
└───────────────┬──────────────────────────────────────────────┘
                │
                │ RequestDispatcher.forward()
                │ (same request, no new HTTP call)
                ▼
┌──────────────────────────────────────────────────────────────┐
│                         JSP                                  │
│                   (View – MVC)                               │
│                                                              │
│  JSP INTERNAL FLOW (IMPORTANT):                               │
│  .jsp                                                        │
│    ↓                                                         │
│  Converted into Servlet                                      │
│    ↓                                                         │
│  Compiled                                                    │
│    ↓                                                         │
│  jspInit()        (once)                                     │
│  _jspService()    (every request)                            │
│                                                              │
│  UI rendering only:                                          │
│  - EL  → ${data}                                             │
│  - JSTL → <c:forEach>                                        │
│  - HTML / CSS                                                │
│                                                              │
│  ❌ No business logic here                                   │
└───────────────┬──────────────────────────────────────────────┘
                │
                │  HTML Response Generated
                ▼
┌──────────────────────────────────────────────────────────────┐
│                 FILTER RESPONSE PHASE                        │
│                                                              │
│  Filter 2 (after servlet):                                   │
│  - audit logging                                             │
│  - modify headers                                            │
│                                                              │
│  Filter 1 (after servlet):                                   │
│  - response compression                                     │
│                                                              │
└───────────────┬──────────────────────────────────────────────┘
                │
                ▼
┌──────────────────────────────────────────────────────────────┐
│                     HTTP RESPONSE                            │
│                                                              │
│  - Status code (200 / 302 / 401)                              │
│  - Headers                                                   │
│  - Cookies                                                   │
│  - HTML body                                                 │
│                                                              │
└──────────────────────────────────────────────────────────────┘
                │
                ▼
┌──────────────────────────────────────────────────────────────┐
│                         BROWSER                              │
│                                                              │
│  Renders HTML                                                 │
│  Executes JS                                                  │
│  Stores cookies                                               │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## 🧠 KEY INTERVIEW COMMENTS (INLINE UNDERSTANDING)

```text
// Servlet is SINGLE instance, MULTI-threaded
// Never use instance variables in servlet

// Filter runs BEFORE and AFTER servlet
// Used for cross-cutting concerns

// forward() keeps same request
// redirect() creates NEW request

// JSP is NOT executed directly
// JSP is internally a servlet

// MVC separation:
// Controller → Servlet
// View → JSP
// Model → POJO / DTO / DB
```

---

## 🔁 WHERE SESSION & COOKIE FIT

```
Browser ── Cookie ──▶ Filter / Servlet
Servlet ── HttpSession ──▶ Server Memory
```

```java
HttpSession session = request.getSession();
session.setAttribute("user", user);
```

---

## 🌱 HOW SPRING MVC FITS THIS SAME DIAGRAM

```
Servlet        → DispatcherServlet
Filter         → SecurityFilterChain
JSP            → View Resolver
Controller     → @Controller
```

➡ **Same diagram, Spring just automates it**

---

## ✅ NEXT (Highly Recommended)

If you want, I can now:
1️⃣ Convert this **exact flow into Spring MVC internally**
2️⃣ Give **one real mini-project ZIP** using this diagram
3️⃣ Draw this **as a printable PNG / PDF**
4️⃣ Map this diagram **line-by-line to code**

Just tell me 👍
