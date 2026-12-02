# XML (eXtensible Markup Language)

## What is XML?

**XML** stands for:

```text
eXtensible Markup Language
```

XML is a text-based format used to represent and exchange structured data between systems.

Before JSON became the dominant API format, XML was the most common format for data exchange in web services.

---

# Why Do We Need XML?

Computers often need to exchange data.

For example:

```text
Application A
      ↓
Send User Data
      ↓
Application B
```

Both applications need a common format that they understand.

XML provides that format.

---

# XML in HTTP Communication

Suppose a client sends a request to an API.

The HTTP Header may contain:

```http
Content-Type: application/xml
```

This tells the server:

```text
The HTTP Body contains XML data.
```

---

## Example HTTP Request

```http
POST /users HTTP/1.1
Content-Type: application/xml
```

Body:

```xml
<user>
    <name>Sushant</name>
    <city>Bangalore</city>
</user>
```

Notice:

```text
Header
    ↓
Content-Type: application/xml

Body
    ↓
XML
```

---

# XML Uses Tags

XML uses opening and closing tags, similar to HTML.

Example:

```xml
<name>Sushant</name>
```

Breakdown:

```text
<name>      Opening Tag
Sushant     Value
</name>     Closing Tag
```

---

# Everything in XML is Represented Using Tags

Example:

```xml
<user>
    <name>Sushant</name>
    <city>Bangalore</city>
</user>
```

This represents:

```text
User
 ├── Name = Sushant
 └── City = Bangalore
```

---

# XML is Hierarchical

Data can contain other data.

Example:

```xml
<order>
    <customer>
        <name>Sushant</name>
    </customer>

    <product>
        <name>Laptop</name>
    </product>
</order>
```

Visualized:

```text
order
│
├── customer
│     └── name
│           └── Sushant
│
└── product
      └── name
            └── Laptop
```

---

# Why is it Called "Extensible"?

Unlike HTML, XML lets you create your own tags.

You are not restricted to predefined tags.

Example:

```xml
<employee>
    <name>Sushant</name>
</employee>
```

or

```xml
<movie>
    <title>Inside Out</title>
</movie>
```

or

```xml
<pokemon>
    <name>Pikachu</name>
</pokemon>
```

The tag names are completely customizable.

---

# XML vs HTML

Students often confuse XML and HTML because both use tags.

---

## HTML

```html
<button>Click Me!</button>
```

Purpose:

```text
Display a button on a webpage.
```

HTML is used for presentation.

---

## XML

```xml
<button>Click Me!</button>
```

Purpose:

```text
Store or transmit data.
```

XML is used for data representation.

---

# Key Difference

| HTML | XML |
|--------|--------|
| Displays content | Stores data |
| Fixed tags | Custom tags |
| Browser-focused | Data-focused |
| Defines appearance | Defines structure |

---

# XML Rules

XML is strict.

---

## Rule 1: Every Opening Tag Must Have a Closing Tag

✅ Correct

```xml
<name>Sushant</name>
```

❌ Incorrect

```xml
<name>Sushant
```

---

## Rule 2: Tags Must Be Properly Nested

✅ Correct

```xml
<user>
    <name>Sushant</name>
</user>
```

❌ Incorrect

```xml
<user>
    <name>Sushant
</user>
</name>
```

---

## Rule 3: One Root Element

✅ Correct

```xml
<user>
    <name>Sushant</name>
</user>
```

❌ Incorrect

```xml
<name>Sushant</name>
<city>Bangalore</city>
```

---

# XML Attributes

Tags can also contain attributes.

Example:

```xml
<user id="101">
    <name>Sushant</name>
</user>
```

Here:

```text
Tag      = user
Attribute= id
Value    = 101
```

---

# Real API Example

Response:

```http
HTTP/1.1 200 OK
Content-Type: application/xml
```

Body:

```xml
<customer>
    <id>101</id>
    <name>Sushant</name>
    <city>Bangalore</city>
</customer>
```

Meaning:

```text
Customer ID = 101
Name        = Sushant
City        = Bangalore
```

---

# XML vs JSON

Today, most REST APIs use JSON instead of XML.

Let's compare.

---

## XML

```xml
<user>
    <name>Sushant</name>
    <city>Bangalore</city>
</user>
```

---

