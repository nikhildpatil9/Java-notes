Below is a **🔥 COMPLETE COMPARISON GUIDE for SPRING CORE**, exactly aligned with **interview expectations** (2–10+ yrs).
These are the **MOST ASKED “compare & contrast” questions**, explained **clearly, deeply, and practically**.

You can **memorize + explain** these in interviews.

---

# 🔥 SPRING CORE – ALL IMPORTANT COMPARISONS (INTERVIEW GOLD)

---

## 1️⃣ BeanFactory vs ApplicationContext

| Feature          | BeanFactory         | ApplicationContext     |
| ---------------- | ------------------- | ---------------------- |
| Type             | Basic IoC container | Advanced IoC container |
| Bean loading     | Lazy (on demand)    | Eager (by default)     |
| AOP support      | ❌ Limited           | ✅ Full                 |
| Events           | ❌ No                | ✅ Yes                  |
| i18n             | ❌ No                | ✅ Yes                  |
| Enterprise-ready | ❌ No                | ✅ Yes                  |
| Usage            | Rare                | **99% applications**   |

🎯 **Interview line**

> “ApplicationContext extends BeanFactory and adds enterprise features.”

---

## 2️⃣ Constructor Injection vs Setter Injection vs Field Injection

| Aspect               | Constructor  | Setter     | Field      |
| -------------------- | ------------ | ---------- | ---------- |
| Mandatory dependency | ✅ Yes        | ❌ No       | ❌ No       |
| Immutability         | ✅ Yes        | ❌ No       | ❌ No       |
| Testability          | ✅ Excellent  | ⚠️ Medium  | ❌ Poor     |
| Circular dependency  | ❌ Fails fast | ✅ Possible | ✅ Possible |
| Best practice        | ⭐⭐⭐⭐⭐        | ⭐⭐⭐        | ❌ Avoid    |

🎯 **Interview verdict**

> “Constructor injection is the recommended approach.”

---

## 3️⃣ @Component vs @Service vs @Repository vs @Controller

| Annotation  | Layer         | Extra Behavior            |
| ----------- | ------------- | ------------------------- |
| @Component  | Generic       | None                      |
| @Service    | Service layer | Semantic clarity          |
| @Repository | DAO layer     | **Exception translation** |
| @Controller | Web layer     | MVC handling              |

🎯 **Interview trap**

> “@Repository enables persistence exception translation via AOP.”

---

## 4️⃣ @Autowired vs @Resource vs @Inject

| Feature           | @Autowired | @Resource   | @Inject    |
| ----------------- | ---------- | ----------- | ---------- |
| Based on          | Type       | Name → Type | Type       |
| Spring-specific   | ✅          | ❌           | ❌          |
| Qualifier support | ✅          | Limited     | Via @Named |
| Recommended       | ✅          | ⚠️ Legacy   | ⚠️ Rare    |

🎯 **Interview line**

> “@Autowired is preferred in Spring-based applications.”

---

## 5️⃣ Singleton vs Prototype Scope

| Aspect            | Singleton         | Prototype       |
| ----------------- | ----------------- | --------------- |
| Instances         | One per container | New per request |
| Default           | ✅ Yes             | ❌ No            |
| Lifecycle managed | ✅ Full            | ❌ Creation only |
| Memory usage      | Low               | Higher          |
| Common use        | Services          | State objects   |

🎯 **Important trap**

> “Spring does NOT manage destruction of prototype beans.”

---

## 6️⃣ XML Configuration vs Java Config vs Annotations

| Aspect             | XML       | Java Config | Annotations |
| ------------------ | --------- | ----------- | ----------- |
| Readability        | ❌ Verbose | ✅ Good      | ✅ Best      |
| Type safety        | ❌ No      | ✅ Yes       | ✅ Yes       |
| Modern usage       | ❌ Rare    | ⚠️ Mixed    | ✅ Preferred |
| Compile-time check | ❌ No      | ✅ Yes       | ✅ Yes       |

🎯 **Production reality**

> “Most projects use annotations + Java config.”

---

## 7️⃣ @Bean vs @Component

| Feature             | @Bean    | @Component |
| ------------------- | -------- | ---------- |
| Used on             | Method   | Class      |
| Configuration style | Explicit | Implicit   |
| Third-party classes | ✅ Yes    | ❌ No       |
| Control             | High     | Medium     |

🎯 **Interview example**

> “@Bean is used when we don’t own the source code.”

