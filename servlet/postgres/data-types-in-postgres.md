## PostgreSQL Data Types — Mega Diagram

```text
POSTGRESQL DATA TYPES
│
├── 1) NUMERIC TYPES
│   ├── smallint / int2        → 2 bytes  → -32,768 to 32,767
│   ├── integer / int / int4   → 4 bytes  → -2,147,483,648 to 2,147,483,647
│   ├── bigint / int8         → 8 bytes  → -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807
│   ├── numeric(p,s) / decimal→ exact precision → very large exact numbers
│   ├── real / float4         → 4 bytes  → ~6 decimal digits
│   ├── double precision      → 8 bytes  → ~15 decimal digits
│   ├── smallserial           → auto-increment smallint
│   ├── serial                → auto-increment integer
│   └── bigserial             → auto-increment bigint
│
├── 2) MONEY
│   └── money → 8 bytes → -92233720368547758.08 to +92233720368547758.07
│
├── 3) CHARACTER / STRING
│   ├── char(n)       → fixed length
│   ├── varchar(n)    → variable length with limit
│   └── text          → unlimited variable length
│
├── 4) BOOLEAN
│   └── boolean → true / false / null
│
├── 5) DATE & TIME
│   ├── date                    → calendar date
│   ├── time                    → time without timezone
│   ├── time with time zone     → time with timezone
│   ├── timestamp               → date + time without timezone
│   ├── timestamp with time zone / timestamptz
│   └── interval                → duration: days, months, years, hours
│
├── 6) BINARY
│   └── bytea → images, files, encrypted data, raw bytes
│
├── 7) UUID
│   └── uuid → 128-bit globally unique id
│
├── 8) JSON TYPES
│   ├── json  → stores exact input text
│   └── jsonb → binary JSON, faster search, indexing supported
│
├── 9) ARRAY TYPES
│   └── any_type[] → integer[], text[], uuid[], jsonb[]
│
├── 10) RANGE TYPES
│   ├── int4range  → range of integer
│   ├── int8range  → range of bigint
│   ├── numrange   → range of numeric
│   ├── daterange  → range of date
│   ├── tsrange    → timestamp range
│   └── tstzrange  → timestamptz range
│
├── 11) MULTIRANGE TYPES
│   ├── int4multirange
│   ├── int8multirange
│   ├── nummultirange
│   ├── datemultirange
│   ├── tsmultirange
│   └── tstzmultirange
│
├── 12) NETWORK TYPES
│   ├── inet    → IPv4 / IPv6 host or network
│   ├── cidr    → IPv4 / IPv6 network
│   ├── macaddr → MAC address
│   └── macaddr8→ EUI-64 MAC address
│
├── 13) GEOMETRIC TYPES
│   ├── point   → (x,y)
│   ├── line    → infinite line
│   ├── lseg    → line segment
│   ├── box     → rectangular box
│   ├── path    → open/closed path
│   ├── polygon → polygon
│   └── circle  → circle
│
├── 14) TEXT SEARCH TYPES
│   ├── tsvector → searchable document tokens
│   └── tsquery  → search query
│
├── 15) BIT STRING TYPES
│   ├── bit(n)         → fixed-length bits
│   └── bit varying(n) → variable-length bits
│
├── 16) XML
│   └── xml → XML document/data
│
├── 17) USER-DEFINED TYPES
│   ├── enum      → fixed allowed values
│   ├── composite → custom row/object type
│   ├── domain    → existing type + constraints
│   └── custom range/base types
│
└── 18) EXTENSION / ADVANCED TYPES
    ├── hstore   → key-value pairs
    ├── citext   → case-insensitive text
    ├── ltree    → hierarchical tree paths
    ├── cube     → multidimensional cubes
    ├── PostGIS  → geography / geometry
    └── pgvector → AI embeddings/vector search
```


## Most Important Types for Real Projects

