# Java OOP Masterclass — मराठी Tutorial आणि Tricky Interview Questions

**स्तर:** Beginner ते 4+ वर्षांचा Java Developer | **आवृत्ती 2:** JVM internals, Java 8–25, Junior ते Senior interview preparation

> हा अभ्यासक्रम दिलेल्या `interview` transcript मधील Java OOP विभाग आणि 71 पानी `5. OOPS.pdf` (2016) या दोन्हींच्या topic coverage वर आधारित आहे. उदाहरणे आणि diagrams नव्याने समजावले आहेत; जुने version-specific किंवा अतिसुलभ केलेले नियम आवश्यक तेथे दुरुस्त केले आहेत. त्यातील Collections विभाग या नोट्समध्ये घेतलेला नाही. Transcript मधील प्रश्नांबरोबर आवश्यक मूलभूत संकल्पना, production scenarios आणि output-based प्रश्न जोडले आहेत. Java keywords आणि APIs इंग्रजीत, स्पष्टीकरण मराठी देवनागरीत आहे.

## अभ्यासाचा क्रम

| अध्याय | Concept | काय शिकायचे? |
|---|---|---|
| 1 | Class, Object, Reference | JVM memory, loading, linking, initialization, heap allocation, GC, aliasing |
| 2 | Constructors, Initialization | Static/instance control flow, RIWO, constructor chaining, recursive calls |
| 3 | Encapsulation, Immutability | Validation, defensive copies |
| 4 | Inheritance | IS-A, reuse, restrictions, casting |
| 5 | Polymorphism | Overloading, overriding, dynamic dispatch |
| 6 | Abstraction | Abstract class, interface, diamond problem |
| 7 | Interface प्रकार | Marker, functional, default/static/private, lambda |
| 8 | Access modifiers, Keywords | private, protected, static, final, this, super |
| 9 | Nested classes | Static nested, inner, local, anonymous |
| 10 | Object class | equals, hashCode, toString, clone |
| 11 | Object relationships | Association, aggregation, composition, dependency |
| 12 | Cohesion, Coupling, SOLID | Maintainable production design |
| 13 | Modern Java OOP | Record, sealed, pattern matching, Java 25 |
| 13A | Object creation patterns | Reflection, factory, singleton, multiton |
| 14 | Interview practice | Output, compile errors, design questions |
| 15 | Revision | Concept map, exercises, source coverage checklist |

---

# 1. Class, Object आणि Reference

## 1.1 OOP म्हणजे काय आणि कशासाठी?

मोठा application तयार करताना फक्त functions आणि स्वतंत्र variables वापरल्यास कोणता data कोणत्या operation चा आहे हे समजणे कठीण होते. Object-Oriented Programming मध्ये संबंधित data (state) आणि त्यावर काम करणारे methods (behavior) एकाच class मध्ये ठेवतो. त्या class वरून वेगवेगळे objects तयार करता येतात.

```text
                OBJECT-ORIENTED PROGRAMMING
                           |
      +--------------------+---------------------+
      |                    |                     |
  Class/Objects       Four pillars          Design quality
      |                    |                     |
  State + Behavior    Encapsulation          Cohesion
                      Inheritance            Coupling
                      Polymorphism           SOLID
                      Abstraction
```

उदा. CI/CD application मध्ये प्रत्येक Pipeline चा ID, status आणि execute() operation असतो. प्रत्येक pipeline object वेगळी state ठेवतो.

```java
class Pipeline {
    private final String id;  // प्रत्येक object चा स्वतंत्र ID
    private String status = "CREATED";

    Pipeline(String id) {
        this.id = id;
    }

    void execute() {
        status = "RUNNING";    // याच object ची state बदलते
    }

    String getStatus() {
        return status;
    }
}

class Demo {
    public static void main(String[] args) {
        Pipeline p1 = new Pipeline("P1");
        Pipeline p2 = new Pipeline("P2");
        p1.execute();
        System.out.println(p1.getStatus()); // RUNNING
        System.out.println(p2.getStatus()); // CREATED
    }
}
```

## 1.2 Class vs Object vs Reference

| Class | Object | Reference |
|---|---|---|
| Type/रचना आणि behavior ची घोषणा | त्या type चे प्रत्यक्ष instance | Object पर्यंत पोहोचण्यासाठी वापरले जाणारे reference value |
| `Pipeline` | `new Pipeline("P1")` | `p1` |
| अनेक objects तयार होऊ शकतात | स्वतंत्र instance state असू शकते | अनेक references एकाच object कडे निर्देश करू शकतात |

```text
Class: Pipeline
  fields: id, status
  method: execute()

Method frame (conceptual)       Heap objects (conceptual)
  p1 --------------------------> [id=P1, status=RUNNING]
  p2 --------------------------> [id=P2, status=CREATED]
  p3 --------------------+
                          +----> Same object as p1
```

References केवळ stack मध्येच असतात असे नाही. Local references method frame मध्ये असू शकतात; object fields, arrays आणि static fields मध्येही references असतात. JVM reference म्हणजे Java code ला मिळणारा raw memory address नाही. JIT काही allocations optimize देखील करू शकतो. Diagram हा सामान्य conceptual model आहे.

## 1.3 JVM Memory Architecture: object कुठे तयार होतो?

`Student s = new Student("Nikhil", 101);` लिहिल्यावर सर्व data एकाच memory मध्ये ठेवला जात नाही. JVM specification नुसार class instances आणि arrays **Heap** मधून allocate होतात. प्रत्येक thread च्या JVM stack मध्ये method frames असतात. Class-level metadata साठी JVM चा **Method Area** हा logical area आहे; HotSpot Java 8+ मध्ये class metadata प्रामुख्याने native Metaspace मध्ये ठेवला जातो.

```text
JVM process
+-------------------------+---------------------------+
| THREAD STACK            | HEAP (shared)             |
| main() frame (after ctor)| +-----------------------+ |
| s = reference R1 -------+-> Student object R1     | |
| local int n = 101       | | rollNo = 101          | |
|                         | | name ----+            | |
| Student() frame         | +----------|------------+ |
| this = ref R1           |            v              |
| parameter rollNo = 101  |       String "Nikhil"      |
+-------------------------+---------------------------+
| METHOD AREA (logical; class metadata)               |
| Student class structure, methods, constant pool     |
+-----------------------------------------------------+
```

| Memory area | काय ठेवले जाते? | कोणासाठी? | उदाहरण |
|---|---|---|---|
| JVM Stack | Local variables, references, operand stack, invocation frames | प्रत्येक thread साठी स्वतंत्र | main() मधील s reference; constructor parameters |
| Heap | Objects, arrays, instance fields; object मध्ये असलेले references | threads मध्ये shared | Student instance, String objects, arrays |
| Method Area | Classes ची runtime structure, method code, runtime constant pool | shared | Student methods आणि field metadata |
| Metaspace (HotSpot) | Class metadata, native memory | class loader संबंधित allocation | Student class metadata |
| PC Register | Thread सध्या ज्या JVM instruction वर आहे त्यासंबंधी माहिती | प्रत्येक thread | interpreter instruction tracking |
| Native Method Stack | Native calls साठी लागणारा stack (implementation-specific) | thread | JNI call |

**महत्त्वाचे:** Method Area हा specification मधील logical concept आहे, Metaspace ही HotSpot implementation detail. प्रत्येक static value Metaspace मध्येच असतो असे नाही. HotSpot मध्ये Java class mirrors (`java.lang.Class`) heap वर असतात आणि static fields त्या implementation शी संबंधित असू शकतात. Diagram मध्ये constructor frame construction दरम्यान व main() मधील assigned reference construction नंतर दाखवला आहे; ते एकाच क्षणी उपस्थित असल्याचा दावा नाही. Java references हे language-level values आहेत; raw pointer address थेट Java मध्ये मिळत नाही. JVM/JIT escape analysis ने काही allocations प्रत्यक्षात eliminate होऊ शकतात; तरी language/JVM conceptual model मध्ये object heap allocation आहे.

### 1.3.1 Class loading म्हणजे नेमके काय?

Class loading हा **type ची runtime representation उपलब्ध करून देण्याचा टप्पा** आहे. तो object initialization नाही.

`Student.java` compiler ने `Student.class` (bytecode) मध्ये बदलतो. JVM ला Student type प्रथम लागला की संबंधित class loader bytecode शोधून JVM मध्ये class define करतो; JVM त्या class ची runtime माहिती तयार करते आणि त्या class ला प्रतिनिधित्व करणारा `Class<Student>` object उपलब्ध होतो. Class load झाला असला तरी static initializer चाललेला असेलच असे नाही.

```text
Student.java -> javac -> Student.class (bytecode)
                              |
                        Class loader
                              |
                        Runtime Class
                              |
                          Linking
                              |
                        Initialization
```

Classloader चे सामान्य प्रकार (HotSpot/OpenJDK):
- Bootstrap: Java core classes.
- Platform: platform libraries.
- Application: classpath/module path वरील application classes.
- Custom: application servers, plugin isolation, framework loading.

एकाच नावाचे types वेगवेगळ्या defining class loaders ने define केले तर JVM च्या दृष्टीने वेगळे types असू शकतात.

### 1.3.2 Linking म्हणजे काय? Verification, Preparation, Resolution

Linking मध्ये JVM load झालेल्या class ला execution साठी तयार करते. हे तीन concepts वेगळे लक्षात ठेवा.

| टप्पा | नेमके काय होते? | उदाहरण |
|---|---|---|
| Verification | Bytecode valid आहे का आणि JVM च्या safety/type rules नुसार आहे का हे तपासले जाते. | int साठी असलेल्या instruction ला चुकीचा operand वापरणे invalid. |
| Preparation | Class-level static storage/state तयार होते; static fieldsना सामान्य default values मिळतात. | `static int count=10` चे आधी default 0. |
| Resolution | Symbolic class/field/method references प्रत्यक्ष runtime entities शी जोडले जातात. काही resolution lazy होऊ शकते. | Student चे `print()` reference कोणत्या class/member शी जोडायचे. |

Static final constant variablesना विशेष initialization rules आहेत; सर्व static final fields compile-time constants नसतात. उदा. `static final int LIMIT=10` ही constant variable आहे; `static final Integer LIMIT=10` नाही.

### 1.3.3 Class initialization म्हणजे काय?

**Class initialization** म्हणजे class चे static field initializers आणि static initializer blocks चालवून class-level state प्रत्यक्ष initial values मध्ये आणण्याची प्रक्रिया. JVM यासाठी class initialization procedure वापरते; compiler साधारण non-constant static initialization code `<clinit>` special JVM method मध्ये ठेवतो.

```java
class Startup {
    // Preparation वेळी count=0. Initialization मध्ये assignment होते.
    static int count = 10;

    static {
        count += 5;
        System.out.println("Static initialization: " + count);
    }

    Startup() {
        System.out.println("Constructor");
    }

    static void printCount() {
        System.out.println(count);
    }
}

class Demo {
    public static void main(String[] args) {
        Startup.printCount(); // FIRST active use: static setup
        new Startup();        // पहिला object; static block पुन्हा नाही
        new Startup();        // दुसरा object; static block पुन्हा नाही
    }
}
```

**Output:** Static initialization: 15 → 15 → Constructor → Constructor.

```text
Class preparation       Class initialization          Instance creation
count = 0          -->  count = 10 --> count = 15 --> object 1, object 2
                        static block prints once      constructor prints twice
```

Class initialization **प्रत्येक defining class loader शी संबंधित Class identity साठी**, यशस्वी initialization सामान्यतः एकदाच. New objects मात्र अनेक वेळा allocate होऊ शकतात. दुसरा thread त्याच class च्या initialization मध्ये आला तर JVM initialization protocol द्वारे coordination करते. Class initialization fail झाल्यास पहिल्या active use ला `ExceptionInInitializerError` सारखी error मिळू शकते; पुढील uses ला `NoClassDefFoundError` (class initialization failed) येऊ शकतो. त्यामुळे static block मध्ये unreliable network calls किंवा दीर्घ काम टाळणे चांगले.

### 1.3.4 Class initialization कधी trigger होते?

| Expression | साधारणपणे Student initialize? | कारण |
|---|---|---|
| `new Student()` | हो | Object creation हा active use |
| `Student.show()` (Student-declared static method) | हो | Static method call |
| `Student.count` (non-constant static field) | हो | Field declared by Student चा active use |
| `Student.count = 20` | हो | Static assignment |
| `Student.class` | नाही | Class literal, initialization आवश्यक नाही |
| `Student[] array = new Student[5]` | नाही | Array तयार होतो, Student instances नाहीत |
| `Student.MAX` compile-time constant | नाही | constant value compile-time inline होऊ शकते |
| `Class.forName("Student")` | हो | default overload class initialize करते |
| `Class.forName("Student", false, loader)` | नाही | explicitly initialization disable |

Superclass आधी initialize होतो; default methods declare करणारी आवश्यक superinterfaces च्या initialization चेही rules आहेत. Subclass ने inherited static field नावाने access केल्यावर field declare करणारा class initialize होतो; subclass अनिवार्यपणे initialize होत नाही.

### 1.3.5 `new Student()`: step-by-step object allocation

```text
Student s = new Student("Nikhil", 101)
          |
          v
[CLASS LOADING + LINKING] (आधी पूर्ण नसेल तर)
          |
          v
[CLASS INITIALIZATION] (आधी पूर्ण नसेल तर)
          |
          v
[HEAP] Allocate memory for ONE Student object
          |  fields: name=null, rollNo=0, active=false
          v
[CONSTRUCTOR CHAIN] Object() -> superclass constructor
          |
          v
[INSTANCE INIT] field initializers + blocks
          |
          v
[Student CONSTRUCTOR] name=Nikhil, rollNo=101
          |
          v
[STACK FRAME] local 's' receives reference to HEAP object
```

**Step 1 — Class preparation:** Class गरजेप्रमाणे load/link/initialize होतो. यापूर्वी Student ची metadata runtime मध्ये उपलब्ध नसेल तर JVM ती तयार करते.

**Step 2 — Heap allocation:** Student instance च्या सर्व instance fields (superclass च्या instance fields सहित) साठी heap मध्ये object storage allocate होते. Heap shared आहे. पुरेशी memory मिळाली नाही तर `OutOfMemoryError` येऊ शकतो. Object च्या layout मध्ये VM-specific header, class information आणि fields असू शकतात. Exact bytes alignment, JVM flags आणि field layout वर बदलतात; प्रत्येक object चा size ठराविक गृहित धरू नये.

