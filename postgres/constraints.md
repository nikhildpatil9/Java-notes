````markdown
# PostgreSQL Constraints — Complete Mega Diagram

```text
====================================================================================================
                            POSTGRESQL CONSTRAINTS — ULTRA MEGA DIAGRAM
====================================================================================================

WHAT IS CONSTRAINT ?
────────────────────────────────────────────────────────────────────────────────────────────────────

Constraint = Rule applied on table/column
that controls what data is allowed in database.

MAIN PURPOSE
│
├── Data Validation
├── Data Integrity
├── Prevent Invalid Data
├── Maintain Relationships
├── Avoid Duplicate Data
├── Enforce Business Rules
└── Maintain Database Consistency

====================================================================================================
BIG PICTURE ARCHITECTURE
====================================================================================================

                    APPLICATION
                          │
                          │ INSERT / UPDATE
                          ▼
                 ┌─────────────────┐
                 │   POSTGRESQL    │
                 └─────────────────┘
                          │
        ┌─────────────────┼─────────────────┐
        ▼                 ▼                 ▼
  NOT NULL          UNIQUE CHECK      FK VALIDATION
        │                 │                 │
        └─────────────────┼─────────────────┘
                          ▼
                VALID DATA STORED

====================================================================================================
1. NOT NULL CONSTRAINT
====================================================================================================

PURPOSE
────────────────────────────────────────
Prevents NULL values.

SYNTAX
────────────────────────────────────────

CREATE TABLE users (
    name text NOT NULL
);

VISUALIZATION
────────────────────────────────────────

users
│
├── id
├── name NOT NULL
└── email

INSERTS
│
├── 'Nikhil'  → ✅ Allowed
└── NULL      → ❌ Blocked

ERROR:
null value violates not-null constraint

USE CASES
────────────────────────────────────────

├── username
├── password
├── email
├── timestamps
└── required business fields

IMPORTANT NOTES
────────────────────────────────────────

✔ Most commonly used
✔ NULL ≠ empty string
✔ Improves data quality

====================================================================================================
2. UNIQUE CONSTRAINT
====================================================================================================

PURPOSE
────────────────────────────────────────
Prevents duplicate values.

SYNTAX
────────────────────────────────────────

CREATE TABLE users (
    email text UNIQUE
);

VISUALIZATION
────────────────────────────────────────

users
│
├── a@gmail.com   ✅
├── b@gmail.com   ✅
└── a@gmail.com   ❌ DUPLICATE

ERROR:
duplicate key value violates unique constraint

MULTI COLUMN UNIQUE
────────────────────────────────────────

CREATE TABLE employee (
    first_name text,
    last_name text,
    UNIQUE(first_name, last_name)
);

MEANING
────────────────────────────────────────

Combination must be unique.

IMPORTANT NOTES
────────────────────────────────────────

✔ Automatically creates UNIQUE INDEX
✔ Faster searching
✔ Multiple NULLs allowed

====================================================================================================
3. PRIMARY KEY CONSTRAINT
====================================================================================================

PURPOSE
────────────────────────────────────────
Uniquely identifies each row.

PRIMARY KEY =
    UNIQUE + NOT NULL

SYNTAX
────────────────────────────────────────

CREATE TABLE users (
    id bigserial PRIMARY KEY
);

VISUALIZATION
────────────────────────────────────────

users
│
├── 1     ✅
├── 2     ✅
├── 3     ✅
├── 3     ❌ DUPLICATE
└── NULL  ❌ NOT ALLOWED

CHARACTERISTICS
────────────────────────────────────────

├── One primary key per table
├── Automatically indexed
├── Used in relationships
└── Fast lookup

COMPOSITE PRIMARY KEY
────────────────────────────────────────

CREATE TABLE order_items (
    order_id bigint,
    product_id bigint,
    PRIMARY KEY(order_id, product_id)
);

====================================================================================================
4. FOREIGN KEY CONSTRAINT
====================================================================================================

PURPOSE
────────────────────────────────────────
Maintains relationship between tables.

EXAMPLE
────────────────────────────────────────

CREATE TABLE departments (
    id bigint PRIMARY KEY,
    name text
);

CREATE TABLE employees (
    id bigint PRIMARY KEY,
    department_id bigint,
    FOREIGN KEY(department_id)
        REFERENCES departments(id)
);

VISUALIZATION
────────────────────────────────────────

departments
│
├── 1 → IT
├── 2 → HR
└── 3 → Finance

employees
│
├── Nikhil → department_id=1  ✅
├── Raj    → department_id=2  ✅
└── Amit   → department_id=99 ❌

ERROR:
insert/update violates foreign key constraint

RELATIONSHIP FLOW
────────────────────────────────────────

employees.department_id
            │
            ▼
departments.id

====================================================================================================
ON DELETE ACTIONS
====================================================================================================

├── CASCADE
│   └── Deletes child rows automatically
│
├── SET NULL
│   └── Sets FK to NULL
│
├── RESTRICT
│   └── Prevents deletion
│
├── NO ACTION
│   └── Similar to RESTRICT
│
└── SET DEFAULT
    └── Sets default value

====================================================================================================
5. CHECK CONSTRAINT
====================================================================================================

PURPOSE
────────────────────────────────────────
Applies custom validation rule.

EXAMPLE
────────────────────────────────────────

CREATE TABLE employees (
    age integer CHECK(age >= 18)
);

VISUALIZATION
────────────────────────────────────────

INSERT age=25
│
└── 25 >= 18 → ✅ Allowed

INSERT age=10
│
└── 10 >= 18 → ❌ Blocked

MORE EXAMPLES
────────────────────────────────────────

salary numeric CHECK(salary > 0)

rating integer CHECK(rating BETWEEN 1 AND 5)

status text CHECK(
    status IN ('PENDING','DONE')
)

ADVANCED CHECK
────────────────────────────────────────

CHECK(
    start_date < end_date
)

====================================================================================================
6. DEFAULT CONSTRAINT
====================================================================================================

PURPOSE
────────────────────────────────────────
Provides automatic default value.

EXAMPLE
────────────────────────────────────────

CREATE TABLE users (
    is_active boolean DEFAULT true,
    created_at timestamptz DEFAULT now()
);

VISUALIZATION
────────────────────────────────────────

INSERT INTO users(name)
VALUES ('Nikhil');

AUTO GENERATED
│
├── is_active = true
└── created_at = current timestamp

COMMON DEFAULTS
────────────────────────────────────────

├── now()
├── true
├── false
├── gen_random_uuid()
└── current_date

====================================================================================================
7. EXCLUSION CONSTRAINT
====================================================================================================

PURPOSE
────────────────────────────────────────
Prevents overlapping values.

Mostly used for:
│
├── Booking systems
├── Reservation systems
├── Scheduling
└── Time ranges

EXAMPLE
────────────────────────────────────────

CREATE TABLE room_booking (
    room_id integer,
    booking_period tstzrange,
    EXCLUDE USING gist (
        room_id WITH =,
        booking_period WITH &&
    )
);

VISUALIZATION
────────────────────────────────────────

ROOM 101
│
├── 10AM-12PM booking ✅
├── 1PM-3PM booking   ✅
└── 11AM-2PM booking  ❌ OVERLAPS

====================================================================================================
8. DOMAIN CONSTRAINT
====================================================================================================

PURPOSE
────────────────────────────────────────
Reusable validation type.

EXAMPLE
────────────────────────────────────────

CREATE DOMAIN email_type AS text
CHECK (VALUE LIKE '%@%');

USAGE
────────────────────────────────────────

CREATE TABLE users (
    email email_type
);

BENEFITS
────────────────────────────────────────

✔ Reusable validation
✔ Centralized business rules
✔ Cleaner schema design

====================================================================================================
9. GENERATED COLUMN
====================================================================================================

PURPOSE
────────────────────────────────────────
Automatically calculates values.

EXAMPLE
────────────────────────────────────────

CREATE TABLE products (
    price numeric,
    quantity integer,
    total numeric GENERATED ALWAYS AS
    (price * quantity) STORED
);

VISUALIZATION
────────────────────────────────────────

price=100
quantity=5
│
└── total auto generated = 500

====================================================================================================
CONSTRAINT EXECUTION FLOW
====================================================================================================

INSERT / UPDATE
       │
       ▼
NOT NULL CHECK
       │
       ▼
DATA TYPE CHECK
       │
       ▼
CHECK CONSTRAINT
       │
       ▼
UNIQUE CHECK
       │
       ▼
PRIMARY KEY CHECK
       │
       ▼
FOREIGN KEY VALIDATION
       │
       ▼
DEFAULT VALUE HANDLING
       │
       ▼
VALID DATA STORED

====================================================================================================
REAL PROJECT EXAMPLE
====================================================================================================

CREATE TABLE users (
    id uuid PRIMARY KEY DEFAULT gen_random_uuid(),

    username text NOT NULL UNIQUE,

    email text NOT NULL UNIQUE,

    age integer CHECK(age >= 18),

    salary numeric(12,2)
        CHECK(salary > 0),

    department_id bigint
        REFERENCES departments(id)
        ON DELETE SET NULL,

    is_active boolean DEFAULT true,

    created_at timestamptz DEFAULT now()
);

====================================================================================================
BEST PRACTICES
====================================================================================================

✔ Always define PRIMARY KEY
✔ Use FOREIGN KEY for relationships
✔ Use CHECK for business validation
✔ Use UNIQUE for emails/usernames
✔ Use DEFAULT for timestamps
✔ Use NOT NULL on important fields
✔ Index foreign keys for performance
✔ Use EXCLUSION for booking systems

====================================================================================================
QUICK COMPARISON TABLE
====================================================================================================

Constraint Type     Purpose
────────────────────────────────────────────────────────────
NOT NULL            Prevent NULL values
UNIQUE              Prevent duplicates
PRIMARY KEY         Unique row identity
FOREIGN KEY         Maintain relationships
CHECK               Custom validation
DEFAULT             Auto-generated values
EXCLUSION           Prevent overlaps
DOMAIN              Reusable validation
GENERATED COLUMN    Calculated values

====================================================================================================
FINAL SUMMARY
====================================================================================================

CONSTRAINTS
│
├── NOT NULL
│   └── prevent missing values
│
├── UNIQUE
│   └── prevent duplicates
│
├── PRIMARY KEY
│   └── unique row identity
│
├── FOREIGN KEY
│   └── maintain relationships
│
├── CHECK
│   └── custom business validation
│
├── DEFAULT
│   └── automatic values
│
├── EXCLUSION
│   └── prevent overlaps
│
├── DOMAIN
│   └── reusable validation
│
└── GENERATED COLUMN
    └── automatic calculations

====================================================================================================
```
````
