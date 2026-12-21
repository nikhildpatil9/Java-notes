# Java Declaration & Access Modifiers — Ultimate One-Line Exam Revision

*(SCJP/OCPJP Rapid Revision Sheet)*

[Open the full-size Java modifiers poster](accessModifiers-guide.svg)

![Java access matrix and modifier examples](accessModifiers-guide.svg)

Based on the uploaded chapter. 

---

# Java Source File Rules

```text
✔ One source file can contain multiple classes.

✔ At most ONE public class per source file.

✔ Public class name must match file name.

✔ If no public class → any file name allowed.

✔ Empty source file is a valid Java program.

✔ javac compiles source file.

✔ java executes class.

✔ One .class file generated per class.

✔ Class without main() compiles but cannot run.

✔ Running class without main()
   → NoSuchMethodError: main

✔ Running missing .class
   → NoClassDefFoundError

✔ Recommended:
   One class per file.
```

---

# Package Statement Rules

```text
✔ At most one package statement.

✔ Package statement must be first non-comment statement.

✔ Package statement before import statement.

✔ Package name convention:
   Reverse domain name.

✔ Package groups related classes/interfaces.

✔ Packages provide:
   Security
   Modularity
   Name conflict resolution

✔ Package declaration creates namespace.

✔ To run package class use Fully Qualified Name.

✔ javac -d . creates package structure automatically.

✖ Multiple package statements illegal.

✖ Package after import illegal.
```

---

# Import Statement Rules

```text
✔ Import is compile-time concept.

✔ Import improves readability.

✔ Import avoids fully qualified names.

✔ Import does NOT increase runtime.

✔ Import increases compile time slightly.

✔ Explicit Import preferred.

✔ Wildcard Import reduces readability.

✔ Import package ≠ Import subpackage.

✔ java.lang.* imported automatically.

✔ Current package imported automatically.

✔ Fully Qualified Name does not require import.
```

---

# Meaningful Imports

```java
import java.util.*;              ✔
import java.util.ArrayList;      ✔

import java.util;               ✖
import java.util.ArrayList.*;   ✖
```

---

# Import Resolution Priority

```text
1. Explicit Import:import java.util.ArrayList;      ✔


2. Current Package

3. Wildcard Import:import java.util.*;              ✔

```

---

# Import Ambiguity Rules

```text
Two packages containing same class
→ Ambiguous reference error.

Example:
java.util.Date
java.sql.Date

Date d = new Date();

Compile Error
```

---

# Static Import Rules

```text
✔ Introduced in Java 1.5

✔ Imports static members.

✔ Class name not required if we use static import otherwise By using class name we can use exiting method or variable directly.

✔ Static import may create ambiguity.

✔ Current class static members get highest priority.

Priority:
1. Current Class Static Member
2. Explicit Static Import
3. Wildcard Static Import

✖ Excessive static import reduces readability.
```

---

# Static Import Validity

```java
import static java.lang.Math.*;      ✔
import static java.lang.Math.sqrt;   ✔

import java.lang.Math.*;             ✖
import static java.lang.Math;        ✖
import static java.lang.Math.sqrt(); ✖
```

---

# Java 1.5 Features

```text
For-Each

Var-Args

Generics

Queue

Annotations

Enum

Static Import

StringBuilder

Auto Boxing

Auto Unboxing

Covariant Return Types
```

---

# Top-Level Class Modifiers

```text
Applicable:

public
default
final
abstract
strictfp

Only 5
```

```text
Not Applicable:

private
protected
static
native
synchronized
volatile
transient
```

---

# Inner Class Modifiers

```text
public
private
protected
default
static
final
abstract
strictfp
```

---

# Access Modifier Order

```text
private
   ↓
default
   ↓
protected
   ↓
public
```

```text
Least Accessible  = private

Most Accessible   = public
```

---

# Public Class Rules

```text
✔ Accessible everywhere.

✔ Same package access allowed.

✔ Outside package access allowed.

✔ File name must match public class name.
```

---

# Default Class Rules

```text
✔ Accessible only within package.

✔ Also called package-level access.

✖ Outside package access not allowed.
```

---

# Final Modifier Rules

```text
Applicable to:

Class
Method
Variable
```

---

# Final Method Rules

```text
✔ Can be inherited.

✖ Cannot be overridden.

✔ Used for security.

✔ Parent behavior fixed.
```

---

# Final Class Rules

```text
✔ Object creation allowed.

✖ Child class creation not allowed.

✖ Inheritance not possible.

✔ Every method becomes effectively final.

✖ Variables need not be final.
```

---

# Final Variable Rules

```text
✔ Assigned exactly once.

✔ Reassignment prohibited.

✔ Reference cannot change.

✔ Object state may still change.
```

---

# Final Instance Variable Rules

Must initialize before constructor completion.

Allowed Places:

```text
1. Declaration

2. Instance Block

3. Constructor
```

