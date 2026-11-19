Perfect 👍
Let’s **continue Episode 9** exactly in the same **short + problem → solution → example** style.

---

# 🌱 Spring Core Annotations – **Episode 9**

## **@Component vs @Service vs @Repository**

### (Real-World Layered Architecture – NO XML)

![Image](https://miro.medium.com/0%2AKikwdypTj1FVSpB2.png)

![Image](https://i.sstatic.net/FFIdh.png)

---

## 🎯 Goal of This Episode

✔ Understand **why Spring has multiple bean annotations**
✔ Learn **@Component, @Service, @Repository**
✔ Know **when to use which annotation**
✔ Build a **real-world layered structure**

---

## 📁 Project Structure (Industry Style)

```
spring-core-annotations
│
├── com/example/app
│   ├── controller
│   │   └── StudentController.java
│   │
│   ├── service
│   │   └── StudentService.java
│   │
│   ├── repository
│   │   └── StudentRepository.java
│   │
│   ├── config
│   │   └── AppConfig.java
│   │
│   └── Client.java
```

---

## 1️⃣ PROBLEM

### “Why do we need @Service and @Repository when @Component already works?”

### ❌ Confusion

```java
@Component
public class StudentService { }
```

✔ Works
❌ But **not meaningful**

---

## 2️⃣ SOLUTION

### Spring provides **semantic annotations**

| Annotation  | Layer          |
| ----------- | -------------- |
| @Component  | Generic bean   |
| @Service    | Business logic |
| @Repository | Database layer |

👉 Functionally same
👉 **Semantically different** (VERY IMPORTANT)

---

## 3️⃣ @Repository (DAO / DB Layer)

### 📄 File: `StudentRepository.java`

```java
package com.example.app.repository;

import org.springframework.stereotype.Repository;

@Repository
public class StudentRepository {

    public String getStudentName() {
        return "Abhilash";
    }
}
```

### 🧠 Why @Repository?

✔ Represents **DAO / persistence layer**
✔ Enables **exception translation**
✔ Clear DB responsibility

---

## 4️⃣ @Service (Business Logic Layer)

### 📄 File: `StudentService.java`

```java
package com.example.app.service;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import com.example.app.repository.StudentRepository;

@Service
public class StudentService {

    @Autowired
    private StudentRepository repository;

    public String processStudent() {
        return "Student Name: " + repository.getStudentName();
    }
}
```

### 🧠 Why @Service?

✔ Business logic belongs here
✔ Clean separation
✔ Easy testing & maintenance

---

## 5️⃣ @Component (Controller / Generic Layer)

### 📄 File: `StudentController.java`

```java
package com.example.app.controller;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Component;
import com.example.app.service.StudentService;

@Component
public class StudentController {

    @Autowired
    private StudentService service;

    public void showStudent() {
        System.out.println(service.processStudent());
    }
}
```

---

## 6️⃣ Java Configuration (NO XML)

### 📄 File: `AppConfig.java`

```java
package com.example.app.config;

import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;

@Configuration
@ComponentScan(basePackages = "com.example.app")
public class AppConfig {
}
```

✔ Replaces `beans.xml`
✔ Enables component scanning

---

## 7️⃣ Client (Main Class)

### 📄 File: `Client.java`

```java
package com.example.app;

import org.springframework.context.ApplicationContext;
import org.springframework.context.annotation.AnnotationConfigApplicationContext;
import com.example.app.config.AppConfig;
import com.example.app.controller.StudentController;

public class Client {

    public static void main(String[] args) {

        ApplicationContext context =
                new AnnotationConfigApplicationContext(AppConfig.class);

        StudentController controller =
                context.getBean(StudentController.class);

        controller.showStudent();
    }
}
```

---

## 🖨 Output

```
Student Name: Abhilash
```

✔ All beans created automatically
✔ Dependencies injected
✔ NO XML used

---

## 🔍 INTERNAL FLOW (IMPORTANT)

```
@ComponentScan
   ↓
Finds @Component / @Service / @Repository
   ↓
Creates Beans
   ↓
@Autowired injects dependencies
```

---

## 🧠 Key Differences (EXAM FAVORITE)

| Annotation  | Purpose        | Interview Point       |
| ----------- | -------------- | --------------------- |
| @Component  | Generic        | Base annotation       |
| @Service    | Business logic | Semantic clarity      |
| @Repository | DB layer       | Exception translation |

---

## ❗ Important Interview Question

### Q: Are @Service and @Repository different from @Component?

### ✅ Answer:

> **No functional difference, but they give semantic meaning and enable Spring-specific behaviors (like exception translation in @Repository).**

---

## 🧠 One-Line Summary

> **@Component is generic, @Service is for business logic, and @Repository is for database access—used to build clean layered architecture.**

---

## 🔜 Episode 10 (Next)

👉 `@Autowired` deep dive (field vs constructor)
👉 `@Primary` vs `@Qualifier`
👉 Bean scopes (`singleton`, `prototype`)
👉 Interview traps & real bugs

If you want to continue, just say **“Episode 10”** 🚀
