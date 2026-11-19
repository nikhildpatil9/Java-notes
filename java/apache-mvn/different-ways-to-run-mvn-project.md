![Image](https://miro.medium.com/1%2A3RhqmQCs2FKwpdhP4Z8W7A.png)

![Image](https://miro.medium.com/v2/resize%3Afit%3A1400/1%2AlRYT83RhbWw-4_Uu9cTdXg.png)

![Image](https://www.lambdatest.com/dynamic-pages/resources/images/learning-hub/default-lifecycle-flow.webp)

![Image](https://cdn.ttgtmedia.com/tss/static/articles/content/MavenMagic/Figure1.jpg)

![Image](https://miro.medium.com/v2/resize%3Afit%3A1198/0%2AckZshs-PjdQRAXsd.png)

# ▶️ **All Possible Ways to Run a Maven Project (WITH & WITHOUT Installing Maven)**

*(Beginner → Enterprise → CI/CD level, with clear mental models)*

This section is **extremely important in real projects, interviews, and DevOps pipelines**.
We’ll cover **every practical way** a Maven project can be executed.

---

## 🔰 Big Picture: How Maven Runs (Conceptual)

Regardless of *how* you run Maven:

```
Command / Tool
   ↓
Maven Engine
   ↓
Reads pom.xml
   ↓
Resolves dependencies
   ↓
Executes lifecycle phases
   ↓
Produces artifact (JAR / WAR)
```

The **difference** between methods is **where Maven comes from** and **who invokes it**.

---

# 1️⃣ Running Maven by Installing Maven (Classic Way)

## 🔹 When to Use

* Local development
* Learning Maven
* Simple environments

---

## Steps (Recap)

1. Install JDK
2. Install Maven
3. Set `JAVA_HOME`
4. Set `MAVEN_HOME`
5. Add `mvn` to PATH

---

## Run Commands

```bash
mvn clean
mvn compile
mvn test
mvn package
mvn install
mvn deploy
```

---

## Diagram – Installed Maven Flow

```
Developer
   ↓
Terminal / CMD
   ↓
mvn command (from PATH)
   ↓
Local Maven Installation
   ↓
pom.xml → build → target/
```

---

## ✅ Pros

✔ Full control
✔ Easy debugging
✔ Industry standard

## ❌ Cons

✘ Version mismatch across developers
✘ Needs manual setup

---

# 2️⃣ Running Maven WITHOUT Installing Maven (Maven Wrapper – ⭐ MOST IMPORTANT)

## 🔹 What is Maven Wrapper?

**Maven Wrapper (`mvnw`)** is a **project-local Maven launcher**.

It:

* Downloads the **exact Maven version**
* Stores it inside the project
* Runs Maven **without global installation**

> This is the **most recommended approach today**

---

## Files Involved

```
mvnw
mvnw.cmd
.mvn/
 └── wrapper/
     ├── maven-wrapper.jar
     └── maven-wrapper.properties
```

---

## How to Run

### Linux / macOS

```bash
./mvnw clean install
```

### Windows

```bat
mvnw.cmd clean install
```

---

## Diagram – Maven Wrapper Flow

```
Developer
   ↓
./mvnw
   ↓
Wrapper Script
   ↓
Downloads Maven (if needed)
   ↓
Runs correct Maven version
   ↓
pom.xml → build
```

---

## Why Enterprises LOVE Maven Wrapper

✔ Same Maven version everywhere
✔ Zero local setup
✔ Perfect for CI/CD
✔ GitHub Actions / Jenkins friendly

---

## Interview Tip 🔥

> **Best practice is: never assume Maven is installed — use Maven Wrapper**

---

# 3️⃣ Running Maven from IDE (NO TERMINAL)

## A. IntelliJ IDEA

### Ways to Run

* Maven Tool Window
* Right-click → Run Maven Goal
* Auto-import & auto-build

---

### Example

```
Lifecycle → package
```

---

## B. Eclipse / STS

### Ways to Run

* Run As → Maven Build
* Run As → Maven Install
* Custom goal: `clean package`

---

## Diagram – IDE Execution

```
Developer
   ↓
IDE UI
   ↓
Embedded Maven / Wrapper
   ↓
pom.xml
   ↓
Build Output
```

---

## ✅ Pros

✔ Easy for beginners
✔ Visual lifecycle
✔ Dependency auto-sync

## ❌ Cons

✘ IDE-specific
✘ Hidden execution details

---

# 4️⃣ Running Maven Using Java Command (RARE, ADVANCED)

## When Used

* Debugging Maven internals
* Custom tooling
* Learning purposes

---

## Example

```bash
java -jar maven-core.jar clean install
```

⚠️ **Not recommended for daily use**

---

## Diagram

```
Java Runtime
   ↓
Maven Core
   ↓
pom.xml
```

---

# 5️⃣ Running Maven Using Docker (NO JAVA, NO MAVEN INSTALLED)

## 🔹 When to Use

* Clean environments
* CI/CD
* Containers
* No local setup allowed

---

## Example Command

```bash
docker run --rm \
  -v "$PWD":/usr/src/app \
  -w /usr/src/app \
  maven:3.9.6-eclipse-temurin-17 \
  mvn clean package
```

---

## Diagram – Dockerized Maven

```
Host Machine
(no Java, no Maven)
   ↓
Docker Container
   ↓
Maven + JDK
   ↓
pom.xml → build
```

---

## ✅ Pros

✔ Clean & isolated
✔ No system pollution
✔ CI/CD perfect

## ❌ Cons

✘ Slightly slower
✘ Docker required

---

# 6️⃣ Running Maven in CI/CD (Jenkins / GitHub Actions)

## A. Jenkins

### Option 1: Maven Installed on Agent

```bash
mvn clean install
```

### Option 2: Maven Wrapper (BEST)

```bash
./mvnw clean install
```

---

## B. GitHub Actions

```yaml
- name: Build with Maven
  run: ./mvnw clean verify
```

---

## Diagram – CI/CD Maven Execution

```
Git Push
   ↓
CI Server
   ↓
Checkout Code
   ↓
mvn / mvnw
   ↓
Build + Test + Artifact
```

---

## Enterprise Rule 🔥

> CI/CD pipelines should **always** use Maven Wrapper

---

# 7️⃣ Running Maven from Scripts (Batch / Shell)

## Windows Batch

```bat
@echo off
mvn clean install
pause
```

---

## Linux Shell

```bash
#!/bin/bash
./mvnw clean package
```

---

## Diagram

```
Script
   ↓
Maven Command
   ↓
Build Output
```

---

# 8️⃣ Running Maven from Other Build Tools (Advanced)

## Examples

* Gradle calling Maven
* Ant invoking Maven
* Custom DevOps tools

Used mainly in **migration projects**.

---

# 9️⃣ Comparison Table (VERY IMPORTANT)

| Method        | Maven Installed | Java Installed | Recommended |
| ------------- | --------------- | -------------- | ----------- |
| Local Maven   | ✔               | ✔              | ⚠️          |
| Maven Wrapper | ❌               | ✔              | ⭐⭐⭐         |
| IDE           | ❌               | ✔              | ⭐⭐          |
| Docker        | ❌               | ❌              | ⭐⭐⭐         |
| CI/CD         | ❌               | ✔              | ⭐⭐⭐         |
| Scripts       | Depends         | ✔              | ⭐⭐          |

---

# 🔟 FINAL RECOMMENDATION (REAL WORLD)

✔ **Local Dev:** Maven Wrapper
✔ **Teams:** Maven Wrapper
✔ **CI/CD:** Maven Wrapper / Docker
✔ **Learning:** Installed Maven

---

## 🔥 What’s NEXT?

You can now go for:

1️⃣ **Maven Plugins Deep Dive (Compiler, Surefire, WAR, Deploy)**
2️⃣ **Maven + Spring MVC + Tomcat FULL PROJECT (Enterprise)**
3️⃣ **Maven + Jenkins / GitHub Actions CI/CD (Hands-on)**
4️⃣ **Maven Interview Questions (0 → 10 Years)**

Just say **NEXT: <topic>** 💪
