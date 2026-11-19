# JAVA OPERATORS & ASSIGNMENTS – SCJP/OCPJP REVISION NOTES

## (Rules + Internal Working + Exam Facts)

Based on Durga Sir Notes. 

---

# 1. INCREMENT & DECREMENT (++ , --)

## Core Rules

| Rule                                         | Valid    | Invalid               |
| -------------------------------------------- | -------- | --------------------- |
| Applicable only on variables                 | `++x`    | `++10`                |
| Nesting not allowed                          | `++x`    | `++(++x)`             |
| Cannot apply on final variable               | -        | `final int x=10;x++;` |
| Applicable for all primitives except boolean | `char++` | `boolean++`           |

---

## Internal Working

| Expression | Internal Compiler View |
| ---------- | ---------------------- |
| `b++`      | `b=(byte)(b+1)`        |
| `b--`      | `b=(byte)(b-1)`        |
| `++b`      | `b=(byte)(b+1)`        |
| `--b`      | `b=(byte)(b-1)`        |

### Important Exam Fact

| Code                | Result |
| ------------------- | ------ |
| `byte b=10; b++;`   | Valid  |
| `byte b=10; b=b+1;` | CE     |
| `byte b=10; b+=1;`  | Valid  |

Reason:

```java
b++;
```

Compiler converts:

```java
b=(byte)(b+1);
```

---

## Pre vs Post

| Expression | Internal Working      | Result    |
| ---------- | --------------------- | --------- |
| `y=++x`    | Increment then assign | x=11,y=11 |
| `y=x++`    | Assign then increment | x=11,y=10 |
| `y=--x`    | Decrement then assign | x=9,y=9   |
| `y=x--`    | Assign then decrement | x=9,y=10  |

---

## Famous SCJP Question

```java
int x=10;
x=x++;
System.out.println(x);
```

### Internal Working

| Step             | Value |
| ---------------- | ----- |
| Save old value   | 10    |
| Increment x      | 11    |
| Assign old value | 10    |

Output:

```java
10
```

---

# 2. ARITHMETIC OPERATORS (+,-,*,/,%)

## Type Promotion Rule

```text
Result Type = max(int, type1, type2)
```

---

## Promotion Table

| Expression   | Internal Promotion | Result Type |
| ------------ | ------------------ | ----------- |
| byte+byte    | int+int            | int         |
| byte+short   | int+int            | int         |
| short+short  | int+int            | int         |
| char+char    | int+int            | int         |
| char+int     | int+int            | int         |
| int+long     | long+long          | long        |
| float+double | double+double      | double      |
| int+double   | double+double      | double      |

---

## Exam Outputs

| Expression | Output |
| ---------- | ------ |
| `'a'+'b'`  | 195    |
| `'a'+1`    | 98     |
| `'a'+1.2`  | 98.2   |

---

# 3. INFINITY & NaN

## Integral Arithmetic

| Expression | Result              |
| ---------- | ------------------- |
| `10/0`     | ArithmeticException |
| `10%0`     | ArithmeticException |
| `0/0`      | ArithmeticException |

---

## Floating Point Arithmetic

| Expression | Result    |
| ---------- | --------- |
| `10/0.0`   | Infinity  |
| `-10/0.0`  | -Infinity |
| `0.0/0.0`  | NaN       |
| `-0.0/0.0` | NaN       |

---

## NaN Rules

| Expression | Result |
| ---------- | ------ |
| `NaN==NaN` | false  |
| `NaN>10`   | false  |
| `NaN<10`   | false  |
| `NaN>=10`  | false  |
| `NaN<=10`  | false  |
| `NaN!=10`  | true   |
| `NaN!=NaN` | true   |

---

# 4. STRING CONCATENATION (+)

## Core Rule

| Condition                   | Behavior            |
| --------------------------- | ------------------- |
| Both operands numeric       | Arithmetic Addition |
| At least one operand String | Concatenation       |

---

## Internal Evaluation

```java
"ashok"+10+20
```

↓

```java
("ashok"+10)+20
```

↓

```java
ashok1020
```

---

## Exam Outputs

| Expression         | Output      |
| ------------------ | ----------- |
| `"ashok"+10+20+30` | ashok102030 |
| `10+20+30+"ashok"` | 60ashok     |
| `10+20+"ashok"+30` | 30ashok30   |
| `10+"ashok"+20+30` | 10ashok2030 |

