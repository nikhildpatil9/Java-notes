## 🔥 **SPRING CORE – ONE MEGA DIAGRAM FOR DEPENDENCY INJECTION (DI)**

### *(Injection types • conflict resolution • priorities • lifecycle • code + description)*

Spring Framework

---

---

# 🧠 ONE MEGA ASCII DIAGRAM — **SPRING DI END-TO-END**

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                                APPLICATION START                              │
└──────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1️⃣ CLASS SCANNING / REGISTRATION                                             │
│   - @Component / @Service / @Repository                                       │
│   - @Configuration + @Bean                                                    │
│   - XML <bean>                                                                │
└──────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2️⃣ BEAN DEFINITIONS CREATED                                                   │
│   BeanDefinition = {                                                          │
│     beanName, type, scope, primary?, qualifiers?, lazy?, order?               │
│   }                                                                            │
└──────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3️⃣ APPLICATIONCONTEXT INITIALIZATION                                         │
│   - BeanFactory prepared                                                      │
│   - PostProcessors registered                                                 │
│     * BeanFactoryPostProcessor                                                 │
│     * BeanPostProcessor                                                       │
└──────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 4️⃣ INJECTION POINT DETECTED                                                   │
│   - Constructor parameter                                                     │
│   - Field (@Autowired)                                                        │
│   - Setter / Method                                                           │
│   -> DependencyDescriptor created                                              │
└──────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 5️⃣ CANDIDATE RESOLUTION (BY TYPE FIRST)                                      │
│   RequiredType = PaymentService                                               │
│   Candidates = { upiPaymentService, cardPaymentService }                      │
└──────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 🔥 6️⃣ CONFLICT RESOLUTION (STRICT PRIORITY ORDER)                            │
│                                                                              │
│   1. @Qualifier("beanName")  ← HIGHEST PRIORITY                               │
│   2. @Primary                                                         │
│   3. Bean name == variable name                                               │
│   4. @Priority / @Order (mostly for collections)                              │
│   5. Single candidate? → inject                                               │
│   ❌ Else → NoUniqueBeanDefinitionException                                   │
└──────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 7️⃣ BEAN CREATION                                                             │
│   - Constructor called                                                        │
│   - Dependencies injected                                                     │
│   - @PostConstruct                                                            │
│   - BeanPostProcessors (proxying, AOP)                                        │
└──────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 8️⃣ READY-TO-USE BEAN (IN APPLICATION CONTEXT)                                │
└──────────────────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────────────────┐
│                               SOURCE CODE                                    │
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ CLASS LEVEL (TYPE) ANNOTATIONS                                           │  │
│  │                                                                          │  │
│  │  @Component / @Service / @Repository / @Controller  ◄── (BEAN CREATION) │  │
│  │  @Configuration                                   ◄── (CONFIG CLASS)    │  │
│  │  @Scope("singleton"/"prototype")                 ◄── (LIFECYCLE)        │  │
│  │  @Lazy                                           ◄── (INIT TIMING)       │  │
│  │  @Primary                                        ◄── (DI PRIORITY)       │  │
│  │  @Qualifier("beanName")                           ◄── (DI FILTER)        │  │
│  │                                                                          │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ CONSTRUCTOR LEVEL ANNOTATIONS                                           │  │
│  │                                                                          │  │
│  │  @Autowired           ◄── (OPTIONAL since Spring 4.3+)                  │  │
│  │  @Qualifier           ◄── (SELECT SPECIFIC BEAN)                         │  │
│  │                                                                          │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ FIELD LEVEL ANNOTATIONS                                                 │  │
│  │                                                                          │  │
│  │  @Autowired           ◄── (INJECT DEPENDENCY)                            │  │
│  │  @Qualifier           ◄── (RESOLVE CONFLICT)                             │  │
│  │  @Value               ◄── (INJECT CONFIG VALUE)                          │  │
│  │                                                                          │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ METHOD / SETTER LEVEL ANNOTATIONS                                       │  │
│  │                                                                          │  │
│  │  @Autowired           ◄── (SETTER / METHOD INJECTION)                    │  │
│  │  @PostConstruct       ◄── (AFTER DI COMPLETE)                            │  │
│  │                                                                          │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                         SPRING CONTAINER (IoC)                               │
│                                                                              │
│  ClassPathScanningCandidateComponentProvider                                 │
│     └── Reads @Component, @Service, @Configuration                            │
│                                                                              │
│  BeanDefinition                                                              │
│     ├── type                                                                  │
│     ├── scope                                                                 │
│     ├── primary?                                                             │
│     ├── qualifiers                                                           │
│                                                                              │
│  AutowireCapableBeanFactory                                                   │
│     └── Processes @Autowired, @Qualifier                                     │
│                                                                              │
│  PropertySourcesPlaceholderConfigurer                                        │
│     └── Processes @Value                                                      │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                     DEPENDENCY RESOLUTION (ORDER)                            │
│                                                                              │
│  1️⃣ Match by TYPE                                                           │
│  2️⃣ @Qualifier (field / param / type)                                       │
│  3️⃣ @Primary (class level)                                                   │
│  4️⃣ Bean name = variable name                                                │
│  5️⃣ @Order / @Priority (collections)                                        │
│  ❌ Else → NoUniqueBeanDefinitionException                                   │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                       FULLY INITIALIZED BEAN                                 │
│        (Dependencies injected → @PostConstruct called)                       │
└──────────────────────────────────────────────────────────────────────────────┘