**Step 3 — Default values:** JVM instance fieldsना default values देते; हा phase explicit initializers च्या आधी होतो. int = 0, boolean = false, reference = null. Local variable ला मात्र definite assignment लागते.

| Field type | Default value |
|---|---|
| byte, short, int, long | 0 (typed zero) |
| float, double | 0.0 (positive zero) |
| char | U+0000 |
| boolean | false |
| class/interface/array reference | null |

**Step 4 — Constructor chaining:** JVM/runtime एका object मध्ये parent भाग initialize करतो. `super()` मुळे स्वतंत्र parent object निर्माण होत नाही. Java 21 च्या traditional constructors मध्ये superclass constructor च्या normal return नंतर त्या class चे field initializers आणि instance blocks textual order ने चालतात.

**Step 5 — Instance initialization:** Field initializers (उदा. `boolean active=true`) आणि instance blocks त्या class च्या constructor body आधी चालतात.

**Step 6 — Constructor body:** User-provided arguments validate/assign होतात. Constructor चा return type नसतो; `new` expression चा result reference आहे.

**Step 7 — Assignment:** Constructor सामान्यपणे पूर्ण झाल्यावरच `s` ला reference assign होतो. Constructor throw झाला तर assignment पूर्ण होत नाही; अर्धवट object इतरत्र leak नसेल तर GC पात्र होऊ शकतो.

### 1.3.6 प्रत्यक्ष code सोबत heap state कशी बदलते?

```java
class Student {
    static int count = 10;    // class-level field: static init
    String name;              // heap object: initially null
    int rollNo;               // heap object: initially 0
    boolean active = true;    // explicit instance initializer

    static {
        System.out.println("STATIC count = " + count);
    }

    {
        System.out.printf("BLOCK: name=%s, roll=%d, active=%b%n",
                          name, rollNo, active);
    }

    Student(String name, int rollNo) {
        this.name = name;
        this.rollNo = rollNo;
        count++;
        System.out.println("CTOR: " + this.name);
    }
}
class Demo {
    public static void main(String[] args) {
        Student s1 = new Student("Nikhil", 101);
        Student s2 = new Student("Amit", 102);
        System.out.println("count=" + Student.count);
    }
}
```

| Execution step | s1 heap state | s2 heap state | Student.count (shared class field) |
|---|---|---|---|
| Preparation | Not created | Not created | 0 |
| Class initialization | Not created | Not created | 10 (STATIC printed) |
| Allocate s1 | null, 0, false | Not created | 10 |
| s1 instance block | null, 0, true | Not created | 10 |
| s1 constructor | Nikhil, 101, true | Not created | 11 |
| Allocate s2 | Nikhil, 101, true | null, 0, false | 11 |
| s2 instance block | Nikhil, 101, true | null, 0, true | 11 |
| s2 constructor | Nikhil, 101, true | Amit, 102, true | 12 |

```text
Stack:                 Heap:
+-----------+          +---------------------------+
| s1 -------+--------->| Student #1               |
| s2 ----+  |          | name=Nikhil, rollNo=101   |
+--------|--+          | active=true               |
         |             +---------------------------+
         |             +---------------------------+
         +------------>| Student #2               |
                       | name=Amit, rollNo=102     |
                       | active=true               |
                       +---------------------------+
Class-level storage:       count=12 (shared)
```

Output:
```text
STATIC count = 10
BLOCK: name=null, roll=0, active=true
CTOR: Nikhil
BLOCK: name=null, roll=0, active=true
CTOR: Amit
count=12
```

### 1.3.7 Bytecode level (advanced revision)

`javap -c Demo` वापरून bytecode पाहू शकता. साध्या `new Student()` साठी साधारण bytecode:

```text
new           Student        // allocation + required class initialization
dup                          // operand stack वर reference copy
invokespecial Student.<init> // constructor invocation
astore_1                     // local variable slot ला reference store
```

हा typical compiler output आहे, bytecode offsets आणि local variable index expression नुसार बदलतात. `<clinit>` class initialization साठी; `<init>` instance initialization method साठी JVM special names आहेत. `new` JVM instruction आणि Java source-level construction expression यांमध्ये फरक समजा.

| Class initialization | Instance initialization / allocation |
|---|---|
| Type usable करण्यासाठी static state तयार | प्रत्येक नवीन object च्या state साठी |
| साधारण एकदा प्रति defining loader | प्रत्येक सफल new object creation साठी |
| Static fields initializers आणि blocks | Heap defaults → superclass chain → instance initializers → constructor |
| Class metadata संबंधित; static fields class-level | Object state heap वर |
| `<clinit>` | `<init>` |

## 1.4 Aliasing, null आणि Garbage Collection

```java
class Counter {
    int value;
}
class Demo {
    public static void main(String[] args) {
        Counter a = new Counter();
        Counter b = a; // नवीन object नाही; reference copy
        b.value = 25;
        System.out.println(a.value); // 25
        a = null;
        System.out.println(b.value); // 25
        b = null; // इतर reachable reference नसेल तर GC साठी पात्र
    }
}
```

```text
Before:  a ----+
               +----> Counter(value=25)
         b ----+

a=null:  a --> null
         b ---------> Counter(value=25)

b=null:  a --> null     Counter(value=25)
         b --> null     (unreachable असल्यास GC eligible)
```

GC eligible म्हणजे लगेच memory release होईल असे नाही. `System.gc()` हा विनंतीसारखा आहे, हमी नाही. GC reachability पाहतो; फक्त reference count नाही. त्यामुळे unreachable cycle देखील collect होऊ शकते.

### GC internals: Reachability

GC roots म्हणजे JVM ज्या सुरुवातीच्या live references पासून object graph trace करू शकते (उदा. live thread stack slots, class-level references, JNI roots). Root पासून पोहोचता येणारा object reachable. Unreachable झाल्यावर collection साठी पात्र. `a=null` फक्त एक reference काढते; दुसरे aliases किंवा object graph references असू शकतात. `a = new Counter()` जुन्या object चा alias काढू शकतो पण नवीन object साठी स्वतंत्र heap allocation होते.

| परिस्थिती | GC साठी पात्र? |
|---|---|
| Method local object return होतो | Caller reachable reference असल्यास नाही |
| Method frame संपतो, इतर reachable reference नाही | हो |
| A → B → A cycle; कोणताही root त्यांच्यापर्यंत पोहोचत नाही | हो |
| Static field object कडे reference ठेवतो आणि class reachable आहे | साधारण नाही |

Stack frame method पूर्ण झाल्यावर logical pop होते; object lifetime त्यापेक्षा स्वतंत्र. StackOverflowError म्हणजे अनेक/deep frames साठी stack क्षमता संपली; heap OutOfMemoryError म्हणजे allocation साठी heap memory उपलब्ध न होणे (OOME इतर memory areas मुळेही होऊ शकतो).

## 1.5 Java pass-by-value

Java मध्ये method ला नेहमी value ची copy दिली जाते. Object साठी ही value म्हणजे reference ची copy.

```java
class Box { int n = 1; }
class Demo {
    static void change(Box b) {
        b.n = 9;       // दोन्ही references ज्या object कडे आहेत, तो बदलतो
        b = new Box(); // local reference बदलतो; caller चा reference बदलत नाही
        b.n = 100;
    }
    public static void main(String[] args) {
        Box x = new Box();
        change(x);
        System.out.println(x.n); // 9
    }
}
```

### Additional object creation interview traps

**Q1A. Static block आणि constructor दोन्ही एकदाच चालतात का?** नाही; class initialize होताना static block एकदा; प्रत्येक normal construction साठी योग्य constructor chain.

**Q1B. `Student.class` आणि `new Student[10]` Student चे objects तयार करतात का?** नाही. पहिला class mirror access आहे. दुसरा heap वर एक array allocate करतो; त्याचे 10 slots null references असतात.

**Q1C. Class loading आणि initialization एकच आहेत का?** नाही. Loading class definition तयार करते, linking execution साठी तयार करते, initialization static values/blocks execute करते.

**Q1D. Class initialization thread-safe आहे का?** JVM class initialization protocol synchronized असतो; पण त्या class चे नंतरचे mutable static operations आपोआप thread-safe होत नाहीत.

**Q1E. Parent constructor चालला म्हणजे parent object तयार झाला का?** नाही. एक Child object heap मध्ये allocate होतो; त्याच्यामध्ये parent class च्या fields चा भाग initialize होतो.

## Interview Q&A — Object creation

**Q1. `new` न लिहिता object मिळवू शकतो का?**

हो. Reflection: `Type.class.getDeclaredConstructor().newInstance()`; योग्य clone support असताना `clone()`; deserialization; factory method. Factory object तयार करू शकते किंवा आधीचा object परत देऊ शकते; तिच्या implementation मध्ये `new` असू शकतो. Reflection constructor invoke करते; cloning मुख्यतः field copy करते. Serialization करताना trust/security boundaries पाळाव्यात.

**Q2. Empty class valid आहे का?**

हो, `class Empty {}` valid आहे. Constructor लिहिला नसेल तर compiler default constructor देतो, आवश्यक superclass constructor उपलब्ध असावा. Marker interface आणि रिकामी class यांच्यात फरक आहे: marker class हा औपचारिक Java language feature नाही.

**Q3. Class मध्ये फक्त static members असू शकतात का?**

हो. Utility class उदा. `Math`. अशा design मध्ये per-object state नसते; ते OOP language मध्ये वैध आहे, पण object-centric modeling नसते.

**Q4. Reference ला null केल्याने object delete होतो का?**

नाही. इतर GC roots पासून reachable references असल्यास object जिवंत राहतो. Unreachable झाल्यावरही collection ची वेळ निश्चित नाही.

**Q5. `a = b` म्हणजे deep copy का?**

नाही. Reference value copy होते, object नाही.

---

# 2. Constructors आणि Initialization

Constructor चा उपयोग नवीन object ची initial valid state तयार करण्यासाठी होतो. Class सारखे नाव असते आणि return type नसतो; `void` देखील नाही. Constructor हा method नाही, आणि inherited होत नाही.

## 2.0 Constructor, Static Block आणि Instance Block यांचा उद्देश

```java
class Build {
    static int sharedTotal;
    private int id;

    static { sharedTotal = 0; } // Class-level configuration
    { sharedTotal++; }          // प्रत्येक instance initialization (अयशस्वी constructor सुद्धा count होऊ शकतो)

    Build(int id) {             // Object-specific input आणि invariant
        if (id < 1) throw new IllegalArgumentException("id");
        this.id = id;
    }
}
```

| Static block | Instance initializer block | Constructor |
|---|---|---|
| Class initialization मध्ये चालतो | प्रत्येक instance initialization मध्ये, textual order | Constructor chain प्रवासानंतर body |
| static state/configuration | Common per-instance initialization | Parameters validate/assign, invariant |
| parameters नाहीत | parameters नाहीत | parameters घेऊ शकतो |
| `static { ... }` | `{ ... }` | class नाव; return type नाही |

Instance block मधील counter हे created-and-successfully-returned objects चे अचूक मापन नाही; constructor नंतर fail झाला तरी count वाढू शकतो; concurrency साठी AtomicInteger सारखी व्यवस्था आवश्यक. सामान्यतः स्पष्ट constructor/factory अधिक readable. Static block मध्ये JDBC native library setup किंवा legacy driver registration असू शकते; Java 6 पासून JDBC 4 drivers service-provider discovery ने load होऊ शकतात. `System.loadLibrary("name")` logical library name स्वीकारते; absolute path साठी `System.load(path)`.

**Constructor rules:** Ordinary class constructors access modifiers public, protected, private किंवा package access ने घोषित होऊ शकतात; static, final, abstract, synchronized/native अशा modifiers ना परवानगी नाही. Constructor नाव class नावासारखे. `void Student()` हा ordinary method, constructor नाही. Generic constructors शक्य आहेत. Enum/record constructorsना विशेष नियम आहेत.

```java
class Check {
    void Check() { System.out.println("method"); }
    public static void main(String[] args) {
        Check x = new Check(); // compiler generated constructor; print नाही
        x.Check();            // method
    }
}
```

Compiler-generated default constructor चा access सामान्य class च्या access प्रमाणे; no-arg आणि implicit `super()` (Object साठी exception; inner classesना enclosing instance संबंधित नियम). Developer ने एक तरी constructor declare केला असेल तर compiler आणखी default constructor देत नाही.

## 2.1 Default, no-arg आणि parameterized constructors

```java
class Employee {
    private final int id;
    private final String name;

    Employee() {                // explicitly declared no-arg constructor
        this(0, "Unknown");     // एका ठिकाणी initialization logic
    }

    Employee(int id, String name) {
        if (id < 0) throw new IllegalArgumentException("Invalid id");
        this.id = id;
        this.name = name;
    }
}
```

| Constructor | अर्थ |
|---|---|
| Compiler-generated default | कोणताही constructor घोषित केला नसेल तेव्हाच compiler देतो |
| Explicit no-arg | Developer स्वतः parameter नसलेला constructor लिहितो |
| Parameterized | बाहेरून values देऊन object तयार करतो |
| Copy-style constructor | `Employee(Employee other)` असा स्वतः लिहिलेला constructor; Java मध्ये विशेष built-in copy constructor नाही |

## 2.2 Initialization order

```java
class Parent {
    static { System.out.println("Parent static"); }
    { System.out.println("Parent instance"); }
    Parent() { System.out.println("Parent constructor"); }
}

class Child extends Parent {
    static { System.out.println("Child static"); }
    { System.out.println("Child instance"); }
    Child() { System.out.println("Child constructor"); }
}
class Demo {
    public static void main(String[] args) {
        new Child();
        new Child();
    }
}
```

```text
पहिला object                दुसरा object
Parent static
Child static
Parent instance             Parent instance
Parent constructor          Parent constructor
Child instance              Child instance
Child constructor           Child constructor
```

Static initialization साधारणतः प्रत्येक class-loader द्वारे class initialize होताना एकदा होते; instance field initializers आणि blocks त्या class च्या constructor body पूर्वी textual order ने चालतात. `this(...)` chain मध्ये त्या class चे instance initializers पुन्हा पुन्हा चालत नाहीत.

## 2.2A Static Control Flow: declaration order आणि illegal forward reference

Static control flow हा **class loading** नव्हे, class initialization वेळी चालतो. Preparation वेळी static fields साठी default values मिळतात. त्यानंतर static initializers आणि static blocks source file मधील लिखित क्रमाने execute होतात.