## JSON

```json
{
    "name": "Sushant",
    "city": "Bangalore"
}
```

---

# Comparison

| Feature | XML | JSON |
|----------|----------|----------|
| Uses Tags | ✅ | ❌ |
| Human Readable | ✅ | ✅ |
| More Verbose | ✅ | ❌ |
| Smaller Payload Size | ❌ | ✅ |
| Modern REST APIs | Rare | Very Common |
| SOAP APIs | Common | Rare |

---

# Why JSON Became More Popular

Consider XML:

```xml
<name>Sushant</name>
```

The word "name" appears twice.

Now JSON:

```json
"name": "Sushant"
```

Shorter and easier to read.

This leads to:

```text
Smaller payloads
Simpler parsing
Better readability
```

which made JSON the preferred format for modern APIs.

---

# Where XML Is Still Used

Even though JSON dominates modern REST APIs, XML remains common in:

- SOAP Web Services
- Banking Systems
- Insurance Systems
- Government Systems
- ERP Integrations
- Legacy Enterprise Applications

You will still encounter XML frequently in enterprise environments.

---

# XML in the API World

Recall HTTP structure:

```text
Start Line
Headers
Body
```

When XML is being exchanged:

```http
Content-Type: application/xml
```

tells us:

```text
The Body contains XML.
```

Example:

```http
POST /users HTTP/1.1
Content-Type: application/xml
```

```xml
<user>
    <name>Sushant</name>
</user>
```

---

# W3C and XML

XML and HTML were standardized by the:

```text
W3C
(World Wide Web Consortium)
```

The W3C is one of the primary organizations responsible for defining web standards.

---

# Mental Model

Think of XML as a way to represent structured information using tags.

Example:

```xml
<book>
    <title>Clean Code</title>
    <author>Robert Martin</author>
</book>
```

Which can be visualized as:

```text
Book
├── Title  = Clean Code
└── Author = Robert Martin
```

---

# Key Takeaways

✅ XML stands for **eXtensible Markup Language**

✅ XML is used to store and exchange structured data

✅ XML uses opening and closing tags

✅ Developers can create custom tags

✅ XML is commonly transferred in HTTP bodies

✅ XML content is typically identified by:

```http
Content-Type: application/xml
```

✅ XML and HTML both use tags but solve different problems

✅ Modern REST APIs usually prefer JSON

✅ XML remains widely used in SOAP and enterprise integrations

### One-Line Summary

> XML is a tag-based language for representing structured data, commonly exchanged between applications through HTTP messages, especially in SOAP and legacy enterprise systems.

---

# XML Schema (XSD)

## The Problem XML Schema Solves

Suppose two applications exchange XML data.

Application A sends:

```xml
<customer>
    <id>101</id>
    <name>Sushant</name>
</customer>
```

Application B expects:

```xml
<customer>
    <customerId>101</customerId>
    <name>Sushant</name>
</customer>
```

Now we have a problem.

```text
Sender uses:      id
Receiver expects: customerId
```

The applications disagree about the XML structure.

---

# What is an XML Schema?

An **XML Schema** is a document that defines:

- Which tags are allowed
- Which tags are required
- Which data types are allowed
- The structure of the XML document
- Validation rules

Think of it as:

```text
A contract for XML documents
```

or

```text
A blueprint for valid XML
```

---

# Real-World Analogy

Imagine an online job application form.

The form might require:

```text
Name      → Required
Email     → Required
Age       → Must be a number
Resume    → Optional
```

You cannot submit:

```text
Name: Sushant
Age: ABC
```

because it violates the rules.

XML Schema works exactly the same way.

It defines what is valid and what is not.

---

# XML Without a Schema

Example:

```xml
<user>
    <name>Sushant</name>
    <city>Bangalore</city>
</user>
```

Questions:

```text
Is name required?
Is city required?
Can age be included?
What data type should age be?
```

Nothing in the XML itself answers these questions.

---

# XML With a Schema

Schema defines:

```text
user
├── name (required)
├── city (required)
└── age (optional integer)
```

Now both sender and receiver understand the exact format.

---

# XML Schema Definition (XSD)

XML Schemas are usually written using:

```text
XSD
(XML Schema Definition)
```

You may hear:

```text
XML Schema
```

or

```text
XSD
```

