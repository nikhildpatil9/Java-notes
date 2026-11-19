Great 👍
Here is **Episode 10**, continuing the series in the **same clean, problem → why → solution → example** style.

---

# 🌱 Spring Core Annotations – **Episode 10**

## **@Autowired Deep Dive, @Primary vs @Qualifier, Bean Scopes**

![Image](https://docs.spring.io/spring-framework/docs/4.3.x/spring-framework-reference/htmlsingle/images/overview-full.png)

![Image](https://miro.medium.com/1%2AMwDq6vuN97ggdBKOwui81A.png)

![Image](https://data-flair.training/blogs/wp-content/uploads/sites/2/2018/07/Spring-Bean-Scopes-01.jpg)

---

## 🎯 Goal of Episode 10

✔ Understand **how @Autowired really works**
✔ Field vs Setter vs Constructor injection
✔ Solve **multiple bean confusion**
✔ Learn **@Primary vs @Qualifier**
✔ Understand **Spring Bean Scopes**

---

## 📁 Project Structure (Simple)

```
spring-episode-10
│
├── com/example/app
│   ├── engine
│   │   ├── Engine.java
│   │   ├── PetrolEngine.java
│   │   └── DieselEngine.java
│   │
│   ├── car
│   │   └── Car.java
│   │
│   ├── config
│   │   └── AppConfig.java
│   │
│   └── Client.java
```

---

# 1️⃣ @Autowired – How It Works Internally

### 🧠 Spring Resolution Order

```
1️⃣ byType
2️⃣ byName
3️⃣ Exception (if ambiguity)
```

---

## 2️⃣ PROBLEM

### Multiple Beans of Same Type

---

### 📄 `Engine.java`

```java
public interface Engine {
    void start();
}
```

---

### 📄 `PetrolEngine.java`

```java
@Component
public class PetrolEngine implements Engine {
    public void start() {
        System.out.println("Petrol Engine started");
    }
}
```

---

### 📄 `DieselEngine.java`

```java
@Component
public class DieselEngine implements Engine {
    public void start() {
        System.out.println("Diesel Engine started");
    }
}
```

---

### 📄 `Car.java`

```java
@Component
public class Car {

    @Autowired
    private Engine engine;

    public void drive() {
        engine.start();
    }
}
```

---

### ❌ ERROR

```
NoUniqueBeanDefinitionException
```

---

## ❓ WHY THIS ERROR

✔ Spring finds **2 Engine beans**
✔ byType fails
✔ Spring is confused

---

# 3️⃣ SOLUTION 1 – `@Qualifier` (Explicit Choice)

---

### 📄 `Car.java`

```java
@Component
public class Car {

    @Autowired
    @Qualifier("petrolEngine")
    private Engine engine;

    public void drive() {
        engine.start();
    }
}
```

✔ Exact bean selected
✔ Best when choice matters

---

## 4️⃣ SOLUTION 2 – `@Primary` (Default Choice)

---

### 📄 `PetrolEngine.java`

```java
@Component
@Primary
public class PetrolEngine implements Engine {
    public void start() {
        System.out.println("Petrol Engine started");
    }
}
```

✔ Default bean
✔ Used when **one bean is preferred**

---

## 🧠 @Primary vs @Qualifier (EXAM FAVORITE)

| Feature            | @Primary | @Qualifier |
| ------------------ | -------- | ---------- |
| Default bean       | ✅ Yes    | ❌ No       |
| Explicit selection | ❌ No     | ✅ Yes      |
| Overrides default  | ❌        | ✅          |
| Readability        | Medium   | High       |

👉 **@Qualifier beats @Primary**

---

# 5️⃣ Injection Types (VERY IMPORTANT)

---

## ❌ Field Injection (NOT recommended)

```java
@Autowired
private Engine engine;
```

❌ Hard to test
❌ Reflection-based

---

## ⚠️ Setter Injection

```java
@Autowired
public void setEngine(Engine engine) {
    this.engine = engine;
}
```

✔ Optional dependency
✔ Flexible

---

## ✅ Constructor Injection (BEST PRACTICE ⭐)

```java
@Component
public class Car {

    private final Engine engine;

    @Autowired
    public Car(Engine engine) {
        this.engine = engine;
    }

    public void drive() {
        engine.start();
    }
}
```

✔ Immutable
✔ Test-friendly
✔ Recommended by Spring team

---

## 🧠 Interview Line

> **Constructor injection is preferred because it ensures immutability and makes testing easier.**

---

# 6️⃣ Bean Scopes (IMPORTANT)

---

## Default Scope – `singleton`

```java
@Component
public class Car { }
```

✔ One object per Spring container
✔ Default behavior

---

## Prototype Scope

```java
@Component
@Scope("prototype")
public class Car { }
```

✔ New object every time
✔ Not managed after creation

---

## 7️⃣ PROBLEM

### “Why same object is returned every time?”

---

### 📄 `Client.java`

```java
Car c1 = context.getBean(Car.class);
Car c2 = context.getBean(Car.class);

System.out.println(c1 == c2);
```

### Output

```
true
```

---

## ✅ SOLUTION

Use `@Scope("prototype")`

---

### Output

```
false
```

---

## 🧠 Bean Scopes Summary

| Scope       | Meaning                |
| ----------- | ---------------------- |
| singleton   | One instance (default) |
| prototype   | New instance           |
| request     | Web request            |
| session     | HTTP session           |
| application | Servlet context        |

---

# 8️⃣ Java Configuration

### 📄 `AppConfig.java`

```java
@Configuration
@ComponentScan("com.example.app")
public class AppConfig {
}
```

---

# 9️⃣ Client Code

### 📄 `Client.java`

```java
public class Client {

    public static void main(String[] args) {

        ApplicationContext context =
            new AnnotationConfigApplicationContext(AppConfig.class);

        Car car = context.getBean(Car.class);
        car.drive();
    }
}
```

---

## 🖨 Output

```
Petrol Engine started
```

---

## 🧠 FINAL SUMMARY (MEMORIZE)

✔ `@Autowired` → byType → byName
✔ Use `@Qualifier` to resolve conflicts
✔ `@Primary` defines default bean
✔ Constructor injection is BEST
✔ Singleton is default scope

---


## 🧠 Lifecycle Interview Line

> **@PostConstruct runs after dependencies are injected, and @PreDestroy runs before the bean is removed from the container.**

---

# PART 2️⃣ – Why Constructor Injection is Preferred ⭐⭐⭐

This is **VERY IMPORTANT** for interviews.

---

## 🔥 Interview Statement

> **Constructor injection is preferred because it ensures immutability and makes testing easier.**

Let’s break this down **clearly** 👇

---

## 1️⃣ What is Constructor Injection?

```java
@Component
public class Car {

    private final Engine engine;

    public Car(Engine engine) {
        this.engine = engine;
    }
}
```

---

## 2️⃣ Why “Immutability” Matters

### 🔹 Meaning of Immutability

Once the object is created:

* Its dependencies **cannot change**

---

### ✅ With Constructor Injection (IMMUTABLE)

```java
private final Engine engine;
```

✔ `engine` must be provided
✔ Cannot be reassigned
✔ Object is always in **valid state**

---

### ❌ With Setter / Field Injection (MUTABLE)

```java
@Autowired
private Engine engine;
```

❌ Can be null
❌ Can be changed later
❌ Object can exist in **invalid state**

---

### 🧠 Interview Line

> **Constructor injection guarantees that required dependencies are provided at object creation time, ensuring immutability.**

---

## 3️⃣ Why Constructor Injection Makes Testing Easier

---

### ❌ Field Injection (Hard to Test)

```java
@Component
public class Car {

    @Autowired
    private Engine engine;
}
```

Testing problem:

* Uses reflection
* Needs Spring context
* Hard to mock

---

### ✅ Constructor Injection (Easy to Test)

```java
public class Car {

    private final Engine engine;

    public Car(Engine engine) {
        this.engine = engine;
    }
}
```

---

### 🧪 Unit Test Example (NO Spring)

```java
Engine mockEngine = new FakeEngine();
Car car = new Car(mockEngine);

car.drive();
```

✔ No Spring needed
✔ Pure Java test
✔ Faster & cleaner

---

### 🧠 Interview Line

> **Constructor injection allows easy unit testing by passing mock dependencies without starting the Spring container.**

---

## 4️⃣ Compile-Time Safety (Hidden Advantage)

With constructor injection:

❌ App won’t start if dependency missing
✔ Fail fast

With field injection:

❌ NullPointerException at runtime

---

## 🧠 Comparison Table (EXAM GOLD)

| Feature      | Constructor | Setter    | Field  |
| ------------ | ----------- | --------- | ------ |
| Immutability | ✅ Yes       | ❌ No      | ❌ No   |
| Null safety  | ✅ Yes       | ❌ No      | ❌ No   |
| Unit testing | ✅ Easy      | ⚠️ Medium | ❌ Hard |
| Recommended  | ⭐⭐⭐         | ⭐         | ❌      |

---

## 🧠 One-Line Final Answer (MEMORIZE)

> **Constructor injection is preferred because it creates immutable objects, enforces required dependencies at creation time, and allows easy unit testing without Spring.**

---

## 🔜 Episode 12 (Next)

👉 Bean Lifecycle interfaces
👉 `InitializingBean` vs `@PostConstruct`
👉 `DisposableBean` vs `@PreDestroy`
👉 Real interview traps

If ready, just say **“Episode 12”** 🚀
