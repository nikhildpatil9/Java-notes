

# 0) Folder Structure (Clean + Realistic)

```
src/main/java
  com.example.hibernate
    config/
      HibernateUtil.java
    entity/
      Student.java
      Course.java
      Order.java
    dao/
      StudentDao.java
    app/
      App.java

src/main/resources
  hibernate.cfg.xml
```

---

# 1) Hibernate Architecture (What each component does)

### ✅ The flow (real mental model)

* **Configuration** → reads `hibernate.cfg.xml` (DB info + mapping)
* **SessionFactory** → heavy object, creates Sessions (one per DB)
* **Session** → lightweight, represents a DB conversation (unit of work)
* **Persistence Context (1st-level cache)** → inside Session; tracks entities
* **Transaction** → ensures atomic commit/rollback
* **Flush** → Hibernate syncs memory changes to DB (SQL runs here)

---

# 2) Setup Code (Production safe)

## `hibernate.cfg.xml`

```xml
<hibernate-configuration>
  <session-factory>

    <!-- DB connection -->
    <property name="hibernate.connection.driver_class">org.postgresql.Driver</property>
    <property name="hibernate.connection.url">jdbc:postgresql://localhost:5432/testdb</property>
    <property name="hibernate.connection.username">postgres</property>
    <property name="hibernate.connection.password">admin</property>

    <!-- Dialect tells Hibernate what SQL flavor to generate -->
    <property name="hibernate.dialect">org.hibernate.dialect.PostgreSQLDialect</property>

    <!-- Dev only: shows SQL in console (turn OFF in production logs) -->
    <property name="hibernate.show_sql">true</property>
    <property name="hibernate.format_sql">true</property>

    <!-- Schema strategy:
         - update: convenient for local dev
         - validate: recommended for production (use Flyway/Liquibase for schema) -->
    <property name="hibernate.hbm2ddl.auto">update</property>

    <!-- Performance -->
    <property name="hibernate.jdbc.batch_size">50</property>
    <property name="hibernate.order_inserts">true</property>
    <property name="hibernate.order_updates">true</property>

    <!-- Map entity classes -->
    <mapping class="com.example.hibernate.entity.Student"/>
    <mapping class="com.example.hibernate.entity.Course"/>

  </session-factory>
</hibernate-configuration>
```

## `HibernateUtil.java` (SessionFactory singleton)

```java
package com.example.hibernate.config;

import org.hibernate.SessionFactory;
import org.hibernate.cfg.Configuration;

/**
 * WHAT:
 *  - Creates a single SessionFactory for the whole app.
 *
 * WHY:
 *  - SessionFactory is expensive (parses mappings, builds metadata, creates pools).
 *  - In real apps: create it once at startup and reuse it.
 */
public final class HibernateUtil {

    private static final SessionFactory SESSION_FACTORY = buildSessionFactory();

    private HibernateUtil() {}

    private static SessionFactory buildSessionFactory() {
        try {
            // Reads hibernate.cfg.xml from classpath automatically
            return new Configuration().configure().buildSessionFactory();
        } catch (Exception e) {
            // Fail fast: if Hibernate can't start, stop app immediately
            throw new ExceptionInInitializerError("SessionFactory build failed: " + e.getMessage());
        }
    }

    public static SessionFactory getSessionFactory() {
        return SESSION_FACTORY;
    }

    public static void shutdown() {
        // Close caches + connection pools
        SESSION_FACTORY.close();
    }
}
```

---

# 3) Entity Mapping (Foundation rules + correct style)

## `Student.java`