| Use case                   | Best PostgreSQL type             |
| -------------------------- | -------------------------------- |
| ID column                  | `bigserial`, `uuid`, or `bigint` |
| Name, email, description   | `text` or `varchar(n)`           |
| Money/accounting           | `numeric(12,2)`                  |
| Price display only         | `money` or `numeric`             |
| JSON API response          | `jsonb`                          |
| Created/updated time       | `timestamptz`                    |
| Date only                  | `date`                           |
| True/false flag            | `boolean`                        |
| List of values             | `text[]`, `int[]`, `uuid[]`      |
| IP address                 | `inet`                           |
| Search feature             | `tsvector` + `tsquery`           |
| Booking/reservation period | `tsrange` / `tstzrange`          |
| File/binary data           | `bytea`                          |
| Fixed categories           | `enum`                           |
| Custom validation          | `domain`                         |
| Geo location/maps          | PostGIS `geometry` / `geography` |

# PostgreSQL Data Types — ULTRA MEGA DIAGRAM

*(with detailed comments, storage info, ranges, use-cases, pitfalls, indexing notes, and advanced types)*

```text
====================================================================================================
                                POSTGRESQL DATA TYPES MEGA MAP
====================================================================================================

POSTGRESQL
│
├───────────────────────────────────────────────────────────────────────────────────────────────────
│ 1. NUMERIC TYPES
├───────────────────────────────────────────────────────────────────────────────────────────────────
│
├── smallint / int2
│   ├─ Storage      : 2 bytes
│   ├─ Range        : -32,768 to 32,767
│   ├─ Precision    : Exact integer
│   ├─ Use Case     : Small counters, age, ratings
│   ├─ Fast?        : YES
│   └─ Example      : age smallint
│
├── integer / int / int4
│   ├─ Storage      : 4 bytes
│   ├─ Range        : -2,147,483,648 to 2,147,483,647
│   ├─ Most Common  : YES
│   ├─ Use Case     : IDs, counts, quantities
│   └─ Example      : quantity integer
│
├── bigint / int8
│   ├─ Storage      : 8 bytes
│   ├─ Range        : ±9 quintillion
│   ├─ Use Case     : Large IDs, analytics, logs
│   ├─ Common In    : Large-scale systems
│   └─ Example      : total_views bigint
│
├── serial
│   ├─ Auto Increment Integer
│   ├─ Internally Creates Sequence
│   ├─ NOT TRUE DATA TYPE (syntactic sugar)
│   ├─ Old Style Auto Increment
│   └─ Example      : id serial PRIMARY KEY
│
├── bigserial
│   ├─ Auto Increment BigInt
│   ├─ Best For     : Large systems
│   └─ Example      : id bigserial
│
├── numeric(p,s) / decimal(p,s)
│   ├─ Exact Precision Number
│   ├─ p = total digits
│   ├─ s = digits after decimal
│   ├─ Storage      : Variable
│   ├─ Slower Than  : integer/float
│   ├─ Best For     : MONEY / FINANCE
│   ├─ Example      : numeric(12,2)
│   └─ Example Data : 9999999999.99
│
├── real / float4
│   ├─ Storage      : 4 bytes
│   ├─ Approximate  : YES
│   ├─ Precision    : ~6 decimal digits
│   ├─ Risk         : Floating point errors
│   ├─ Use Case     : Scientific calculations
│   └─ DO NOT USE FOR MONEY
│
├── double precision / float8
│   ├─ Storage      : 8 bytes
│   ├─ Precision    : ~15 decimal digits
│   ├─ Faster Than  : numeric
│   ├─ Use Case     : AI, analytics, scientific systems
│   └─ Example      : latitude double precision
│
└── money
    ├─ Storage      : 8 bytes
    ├─ Locale Dependent Formatting
    ├─ Not Flexible Enough For Finance
    ├─ Better Choice : numeric(12,2)
    └─ Example       : salary money

====================================================================================================
2. CHARACTER / STRING TYPES
====================================================================================================

├── char(n)
│   ├─ Fixed Length String
│   ├─ Pads Spaces Automatically
│   ├─ Wasteful If Variable Length
│   ├─ Use Rarely
│   └─ Example : char(10)
│
├── varchar(n)
│   ├─ Variable Length
│   ├─ Max Limit Applied
│   ├─ Good For Controlled Length
│   ├─ Example : varchar(255)
│   └─ Common For : email, usernames
│
├── text
│   ├─ Unlimited Length
│   ├─ Most Recommended In PostgreSQL
│   ├─ Same Performance As varchar
│   ├─ Preferred By PostgreSQL Community
│   └─ Example : description text
│
└── citext (EXTENSION)
    ├─ Case Insensitive Text
    ├─ 'ABC' = 'abc'
    ├─ Great For Emails/Usernames
    └─ Requires Extension:
        CREATE EXTENSION citext;

====================================================================================================
3. BOOLEAN
====================================================================================================

├── boolean / bool
│   ├─ Values : true, false, null
│   ├─ Accepts:
│   │   ├─ true/t/yes/y/1
│   │   └─ false/f/no/n/0
│   ├─ Storage : 1 byte
│   └─ Example : is_active boolean

====================================================================================================
4. DATE & TIME TYPES
====================================================================================================

├── date
│   ├─ Stores Only Date
│   ├─ Format : YYYY-MM-DD
│   ├─ Range  : 4713 BC to 5874897 AD
│   └─ Example : birth_date date
│
├── time
│   ├─ Stores Time Only
│   ├─ No Date
│   ├─ Example : 10:30:00
│   └─ Use Case : shop opening time
│
├── timetz
│   ├─ Time + Timezone
│   ├─ Rarely Used
│   └─ Example : 10:30:00+05:30
│
├── timestamp
│   ├─ Date + Time
│   ├─ No Timezone
│   ├─ Dangerous In Global Apps
│   └─ Example : 2026-05-19 12:30:00
│
├── timestamptz
│   ├─ TIMESTAMP WITH TIME ZONE
│   ├─ STORED IN UTC INTERNALLY
│   ├─ Recommended For Most Systems
│   ├─ Best Practice : ALWAYS USE THIS
│   └─ Example : created_at timestamptz
│
└── interval
    ├─ Duration Type
    ├─ Stores:
    │   ├─ years
    │   ├─ months
    │   ├─ days
    │   ├─ hours
    │   └─ seconds
    └─ Example :
        interval '5 days'

====================================================================================================
5. JSON TYPES
====================================================================================================

├── json
│   ├─ Stores Exact JSON Text
│   ├─ Slower Querying
│   ├─ Preserves Formatting
│   └─ Minimal Processing
│
└── jsonb
    ├─ Binary JSON Format
    ├─ Faster Search
    ├─ Supports GIN Index
    ├─ Removes Duplicate Keys
    ├─ Best For APIs & Dynamic Data
    ├─ Most Popular Advanced Type
    ├─ Example :
    │     {"name":"nikhil","skills":["java","react"]}
    └─ Query Example :
          profile->>'name'

====================================================================================================
6. ARRAY TYPES
====================================================================================================

├── integer[]
├── text[]
├── uuid[]
├── jsonb[]
│
├─ PostgreSQL Supports Arrays Natively
├─ Can Store Multiple Values In One Column
├─ Example :
│     skills text[]
│
├─ Data Example :
│     {"Java","React","Kafka"}
│
├─ Query:
│     'Java' = ANY(skills)
│
└─ Warning:
    Sometimes normalization is better

====================================================================================================
7. UUID
====================================================================================================

├── uuid
│   ├─ 128-bit Unique Identifier
│   ├─ Distributed System Friendly
│   ├─ Safer Than Sequential IDs
│   ├─ Hard To Guess
│   ├─ Great For APIs/Microservices
│   └─ Example :
│       550e8400-e29b-41d4-a716-446655440000
│
└─ Generate:
      gen_random_uuid()

====================================================================================================
8. RANGE TYPES
====================================================================================================

├── int4range
├── int8range
├── numrange
├── daterange
├── tsrange
└── tstzrange
│
├─ Stores Range/Intervals
├─ Very Powerful Feature
├─ Best For:
│   ├─ booking systems
│   ├─ reservations
│   ├─ pricing periods
│   └─ availability windows
│
├─ Example:
│     [1,10)
│
├─ Meaning:
│   ├─ 1 included
│   └─ 10 excluded
│
├─ Operators:
│   ├─ &&
│   ├─ @>
│   ├─ <@
│   └─ overlaps
│
└─ Example:
      booking_period tstzrange

====================================================================================================
9. NETWORK TYPES
====================================================================================================

├── inet
│   ├─ IP + subnet
│   ├─ IPv4 & IPv6
│   └─ Example : 192.168.1.0/24
│
├── cidr
│   ├─ Network Address Only
│   └─ Example : 10.0.0.0/16
│
├── macaddr
│   └─ Example :
│       08:00:2b:01:02:03
│
└── macaddr8
    └─ 8-byte MAC address

====================================================================================================
10. FULL TEXT SEARCH TYPES
====================================================================================================

├── tsvector
│   ├─ Searchable Tokens
│   ├─ Optimized For Searching
│   ├─ Used With GIN Index
│   └─ Example :
│       'java':1 'postgres':2
│
├── tsquery
│   ├─ Search Query Format
│   └─ Example :
│       to_tsquery('java & postgres')
│
└─ Used In:
    ├─ Google-like search
    ├─ document systems
    └─ blogs/search engines

====================================================================================================
11. BINARY TYPES
====================================================================================================

└── bytea
    ├─ Raw Binary Data
    ├─ Images
    ├─ PDFs
    ├─ Encrypted Files
    ├─ Video Chunks
    └─ Example :
        profile_image bytea

====================================================================================================
12. GEOMETRIC TYPES
====================================================================================================

├── point
├── line
├── lseg
├── box
├── path
├── polygon
└── circle
│
├─ Used For:
│   ├─ GIS
│   ├─ CAD
│   ├─ Games
│   └─ Graphics
│
└─ Example:
      point '(10,20)'

====================================================================================================
13. XML
====================================================================================================

└── xml
    ├─ XML Documents
    ├─ XML Validation
    └─ Legacy Enterprise Systems

====================================================================================================
14. BIT STRING TYPES
====================================================================================================

├── bit(n)
│   ├─ Fixed Length Bits
│   └─ Example : bit(8)
│
└── bit varying(n)
    ├─ Variable Length Bits
    └─ Useful For Flags/Permissions

====================================================================================================
15. ENUM TYPES
====================================================================================================

├─ Fixed Allowed Values
├─ Example:
│
│   CREATE TYPE status AS ENUM (
│      'PENDING',
│      'APPROVED',
│      'REJECTED'
│   );
│
├─ Advantages:
│   ├─ safer data
│   ├─ validation
│   └─ readable
│
└─ Warning:
    Harder To Modify Later

====================================================================================================
16. COMPOSITE TYPES
====================================================================================================

├─ Custom Object-Like Type
│
├─ Example:
│
│   CREATE TYPE address AS (
│      city text,
│      pin integer
│   );
│
└─ Similar To:
    Java Objects / Structs

====================================================================================================
17. DOMAIN TYPES
====================================================================================================

├─ Existing Type + Rules
├─ Reusable Validation
│
├─ Example:
│
│   CREATE DOMAIN email_type AS text
│   CHECK (VALUE LIKE '%@%');
│
└─ Great For:
    Enterprise Validation

====================================================================================================
18. ADVANCED EXTENSION TYPES
====================================================================================================

├── hstore
│   ├─ Key-Value Store
│   ├─ Similar To Simple JSON
│   └─ Faster For Small KV
│
├── ltree
│   ├─ Hierarchical Tree Data
│   ├─ Example :
│       India.Maharashtra.Nashik
│   └─ Great For Categories
│
├── cube
│   ├─ Multidimensional Cubes
│   └─ Analytics
│
├── pgvector
│   ├─ AI Embeddings
│   ├─ Vector Search
│   ├─ Used In RAG/LLMs
│   └─ Example :
│       vector(1536)
│
└── PostGIS
    ├─ Real GIS System
    ├─ Maps
    ├─ GPS
    ├─ Geometry
    ├─ Geography
    └─ Used In:
        Uber, Swiggy, Zomato

====================================================================================================
BEST PRACTICES
====================================================================================================

✔ Use text instead of varchar unless length validation needed
✔ Use bigint for future-safe IDs
✔ Use timestamptz instead of timestamp
✔ Use numeric for money
✔ Use jsonb for dynamic API data
✔ Use uuid for distributed systems
✔ Use GIN indexes for jsonb & tsvector
✔ Use range types for bookings/schedules
✔ Use domains for enterprise validation
✔ Use pgvector for AI search systems

====================================================================================================
MOST USED TYPES IN REAL PROJECTS
====================================================================================================

ID                → bigint / uuid
Name              → text
Email             → citext
Password Hash     → text
Salary            → numeric(12,2)
Created At        → timestamptz
JSON API Data     → jsonb
Skills            → text[]
Search            → tsvector
Booking Window    → tstzrange
AI Embedding      → vector
Location          → geography
IP Address        → inet

====================================================================================================
```
