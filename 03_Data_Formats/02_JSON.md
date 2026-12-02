# JSON (JavaScript Object Notation)

## What is JSON?

**JSON** stands for:

```text
JavaScript Object Notation
```

JSON is a lightweight, text-based format used to represent and exchange structured data between systems.

Today, JSON is the most widely used format for REST APIs.

---

# Why Do We Need JSON?

Imagine two applications need to exchange data.

```text
Mobile App
      ↓
Send User Data
      ↓
Backend API
```

Both systems need a common format.

JSON provides a simple, readable, and language-independent way to exchange information.

---

# JSON in HTTP Communication

When JSON is sent inside an HTTP request or response, the header usually contains:

```http
Content-Type: application/json
```

This tells the receiver:

```text
The HTTP Body contains JSON data.
```

---

## Example HTTP Request

```http
POST /users HTTP/1.1
Content-Type: application/json
```

Body:

```json
{
    "name": "Sushant",
    "city": "Bangalore"
}
```

Notice:

```text
HTTP Header
       ↓
Content-Type: application/json

HTTP Body
       ↓
JSON Data
```

---

# JSON Structure

JSON stores information as:

```text
Key → Value
```

Example:

```json
{
    "name": "Sushant"
}
```

Here:

```text
Key   = name
Value = Sushant
```

---

# JSON Object

Everything enclosed inside:

```json
{
}
```

is called a JSON Object.

Example:

```json
{
    "name": "Sushant",
    "city": "Bangalore"
}
```

This object contains two key-value pairs.

---

# Real-World Analogy

Think of a student information form:

```text
Name      : Sushant
City      : Bangalore
Age       : 30
```

JSON representation:

```json
{
    "name": "Sushant",
    "city": "Bangalore",
    "age": 30
}
```

---

# JSON Data Types

JSON supports several data types.

---

## String

Text values.

```json
{
    "name": "Sushant"
}
```

```text
Type = String
```

---

## Number

Integers or decimal numbers.

```json
{
    "age": 30
}
```

```json
{
    "salary": 85000.50
}
```

---

## Boolean

```json
{
    "isActive": true
}
```

Possible values:

```text
true
false
```

---

## Null

Represents no value.

```json
{
    "phone": null
}
```

Meaning:

```text
Phone information is unavailable.
```

---

## Object

Objects can contain other objects.

```json
{
    "address": {
        "city": "Bangalore",
        "country": "India"
    }
}
```

---

## Array

Arrays store multiple values.

```json
{
    "skills": [
        "Python",
        "SQL",
        "Azure"
    ]
}
```

---

# Nested JSON Objects

JSON can contain objects within objects.

Example:

```json
{
    "customer": {
        "name": "Sushant",
        "city": "Bangalore"
    }
}
```

Visualized:

```text
customer
├── name = Sushant
└── city = Bangalore
```

---

# JSON Arrays

Arrays are enclosed within:

```json
[
]
```

Example:

```json
{
    "colors": [
        "Red",
        "Blue",
        "Green"
    ]
}
```

Visualized:

```text
colors
├── Red
├── Blue
└── Green
```

---

# Complex JSON Example

```json
{
    "id": 101,
    "name": "Sushant",
    "skills": [
        "Python",
        "SQL",
        "Azure"
    ],
    "address": {
        "city": "Bangalore",
        "country": "India"
    }
}
```

Structure:

```text
User
├── id
├── name
├── skills
│     ├── Python
│     ├── SQL
│     └── Azure
│
└── address
      ├── city
      └── country
```

---

# JSON Rules

JSON is simpler than XML but still has rules.

---

## Keys Must Be in Double Quotes

✅ Correct

```json
{
    "name": "Sushant"
}
```

❌ Incorrect

```json
{
    name: "Sushant"
}
```

---

## Strings Require Double Quotes

✅ Correct

```json
{
    "city": "Bangalore"
}
```

❌ Incorrect

```json
{
    "city": Bangalore
}
```