```java
package com.example.hibernate.entity;

import jakarta.persistence.*;
import java.util.ArrayList;
import java.util.List;

/**
 * WHAT:
 *  - Entity = Java class mapped to a DB table.
 *
 * RULES (important):
 *  1) Must have @Id (primary key)
 *  2) Must have a no-arg constructor (Hibernate uses reflection)
 *  3) Avoid heavy logic inside entity (keep domain logic simple)
 */
@Entity
@Table(name = "students")
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    // IDENTITY = DB generates ID on insert (Postgres: usually SERIAL/IDENTITY)
    private Long id;

    @Column(nullable = false, length = 100)
    private String name;

    private int age;

    /**
     * One Student has many Courses.
     *
     * mappedBy = "student" means:
     *  - Course table will store the FK (student_id)
     *  - This side is inverse (non-owning) side
     */
    @OneToMany(mappedBy = "student", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<Course> courses = new ArrayList<>();

    // Hibernate needs no-arg constructor
    public Student() {}

    public Student(String name, int age) {
        this.name = name;
        this.age = age;
    }

    // Helper methods to keep relation consistent (VERY IMPORTANT)
    public void addCourse(Course course) {
        courses.add(course);
        course.setStudent(this); // set FK side
    }

    public void removeCourse(Course course) {
        courses.remove(course);
        course.setStudent(null);
    }

    // getters/setters (keep normal)
    public Long getId() { return id; }
    public String getName() { return name; }
    public int getAge() { return age; }
    public void setName(String name) { this.name = name; }
    public void setAge(int age) { this.age = age; }
    public List<Course> getCourses() { return courses; }
}
```

## `Course.java`

```java
package com.example.hibernate.entity;

import jakarta.persistence.*;

@Entity
@Table(name = "courses")
public class Course {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String title;

    /**
     * Many Courses belong to one Student.
     *
     * This is the OWNING side because it has @JoinColumn (FK column).
     */
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "student_id") // FK column in courses table
    private Student student;

    public Course() {}

    public Course(String title) {
        this.title = title;
    }

    public Long getId() { return id; }
    public String getTitle() { return title; }
    public void setTitle(String title) { this.title = title; }
    public Student getStudent() { return student; }
    public void setStudent(Student student) { this.student = student; }
}
```

---

# 4) Session & Transaction (the correct pattern)

## Why transactions always?

Even for reads, use transactions:

* consistent reads
* better performance on some DBs
* avoids weird lazy-loading issues

## `StudentDao.java`

```java
package com.example.hibernate.dao;

import com.example.hibernate.config.HibernateUtil;
import com.example.hibernate.entity.Student;
import org.hibernate.Session;
import org.hibernate.Transaction;

import java.util.Optional;

public class StudentDao {

    /**
     * WHAT:
     *  - Persist new student into DB.
     *
     * WHY:
     *  - Transaction ensures atomic insert.
     *  - session.persist() makes entity "managed" in persistence context.
     */
    public Long create(Student student) {
        Transaction tx = null;

        try (Session session = HibernateUtil.getSessionFactory().openSession()) {
            tx = session.beginTransaction();

            // persist -> put entity into persistence context (managed state)
            session.persist(student);

            // flush happens automatically before commit
            tx.commit();

            // after commit, id is assigned (if using IDENTITY, it happens on insert)
            return student.getId();
        } catch (Exception e) {
            if (tx != null) tx.rollback(); // always rollback on error
            throw e; // in real app, wrap in custom exception
        }
    }

    /**
     * Read by ID (uses 1st-level cache inside session).
     */
    public Optional<Student> findById(Long id) {
        try (Session session = HibernateUtil.getSessionFactory().openSession()) {
            Transaction tx = session.beginTransaction();

            // session.get hits DB only if not present in 1st-level cache
            Student s = session.get(Student.class, id);

            tx.commit();
            return Optional.ofNullable(s);
        }
    }

    /**
     * Update using dirty checking:
     *  - Load entity -> modify fields -> commit
     *  - Hibernate automatically generates UPDATE without calling session.update()
     */
    public void updateName(Long id, String newName) {
        Transaction tx = null;

        try (Session session = HibernateUtil.getSessionFactory().openSession()) {
            tx = session.beginTransaction();

            Student s = session.get(Student.class, id);
            if (s == null) return;

            // DIRTY CHECKING:
            // Hibernate keeps snapshot of loaded entity.
            // On flush/commit, it compares snapshot vs current values,
            // then creates UPDATE statement only if changed.
            s.setName(newName);

            tx.commit();
        } catch (Exception e) {
            if (tx != null) tx.rollback();
            throw e;
        }
    }

    public void delete(Long id) {
        Transaction tx = null;

        try (Session session = HibernateUtil.getSessionFactory().openSession()) {
            tx = session.beginTransaction();

            Student s = session.get(Student.class, id);
            if (s != null) {
                // remove -> marks entity for deletion
                session.remove(s);
            }

            tx.commit();
        } catch (Exception e) {
            if (tx != null) tx.rollback();
            throw e;
        }
    }
}
```

