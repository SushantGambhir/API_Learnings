# SOAP (Simple Object Access Protocol)

Before learning SOAP, it is important to answer a very common question:

> What exactly are SOAP and REST?

Many beginners think SOAP and REST are competitors like XML and JSON.

They are not.

---

# SOAP and REST are Types of Web Services

Recall:

```text
API
│
├── Local APIs
│
└── Web Services
      │
      ├── SOAP Web Services
      │
      └── REST Web Services
```

SOAP and REST are two different approaches for building Web Services.

---

# Where They Fit

```text
Application
      ↓
API
      ↓
Web Service
      │
      ├── SOAP
      └── REST
```

Both allow applications to communicate over a network.

The difference is in the rules, standards, and message formats they use.

---

# What is SOAP?

SOAP stands for:

```text
Simple Object Access Protocol
```

SOAP is a protocol that defines a strict set of rules for how applications exchange information.

Think of SOAP as:

```text
A highly structured way
to build Web Services.
```

---

# SOAP Uses XML

One of the defining characteristics of SOAP is:

```text
SOAP messages are XML.
```

A SOAP request body is always XML-based.

Example:

```http
Content-Type: text/xml
```

or

```http
Content-Type: application/soap+xml
```

---

# SOAP Architecture

```text
Client
   ↓
SOAP Request (XML)
   ↓
SOAP Web Service
   ↓
Business Logic
   ↓
SOAP Response (XML)
   ↓
Client
```

---

# SOAP Request Example

Suppose we want to retrieve customer information.

SOAP Request:

```xml
<soap:Envelope>

    <soap:Body>

        <GetCustomer>

            <CustomerId>101</CustomerId>

        </GetCustomer>

    </soap:Body>

</soap:Envelope>
```

Notice:

```text
Everything is XML.
```

---

# SOAP Response Example

```xml
<soap:Envelope>

    <soap:Body>

        <GetCustomerResponse>

            <Customer>

                <Id>101</Id>

                <Name>Sushant</Name>

            </Customer>

        </GetCustomerResponse>

    </soap:Body>

</soap:Envelope>
```

Again:

```text
XML everywhere.
```

---

# SOAP Envelope

Every SOAP message is wrapped inside an Envelope.

Think of the envelope as the outer container.

Structure:

```text
Envelope
│
├── Header (Optional)
│
└── Body (Required)
```

---

# SOAP Message Structure

```xml
<soap:Envelope>

    <soap:Header>
        ...
    </soap:Header>

    <soap:Body>
        ...
    </soap:Body>

</soap:Envelope>
```

---

## SOAP Header

Contains metadata.

Examples:

- Authentication
- Security
- Transactions
- Routing information

---

## SOAP Body

Contains the actual request or response data.

Example:

```xml
<GetUser>
    <UserId>101</UserId>
</GetUser>
```

---

# Why SOAP Became Popular

Large enterprises needed:

✅ Strict validation

✅ Strong contracts

✅ Security standards

✅ Reliability

✅ Formal documentation

SOAP provides all of these.

---

# SOAP and XML Schema

Recall:

```text
XML
      +
XSD
      =
Validated XML
```

SOAP heavily relies on:

```text
XML Schemas (XSD)
```

to define:

- Required fields
- Data types
- Validation rules
- Message structures

---

# SOAP and WSDL

SOAP services usually publish a:

```text
WSDL
```

which stands for:

```text
Web Services Description Language
```

---

# What is WSDL?

A WSDL is essentially:

```text
A contract for a SOAP API.
```

It describes:

- Available operations
- Request structures
- Response structures
- XML Schemas
- Service location

---

# Analogy

Imagine a restaurant.

SOAP is like receiving a detailed instruction manual that contains:

```text
All menu items

Exact format for ordering

Allowed options

Expected responses
```

Before you place an order.

That manual is similar to a WSDL.

---

# Example WSDL Information

A WSDL might define:

```text
Operations

GetCustomer()

CreateCustomer()

DeleteCustomer()
```

And exactly what XML structure is required for each operation.

---

# Why SOAP is Considered Heavyweight

Consider this simple information.

Data:

```text
Name = Sushant
```

JSON:

```json
{
  "name": "Sushant"
}
```

SOAP:

```xml
<soap:Envelope>

    <soap:Body>

        <GetUserResponse>

            <User>

                <Name>Sushant</Name>

            </User>

        </GetUserResponse>

    </soap:Body>

</soap:Envelope>
```

SOAP requires significantly more XML.

---

# SOAP Protocol Independence

SOAP is not limited to HTTP.

SOAP can theoretically work over:

- HTTP
- SMTP
- TCP
- Message Queues

REST typically uses:

```text
HTTP
```

almost exclusively.

---

# SOAP Security

SOAP includes extensive standards for:

```text
WS-Security
```

Features include:

- Encryption
- Digital signatures
- Message integrity
- Authentication

This made SOAP extremely popular in:

- Banking
- Insurance
- Government
- Enterprise systems

---

# Real-World SOAP Use Cases

SOAP is still common in:

- Banking systems
- Payment gateways
- Insurance systems
- Government systems
- Enterprise ERP integrations
- Legacy business applications

---

# SOAP vs REST

| Feature | SOAP | REST |
|----------|----------|----------|
| Type | Protocol | Architectural Style |
| Message Format | XML | Usually JSON |
| Strict Standard | ✅ Yes | ❌ No |
| Uses WSDL | ✅ Yes | ❌ No |
| Uses XSD | ✅ Common | Rare |
| Lightweight | ❌ No | ✅ Yes |
| Easy to Learn | ❌ No | ✅ Yes |
| Enterprise Usage | ✅ Heavy | Moderate |
| Modern Web APIs | Rare | ✅ Dominant |

---

# SOAP Request Flow

```text
Client
   ↓
HTTP Request
   ↓
SOAP XML Message
   ↓
SOAP Service
   ↓
Business Logic
   ↓
SOAP XML Response
   ↓
Client
```

---

# SOAP and REST Relationship

They solve the same problem:

```text
Application Communication
```

They simply use different approaches.

```text
SOAP
│
├── XML
├── WSDL
├── XSD
├── Strict Standards
└── Enterprise Focus


REST
│
├── HTTP
├── JSON
├── Simple URLs
├── Lightweight Messages
└── Web/Mobile Focus
```

---

# Mental Model

Think of SOAP as:

```text
A formal government form
```

Every field:

```text
Must exist
Must follow a format
Must follow specific rules
```

---

Think of REST as:

```text
A modern online form
```

Still structured.

Much simpler.

Much faster.

Much less paperwork.

---

# Evolution of Web Services

Historically:

```text
SOAP + XML
        ↓
Enterprise Standard
```

Later:

```text
REST + JSON
        ↓
Web Standard
```

Most new APIs today are REST APIs using JSON.

However, SOAP remains very important in large enterprise ecosystems.

---

# Key Takeaways

✅ SOAP stands for **Simple Object Access Protocol**

✅ SOAP and REST are two different types of **Web Services**

✅ SOAP is a protocol with strict standards

✅ SOAP messages are XML-based

✅ SOAP heavily uses XML Schema (XSD)

✅ SOAP services are commonly described using WSDL

✅ SOAP provides strong validation, contracts, and security

✅ SOAP is common in enterprise integrations

✅ SOAP is more structured but more complex than REST

### One-Line Summary

> SOAP is a protocol for building web services that uses XML, WSDL, and XML Schema to provide a highly structured, contract-driven, and secure way for applications to communicate over a network.