Below is a **SHORT & PRACTICAL “Problems → Solution Implemented” list**, distilled directly from your given content.
This is **revision-friendly**, **interview-ready**, and **hands-on**.

---

# ✅ Spring / Spring Boot – Common Problems & Solutions (SHORT)

---

## ❌ Problem 1: `ClassNotFoundException: javax.servlet.http.HttpServlet`

### 🔍 Cause

* Using **Spring 6 / Tomcat 10**
* Old `javax.servlet` dependency

### ✅ Solution Implemented

```xml
<dependency>
  <groupId>jakarta.servlet</groupId>
  <artifactId>jakarta.servlet-api</artifactId>
  <scope>provided</scope>
</dependency>
```

👉 **OR** avoid servlet APIs completely by using **Spring Boot**

---

## ❌ Problem 2: Dynamic Web Module resets to **2.3**

### 🔍 Cause

* `web.xml` version = 2.3
* Maven update overrides Eclipse facets

### ✅ Solution Implemented

```xml
<web-app version="6.0"
 xmlns="https://jakarta.ee/xml/ns/jakartaee">
</web-app>
```

👉 **Best Fix:** Remove `web.xml` → move to **Spring Boot**

---

## ❌ Problem 3: JSP compilation error (Servlet not found)

### 🔍 Cause

* Servlet API missing from classpath

### ✅ Solution Implemented

```xml
<dependency>
  <groupId>jakarta.servlet</groupId>
  <artifactId>jakarta.servlet-api</artifactId>
  <scope>provided</scope>
</dependency>
```

---

## ❌ Problem 4: DispatcherServlet not initializing

### 🔍 Cause

* Missing Spring MVC dependency

### ✅ Solution Implemented

```xml
<dependency>
  <groupId>org.springframework</groupId>
  <artifactId>spring-webmvc</artifactId>
</dependency>
```

---

## ❌ Problem 5: DispatcherServlet looks for `*-servlet.xml`

### 🔍 Cause

* XML-based Spring MVC requires config file

### ✅ Solution Implemented

Create:

```
WEB-INF/myDispatcher-servlet.xml
```

👉 **OR** use Java config / Spring Boot (recommended)

---

## ❌ Problem 6: 404 – Requested resource not found

### 🔍 Cause

* Controller not scanned
* Wrong URL mapping
* Stale Tomcat cache

### ✅ Solution Implemented

1. Remove project from server
2. Stop server
3. **Clean Tomcat Work Directory**
4. Maven → clean install
5. Re-deploy

---

## ❌ Problem 7: “Downloading external resources is disabled”

### 🔍 Cause

* Maven blocked from downloading XSDs

### ✅ Solution Implemented

**STS → Preferences → Maven**
✔ Download Artifact Sources
✔ Download Artifact JavaDoc

---

## ❌ Problem 8: JSP not working in Spring Boot

### 🔍 Cause

* Jasper (JSP engine) missing

### ✅ Solution Implemented

```xml
<dependency>
  <groupId>org.apache.tomcat.embed</groupId>
  <artifactId>tomcat-embed-jasper</artifactId>
</dependency>
```

JSP location:

```
src/main/webapp/WEB-INF/views/
```

---

## ❌ Problem 9: `application.properties` not picked up

### 🔍 Cause

* Typo in file name

### ✅ Solution Implemented

✔ Correct name:

```
application.properties
```

---

## ❌ Problem 10: Port 8080 already in use

### ✅ Solution Implemented

```properties
server.port=9090
```

---

## ❌ Problem 11: Too many JARs manually required

### 🔍 Cause

* No Maven used

### ✅ Solution Implemented

Use **one dependency**:

```xml
<dependency>
  <groupId>org.springframework</groupId>
  <artifactId>spring-context</artifactId>
</dependency>
```

Maven auto-downloads:

* core
* beans
* context
* aop
* expression

---

## ❌ Problem 12: Too much configuration effort

### 🔍 Cause

* XML + Servlet + Tomcat setup

### ✅ Solution Implemented (FINAL)

✔ **Spring Boot 3**
✔ Java 17+
✔ Embedded Tomcat
✔ Auto configuration

---

## 🏁 FINAL TAKEAWAY (1 Line)

> **Spring Boot eliminates 90% of Spring setup problems shown above.**

If you want, next I can give:

* 🧠 **One-page Spring Boot cheat sheet**
* 📊 **Spring MVC vs Spring Boot comparison table**
* 🧩 **One mega diagram of request flow**
* 🎯 **Interview Q&A based on these problems**

Just tell me 👍
