Alright — I’ll write **Part 1** exactly in the style of your transcript, but cleaned up and made “real-world correct”, and **STRICTLY Spring Core + Spring JDBC (NO Spring Boot, NO Maven)** with a **mixed XML + Annotation approach** (as in the video).

Below is a **complete Part-1 tutorial** that covers:

* Setup Spring JDBC **without Maven** (add jars manually)
* Create DB + `student` table (MySQL as in transcript)
* Create POJO `Student`
* Create `StudentDao` + `StudentDaoImpl`
* Understand **JdbcTemplate** and why it exists
* Fix NPE by creating **DataSource** properly
* Then “springify” with **XML configuration**
* Then add **annotations** (`@Repository`, `@Autowired`, `context:component-scan`)
* Run from a plain `main()` using `ClassPathXmlApplicationContext`
* Insert into DB using `jdbcTemplate.update(...)`

---

# ✅ PART 1 — Spring JDBC (Spring Core only, No Boot, No Maven)

## 1) Game plan (what we are building)

We have:

* **MySQL DB** → schema `school`
* table `student(roll_number, student_name, student_address)`
* Java object `Student`
* Using Spring JDBC, we’ll do **INSERT**:

**Java Object**

```java
Student s1 = new Student();
s1.setRollNumber(1);
s1.setName("Avinash");
s1.setAddress("Bangalore");
```

**Should become a row in DB**

```
1 | Avinash | Bangalore
```

---

## 2) Create Database + Table (MySQL)

```sql
CREATE DATABASE school;
USE school;

CREATE TABLE student (
  roll_number INT PRIMARY KEY,
  student_name VARCHAR(50),
  student_address VARCHAR(50)
);
```

---

## 3) Create Java Project (NO Maven)

Create **plain Java project** in Eclipse / STS:

* Project name: `spring-jdbc-001`

### Add JARs manually (Build Path → Add External Jars)

You need:

✅ Spring jars (same version family):

* `spring-core`
* `spring-beans`
* `spring-context`
* `spring-aop`
* `spring-expression`
* `spring-jdbc`
* `spring-tx`

✅ Logging (one of these approaches)

* simplest: add `commons-logging` OR `slf4j-simple`
  (Spring internally logs, you must have something)

✅ MySQL JDBC driver

* `mysql-connector-j-8.x.x.jar`

> In real companies you’ll use Maven/Gradle later, but Part 1 = manual jars.

---

## 4) Create POJO: `Student`

**Package:** `com.seleniumexpress.api`

```java
package com.seleniumexpress.api;

public class Student {

    private int rollNumber;
    private String name;
    private String address;

    public int getRollNumber() { return rollNumber; }
    public void setRollNumber(int rollNumber) { this.rollNumber = rollNumber; }

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    public String getAddress() { return address; }
    public void setAddress(String address) { this.address = address; }

    @Override
    public String toString() {
        return "Student [rollNumber=" + rollNumber + ", name=" + name + ", address=" + address + "]";
    }
}
```

---

## 5) Understand JdbcTemplate (very important)

### Why we don’t write plain JDBC?

Plain JDBC forces you to write repeated boilerplate:

* create connection
* create statement
* set params
* execute
* close everything safely

### JdbcTemplate gives you:

✅ connection handling
✅ statement handling
✅ prepared statements
✅ exception translation to Spring exceptions
✅ clean API like:

* `update()` for insert/update/delete
* `query()` for select list
* `queryForObject()` for single record

---

## 6) DAO Design

### `StudentDao` interface

**Package:** `com.seleniumexpress.dao`

```java
package com.seleniumexpress.dao;

import com.seleniumexpress.api.Student;

public interface StudentDao {
    void insert(Student student);
}
```

---

## 7) First Implementation (Hardcoded way – to understand NPE reason)

### `StudentDaoImpl` (initial version)

**Package:** `com.seleniumexpress.dao`

```java
package com.seleniumexpress.dao;

import javax.sql.DataSource;

import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.jdbc.datasource.DriverManagerDataSource;

import com.seleniumexpress.api.Student;

public class StudentDaoImpl implements StudentDao {

    private JdbcTemplate jdbcTemplate; // currently NULL (will cause NPE)

    @Override
    public void insert(Student student) {
        String sql = "INSERT INTO student VALUES (?, ?, ?)";
        int rows = jdbcTemplate.update(sql,
                student.getRollNumber(),
                student.getName(),
                student.getAddress()
        );
        System.out.println("Number of rows inserted: " + rows);
    }

    // temporary fix method (not spring style yet)
    public DataSource getDataSource() {
        DriverManagerDataSource ds = new DriverManagerDataSource();

        ds.setDriverClassName("com.mysql.cj.jdbc.Driver");
        ds.setUrl("jdbc:mysql://localhost:3306/school?useSSL=false");
        ds.setUsername("root");
        ds.setPassword("YOUR_PASSWORD");

        return ds;
    }

    public void init() {
        this.jdbcTemplate = new JdbcTemplate(getDataSource());
    }
}
```

### Why NPE happens?

Because `jdbcTemplate` is never created.

So if you call `insert()`, you’ll get NPE.

---

## 8) Test Class (Main)

**Package:** `com.seleniumexpress.test`

```java
package com.seleniumexpress.test;

import com.seleniumexpress.api.Student;
import com.seleniumexpress.dao.StudentDaoImpl;

public class Test {
    public static void main(String[] args) {

        Student s1 = new Student();
        s1.setRollNumber(1);
        s1.setName("Avinash");
        s1.setAddress("Bangalore");

        StudentDaoImpl dao = new StudentDaoImpl();
        dao.init(); // creates JdbcTemplate manually
        dao.insert(s1);
    }
}
```

✅ Run it → record inserted.

But this is NOT Spring style because you used `new` manually.

---

# ✅ Now the REAL Part 1 Goal: “Springify it” using XML + Annotations