```java
class Flow {
    static int first = 10;

    static {
        // System.out.println(second); // illegal forward reference
        System.out.println(readSecond()); // indirect read: 0
        System.out.println("block 1");
    }

    static int second = 20;

    static {
        System.out.println("block 2: " + second); // 20
    }

    static int readSecond() { return second; }

    public static void main(String[] args) {
        System.out.println("main: " + first + "," + second);
    }
}
```

**Output:** 0 → block 1 → block 2: 20 → main: 10,20.

```text
PREPARATION:  first=0, second=0
        |
INITIALIZATION
        +--> first=10
        +--> block 1: readSecond() returns 0
        +--> second=20
        +--> block 2: reads 20
        |
MAIN RUNS: first=10, second=20
```

PDF मध्ये याला **RIWO (Read Indirectly, Write Only)** म्हणतात. हा JVM memory state चा औपचारिक technical term नाही; पुढे declare केलेल्या fields साठी Java मधील illegal forward reference rule लक्षात ठेवण्याची संज्ञा आहे. Field initializer/static block मध्ये later field चा simple name वापरून read केल्यास error; योग्य assignment target म्हणून लिहिणे, qualified access आणि method मधून indirect read वेगळ्या cases आहेत.

```java
class Forward {
    static {
        later = 5; // simple-name assignment target: legal
        System.out.println(Forward.later); // qualified read: legal, 5
        // System.out.println(later); // simple-name direct read: compile error
    }
    static int later = 20; // subsequent explicit initializer value बदलतो
}
```

Instance initializers मध्येही analogous forward-reference restriction आहे. Method bodies वर ही simple-name initializer restriction तशी लागू होत नाही. Early reads चे default values मिळणे म्हणजे logic योग्यच असे नाही.

## 2.2B Parent → Child static flow: main च्या आधी काय?

```java
class Base {
    static int x = 10;
    static { System.out.println("Base static " + x); }
}
class Derived extends Base {
    static int y = 20;
    static { System.out.println("Derived static " + y); }
    public static void main(String[] args) {
        System.out.println("Derived main");
    }
}
```

**Output:** Base static 10 → Derived static 20 → Derived main.

Child class चा direct active use झाल्यास parent initialize होतो. केवळ parent initialize केल्यामुळे सर्व children initialize होत नाहीत. Parent, child, static methods आणि static fields यांची loading/linking timing JVM निवडू शकते; static initialization चा observable order language नियम पाळतो.

| Interview case | Explanation |
|---|---|
| static block मध्ये अनेक statements | textual order ने run |
| अनेक static blocks | top-to-bottom, variable initializers मध्ये interleave |
| `Parent.class` | parent initialize होणे आवश्यक नाही |
| `Class.forName("Parent")` | class initialized (default overload) |
| main शिवाय print? | historical Java launchers मध्ये static initializer tricks होते. Java 7–21 मध्ये standard standalone launch साठी entry-point main आवश्यक. एखाद्या दुसऱ्या program ने class initialize केली तर त्या class चा स्वतःचा main नसलाही static code चालतो; Java 25 मध्ये eligible instance main शक्य. |
| `System.out.println()` शिवाय output? | `System.err.println("message")`, `System.out.print(...)`, `printf(...)` किंवा writer/logger. stderr वेगळा output stream. |

## 2.2C Instance Control Flow: defaults → parent → child

```java
class Parent {
    int x = 10;
    {
        System.out.println("P block y=" + readY()); // y अजून 0
    }
    int y = 20;
    int readY() { return y; }
    Parent() { System.out.println("P constructor: " + y); }
}
class Child extends Parent {
    int a = 100;
    {
        System.out.println("C block b=" + readB()); // b अजून 0
    }
    int b = 200;
    int readB() { return b; }
    Child() { System.out.println("C constructor: " + b); }
}
class Demo {
    public static void main(String[] args) {
        new Child();
    }
}
```

**Output:** P block y=0 → P constructor: 20 → C block b=0 → C constructor: 200.

```text
Heap: ONE Child object, fields x=0,y=0,a=0,b=0
                         |
Object() returns         v
Parent x=10 -> P block reads y=0 -> y=20 -> Parent constructor
                         |
Child a=100 -> C block reads b=0 -> b=200 -> Child constructor
                         |
                 Same Child reference returned
```

Parent आणि Child स्वतंत्र objects नाहीत. Parent constructor मधील `this` हाच actual Child object reference आहे. Parent part चे fields आधी initialize होतात (Java 25 flexible constructors मधील विशेष early initialization rules पुढील version अध्यायात).

### Textual order चा output प्रश्न

```java
class Sequence {
    static String mark(String s) {
        System.out.println(s);
        return s;
    }
    Sequence() { value = mark("constructor"); }
    { value = mark("block"); } // assignment to later field
    String value = mark("field");
    public static void main(String[] args) { new Sequence(); }
}
```

**Output:** block → field → constructor. Constructor source मध्ये आधी लिहिला आहे तरी त्याचा body शेवटी चालतो.

## 2.3 this() vs super()

```java
class Base {
    Base(int value) {
        System.out.println("Base: " + value);
    }
}
class Child extends Base {
    Child() {
        this(10);
        System.out.println("Child no-arg");
    }
    Child(int n) {
        super(n);
        System.out.println("Child int");
    }
}
```

```text
new Child()
    |
    +--> Child() --this(10)--> Child(int)
                                   |
                                   +--super(10)--> Base(int)
                                                     |
                                                     v
                                                   Object()
Return order: Base(int) -> Child(int) -> Child()
```

Java 8/17/21 मध्ये explicit `this(...)` किंवा `super(...)` constructor च्या सुरुवातीला असणे आवश्यक. Java 25 मध्ये flexible constructor bodies final feature आहे; instance under construction वापरण्यावर निर्बंध ठेवून validation/calculation आधी करता येतात. तरी एकाच constructor मध्ये दोन्ही explicit invocations वापरता येत नाहीत.

## 2.4 Constructor chaining, recursive invocation आणि checked exceptions

```java
class Chain {
    Chain(double n) { System.out.println("double"); }
    Chain(int n) { this(10.5); System.out.println("int"); }
    Chain() { this(10); System.out.println("no-arg"); }
    public static void main(String[] args) { new Chain(); }
}
```

Output: double → int → no-arg. Delegating constructor चे remaining statements inner target constructor return झाल्यावर चालतात. `this()` chain एका class चे initializers एकदाच execute करते.

```java
// Invalid: recursive constructor invocation (compile error)
// class Loop {
//     Loop() { this(1); }
//     Loop(int n) { this(); }
// }
```

Recursive method call मात्र वैध आहे; base case असल्यास normal return, नसल्यास अनेक calls मुळे StackOverflowError येऊ शकतो. Direct `f()->f()` आणि indirect `f()->g()->f()` दोन्ही recursion. Constructor invocation cycles compile time ला reject होतात. `new Loop()` constructor मध्ये independent new object recursive होऊ शकतो; तो explicit this() chain पेक्षा वेगळा आहे.

```java
class Base {
    Base() throws java.io.IOException {}
}
class Derived extends Base {
    Derived() throws java.io.IOException { super(); }
}
```

Child ला implicit default constructor generate झाला आणि superclass no-arg constructor checked exception throw करत असेल तर ordinary class मध्ये compile error होऊ शकतो. Explicit constructor योग्य throws declare करतो. Parent unchecked exception declare करत असेल तर child ने throws देणे आवश्यक नाही. Constructor override नसल्यामुळे overriding checked-exception rule आणि constructor chaining मधील exception propagation वेगळे आहेत.

**Q6A. Constructor body मध्ये `super(); this();` दोन्ही किंवा normal method मध्ये `this();`?** Invalid. Constructor invocation specific syntax आहे. Normal instance method मध्ये `this.field`, `super.method()` वैध आहेत.

**Q6B. `void Employee()` हा constructor आहे?** नाही. Return type असल्यामुळे ordinary method. अन्य constructor नसल्यास compiler default constructor देतो.

**Q6C. Parent private constructors असतील तर class final नसतानाही inheritance थांबू शकते?** Unrelated subclass ला accessible constructor नसल्यामुळे compile error; nestmate access आणि reflection constraints यांमुळे final class चा पूर्ण समानार्थी नियम नाही.

## Interview Q&A — Constructors

**Q6. Constructor override होतो का?**  
नाही. Constructor inherited होत नाही. पण overload होऊ शकतो. `super(...)` superclass constructor ला invoke करतो.

**Q7. Abstract class ला constructor असतो का?**  
हो. Child object तयार होताना superclass च्या भागाची state initialize करण्यासाठी तो चालतो; abstract class चा स्वतंत्र object तयार करता येत नाही.

**Q8. Static constructor का नाही?**  
Constructor instance initialize करतो. Class-level setup साठी static fields किंवा static initializer block आहे.

**Q9. सर्व constructors private केले तर?**  
Unrelated बाहेरील code थेट object तयार करू शकत नाही. Class स्वतः factory method देऊ शकते; enclosing/nested code ला private access असू शकतो. Singleton साठी private constructor एक उपाय आहे, परंतु एकटाच पूर्ण guarantee नाही.

**Q10. जर parent कडे फक्त parameterized constructor असेल?**  
Child मध्ये explicit योग्य `super(args)` किंवा त्यापर्यंत पोहोचणारी `this(...)` chain लागते. अन्यथा implicit `super()` शोधताना compile error.

**Q11. Too many constructors चा design problem?**  
Parameter order लक्षात राहत नाही; विशेषतः सारख्या type चे arguments उलट होतात. Duplicate validation वाढते. Central constructor, named static factories किंवा Builder वापरा.

**Q12. Constructor मधून overridable method call का टाळायचा?**

```java
class Parent {
    Parent() { print(); } // धोकादायक: dynamic dispatch
    void print() {}
}
class Child extends Parent {
    private String name = "Nikhil";
    @Override void print() {
        System.out.println(name);
    }
}
```

`new Child()` केल्यावर `null` print होते; child initializer अजून चाललेला नसतो. Invariant बिघडू शकतो. Constructor मध्ये private/final helper किंवा सुरक्षित initialization वापरा.

---

# 3. Encapsulation आणि Immutability

## 3.0 Data Hiding आणि Tightly Encapsulated Class

Data hiding म्हणजे internal fields बाहेरील code पासून direct access होऊ न देणे. `private` हा language-level access control आहे; database encryption, authentication किंवा cryptographic security यांची जागा तो घेत नाही. `Account.balance` private असेल तर caller arbitrary assignment करू शकत नाही, पण सार्वजनिक methodsची validation/authorization आवश्यक असू शकते.

```java
class Account {
    private long balance;
    public long getBalance() { return balance; }
}
class WeakParent { int x = 10; } // non-private instance field
class Child extends WeakParent {
    private int y = 20;
}
```

मूळ PDF ची **tightly encapsulated class** ही interview definition: संपूर्ण class hierarchy चे data fields private ठेवलेले असावेत. वर Account या definition नुसार tightly encapsulated; Child चा स्वतःचा field private आहे पण inherited non-private field असल्यामुळे ती पूर्णपणे tightly encapsulated नाही. Getter/setter आहेत का आणि सार्वजनिक आहेत का यावर ही narrow definition अवलंबून नाही. तथापि actual encapsulation साठी private fields पुरेसे नाहीत; mutable reference leakage आणि invalid setter रोखणे आवश्यक आहे.

| Data hiding | Abstraction | Encapsulation |
|---|---|---|
| Direct access बंद | आवश्यक service/contract दाखवणे | State + behavior + rules एकाच boundary मध्ये |
| `private int balance` | withdraw(amount) | withdrawal validation आणि balance management |
| Access control | Complexity कमी | Maintainability आणि invariant |

Encapsulation = data hiding + abstraction हे mnemonic आहे, पण सोपी equality/औपचारिक definition नाही. अतिरिक्त methods लिहावे लागू शकतात; JVM JIT simple getters inline करू शकतो, त्यामुळे encapsulation ने code नेहमी slow होतो असा दावा योग्य नाही.

## 3.1 Encapsulation म्हणजे फक्त private fields नाहीत

Data आणि त्याची rules एका object मध्ये ठेवणे म्हणजे encapsulation. बाहेरच्या code ने object च्या internal representation वर थेट अवलंबून राहू नये. चुकीच्या operations ना रोखणे महत्त्वाचे.

```text
    Client code
         |
         | deposit(500), withdraw(200)
         v
+----------------------------------+
|          BankAccount             |
|  public methods (controlled API) |
|                 |                |
|          Validation rules        |
|                 v                |
|      private balanceInPaise      |
+----------------------------------+
      थेट balance = -100 बंद
```

```java
class BankAccount {
    private long balanceInPaise;

    public void deposit(long amount) {
        if (amount <= 0) throw new IllegalArgumentException("Positive amount required");
        balanceInPaise = Math.addExact(balanceInPaise, amount);
    }

    public void withdraw(long amount) {
        if (amount <= 0 || amount > balanceInPaise) {
            throw new IllegalArgumentException("Invalid withdrawal");
        }
        balanceInPaise -= amount;
    }

    public long getBalanceInPaise() {
        return balanceInPaise;
    }
}
```

`setBalance(long value)` दिल्यास कुठूनही balance बदलता येईल. Behavior-oriented methods मुळे domain rules सांभाळता येतात. उदाहरण single-threaded आहे; concurrent banking production system ला अतिरिक्त transaction आणि synchronization आवश्यक असते.

## 3.2 Getter/Setter vs direct public field

| Public field | Controlled methods |
|---|---|
| कोणीतरी थेट invalid value देऊ शकतो | Validation, authorization किंवा invariant लागू करता येतात |
| Internal representation caller ला माहित | Internal बदलांचा परिणाम कमी |
| सर्व access उघडा | फक्त आवश्यक operations उघडता येतात |

प्रत्येक field ला getter/setter देणे ही अनिवार्य OOP rule नाही.

## 3.3 Mutable आणि Immutable objects

Immutable object तयार झाल्यावर observable state बदलत नाही. `String` हे प्रचलित उदाहरण.

```java
import java.util.List;

final class ReleaseConfig {
    private final String project;
    private final List<String> stages;

    ReleaseConfig(String project, List<String> stages) {
        this.project = java.util.Objects.requireNonNull(project);
        this.stages = List.copyOf(stages); // Java 10+: defensive snapshot
    }

    String getProject() { return project; }
    List<String> getStages() { return stages; }
}
```

