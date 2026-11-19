

# JAVA LANGUAGE FUNDAMENTALS — COMPLETE NOTES

---

# 1. Identifiers

## What is an Identifier?

An **identifier** is the **name used to identify program elements**.

Examples:

* Variable name
* Method name
* Class name
* Package name
* Interface name
* Label name

Example

```java
class Test {

    int number = 10;

    void display() {
        System.out.println(number);
    }

}
```

Identifiers:

```
Test
number
display
```

---

# Rules for Identifiers

### Rule 1 — Allowed Characters

Identifiers can contain:

```
a–z
A–Z
0–9
_
$
```

Example

```java
int total_number;
int $salary;
int _count;
```

Invalid

```java
int total#amount;
```

---

### Rule 2 — Cannot Start With Digit

Valid

```
abc123
_total
```

Invalid

```
123abc
```

---

### Rule 3 — Case Sensitive

```
value
Value
VALUE
```

All are different identifiers.

---

### Rule 4 — No Length Limit

```
int thisIsVeryLongVariableName;
```

But use **meaningful names**.

---

### Rule 5 — Keywords Cannot Be Used

Invalid

```java
int if = 10;
```

---

### Rule 6 — Class Names Allowed (But Bad Practice)

```java
int String = 10;
```

Allowed but confusing.

---

# Identifier Examples

| Identifier | Valid |
| ---------- | ----- |
| *$*        | YES   |
| Ca$h       | YES   |
| Java2share | YES   |
| all@hands  | NO    |
| 123abc     | NO    |
| Total#     | NO    |
| Integer    | YES   |
| int        | NO    |

---

# 2. Reserved Words

Java has:

```
53 reserved words
```

```
50 keywords
3 reserved literals
```

Reserved literals

```
true
false
null
```

---

# Keyword Categories

```
Data Types → 8
Flow Control → 11
Modifiers → 11
Exception Handling → 6
Class Related → 6
Object Related → 4
```

---

# Data Type Keywords

```
byte
short
int
long
float
double
char
boolean
```

---

# Flow Control

```
if
else
switch
case
default
for
do
while
break
continue
return
```

---

# Modifiers

```
public
private
protected
static
final
abstract
synchronized
native
strictfp
transient
volatile
```

---

# Exception Handling

```
try
catch
finally
throw
throws
assert
```

---

# Class Related

```
class
package
import
extends
implements
interface
```

---

# Object Related

```
new
instanceof
super
this
```

---

# Unused Keywords

```
goto
const
```

Reserved but not used.

---

# Important Keyword Facts

```
All keywords are lowercase
main is NOT a keyword
String is NOT a keyword
void IS a keyword
null is a literal not keyword
```

---

# 3. Data Types

Java Data Types

```
Data Types
│
├── Primitive
└── Non Primitive
```

---

# Primitive Data Types

```
byte
short
int
long
float
double
char
boolean
```

---

# Primitive Classification

```
Primitive
│
├── Numeric
│     ├── Integral
│     │     byte
│     │     short
│     │     int
│     │     long
│     │
│     └── Floating
│           float
│           double
│
├── Character
│     char
│
└── Boolean
      boolean
```

---

# Primitive Data Type Table

| Type    | Size          | Range           | Default  |
| ------- | ------------- | --------------- | -------- |
| byte    | 1 byte        | -128 to 127     | 0        |
| short   | 2 bytes       | -32768 to 32767 | 0        |
| int     | 4 bytes       | -2³¹ to 2³¹-1   | 0        |
| long    | 8 bytes       | -2⁶³ to 2⁶³-1   | 0        |
| float   | 4 bytes       | ~6 decimal      | 0.0      |
| double  | 8 bytes       | ~15 decimal     | 0.0      |
| char    | 2 bytes       | 0 to 65535      | '\u0000' |
| boolean | JVM dependent | true/false      | false    |

---

# Important Facts

```
Java uses Unicode
char uses 2 bytes
boolean size JVM dependent
```

---

# Java is Not Pure OOP

Reasons:

```
primitive types exist
operator overloading not supported
multiple inheritance not supported
```

---

# 4. Literals

A **literal is a constant value**.

Example

```
int x = 10
```

10 is literal.

---

# Types of Literals

```
Integral
Floating
Boolean
Character
String
```

---

# Integral Literals

Four formats

```
Decimal
Octal
Hexadecimal
Binary
```

---

# Decimal

```
int x = 10
```

Digits

```
0–9
```

---

# Octal

Starts with

```
0
```

Example

```
012
```

Digits allowed

```
0–7
```

Invalid

```
018
```

---

# Hexadecimal

Starts with

```
0x
0X
```

Digits

```
0–9
A–F
```

Example

```
0x10
```

---

# Binary (Java 1.7)