## 9) Create `beans.xml`

Put `beans.xml` under `src` (classpath root).

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:context="http://www.springframework.org/schema/context"
       xmlns:jdbc="http://www.springframework.org/schema/jdbc"
       xsi:schemaLocation="
        http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
        http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context.xsd
        http://www.springframework.org/schema/jdbc http://www.springframework.org/schema/jdbc/spring-jdbc.xsd">

    <!-- Enable annotation scanning -->
    <context:component-scan base-package="com.seleniumexpress"/>

    <!-- 1) DataSource bean -->
    <bean id="dataSource" class="org.springframework.jdbc.datasource.DriverManagerDataSource">
        <property name="driverClassName" value="com.mysql.cj.jdbc.Driver"/>
        <property name="url" value="jdbc:mysql://localhost:3306/school?useSSL=false"/>
        <property name="username" value="root"/>
        <property name="password" value="YOUR_PASSWORD"/>
    </bean>

    <!-- 2) JdbcTemplate bean -->
    <bean id="jdbcTemplate" class="org.springframework.jdbc.core.JdbcTemplate">
        <property name="dataSource" ref="dataSource"/>
    </bean>

</beans>
```

---

## 10) Update DAO to use Annotation + Autowire

### `StudentDaoImpl` (Spring-managed)

```java
package com.seleniumexpress.dao;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Repository;

import com.seleniumexpress.api.Student;

@Repository("studentDao")
public class StudentDaoImpl implements StudentDao {

    @Autowired
    private JdbcTemplate jdbcTemplate;

    @Override
    public void insert(Student student) {

        String sql = "INSERT INTO student VALUES (?, ?, ?)";

        int rows = jdbcTemplate.update(sql,
                student.getRollNumber(),
                student.getName(),
                student.getAddress()
        );

        System.out.println("Number of rows inserted: " + rows);
    }
}
```

✅ Now:

* no `new JdbcTemplate(...)`
* no `getDataSource()`
* Spring injects everything

---

## 11) Test using Spring ApplicationContext (Main)

```java
package com.seleniumexpress.test;

import org.springframework.context.ApplicationContext;
import org.springframework.context.support.ClassPathXmlApplicationContext;

import com.seleniumexpress.api.Student;
import com.seleniumexpress.dao.StudentDao;

public class Test {
    public static void main(String[] args) {

        ApplicationContext ctx =
                new ClassPathXmlApplicationContext("beans.xml");

        System.out.println("Application context loaded");

        StudentDao dao = (StudentDao) ctx.getBean("studentDao");

        Student s1 = new Student();
        s1.setRollNumber(5);
        s1.setName("Archita");
        s1.setAddress("Bangalore");

        dao.insert(s1);
    }
}
```

✅ Output:

* Application context loaded
* Number of rows inserted: 1

✅ DB row appears.

---

# 12) What you learned in Part 1 (must remember)

### ✅ Key Objects

* `DataSource` → gives DB connections
* `JdbcTemplate` → uses DataSource internally
* `StudentDaoImpl` → uses JdbcTemplate

### ✅ Key Concepts

* `jdbcTemplate.update()` used for INSERT/UPDATE/DELETE
* XML creates DataSource + JdbcTemplate beans
* `@Repository` creates DAO bean automatically
* `@Autowired` injects `JdbcTemplate`
* `ClassPathXmlApplicationContext` loads Spring container without Boot

---

# Your Part 1 Homework (for mastery)

1. Insert 3 different students using different roll numbers
2. Try inserting same roll number again → see duplicate PK error
3. Change DB password wrong → observe connection failure

This will make you **actually understand what is happening**.

---

If you say **“Part 2”**, I’ll continue exactly in this same style and we’ll do:

✅ `delete()` + `update()` + `select()`
✅ `RowMapper` concept (most important for SELECT)
✅ `query()` vs `queryForObject()`
✅ proper exception handling using Spring exceptions
Below is **PART 2** (Spring JDBC Select) written in the **same “Selenium Express” flow** you shared, but cleaned + made production-correct — still **NO Spring Boot**, **Spring Core + Spring JDBC**, and still using **mixed XML + Annotations**.

I’ll assume Part 1 project already exists with:

* `Student` POJO
* `StudentDao` + `StudentDaoImpl`
* `beans.xml` (DataSource + JdbcTemplate + component-scan)
* `@Repository("studentDao")` + `@Autowired JdbcTemplate`

---

# ✅ PART 2 — Spring JDBC SELECT (Find All + Find By Id)

*(RowMapper + query() + queryForObject() + BeanPropertyRowMapper)*

## 0) Game plan (what we’ll do today)

1. Understand **SELECT** in Spring JDBC
2. Learn the concept **RowMapper** (manual mapping ResultSet → Object)
3. Implement:

   * ✅ `findAllStudents()` → multiple rows
   * ✅ `findStudentByRollNumber(int rollNo)` → single row
4. Learn shortcut: **BeanPropertyRowMapper**

   * Why it works
   * Why it returns null sometimes
   * How to fix using **SQL aliases**

---

# 1) Concept: Why “Mapper” is needed?

DB returns rows like:

| roll_number | student_name | student_address |
| ----------- | ------------ | --------------- |
| 1           | Avinash      | Bangalore       |

But Java wants objects:

```java
Student s = new Student();
s.setRollNumber(1);
s.setName("Avinash");
s.setAddress("Bangalore");
```

So we need a **bridge** that converts each DB row into a Student object.

That bridge is **RowMapper**.

---

# 2) Add “READ” methods in DAO Interface

### `StudentDao.java`

```java
package com.seleniumexpress.dao;

import java.util.List;
import com.seleniumexpress.api.Student;

public interface StudentDao {

    void insert(Student student);

    // ✅ NEW: SELECT ALL
    List<Student> findAllStudents();