Immutable बनवताना:
- Mutable fields private आणि आवश्यक तेथे final ठेवा.
- State बदलणारे methods टाळा.
- Mutable input/output चे defensive copies करा; collection मधील elements mutable असतील तर deep immutability वेगळी तपासा.
- Subclass state/behavior नियम मोडू नये म्हणून final class किंवा नियंत्रित inheritance.

**Q13. private field + public setter = पूर्ण encapsulation?**  
नेहमी नाही. `setAge(-5)` चालत असेल तर invalid state रोखलेली नाही. Domain-specific setter/operation वापरा.

**Q14. Public final field नेहमी safe का नाही?**  
`public final List<String> names` मधील reference बदलता येत नाही, पण list mutable असेल तर elements बदलू शकतात. Final reference आणि immutable object वेगळे.

**Q15. Getter मधून mutable list थेट return केल्यास?**  
Caller internal list बदलू शकतो; encapsulation तुटते. Immutable snapshot, defensive copy किंवा नियंत्रित operation द्या.

**Q16. Encapsulation vs abstraction?**

| Encapsulation | Abstraction |
|---|---|
| Internal state सुरक्षित/नियंत्रित ठेवते | अनावश्यक implementation complexity लपवते |
| Object ची rules टिकवते | Caller ला काय करायचे ते API मधून देते |
| `private balance` + withdraw validation | `PaymentGateway.pay()` मधून विविध gateway implementations |

---

# 4. Inheritance

Inheritance म्हणजे एका type ची दुसऱ्या type सोबत IS-A relationship. Child class superclass चे accessible/inheritable members वापरते, आणि behavior customize करू शकते. Java class एकच direct superclass extend करू शकते.

```text
             Object
                |
             Vehicle
            /       \
          Car        Bike
           |
       ElectricCar

Car IS-A Vehicle
ElectricCar IS-A Car
Car HAS-A Engine (हा वेगळा relationship)
```

```java
class Vehicle {
    protected String brand;
    Vehicle(String brand) { this.brand = brand; }
    public void start() { System.out.println(brand + " started"); }
}
class Car extends Vehicle {
    Car(String brand) { super(brand); }
    void openBoot() { System.out.println("Boot opened"); }
}
```

## 4.1 Inheritance types

| प्रकार | Java support | उदाहरण |
|---|---|---|
| Single | हो | Car extends Vehicle |
| Multilevel | हो | ElectricCar extends Car extends Vehicle |
| Hierarchical | हो | Car आणि Bike extend Vehicle |
| Multiple class inheritance | नाही | class C extends A, B वैध नाही |
| Multiple interface inheritance | हो | class C implements A, B |

Private members superclass object state चा भाग असू शकतात, पण ते subclass ला inherited member म्हणून थेट accessible नाहीत. Constructors inherited होत नाहीत.

### Direct/indirect inheritance, cyclic inheritance आणि Object hierarchy

एखादी ordinary class explicit extends देत नसेल तर ती Object ची direct subclass. `Child extends Parent` असल्यास Child अप्रत्यक्षपणे Object subtype. Throwable हा exception/error types चा base class: Throwable → Exception → RuntimeException आणि Throwable → Error. JVM type hierarchy मध्ये cycles अनुमत नाहीत.

```java
// class A extends A {} // compile error: cyclic inheritance
// class A extends B {}
// class B extends A {} // compile error: cyclic inheritance
```

Child reference वापरून accessible inherited आणि child-specific members call करता येतात; Parent reference ला child-specific members compile-time type मध्ये दिसत नाहीत. Parent actual object Child reference ला assign करता येत नाही. `implements` interface संबंध दर्शवतो; interface अनेक interfaces extends करू शकते.

| IS-A | HAS-A |
|---|---|
| Type substitution, inheritance | Part/object reference आणि delegation |
| Car extends Vehicle | Car has Engine |
| Superclass contract आवश्यक | Independent behavior reuse |
| Java single direct superclass | अनेक dependencies/fields शक्य |

Inheritance मुळे code reuse मिळते; पण inheritance contract बदलल्यास child वर प्रभाव पडू शकतो. HAS-A dependency हेदेखील coupling निर्माण करू शकते, त्यामुळे interfaces/constructor injection उपयुक्त.

## 4.2 Upcasting आणि downcasting

```java
class Animal {
    void speak() { System.out.println("Animal"); }
}
class Dog extends Animal {
    @Override void speak() { System.out.println("Dog"); }
    void fetch() { System.out.println("Fetch"); }
}
class Demo {
    public static void main(String[] args) {
        Animal animal = new Dog(); // Upcast: automatic
        animal.speak();            // Dog
        // animal.fetch();         // Compile error: Animal API मध्ये नाही
        if (animal instanceof Dog dog) { // Java 16+
            dog.fetch();
        }
    }
}
```

```text
Reference type Animal:  कोणते members उपलब्ध? (compile-time)
Actual object Dog:      override झालेल्या instance method ची कोणती body? (runtime)
```

`Dog d = (Dog) new Animal();` compile होऊ शकते पण runtime ला ClassCastException. `null instanceof Dog` false.

**Q17. Java multiple class inheritance का देत नाही?**  
Multiple superclass state, constructors आणि conflicting inherited behavior यांचे resolution गुंतागुंतीचे होऊ शकते. Java चा class model single superclass ठेवतो, अनेक interfaces स्वीकारतो. Interface default method conflicts साठी स्पष्ट rules आहेत.

**Q18. Child चे private field parent कडून access होईल का?**  
सामान्य inheritance ने नाही. Access control आणि type relationship स्वतंत्र आहेत.

**Q19. Inheritance ने reuse मिळेल म्हणून सगळीकडे extends करावे?**  
नाही. IS-A contract योग्य आहे का तपासा. फक्त reuse साठी inheritance केल्यास parent changes child ला तोडू शकतात. HAS-A संबंध अधिक योग्य असेल तर composition/delegation वापरा.

---

## 4.3 Object Type Casting: compile-time आणि runtime चे स्वतंत्र checks

`Target variable = (CastType) source;` मध्ये compiler दोन गोष्टी तपासतो: source declared type आणि cast type मधील narrowing/widening conversion वैध आहे का, आणि cast expression चा type Target ला assign करता येतो का. Runtime narrowing cast चा actual object declared CastType शी compatible आहे का तपासतो. Interface/arrays/sealed types आणि generics मध्ये अतिरिक्त rules आहेत; unrelated final classes ची cast compile time ला नाकारली जाते.

```java
class Vehicle {}
class Car extends Vehicle {}
class Bike extends Vehicle {}
class Demo {
    public static void main(String[] args) {
        Vehicle v = new Car();       // widening
        Car c = (Car) v;             // valid both compile/runtime
        // Bike b = (Bike) v;        // compile OK; runtime ClassCastException
        // Bike b = (Bike) c;        // compile error: unrelated classes
        Object obj = new Car();
        // Car wrong = (Vehicle) obj;// compile error: Vehicle result cannot assign to Car
        System.out.println(c == v); // true: cast makes NO second object
    }
}
```

```text
Vehicle reference ----+
                      +---> ONE Car object in heap
Car reference --------+

Cast changes compile-time type of expression,
NOT actual object type or heap allocation.
```

| Expression (v = new Car()) | Compile | Runtime |
|---|---|---|
| `Vehicle v = new Car()` | OK | Car object |
| `Car c = (Car)v` | OK | same Car reference |
| `Bike b = (Bike)v` | OK | ClassCastException |
| `Bike b = (Bike)new Car()` | Error | not run |
| `Car c = (Car)null` | OK | null, no ClassCastException |

Cast नंतर instance overridden methods actual Car वर dispatch; field आणि static methods cast expression च्या declared type वर resolve होतात.

```java
class A {
    int x = 777;
    static void info() { System.out.println("A static"); }
    void run() { System.out.println("A run"); }
}
class B extends A {
    int x = 888;
    static void info() { System.out.println("B static"); }
    @Override void run() { System.out.println("B run"); }
}
class C extends B {
    int x = 999;
    static void info() { System.out.println("C static"); }
    @Override void run() { System.out.println("C run"); }
}
class Demo {
    public static void main(String[] args) {
        C c = new C();
        c.run(); ((B)c).run(); ((A)c).run(); // C run, C run, C run
        c.info(); ((B)c).info(); ((A)c).info(); // C static, B static, A static
        System.out.println(c.x + " " + ((B)c).x + " " + ((A)c).x); // 999 888 777
    }
}
```

### `ArrayList<String> list` vs `List<String> list`

```java
java.util.ArrayList<String> concrete = new java.util.ArrayList<>();
java.util.List<String> abstraction = new java.util.ArrayList<>();
concrete.ensureCapacity(100); // ArrayList-specific API
// abstraction.ensureCapacity(100); // List contract मध्ये नाही
abstraction = new java.util.LinkedList<>(); // implementation बदलता येते
```

दोन्ही new ArrayList expressions वेगळे objects बनवतात. List reference वापरल्यामुळे ArrayList implementation चा runtime behavior बदलत नाही. API ने interface अपेक्षित असल्यास अधिक flexible; concrete-specific feature आवश्यक असल्यास concrete type योग्य. Raw types ऐवजी generics वापरा.

# 5. Polymorphism — Overloading, Overriding आणि Dynamic Dispatch

एकाच नावाचा operation वेगवेगळ्या input किंवा object type प्रमाणे वेगळे work करू शकतो. Java interview मध्ये compile-time polymorphism म्हणजे overloading आणि runtime polymorphism म्हणजे instance-method overriding असे सामान्यपणे म्हणतात.

## 5.0 Method Signature: compiler कोणती माहिती वापरतो?

`public int sum(int a, long b) throws IOException` या method ची साधी signature म्हणजे `sum(int,long)` (generic methods साठी type parameters adaptation/subsignature नियम लागू). Return type, access modifier, throws, parameter variable names signature नाहीत. JVM method descriptor मध्ये return type असतो, पण source-language method overloading नियम वेगळे आहेत.

```text
public int sum(int a, long b) throws IOException
           |   |      |
           +---+------+-- Java source method signature = sum(int,long)

public, int return, throws IOException -> signature चा भाग नाही
```

```java
class Signature {
    int sum(int a, long b) { return a; }
    // long sum(int x, long y) { return y; } // duplicate signature
    long sum(long a, int b) { return a; } // distinct parameter order
}
```

Generics erasure trap: `void f(List<String>)` आणि `void f(List<Integer>)` same class मध्ये overload करता येत नाहीत; type erasure नंतर name clash. `int...` चे formal parameter type `int[]` आहे, म्हणून त्याच method name ची `int[]` signature वेगळी overload नाही.

## 5.1 Method overloading

```java
class Calculator {
    int add(int a, int b) { return a + b; }
    double add(double a, double b) { return a + b; }
    int add(int a, int b, int c) { return a + b + c; }
}
```

Method name समान, parameter types/count/order वेगळे. Return type, parameter names किंवा throws clause बदलूनच overload करता येत नाही.

### Overload resolution: tricky logic

```text
Compiler arguments चे declared types पाहतो
        |
        v
Applicable overloads
  1. strict invocation (उदा. widening primitive/reference)
  2. loose invocation (boxing / unboxing)
  3. variable arity (varargs)
        |
        v
Most specific method (नसल्यास ambiguity)
```

```java
class Demo {
    static void call(long x) { System.out.println("long"); }
    static void call(Integer x) { System.out.println("Integer"); }
    static void call(int... x) { System.out.println("varargs"); }
    public static void main(String[] args) {
        call(10); // long
    }
}
```

Widening आधी applicable आहे; boxing आणि varargs पर्यंत compiler जात नाही.

```java
void show(String x) {}
void show(Integer x) {}
// show(null); // compile error: unrelated reference overloads, ambiguous
```

`show(Object)` आणि `show(String)` असतील तर `show(null)` ने String overload निवडला जातो.

### Automatic Promotion in overloading: सहा classic cases

```text
byte -> short -> int -> long -> float -> double
                  ^
                  |
                 char
boolean: numeric widening नाही
```

Conversion widening चा अर्थ larger-compatible type कडे जाणे; long ते float किंवा int ते float मध्ये precision हरवू शकते. Compiler सामान्य narrowing (double ते int) आपोआप method invocation मध्ये करत नाही.

| Available overloads | Call | Result / reasoning |
|---|---|---|
| f(int), f(float) | f('a') | int: char widen |
| f(int), f(float) | f(10L) | float: long → float |
| f(int), f(float) | f(10.5) | Compile error: double → float/int narrowing |
| f(String), f(Object) | f(null) | String अधिक specific |
| f(String), f(StringBuffer) | f(null) | ambiguous unrelated reference types |
| f(int,float), f(float,int) | f(10,10) | दोन्ही एका argument साठी widening; ambiguous |
| f(int,float), f(float,int) | f(10.5f,10.5f) | no applicable method |
| f(int), f(int...) | f(10) | fixed arity int |
| f(int), f(int...) | f(), f(10,20) | varargs |
| f(Animal), f(Dog) | Animal a = new Dog(); f(a) | Animal declared type |

Java compiler method overload निवडताना phases आणि most-specific rule वापरतो; फक्त "next numeric type शोधणे" ही अपूर्ण कल्पना आहे.

```java
class Demo {
    static void f(int i) { System.out.println("int"); }
    static void f(float i) { System.out.println("float"); }
    static void g(int i) { System.out.println("fixed"); }
    static void g(int... i) { System.out.println("vararg"); }
    public static void main(String[] args) {
        f('a');
        f(10L);
        g(); g(10,20); g(10);
    }
}
```

**Output:** int → float → vararg → vararg → fixed.

## 5.2 Method overriding

```java
class Notification {
    public void send() { System.out.println("Generic"); }
}
class Email extends Notification {
    @Override
    public void send() { System.out.println("Email"); }
}
class Sms extends Notification {
    @Override
    public void send() { System.out.println("SMS"); }
}
class Demo {
    public static void main(String[] args) {
        Notification n = new Email();
        n.send(); // Email
        n = new Sms();
        n.send(); // SMS
    }
}
```

```text
Notification reference
         |
         +----> Email object --> Email.send()
         |
         +----> Sms object ----> Sms.send()

Compile time: send() ही signature वैध का?
Runtime: कोणत्या actual object ची implementation?
```

### Overriding rules