Both usually refer to the same concept.

---

# A Simple XSD Example

Suppose we want XML like:

```xml
<user>
    <name>Sushant</name>
    <age>30</age>
</user>
```

A simplified XSD might look like:

```xml
<xs:element name="user">

    <xs:complexType>

        <xs:sequence>

            <xs:element name="name"
                        type="xs:string"/>

            <xs:element name="age"
                        type="xs:int"/>

        </xs:sequence>

    </xs:complexType>

</xs:element>
```

Don't worry about memorizing the syntax.

Focus on the purpose.

---

# What Does This Schema Mean?

The schema says:

```text
Valid XML must contain:

user
├── name (string)
└── age (integer)
```

---

# Valid XML Example

```xml
<user>
    <name>Sushant</name>
    <age>30</age>
</user>
```

Result:

```text
✅ Valid
```

---

# Invalid XML Example

```xml
<user>
    <name>Sushant</name>
    <age>ABC</age>
</user>
```

Result:

```text
❌ Invalid
```

Reason:

```text
Age must be an integer.
```

---

# Another Invalid Example

```xml
<user>
    <age>30</age>
</user>
```

Result:

```text
❌ Invalid
```

Reason:

```text
Required element "name" is missing.
```

---

# What Can XML Schema Validate?

XML Schemas can validate:

### Required Fields

```text
Name must exist.
```

---

### Optional Fields

```text
Phone number may exist.
```

---

### Data Types

```text
String
Integer
Boolean
Date
Decimal
```

---

### Order of Elements

```xml
<user>
    <name>Sushant</name>
    <age>30</age>
</user>
```

may be valid while

```xml
<user>
   <age>30</age>
   <name>Sushant</name>
</user>
```

may not be.

---

### Value Restrictions

Example:

```text
Age must be between 1 and 120.
```

or

```text
Country must be:
IN
US
UK
```

---

# Why Enterprises Love XML Schema

Large companies often have dozens or hundreds of systems exchanging data.

Example:

```text
Banking System
      ↓
Payment System
      ↓
Fraud Detection System
      ↓
Reporting System
```

If every system uses a different XML structure:

```text
Chaos
```

Schemas provide:

```text
Consistency
Validation
Contract Enforcement
```

---

# XML Schema in APIs

Suppose a SOAP API expects:

```xml
<customer>
    <id>101</id>
    <name>Sushant</name>
</customer>
```

The API publishes an XSD.

Now every client knows:

```text
Which fields are required
Which fields are optional
Which data types are expected
```

before they send requests.

---

# XML Schema vs XML

Think of it this way:

### XML

Contains data.

Example:

```xml
<user>
    <name>Sushant</name>
</user>
```

---

### XML Schema (XSD)

Defines rules for the XML.

Example:

```text
user
└── name
     └── string
```

---

# JSON Comparison

If you're familiar with APIs today:

```text
XML Schema
```

plays a role somewhat similar to:

```text
JSON Schema
```

Both define:

- Structure
- Validation
- Required fields
- Data types

---

# Relationship Between XML and XSD

```text
XML
│
└── Contains Data


XSD
│
└── Defines Rules For Data
```

Or:

```text
XML
    = Student's Exam Answers

XSD
    = Answer Sheet Format
```

The student must follow the format.

---

# Visual Flow

```text
XML Document
      │
      ▼

XML Schema Validation
      │
      ▼

Valid XML?
      │
 ┌────┴────┐
 │         │
Yes        No
 │         │
Accepted   Rejected
```

---

# Why XML Schema Matters

Without XML Schema:

```text
Every system can send anything.
```

With XML Schema:

```text
All systems agree on
a shared XML contract.
```

This makes integration between systems far more reliable.

---

# Key Takeaways

✅ XML Schema defines the structure and rules of XML documents

✅ XML Schema is commonly written using XSD (XML Schema Definition)

✅ XSD specifies:

- Allowed tags
- Required tags
- Data types
- Validation rules
- Element relationships

✅ XML contains the data

✅ XSD defines the rules for that data

✅ XML Schema is heavily used in SOAP and enterprise integrations

### One-Line Summary

> XML Schema (XSD) acts as a contract that defines exactly what a valid XML document should look like, ensuring that all systems exchanging XML follow the same structure and rules.