---

# 5. RELATIONAL OPERATORS (< <= > >=)

## Rules

| Rule                                         |
| -------------------------------------------- |
| Applicable for all primitives except boolean |
| Not applicable for objects                   |
| Nesting not allowed                          |

---

## Examples

| Expression    | Result |
| ------------- | ------ |
| `10<20`       | true   |
| `'b'>'a'`     | true   |
| `'a'>100.5`   | false  |
| `true>false`  | CE     |
| `"abc">"xyz"` | CE     |
| `10>20>30`    | CE     |

---

# 6. EQUALITY OPERATORS (== , !=)

## Primitive Types

| Expression     | Result |
| -------------- | ------ |
| `10==20`       | false  |
| `'a'=='b'`     | false  |
| `'a'==97.0`    | true   |
| `false==false` | true   |

---

## Object Types

### Internal Meaning

```java
r1==r2
```

↓

```text
Address Comparison
```

---

### Example

| Expression | Result |
| ---------- | ------ |
| `t1==t2`   | false  |
| `t1==t3`   | true   |

---

## Null Rules

| Expression   | Result                   |
| ------------ | ------------------------ |
| `obj==null`  | false (if object exists) |
| `null==null` | true                     |

---

# 7. == vs equals()

| ==                 | equals()           |
| ------------------ | ------------------ |
| Address Comparison | Content Comparison |
| Reference Check    | Data Check         |
| Operator           | Method             |

---

### Example

```java
String s1=new String("ashok");
String s2=new String("ashok");
```

| Expression      | Result |
| --------------- | ------ |
| `s1==s2`        | false  |
| `s1.equals(s2)` | true   |

---

# 8. instanceof

## Syntax

```java
obj instanceof ClassName
```

---

## Internal Logic

```text
Is object compatible with specified type?
```

---

## Examples

| Expression               | Result |
| ------------------------ | ------ |
| `t instanceof Thread`    | true   |
| `t instanceof Runnable`  | true   |
| `t instanceof Object`    | true   |
| `t instanceof String`    | CE     |
| `null instanceof String` | false  |

---

# 9. BITWISE OPERATORS

## Boolean Truth Table

| A | B | & | | | ^ |
| - | - | - | - | - |
| T | T | T | T | F |
| T | F | F | T | T |
| F | T | F | T | T |
| F | F | F | F | F |

---

## Integral Examples

| Expression | Output |   |
| ---------- | ------ | - |
| `4&5`      | 4      |   |
| `4         | 5`     | 5 |
| `4^5`      | 1      |   |

---

## Internal Binary

```text
4 = 100
5 = 101
```

```text
100 & 101 = 100 = 4
100 | 101 = 101 = 5
100 ^ 101 = 001 = 1
```

---

# 10. COMPLEMENT OPERATORS

## Bitwise Complement (~)

| Rule                               |
| ---------------------------------- |
| Applicable only for integral types |

### Internal Working

```text
~x = -(x+1)
```

---

### Example

```java
~4
```

↓

```text
-(4+1)
```

↓

```text
-5
```

---

## Boolean Complement (!)

| Rule                        |
| --------------------------- |
| Applicable only for boolean |

| Expression | Output |
| ---------- | ------ |
| `!true`    | false  |
| `!false`   | true   |
| `!4`       | CE     |

---

# 11. SHORT CIRCUIT OPERATORS

## Comparison

| & , |                   | && , ||                 |
| ----------------------- | ----------------------- |
| Evaluates both operands | May skip second operand |
| Boolean + Integral      | Boolean only            |
| Lower Performance       | Better Performance      |

---

## Internal Logic

| Expression | RHS Evaluated When |    |                 |
| ---------- | ------------------ | -- | --------------- |
| `x&&y`     | only if x=true     |    |                 |
| `x         |                    | y` | only if x=false |

---

# 12. TYPE CASTING

## Widening (Implicit)

### Compiler Performs

```text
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

char → int
```

---

### Internal Examples

| Code           | Compiler Treats As     |
| -------------- | ---------------------- |
| `int x='A';`   | `int x=(int)'A';`      |
| `double d=10;` | `double d=(double)10;` |

---

## Narrowing (Explicit)

### Programmer Performs