Starts with

```
0b
```

Example

```
0b1010
```

---

# Floating Literals

Example

```
double d = 10.5
float f = 10.5f
```

Default decimal type:

```
double
```

---

# Scientific Notation

```
1.2e3
```

Means

```
1.2 × 10³
```

---

# Boolean Literals

```
true
false
```

---

# Character Literals

```
'A'
```

Unicode

```
'\u0041'
```

Integer

```
char c = 65
```

---

# Escape Characters

| Escape | Meaning      |
| ------ | ------------ |
| \n     | newline      |
| \t     | tab          |
| \      | backslash    |
| '      | single quote |
| "      | double quote |

---

# String Literals

```
String s = "Java"
```

Strings are **objects**.

---

# Java 1.7 Improvements

```
binary literals
underscore in numbers
```

Example

```
1_000_000
```

---

# 5. Variables

Variable = **data storage container**

Example

```
int x = 10
```

---

# Types of Variables

```
Local
Instance
Static
```

---

# Local Variables

Declared inside method.

```
void test() {
 int x = 10;
}
```

Properties

```
stored in stack
no default value
must initialize
```

---

# Instance Variables

Declared inside class.

```
class Test {
 int x;
}
```

Properties

```
object level
stored in heap
default values assigned
```

---

# Static Variables

Declared using

```
static
```

Example

```
static int count;
```

Properties

```
class level
single copy
stored in method area
```

---

# Variable Memory Diagram

```
JVM Memory
│
├── Stack
│     Local Variables
│
├── Heap
│     Objects
│     Instance Variables
│
└── Method Area
      Static Variables
```

---

# Variable Differences

| Feature       | Local  | Instance | Static      |
| ------------- | ------ | -------- | ----------- |
| Location      | method | class    | class       |
| Memory        | stack  | heap     | method area |
| Default value | no     | yes      | yes         |

---

# 6. Type Casting

Type casting = converting one data type to another.

---

# Types

```
Widening
Narrowing
```

---

# Widening

```
smaller → larger
automatic
no data loss
```

Example

```
int → double
```

---

# Narrowing

```
larger → smaller
manual
data loss possible
```

Example

```
double → int
```

---

# Widening Conversion Diagram

```
byte
  ↓
short
  ↓
int
  ↓
long
  ↓
float
  ↓
double
```

---

# Narrowing Conversion

Reverse order.

---

# Type Promotion

In arithmetic operations

```
byte
short
char
```

are promoted to

```
int
```

Example

```
byte a = 10
byte b = 20

int c = a + b
```

---

# 7. Arrays

Array = collection of same type elements.

Example

```
int[] arr = {10,20,30}
```

---

# Steps

```
Declaration
Creation
Initialization
```

---

# Declaration

```
int[] arr
```

or

```
int arr[]
```

---

# Creation

```
new int[5]
```

---

# Initialization

```
arr[0] = 10
```

Shortcut

```
int[] arr = {10,20,30}
```

---

# Array Default Values

| Type    | Default  |
| ------- | -------- |
| int     | 0        |
| boolean | false    |
| double  | 0.0      |
| char    | '\u0000' |
| object  | null     |

---

# Array Properties

```
arrays are objects
stored in heap
index starts from 0
length property available
```

---

# Multidimensional Array

```
int[][] matrix
```

Example

```
int[][] matrix = {
 {1,2,3},
 {4,5,6}
}
```

---

# Jagged Arrays

Rows have different lengths.

```
int[][] arr = new int[3][]
```

---

# 8. Command Line Arguments

Values passed when running program.

Example

```
java Test A B C
```

---

# Main Method

```
public static void main(String[] args)
```

---

# args Array

```
args[0]
args[1]
args[2]
```

All arguments are **String**.

---

# Conversion Example

```
int x = Integer.parseInt(args[0])
```

---

# args Length

```
args.length
```

---

# Important Facts

```
args is never null
args is empty array if no input
```

---

# 9. Java Coding Standards

Naming conventions.

---

# Class Naming

```
PascalCase
```

Example

```
StudentManager
BankAccount
```

---

# Variable Naming

```
camelCase
```

Example

```
studentName
totalSalary
```

---

# Method Naming

```
camelCase
```

Example

```
calculateSalary()
displayDetails()
```

---

# Constants

```
UPPER_CASE
```

Example

```
MAX_VALUE
PI
```

---

# Package Naming

Lowercase.

Example

```
com.company.project
```

---

# Interface Naming

Usually adjectives.

Example

```
Runnable
Serializable
Comparable
```

---

# FINAL MEGA DIAGRAM — DATA TYPES + CONVERSION

