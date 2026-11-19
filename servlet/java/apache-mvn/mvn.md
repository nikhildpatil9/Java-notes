![Image](https://media.geeksforgeeks.org/wp-content/uploads/20231108120314/maven-architecture.png)

![Image](https://www.lambdatest.com/dynamic-pages/resources/images/learning-hub/maven-build-lifecycle.webp)

![Image](https://jenkov.com/images/maven/maven-overview-1.png)

![Image](https://blogs.jetbrains.com/idea/wp-content/uploads/2010/05/1.png)

![Image](https://miro.medium.com/v2/resize%3Afit%3A1400/0%2A2iPdk1qOR1qRk0lS.png)

![Image](https://i.sstatic.net/hjRQQ.png)

# 🔥 Apache Maven – **Complete In-Depth Tutorial (Basic → Advanced)**

*(Concepts • Examples • Diagrams • Real-world usage)*

This guide is written as **training-grade documentation** – not a quick blog.
You can **teach from this**, **revise for interviews**, and **apply in real projects** (Spring MVC, Spring Boot, Tomcat, CI/CD).

---

# 1️⃣ What is Maven?

## Definition (Clear & Practical)

**Apache Maven** is a **build automation and dependency management tool**, primarily used for **Java-based projects**.

It handles **two core responsibilities**:

1. **Dependency Management**
2. **Project Build Lifecycle Management**

---

## What Maven Actually Does (End-to-End)

When you run a single command like:

```bash
mvn clean install
```

Maven automatically:

1. Downloads required libraries (dependencies)
2. Resolves **transitive dependencies**
3. Compiles Java source code
4. Runs unit tests
5. Packages output (JAR / WAR)
6. Stores build output in the local repository
7. (Optionally) deploys to a remote repository

👉 **No manual JAR downloads. No classpath headache.**

---

## Core Philosophy of Maven

| Principle                      | Meaning                                     |
| ------------------------------ | ------------------------------------------- |
| Convention over Configuration  | Standard project structure                  |
| Declarative                    | Define *what* you want, Maven handles *how* |
| Reproducible Builds            | Same build everywhere                       |
| Centralized Dependency Control | One version, one source                     |

---

## Central Concept: POM

Maven is based on the **Project Object Model (POM)**.

> **POM = DNA of a Maven project**

It contains:

* Project metadata
* Dependencies
* Plugins
* Build rules
* Profiles
* Repositories

Without `pom.xml` → **no Maven project exists**

---

# 2️⃣ History and Evolution of Maven

## Why Maven Was Created

Before Maven, developers used **Apache Ant**.

### Problems with Ant

* No standard directory structure
* Manual dependency management
* Complex XML scripts
* Build logic duplicated across projects

---

## Maven Timeline

| Year      | Event                    |
| --------- | ------------------------ |
| 2004      | Maven released by Apache |
| 2005–2010 | Rapid adoption           |
| 2015+     | Enterprise standard      |
| Today     | Backbone of Java CI/CD   |

Maven solved:
✔ Dependency hell
✔ Inconsistent builds
✔ Poor documentation

---

# 3️⃣ Installing and Setting Up Maven

## Prerequisites

### Java (Mandatory)

* JDK **must be installed**
* `JAVA_HOME` must be set

Verify:

```bash
java -version
```

---

## Installing Maven (Step-by-Step)

### 1. Download Maven

* Official site: [https://maven.apache.org/download.cgi](https://maven.apache.org/download.cgi)
* Download **Binary zip / tar.gz**

---

### 2. Extract Archive

**Windows**

```
C:\Program Files\Apache\maven
```

**Linux / macOS**

```
/usr/local/apache-maven
```

---

### 3. Set Environment Variables

#### Windows

* `MAVEN_HOME = C:\Program Files\Apache\maven`
* Add to `Path`:

```
%MAVEN_HOME%\bin
```

---

#### macOS / Linux

```bash
export MAVEN_HOME=/usr/local/apache-maven
export PATH=$MAVEN_HOME/bin:$PATH
```

Apply:

```bash
source ~/.bash_profile
```

---

### 4. Verify Installation

```bash
mvn -version
```

✔ Maven version
✔ Java version
✔ OS info

---

# 4️⃣ Maven in IDEs

## IntelliJ IDEA

### Maven Integration

* Built-in
* Zero setup required

### Create Maven Project

```
File → New → Project → Maven
```

### Maven Tool Window

* View lifecycle
* Run goals
* Reload dependencies

---

## Eclipse (STS)

### Maven Plugin (m2e)

Usually pre-installed.

Manual install:

```
Help → Eclipse Marketplace → m2e
```

### Create Project

```
File → New → Maven Project
```

### Import Existing Project

```
File → Import → Maven → Existing Maven Projects
```

---

# 5️⃣ Understanding `.m2` Directory & `settings.xml`

## `.m2` Directory

📍 Location:

```
C:\Users\Name\.m2
```

Contains:

```
.m2
 ├── repository
 └── settings.xml
```

---

## Local Repository (`.m2/repository`)

* All downloaded dependencies
* Organized by:

```
groupId/artifactId/version
```

Example:

```
org/springframework/spring-webmvc/6.1.2
```

👉 Delete `.m2/repository` to force re-download

---

## `settings.xml`

Used for **global configuration**

### Common Uses

* Corporate mirrors
* Proxy configuration
* Custom local repo
* Credentials

### Example

```xml
<settings>
  <mirrors>
    <mirror>
      <id>company</id>
      <mirrorOf>central</mirrorOf>
      <url>http://mycompany.com/maven</url>
    </mirror>
  </mirrors>

  <proxies>
    <proxy>
      <id>corp-proxy</id>
      <active>true</active>
      <protocol>http</protocol>
      <host>proxy.company.com</host>
      <port>8080</port>
    </proxy>
  </proxies>
</settings>
```

---

# 6️⃣ Project Object Model (POM) – Deep Dive

## Basic POM Structure

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="
           http://maven.apache.org/POM/4.0.0
           http://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>my-app</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>jar</packaging>

    <name>My App</name>
    <url>http://maven.apache.org</url>
</project>
```

---

## Key Elements Explained (In Depth)

### `modelVersion`

* POM schema version
* Always `4.0.0`

---

### `groupId`

* Organization / company identifier
* Reverse domain format

Example:

```
com.company.project
```

---

### `artifactId`

* Project name
* Final output name

Example:

```
my-app-1.0.jar
```

---

### `version`

* Project version
* Used in dependency resolution

| Type           | Meaning        |
| -------------- | -------------- |
| `1.0.0`        | Stable         |
| `1.0-SNAPSHOT` | In development |

---

### `packaging`

| Type | Output         |
| ---- | -------------- |
| jar  | Java library   |
| war  | Web app        |
| pom  | Parent project |

Default = `jar`

---

![Image](https://miro.medium.com/1%2AuDstq4Xsld-O45xtOWlrkQ.png)

![Image](https://media.geeksforgeeks.org/wp-content/uploads/20240612170604/Maven-Build-Life-Cycle.png)

![Image](https://innovation.ebayinc.com/assets/Uploads/Editor/221121-New-Maven-algorithm-tech-blog-v1-inc-1600x-image-7.jpg)

![Image](https://jainamit333.wordpress.com/wp-content/uploads/2017/08/multimodule-web-spring_projects.png)

![Image](https://media.geeksforgeeks.org/wp-content/uploads/20240613130327/Expense-Tracker.png)

# 🚀 Apache Maven – **NEXT PART (ADVANCED CONTINUATION)**

## Maven Profiles • Build Lifecycle • Repositories • Dependency Management (DEEP + PRACTICAL)

You can treat this as **Chapter-2 / Chapter-3** of your Maven master notes.
Everything below is **production-oriented**, **interview-ready**, and **diagram-backed**.

---

# 1️⃣ Maven Profiles (DEEP DIVE)

## What Are Maven Profiles?

**Maven Profiles** allow you to **customize the build behavior** for different:

* environments (dev / test / prod)
* operating systems
* JDK versions
* machines
* CI/CD pipelines

A profile can **add, remove, or override**:

* dependencies
* plugins
* properties
* repositories
* build configuration

👉 Think of profiles as **conditional POM blocks**.

---

## Why Profiles Are Required in Real Projects

Without profiles:

* One database for all environments ❌
* Hard-coded configs ❌
* Manual switching ❌

With profiles:

* Environment-specific DBs ✅
* CI/CD friendly builds ✅
* Clean separation of concerns ✅

---

## How Maven Profiles Work

### 🔹 Activation

Profiles can be activated:

1. **Manually** using `-P`
2. **Automatically** using conditions

### 🔹 Scope

Profiles affect:

* only the current build
* without changing base POM behavior

---

# 2️⃣ Creating and Using Profiles

## A. Simple Environment-Based Profile

### POM with Development & Production Profiles

```xml
<project>
  ...
  <profiles>

    <!-- Development Profile -->
    <profile>
      <id>development</id>
      <properties>
        <environment.name>dev</environment.name>
        <db.url>jdbc:h2:mem:devdb</db.url>
      </properties>
      <dependencies>
        <dependency>
          <groupId>com.h2database</groupId>
          <artifactId>h2</artifactId>
          <version>1.4.200</version>
        </dependency>
      </dependencies>
    </profile>

    <!-- Production Profile -->
    <profile>
      <id>production</id>
      <properties>
        <environment.name>prod</environment.name>
        <db.url>jdbc:mysql://prod-server/db</db.url>
      </properties>
      <dependencies>
        <dependency>
          <groupId>mysql</groupId>
          <artifactId>mysql-connector-java</artifactId>
          <version>8.0.26</version>
        </dependency>
      </dependencies>
    </profile>

  </profiles>
</project>
```

---

### Explanation (Important)

#### Development Profile

* Uses **H2 in-memory DB**
* Fast startup
* No external dependency
* Ideal for local development & testing

#### Production Profile

* Uses **MySQL**
* Persistent storage
* Matches real production behavior

---

### Activating Profiles

```bash
mvn clean install -Pdevelopment
```

```bash
mvn clean install -Pproduction
```

Only **one profile is active at a time** unless explicitly combined.

---

# 3️⃣ Conditional Profile Activation (AUTOMATIC)

## A. OS-Based Profile

```xml
<profile>
  <id>windows</id>
  <activation>
    <os>
      <family>Windows</family>
    </os>
  </activation>
  <properties>
    <env.name>windows-env</env.name>
  </properties>
</profile>
```

### What Happens?

* Activated automatically on Windows
* No need to pass `-P`

---

## B. JDK-Based Profile

```xml
<profile>
  <id>jdk-11</id>
  <activation>
    <jdk>11</jdk>
  </activation>
  <properties>
    <jdk.version>11</jdk.version>
  </properties>
</profile>
```

### Use Case

* Different compiler settings
* Legacy vs modern JDK support

---

## C. Environment Variable Based Activation

```xml
<profile>
  <id>ci</id>
  <activation>
    <property>
      <name>env.CI</name>
    </property>
  </activation>
</profile>
```

✔ Automatically activates in CI servers

---

# 4️⃣ Maven Build Lifecycle (FULL EXPLANATION)

## What Is a Build Lifecycle?

A **build lifecycle** is a **sequence of well-defined phases** executed in a fixed order.

Maven provides **three built-in lifecycles**.

---

## 1️⃣ Default Lifecycle (MAIN BUILD)

### Purpose

Build, test, package, and deploy your application.

### Key Phases

| Phase    | What Happens                      |
| -------- | --------------------------------- |
| validate | Validates POM & project structure |
| compile  | Compiles source code              |
| test     | Executes unit tests               |
| package  | Creates JAR / WAR                 |
| verify   | Quality checks                    |
| install  | Stores artifact in local repo     |
| deploy   | Uploads artifact to remote repo   |

---

### Important Rule (CRITICAL)

> **Running a phase executes all previous phases**

```bash
mvn install
```

Runs:

```
validate → compile → test → package → verify → install
```

---

## 2️⃣ Clean Lifecycle

### Purpose

Remove files generated by previous builds.

### Phases

| Phase      | Description           |
| ---------- | --------------------- |
| pre-clean  | Tasks before cleaning |
| clean      | Deletes `target/`     |
| post-clean | Tasks after cleaning  |

```bash
mvn clean
```

---

## 3️⃣ Site Lifecycle

### Purpose

Generate project documentation.

### Phases

| Phase       | Description        |
| ----------- | ------------------ |
| pre-site    | Setup              |
| site        | Generate docs      |
| post-site   | Prepare deployment |
| site-deploy | Deploy site        |

```bash
mvn site
```

---

# 5️⃣ Maven Repositories (VERY IMPORTANT)

## What Is a Maven Repository?

A repository is a **storage location** for:

* dependencies
* plugins
* build artifacts

---

## Types of Maven Repositories

### 1️⃣ Local Repository

📍 Default Location:

```
~/.m2/repository
```

### Role

* First lookup location
* Caches downloaded artifacts
* Speeds up builds

---

### Custom Local Repo

```xml
<settings>
  <localRepository>C:/custom/maven-repo</localRepository>
</settings>
```

---

## 2️⃣ Central Repository

* Public repository
* Maintained by Maven
* Default source of dependencies

Maven checks **central** only if artifact is not found locally.

---

## 3️⃣ Remote Repository

Used by organizations to store:

* internal libraries
* licensed software
* cached dependencies

### Example

```xml
<repositories>
  <repository>
    <id>company-repo</id>
    <url>http://repository.mycompany.com/maven2</url>
  </repository>
</repositories>
```

---

# 6️⃣ How Maven Resolves Dependencies (FLOW)

### Resolution Order

1. **Local Repository**
2. **Configured Remote Repositories**
3. **Central Repository**
4. ❌ Fail if not found

---

# 7️⃣ Excluding Transitive Dependencies

## Why Exclusions Are Needed

Sometimes dependencies bring **unwanted libraries**.

Example:

* Using Jetty instead of Tomcat
* Removing logging conflicts

---

### Example Exclusion

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-web</artifactId>
  <version>2.5.4</version>
  <exclusions>
    <exclusion>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-tomcat</artifactId>
    </exclusion>
  </exclusions>
</dependency>
```

✔ Tomcat removed
✔ Jetty can be added separately

---

# 8️⃣ Repository Managers (ENTERPRISE)

## Why Repository Managers?

Organizations use:

* **Nexus**
* **Artifactory**

### Benefits

✔ Cache dependencies
✔ Faster builds
✔ Store internal artifacts
✔ Enforce security policies

---

### Example Nexus Config

```xml
<repositories>
  <repository>
    <id>nexus</id>
    <url>http://nexus.company.com/repository/maven-public</url>
  </repository>
</repositories>
```

---

## Using Mirrors

### Why Mirrors?

Redirect all requests from central to internal repo.

```xml
<mirrors>
  <mirror>
    <id>central-mirror</id>
    <mirrorOf>central</mirrorOf>
    <url>http://mycompany.com/maven/central</url>
  </mirror>
</mirrors>
```

✔ Central traffic controlled
✔ Faster & safer

---

# 9️⃣ Dependency Management (ADVANCED)

## Transitive Dependencies

Example:

```xml
<dependency>
  <groupId>org.springframework</groupId>
  <artifactId>spring-core</artifactId>
  <version>5.3.9</version>
</dependency>
```

Maven automatically downloads:

* commons-logging
* other required libs

---

## Dependency Management in Multi-Module Projects

### Parent POM

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>org.springframework</groupId>
      <artifactId>spring-core</artifactId>
      <version>5.3.9</version>
    </dependency>
  </dependencies>
</dependencyManagement>
```

---

### Child POM

```xml
<dependency>
  <groupId>org.springframework</groupId>
  <artifactId>spring-core</artifactId>
</dependency>
```

✔ Version inherited
✔ Central control

---

## Dependency Conflict Resolution (Mediation)

### Conflict Scenario

* A → B:1.0
* C → B:2.0

Maven chooses:

* **Nearest dependency**

---

### Force Version

```xml
<dependency>
  <groupId>com.example</groupId>
  <artifactId>B</artifactId>
  <version>2.0</version>
</dependency>
```

✔ Conflict resolved explicitly

---

# 🔟 Best Practices (PRO LEVEL)

✔ Use profiles for environments
✔ Centralize versions using dependencyManagement
✔ Avoid system scope
✔ Exclude unused dependencies
✔ Regular dependency updates
✔ Use repository managers

---

![Image](https://i.sstatic.net/hjRQQ.png)

![Image](https://miro.medium.com/1%2A6yT6OSkQmwNyayVdrc4U6w.jpeg)

![Image](https://www.sonatype.com/hs-fs/hubfs/Maven%20by%20Example/Chapter%207/multimodule-web-spring_projects.png?height=324\&name=multimodule-web-spring_projects.png\&width=574)

![Image](https://i.sstatic.net/pj7jT.png)

![Image](https://www.lambdatest.com/dynamic-pages/resources/images/learning-hub/maven-build-lifecycle.webp)

# 🏢 **Multi-Module Enterprise Maven Project (REAL-WORLD STRUCTURE)**

*(This is how **large companies actually structure Maven projects**)*

We now move from **single-module learning** to **enterprise-grade Maven architecture** using **Apache Maven**.

---

# 1️⃣ Why Multi-Module Maven?

## Problem With Single Module Projects

Single-module projects fail at scale because:

❌ Dependency versions duplicated
❌ Tight coupling between layers
❌ Long build times
❌ Difficult CI/CD pipelines
❌ Hard to reuse modules

---

## What Multi-Module Solves

✔ Centralized dependency versions
✔ Layer separation (API, service, web, persistence)
✔ Independent testing
✔ Reusable libraries
✔ Enterprise CI/CD compatibility

> **Every serious enterprise Java project uses multi-module Maven**

---

# 2️⃣ Real Enterprise Project Structure

## Example: `enterprise-platform`

```
enterprise-platform
│
├── pom.xml                    (PARENT / AGGREGATOR)
│
├── common-utils               (Shared utilities)
│   └── pom.xml
│
├── domain-model               (Entities / DTOs)
│   └── pom.xml
│
├── repository                 (DAO / JPA / JDBC)
│   └── pom.xml
│
├── service                    (Business logic)
│   └── pom.xml
│
├── web                         (Spring MVC / REST / WAR)
│   └── pom.xml
│
└── integration-tests          (Optional)
    └── pom.xml
```

---

## Layer Responsibility Mapping

| Module            | Responsibility              |
| ----------------- | --------------------------- |
| common-utils      | Logging, constants, helpers |
| domain-model      | Entities, DTOs, enums       |
| repository        | DB access, JPA, JDBC        |
| service           | Business rules              |
| web               | Controllers, REST, WAR      |
| integration-tests | End-to-end tests            |

---

# 3️⃣ Parent POM (THE CORE)

## Role of Parent POM

The parent POM:

* **Does NOT produce code**
* Controls:

  * Dependency versions
  * Plugin versions
  * Profiles
  * Module order

---

## Parent `pom.xml`

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="
           http://maven.apache.org/POM/4.0.0
           http://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>com.company.platform</groupId>
    <artifactId>enterprise-platform</artifactId>
    <version>1.0.0</version>

    <!-- IMPORTANT -->
    <packaging>pom</packaging>

    <modules>
        <module>common-utils</module>
        <module>domain-model</module>
        <module>repository</module>
        <module>service</module>
        <module>web</module>
    </modules>

</project>
```

### 🔴 Critical Rule

> Parent POM **must use `packaging = pom`**

---

# 4️⃣ Dependency Management (ENTERPRISE STANDARD)

## Why `dependencyManagement` Is Mandatory

Without it:

* Each module defines versions ❌
* Version mismatch ❌
* Dependency conflicts ❌

With it:
✔ Single source of truth
✔ Version control at parent
✔ Clean child POMs

---

## Parent POM – Dependency Management

```xml
<dependencyManagement>
  <dependencies>

    <dependency>
      <groupId>org.springframework</groupId>
      <artifactId>spring-context</artifactId>
      <version>6.1.2</version>
    </dependency>

    <dependency>
      <groupId>org.springframework</groupId>
      <artifactId>spring-webmvc</artifactId>
      <version>6.1.2</version>
    </dependency>

    <dependency>
      <groupId>jakarta.servlet</groupId>
      <artifactId>jakarta.servlet-api</artifactId>
      <version>5.0.0</version>
      <scope>provided</scope>
    </dependency>

  </dependencies>
</dependencyManagement>
```

---

## Child POM Uses Dependency (NO VERSION)

```xml
<dependency>
  <groupId>org.springframework</groupId>
  <artifactId>spring-webmvc</artifactId>
</dependency>
```

✔ Version inherited automatically
✔ Clean child configuration

---

# 5️⃣ Common Utils Module

## `common-utils/pom.xml`

```xml
<project>
  <parent>
    <groupId>com.company.platform</groupId>
    <artifactId>enterprise-platform</artifactId>
    <version>1.0.0</version>
  </parent>

  <artifactId>common-utils</artifactId>
  <packaging>jar</packaging>
</project>
```

### Contains:

* Logging utilities
* String helpers
* Date utilities
* Constants

---

# 6️⃣ Domain Model Module

## Purpose

Pure **business model**:

* No Spring
* No DB
* No framework logic

---

## `domain-model/pom.xml`

```xml
<project>
  <parent>
    <groupId>com.company.platform</groupId>
    <artifactId>enterprise-platform</artifactId>
    <version>1.0.0</version>
  </parent>

  <artifactId>domain-model</artifactId>
  <packaging>jar</packaging>
</project>
```

### Contains:

* JPA Entities
* DTOs
* Enums

---

# 7️⃣ Repository Module

## Responsibility

* Data access
* JPA / JDBC / Hibernate

---

## `repository/pom.xml`

```xml
<dependencies>
  <dependency>
    <groupId>com.company.platform</groupId>
    <artifactId>domain-model</artifactId>
    <version>${project.version}</version>
  </dependency>
</dependencies>
```

### Dependency Direction

```
repository → domain-model
```

✔ No circular dependencies

---

# 8️⃣ Service Module (BUSINESS LOGIC)

## Responsibility

* Business rules
* Transactions
* Validation

---

## `service/pom.xml`

```xml
<dependencies>

  <dependency>
    <groupId>com.company.platform</groupId>
    <artifactId>repository</artifactId>
    <version>${project.version}</version>
  </dependency>

  <dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-context</artifactId>
  </dependency>

</dependencies>
```

### Dependency Chain

```
service → repository → domain-model
```

---

# 9️⃣ Web Module (SPRING MVC / WAR)

## Responsibility

* Controllers
* REST APIs
* WAR packaging

---

## `web/pom.xml`

```xml
<packaging>war</packaging>

<dependencies>

  <dependency>
    <groupId>com.company.platform</groupId>
    <artifactId>service</artifactId>
    <version>${project.version}</version>
  </dependency>

  <dependency>
    <groupId>jakarta.servlet</groupId>
    <artifactId>jakarta.servlet-api</artifactId>
    <scope>provided</scope>
  </dependency>

</dependencies>
```

---

## WAR Output

```
web/target/web-1.0.0.war
```

Deploy to:

* Tomcat
* Jetty
* JBoss

---

# 🔟 Maven Reactor (BUILD ORDER)

## How Maven Builds Modules

Maven analyzes dependencies and builds in order:

```
common-utils
↓
domain-model
↓
repository
↓
service
↓
web
```

This is called the **Maven Reactor**.

---

## Build Entire Platform

From parent directory:

```bash
mvn clean install
```

✔ Builds all modules
✔ Correct order
✔ One command

---

# 1️⃣1️⃣ Profiles in Multi-Module Projects

## Enterprise Pattern

Parent POM defines profiles:

```xml
<profiles>
  <profile>
    <id>dev</id>
    <properties>
      <db.url>jdbc:h2:mem:dev</db.url>
    </properties>
  </profile>

  <profile>
    <id>prod</id>
    <properties>
      <db.url>jdbc:mysql://prod/db</db.url>
    </properties>
  </profile>
</profiles>
```

Child modules automatically inherit profiles.

---

# 1️⃣2️⃣ Enterprise Best Practices (IMPORTANT)

✔ Parent controls versions
✔ No version in child dependencies
✔ Strict dependency direction
✔ One WAR module only
✔ Profiles only in parent
✔ CI builds from parent

---

# 1️⃣3️⃣ Common Interview Questions

**Q:** Why `dependencyManagement` instead of `dependencies`?
**A:** Centralized version control without forcing inclusion.

**Q:** Why parent packaging is `pom`?
**A:** It aggregates modules, not code.

**Q:** Can modules be built independently?
**A:** Yes, but enterprise builds run from parent.

---

## 🔥 NEXT OPTIONS (Choose One)

3️⃣ **Maven Plugins Deep Dive (Compiler, Surefire, WAR, Deploy)**
4️⃣ **Maven + Spring MVC + Tomcat FULL PROJECT**
5️⃣ **Maven + Jenkins / GitHub Actions CI/CD**
6️⃣ **Enterprise Maven Interview Q&A**

Just say **NEXT: <number>**