---

## No Trailing Commas

✅ Correct

```json
{
    "name": "Sushant",
    "city": "Bangalore"
}
```

❌ Incorrect

```json
{
    "name": "Sushant",
    "city": "Bangalore",
}
```

---

# Real API Example

Request:

```http
POST /orders HTTP/1.1
Content-Type: application/json
```

Body:

```json
{
    "product": "Laptop",
    "quantity": 1
}
```

The API reads:

```text
product = Laptop
quantity = 1
```

and creates an order.

---

# JSON Response Example

Response:

```http
HTTP/1.1 201 Created
Content-Type: application/json
```

Body:

```json
{
    "orderId": 12345,
    "status": "Created"
}
```

---

# JSON vs XML

Both formats represent structured data.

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
| Uses Tags | ✅ Yes | ❌ No |
| Uses Key-Value Pairs | ❌ No | ✅ Yes |
| Less Verbose | ❌ | ✅ |
| Human Readable | ✅ | ✅ |
| Modern REST APIs | Rare | ✅ Very Common |
| SOAP APIs | ✅ Common | Rare |
| Easy to Parse | Moderate | ✅ Easy |

---

# Why JSON Became Popular

Compare the two formats:

### XML

```xml
<name>Sushant</name>
```

### JSON

```json
"name": "Sushant"
```

JSON:

- Uses less data
- Is easier to read
- Is easier to parse
- Works naturally with JavaScript

which made it the preferred format for modern web APIs.

---

# JSON Schema

Just as XML uses:

```text
XSD (XML Schema Definition)
```

JSON has:

```text
JSON Schema
```

which defines:

- Required fields
- Data types
- Allowed values
- Validation rules

---

## Example JSON Schema Concept

Required:

```json
{
    "name": "string",
    "age": "integer"
}
```

Valid JSON:

```json
{
    "name": "Sushant",
    "age": 30
}
```

Invalid JSON:

```json
{
    "name": "Sushant",
    "age": "Thirty"
}
```

because age is expected to be an integer.

---

# Where JSON Is Used

JSON is the dominant format in modern software:

- REST APIs
- Mobile Applications
- Web Applications
- Cloud Services
- Microservices
- JavaScript Applications

Examples:

```text
Azure REST APIs
GitHub APIs
Stripe APIs
OpenAI APIs
Weather APIs
Most modern APIs
```

---

# JSON and APIs

Recall HTTP structure:

```text
Start Line
Headers
Body
```

When exchanging JSON:

```http
Content-Type: application/json
```

indicates:

```text
The HTTP Body contains JSON.
```

Example:

```http
POST /users HTTP/1.1
Content-Type: application/json
```

```json
{
    "name": "Sushant"
}
```

---

# Mental Model

Think of JSON as a digital form.

Example:

```json
{
    "name": "Sushant",
    "city": "Bangalore",
    "age": 30
}
```

Visualized:

```text
Name = Sushant
City = Bangalore
Age  = 30
```

The JSON object simply stores structured information using key-value pairs.

---

# XML vs JSON in the Modern API World

Historically:

```text
XML
   ↓
SOAP APIs
```

Modern APIs:

```text
JSON
   ↓
REST APIs
```

This is why when you open Postman today, most request and response bodies you encounter are JSON.

---

# Key Takeaways

✅ JSON stands for **JavaScript Object Notation**

✅ JSON uses **key-value pairs**

✅ JSON is lightweight and easy to read

✅ JSON is commonly exchanged through HTTP message bodies

✅ JSON content is typically identified by:

```http
Content-Type: application/json
```

✅ JSON supports:

- Strings
- Numbers
- Booleans
- Nulls
- Objects
- Arrays

✅ JSON is the dominant format for modern REST APIs

✅ JSON Schema provides validation rules similar to XML Schema (XSD)

### One-Line Summary

> JSON is a lightweight, key-value based data format used to represent and exchange structured data between systems, and it is the most common format used in modern REST APIs.