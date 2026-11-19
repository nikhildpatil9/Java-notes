```
┌──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                         JAVA ARRAYS - COMPLETE MEGA DIAGRAM                                               │
└──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘

Definition:
-----------
Array = Indexed Collection of Fixed Number of Homogeneous Data Elements

Advantages:
-----------
✔ Stores multiple values under one name
✔ Improves readability
✔ Fast random access using index

Disadvantages:
--------------
✘ Fixed Size
✘ Homogeneous data only
✘ Cannot grow dynamically
✘ Collections solve this limitation


═══════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════
1. ARRAY DECLARATION RULES
═══════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════

1-D Arrays
-----------
int[] a;      ✔ Recommended
int []a;      ✔ Valid
int a[];      ✔ Valid

int[5] a;     ✘ Compile Time Error
              Size cannot be specified during declaration


2-D Arrays (6 Ways)
-------------------
int[][] a;
int [][]a;
int a[][];
int[] []a;
int[] a[];
int []a[];


3-D Arrays (10 Ways)
--------------------
int[][][] a;
int [][][] a;
int a[][][];
int[] [][] a;
int[] a[][];
int[] []a[];
int[][] []a;
int[][] a[];
int []a[][];
int [][]a[];


Multiple Variables
------------------

int[] a,b;

a ───► 1-D Array
b ───► 1-D Array


int[] a[],b;

a ───► 2-D Array
b ───► 1-D Array


int[] a,[]b;   ✘ Invalid


═══════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════
2. ARRAY CREATION RULES
═══════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════

Every Array is an Object

int[] a = new int[5];

          Heap
            │
            ▼
     ┌────────────────┐
a ──►│ 0 │ 0 │ 0 │ 0 │ 0 │
     └────────────────┘


Rule 1:
--------
Size Mandatory

new int[5];     ✔
new int[];      ✘ array dimension missing


Rule 2:
--------
Zero Size Allowed

int[] a = new int[0];

a.length = 0


Rule 3:
--------
Negative Size Not Allowed

new int[-5];

Runtime Exception:
------------------
NegativeArraySizeException


Rule 4:
--------
Allowed Types For Size

byte   ✔
short  ✔
char   ✔
int    ✔

long   ✘
float  ✘
double ✘


Examples:
---------
new int['A'];     ✔ (65)

byte b = 10;
new int[b];       ✔

short s = 20;
new int[s];       ✔

new int[10L];     ✘

new int[10.5];    ✘


Rule 5:
--------
Maximum Array Size

Integer.MAX_VALUE

2147483647


new int[2147483647];   ✔ May throw OutOfMemoryError

new int[2147483648];   ✘ Compile Error


═══════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════
3. ARRAY DEFAULT VALUES
═══════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════

new int[3]

┌─────┬─────┬─────┐
│  0  │  0  │  0  │
└─────┴─────┴─────┘


new boolean[3]

┌─────────┬─────────┬─────────┐
│ false   │ false   │ false   │
└─────────┴─────────┴─────────┘


new String[3]

┌──────┬──────┬──────┐
│ null │ null │ null │
└──────┴──────┴──────┘


Default Values Table
--------------------

┌────────────┬─────────────────┐
│ Type       │ Default Value   │
├────────────┼─────────────────┤
│ byte       │ 0               │
│ short      │ 0               │
│ int        │ 0               │
│ long       │ 0               │
│ float      │ 0.0f            │
│ double     │ 0.0             │
│ boolean    │ false           │
│ char       │ '\u0000'        │
│ reference  │ null            │
└────────────┴─────────────────┘


═══════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════
4. ARRAY INDEX RULES
═══════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════

int[] a = new int[5];

Indexes:

       0    1    2    3    4
       │    │    │    │    │
       ▼    ▼    ▼    ▼    ▼
     ┌───────────────────────┐
     │    │    │    │    │    │
     └───────────────────────┘

Valid Range:
------------
0 to length-1


a[0] ✔
a[4] ✔

a[5] ✘
a[-1] ✘


Runtime Exception:
------------------
ArrayIndexOutOfBoundsException


═══════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════
5. MULTI-DIMENSIONAL ARRAYS
═══════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════

Java DOES NOT implement Matrix

Java Implements:

Array Of Arrays


int[][] a = new int[2][];

a[0] = new int[3];
a[1] = new int[2];


                 a
                 │
        ┌────────┴────────┐
        ▼                 ▼

    a[0]              a[1]

┌────┬────┬────┐    ┌────┬────┐
│    │    │    │    │    │    │
└────┴────┴────┘    └────┴────┘


Benefits:
---------
✔ Better Memory Utilization
✔ Jagged Arrays Supported


═══════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════
6. PARTIAL ARRAY CREATION RULES
═══════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════

int[][] a = new int[3][4];     ✔

int[][] a = new int[3][];      ✔

int[][] a = new int[][4];      ✘


Rule:
-----
From Left → Right dimensions must be specified.


Valid:
------
new int[3][4][5]
new int[3][4][]
new int[3][][]


Invalid:
--------
new int[][4][5]
new int[][4][]
new int[3][][5]


═══════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════
7. ARRAY INITIALIZATION SHORTCUT
═══════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════

Normal Way
----------

int[] a = new int[3];
a[0]=10;
a[1]=20;
a[2]=30;


Shortcut
--------

int[] a = {10,20,30};


Equivalent To
-------------

int[] a = new int[]{10,20,30};


Important Rule:
---------------

int[] a;

a = {10,20,30};    ✘

a = new int[]{10,20,30}; ✔


═══════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════
8. ANONYMOUS ARRAYS
═══════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════

Array Without Reference Variable


new int[]{10,20,30};


Mostly Used:
------------
Method Arguments


sum(new int[]{10,20,30});


═══════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════
9. ARRAY COVARIANCE
═══════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════

String IS-A Object


Object[] obj = new String[3];   ✔


obj[0] = "Durga";              ✔

obj[1] = new Integer(10);      ✘


Runtime Exception:
------------------
ArrayStoreException


═══════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════
10. LENGTH VARIABLE
═══════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════

int[] a = new int[5];


a.length


Facts:
------
✔ Variable
✔ Final
✔ Available Only For Arrays
✔ Returns Size
✘ Not Method


a.length      ✔
a.length()    ✘


═══════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════
11. INTERNAL JVM ARRAY CLASS NAMES
═══════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════

┌───────────────┬─────────────┐
│ Array Type    │ JVM Class   │
├───────────────┼─────────────┤
│ int[]         │ [I          │
│ int[][]       │ [[I         │
│ byte[]        │ [B          │
│ char[]        │ [C          │
│ double[]      │ [D          │
│ float[]       │ [F          │
│ long[]        │ [J          │
│ short[]       │ [S          │
│ boolean[]     │ [Z          │
└───────────────┴─────────────┘


═══════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════
12. ALL ARRAY EXCEPTIONS
═══════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════

┌───────────────────────────────────────┬────────────────────────────────────┐
│ Situation                             │ Exception                          │
├───────────────────────────────────────┼────────────────────────────────────┤
│ Negative Size                         │ NegativeArraySizeException         │
│ Invalid Index                         │ ArrayIndexOutOfBoundsException     │
│ Accessing Null Row                    │ NullPointerException              │
│ Wrong Object Stored                   │ ArrayStoreException               │
│ Huge Array Allocation                 │ OutOfMemoryError                  │
└───────────────────────────────────────┴────────────────────────────────────┘


═══════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════
ARRAY INTERVIEW GOLDEN RULES
═══════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════

1. Arrays are Objects.
2. Arrays are Fixed Size.
3. Arrays store Homogeneous Data.
4. Arrays support Random Access.
5. Array Size must be known during creation.
6. Every element gets Default Value.
7. Java Multi-D Arrays = Array Of Arrays.
8. Valid Index = 0 to length-1.
9. length is Final Variable.
10. Arrays support Covariance.
11. Jagged Arrays are supported.
12. Arrays are created using new.
13. Array size can be byte/short/char/int only.
14. Anonymous Arrays can be used for one-time operations.
15. Array initialization shortcut works only during declaration.
```