---

## 8️⃣ JDK Dynamic Proxy vs CGLIB Proxy

| Aspect             | JDK Proxy       | CGLIB           |
| ------------------ | --------------- | --------------- |
| Interface required | ✅ Yes           | ❌ No            |
| Proxy mechanism    | Interface-based | Subclass-based  |
| Final methods      | ✅ Allowed       | ❌ Not allowed   |
| Performance        | Faster          | Slightly slower |
| Default            | ✅ Yes           | Fallback        |

🎯 **Interview killer line**

> “Spring prefers JDK proxies and falls back to CGLIB.”

---

## 9️⃣ AOP vs OOP

| Aspect          | OOP             | AOP                    |
| --------------- | --------------- | ---------------------- |
| Focus           | Business logic  | Cross-cutting concerns |
| Modularity      | Classes         | Aspects                |
| Code scattering | ❌ Yes           | ✅ No                   |
| Example         | Service methods | Logging, TX            |

🎯 **One-liner**

> “AOP complements OOP, it doesn’t replace it.”

---

## 🔟 Bean Lifecycle vs Object Lifecycle

| Aspect               | Java Object | Spring Bean |
| -------------------- | ----------- | ----------- |
| Creation             | `new`       | Container   |
| Dependency injection | ❌ No        | ✅ Yes       |
| Lifecycle callbacks  | ❌ No        | ✅ Yes       |
| Destruction hooks    | ❌ No        | ✅ Yes       |

🎯 **Interview clarity**

> “Spring bean lifecycle is richer than Java object lifecycle.”

---

## 1️⃣1️⃣ @PostConstruct vs InitializingBean vs init-method

| Feature   | @PostConstruct | InitializingBean | init-method |
| --------- | -------------- | ---------------- | ----------- |
| Style     | Annotation     | Interface        | XML/Java    |
| Coupling  | ❌ Low          | ❌ High           | ⚠️ Medium   |
| Preferred | ✅ Yes          | ❌ No             | ⚠️ Rare     |

🎯 **Interview line**

> “@PostConstruct is preferred due to low coupling.”

---

## 1️⃣2️⃣ @Qualifier vs @Primary

| Feature  | @Qualifier      | @Primary        |
| -------- | --------------- | --------------- |
| Scope    | Injection point | Bean definition |
| Priority | Explicit        | Default         |
| Usage    | Fine-grained    | Global default  |

🎯 **Interview tip**

> “@Qualifier overrides @Primary.”

---

## 1️⃣3️⃣ @Transactional vs Programmatic Transaction

| Aspect           | Declarative | Programmatic |
| ---------------- | ----------- | ------------ |
| Code cleanliness | ✅ Clean     | ❌ Noisy      |
| Flexibility      | ⚠️ Medium   | ✅ High       |
| Usage            | ✅ Preferred | ⚠️ Rare      |

🎯 **Interview answer**

> “Declarative transactions are preferred for clean architecture.”

---

## 1️⃣4️⃣ Spring Core vs Spring Boot

| Aspect        | Spring Core | Spring Boot |
| ------------- | ----------- | ----------- |
| Configuration | Manual      | Auto        |
| Setup time    | High        | Very low    |
| Learning      | Fundamental | Abstracted  |
| Production    | Complex     | Fast        |

🎯 **Interview clarity**

> “Spring Boot is built on top of Spring Core.”

---

## 1️⃣5️⃣ BeanPostProcessor vs BeanFactoryPostProcessor

| Feature  | BeanPostProcessor   | BeanFactoryPostProcessor |
| -------- | ------------------- | ------------------------ |
| Runs on  | Bean instance       | Bean definition          |
| Timing   | After instantiation | Before instantiation     |
| Use case | AOP, DI             | Modify config            |

🎯 **Interview killer**

> “BFPP modifies metadata, BPP modifies objects.”

---

## 1️⃣6️⃣ Lazy vs Eager Initialization

| Aspect        | Lazy      | Eager      |
| ------------- | --------- | ---------- |
| Bean creation | On demand | At startup |
| Startup time  | Faster    | Slower     |
| Memory        | Lower     | Higher     |

---

## 1️⃣7️⃣ @ComponentScan vs @Import

| Feature | @ComponentScan | @Import            |
| ------- | -------------- | ------------------ |
| Purpose | Auto discovery | Explicit inclusion |
| Control | Less           | More               |
| Usage   | Common         | Advanced           |