| नियम | उदाहरण |
|---|---|
| Same signature किंवा valid subsignature | `void send()` |
| Return type same किंवा covariant reference type | Animal -> Dog |
| Visibility कमी करता येत नाही | protected -> public ठीक; public -> private नाही |
| Checked exceptions broaden करता येत नाहीत | IOException -> FileNotFoundException ठीक; Exception नाही |
| final instance method override नाही | `final void validate()` |
| private method inherited नाही | child मधील same signature स्वतंत्र method |
| static method overriding नाही | class methods hide होतात |
| `@Override` recommended | चुकीची signature compiler पकडतो |

## 5.3 Covariant return type

```java
class Animal {}
class Dog extends Animal {}
class Factory {
    Animal create() { return new Animal(); }
}
class DogFactory extends Factory {
    @Override Dog create() { return new Dog(); }
}
```

Child method अधिक specific reference type return करते, त्यामुळे parent caller चा contract टिकतो. Primitive return types साठी असा covariance rule नाही.

## 5.4 Static hiding आणि field hiding

```java
class Parent {
    String label = "Parent field";
    static void info() { System.out.println("Parent static"); }
    void run() { System.out.println("Parent run"); }
}
class Child extends Parent {
    String label = "Child field";
    static void info() { System.out.println("Child static"); }
    @Override void run() { System.out.println("Child run"); }
}
class Demo {
    public static void main(String[] args) {
        Parent p = new Child();
        System.out.println(p.label); // Parent field
        p.info();                   // Parent static (class name preferred)
        p.run();                    // Child run
    }
}
```

Instance fields dynamically dispatch होत नाहीत. Static methods reference च्या compile-time type प्रमाणे resolve होतात. Static ला class नावाने call करणे स्पष्ट आहे: `Parent.info()`.

## 5.5 Overload + Override एकत्र: सर्वात महत्त्वाचा trap

```java
class Parent {
    void work(Object x) { System.out.println("Parent Object"); }
}
class Child extends Parent {
    @Override void work(Object x) { System.out.println("Child Object"); }
    void work(String x) { System.out.println("Child String"); }
}
class Demo {
    public static void main(String[] args) {
        Parent p = new Child();
        p.work("Java"); // Child Object
        Child c = new Child();
        c.work("Java"); // Child String
    }
}
```

पहिल्यांदा overload compiler निवडतो. Parent declared type मध्ये `work(String)` नाही. मग निवडलेल्या `work(Object)` ची overriding body runtime ला मिळते.

## 5.6 Overriding special cases: varargs, native, checked/unchecked

```java
class Parent {
    void process(int... values) { System.out.println("P varargs"); }
}
class Child extends Parent {
    void process(int value) { System.out.println("C int"); } // overload
}
class RealOverride extends Parent {
    @Override void process(int... values) { System.out.println("R varargs"); }
}
class ArrayOverride extends Parent {
    @Override void process(int[] values) { System.out.println("R array"); }
}
class Demo {
    public static void main(String[] args) {
        Parent p = new Child();
        p.process(10); // P varargs
        new Child().process(10); // C int
        Parent r = new RealOverride();
        r.process(10); // R varargs
        Parent a = new ArrayOverride();
        a.process(10); // R array
    }
}
```

**महत्त्वाची दुरुस्ती:** PDF मध्ये vararg चा vararg नेच override होतो असे लिहिले आहे. `int[]` formal parameter नेही `int...` override करता येतो; both have same signature. `int` ने मात्र overload होतो. Varargs invocation availability reference type/declared method वर आधारित आहे.

```java
class Parent {
    public void work() {}
}
abstract class Mid extends Parent {
    @Override public abstract void work(); // concrete -> abstract legal
}
class FinalChild extends Mid {
    @Override public final void work() {}  // abstract -> concrete final
}
```

Parent non-final instance method child मध्ये final करू शकतो (पुढील overriding थांबते). Native method ला normal Java body override करू शकते; method modifiers synchronized, native, strictfp स्वतः overriding signature नाहीत. Synchronized contract/thread-safety preserve करणे developer ची जबाबदारी; parent synchronized असल्यामुळे child override automatic synchronized होत नाही. Java 17 पासून strictfp redundant आहे. Static ↔ instance एकाच overriding-equivalent signature ने बदलणे compile error (accessible/inherited methods). 

### Checked vs unchecked exception rules

```text
Throwable
  +-- Error (unchecked; usually not recoverable by normal application logic)
  +-- Exception
        +-- RuntimeException (unchecked)
        +-- IOException (checked)
              +-- FileNotFoundException (checked)
```

Checked exceptions compiler ला handle/declare करणे आवश्यक; unchecked exceptionsना ही requirement नाही. Override परवानगीचा contract: parent caller ला अनपेक्षित broader checked exception हाताळावी लागू नये.

| Parent declares | Child declares | Result |
|---|---|---|
| IOException | FileNotFoundException | Valid narrower |
| IOException | IOException | Valid same |
| IOException | none | Valid |
| IOException | Exception | Invalid broader |
| none | IOException | Invalid checked |
| none | IllegalArgumentException | Valid unchecked |

## 5.7 Overloading vs Overriding vs Method Hiding

| Property | Overloading | Overriding | Hiding |
|---|---|---|---|
| Name | same | same | same |
| Signature | different parameters | same/subsignature | same/subsignature |
| Related classes | not needed | inheritance needed | inheritance needed |
| Resolution | compile-time overload | compile-time signature; runtime overriding body | compile-time type |
| Method type | static/instance/private/final possible | non-static inheritable, non-final methods | static inheritable non-final |
| Return | independent if signatures distinct | compatible/covariant | compatible return rules |
| Access | independent overload | cannot reduce visibility | cannot reduce visibility |
| Checked throws | independent | cannot broaden inherited contract | similar restrictions apply |

**Practice:** Parent `public void work(int n) throws IOException`. Child मध्ये independently विचार केल्यास `public void work(int n)` valid override; `private void work() throws Exception` valid overload; `public native void work(int n);` valid declaration override; `public static void work(double n)` valid overload; `public static void work(int n)` invalid static/instance conflict; `abstract static void work(float n)` invalid modifiers. 



## Interview Q&A — Polymorphism

**Q20. Return type बदलून method overload?** नाही. Parameter list वेगळी लागते.

**Q21. Static आणि private methods overload होतात?** हो, signatures वेगळ्या असतील तर. पण static methods hide होतात आणि private methods override होत नाहीत.

**Q22. मुख्य कारण private method override का नाही?** तो inherited/accessible overriding candidate नसतो. Child मध्ये same नावाचा method independent असतो.

**Q23. static method override का नाही?** Static method class-level binding ने resolve होतो, object dispatch ने नाही.

**Q24. `main` overload किंवा override?** Traditional `public static void main(String[] args)` overload करता येतो; equivalent static method hide होतो, override नाही. Java 25 मधील instance main वेगळा version-aware विषय आहे (अध्याय 13).

**Q25. Overload फक्त concrete class मध्येच होतो?** नाही. Inherited methods देखील overload set मध्ये असू शकतात.

**Q26. Parent method public, child protected?** Compile error: visibility कमी होते.

**Q27. Overridden method Exception throw करू शकतो का?** Parent ने broader/same checked exception परवानगी दिली असेल तरच. Unchecked exceptions साठी हा restriction लागू नाही.

**Q28. `final` method overload होऊ शकतो?** हो; final overriding/hiding रोखतो, वेगळ्या signature चा overload नाही.

---

# 6. Abstraction — Abstract Class आणि Interface

Abstraction म्हणजे caller ला फक्त आवश्यक operations चा contract देणे. ATM मध्ये withdraw/deposit/balance inquiry या सुविधा दिसतात; त्यामागील account lookup, validation, authorization, transaction processing आणि persistence हे UI ला स्वतंत्रपणे माहित असण्याची गरज नाही. Abstraction मुळे implementation बदलूनही stable API टिकू शकतो, usability, modularity, testability आणि maintainability सुधारते. तो स्वतः access security किंवा encryption ची गॅरंटी नाही. Caller ला प्रत्यक्ष operation कसे होते याची प्रत्येक detail माहित असणे गरजेचे नाही.

```text
           DeploymentService
                   |
            deploy(artifact)
                   |
          ArtifactDeployer interface
                /        \
     KubernetesDeployer   LocalDeployer
     (API calls, pods)     (local scripts)

Caller ला फक्त deploy() माहित; implementation बदलली तरी contract समान.
```

## 6.1 Abstract class

जेव्हा संबंधित classes मध्ये common state, validation किंवा behavior आहे आणि काही operations subclass ने implement करायच्या आहेत, तेव्हा abstract class उपयोगी.

```java
abstract class Report {
    private final String title;

    protected Report(String title) {
        this.title = title;
    }
    public final void generate() {
        System.out.println("Title: " + title);
        render(); // common setup + specialized behavior
    }
    protected abstract void render(); // child ला specific implementation
}

class PdfReport extends Report {
    PdfReport(String title) { super(title); }
    @Override
    protected void render() { System.out.println("Rendering PDF"); }
}
```

- `new Report(...)` valid नाही.
- Abstract class मध्ये abstract methods असणे अनिवार्य नाही.
- Concrete child ने सर्व inherited abstract operations implement करणे आवश्यक; नाहीतर child पण abstract असावा.
- Abstract class normal methods, fields, static members, constructors आणि final methods ठेवू शकते.
- Abstract method स्वतः final/private/static नसतो, कारण त्याला instance implementation आवश्यक आहे.

## 6.2 Interface म्हणजे contract

```java
interface PaymentGateway {
    void pay(long amountInPaise);  // implicitly public abstract
}

class UpiGateway implements PaymentGateway {
    @Override
    public void pay(long amountInPaise) {
        System.out.println("UPI payment: " + amountInPaise);
    }
}
class CardGateway implements PaymentGateway {
    @Override
    public void pay(long amountInPaise) {
        System.out.println("Card payment: " + amountInPaise);
    }
}
class Checkout {
    private final PaymentGateway gateway;

    Checkout(PaymentGateway gateway) {
        this.gateway = gateway; // dependency injection
    }
    public void checkout(long amount) {
        gateway.pay(amount);
    }
}
```

## 6.3 Abstract class vs Interface

| Feature | Abstract class | Interface |
|---|---|---|
| Constructor | हो | नाही |
| Per-object instance fields | हो | नाही |
| Fields | अनेक access levels | implicit public static final |
| Concrete behavior | सामान्य method | default/static; private helper |
| Abstract methods | हो; नसले तरी वैध | हो; नसले तरी वैध |
| Multiple inheritance | एकच superclass | अनेक interfaces |
| Use case | Common state + core algorithm | स्वतंत्र implementations साठी contract |
| Keyword | extends | implements (class); extends (interface) |

Abstract class आणि interface एकत्रही वापरता येतात: abstract base class interface implement करून common implementation देऊ शकते.

**Q29. Interface असूनही abstract class का आवश्यक?**  
Interface contract आणि shared default behavior देतो; abstract class constructor, instance fields, protected helpers आणि common invariant देऊ शकते. संबंधित implementations ना common state लागल्यास abstract class उपयुक्त.

**Q30. Abstract class मध्ये एकही abstract method नसल्यास?**  
वैध. Type थेट instantiate होऊ नये आणि subclass च्या माध्यमातून वापरावा म्हणून abstract घोषित करू शकतो.

**Q31. Interface मध्ये instance variables का नाहीत?**  
Java language interface fieldsना public static final करते. प्रत्येक implementing object ची independent state class मध्ये असते. Interface मधील constant mutable object reference असेल तर त्या object ची internal state बदलण्याची शक्यता असते.

## 6.4 Interface evolution आणि diamond problem

Java 8 पासून default आणि static interface methods. Java 9 पासून private interface methods (instance किंवा static helpers).

```java
interface A {
    default void log() { System.out.println("A"); }
}
interface B {
    default void log() { System.out.println("B"); }
}
class C implements A, B {
    @Override
    public void log() {
        A.super.log(); // A ची implementation स्पष्टपणे निवडली
        B.super.log(); // B सुद्धा वापरता येते
    }
}
```

```text
            A.log()                  B.log()
                \                      /
                 \                    /
                  +------- C --------+
                         |
                 C ला override करून
                 conflict resolve करावा लागतो
```

Default resolution:
1. Inherited concrete class method सामान्यतः interface default वर प्राधान्य घेतो.
2. More-specific interface चा default less-specific interface च्या default वर प्राधान्य घेतो.
3. Unrelated conflicting defaults असल्यास class ने override करणे आवश्यक. Abstract superclass declarations सारख्या special cases मध्ये explicit implementation लागू शकते.

```java
interface Base {
    default void work() { System.out.println("Base"); }
}
interface Advanced extends Base {
    @Override default void work() { System.out.println("Advanced"); }
}
class Worker implements Base, Advanced {}
// new Worker().work() -> Advanced
```

**Q32. Java 8 मध्ये default methods का आले?**  
Existing interface मध्ये नवीन behavior जोडताना प्रत्येक existing implementation ला लगेच तो implement करणे आवश्यक पडू नये. पण conflicting default methods निर्माण झाल्यास compatibility समस्याही शक्य आहेत.

**Q33. Static interface methods कशासाठी?**  
Contract संबंधित utility/factory त्या interface मध्येच ठेवता येतात. `PaymentGateway.someStaticMethod()` अशा interface नावाने call; implementing class ला ते inherited होत नाहीत.

**Q34. Private interface methods कशासाठी?**  
Java 9 पासून default किंवा static methods मधील duplicate internal logic share करण्यासाठी. Private methods बाहेरून access किंवा override करता येत नाहीत.

**Q35. दोन interfaces मध्ये एकच abstract signature असेल तर?**  
Compatible signatures/return types असल्यास एका implementation ने दोन्ही contracts पूर्ण होतात. Incompatible return types किंवा default conflict असल्यास नियमांनुसार error/override लागतो.

---

# 7. Marker, Functional Interfaces, Lambda

## 7.1 Marker interface

कोणताही method नसलेली interface काही API/runtime ला object कशा प्रकारचा आहे हे सांगण्यासाठी वापरता येते.

| उदाहरण | अर्थ |
|---|---|
| `Serializable` | Java built-in serialization साठी type marker; पूर्ण object graph ची serializability वेगळी तपासली जाते |
| `Cloneable` | Object.clone() ला field-wise copy करण्याची परवानगी देणारा marker; स्वतः clone method declare करत नाही |
| Custom `Auditable` | Application-specific marker; framework ने तो ओळखला पाहिजे |