```
JAVA DATA TYPES
│
├── Primitive
│
│   Numeric
│   │
│   ├── Integral
│   │      byte (1B)
│   │      short (2B)
│   │      int (4B)
│   │      long (8B)
│   │
│   └── Floating
│          float (4B)
│          double (8B)
│
│   Character
│        char (2B)
│
│   Boolean
│        boolean
│
└── Non Primitive
        String
        Array
        Class
        Interface
```

---

# MEGA TYPE CONVERSION FLOW

```
byte
  ↓
short
  ↓
int
  ↓
long
  ↓
float
  ↓
double
```

Reverse requires **explicit casting**.

---

# OPERATIONS ALLOWED

| Type    | Arithmetic | Logical | Comparison |
| ------- | ---------- | ------- | ---------- |
| byte    | yes        | no      | yes        |
| short   | yes        | no      | yes        |
| int     | yes        | no      | yes        |
| long    | yes        | no      | yes        |
| float   | yes        | no      | yes        |
| double  | yes        | no      | yes        |
| char    | yes        | no      | yes        |
| boolean | no         | yes     | yes        |

---

# ULTRA IMPORTANT INTERVIEW TRICKS

```
byte + byte → int
char + char → int
decimal default → double
integer default → int
boolean cannot convert to int
args never null
length is property not method
array index starts from 0
String is class not primitive
```



# 🔥 CORE RULES (MUST REMEMBER)

## 1. Widening Conversion (Safe)

```text
byte → short → int → long → float → double
```

* ✅ Automatic
* ❌ No data loss

Example:

```java
int x = 10;
double d = x;   // widening
```

---

## 2. Narrowing Conversion (Risky)

```text
double → float → long → int → short → byte
```

* ⚠️ Requires casting
* ❗ Data loss possible

Example:

```java
double d = 10.5;
int x = (int)d;   // narrowing
```

---

## 3. Special Rule — char

```text
char → int → long → float → double   ✅
```

BUT:

```text
byte/short → char ❌ implicit
```

Example:

```java
char c = 'A';
int x = c;   // 65
```

---

## 4. Boolean Rule (VERY IMPORTANT)

```text
boolean ↔ any numeric type ❌ NOT ALLOWED
```

❗ Java does NOT allow:

```java
boolean b = 1;   // ❌
int x = true;    // ❌
```

---

# ⚡ SPECIAL CASES (VERY IMPORTANT FOR INTERVIEWS)

---

## 🔥 Case 1: byte + byte → int

```java
byte a = 10;
byte b = 20;

byte c = a + b;   // ❌ error
```

Why?

```text
a + b → int
```

Correct:

```java
byte c = (byte)(a + b);
```

---

## 🔥 Case 2: char + char → int

```java
char a = 'A';
char b = 'B';

int c = a + b;   // ✅
```

---

## 🔥 Case 3: char ↔ numeric

```java
char c = 65;
System.out.println(c);  // A
```

---

## 🔥 Case 4: long → float (⚠️ Precision Loss)

```java
long l = 1234567890123L;
float f = l;   // allowed but precision loss
```

---

## 🔥 Case 5: float → double

```java
float f = 10.5f;
double d = f;   // safe
```

---

## 🔥 Case 6: double → float

```java
double d = 10.5;
float f = (float)d;   // required cast
```

---

## 🔥 Case 7: int → char

```java
int x = 65;
char c = (char)x;   // A
```

---

## 🔥 Case 8: char → byte

```java
char c = 'A';
byte b = (byte)c;   // allowed with cast
```

---

# ⚡ TYPE PROMOTION RULES (CRITICAL)

During expressions:

```text
byte, short, char → automatically become int
```

---

## Example

```java
byte a = 10;
byte b = 20;

int c = a + b;   // result is int
```

---

# ⚡ MIXED TYPE PROMOTION

```java
int + double → double
float + long → float
```

Rule:

```text
Result type = biggest type in expression
```

---

# 🔥 QUICK MEMORY TRICK

```text
WIDENING = SAFE (AUTO)
NARROWING = RISK (CAST)
BOOLEAN = ISOLATED (NO CONVERSION)
```

---

# 🧠 ULTRA IMPORTANT INTERVIEW SUMMARY

```text
✔ byte + byte = int
✔ char + char = int
✔ default integer = int
✔ default decimal = double
✔ boolean cannot convert to anything
✔ narrowing requires casting
✔ widening is automatic
✔ char behaves like unsigned int
```

---

# 🚀 FINAL VISUAL FLOW

```text
           double
             ↑
           float
             ↑
            long
             ↑
            int
          ↑     ↑
       short   char
          ↑
         byte
```

---

If you want next level 🔥
I can give you:

* **All operator + type conversion combined table**
* **100 Java interview tricky questions on casting**
* **Real-world bugs caused by type casting**

Just tell me 👍
