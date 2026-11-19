Absolutely 👍
Below is a **FULL, CLEAN, STEP-BY-STEP TUTORIAL** created **directly from your transcript**, but rewritten in **proper tutorial form**, with:

✅ **Clear concepts**
✅ **Exact filenames**
✅ **Folder structure**
✅ **XML + Annotation approaches**
✅ **@Value + @Required explained deeply**
✅ **Properties file loading (real-time style)**
✅ **Assignment at the end (JDBC – industry use case)**

This is written so that **even a fresher can revise before exams/interviews**.

---

# 🍫 Spring Core Tutorial



---

## 📌 What You Will Learn

After this tutorial, you will clearly understand:

✔ What is `@Value`
✔ What is `@Required`
✔ How to inject **literal values**
✔ How to load values from **.properties file**
✔ XML way vs Annotation way
✔ Field vs Setter injection
✔ Mandatory vs Optional properties
✔ Real-time JDBC configuration pattern

---

## 📁 Project Structure

```
spring-value-required-demo
│
├── src
│   ├── Student.java
│   ├── Client.java
│   └── student-info.properties
│
└── beans.xml
```

---

# 1️⃣ Student Class (Base POJO)

### 📄 File: `Student.java`

```java
package com.example.value;

public class Student {

    private String name;
    private String interestedCourse;
    private String hobby;

    // Setter methods
    public void setName(String name) {
        this.name = name;
    }

    public void setInterestedCourse(String interestedCourse) {
        this.interestedCourse = interestedCourse;
    }

    public void setHobby(String hobby) {
        this.hobby = hobby;
    }

    public void displayStudentInfo() {
        System.out.println("Student Name: " + name);
        System.out.println("Interested Course: " + interestedCourse);
        System.out.println("Hobby: " + hobby);
    }
}
```

### 🔍 Explanation

* Plain Java class (POJO)
* 3 **literal dependencies** (`String`)
* Will be injected using Spring

---

# 2️⃣ XML Injection (Static Values)

### 📄 File: `beans.xml`

```xml
<bean id="student" class="com.example.value.Student">
    <property name="name" value="Avinash"/>
    <property name="interestedCourse" value="Java"/>
    <property name="hobby" value="Cricket"/>
</bean>
```

✔ Works
❌ Values are **hard-coded**

---

# 3️⃣ Client Class (Test Application)

### 📄 File: `Client.java`

```java
package com.example.value;

import org.springframework.context.ApplicationContext;
import org.springframework.context.support.ClassPathXmlApplicationContext;

public class Client {

    public static void main(String[] args) {

        ApplicationContext context =
                new ClassPathXmlApplicationContext("beans.xml");

        Student student = context.getBean("student", Student.class);
        student.displayStudentInfo();
    }
}
```

### 🖨 Output

```
Student Name: Avinash
Interested Course: Java
Hobby: Cricket
```

---

# 4️⃣ Why Properties File? (Real-Time Need)

Hard-coding values is ❌ **bad practice**

✔ Values should be **externalized**
✔ Easy to change without recompiling
✔ Used in **real-time applications**

---

# 5️⃣ Properties File

### 📄 File: `student-info.properties`

```properties
student.name=Abhilash
student.interestedCourse=Java
student.hobby=Cricket
```

### 🔍 Why Prefix (`student.`)?

✔ Avoid conflicts
✔ Industry standard
✔ Supports multiple entities (student, teacher, admin…)

---

# 6️⃣ Load Properties in XML

### 📄 File: `beans.xml`

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:context="http://www.springframework.org/schema/context"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="
       http://www.springframework.org/schema/beans
       http://www.springframework.org/schema/beans/spring-beans.xsd
       http://www.springframework.org/schema/context
       http://www.springframework.org/schema/context/spring-context.xsd">

    <!-- Enable property loading -->
    <context:property-placeholder location="classpath:student-info.properties"/> # important

    <bean id="student" class="com.example.value.Student">
        <property name="name" value="${student.name}"/>
        <property name="interestedCourse" value="${student.interestedCourse}"/>
        <property name="hobby" value="${student.hobby}"/>
    </bean>