---

## 🎯 MASTER INTERVIEW SUMMARY (MEMORIZE)

> “Spring Core is about IoC, DI, lifecycle management, and proxy-based AOP. ApplicationContext is the preferred container, constructor injection is best practice, singleton is default scope, proxies enable cross-cutting concerns, and Spring Boot builds on top of Spring Core.”

---

## 🚀 WHAT NEXT?

Reply with **ONE number** 👇

1️⃣ **Spring Core MCQs (100+ tricky questions)**
2️⃣ **Spring Core vs Spring Boot – deep auto-config internals**
3️⃣ **Spring Core design patterns mapping**
4️⃣ **Printable PDF / interview cheat-sheet**
5️⃣ **Mock interview (senior-level Q&A)**

You’re now **interview-ready in Spring Core** 🔥


# 🔥 SPRING CORE – 30 REAL INTERVIEW SCENARIOS (WITH ANSWERS)

---

## 🟢 LEVEL 1–2 (FOUNDATION SCENARIOS)

---

### 1️⃣ NoSuchBeanDefinitionException

**❓ Scenario**
Application fails saying:

```
NoSuchBeanDefinitionException: No qualifying bean of type Engine
```

**💥 Cause**

* Bean not registered
* Missing `@ComponentScan`
* Class not annotated

**✅ Fix**

```java
@Component
public class Engine {}
```

```java
@ComponentScan("com.app")
```

🎯 **Interview line**

> “Spring couldn’t find the bean in the IoC container.”

---

### 2️⃣ NoUniqueBeanDefinitionException

**❓ Scenario**

```
expected single matching bean but found 2
```

**💥 Cause**
Two beans of same type.

**✅ Fix**

```java
@Qualifier("petrolEngine")
```

OR

```java
@Primary
```

🎯 Interview line

> “Ambiguity resolved using @Qualifier or @Primary.”

---

### 3️⃣ @Autowired is null

**❓ Scenario**
Autowired dependency is `null`.

**💥 Cause**

* Object created using `new`
* Bean not managed by Spring

**✅ Fix**
Always fetch from container:

```java
context.getBean(MyClass.class);
```

🎯 Interview line

> “Only Spring-managed beans get dependency injection.”

---

### 4️⃣ Field Injection Works but Interviewer Rejects It

**❓ Scenario**
Code works, interviewer says “bad design”.

**💥 Reason**

* Hidden dependency
* Poor testability

**✅ Fix**
Constructor injection.

🎯 Interview line

> “Constructor injection ensures immutability and fail-fast behavior.”

---

### 5️⃣ Circular Dependency Error

**❓ Scenario**

```
BeanCurrentlyInCreationException
```

**💥 Cause**
Constructor-based circular dependency.

**✅ Fix**

* Use setter injection
* Refactor design

🎯 Interview line

> “Constructor injection fails fast for circular dependencies.”

---

## 🟡 LEVEL 3–4 (REAL PROJECT SCENARIOS)

---

### 6️⃣ Singleton → Prototype Issue

**❓ Scenario**
Prototype bean behaves like singleton.

**💥 Cause**
Prototype injected once into singleton.

**✅ Fix**

```java
@Autowired
ObjectProvider<Order> provider;
```

🎯 Interview line

> “Prototype scope is resolved at injection time, not runtime.”

---

### 7️⃣ @PostConstruct Not Executed

**❓ Scenario**
Init method not called.

**💥 Causes**

* Bean not managed by Spring
* Method is `private`
* Wrong annotation package

**✅ Fix**

```java
@PostConstruct
public void init() {}
```

🎯 Interview line

> “Lifecycle callbacks work only for Spring-managed beans.”

---

### 8️⃣ @PreDestroy Not Called

**❓ Scenario**
Cleanup code not running.

**💥 Cause**

* Prototype scope
* JVM forced exit

**✅ Fix**
Use singleton + graceful shutdown.

🎯 Interview line

> “Spring does not manage destruction of prototype beans.”

---

### 9️⃣ @Transactional Not Working

**❓ Scenario**
Transaction not applied.

**💥 Causes**

* Method is `private`
* Self-invocation
* Bean not proxied

**✅ Fix**

* Make method `public`
* Call via proxy

🎯 Interview line

> “Transactional behavior works through proxies.”

---

### 🔟 Self-Invocation Transaction Problem

**❓ Scenario**
Internal method call skips transaction.

