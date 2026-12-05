# REST (Representational State Transfer)

Before understanding REST, it is important to understand where it fits in the API world.

---

# Where REST Fits

```text
API
│
├── Local APIs
│
└── Web Services
      │
      ├── SOAP
      └── REST
```

REST and SOAP are two different approaches for building Web Services.

Both solve the same problem:

```text
Allow applications to communicate over a network.
```

But they do so differently.

---

# What is REST?

**REST** stands for:

```text
Representational State Transfer
```

REST is not a protocol.

REST is an:

```text
Architectural Style
```

In simple terms:

> REST is a set of design principles for building web services using HTTP.

---

# Simple Definition

A REST API exposes resources through URLs and uses HTTP methods to perform operations on those resources.

---

# REST's Core Idea

Everything is treated as a resource.

Examples:

```text
User
Order
Product
Customer
Movie
Book
```

Each resource gets a URL.

Examples:

```text
/users
/orders
/products
/customers
```

---

# Resource Examples

Imagine an e-commerce website.

Resources:

```text
Users
Products
Orders
```

Possible REST URLs:

```text
/users
/products
/orders
```

Specific resources:

```text
/users/101
/products/500
/orders/2000
```

---

# REST Uses HTTP Methods

REST relies heavily on standard HTTP methods.

| HTTP Method | REST Action |
|-------------|------------|
| GET | Read |
| POST | Create |
| PUT | Replace |
| PATCH | Update |
| DELETE | Delete |

---

# Example: Users Resource

## Get All Users

```http
GET /users
```

Meaning:

```text
Retrieve all users.
```

---

## Get One User

```http
GET /users/101
```

Meaning:

```text
Retrieve user 101.
```

---

## Create User

```http
POST /users
```

Body:

```json
{
    "name": "Sushant"
}
```

Meaning:

```text
Create a new user.
```

---

## Replace User

```http
PUT /users/101
```

Meaning:

```text
Replace user 101.
```

---

## Update User

```http
PATCH /users/101
```

Meaning:

```text
Partially update user 101.
```

---

## Delete User

```http
DELETE /users/101
```

Meaning:

```text
Delete user 101.
```

---

# REST Uses URLs to Identify Resources

SOAP often focuses on operations.

Example:

```text
CreateCustomer()
GetCustomer()
DeleteCustomer()
```

REST focuses on resources.

Instead:

```text
/customer
```

combined with:

```text
GET
POST
PUT
DELETE
```

determines the action.

---

# REST Resource Mental Model

```text
Resource
    ↓
URL

Action
    ↓
HTTP Method
```

Example:

```text
/users/101
```

plus

```text
GET
```

means:

```text
Retrieve User 101
```

---

# REST Uses JSON Most Commonly

Modern REST APIs typically exchange JSON.

Request:

```json
{
    "name": "Sushant",
    "city": "Bangalore"
}
```

Response:

```json
{
    "id": 101,
    "name": "Sushant"
}
```

---

# REST and HTTP

REST is built around HTTP.

REST extensively uses:

```text
URLs
HTTP Methods
Headers
Status Codes
```

Examples:

```http
GET /users/101
```

```http
POST /orders
```

```http
DELETE /products/50
```

---

# REST Request Example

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

---

# REST Response Example

```http
HTTP/1.1 201 Created
```

```json
{
    "orderId": 12345,
    "status": "Created"
}
```

---

# REST and Statelessness

One of REST's most important principles:

```text
Stateless Communication
```

Each request must contain everything the server needs.

Example:

```http
GET /users/101
Authorization: Bearer abc123
```

The server should not rely on information from previous requests.

---

# REST Constraints

REST is based on several design constraints.

You don't need to memorize them immediately, but it's useful to know them.

---

## 1. Client-Server Architecture

Separate:

```text
Client
```

from

```text
Server
```

Example:

```text
Mobile App
        ↓
REST API
```

---

## 2. Stateless

Each request should be independent.

```text
Request 1
```

does not automatically affect:

```text
Request 2
```

---

## 3. Uniform Interface