Marker interface स्वतः कोणतीही automatic business logic execute करत नाही.

## 7.2 Functional interface

एकच logical abstract instance method असलेली, non-sealed interface. Object च्या public instance methods शी signature जुळणारे abstract declarations SAM count मध्ये धरले जात नाहीत. Compatible inherited declarations एकच logical method ठरू शकतात.

```java
@FunctionalInterface
interface Task {
    void execute(); // SAM: Single Abstract Method

    default void describe() {
        System.out.println("Task");
        helper();
    }

    static Task empty() {
        return () -> {};
    }

    private void helper() {  // Java 9+
        System.out.println("Helper");
    }
}
class Demo {
    public static void main(String[] args) {
        Task task = () -> System.out.println("Build project");
        task.describe();
        task.execute();
    }
}
```

| Interface | Abstract method | वापर |
|---|---|---|
| Runnable | run() | argument/return नसलेले task |
| Supplier<T> | get() | value तयार करणे |
| Consumer<T> | accept(T) | value consume करणे |
| Function<T,R> | apply(T) | input ते output |
| Predicate<T> | test(T) | true/false condition |
| Comparator<T> | compare(T,T) | ordering |

```java
import java.util.function.Predicate;
class Demo {
    public static void main(String[] args) {
        Predicate<Integer> isPositive = n -> n > 0;
        System.out.println(isPositive.test(-2)); // false
    }
}
```

## 7.3 Interface inheritance आणि SAM traps

```java
interface First { void run(); }
interface Second { void run(); }
@FunctionalInterface
interface Combined extends First, Second {
    boolean equals(Object other); // Object public method: SAM count मध्ये नाही
}
```

`Combined` functional आहे. पण `void stop()` अशी दुसरी independent abstract operation जोडली तर functional नाही.

**Q36. @FunctionalInterface annotation compulsory आहे का?**  
नाही. Compiler SAM नियम तपासू शकतो. Annotation developer चा intent दर्शवते आणि दुसरा incompatible abstract method जोडल्यास error देते.

**Q37. अनेक default, static, private methods असून functional राहू शकते?**  
हो. ते abstract SAM count मध्ये नाहीत.

**Q38. Functional interface दुसरी interface extend करू शकते?**  
हो, inheritance नंतर एकच logical abstract method राहिला पाहिजे. फक्त एकूण declarations मोजणे योग्य नाही.

**Q39. Marker interface functional interface आहे का?**  
नाही, marker मध्ये abstract function शून्य असते. Functional interface ला एक logical abstract operation आवश्यक.

**Q40. Interface methods नेहमी public असतात का?**  
Unspecified abstract/default/static declarations public असतात; Java 9 पासून explicit private helpers शक्य. Implemented public abstract operation चे implementation public असावे.

---

# 8. Access Modifiers आणि Java Keywords

## 8.1 Access matrix

| Member access | स्वतःची class/nest | Same package | Other package subclass | Other package non-subclass |
|---|---:|---:|---:|---:|
| public | हो | हो | हो* | हो* |
| protected | हो | हो | हो (qualified access नियम) | नाही |
| package-private (modifier नाही) | हो | हो | नाही | नाही |
| private | हो | नाही | नाही | नाही |

\* Named Java modules मध्ये package exports आणि readability यांचाही परिणाम होतो. Java nests (enclosing/nested classes) एकमेकांच्या private members ला access करू शकतात.

## 8.2 Protected across packages: tricky scenario

```java
// File: a/Parent.java
package a;
public class Parent {
    protected int value = 10;
}
```

```java
// File: b/Child.java
package b;
import a.Parent;
public class Child extends Parent {
    void test(Child c, Parent p) {
        System.out.println(value);    // valid: this.value
        System.out.println(c.value);  // valid: Child reference
        // System.out.println(p.value); // compile error
    }
}
```

```text
Package a                      Package b
+-----------+                  +-------------------------+
| Parent    |<--- extends -----| Child                   |
| protected |                  | this.value      OK      |
+-----------+                  | childRef.value  OK      |
                               | parentRef.value ERROR    |
                               +-------------------------+
```

Different package मध्ये subclass body मधून instance protected member access करताना qualifying reference type त्या subclass चा किंवा त्याचा subtype असावा. फक्त object actual Child आहे असे runtime ला असून पुरेसे नसते.

**Q41. Top-level class private किंवा protected का नसते?**  
Java top-level class declarations साठी public किंवा package access देते; member nested classes साठी private/protected शक्य आहेत. हे language rule आहे; private top-level class उपयुक्त नसल्याचे सार्वत्रिक कारण देण्याची गरज नाही.

**Q42. Multimodule project मध्ये no modifier असल्यास काय?**  
Package access लागू होतो. Maven/Gradle module आणि Java Platform Module System वेगळे concepts आहेत. Same package नाव असणेही named modules मधून cross-module package-private access मिळण्याची guarantee नाही. JPMS मध्ये public types साठी exports/readability लागू.

## 8.3 this आणि super

- `this` हे current object चा reference आहे.
- `super` हे वेगळे parent object नाही. त्याच object मधील superclass implementation/member access किंवा superclass constructor invocation साठी syntax आहे.
- `this(...)` आणि `super(...)` constructors साठी; `super.method()` normal instance behavior साठी.

```java
class Car {
    protected int speed = 100;
    void show() { System.out.println("Car"); }
}
class SportsCar extends Car {
    private int speed = 200;

    @Override
    void show() {
        super.show(); // parent implementation
        System.out.println(this.speed); // 200
        System.out.println(super.speed); // 100
    }
}
```

```text
एक SportsCar object
+------------------------+
| Car portion: speed=100 | <-- super.speed
| SportsCar: speed=200   | <-- this.speed
+------------------------+
```

**Q43. एकाच method मध्ये this आणि super दोन्ही वापरता येतात?** हो; वरील उदाहरण पहा.

**Q44. Static method मध्ये this/super का नाही?** Static context मध्ये current instance नसतो. Object reference स्वतंत्रपणे parameter ने दिला तर त्याचे accessible instance members वापरता येतात.

**Q45. super ने parent private member direct access होतो?** साधारण subclass मध्ये नाही. Parent accessible method देऊ शकतो; nested class private access ही वेगळी access rule आहे.

**Q46. Constructor मध्ये this() आणि super() दोन्ही?** एका constructor मध्ये दोन explicit constructor invocations नाहीत. `this(...)` chain च्या शेवटी दुसरा constructor `super(...)` invoke करू शकतो.

## 8.4 static, final, abstract

| Keyword | Class | Field | Method |
|---|---|---|---|
| static | Member nested class शक्य; top-level नाही | class-level field | class-level behavior |
| final | subclass तयार करता येत नाही | एकदाच assignment (reference चा object mutable असू शकतो) | overriding/hiding रोखतो |
| abstract | instantiate करता येत नाही | लागू नाही | body नसलेला contract |

```java
class Job {
    static int totalCreated;
    private final int id;

    Job(int id) {
        this.id = id;
        totalCreated++; // single-threaded illustration; atomic नाही
    }

    final int getId() { return id; }
}
```

### Static context मध्ये instance state direct का access होत नाही?

```java
class Access {
    int value = 10; // per object state
    static int total = 5; // per class shared state

    static void show() {
        // System.out.println(value); // compile error: current 'this' नाही
        Access a = new Access();
        System.out.println(a.value); // valid: explicit object
        System.out.println(total);
    }
    void display() {
        System.out.println(this.value); // current object
        System.out.println(Access.total); // shared class state
    }
}
```

Static method किंवा initializer class-level असतो: एकाच class चे किती objects असतील, कोणता current object निवडायचा हे निश्चित नसते. त्यामुळे non-static member साठी explicit object reference लागतो; public/private/protected access rules वेगळे लागू होतात. Instance context मधून accessible class fields आणि instance fields दोन्ही वापरता येतात.

**Q47. static method ला final करता येतो का?** हो. Subclass त्याच signature चा static method hide करू शकत नाही.

**Q48. final आणि abstract method एकत्र?** नाही. Abstract implementation आवश्यक सांगतो; final पुढे overriding बंद करतो.

**Q49. final, finally, finalize यांतील फरक?** final हा modifier; finally exception handling block; finalize() जुना Object hook आहे, deprecated for removal, resource cleanup साठी वापरू नका. Try-with-resources उचित.

---

# 9. Nested Classes आणि Anonymous Classes

```text
Outer class
  |
  +-- Static nested class  (Outer instance आवश्यक नाही)
  +-- Inner member class   (enclosing Outer instance शी जोडलेली)
  +-- Local class          (block/method मध्ये declare)
  +-- Anonymous class      (नाव नसलेली declaration + creation)
```

## 9.1 Static nested vs inner

```java
class Outer {
    private int number = 5;

    static class Nested {
        int calculate() { return 10; }
    }

    class Inner {
        int read() { return number; } // enclosing object state
    }
}
class Demo {
    public static void main(String[] args) {
        Outer.Nested a = new Outer.Nested();
        Outer o = new Outer();
        Outer.Inner b = o.new Inner();
        System.out.println(a.calculate()); // 10
        System.out.println(b.read());      // 5
    }
}
```

## 9.2 Local आणि anonymous class

```java
class Demo {
    public static void main(String[] args) {
        String project = "Pipeline"; // effectively final

        class LocalTask implements Runnable {
            public void run() { System.out.println(project); }
        }

        Runnable anonymousTask = new Runnable() {
            @Override public void run() {
                System.out.println("Anonymous: " + project);
            }
        };

        Runnable lambdaTask = () -> System.out.println(project);
        new LocalTask().run();
        anonymousTask.run();
        lambdaTask.run();
    }
}
```

Local variable capture साठी variable final किंवा effectively final असावा. Anonymous class मध्ये स्वतंत्र `this` त्या instance ला दर्शवतो; lambda मध्ये `this` enclosing context शी संबंधित असतो. Lambda ही anonymous class ची तंतोतंत replacement नाही; ती functional interface target करते.

**Q50. Anonymous class काय, कधी वापरावी?**  
नाव नसलेली class जी एका expression मध्ये instantiate होते. Small one-off customization साठी (abstract/normal class extend करणे किंवा interface implement करणे). SAM interface साठी साधी lambda बहुतेकवेळा अधिक स्पष्ट.

**Q51. Anonymous class ला constructor लिहिता येतो का?**  
Explicit named constructor नाही, कारण class चे नाव declaration मध्ये नाही. Instance initializer आणि superclass constructor arguments वापरता येतात.

**Q52. Static nested class Outer च्या private instance field ला access करू शकते?**  
हो, पण Outer object reference लागतो; implicit enclosing Outer instance नाही.

---

# 10. Object class — Equality, Hashing आणि Copying

सर्व class types (Object वगळता) थेट किंवा अप्रत्यक्ष `java.lang.Object` extend करतात. Object class चे काही महत्त्वाचे methods: equals, hashCode, toString, getClass, clone, wait, notify, notifyAll.

## 10.1 == vs equals

| `==` | `equals()` |
|---|---|
| Primitive values किंवा reference identity comparison | Object type च्या defined equality logic |
| दोन references त्याच object ला दर्शवतात का? | Logically समान आहेत का? |
| Override करता येत नाही | Override करता येतो |

```java
String a = new String("Java");
String b = new String("Java");
System.out.println(a == b);       // false
System.out.println(a.equals(b));  // true
```

## 10.2 equals/hashCode contract

```java
final class EmployeeId {
    private final int id;

    EmployeeId(int id) { this.id = id; }

    @Override
    public boolean equals(Object obj) {
        if (this == obj) return true;
        if (!(obj instanceof EmployeeId other)) return false;
        return id == other.id;
    }
    @Override
    public int hashCode() {
        return Integer.hashCode(id);
    }
    @Override
    public String toString() {
        return "EmployeeId[id=" + id + "]";
    }
}
```

Equality: reflexive, symmetric, transitive, consistent; non-null object चे equals(null) false. समान objects चा hashCode समान असावा; समान hashCode म्हणजे objects समान असे नाही. Equality मध्ये वापरलेली state न बदलल्यास hashCode सुसंगत राहावा.

```text
a.equals(b) == true   ----> a.hashCode() == b.hashCode()
a.hashCode() == b.hashCode() --X--> a.equals(b) == true
                                    (collision possible)
```

HashMap/HashSet मध्ये equality-related mutable key state बदलल्यास शोध fail होऊ शकतो; immutable keys सहसा उत्तम.

**Q53. equals override केला, hashCode नाही तर?**  
समान objects वेगवेगळे hashCode मिळवू शकतात; hash-based lookup/uniqueness contract तुटू शकतो.

**Q54. दोन unequal objects ना same hashCode शक्य?** हो, hash collision. Equality वेगळी तपासली जाते.

**Q55. equals मध्ये overload trap काय?** `boolean equals(Employee other)` हे `equals(Object)` override नाही; तो overload आहे. Interface/collection calls ने Object method वापरला जाऊ शकतो. योग्य signature आणि `@Override` वापरा.

## 10.3 Shallow vs Deep Copy

```text
Original Person ------> Address
Shallow Person -------> त्याच Address object कडे

Original Person ------> Address A
Deep Person ----------> Address B (स्वतंत्र copy)
```

```java
class Address {
    String city;
    Address(String city) { this.city = city; }
}
class Person {
    final Address address;
    Person(Address address) { this.address = address; }

    Person shallowCopy() {
        return new Person(address); // mutable child shared
    }
    Person deepCopy() {
        return new Person(new Address(address.city)); // स्वतंत्र child state
    }
}
```

Object.clone() सामान्यतः shallow field-wise copy करतो; Cloneable marker आणि accessible implementation आवश्यक. Complex graphs, cycles आणि ownership साठी explicit copy factories अधिक स्पष्ट असू शकतात.

**Q56. StringBuilder आणि String ची equals सारखी का नाही?** String logical text equality define करतो; StringBuilder Object identity-based equals ठेवतो. प्रत्येक class चा equals contract पहावा.

---

# 11. Object Relationships: Association, Aggregation, Composition, Dependency

OOP म्हणजे inheritance एवढेच नाही. Objects एकमेकांशी कसे जोडलेले आहेत, कोण कोणाचा owner आहे, कोण independent आहे यावर design ठरतो.

```text
Relationship Map

         Association (objects are related)
                   |
         +---------+----------+
         |                    |
   Aggregation           Composition
   weak whole-part       strong ownership

Dependency: uses temporarily / calls contract
Inheritance: IS-A
```