**💥 Cause**
Proxy bypass.

**✅ Fix**
Call via injected self proxy.

🎯 Interview line

> “Self-invocation bypasses Spring AOP proxy.”

---

## 🟠 LEVEL 4–6 (ADVANCED CORE SCENARIOS)

---

### 1️⃣1️⃣ AOP Not Triggering

**❓ Scenario**
Aspect code never executes.

**💥 Causes**

* Wrong pointcut
* Final method
* Proxy type mismatch

**✅ Fix**

```java
@EnableAspectJAutoProxy(proxyTargetClass = true)
```

🎯 Interview line

> “Spring AOP is proxy-based, not bytecode weaving.”

---

### 1️⃣2️⃣ JDK Proxy vs CGLIB Confusion

**❓ Scenario**
Class without interface not proxied.

**💥 Cause**
JDK proxy requires interface.

**✅ Fix**
Enable CGLIB.

🎯 Interview line

> “JDK proxies work on interfaces, CGLIB on classes.”

---

### 1️⃣3️⃣ BeanPostProcessor Confusion

**❓ Scenario**
Custom BPP not working.

**💥 Cause**

* Not registered as bean
* Wrong order

**✅ Fix**
Annotate with `@Component`.

🎯 Interview line

> “BeanPostProcessors are invoked for every bean.”

---

### 1️⃣4️⃣ @Value Not Injecting Property

**❓ Scenario**
Property value is null.

**💥 Cause**
Properties file not loaded.

**✅ Fix**

```java
@PropertySource("classpath:application.properties")
```

🎯 Interview line

> “Property resolution happens during dependency injection.”

---

### 1️⃣5️⃣ Profile-Specific Bean Not Loaded

**❓ Scenario**
`@Profile("dev")` bean ignored.

**💥 Cause**
Profile not active.

**✅ Fix**

```bash
-Dspring.profiles.active=dev
```

🎯 Interview line

> “Profiles are evaluated during container startup.”

---

## 🔴 LEVEL 6–8 (ARCHITECT / LEAD SCENARIOS)

---

### 1️⃣6️⃣ Mixing XML + Annotations Wrongly

**❓ Scenario**
Some beans missing.

**💥 Cause**
Component scan not enabled in XML.

**✅ Fix**

```xml
<context:component-scan base-package="com.app"/>
```

🎯 Interview line

> “Hybrid configuration must explicitly enable scanning.”

---

### 1️⃣7️⃣ Bean Loaded Twice

**❓ Scenario**
Same bean created twice.

**💥 Cause**

* XML + @Component
* Duplicate @Bean definitions

**✅ Fix**
Define bean only once.

🎯 Interview line

> “Spring allows overriding but warns in production.”

---

### 1️⃣8️⃣ Early Bean Initialization Issue

**❓ Scenario**
Bean initializes before dependencies ready.

**💥 Cause**
Static initialization or eager bean.

**✅ Fix**

```java
@Lazy
```

🎯 Interview line

> “Lazy beans are instantiated on first request.”

---

### 1️⃣9️⃣ ApplicationContextAware Misuse

**❓ Scenario**
Tight coupling to Spring.

**💥 Cause**
Overusing aware interfaces.

**✅ Fix**
Use DI instead.

🎯 Interview line

> “Aware interfaces are for framework-level code.”

---

### 2️⃣0️⃣ Event Listener Not Triggered

**❓ Scenario**
Custom event not received.

**💥 Cause**

* Event published before context ready
* Listener not registered

**✅ Fix**
Publish after context startup.

🎯 Interview line

> “Spring events are synchronous by default.”

---

## 🟣 EDGE-CASE / TRICK QUESTIONS

---

### 2️⃣1️⃣ Why @Autowired Works Without Setter?

**Answer**
Spring uses reflection + BeanPostProcessor.

---

### 2️⃣2️⃣ Why private @Transactional fails?

**Answer**
Proxies cannot override private methods.

---

### 2️⃣3️⃣ Why final methods break AOP?

**Answer**
CGLIB cannot override final methods.

---

### 2️⃣4️⃣ Why constructor injection fails circular dependency?

**Answer**
No partially constructed object available.

---

### 2️⃣5️⃣ Why BeanFactory rarely used?

**Answer**
Lacks enterprise features like AOP & events.

---

### 2️⃣6️⃣ How Spring resolves dependency order?

**Answer**
Topological sort of dependency graph.