---

# 5) Entity Lifecycle (with code proving each state)

## `App.java`

```java
package com.example.hibernate.app;

import com.example.hibernate.config.HibernateUtil;
import com.example.hibernate.dao.StudentDao;
import com.example.hibernate.entity.Course;
import com.example.hibernate.entity.Student;
import org.hibernate.Session;
import org.hibernate.Transaction;

public class App {

    public static void main(String[] args) {

        StudentDao dao = new StudentDao();

        // -------------------------
        // 1) TRANSIENT
        // -------------------------
        // New object, not tracked by Hibernate
        Student s = new Student("Nikhil", 27);

        // -------------------------
        // 2) PERSISTENT (MANAGED)
        // -------------------------
        // After persist, object becomes managed in persistence context
        Long id = dao.create(s);

        // -------------------------
        // 3) DETACHED
        // -------------------------
        // dao.create() closed session -> entity is now detached
        // changes WILL NOT auto-save now
        s.setAge(99); // no session -> no update

        // -------------------------
        // 4) MERGE to reattach
        // -------------------------
        Transaction tx = null;
        try (Session session = HibernateUtil.getSessionFactory().openSession()) {
            tx = session.beginTransaction();

            // merge copies detached object's state into managed entity
            Student managedCopy = (Student) session.merge(s);

            // managedCopy is persistent; changes will be saved
            managedCopy.setAge(28);

            tx.commit();
        } catch (Exception e) {
            if (tx != null) tx.rollback();
            throw e;
        }

        // Example of relationship
        try (Session session = HibernateUtil.getSessionFactory().openSession()) {
            tx = session.beginTransaction();

            Student st = session.get(Student.class, id);

            // Add courses (cascade=ALL => course inserts happen automatically)
            st.addCourse(new Course("Hibernate Mastery"));
            st.addCourse(new Course("JPA Deep Dive"));

            tx.commit();
        } finally {
            HibernateUtil.shutdown();
        }
    }
}
```

---

# 6) Fetch Types (LAZY vs EAGER) + LazyInitializationException

### Why LAZY is default best?

Because EAGER can:

* load too much data
* cause N+1
* slow down endpoints unexpectedly

### How LazyInitializationException happens?

If you access lazy relation **after session is closed**.

```java
Student s = dao.findById(id).orElseThrow();
// session already closed here
s.getCourses().size(); // 💥 LazyInitializationException
```

✅ Fix options (best → worst):

1. **Fetch Join in query** (best)
2. **Open Session in View** (web apps; use carefully)
3. Make relation EAGER (usually worst)

---

# 7) Queries (HQL / JPQL / Native) with comments

## HQL (Hibernate Query Language)

```java
try (Session session = HibernateUtil.getSessionFactory().openSession()) {
    Transaction tx = session.beginTransaction();

    // HQL uses entity names and field names, NOT table/column names
    var q = session.createQuery(
            "select s from Student s where s.age > :minAge",
            Student.class
    );
    q.setParameter("minAge", 20);

    var result = q.getResultList();

    tx.commit();
}
```

## Fetch Join (solves N+1)

```java
var students = session.createQuery(
    "select distinct s from Student s " +
    "left join fetch s.courses " +     // loads courses in same SQL
    "where s.age > :minAge",
    Student.class
).setParameter("minAge", 20)
 .getResultList();
```

## Native SQL

```java
var list = session.createNativeQuery(
        "select * from students where age > ?",
        Student.class
).setParameter(1, 20)
 .getResultList();
```

---

# 8) Caching (1st level vs 2nd level) — with proof