```java
byte b=(byte)x;
```

---

## Internal Working

```java
int x=130;
byte b=(byte)x;
```

Keep last 8 bits only.

Output:

```java
-126
```

---

## Decimal Loss

```java
double d=130.456;
int x=(int)d;
```

Output:

```java
130
```

---

# 13. ASSIGNMENT OPERATORS

## Types

| Type     | Example      |
| -------- | ------------ |
| Simple   | `a=10`       |
| Chained  | `a=b=c=d=20` |
| Compound | `a+=10`      |

---

## Compound Assignment Internal Working

| Statement | Compiler Converts To |
| --------- | -------------------- |
| `a+=b`    | `a=(typeOfA)(a+b)`   |
| `a-=b`    | `a=(typeOfA)(a-b)`   |
| `a*=b`    | `a=(typeOfA)(a*b)`   |
| `a/=b`    | `a=(typeOfA)(a/b)`   |

---

## Important Exam Fact

| Code                | Result |
| ------------------- | ------ |
| `byte b=10; b=b+1;` | CE     |
| `byte b=10; b+=1;`  | Valid  |
| `byte b=10; b++;`   | Valid  |

---

# 14. CONDITIONAL OPERATOR (?:)

| Fact                          |
| ----------------------------- |
| Only ternary operator in Java |
| Nesting allowed               |

Example:

```java
int x=(10>20)?30:40;
```

Output:

```java
40
```

---

# 15. new Operator

| Fact                       |
| -------------------------- |
| Creates Object             |
| Calls Constructor          |
| No delete operator in Java |
| GC destroys unused objects |

---

# 16. [] Operator

| Use               |
| ----------------- |
| Array Declaration |
| Array Creation    |
| Array Access      |

---

# 17. OPERATOR PRECEDENCE

| Level | Operators                           |
| ----- | ----------------------------------- |
| 1     | `[] x++ x-- ++x --x ~ ! new (type)` |
| 2     | `* / %`                             |
| 3     | `+ -`                               |
| 4     | `>> >>> <<`                         |
| 5     | `< <= > >= instanceof`              |
| 6     | `== !=`                             |
| 7     | `&`                                 |
| 8     | `^`                                 |
| 9     | `\|`                                |
| 10    | `&&`                                |
| 11    | `\|\|`                              |
| 12    | `?:`                                |
| 13    | Assignment Operators                |

---

# 18. OPERAND EVALUATION RULE

## Golden Rule

```text
Operands Always Evaluate Left → Right
```

Even if operator precedence differs.

---

# 19. new vs newInstance()

| new                                  | newInstance()                          |
| ------------------------------------ | -------------------------------------- |
| Operator                             | Method                                 |
| Compile Time Class Known             | Runtime Class Known                    |
| No Default Constructor Required      | Default Constructor Required           |
| Missing Class → NoClassDefFoundError | Missing Class → ClassNotFoundException |

---

# 20. instanceof vs isInstance()

| instanceof            | isInstance()           |
| --------------------- | ---------------------- |
| Operator              | Method                 |
| Static Type Check     | Runtime Type Check     |
| Type Known Beforehand | Type Known Dynamically |

---

# 21. MOST IMPORTANT SCJP EXAM FACTS

| Fact                              |   |
| --------------------------------- | - |
| `++4` ❌                           |   |
| `++(++x)` ❌                       |   |
| `boolean++` ❌                     |   |
| `finalVar++` ❌                    |   |
| `byte+byte=int` ✔                 |   |
| `char+char=int` ✔                 |   |
| `b++ → b=(byte)(b+1)` ✔           |   |
| `b+=1 → b=(byte)(b+1)` ✔          |   |
| `b=b+1` ❌                         |   |
| `10/0 → ArithmeticException` ✔    |   |
| `10/0.0 → Infinity` ✔             |   |
| `0.0/0.0 → NaN` ✔                 |   |
| `NaN==NaN → false` ✔              |   |
| `null==null → true` ✔             |   |
| `null instanceof X → false` ✔     |   |
| `== → Reference Comparison` ✔     |   |
| `equals() → Content Comparison` ✔ |   |
| `+ → Only Overloaded Operator` ✔  |   |
| `?: → Only Ternary Operator` ✔    |   |
| Operands Evaluate Left → Right ✔  |   |
