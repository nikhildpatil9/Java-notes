

# 🌱 Spring Core Autowiring & @Qualifier

## (XML + Annotation) — **Complete Step-By-Step Tutorial**


---

## 📁 Project Structure (IMPORTANT)

```
spring-autowiring-demo
│
├── src/main/java
│   └── com/example/autowire
│       ├── Body.java
│       ├── Human.java
│       └── Heart.java
│
└── src/main/resources
    └── beans.xml
```

---

# 1️⃣ Dependency Scenario (Simple & Realistic)

👉 **Human depends on Heart**

* If Heart is injected → Human is alive
* If Heart is not injected → Human is dead

---

# 2️⃣ Heart Class

### 📄 File: `Heart.java`

```java
package com.example.autowire;

public class Heart {

    public void pump() {
        System.out.println("❤️ Heart is pumping");
    }
}
```

### 🔍 Explanation

* Simple POJO
* No Spring annotation yet
* Will be injected into `Human`

---

# 3️⃣ Human Class (Dependency Holder)

### 📄 File: `Human.java`

```java
package com.example.autowire;

public class Human {

    private Heart heart;

    // Setter Injection
    public void setHeart(Heart heart) {
        System.out.println("Setter method called");
        this.heart = heart;
    }

    public void startPumping() {
        if (heart != null) {
            heart.pump();
            System.out.println("You are alive ✅");
        } else {
            System.out.println("You are dead ❌");
        }
    }
}
```

### 🔍 Explanation

* `Human` **depends on Heart**
* Dependency is injected using **setter**
* Spring will call `setHeart()` automatically

---

# 4️⃣ Spring XML (Without Autowiring – Manual DI)

### 📄 File: `beans.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="
       http://www.springframework.org/schema/beans
       http://www.springframework.org/schema/beans/spring-beans.xsd">

    <!-- Heart Bean -->
    <bean id="heart" class="com.example.autowire.Heart"/>

    <!-- Human Bean -->
    <bean id="human" class="com.example.autowire.Human">
        <property name="heart" ref="heart"/>
    </bean>

</beans>
```

### 🔍 Explanation

* `<property>` explicitly injects dependency
* Works, but **manual & verbose**

---

# 5️⃣ Main Class (Runner)

### 📄 File: `Body.java`

```java
package com.example.autowire;

import org.springframework.context.ApplicationContext;
import org.springframework.context.support.ClassPathXmlApplicationContext;

public class Body {

    public static void main(String[] args) {

        ApplicationContext context =
                new ClassPathXmlApplicationContext("beans.xml");

        Human human = context.getBean("human", Human.class);
        human.startPumping();
    }
}
```

### 🖨 Output

```
Setter method called
❤️ Heart is pumping
You are alive ✅
```

---

# 6️⃣ Autowiring Using XML — `byName`

---

## 🔹 Rule

```
Bean ID == Variable Name
```

### 📄 Human.java

```java
private Heart heart;
```

### 📄 beans.xml

```xml
<bean id="heart" class="com.example.autowire.Heart"/>

<bean id="human"
      class="com.example.autowire.Human"
      autowire="byName"/>
```

### 🔍 Explanation

* Variable name → `heart`
* Bean id → `heart`
* Match found → injection successful

---

# 7️⃣ Autowiring Using XML — `byType`

---

## 🔹 Rule

```
Variable Type == Bean Class
```

### 📄 beans.xml

```xml
<bean id="anyName" class="com.example.autowire.Heart"/>

<bean id="human"
      class="com.example.autowire.Human"
      autowire="byType"/>
```

### 🔍 Explanation

* ID does not matter
* Only **class type** matters
* ❌ Fails if **multiple beans of same type**

---

# 8️⃣ Autowiring Using XML — `byConstructor`

---

### 📄 Human.java

```java
public class Human {

    private Heart heart;

    public Human(Heart heart) {
        this.heart = heart;
    }

    public void startPumping() {
        heart.pump();
    }
}
```

### 📄 beans.xml

```xml
<bean id="heart" class="com.example.autowire.Heart"/>

<bean id="human"
      class="com.example.autowire.Human"
      autowire="byConstructor"/>
```

---

# 9️⃣ Autowiring Using @Autowired (Annotation)

---

## Step 1️⃣ Enable Annotation Support

### 📄 beans.xml

```xml
<context:annotation-config/>
```

(Full XML header required)

---

## 🔹 @Autowired on Setter

### 📄 Human.java

```java
@Autowired
public void setHeart(Heart heart) {
    this.heart = heart;
}
```

### 🔍 Resolution Order

```
1️⃣ byType
2️⃣ byName
```

---

## 🔹 @Autowired on Constructor (BEST PRACTICE ⭐)

### 📄 Human.java

```java
@Autowired
public Human(Heart heart) {
    this.heart = heart;
}
```

✔ Immutable
✔ Test-friendly
✔ Industry standard

---

# 🔥 Problem: Multiple Beans of Same Type

---

### 📄 beans.xml

```xml
<bean id="humanHeart" class="com.example.autowire.Heart"/>
<bean id="octopusHeart" class="com.example.autowire.Heart"/>
```

### ❌ Error

```
NoUniqueBeanDefinitionException
```

---

# 🔑 Solution: @Qualifier

---

### 📄 Human.java

```java
@Autowired
@Qualifier("humanHeart")
private Heart heart;
```

### 🔍 Explanation

* Explicitly tells Spring **which bean to inject**
* Resolves ambiguity

---

# 🧠 Important Rules (EXAM + INTERVIEW)

| Concept               | Rule                |
| --------------------- | ------------------- |
| @Autowired resolution | byType → byName     |
| Multiple beans        | Use `@Qualifier`    |
| Primitive/String      | Cannot autowire     |
| Best injection        | Constructor         |
| XML autowire          | Avoid in large apps |

---

# ✅ Final Summary

✔ Autowiring reduces boilerplate
✔ @Qualifier resolves conflicts
✔ Constructor injection is best
✔ Understand **how Spring resolves dependencies**

---