Use consistent URL patterns and HTTP methods.

Example:

```text
GET /users

POST /users

GET /users/101

DELETE /users/101
```

---

## 4. Cacheable

Responses may be cached.

Example:

```text
Product Catalog
```

which doesn't change frequently.

---

## 5. Layered System

A client may communicate through:

```text
Load Balancer
      ↓
API Gateway
      ↓
REST API
      ↓
Database
```

without knowing the internal architecture.

---

# REST Resource Design Example

Suppose we manage books.

Resources:

```text
/books
```

Operations:

---

## Get All Books

```http
GET /books
```

---

## Get One Book

```http
GET /books/101
```

---

## Create Book

```http
POST /books
```

---

## Update Book

```http
PATCH /books/101
```

---

## Delete Book

```http
DELETE /books/101
```

Notice:

```text
Same Resource

Different HTTP Methods
```

---

# SOAP vs REST Philosophy

SOAP focuses on:

```text
Operations
```

Example:

```text
CreateCustomer()
DeleteCustomer()
GetCustomer()
```

---

REST focuses on:

```text
Resources
```

Example:

```text
/customer
```

combined with:

```text
GET
POST
PUT
DELETE
```

---

# SOAP vs REST Example

## SOAP

```xml
<GetCustomer>

    <CustomerId>101</CustomerId>

</GetCustomer>
```

Operation-oriented.

---

## REST

```http
GET /customers/101
```

Resource-oriented.

---

# SOAP vs REST Comparison

| Feature | SOAP | REST |
|----------|----------|----------|
| Type | Protocol | Architectural Style |
| Message Format | XML | Usually JSON |
| Communication Style | Operation-Oriented | Resource-Oriented |
| Uses HTTP Methods | Limited | Core Concept |
| Uses URLs as Resources | Not Primary | Core Concept |
| Learning Curve | Higher | Lower |
| Payload Size | Larger | Smaller |
| Modern Web APIs | Rare | Very Common |
| Enterprise Legacy Systems | Common | Less Common |

---

# Why REST Became So Popular

REST aligned perfectly with the web.

It naturally uses:

```text
HTTP
URLs
JSON
Status Codes
Headers
```

Developers found REST:

✅ Simpler

✅ Faster

✅ Easier to understand

✅ Easier to consume

✅ Better suited for mobile and web applications

---

# Real-World REST APIs

Examples include:

- GitHub API
- Spotify API
- OpenAI API
- Azure REST APIs
- Google APIs
- Most modern SaaS APIs

---

# REST Request Flow

```text
Client
   ↓
HTTP Request
   ↓
REST Endpoint
   ↓
Business Logic
   ↓
Database
   ↓
HTTP Response
   ↓
Client
```

---

# REST and JSON Relationship

A very common misconception:

```text
REST = JSON
```

This is not entirely true.

REST can technically return:

```text
JSON
XML
HTML
Plain Text
```

However:

```text
REST + JSON
```

is by far the most common combination today.

---

# Mental Model

Think of REST as managing resources.

```text
Resource:
Customer
```

Actions:

```text
GET Customer

Create Customer

Update Customer

Delete Customer
```

All performed through:

```text
HTTP Methods
```

and

```text
Resource URLs
```

---

# Evolution of API Architectures

```text
SOAP + XML
        ↓
Enterprise Web Services

REST + JSON
        ↓
Modern Web APIs
```

---

# Key Takeaways

✅ REST stands for **Representational State Transfer**

✅ REST is an **Architectural Style**, not a protocol

✅ REST and SOAP are two different types of **Web Services**

✅ REST treats everything as a **Resource**

✅ Resources are identified using URLs

✅ REST uses standard HTTP methods:

- GET
- POST
- PUT
- PATCH
- DELETE

✅ REST APIs commonly use JSON

✅ REST is stateless

✅ REST is the dominant style used by modern APIs

### One-Line Summary

> REST is an architectural style for building web services that treats data as resources identified by URLs and uses standard HTTP methods such as GET, POST, PUT, PATCH, and DELETE to operate on those resources.