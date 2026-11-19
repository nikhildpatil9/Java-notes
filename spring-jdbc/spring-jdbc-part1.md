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