## 11.1 Association

दोन independent objects एकमेकांशी संबंध ठेवतात. उदाहरण: doctor आणि patient; developer आणि project.

```java
class Patient {}
class Doctor {
    void consult(Patient patient) {
        System.out.println("Consultation");
    }
}
```

हा code method parameter-level usage दाखवतो (UML मध्ये dependency सुद्धा मानला जाऊ शकतो). जर consultation संबंध दीर्घकाळ model मध्ये field/collection म्हणून ठेवला, तर association स्पष्ट होते.

```java
class Developer {}
class Project {
    private final java.util.List<Developer> members =
        new java.util.ArrayList<>();

    void assign(Developer developer) { members.add(developer); }
}
```

## 11.2 Aggregation ( HAS-A, independent lifetime )

```java
class Teacher {
    private final String name;
    Teacher(String name) { this.name = name; }
}
class School {
    private final java.util.List<Teacher> teachers;

    School(java.util.List<Teacher> teachers) {
        this.teachers = java.util.List.copyOf(teachers);
    }
}
```

Teacher बाहेरून तयार होतो; अनेक schools शी संबंधित असू शकतो. School बंद झाल्यावर Teacher चा independent existence टिकू शकतो.

## 11.3 Composition (strong ownership)

```java
class House {
    private final Room bedroom = new Room("Bedroom");
    private static final class Room {
        private final String name;
        Room(String name) { this.name = name; }
    }
    // Room reference बाहेर expose केलेला नाही
}
```

House स्वतः आपल्या internal Room parts तयार करतो आणि त्यांचे ownership नियंत्रित करतो. Composition हा design/lifecycle संबंध आहे; Java GC parent delete झाला की child त्याच क्षणी delete होतो अशी language guarantee देत नाही. Part कोठून तरी reachable असेल तर GC त्याला collect करणार नाही.

```text
UML memory guide
Developer ---------- Project       Association
School    <>-------- Teacher       Aggregation (hollow diamond)
House     <#>------- Room          Composition (filled diamond)
Car       --------|> Vehicle       Inheritance (triangle)
Service   - - - - -> Gateway       Dependency (dashed)
```

| Relationship | प्रकार | Ownership | Independent lifetime |
|---|---|---|---|
| Association | knows/related | आवश्यक नाही | हो |
| Aggregation | weak HAS-A | shared/grouping | हो |
| Composition | strong HAS-A | strong conceptual owner | whole शी lifecycle जोडलेला |
| Dependency | uses | नाही | हो |
| Inheritance | IS-A | whole-part नाही | लागू नाही |

**Q57. Aggregation शिवाय association शक्य?** हो. Aggregation association चा specialized whole-part प्रकार आहे.

**Q58. Association शिवाय aggregation शक्य?** नाही, aggregation मध्ये association हा मूलभूत संबंध आहे.

**Q59. Aggregation vs composition मध्ये Java keyword कोणता?** विशेष keyword नाही. Ownership, construction, sharing आणि lifecycle design वरून ओळखतात.

**Q60. Composition सर्वत्र का वापरू नये?** Independent/shared entities ना चुकीने एक owner शी बांधल्यास reusability, lifecycle आणि consistency समस्या निर्माण होतात. Teacher-school साठी aggregation अधिक योग्य; order-line-item साठी composition सहसा योग्य असू शकते.

**Q61. Composition over inheritance म्हणजे काय?** Behavior मिळवण्यासाठी जबरदस्ती inheritance करण्यापेक्षा योग्य ठिकाणी दुसरा object ठेवून delegation करणे. याचा अर्थ UML strong composition प्रत्येक dependency साठी लावणे नाही.

---

# 12. Cohesion, Coupling आणि SOLID Principles

## 12.1 Cohesion: class च्या आत किती संबंधित कामे आहेत?

```text
Low cohesion                   High cohesion
+-------------------+         +--------------+
| GodService        |         | AuthService  |
| login()           |         | login()      |
| calculateTax()    |         | logout()     |
| exportPdf()       |         | verifyToken()|
| sendMail()        |         +--------------+
+-------------------+
Unrelated responsibilities     One clear responsibility
```

High cohesion मध्ये class ची कामे एकमेकांशी संबंधित असतात. Change करणे, test करणे आणि समजणे सोपे.

## 12.2 Coupling: classes एकमेकांवर किती dependent आहेत?

```java
// Tight coupling: concrete dependency स्वतः तयार
class TightDeploymentService {
    private final KubernetesDeployer deployer = new KubernetesDeployer();
    void deploy() { deployer.deploy(); }
}
interface Deployer { void deploy(); }
class KubernetesDeployer implements Deployer {
    public void deploy() { System.out.println("Kubernetes"); }
}
```

```java
// Loose coupling: contract वर dependency
class DeploymentService {
    private final Deployer deployer;

    DeploymentService(Deployer deployer) {
        this.deployer = deployer;
    }

    void deploy() { deployer.deploy(); }
}
class MockDeployer implements Deployer {
    public void deploy() { System.out.println("Test deploy"); }
}
```

```text
Tight coupling                       Loose coupling
Service --> KubernetesDeployer       Service --> Deployer interface
                                                     ^        ^
                                                     |        |
                                               Kubernetes   Mock
Concrete बदलल्यावर बदल हवा            Implementation inject/replace
```

Spring Boot व Quarkus मधील dependency injection ने हाच concept automate करता येतो. येथे plain Java मध्ये constructor injection दाखवले आहे. Interface वापरला म्हणून coupling शून्य होत नाही; contract, data, timing आणि error behavior बद्दल dependency राहते.

Class-level static dependencies चा आणखी एक trap: `A.x = B.y`, `B.y = A.x` अशा cycle मध्ये class initialization chronology मुळे default values वाचले जाऊ शकतात. Component dependency फक्त field/reference संबंध नाही; class initialization order, static calls आणि shared mutable data यांमुळे hidden temporal coupling सुद्धा निर्माण होतो. Dependencies explicit करा आणि initialization side effects मर्यादित ठेवा.

**Q62. High cohesion असूनही tight coupling शक्य?**  
हो. PaymentService फक्त payment processing करते (focused), पण आत concrete bank client, DB client आणि SMS implementation स्वतः बनवते (tightly coupled). Cohesion अंतर्गत focus मोजतो, coupling बाह्य dependencies मोजते.

**Q63. Cohesion आणि coupling दोन्ही वाढू शकतात?**  
हो. God class वेगळ्या focused services मध्ये तोडल्यावर cohesion वाढू शकतो, पण त्यांच्या coordination मुळे number of dependencies वाढू शकतो. Dependency वाढली म्हणजे अनिवार्यपणे खराब design नाही; explicit, stable contracts महत्त्वाचे आहेत.

## 12.3 SOLID

| Principle | काय सांगतो? | Java/production उदाहरण |
|---|---|---|
| S — Single Responsibility | बदलण्याचे संबंधित कारण एकत्र ठेवा | Pipeline execution आणि PDF export वेगळे |
| O — Open/Closed | Stable behavior बदलण्याऐवजी योग्य extension point | नवीन Deployer implementation |
| L — Liskov Substitution | Subtype ने supertype चा contract मोडू नये | Deployer चा successful deploy contract सर्व implementations पाळतात |
| I — Interface Segregation | Caller ला नको असलेल्या methods वर depend करू नका | Reader व Writer interfaces वेगळे |
| D — Dependency Inversion | High-level policy व details abstraction वर depend करावेत | Checkout uses PaymentGateway, concrete API नाही |

### LSP trap

जर `Bird` मध्ये प्रत्येक bird साठी `fly()` अपेक्षित केले तर Penguin subclass मध्ये unsupported operation throw केल्यास client चा fly contract मोडू शकतो. योग्य design मध्ये `Bird` आणि `Flying` capability वेगळी model करा.

```java
abstract class Bird {}
interface Flying { void fly(); }

class Sparrow extends Bird implements Flying {
    public void fly() { System.out.println("Sparrow flies"); }
}
class Penguin extends Bird {}
```

### Production scenario: CI/CD Pipeline design

```text
PipelineService
     | uses
     v
+----------------+       +------------------+
| ArtifactStore  |       | QualityGate      |
+----------------+       +------------------+
      ^      ^                    ^
      |      |                    |
   JFrog   Local             ThresholdGate

     +------------------+
     | Deployer         |
     +------------------+
       ^             ^
       |             |
 Kubernetes       Local
```

```java
interface ArtifactStore {
    String getArtifact(String version);
}
interface QualityGate {
    boolean isPassed(String artifact);
}
interface ArtifactDeployer {
    void deploy(String artifact);
}

class PipelineService {
    private final ArtifactStore store;
    private final QualityGate gate;
    private final ArtifactDeployer deployer;

    PipelineService(ArtifactStore store, QualityGate gate,
                    ArtifactDeployer deployer) {
        this.store = java.util.Objects.requireNonNull(store);
        this.gate = java.util.Objects.requireNonNull(gate);
        this.deployer = java.util.Objects.requireNonNull(deployer);
    }

    public void release(String version) {
        String artifact = store.getArtifact(version);
        if (!gate.isPassed(artifact)) {
            throw new IllegalStateException("Quality gate failed");
        }
        deployer.deploy(artifact);
    }
}
```

हा application skeleton आहे: production मध्ये retries, authorization, idempotency, transactions/coordination, audit आणि observability स्वतंत्रपणे design करावीत. येथे OOP concepts स्पष्ट करण्यासाठी ते मुद्दाम साधे ठेवले आहेत.

---

# 13. Java Versions: OOP interview साठी महत्त्वाचे updates

| Java | OOP संबंधित बदल |
|---|---|
| Java 5 | Covariant returns, enums, generics |
| Java 8 | Lambda, method references, default/static interface methods |
| Java 9 | Private interface methods, JPMS |
| Java 10 | `var` local type inference; static typing कायम |
| Java 16 | Records, pattern matching for instanceof final |
| Java 17 | Sealed classes/interfaces final |
| Java 21 | Pattern matching for switch, record patterns final |
| Java 25 | Flexible constructor bodies आणि compact source files/instance main final |

## 13.1 Record (Java 16+)

```java
record Employee(int id, String name) {
    Employee {
        if (id < 0) throw new IllegalArgumentException("Invalid id");
    }
}
```

Compiler components साठी private final fields, accessors `id()`, `name()`, canonical constructor, equals/hashCode/toString provide करतो (override/customize rules लागू). Record implicitly final आहे. तो shallow immutable आहे; mutable component चा object आपोआप immutable होत नाही. Record दुसरी class extend करू शकत नाही, पण interfaces implement करू शकतो.

```java
record Report(java.util.List<String> lines) {
    Report {
        lines = java.util.List.copyOf(lines); // defensive snapshot
    }
}
```

## 13.2 Sealed types (Java 17+)

```java
sealed interface DeploymentResult permits Success, Failure {}
record Success(String message) implements DeploymentResult {}
record Failure(String error) implements DeploymentResult {}
```

Sealed type कोण direct subtype असू शकतो ते नियंत्रित करते. Permitted direct classes ने final, sealed किंवा non-sealed असावे (records implicitly final). Named module मध्ये permitted types same module; unnamed module मध्ये same package constraints लागू.

Java 21 मध्ये exhaustive switch सहज:

```java
class Printer {
    static String format(DeploymentResult result) {
        return switch (result) {
            case Success s -> "OK: " + s.message();
            case Failure f -> "ERROR: " + f.error();
        };
    }
}
```

## 13.3 Java 25: Constructor ची first-statement rule बदलली

Java 21 पर्यंत (preview सुविधांशिवाय traditional नियम) explicit `super(...)`/`this(...)` सुरुवातीला असणे आवश्यक. Java 25 मध्ये argument validation/calculation आधी करता येते, early construction context ची restriction पाळून. Methods वापरून incomplete instance expose करता येत नाही. काही नियमांनुसार current class च्या fieldsना early initialization करण्याची परवानगी आहे; Java 25 language guide पहा.

```java
// Java 25+
class Base {
    Base(int n) {}
}
class Child extends Base {
    Child(int n) {
        if (n < 0) throw new IllegalArgumentException("Invalid");
        super(n);
    }
}
```

## 13.4 Java 25: main interview answer

```java
// Traditional entry point (Java 8/17/21)
public class Demo {
    public static void main(String[] args) {
        System.out.println("Hello");
    }
}
```

```java
// Java 25+ compact source file
void main() {
    System.out.println("Hello");
}
```

Java 25 मध्ये eligible instance `main` methods सुद्धा program entry point होऊ शकतात; conventional static main चा hiding rule बदललेला नाही. म्हणून interview मध्ये प्रश्न कोणत्या Java version बद्दल आहे ते स्पष्ट करा.

**Q64. Record class immutable आहे असे कायम म्हणू शकतो का?** नाही, component references final आहेत. Mutable component ची contents बदलू शकतात.

**Q65. Record abstract किंवा extend करता येतो?** नाही, record implicitly final असून java.lang.Record extend करतो. Interfaces implement करू शकतो.

**Q66. Sealed class vs final class?** final सर्व subclasses रोखते. sealed permitted direct subtypes मर्यादित करते; open hierarchy पेक्षा control अधिक.

---

# 13A. Object Creation Patterns — Factory Method आणि Singleton

## Object मिळवण्याचे विविध मार्ग

| प्रकार | Example | Constructor? |
|---|---|---|
| new | `new Student()` | invoked |
| Reflection | `Student.class.getDeclaredConstructor().newInstance()` | invoked; access/exception handling लागू |
| clone | `original.clone()` (available supported method) | Object.clone सामान्यतः constructor call करत नाही |
| Static factory | `Runtime.getRuntime()` | existing object return करू शकतो; new ची हमी नाही |
| Deserialization | `ObjectInputStream.readObject()` | Serializable class constructors साधारण invoke होत नाहीत; first non-serializable superclass no-arg constructor invoke होतो; Externalizable rules वेगळे |

जुने `Class.newInstance()` deprecated (Java 9); त्याऐवजी Constructor.newInstance वापरा. Untrusted serialized bytes deserialize करणे security risk आहे; validated formats/filters आवश्यक.

## Static Factory Method

Method object मिळवण्याचा named API देतो. Constructor नेहमी new instance initialization मध्ये असतो; factory existing/cache object, subclass किंवा validation नुसार object return करू शकते. Factory method pattern (polymorphic creation) आणि static factory API यांत design distinction आहे.

