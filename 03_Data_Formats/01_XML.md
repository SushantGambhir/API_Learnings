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