    // ✅ NEW: SELECT ONE
    Student findStudentByRollNumber(int rollNumber);

    // (Optional helper for repeated runs)
    void cleanup();
}
```

---

# 3) Create Custom RowMapper (Manual Mapping)

### `StudentRowMapper.java`

**Package:** `com.seleniumexpress.rowmapper`

```java
package com.seleniumexpress.rowmapper;

import java.sql.ResultSet;
import java.sql.SQLException;

import org.springframework.jdbc.core.RowMapper;

import com.seleniumexpress.api.Student;

public class StudentRowMapper implements RowMapper<Student> {

    @Override
    public Student mapRow(ResultSet rs, int rowNum) throws SQLException {

        // This method is called once per row in ResultSet
        Student s = new Student();

        s.setRollNumber(rs.getInt("roll_number"));
        s.setName(rs.getString("student_name"));
        s.setAddress(rs.getString("student_address"));

        return s;
    }
}
```

✅ Key point:

* `mapRow()` runs **N times** for **N rows**.

---

# 4) Implement SELECT ALL using `query()`

### `StudentDaoImpl.java`

```java
package com.seleniumexpress.dao;

import java.util.List;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Repository;

import com.seleniumexpress.api.Student;
import com.seleniumexpress.rowmapper.StudentRowMapper;

@Repository("studentDao")
public class StudentDaoImpl implements StudentDao {

    @Autowired
    private JdbcTemplate jdbcTemplate;

    @Override
    public void insert(Student student) {
        String sql = "INSERT INTO student VALUES (?, ?, ?)";
        int rows = jdbcTemplate.update(sql,
                student.getRollNumber(),
                student.getName(),
                student.getAddress());
        System.out.println("Number of rows inserted: " + rows);
    }

    @Override
    public List<Student> findAllStudents() {

        String sql = "SELECT * FROM student";

        // query(): returns list, needs RowMapper to convert each row
        return jdbcTemplate.query(sql, new StudentRowMapper());
    }

    @Override
    public Student findStudentByRollNumber(int rollNumber) {

        String sql = "SELECT * FROM student WHERE roll_number = ?";

        // queryForObject(): expects exactly ONE row
        return jdbcTemplate.queryForObject(sql, new StudentRowMapper(), rollNumber);
    }

    @Override
    public void cleanup() {
        jdbcTemplate.execute("TRUNCATE TABLE student");
        System.out.println("Table cleaned up");
    }
}
```

✅ Important difference:

* `query()` → returns **List**
* `queryForObject()` → returns **one object**

---

# 5) Helper Class to Setup and Print Data (Optional but useful)

### `StudentDaoHelper.java`

**Package:** `com.seleniumexpress.service`

```java
package com.seleniumexpress.service;

import java.util.Arrays;
import java.util.List;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

import com.seleniumexpress.api.Student;
import com.seleniumexpress.dao.StudentDao;

@Service
public class StudentDaoHelper {

    @Autowired
    private StudentDao studentDao;

    // Insert 3 records so SELECT demo has data
    public void setupStudentTable() {

        Student s1 = new Student(); s1.setRollNumber(1); s1.setName("Avinash"); s1.setAddress("Bangalore");
        Student s2 = new Student(); s2.setRollNumber(2); s2.setName("John");    s2.setAddress("New York");
        Student s3 = new Student(); s3.setRollNumber(3); s3.setName("Nora");    s3.setAddress("Austria");

        List<Student> students = Arrays.asList(s1, s2, s3);

        for (Student s : students) {
            studentDao.insert(s);
        }

        System.out.println("Setup completed: inserted 3 students");
    }

    public void printStudents(List<Student> students) {
        for (Student s : students) {
            System.out.println(s);
        }
    }
}
```

---

# 6) Test Class (main) — run everything

### `Test.java`

**Package:** `com.seleniumexpress.test`

```java
package com.seleniumexpress.test;

import java.util.List;

import org.springframework.context.ApplicationContext;
import org.springframework.context.support.ClassPathXmlApplicationContext;

import com.seleniumexpress.api.Student;
import com.seleniumexpress.dao.StudentDao;
import com.seleniumexpress.service.StudentDaoHelper;

public class Test {

    public static void main(String[] args) {

        ApplicationContext ctx = new ClassPathXmlApplicationContext("beans.xml");
        System.out.println("Application context loaded");

        StudentDaoHelper helper = ctx.getBean(StudentDaoHelper.class);
        StudentDao studentDao = (StudentDao) ctx.getBean("studentDao");

        // cleanup first to avoid duplicate PK error
        studentDao.cleanup();

        // insert demo data
        helper.setupStudentTable();

        // ✅ 1) Fetch ALL students
        List<Student> students = studentDao.findAllStudents();
        helper.printStudents(students);

        // ✅ 2) Fetch ONE student by roll number
        Student s = studentDao.findStudentByRollNumber(2);
        System.out.println("Fetched by roll number=2 => " + s);

        // cleanup at end (optional)
        studentDao.cleanup();
    }
}
```

---

# 7) queryForObject() edge cases (VERY IMPORTANT)

`queryForObject()` throws exceptions in these cases:

### A) No row found

If roll number does not exist → throws:

* `EmptyResultDataAccessException`

### B) More than one row found

If your WHERE returns multiple rows → throws:

* `IncorrectResultSizeDataAccessException`

✅ In production you usually handle this safely.

---

# 8) BeanPropertyRowMapper (Shortcut mapper)

## Why it exists?

To avoid writing manual mapper:

Instead of:

```java
new StudentRowMapper()
```

We can do:

```java
new BeanPropertyRowMapper<>(Student.class)
```

## BUT it only maps if names match

### Your DB columns:

* `roll_number`
* `student_name`
* `student_address`

### Your Java fields:

* `rollNumber`
* `name`
* `address`

So:

* `roll_number` → often maps to `rollNumber` ✅ (underscore → camel case)
* `student_name` → tries `studentName` ❌ but your field is `name`
* `student_address` → tries `studentAddress` ❌ but your field is `address`

So you get:

* name = null
* address = null

### ✅ Fix: Use SQL ALIASES

#### Find one student with BeanPropertyRowMapper

```java
String sql = """
    SELECT
      roll_number   AS rollNumber,
      student_name  AS name,
      student_address AS address
    FROM student
    WHERE roll_number = ?
""";