```java
final class BuildConfig {
    private final String env;
    private BuildConfig(String env) { this.env = env; }
    public static BuildConfig production() { return new BuildConfig("prod"); }
    public static BuildConfig development() { return new BuildConfig("dev"); }
}
```

Factory names caller ला intent देतात. उदाहरणे: `Runtime.getRuntime()`, `java.text.DateFormat.getInstance()` (दोन्हीचा object reuse contract एकसारखा नाही). Factory ला नेहमी same concrete class return करणे बंधनकारक नाही.

## Singleton pattern: object identity, not just same hashCode

```text
Client A --> ConfigService.getInstance() --+
Client B --> ConfigService.getInstance() --+--> ONE shared instance
Client C --> ConfigService.getInstance() --+
```

```java
final class ConfigService {
    private static final ConfigService INSTANCE = new ConfigService();
    private ConfigService() {}
    public static ConfigService getInstance() { return INSTANCE; }
}
class Demo {
    public static void main(String[] args) {
        ConfigService a = ConfigService.getInstance();
        ConfigService b = ConfigService.getInstance();
        System.out.println(a == b); // true, direct identity
    }
}
```

Static initialization protocol सुरक्षित publication देतो; परंतु singleton च्या mutable fields किंवा methods ची concurrency safety स्वतंत्रपणे design करावी. Same hashCode ही same object ची guarantee नाही. Class loader scope वेगळा असल्यास singleton instances वेगवेगळे असू शकतात.

```java
final class LazyService {
    private LazyService() {}
    private static class Holder {
        static final LazyService INSTANCE = new LazyService();
    }
    static LazyService getInstance() { return Holder.INSTANCE; }
}
```

Initialization-on-demand holder pattern lazy आणि JVM class initialization मुळे thread-safe publication देते. मूळ PDF मधील simple `if (instance == null) instance = new ...` concurrent environment मध्ये दोन instances निर्माण करू शकतो. Enum singleton हा दुसरा पर्याय:

```java
enum AppConfig {
    INSTANCE;
    String profile() { return "prod"; }
}
```

Reflection, serialization, class loading आणि tests च्या boundaries लक्षात घ्याव्यात. Singleton global mutable state वाढवू शकतो आणि tests isolation कठीण करू शकतो; framework DI-scoped instance अनेकदा योग्य पर्याय.

## Multiton / सीमित instances

काही design मध्ये one object per key (tenant, environment) किंवा fixed pool आवश्यक. हाच multiton concept; random दोन objects परत करण्यापेक्षा स्पष्ट key-based selection, bounded storage, concurrency आणि lifecycle design आवश्यक. उदाहरण:

```java
final class Environment {
    private static final Environment PROD = new Environment("prod");
    private static final Environment DEV = new Environment("dev");
    private final String name;
    private Environment(String name) { this.name = name; }
    static Environment of(String name) {
        return switch (name) {
            case "prod" -> PROD;
            case "dev" -> DEV;
            default -> throw new IllegalArgumentException(name);
        };
    }
}
```

**Q67. Private constructor singleton बनवायला पुरेसा आहे?** नाही; controlled static factory, access/identity/serialization आणि thread-safety rules आवश्यक. Enum singleton मध्ये implicit constructor access नियम आणि enum instance mechanism असतो.

**Q68. Factory प्रत्येक call ला new object देते का?** आवश्यक नाही; cache, singleton किंवा subtype देऊ शकते.

**Q69. Singleton साठी hashCode समान म्हणजे proof?** नाही; `a == b` reference identity तपासते.

**Q70. Singleton class memory/performance हमखास सुधारते का?** नाही. Object sharing कमी allocations करू शकते; परंतु mutable contention, lifecycle आणि test coupling चा खर्च असू शकतो.



# 14. Experienced Developer Interview — Predict the output

प्रथम स्वतः उत्तर द्या. नंतर explanation पहा.

## P1. Object reference vs actual object
```java
class A {
    int n = 10;
    void show() { System.out.println("A"); }
}
class B extends A {
    int n = 20;
    @Override void show() { System.out.println("B"); }
}
class Demo {
    public static void main(String[] args) {
        A a = new B();
        System.out.println(a.n);
        a.show();
    }
}
```
**Output:** 10, B. Field access compile-time reference type; instance method override actual object type.

## P2. Null overload resolution
```java
class Demo {
    static void f(Object x) { System.out.println("Object"); }
    static void f(String x) { System.out.println("String"); }
    public static void main(String[] args) { f(null); }
}
```
**Output:** String. String अधिक specific applicable overload.

## P3. Ambiguous null
```java
class Demo {
    static void f(String x) {}
    static void f(Integer x) {}
    public static void main(String[] args) {
        // f(null);
    }
}
```
**Answer:** Comment काढल्यास compile error; String आणि Integer unrelated. `f((String)null)` ने स्पष्ट overload.

## P4. Private method
```java
class A {
    private void print() { System.out.println("A private"); }
    void run() { print(); }
}
class B extends A {
    void print() { System.out.println("B"); }
}
class Demo {
    public static void main(String[] args) {
        new B().run();
    }
}
```
**Output:** A private. A.print overridden नाही; B.print स्वतंत्र method.

## P5. Constructor dispatch
```java
class A {
    A() { show(); }
    void show() {}
}
class B extends A {
    int number = 42;
    @Override void show() { System.out.println(number); }
}
class Demo {
    public static void main(String[] args) {
        new B();
    }
}
```
**Output:** 0. Parent constructor दरम्यान B initializer अजून चाललेला नाही.

## P6. final reference
```java
final java.util.List<String> data = new java.util.ArrayList<>();
data.add("Java");
// data = new java.util.ArrayList<>();
```
**Answer:** add valid; reassignment compile error. final reference म्हणजे object immutable नाही.

## P7. Interface conflict
```java
interface A { default void test() {} }
interface B { default void test() {} }
// class C implements A, B {}
```
**Answer:** C declare केल्यावर compile error unless C overrides test() (किंवा context मध्ये eligible conflict-resolving inheritance असेल).

## P8. Static hiding
```java
class A { static void f() { System.out.println("A"); } }
class B extends A { static void f() { System.out.println("B"); } }
class Demo {
    public static void main(String[] args) {
        A x = new B();
        x.f();
    }
}
```
**Output:** A. Static method declared reference type वर resolve.

## P9. Signature चा trap
```java
class A { void f(int x) {} }
// class B extends A { @Override void f(Integer x) {} }
```
**Answer:** @Override मुळे compile error. int आणि Integer signatures वेगळ्या; annotation काढल्यास overload.

## P10. Constructor inherited नाही
```java
class A { A(int n) {} }
// class B extends A {}
```
**Answer:** B declare केल्यास implicit super() नसल्यामुळे compile error. `B() { super(1); }` लिहावे.

## P11. Pass-by-value
```java
class Box { int n = 1; }
class Demo {
    static void reset(Box b) { b = new Box(); b.n = 99; }
    public static void main(String[] args) {
        Box b = new Box();
        b.n = 5;
        reset(b);
        System.out.println(b.n);
    }
}
```
**Output:** 5. Method local reference बदलतो; caller चा reference नाही.

## P12. SAM trap
```java
@FunctionalInterface
interface Test {
    void run();
    boolean equals(Object other);
    default void log() {}
}
```
**Answer:** Valid. Object.equals declaration आणि default method SAM count मध्ये धरले जात नाहीत.

## P13. Covariant return
```java
class A { Number value() { return 1; } }
class B extends A { @Override Integer value() { return 2; } }
```
**Answer:** Valid. Integer is a subtype of Number; return is covariant.

## P14. Checked exception trap
```java
class A { void read() throws java.io.IOException {} }
// class B extends A { @Override void read() throws Exception {} }
```
**Answer:** Child ने broader checked exception declare केल्याने compile error. IOException subclass किंवा no checked exception ठीक.

## P15. Overloading meets dynamic dispatch
```java
class A {
    void call(Object o) { System.out.println("A Object"); }
}
class B extends A {
    @Override void call(Object o) { System.out.println("B Object"); }
    void call(String s) { System.out.println("B String"); }
}
class Demo {
    public static void main(String[] args) {
        A ref = new B();
        ref.call("Java");
        ((B) ref).call("Java");
    }
}
```
**Output:** B Object, B String. First choose overload compile-time, then override runtime.

---

# 15. Rapid Revision and Interview Checklist

```text
                           Java OOP
                              |
     +------------------------+------------------------+
     |                        |                        |
 Encapsulation            Abstraction            Inheritance
 Control state            Hide how               IS-A
 private + rules          contract               extends
     |                        |                        |
     +------------------------+------------------------+
                              |
                         Polymorphism
                  overload: compile-time signature
                  override: runtime instance method
                              |
                      Design principles
               high cohesion + appropriate loose coupling
```

| प्रश्न दिसला की | लगेच कोणता नियम आठवायचा? |
|---|---|
| `A a = new B()` | Reference type → member/overload; object type → override |
| `a.field`, `a.staticMethod()` | Compile-time type; no dynamic dispatch |
| `new` | Allocation, defaults, constructor chain, reference |
| Constructor | नाही inheritance/override, हो overload |
| `this` / `super` | Same object context; static मध्ये नाही |
| default methods conflict | Class precedence / most-specific / explicit override |
| interface fields | public static final; no instance fields |
| SAM | One logical abstract method; Object public signatures ignored |
| protected | Same package किंवा subclass qualified-reference rule |
| final field | Assignment restriction; immutability नाही |
| `equals` | Logic, equality contract आणि hashCode |
| null assignment | Reference update, object लगेच delete नाही |
| high cohesion | Class focused |
| loose coupling | Stable contract, replaceable dependencies |
| aggregation/composition | स्वतंत्र lifecycle vs strong ownership |
| Java 25 | Constructor prologue आणि instance main rules |

## स्वतः करून पाहण्यासारखे exercises

1. Student class with validated age आणि immutable id; invalid state तयार होऊ नये.
2. PaymentGateway चे UPI आणि Card implementations लिहा; Checkout मध्ये constructor injection.
3. दोन default interfaces चा conflict reproduce करा आणि explicit override ने resolve करा.
4. Parent/Child मध्ये static method, hidden field, overridden instance method वापरा; output आधी predict करा.
5. School/Teacher aggregation आणि Order/OrderItem composition implement करा; ownership explain करा.
6. Immutable PipelineConfig बनवा; list input बदलून object protected आहे का verify करा.
7. DeploymentResult sealed interface आणि two records बनवा; Java 21 switch ने error handling करा.
8. Parent class मध्ये overridable method constructor मधून call करून error दाखवा, आणि safe design करा.

## दोन्ही स्रोतांचा Coverage Checklist

| 2016 PDF मधील अजेंडा/मुख्य मुद्दा | या नोट्समधील भाग |
|---|---|
| Data hiding, abstraction, encapsulation, tightly encapsulated class | 3, 6 |
| IS-A, single/multiple, multilevel, cyclic inheritance | 4, 6.4 |
| HAS-A, composition, aggregation | 4, 11 |
| Method signature, automatic promotion, six overload cases | 5.0–5.1 |
| Override rules, covariant returns, native/synchronized/strictfp, checked/unchecked | 5.2–5.7 |
| Static hiding, varargs, field resolution, comparison | 5.4, 5.6–5.7 |
| ArrayList vs List declaration and casting checks | 4.3 |
| Static control flow, parent to child, RIWO, static block and legacy main question | 1.3, 2.2A–B, 13.4 |
| Instance control flow, parent to child, textual order | 2.2, 2.2C |
| Constructors, initializer block comparison, default prototype, recursive calls, throws | 2.0–2.4 |
| Object creation through reflection, factory, clone, serialization | 1, 10, 13A |
| Singleton, multiton, factory method | 13A |
| Coupling, cohesion | 12 |
| Casting identity; field/static/instance output comparisons | 4.3, 14 |
| Transcript's Object, interface, private/protected, SAM, this/super, relationship traps | 1–12 |
| Modern Java versions, output-based revision | 13–15 |

**मूळ पाठातील काही महत्त्वाच्या दुरुस्त्या:** Static blocks initialization मध्ये execute होतात, loading मध्ये अनिवार्यपणे नाहीत; varargs method ला array parameter override शक्य आहे; private fields स्वतः security boundary पेक्षा access control आहेत; GC composition च्या lifecycle ला तात्काळ deallocation ची हमी देत नाही; Java 25 मध्ये flexible constructor bodies आणि instance main rules आहेत. जुने syntax/legacy examples concept शिकण्यासाठी translate केले आहेत, परंतु modern Java मध्ये blindly वापरू नका.

## अधिकृत References

- Java Virtual Machine Specification, Runtime Data Areas: https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-2.html#jvms-2.5
- HotSpot Java 21 GC Guide, Class Metadata: https://docs.oracle.com/en/java/javase/21/gctuning/other-considerations.html
- Java Language Specification, Classes: https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html
- Java Language Specification, Interfaces: https://docs.oracle.com/javase/specs/jls/se26/html/jls-9.html
- Java Language Specification, Access Control: https://docs.oracle.com/javase/specs/jls/se21/html/jls-6.html#jls-6.6
- Java Language Specification, Execution / Initialization: https://docs.oracle.com/javase/specs/jls/se21/html/jls-12.html
- Java 25 Flexible Constructor Bodies: https://docs.oracle.com/en/java/javase/25/language/flexible-constructor-bodies.html
- Java 25 Compact Source Files and Instance main Methods: https://docs.oracle.com/en/java/javase/25/language/compact-source-files-instance-main-methods.html

**अभ्यासाची सूचना:** प्रत्येक code snippet स्वतंत्र example समजा. एकाच नावाचे classes विविध snippets मध्ये मुद्दाम पुन्हा वापरले आहेत. `// compile error` examples समजण्यासाठी आहेत. Java 25-specific snippets जुन्या Java compiler वर सामान्य mode मध्ये चालणार नाहीत. 35 स्वतंत्र executable code snippets Java 21 source launcher वर चालवून outputs तपासले आहेत; इतर snippets संकल्पना दाखवण्यासाठी किंवा मुद्दाम compile-error cases म्हणून आहेत. Java 25 उदाहरणे अधिकृत language guide वर आधारित आहेत, स्थानिक Java 25 runtime वर चालवलेली नाहीत. Illustrations PDF आवृत्तीत actual graphical diagrams म्हणून दिले आहेत.
