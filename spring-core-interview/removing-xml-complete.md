Below is a **SHORT, CLEAN, STEP-BY-STEP tutorial** for

## **Spring Core Annotations – Episode 8**

👉 **Pure Java Configuration (NO XML)**
👉 Explained in **simple “WHAT → WHY → HOW” style**

---

# 🌱 Spring Core Annotations (Episode 8)

## **@Component, @ComponentScan, @Configuration**

### *(XML completely removed)*

![Image](https://www.logicbig.com/tutorials/spring-framework/spring-core/javaconfig-with-componnet-scan/images/scan.png)

![Image](https://i.sstatic.net/FFIdh.png)

---

## 🎯 Goal of This Tutorial

✔ Create beans **without beans.xml**
✔ Use **Spring annotations only**
✔ Understand **how Spring finds and creates beans**
✔ Use **Java config instead of XML**

---

## 📁 Project Structure

```
spring-core-annotations
│
├── src/main/java
│   └── com/example/college
│       ├── College.java
│       ├── CollegeConfig.java
│       └── Client.java
```

---

## 1️⃣ PROBLEM

### “Earlier we created beans using XML. I don’t want XML anymore.”

### ❌ Old way (XML)

```xml
<bean id="collegeBean" class="com.example.college.College"/>
```

❌ Too much XML
❌ Hard to maintain
❌ Modern Spring avoids this

---

## 2️⃣ SOLUTION

### Use **@Component** instead of `<bean>`

---

## 3️⃣ @Component (Bean Creation)

### 📄 File: `College.java`

```java
package com.example.college;

import org.springframework.stereotype.Component;

@Component("collegeBean")
public class College {

    @Override
    public String toString() {
        return "College object created by Spring";
    }
}
```

### 🧠 What @Component Does

✔ Same as `<bean>`
✔ Spring creates object automatically
✔ Registers it inside **IoC container**

Equivalent to:

```java
College collegeBean = new College();
```

---

## 4️⃣ PROBLEM

### “Spring didn’t find my @Component bean”

### ❌ Error

```
NoSuchBeanDefinitionException
```

---

## 5️⃣ WHY THIS HAPPENS

Spring **does NOT scan packages automatically**
You must **tell Spring where to look**

---

## 6️⃣ SOLUTION

### Use **@ComponentScan**

---

## 7️⃣ @Configuration + @ComponentScan

### 📄 File: `CollegeConfig.java`

```java
package com.example.college;

import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;

@Configuration
@ComponentScan(basePackages = "com.example.college")
public class CollegeConfig {
}
```

### 🧠 Meaning

✔ `@Configuration` → This is a config class
✔ `@ComponentScan` → Scan this package for `@Component`

---

## 8️⃣ PROBLEM

### “ClassPathXmlApplicationContext doesn’t work anymore”

---

## 9️⃣ WHY

Because:
❌ No `beans.xml`
❌ We are using **Java config**

---

## 🔟 SOLUTION

### Use **AnnotationConfigApplicationContext**

---

## 1️⃣1️⃣ Client Code (Main Class)

### 📄 File: `Client.java`

```java
package com.example.college;

import org.springframework.context.ApplicationContext;
import org.springframework.context.annotation.AnnotationConfigApplicationContext;

public class Client {

    public static void main(String[] args) {

        ApplicationContext context =
                new AnnotationConfigApplicationContext(CollegeConfig.class);

        College college = context.getBean("collegeBean", College.class);
        System.out.println(college);
    }
}
```

---

## 🖨 Output

```
College object created by Spring
```

✔ Bean created
✔ XML eliminated
✔ Annotation-based config working

---

## 🧠 VERY IMPORTANT SUMMARY (EXAM READY)

| Annotation                         | Purpose                    |
| ---------------------------------- | -------------------------- |
| @Component                         | Creates a Spring bean      |
| @ComponentScan                     | Finds @Component classes   |
| @Configuration                     | Java config instead of XML |
| AnnotationConfigApplicationContext | Loads Java config          |
| ClassPathXmlApplicationContext     | Loads XML config           |

---

## 🔁 FLOW (REMEMBER THIS)

```
@Configuration
   ↓
@ComponentScan
   ↓
Finds @Component
   ↓
Creates Bean
   ↓
Registers in IoC Container
```

---

## 🧠 One-Line Interview Answer

> **@Component replaces <bean>, @ComponentScan tells Spring where to scan, and @Configuration replaces beans.xml completely.**

---