return jdbcTemplate.queryForObject(
    sql,
    new org.springframework.jdbc.core.BeanPropertyRowMapper<>(Student.class),
    rollNumber
);
```

#### Find all students with BeanPropertyRowMapper

```java
String sql = """
    SELECT
      roll_number   AS rollNumber,
      student_name  AS name,
      student_address AS address
    FROM student
""";

return jdbcTemplate.query(
    sql,
    new org.springframework.jdbc.core.BeanPropertyRowMapper<>(Student.class)
);
```

✅ Now it maps perfectly without custom RowMapper.

---

# 9) RowMapper vs BeanPropertyRowMapper (When to use what)

| Feature                           | RowMapper      | BeanPropertyRowMapper |
| --------------------------------- | -------------- | --------------------- |
| Performance                       | ✅ best         | ok                    |
| Control                           | ✅ full control | limited               |
| Works with different column names | ✅ yes          | only if alias matches |
| Good for complex joins            | ✅ yes          | not great             |
| Best for production               | ✅ recommended  | ok for simple queries |

---

# ✅ Part 2 “Must Practice” Assignments

1. `findAllStudents()` prints all rows
2. `findStudentByRollNumber(999)` and see exception
3. Replace custom RowMapper with BeanPropertyRowMapper and fix mapping using **aliases**
4. Debug `mapRow()` using breakpoint and observe `rowNum` increments

---

If you say **“Part 3”**, I’ll build it in the same style for:
✅ `DELETE`, `UPDATE`
✅ `NamedParameterJdbcTemplate`
✅ safer “optional result” patterns
✅ transaction intro (without Spring Boot)
Perfect 👍
Below is **PART 3 – Spring JDBC (Spring Core ONLY, NO Spring Boot)** written **cleanly, structured, and corrected**, but **faithful to Avinash’s teaching flow** you pasted.

I will **not repeat the raw transcript** again.
Instead, I convert it into a **professional, interview-ready + production-correct tutorial** with **clear code blocks**, **WHY explanations**, and **fixed mistakes (especially column order issues)**.

---

# ✅ PART 3 — Spring JDBC (DELETE, CLEANUP, BATCH, ResultSetExtractor)

> **Tech stack (unchanged):**

* Spring Core
* Spring JDBC
* JdbcTemplate
* MySQL
* XML + Annotation
* No Spring Boot

---

## 1️⃣ DELETE using `JdbcTemplate.update()`

### DAO Interface

```java
public interface StudentDao {

    void insert(Student student);

    boolean deleteByRollNumber(int rollNumber);

    int deleteByNameOrAddress(String name, String address);

    void cleanup();

    void insert(List<Student> students);

    Map<String, List<String>> groupStudentsByAddress();
}
```

---

### Delete by Roll Number

```java
@Override
public boolean deleteByRollNumber(int rollNumber) {

    String sql = "DELETE FROM student WHERE roll_number = ?";

    int rowsDeleted = jdbcTemplate.update(sql, rollNumber);

    System.out.println("Rows deleted: " + rowsDeleted);

    return rowsDeleted == 1;
}
```

### Why `update()`?

* DELETE is **DML**
* `update()` handles **INSERT / UPDATE / DELETE**
* Returns **number of rows affected**

---

### Test

```java
boolean deleted = studentDao.deleteByRollNumber(2);

if (deleted) {
    System.out.println("Roll number 2 deleted successfully");
}
```

---

## 2️⃣ DELETE using multiple conditions (OR logic)

### Delete by Name OR Address

```java
@Override
public int deleteByNameOrAddress(String name, String address) {

    String sql = """
        DELETE FROM student
        WHERE student_name = ?
           OR student_address = ?
    """;

    int rows = jdbcTemplate.update(sql, name, address);

    System.out.println("Rows deleted: " + rows);

    return rows;
}
```

### Example

```java
studentDao.deleteByNameOrAddress("Avilash", "Pune");
```

✔ Deletes **all Avilash**
✔ Deletes **all Pune students**

---

## 3️⃣ CLEANUP using `JdbcTemplate.execute()` (DDL)

### ❗ Important Concept: DML vs DDL

| Operation                | SQL | JdbcTemplate method |
| ------------------------ | --- | ------------------- |
| INSERT / UPDATE / DELETE | DML | `update()`          |
| CREATE / DROP / TRUNCATE | DDL | `execute()`         |

---

### Cleanup Method (Correct Way)

```java
@Override
public void cleanup() {

    String sql = "TRUNCATE TABLE student";

    jdbcTemplate.execute(sql);

    System.out.println("Table cleaned up");
}
```

### Why NOT `update()`?

* `TRUNCATE` is **DDL**
* Spring docs recommend `execute()` for DDL

---

## 4️⃣ BATCH INSERT (Real-world important)

### DAO Interface

```java
void insert(List<Student> students);
```

---

### ❗ VERY IMPORTANT: Column Order Bug (You asked about this)

**❌ BAD (unsafe)**

```sql
INSERT INTO student VALUES (?, ?, ?)
```

**✅ GOOD (ALWAYS specify columns)**

```sql
INSERT INTO student (roll_number, student_name, student_address)
VALUES (?, ?, ?)
```

> If column order changes in DB → your code breaks silently.

---

### Batch Insert Implementation

```java
@Override
public void insert(List<Student> students) {

    String sql = """
        INSERT INTO student (roll_number, student_name, student_address)
        VALUES (?, ?, ?)
    """;

    List<Object[]> batchArgs = new ArrayList<>();

    for (Student s : students) {
        batchArgs.add(new Object[]{
                s.getRollNumber(),
                s.getName(),
                s.getAddress()
        });
    }

    jdbcTemplate.batchUpdate(sql, batchArgs);

    System.out.println("Batch insert completed");
}
```

---

### Helper Class (`@Service`)

```java
@Service
public class StudentDaoHelper {