---

### 2️⃣7️⃣ When BeanPostProcessor executes?

**Answer**
Before & after initialization phase.

---

### 2️⃣8️⃣ Can prototype beans use @PostConstruct?

**Answer**
Yes, but destruction not managed.

---

### 2️⃣9️⃣ Why Spring discourages field injection?

**Answer**
Breaks immutability and testability.

---

### 3️⃣0️⃣ How Spring achieves loose coupling?

**Answer**
IoC + DI + Interfaces + Proxies.

---

## 🎯 INTERVIEW GOLDEN SUMMARY

> “Most Spring Core issues come from misunderstanding IoC, DI order, bean scopes, lifecycle phases, and proxy-based AOP.”

If you **master these 30 scenarios**, you can handle **90% of Spring Core interviews** confidently.

---

Below is a **CLEAR → DEEP → INTERVIEW-PERFECT explanation of SPRING PROXIES**, with **mental models, diagrams, and real code**.
If you understand this, you unlock **AOP, @Transactional, @Async, Security, Caching**—basically **half of Spring**.

---

# 🔥 SPRING PROXIES — COMPLETE EXPLANATION

---

## 1️⃣ What is a Proxy? (Plain English)

A **proxy** is a **wrapper object** that sits **between the caller and the real object**.

Instead of calling your bean directly, Spring gives you a **proxy**, which:

1. Intercepts the method call
2. Executes extra logic (transaction, logging, security, etc.)
3. Delegates the call to the real object
4. Handles post-logic (commit/rollback, cleanup, etc.)

> **Key line for interview**
> “Spring does not modify your class; it wraps it with a proxy.”

---

## 2️⃣ Why Spring Needs Proxies

Spring uses proxies to implement **cross-cutting concerns** without polluting business code.

### Examples of cross-cutting concerns

* Transactions (`@Transactional`)
* Logging
* Security
* Metrics
* Caching
* Async execution

Without proxies → you would need to write this logic **inside every method** ❌

---

## 3️⃣ High-Level Call Flow (Mental Model)

```
Client Code
   |
   v
SPRING PROXY
   |
   |-- before logic (TX begin / logging / security)
   |
   v
REAL BEAN (Your class)
   |
   |-- after logic (TX commit / rollback)
   |
   v
Return to Client
```

---

## 4️⃣ Visual Architecture Diagram