---

# 🧩 CODE WALKTHROUGH (MATCHING THE DIAGRAM)

## 🎯 Step 1–2: Define Abstraction + Implementations

```java
public interface PaymentService {
    void pay();
}
```

```java
@Component
public class UpiPaymentService implements PaymentService {
    public void pay() {
        System.out.println("Paid using UPI");
    }
}
```

```java
@Component
@Primary
public class CardPaymentService implements PaymentService {
    public void pay() {
        System.out.println("Paid using Card");
    }
}
```

**Description**

* Two beans of same **type**
* One marked `@Primary` → default choice

---

## 🎯 Step 4–6: Injection Point + Conflict Resolution

### ✅ Constructor Injection (BEST)

```java
@Component
public class OrderService {

    private final PaymentService paymentService;

    public OrderService(PaymentService paymentService) {
        this.paymentService = paymentService;
    }
}
```

✔ Spring sees **multiple candidates**
✔ No `@Qualifier`
✔ Uses `@Primary` → `CardPaymentService`

---

## 🥇 `@Qualifier` OVERRIDES EVERYTHING

```java
@Component
public class OrderService {

    private final PaymentService paymentService;

    public OrderService(
        @Qualifier("upiPaymentService") PaymentService paymentService) {
        this.paymentService = paymentService;
    }
}
```

**Rule**

> `@Qualifier` > `@Primary` > name > order

---

## 🧠 Name-Based Resolution (Often Missed)

```java
@Autowired
private PaymentService cardPaymentService;
```

✔ Variable name == bean name
✔ Works **only if no qualifier present**

---

## 🔢 `@Priority` / `@Order` (COLLECTION INJECTION)

```java
@Component
@Order(1)
public class UpiPaymentService implements PaymentService {}
```

```java
@Component
@Order(2)
public class CardPaymentService implements PaymentService {}
```

```java
@Autowired
private List<PaymentService> services;
```

✔ Injects **ALL beans**
✔ Order respected
✔ NO conflict

---

# 🔁 ALL INJECTION TYPES (WITH NOTES)

| Injection Type | Code                        | Notes            |
| -------------- | --------------------------- | ---------------- |
| Constructor    | `public A(B b)`             | ✅ Best           |
| Field          | `@Autowired B b;`           | ❌ Avoid          |
| Setter         | `setB(B b)`                 | ⚠️ Optional deps |
| Method         | `@Autowired void init(B b)` | ⚠️ Rare          |

---

# 🧠 INTERNAL CLASSES (INTERVIEW FAVORITE)

| Class                        | Responsibility     |
| ---------------------------- | ------------------ |
| `ApplicationContext`         | Container          |
| `BeanFactory`                | Bean creation      |
| `BeanDefinition`             | Metadata           |
| `AutowireCapableBeanFactory` | DI engine          |
| `DependencyDescriptor`       | Injection metadata |

---

# 🚨 COMMON FAILURE SCENARIOS (PRODUCTION)

❌ Multiple beans, no qualifier
❌ Multiple `@Primary` beans
❌ Circular dependency with constructors
❌ Field injection hides failures
❌ Prototype injected into singleton without proxy

---

# 🧠 ONE-LINE MEMORY RULES

* **DI is resolved by TYPE first**
* **@Qualifier beats @Primary**
* **Constructor injection = fail-fast**
* **Collections avoid conflicts**
* **Spring injects before `@PostConstruct`**

---

# 🎯 FINAL ONE-LOOK SUMMARY

```
DI Resolution Order:
Type
 → @Qualifier
 → @Primary
 → Bean Name
 → @Order / @Priority
 → Exception
```

---