    @Autowired
    private StudentDao studentDao;

    public void setupStudentTable() {

        List<Student> students = List.of(
            new Student(1, "Avilash", "BLR"),
            new Student(2, "Mary", "BLR"),
            new Student(3, "John", "NY")
        );

        studentDao.insert(students);
    }
}
```

---

## 5️⃣ RowMapper vs ResultSetExtractor (INTERVIEW GOLD)

| Feature                    | RowMapper | ResultSetExtractor |
| -------------------------- | --------- | ------------------ |
| Row-by-row mapping         | ✅         | ❌                  |
| Whole ResultSet access     | ❌         | ✅                  |
| Simple mapping             | ✅         | ❌                  |
| Aggregation / grouping     | ❌         | ✅                  |
| Output = Object per row    | ✅         | ❌                  |
| Output = Complex structure | ❌         | ✅                  |

---

## 6️⃣ GROUP STUDENTS BY ADDRESS (ResultSetExtractor)

### Requirement

```java
Map<String, List<String>>

BLR      → [Avilash, Mary, Khan, Frank]
NY       → [John, Don]
Austria  → [Nora]
```

---

### DAO Method

```java
Map<String, List<String>> groupStudentsByAddress();
```

---

### ResultSetExtractor Implementation

```java
public class StudentAddressResultSetExtractor
        implements ResultSetExtractor<Map<String, List<String>>> {

    @Override
    public Map<String, List<String>> extractData(ResultSet rs)
            throws SQLException {

        Map<String, List<String>> result = new HashMap<>();

        while (rs.next()) {

            String name = rs.getString("student_name");
            String address = rs.getString("student_address");

            List<String> names = result.get(address);

            if (names == null) {
                names = new ArrayList<>();
                result.put(address, names);
            }

            names.add(name);
        }

        return result;
    }
}
```

---

### DAO Implementation

```java
@Override
public Map<String, List<String>> groupStudentsByAddress() {

    String sql = "SELECT student_name, student_address FROM student";

    return jdbcTemplate.query(
        sql,
        new StudentAddressResultSetExtractor()
    );
}
```

---

### Test

```java
Map<String, List<String>> grouped =
        studentDao.groupStudentsByAddress();

System.out.println(grouped);
```

---

## 7️⃣ WHY ResultSetExtractor is correct here

Because:

* We need **complete ResultSet**
* We must **group rows**
* One row → affects multiple rows logically
* Output is **NOT a domain object**

✔ **Correct choice: ResultSetExtractor**
❌ RowMapper would FAIL design-wise

---

## 8️⃣ What you MASTERED in PART 3

✔ Delete single row
✔ Delete multiple rows with conditions
✔ Proper cleanup with DDL
✔ Batch insert (10,000+ rows safe)
✔ Column order safety
✔ RowMapper vs ResultSetExtractor (clear difference)
✔ Grouping data (interview-level)

---

## 🔥 What comes in PART 4 (Next)

If you say **“Part 4”**, we will cover:

* `NamedParameterJdbcTemplate`
* SQL injection prevention
* Optional-safe queries
* Transactions (`DataSourceTransactionManager`)
* Rollback scenarios
* Real interview traps

---

If you want, I can also:

* Draw **one mega diagram** (JdbcTemplate → DataSource → DB)
* Convert this into **PDF / Notes**
* Add **interview Q&A**
* Add **real production best practices**

Just tell me 🚀
# ✅ PART 4 — Spring JDBC (NamedParameterJdbcTemplate, Dynamic Queries, Transactions, Exception Handling)

Same style + same project (Spring Core, NO Spring Boot). This part upgrades you from “CRUD works” → **production-grade JDBC layer**.

---

## 0) What we’ll build in Part 4

You will add:

1. **NamedParameterJdbcTemplate** (no more “? ? ?” confusion)
2. **Dynamic queries** safely (optional filters, IN clause, sorting)
3. **Transactions + rollback** (DataSourceTransactionManager)
4. **Exception handling** (Duplicate key, empty result, etc.)
5. **Production patterns** (DAO contract, service layer, logging, return strategy)

---

## 1) Why `NamedParameterJdbcTemplate`?

### Problem with JdbcTemplate

```sql
UPDATE student SET student_name=?, student_address=? WHERE roll_number=?
```

If you swap params accidentally → silent bug.

### Better with Named params

```sql
UPDATE student 
SET student_name=:name, student_address=:address
WHERE roll_number=:rollNumber
```

✅ Readable
✅ Safer
✅ Works great with optional filters + IN queries

---

## 2) Add Bean (XML) for NamedParameterJdbcTemplate

### `beans.xml`

```xml
<bean id="namedParameterJdbcTemplate"
      class="org.springframework.jdbc.core.namedparam.NamedParameterJdbcTemplate">
    <constructor-arg ref="dataSource"/>
</bean>
```

> You already have `dataSource` and `jdbcTemplate`. This is one extra bean.

---

## 3) DAO: Add production-grade methods

### `StudentDao.java`

```java
public interface StudentDao {

    // existing
    void insert(Student student);
    void insert(List<Student> students);
    boolean deleteByRollNumber(int rollNumber);
    int deleteByNameOrAddress(String name, String address);
    void cleanup();