![Image](https://miro.medium.com/v2/resize%3Afit%3A1400/1%2AJlhKkus6DoFVkQUx2iWIVg.png)

![Image](https://miro.medium.com/v2/resize%3Afit%3A1200/0%2ANCwXFZjXQUlLdLWb.png)

![Image](https://docs.spring.io/spring-framework/docs/4.2.x/spring-framework-reference/html/images/tx.png)

---

## 5️⃣ Real Code Example (Without Proxy vs With Proxy)

### ❌ Without Proxy (Plain Java)

```java
class OrderService {
    public void placeOrder() {
        System.out.println("Order placed");
    }
}
```

No transaction, no logging, no security.

---

### ✅ With Spring Proxy (@Transactional)

```java
@Service
public class OrderService {

    @Transactional
    public void placeOrder() {
        System.out.println("Order placed");
    }
}
```

What really happens internally:

```text
OrderServiceProxy.placeOrder()
    → start transaction
    → call OrderService.placeOrder()
    → commit / rollback
```

> You never call `OrderService` directly — you call **OrderServiceProxy**

---

## 6️⃣ How Spring Creates Proxies (Internally)

Spring creates proxies during **BeanPostProcessor phase**
(specifically via AOP infrastructure)

### Simplified lifecycle:

1. Bean instantiated
2. Dependencies injected
3. Spring checks: “Does this bean need AOP?”
4. If YES → create proxy
5. Proxy replaces original bean in IoC container

---

## 7️⃣ Types of Proxies in Spring (VERY IMPORTANT)

Spring has **TWO proxy mechanisms** 👇

---

## 🟦 1. JDK Dynamic Proxy

### Rules

* Works **only with interfaces**
* Proxy implements the interface
* Default behavior in Spring

### Example

```java
public interface PaymentService {
    void pay();
}

@Service
public class PaymentServiceImpl implements PaymentService {
    public void pay() {
        System.out.println("Payment done");
    }
}
```

Spring creates:

```text
PaymentServiceProxy implements PaymentService
```

### ✅ Pros

* Fast
* Simple

### ❌ Cons

* Requires interface

---

## 🟩 2. CGLIB Proxy

### Rules

* Works on **classes**
* Uses subclassing
* No interface needed

### Example

```java
@Service
public class EmailService {
    public void send() {
        System.out.println("Email sent");
    }
}
```

Spring creates:

```text
EmailService$$EnhancerBySpringCGLIB
```

### ❌ Restrictions

* Cannot proxy `final` classes
* Cannot override `final` methods
* Slightly slower than JDK proxy

---

## 8️⃣ Forcing Proxy Type (Interview Favorite)

```java
@EnableAspectJAutoProxy(proxyTargetClass = true)
```

| Value             | Result      |
| ----------------- | ----------- |
| `false` (default) | JDK Proxy   |
| `true`            | CGLIB Proxy |

> **Interview line**
> “Spring prefers JDK proxies, but falls back to CGLIB if no interface exists.”

---

## 9️⃣ Self-Invocation Problem (MOST ASKED)

### ❌ Problem Code

```java
@Service
public class UserService {

    @Transactional
    public void save() {
        update(); // ❌ self-invocation
    }

    @Transactional
    public void update() {
        System.out.println("Updated");
    }
}
```

### ❌ Why it fails

* `save()` calls `update()` **inside the same class**
* Call does **not go through proxy**
* Transaction on `update()` is skipped

---

### ✅ Correct Explanation (Say this!)

> “Spring AOP is proxy-based. Internal method calls bypass the proxy.”

---

### ✅ Fix 1: Call via proxy

```java
@Autowired
private UserService self;

public void save() {
    self.update();
}
```

---

### ✅ Fix 2: Refactor to another bean (BEST)

```java
@Service
class UpdateService {
    @Transactional
    public void update() {}
}
```

---

## 🔟 Method Visibility Rules (Tricky)

| Method Type | Proxied? | Reason              |
| ----------- | -------- | ------------------- |
| public      | ✅        | Proxy can intercept |
| protected   | ⚠️       | CGLIB only          |
| private     | ❌        | Cannot override     |
| final       | ❌        | Cannot override     |

> **Interview trap**
> “Why does @Transactional not work on private methods?”

---

## 1️⃣1️⃣ Proxy vs Real Bean (Debug Trick)

```java
System.out.println(bean.getClass());
```

Output example:

```
class com.app.OrderService$$EnhancerBySpringCGLIB
```

If you see `$$EnhancerBySpringCGLIB` → proxy exists ✅

---

## 1️⃣2️⃣ Where Proxies Are Used in Spring

| Feature         | Uses Proxy |
| --------------- | ---------- |
| @Transactional  | ✅          |
| @Async          | ✅          |
| @Cacheable      | ✅          |
| Spring Security | ✅          |
| Custom AOP      | ✅          |

---

## 1️⃣3️⃣ Common Proxy-Related Interview Questions

### ❓ Why Spring AOP doesn’t work on static methods?

**Answer:** Static methods belong to class, not instance → no proxying.

---

### ❓ Why final methods cannot be proxied?

**Answer:** CGLIB uses subclassing → final methods can’t be overridden.

---

### ❓ Is proxy created for every bean?

**Answer:** No. Only for beans matching AOP pointcuts.

---

## 1️⃣4️⃣ One-Shot Interview Explanation (MEMORIZE THIS)

> “Spring uses proxy-based AOP. During bean initialization, Spring checks if a bean needs cross-cutting behavior. If yes, it creates a proxy (JDK or CGLIB) and replaces the original bean in the container. All method calls go through the proxy, allowing Spring to apply transactions, logging, and security without modifying business code.”

---

## 🔑 KEYWORDS INTERVIEWERS LISTEN FOR

✔ Proxy-based AOP
✔ JDK vs CGLIB
✔ Self-invocation
✔ Cross-cutting concerns
✔ BeanPostProcessor
✔ Method interception

---

## 🚀 WHAT NEXT? (HIGHLY RECOMMENDED)

Reply with one number 👇

1️⃣ **Proxies + @Transactional deep dive (rollback rules, propagation)**
2️⃣ **Proxy debugging & common production bugs**
3️⃣ **Spring Security proxy flow (real interview topic)**
4️⃣ **Proxy vs AspectJ weaving (comparison)**
5️⃣ **Mock interview: I ask proxy questions, you answer**

You now understand **Spring proxies at senior level** 🔥