## ✅ First Level Cache (always ON)

Inside one Session:

```java
try (Session session = HibernateUtil.getSessionFactory().openSession()) {
    Transaction tx = session.beginTransaction();

    Student a = session.get(Student.class, 1L); // hits DB
    Student b = session.get(Student.class, 1L); // DOES NOT hit DB (same session cache)

    tx.commit();
}
```

## Second Level Cache (optional)

* shared across sessions
* needs provider (Ehcache, Infinispan, etc.)
  If you want, I’ll give you **full Ehcache setup** next.

---

# 9) Performance Tuning (Real production issues + fixes)

## A) N+1 Problem

**Symptom:** too many SQL statements when loading relations.

✅ Fix: **JOIN FETCH** or **Batch fetching**
Example JOIN FETCH already shown above.

## B) Batch Inserts

Best for importing large data:

```java
int batchSize = 50;
for (int i = 1; i <= 1000; i++) {
    session.persist(new Student("S" + i, 20));

    // Flush + clear periodically:
    // - flush: sends SQL to DB
    // - clear: clears persistence context memory
    if (i % batchSize == 0) {
        session.flush();
        session.clear();
    }
}
```

---

# 10) save vs persist vs merge (Most asked interview point)

### `persist(entity)`

* JPA standard
* returns `void`
* makes entity **managed**
* insert happens on flush/commit

### `save(entity)` (Hibernate legacy)

* returns generated id
* similar to persist but not JPA standard

### `merge(entity)`

* used when object is **detached**
* returns a **managed copy**
* original object stays detached

---

# 11) Hibernate vs JPA vs Spring Data JPA (when to use what)

* **JPA** = specification (interfaces/annotations)
* **Hibernate** = implementation (does the real work + extra features)
* **Spring Data JPA** = productivity layer (repositories, pagination, query derivation)

Even if you use Spring Data JPA, Hibernate concepts still apply:

* persistence context
* dirty checking
* lazy loading
* N+1
* transactions

---

# ✅ What I will teach you next (choose a path)

To go **even deeper with code + comments**, I can continue with:

1. **Dirty Checking Internals** (snapshot, flush modes, state transitions)
2. **All Relationships** (OneToOne, ManyToMany, JoinTable, mappedBy, orphanRemoval)
3. **Locks & Concurrency** (Optimistic vs Pessimistic locking with code)
4. **2nd Level Cache with Ehcache** (full working config + demo)
5. **Spring Boot + Hibernate** (same concepts + production patterns)

If you say **“continue”**, I’ll start with **Hibernate internals: Persistence Context + Flush + Dirty Checking** with a **mega diagram style explanation and code comments**.
Perfect 👍
We’ll **continue with an in-depth Hibernate QUERY deep dive**, because **querying is where most production bugs, performance issues, and interview traps happen**.

I’ll explain **EVERY query type**, **WHEN to use**, **HOW Hibernate executes it internally**, and **COMMON MISTAKES**, with **heavy inline comments**.

---

# 🔎 HIBERNATE QUERY — COMPLETE DEEP DIVE