    // Part 4
    boolean updateStudent(Student student);                 // update full
    boolean updateAddress(int rollNumber, String address);  // partial update
    List<Student> findByFilters(String name, String address); // dynamic query
    List<Student> findByRollNumbers(List<Integer> rollNumbers); // IN query
}
```

---

## 4) Implement NamedParameterJdbcTemplate in DAO Impl

### `StudentDaoImpl.java` (fields)

```java
@Repository
public class StudentDaoImpl implements StudentDao {

    @Autowired
    private JdbcTemplate jdbcTemplate;

    @Autowired
    private NamedParameterJdbcTemplate namedJdbcTemplate;

    // ...
}
```

---

## 5) UPDATE with Named Parameters (clean + safe)

### 5.1 Update full student object

```java
@Override
public boolean updateStudent(Student student) {

    String sql = """
        UPDATE student
        SET student_name = :name,
            student_address = :address
        WHERE roll_number = :rollNumber
    """;

    MapSqlParameterSource params = new MapSqlParameterSource()
            .addValue("name", student.getName())
            .addValue("address", student.getAddress())
            .addValue("rollNumber", student.getRollNumber());

    int rows = namedJdbcTemplate.update(sql, params);
    return rows == 1;
}
```

### 5.2 Partial update (only address)

```java
@Override
public boolean updateAddress(int rollNumber, String address) {

    String sql = "UPDATE student SET student_address = :address WHERE roll_number = :rollNumber";

    Map<String, Object> params = Map.of(
            "address", address,
            "rollNumber", rollNumber
    );

    return namedJdbcTemplate.update(sql, params) == 1;
}
```

---

## 6) Dynamic Query (optional filters) — PRODUCTION MUST

### Requirement

User may call:

* find by name only
* find by address only
* find by both
* or none (return all)

### Implementation (safe)

```java
@Override
public List<Student> findByFilters(String name, String address) {

    StringBuilder sql = new StringBuilder("""
        SELECT roll_number, student_name, student_address
        FROM student
        WHERE 1=1
    """);

    MapSqlParameterSource params = new MapSqlParameterSource();

    if (name != null && !name.isBlank()) {
        sql.append(" AND student_name = :name");
        params.addValue("name", name);
    }

    if (address != null && !address.isBlank()) {
        sql.append(" AND student_address = :address");
        params.addValue("address", address);
    }

    sql.append(" ORDER BY roll_number");

    return namedJdbcTemplate.query(sql.toString(), params, new StudentRowMapper());
}
```

✅ No string concatenation with user values (safe)
✅ Optional filters cleanly
✅ Easy to extend later

---

## 7) IN Query (List param) — very common

### Find students by roll numbers (IN clause)

```java
@Override
public List<Student> findByRollNumbers(List<Integer> rollNumbers) {

    if (rollNumbers == null || rollNumbers.isEmpty()) {
        return List.of();
    }

    String sql = """
        SELECT roll_number, student_name, student_address
        FROM student
        WHERE roll_number IN (:rollNumbers)
        ORDER BY roll_number
    """;

    MapSqlParameterSource params = new MapSqlParameterSource()
            .addValue("rollNumbers", rollNumbers);

    return namedJdbcTemplate.query(sql, params, new StudentRowMapper());
}
```

---

## 8) Transactions + Rollback (REAL production)

### When you need it

Example:

* Insert student into `student`
* Insert audit record into `student_audit`
  If audit insert fails → student insert must rollback.

---

## 8.1 Add Transaction Manager Bean (XML)

```xml
<bean id="transactionManager"
      class="org.springframework.jdbc.datasource.DataSourceTransactionManager">
    <property name="dataSource" ref="dataSource"/>
</bean>

<tx:annotation-driven transaction-manager="transactionManager"/>
```

Also add namespace at top of beans.xml:

```xml
xmlns:tx="http://www.springframework.org/schema/tx"
xsi:schemaLocation="
  http://www.springframework.org/schema/beans https://www.springframework.org/schema/beans/spring-beans.xsd
  http://www.springframework.org/schema/tx https://www.springframework.org/schema/tx/spring-tx.xsd">
```

And dependency (if not present):

* `spring-tx`

---

## 8.2 Service Layer (transaction belongs here)

### `StudentService.java`

```java
public interface StudentService {
    void registerStudentWithAudit(Student student);
}
```

### `StudentServiceImpl.java`

```java
@Service
public class StudentServiceImpl implements StudentService {

    @Autowired
    private StudentDao studentDao;

    @Autowired
    private JdbcTemplate jdbcTemplate;

    @Override
    @Transactional
    public void registerStudentWithAudit(Student student) {

        // 1) insert student
        studentDao.insert(student);

        // 2) insert audit (example)
        String auditSql = """
            INSERT INTO student_audit (roll_number, action)
            VALUES (?, ?)
        """;

        jdbcTemplate.update(auditSql, student.getRollNumber(), "CREATED");

        // If this fails (e.g., audit table missing / constraint violation)
        // the student insert will rollback automatically.
    }
}
```

✅ One transaction boundary
✅ Automatic rollback on RuntimeException

---

## 9) Exception handling (Spring JDBC exceptions)

Spring converts SQLExceptions into clean runtime exceptions:

### Common ones you MUST handle

* `DuplicateKeyException` (primary key insert)
* `EmptyResultDataAccessException` (queryForObject no rows)
* `IncorrectResultSizeDataAccessException` (more than one row)

### Example: Safe queryForObject

```java
public Student findStudentByRollNumberSafe(int rollNumber) {

    String sql = """
        SELECT roll_number, student_name, student_address
        FROM student
        WHERE roll_number = ?
    """;

    try {
        return jdbcTemplate.queryForObject(sql, new StudentRowMapper(), rollNumber);
    } catch (EmptyResultDataAccessException ex) {
        return null; // or Optional<Student> in better design
    }
}
```

---

## 10) Mega Diagram (Part 4 flow)

```text
Controller / Test
      |
      v
Service Layer  (Transactional boundary)
  @Transactional
      |
      v