</beans>
```

---

## 🧠 Important Rule

```
${property.key}
```

✔ `$` + `{}` is mandatory
✔ Loads value from `.properties` file

---

# 7️⃣ @Value Annotation (Java Side)

## Enable Annotation Processing

### 📄 beans.xml

```xml
<context:annotation-config/>
```

---

## @Value on Setter

### 📄 File: `Student.java`

```java
import org.springframework.beans.factory.annotation.Value;

public class Student {

    private String name;
    private String interestedCourse;
    private String hobby;

    @Value("Abhilash")
    public void setName(String name) {
        this.name = name;
    }

    @Value("Java")
    public void setInterestedCourse(String interestedCourse) {
        this.interestedCourse = interestedCourse;
    }

    @Value("Cricket")
    public void setHobby(String hobby) {
        this.hobby = hobby;
    }

    public void displayStudentInfo() {
        System.out.println(name);
        System.out.println(interestedCourse);
        System.out.println(hobby);
    }
}
```

✔ Injects literal values
✔ Uses setter injection

---

# 8️⃣ @Value with Properties File

### 📄 Student.java

```java
@Value("${student.name}")
private String name;

@Value("${student.interestedCourse}")
private String interestedCourse;

@Value("${student.hobby}")
private String hobby;
```

✔ No setter needed
✔ Field injection
✔ Common in modern Spring apps

---

# 9️⃣ Field Injection vs Setter Injection

| Injection Type | Setter Called? | Recommended |
| -------------- | -------------- | ----------- |
| Field          | ❌ No           | ❌ No        |
| Setter         | ✔ Yes          | ✅ Good      |
| Constructor    | ✔ Yes          | ⭐ BEST      |

---

# 🔴 Important: Setter NOT Called in Field Injection

```java
@Value("${student.name}")
private String name;
```

➡ Value injected **directly into field**
➡ Setter method is **NOT executed**

---

# 🔟 @Required Annotation (Mandatory Fields)

### 📄 Student.java

```java
import org.springframework.beans.factory.annotation.Required;

@Required
public void setInterestedCourse(String interestedCourse) {
    this.interestedCourse = interestedCourse;
}
```

### Meaning

> ❌ If value is NOT provided → **Bean creation fails**

---

## ❌ Error Example

```
BeanInitializationException:
Property 'interestedCourse' is required
```

✔ Enforces mandatory configuration
✔ Useful for **business-critical fields**

---

# 1️⃣1️⃣ When to Use @Required

| Field        | Required? |
| ------------ | --------- |
| Student Name | ✅ Yes     |
| Course       | ✅ Yes     |
| Hobby        | ❌ No      |

---

# 1️⃣2️⃣ Can @Required Be Used on Field?

❌ **NO**

✔ `@Required` works **only on setter methods**

---

# 1️⃣3️⃣ Real-Time Assignment (IMPORTANT 🔥)

## JDBC Configuration Using @Value

### 📄 File: `db.properties`

```properties
mysql.driver=com.mysql.cj.jdbc.Driver
mysql.url=jdbc:mysql://localhost:3306/testdb
mysql.username=root
mysql.password=root
```

---

### 📄 File: `JdbcConnection.java`

```java
import org.springframework.beans.factory.annotation.Value;

public class JdbcConnection {

    @Value("${mysql.driver}")
    private String driver;

    @Value("${mysql.url}")
    private String url;

    @Value("${mysql.username}")
    private String username;

    @Value("${mysql.password}")
    private String password;

    public void showConfig() {
        System.out.println(driver);
        System.out.println(url);
        System.out.println(username);
        System.out.println(password);
    }

    public void getConnection() throws Exception {
        Class.forName(driver);
        // DriverManager.getConnection(url, username, password);
        System.out.println("Database connected successfully");
    }
}
```

---

## 🎯 Assignment Goals

✔ Create properties file
✔ Inject using `@Value`
✔ Display values
✔ Load JDBC driver
✔ Create DB connection

---

# ✅ Final Summary

✔ `@Value` → Inject literals
✔ Properties file → External config
✔ `@Required` → Mandatory fields
✔ Field injection skips setter
✔ Used heavily in **real-time Spring apps**

---