![Image](https://media.geeksforgeeks.org/wp-content/uploads/20231228130408/Basic-Program-in-Hibernate.png)

![Image](https://miro.medium.com/0%2AjTyJ97IO-JMgvFoL)

![Image](https://miro.medium.com/v2/resize%3Afit%3A1400/1%2A_zs41Z8GWPfHSf3Opd7I5g.jpeg)

![Image](https://miro.medium.com/v2/resize%3Afit%3A1400/1%2Aac10DMVTwx87NxeLzeOh4A.png)

---

## 1️⃣ How Hibernate Executes a Query (Internals First)

### Mental Model (VERY IMPORTANT)

```
Java Code
   ↓
Hibernate Query API (HQL / JPQL / Criteria / Native)
   ↓
Hibernate Query Translator
   ↓
SQL Generation (Dialect-specific)
   ↓
JDBC PreparedStatement
   ↓
ResultSet
   ↓
Entity Hydration (Objects created + cached)
   ↓
Persistence Context (1st-level cache)
```

📌 **Key Insight**

* Hibernate **never returns raw rows**
* It always returns **managed entities** (unless projection)

---

## 2️⃣ Types of Queries in Hibernate (All of them)

| Type             | Uses Entity? | SQL Control | Use Case            |
| ---------------- | ------------ | ----------- | ------------------- |
| HQL              | ✅            | ❌           | Most Hibernate apps |
| JPQL             | ✅            | ❌           | JPA standard        |
| Criteria API     | ✅            | ❌           | Dynamic queries     |
| Native SQL       | ❌            | ✅           | Complex DB logic    |
| Projection (DTO) | ⚠️           | ❌           | Performance         |

---

# 3️⃣ HQL (Hibernate Query Language) — CORE

### 🔑 Rule

> HQL works on **ENTITY NAMES and FIELD NAMES**, NOT table/column names.

---

### ✅ Basic HQL Example

```java
try (Session session = sf.openSession()) {
    Transaction tx = session.beginTransaction();

    /*
     WHAT:
      - Querying Student entity
     WHY:
      - Hibernate converts this to SQL automatically
     NOTE:
      - "Student" = Entity class name
      - "age" = Java field name
    */
    List<Student> students =
        session.createQuery(
            "from Student where age > :minAge",
            Student.class
        )
        .setParameter("minAge", 20)
        .getResultList();

    tx.commit();
}
```

### Generated SQL (Conceptually)

```sql
SELECT id, name, age
FROM students
WHERE age > ?
```

---

## 4️⃣ SELECT Variants (Important)

### A) Select All

```java
from Student
```

### B) Select Specific Fields (Projection)

```java
select s.name, s.age from Student s
```

⚠️ Returns `Object[]`, **NOT entities**

---

## 5️⃣ WHERE, AND, OR, LIKE, IN

```java
from Student s
where s.age >= 18
  and s.name like 'N%'
  and s.id in (1,2,3)
```

📌 Hibernate converts this into **PreparedStatement**
📌 Safe from SQL injection

---

## 6️⃣ ORDER BY, GROUP BY, HAVING

```java
select s.age, count(s)
from Student s
group by s.age
having count(s) > 1
order by s.age desc
```

⚠️ **GROUP BY requires projection**, not entities

---

# 7️⃣ JOINs in Hibernate (CRITICAL FOR PERFORMANCE)

![Image](https://thorben-janssen.com/wp-content/uploads/2017/01/EntityModel.png)

![Image](https://miro.medium.com/v2/resize%3Afit%3A1400/1%2AuobR6gf5lxWgRGuE67pxEw.png)

![Image](https://media.geeksforgeeks.org/wp-content/uploads/20230108224957/Fetchtype.png)

---

## A) Normal JOIN (⚠️ DANGEROUS)

```java
select s
from Student s
join s.courses c
```

❌ **Problem**

* Hibernate still loads `courses` lazily
* Causes **N+1 problem**

---

## B) FETCH JOIN (🔥 PRODUCTION SOLUTION)

```java
select distinct s
from Student s
left join fetch s.courses
```

### WHY this is powerful

* Loads `Student + Courses` in **ONE SQL**
* No LazyInitializationException
* No N+1

📌 **Always use `distinct`**
Hibernate returns duplicate rows due to JOIN

---

## 8️⃣ N+1 Problem (Explained Clearly)

### ❌ Bad Code

```java
List<Student> list = session.createQuery("from Student", Student.class).list();

for (Student s : list) {
    s.getCourses().size(); // triggers query PER student
}
```

### SQL Produced

```
1 query → students
N queries → courses
```

### ✅ Fix (JOIN FETCH)

```java
select distinct s from Student s left join fetch s.courses
```

---

# 9️⃣ Pagination (MUST in production)

```java
List<Student> page =
    session.createQuery("from Student order by id", Student.class)
           .setFirstResult(0)   // OFFSET
           .setMaxResults(10)   // LIMIT
           .getResultList();
```

📌 Hibernate uses:

```sql
LIMIT 10 OFFSET 0
```

---

# 🔟 Aggregate Queries

```java
Long count =
    session.createQuery(
        "select count(s) from Student s",
        Long.class
    ).getSingleResult();
```

---

# 11️⃣ Named Parameters vs Positional

### Named (Recommended)

```java
where age > :age
```

### Positional (Avoid)

```java
where age > ?1
```

---

# 12️⃣ JPQL (Same as HQL, JPA standard)

```java
TypedQuery<Student> q =
    entityManager.createQuery(
        "select s from Student s where s.age > :age",
        Student.class
    );
```

📌 Hibernate internally still executes it

---

# 13️⃣ Criteria API (Dynamic Queries)

![Image](https://media.geeksforgeeks.org/wp-content/uploads/20220225110254/HibernateCriteriaQueries.jpg)

![Image](https://miro.medium.com/1%2AWwcldjLVifw2N4Ha3uIY_g.png)

---

### When to use Criteria?

* Filters are optional
* Dynamic search screens
* Avoid string concatenation

---

### Criteria Example (with comments)

```java
CriteriaBuilder cb = session.getCriteriaBuilder();

/*
 WHAT:
  - CriteriaQuery defines structure of query
 WHY:
  - Type-safe and dynamic
*/
CriteriaQuery<Student> cq = cb.createQuery(Student.class);

Root<Student> root = cq.from(Student.class);

/*
 Dynamic condition:
  age > 20
*/
cq.select(root)
  .where(cb.gt(root.get("age"), 20));

List<Student> list = session.createQuery(cq).getResultList();
```

📌 Internally Hibernate still generates SQL

---

# 14️⃣ Native SQL (Use Carefully)

```java
List<Student> students =
    session.createNativeQuery(
        "SELECT * FROM students WHERE age > ?",
        Student.class
    )
    .setParameter(1, 20)
    .getResultList();
```

### Use cases

* Stored procedures
* Vendor-specific SQL
* Complex analytics queries

❌ Avoid for simple CRUD

---

# 15️⃣ DTO Projection (BEST PRACTICE)

### Why?

* Avoid loading full entities
* Faster
* Safer for APIs

---

### DTO Class

```java
public record StudentDTO(String name, int age) {}
```

### Query

```java
List<StudentDTO> list =
    session.createQuery(
        "select new com.example.dto.StudentDTO(s.name, s.age) " +
        "from Student s",
        StudentDTO.class
    ).getResultList();
```

📌 Hibernate **does NOT manage DTOs**
📌 No persistence context overhead

---

# 16️⃣ Query Cache (Advanced)

```properties
hibernate.cache.use_query_cache=true
```

```java
query.setCacheable(true);
```

📌 Only cache **read-heavy, rarely-changing** queries

---

# 17️⃣ Flush vs Commit (VERY IMPORTANT)

| Action   | What happens               |
| -------- | -------------------------- |
| flush()  | SQL sent to DB             |
| commit() | flush + transaction commit |

### Example

```java
session.persist(s);
session.flush();  // SQL executed
// transaction still open
```

---

# 18️⃣ Common Production Mistakes 🚨

❌ Using EAGER everywhere
❌ No pagination
❌ No JOIN FETCH
❌ Returning entities directly to API
❌ Not using DTOs
❌ Massive result sets
❌ Native SQL everywhere

---

# 🧠 Interview Gold Questions (Query-focused)

1. Difference between JOIN and FETCH JOIN?
2. Why DISTINCT needed in fetch join?
3. How Hibernate solves SQL injection?
4. When does Hibernate hit DB?
5. Why Criteria API is slow sometimes?
6. How pagination works internally?
7. When to use native queries?
8. What causes N+1?

---

# 🔥 What should we continue with next?

I strongly recommend **next step in this order**:

👉 **NEXT:**

### 🧠 Hibernate Internals

* Persistence Context
* Dirty Checking
* Snapshot mechanism
* Flush modes
* SQL generation timing

Say **“continue with internals”** and I’ll give you **MEGA-diagram level explanation + code proving each behavior** 💪