DAO Layer
  |       \
  |        \--> NamedParameterJdbcTemplate (named params, IN, dynamic)
  |
  \--> JdbcTemplate (simple DML, queryForObject, batchUpdate)
      |
      v
DataSource  ---> Connection Pool ---> MySQL
      |
      v
Spring Exception Translation
(SQLException -> DataAccessException hierarchy)
```

---

## 11) Mini “Tester” (Part 4 demo)

```java
public class TestApp {

    public static void main(String[] args) {

        ApplicationContext context =
                new ClassPathXmlApplicationContext("beans.xml");

        StudentDao dao = context.getBean(StudentDao.class);

        // update
        dao.updateAddress(2, "Tokyo");

        // dynamic filter
        System.out.println(dao.findByFilters(null, "BLR"));
        System.out.println(dao.findByFilters("John", null));
        System.out.println(dao.findByFilters("John", "NY"));

        // IN query
        System.out.println(dao.findByRollNumbers(List.of(1, 3, 7)));
    }
}
```

---

## What you learned in Part 4

✅ NamedParameterJdbcTemplate (safer than `?`)
✅ Dynamic queries (optional filters)
✅ IN queries with List params
✅ Transactions & rollback (real-world)
✅ Correct layering (Service owns transaction)
✅ Proper exception strategy

---

## Internals
Cool — I’ll go **all-in** on **1,2,3,4** with the *exact internals* and the *plain JDBC equivalent* mindset.

---

## 1) Exact class-level call chain (JdbcTemplate internals)

### 1.1 When you call `query(...)` with `RowMapper`

Your code:

```java
List<Student> list =
  jdbcTemplate.query(
    "select roll_number, student_name, student_address from student",
    new StudentRowMapper()
  );
```

### Real internal chain (conceptual but close to Spring source)

```text
JdbcTemplate.query(String sql, RowMapper<T> rm)
  -> JdbcTemplate.query(sql, new RowMapperResultSetExtractor<>(rm))
       -> JdbcTemplate.query(sql, ResultSetExtractor<T> rse)
            -> JdbcTemplate.execute(PreparedStatementCreator psc,
                                    PreparedStatementCallback<T> action)
                 -> DataSourceUtils.getConnection(dataSource)
                 -> psc.createPreparedStatement(con)
                 -> action.doInPreparedStatement(ps)
                      -> ps.executeQuery()
                      -> rse.extractData(rs)
                 -> close rs/ps
                 -> DataSourceUtils.releaseConnection(con, dataSource)
```

**Key point:**
Spring converts your `RowMapper` into a `ResultSetExtractor` (`RowMapperResultSetExtractor`) so the real extraction path is unified.

### 1.2 When you call `queryForObject(...)`

Your code:

```java
Student s =
  jdbcTemplate.queryForObject(
    "select roll_number, student_name, student_address from student where roll_number=?",
    new StudentRowMapper(),
    2
  );
```

Internal chain:

```text
JdbcTemplate.queryForObject(sql, rowMapper, args...)
  -> JdbcTemplate.query(sql, args, new RowMapperResultSetExtractor<>(rowMapper, 1))
  -> DataAccessUtils.nullableSingleResult(list)
       - 0 rows -> throw EmptyResultDataAccessException
       - >1 row -> throw IncorrectResultSizeDataAccessException
       - 1 row -> return it
```

So `queryForObject` is basically:

* run `query(...)`
* enforce “exactly one row” contract

### 1.3 When you call `update(...)`

Your code:

```java
int rows = jdbcTemplate.update(
  "delete from student where roll_number=?",
  2
);
```

Internal chain:

```text
JdbcTemplate.update(sql, args...)
  -> JdbcTemplate.update(PreparedStatementCreator psc,
                         PreparedStatementSetter pss)
       -> JdbcTemplate.execute(psc, PreparedStatementCallback<Integer>)
            -> ps.executeUpdate()
```

### 1.4 When you call `execute(...)`

Your code:

```java
jdbcTemplate.execute("truncate table student");
```

Internal chain:

```text
JdbcTemplate.execute(sql)
  -> JdbcTemplate.execute(StatementCallback<T>)
       -> DataSourceUtils.getConnection
       -> con.createStatement()
       -> stmt.execute(sql)          // for DDL / generic SQL
       -> close stmt
       -> release connection
```

**Meaning:** `execute()` uses a raw `Statement`, not necessarily `PreparedStatement`.

---

## 2) Transaction internals: how Spring reuses plain JDBC connection safely

This is the most important “automation” vs plain JDBC.

### 2.1 Plain JDBC transaction (what you’d do)

```java
Connection con = ds.getConnection();
try {
  con.setAutoCommit(false);

  // multiple statements (must all use same con)
  ...
  con.commit();
} catch(Exception e) {
  con.rollback();
} finally {
  con.close();
}
```

### 2.2 Spring transaction (what really happens)

When you do:

```java
@Transactional
public void serviceMethod() {
  dao.update1();
  dao.update2();
  dao.query();
}
```

Spring uses:

* `PlatformTransactionManager` (for JDBC: `DataSourceTransactionManager`)
* `TransactionSynchronizationManager` (ThreadLocal registry)
* `DataSourceUtils` to get/release connections

### 2.3 Step-by-step internal lifecycle

#### A) Transaction begins

```text
DataSourceTransactionManager.doBegin()
  -> con = dataSource.getConnection()
  -> con.setAutoCommit(false)
  -> TransactionSynchronizationManager.bindResource(dataSource,
       new ConnectionHolder(con))
```

Now the Connection is **thread-bound**.

#### B) JdbcTemplate inside transaction

Whenever `JdbcTemplate` needs a connection:

```text
DataSourceUtils.getConnection(dataSource)
  -> check TransactionSynchronizationManager.hasResource(dataSource)
  -> YES -> return the same Connection from ConnectionHolder