Not Allowed:

```text
Method

After Constructor Completion
```

---

# Final Static Variable Rules

Must initialize before class loading completion.

Allowed Places:

```text
1. Declaration

2. Static Block
```

---

# Final Local Variable Rules

```text
✔ Must initialize before first use.

✔ Cannot be reassigned.

✔ JVM does not provide default value.
```

---

# Final Parameter Rules

```text
✔ Parameter cannot be reassigned.

✔ Method argument becomes read-only.
```

---

# Abstract Modifier Rules

```text
Applicable to:

Class
Method

Not Variables
```

---

# Abstract Method Rules

```text
✔ Contains declaration only.

✔ No implementation.

✔ Ends with semicolon.

✔ Child must provide implementation.
```

Example

```java
public abstract void m();
```

---

# Abstract Method Illegal Combinations

```text
abstract + final

abstract + static

abstract + synchronized

abstract + native

abstract + strictfp

abstract + private
```

---

# Why Illegal?

```text
Abstract needs implementation.

Other modifiers imply implementation.

Hence conflict.
```

---

# Abstract Class Rules

```text
✔ Object creation not allowed.

✔ Can contain abstract methods.

✔ Can contain concrete methods.

✔ Can contain constructors.

✔ Can contain variables.

✔ Can contain static methods.

✔ May contain ZERO abstract methods.
```

---

# Child Class Rules

```text
If parent has abstract methods:

Child must implement all.

OR

Child must become abstract.
```

---

# Abstract vs Final

```text
Abstract
↓
Must Override

Final
↓
Cannot Override
```

Hence

```text
abstract final method
❌ Illegal

abstract final class
❌ Illegal
```

---

# Strictfp Rules

```text
Introduced in Java 1.2

Applicable:
Class
Method

Not Variable
```

Purpose:

```text
Platform Independent
Floating Point Arithmetic
```

Standard:

```text
IEEE 754
```

---

# Strictfp Rules for Classes

```text
All concrete methods
follow IEEE 754
```

---

# Strictfp Illegal Combination

```text
abstract strictfp method
❌ Illegal
```

---

# Strictfp Legal Combination

```text
abstract strictfp class
✔ Legal
```

---

# Member Modifier Rules

## Public Member

```text
✔ Accessible everywhere.

✔ Corresponding class must be visible.

✔ Check class visibility first.
```

---

## Default Member

```text
✔ Accessible only inside package.

✔ Package-level access.
```

---

## Private Member

```text
✔ Accessible only inside same class.

✖ Not visible to child class.

✖ Cannot combine with abstract.
```

---

## Protected Member

```text
Protected = Default + Child
```

```text
✔ Same package:
   Anywhere

✔ Outside package:
   Only Child Class

✔ Outside package:
   Must use Child Reference

✖ Parent Reference not allowed outside package.
```

---

# Access Modifier Matrix

```text
Location                           Pri Def Pro Pub

Same Class                         ✔   ✔   ✔   ✔

Child Same Package                 ✖   ✔   ✔   ✔

Non-Child Same Package             ✖   ✔   ✔   ✔

Child Different Package            ✖   ✖   ✔*  ✔

Non-Child Different Package        ✖   ✖   ✖   ✔
```

```text
* Use Child Reference Only
```

---

# Recommended Access Modifiers

```text
Variables → private

Methods   → public
```

---

# Compiler Errors to Remember

```text
Public class file mismatch
→ Compile Error

Multiple public classes
→ Compile Error

Multiple package statements
→ Compile Error

Package after import
→ Compile Error

Abstract method with body
→ Compile Error

Concrete class with abstract method
→ Compile Error

Abstract class instantiation
→ Compile Error

Final method override
→ Compile Error

Final class inheritance
→ Compile Error

Uninitialized final variable
→ Compile Error

Ambiguous import
→ Compile Error

Ambiguous static import
→ Compile Error
```

---

# 30-Second Interview Revision

```text
Top-Level Modifiers:
public default final abstract strictfp

private < default < protected < public

Default = Package Access

Protected = Default + Child

Final Method = Cannot Override

Final Class = Cannot Extend

Abstract Method = No Body

Abstract Class = No Object

Strictfp = IEEE754

Import ≠ Subpackage Import

java.lang.* imported automatically

Import Priority:
Explicit > Current Package > Wildcard

Static Import:
Current Class > Explicit > Wildcard

Package Statement:
First Non-Comment Statement

Public Class Name = File Name

Abstract + Final = Illegal

Abstract + Private = Illegal

Abstract + Static = Illegal

Abstract + Native = Illegal

Abstract + Synchronized = Illegal

Abstract + Strictfp = Illegal
```

This is the highest-yield one-line revision sheet for the entire **Declaration & Access Modifiers** chapter. 

# `transient` vs `volatile` in Java

## 1. `transient`

```java
transient int password;
```

Meaning:

```text
Do not serialize this variable.
```

Used only for:

```text
Variables only
```

Not allowed for:

```text
Class
Method
Constructor
Block
```

### Main Purpose

When object is serialized, `transient` variable value is ignored and default value is saved. 

```java
class User implements Serializable {
    String username = "Nikhil";
    transient String password = "12345";
}
```

After deserialization:

```text
username = Nikhil
password = null
```

Because `String` default value is `null`.

---

## `transient` Default Values

| Type          | After Deserialization |
| ------------- | --------------------- |
| int           | 0                     |
| boolean       | false                 |
| double        | 0.0                   |
| Object/String | null                  |

---

## Important Cases

```text
transient static int x;
```

No use, because static variables are not part of object state.

```text
transient final int x = 10;
```

No impact, because final variables participate in serialization directly by value. 

---

# 2. `volatile`

```java
volatile boolean flag = true;
```

Meaning:

```text
Value keeps changing and must be visible to all threads.
```

Used only for:

```text
Variables only
```

Not allowed for:

```text
Class
Method
Constructor
Block
```

### Main Purpose

Used in multithreading to reduce data inconsistency and visibility problems. 

---

## Normal Variable Problem

```text
Thread-1 changes value
        ↓
Thread-2 may not see updated value immediately
```

## Volatile Variable

```text
Thread-1 updates volatile variable
        ↓
Updated value becomes visible to other threads
```

Example:

```java
class Test {
    volatile boolean running = true;

    void stop() {
        running = false;
    }
}
```

---

# `transient` vs `volatile`

| Point                 | transient            | volatile                  |
| --------------------- | -------------------- | ------------------------- |
| Applicable to         | Variables only       | Variables only            |
| Related to            | Serialization        | Multithreading            |
| Purpose               | Do not save variable | Keep latest value visible |
| Used for              | Security             | Data consistency          |
| Class/method allowed? | No                   | No                        |
| With final            | No useful impact     | Illegal                   |

---

# Exam One-Line Revision

```text
transient = not serialize

volatile = value may change by threads

transient and volatile are applicable only for variables

static transient = no use

final transient = no impact

final volatile = illegal

volatile helps visibility, not atomicity
```
# Java Access & Non-Access Modifiers — One Line Purpose Revision

## Access Modifiers

```text
private    → Hide implementation from outside class.

default    → Allow collaboration within same package.

protected  → Allow inheritance access + package access.

public     → Expose functionality to entire application/world.
```

---

## Class Modifiers

```text
public     → Make class accessible everywhere.

default    → Restrict class to current package.

final      → Prevent inheritance.

abstract   → Prevent object creation and force specialization.

strictfp   → Ensure platform-independent floating point calculations.
```

---

## Method Modifiers

```text
public       → Method callable from anywhere.

private      → Method usable only inside same class.

default      → Method usable only inside package.

protected    → Method usable inside package and child classes.

static       → Method belongs to class, not object.

final        → Method cannot be overridden.

abstract     → Force child classes to provide implementation.

synchronized → Allow only one thread at a time.

native       → Delegate implementation to non-Java code (C/C++).

strictfp     → Force IEEE-754 floating point behavior.
```

---

## Variable Modifiers

```text
public      → Variable accessible everywhere.

private     → Variable accessible only inside class.

default     → Variable accessible only inside package.

protected   → Variable accessible in package and child classes.

static      → Single shared copy for entire class.

final       → Value can be assigned only once.

transient   → Skip variable during serialization.

volatile    → Always read latest value from main memory.
```

---

## Inner Class Modifiers

```text
public      → Inner class accessible everywhere.

private     → Inner class usable only inside outer class.

protected   → Inner class usable by package and subclasses.

default     → Inner class usable within package.

static      → Inner class independent of outer object.

final       → Prevent inheritance of inner class.

abstract    → Force child implementation.

strictfp    → Platform-independent floating point calculations.
```

---

# Why Java Created These Modifiers?

```text
private      → Protection

default      → Package Collaboration

protected    → Inheritance Support

public       → API Exposure

static       → Shared State

final        → Restriction / Immutability

abstract     → Contract Without Implementation

synchronized → Thread Safety

native       → OS/Hardware Integration

strictfp     → Consistent Floating Point Results

transient    → Serialization Control

volatile     → Thread Visibility
```

---

# Ultimate Java Design Philosophy

```text
public       → "Everyone can use this"

protected    → "My family (children) can use this"

default      → "Only my team/package can use this"

private      → "Only I can use this"

static       → "This belongs to all objects"

final        → "This must not change"

abstract     → "Someone else must complete this"

synchronized → "One thread at a time"

native       → "Implemented outside Java"

strictfp     → "Same result on every machine"

transient    → "Do not save this"

volatile     → "Always use latest value"
```

This style of revision is how framework architects remember modifiers—not as syntax, but as **the problem each modifier was invented to solve**.