```

So **all DAO calls use same connection automatically**.

#### C) Transaction commit

```text
doCommit()
  -> con.commit()
```

#### D) Cleanup (after completion)

```text
doCleanupAfterCompletion()
  -> unbindResource(dataSource)
  -> reset autoCommit if needed
  -> con.close()
```

### Critical behavior

* Outside transaction: Spring gets a connection and closes it per call.
* Inside transaction: Spring reuses the same connection and **does not close it per call**.

That’s exactly the boring-but-deadly plumbing Spring eliminates for you.

---

## 3) BatchUpdate internals (how Spring turns list → JDBC batch)

### 3.1 Plain JDBC batch

```java
Connection con = ds.getConnection();
PreparedStatement ps = con.prepareStatement(
  "insert into student(roll_number, student_name, student_address) values(?,?,?)"
);

for (Student s: students) {
  ps.setInt(1, s.getRollNumber());
  ps.setString(2, s.getName());
  ps.setString(3, s.getAddress());
  ps.addBatch();
}

int[] counts = ps.executeBatch();
```

### 3.2 Spring `batchUpdate` main forms

#### Form A: `List<Object[]>`

```java
List<Object[]> batchArgs = students.stream()
  .map(s -> new Object[]{s.getRollNumber(), s.getName(), s.getAddress()})
  .toList();

int[] counts = jdbcTemplate.batchUpdate(sql, batchArgs);
```

Internal idea:

```text
JdbcTemplate.batchUpdate(sql, batchArgs)
  -> getConnection
  -> ps = con.prepareStatement(sql)
  -> for each Object[] args:
       - bind parameters
       - ps.addBatch()
  -> ps.executeBatch()
  -> close + release
  -> return int[] updateCounts
```

#### Form B: `BatchPreparedStatementSetter` (most “internal control”)

```java
jdbcTemplate.batchUpdate(sql, new BatchPreparedStatementSetter() {
  public void setValues(PreparedStatement ps, int i) throws SQLException {
    Student s = students.get(i);
    ps.setInt(1, s.getRollNumber());
    ps.setString(2, s.getName());
    ps.setString(3, s.getAddress());
  }
  public int getBatchSize() { return students.size(); }
});
```

This is closest to raw JDBC but still managed.

### 3.3 Driver capability difference: “batch supported or not”

Spring checks if the JDBC driver supports batch updates:

* If supported: uses `addBatch + executeBatch`
* If not: may fall back to executing updates in a loop

So `batchUpdate` is “batch when possible”.

### 3.4 Result meaning

`int[] counts` is per-row update count from JDBC:

* often `1` for each insert
* sometimes `Statement.SUCCESS_NO_INFO` depending on driver

---

## 4) NamedParameterJdbcTemplate internals (how `:name` becomes `?`)

This is *very important* because it’s not “magic”, it’s a parser + binder.

### 4.1 Your SQL

```java
String sql = """
  select * from student
  where roll_number = :roll
    and student_address = :addr
""";

MapSqlParameterSource params = new MapSqlParameterSource()
  .addValue("roll", 2)
  .addValue("addr", "New York");

List<Student> list = namedJdbcTemplate.query(sql, params, rowMapper);
```

### 4.2 What Spring does internally

#### Step A: Parse SQL

Spring uses internal helpers:

* `NamedParameterUtils.parseSqlStatement(sql)`

It finds tokens `:roll`, `:addr`.

#### Step B: Convert to JDBC SQL with `?`

Output:

```sql
select * from student
where roll_number = ?
  and student_address = ?
```

#### Step C: Build ordered argument array

It creates an ordered array:

```text
args[0] = params.get("roll")
args[1] = params.get("addr")
```

#### Step D: Delegates to JdbcTemplate

Finally it calls:

```java
jdbcTemplate.query(parsedSql, args, rowMapper)
```

### 4.3 Special case: IN clause expansion

If you do:

```sql
where roll_number in (:ids)
```

and ids = [1,2,3], Spring expands to:

```sql
where roll_number in (?,?,?)
```

and flattens args to `[1,2,3]`.

---

## One combined “MEGA Internals” diagram

```text
Your DAO
 |
 |-- JdbcTemplate.query/update/batchUpdate/execute
 |        |
 |        v
 |   JdbcTemplate.execute(...)  [central engine]
 |        |
 |        +--> DataSourceUtils.getConnection()
 |        |        |
 |        |        +--> if @Transactional:
 |        |        |       TransactionSynchronizationManager.getResource(ds)
 |        |        |       return thread-bound Connection
 |        |        |
 |        |        +--> else:
 |        |                ds.getConnection() from pool
 |        |
 |        +--> create Statement/PreparedStatement
 |        |
 |        +--> bind args (StatementCreatorUtils)
 |        |
 |        +--> executeQuery/executeUpdate/executeBatch
 |        |
 |        +--> map rows:
 |        |        - RowMapper (per row)
 |        |        - ResultSetExtractor (whole rs)
 |        |
 |        +--> close ResultSet/Statement
 |        |
 |        +--> releaseConnection()
 |                 - if transactional: do nothing now
 |                 - else: close it
 |
 +-- NamedParameterJdbcTemplate
          |
          +--> parse :named params -> '?' SQL
          +--> build ordered args[]
          +--> delegate to JdbcTemplate
```

---

## What you should remember (plain JDBC → Spring JDBC mapping)

* `JdbcTemplate` = your try/catch/finally + resource cleanup engine
* `RowMapper` = your “map one row → object” code block
* `ResultSetExtractor` = your “map whole ResultSet → custom structure” code block
* `DataSourceUtils + TransactionSynchronizationManager` = “reuse same Connection automatically inside @Transactional”
* `batchUpdate` = loop + bind + addBatch + executeBatch (when driver supports)
* `NamedParameterJdbcTemplate` = parse `:name` → build `?` SQL + ordered args → delegate to JdbcTemplate

---

