# API Authentication and Authorization

Many beginners confuse **Authentication** and **Authorization**.

A simple way to remember them is:

```text
Authentication
    =
Who are you?

Authorization
    =
What are you allowed to do?
```

---

# Why Do APIs Need Security?

Imagine a banking API.

Without security:

```http
GET /accounts
```

Anyone could access account information.

or

```http
DELETE /accounts/101
```

Anyone could delete accounts.

Clearly this is dangerous.

APIs need a way to:

1. Identify the caller
2. Decide what permissions they have

This is where Authentication and Authorization come in.

---

# Authentication

## What is Authentication?

Authentication is the process of verifying identity.

In simple terms:

> Authentication answers the question:
>
> **"Who are you?"**

---

# Real-Life Analogy

Imagine arriving at an airport.

Security asks:

```text
Who are you?
```

You show:

- Passport
- Boarding Pass
- Government ID

They verify your identity.

This is authentication.

---

# API Authentication Example

Suppose you call:

```http
GET /users/101
```

The API must first determine:

```text
Who is making this request?
```

---

# Without Authentication

Request:

```http
GET /users/101
```

Problem:

```text
Caller unknown
```

The API cannot trust the request.

---

# With Authentication

Request:

```http
GET /users/101
Authorization: Bearer abc123
```

The API receives a token.

The token acts like:

```text
Digital Identity Card
```

The API verifies the token and identifies the caller.

---

# Authentication Flow

```text
Client
   ↓
Login
   ↓
Authentication System
   ↓
Token Issued
   ↓
Client Stores Token
   ↓
Future API Requests
   ↓
Token Included
   ↓
Identity Verified
```

---

# Authentication Result

After successful authentication, the server knows:

```text
User = Sushant
```

or

```text
Application = MobileApp123
```

Identity is now established.

---

# Authentication Does NOT Grant Permissions

Authentication only proves identity.

Example:

```text
I know who you are.
```

It does NOT mean:

```text
You can do anything you want.
```

That's authorization.

---

# Authorization

## What is Authorization?

Authorization determines what actions a caller may perform.

In simple terms:

> Authorization answers the question:
>
> **"What are you allowed to do?"**

---

# Real-Life Analogy

Suppose you work in an office.

Security authenticates you:

```text
Yes, this is Sushant.
```

Now authorization begins.

Can Sushant access:

```text
Office Floor?
```

Maybe yes.

---

Can Sushant access:

```text
CEO's Office?
```

Maybe no.

---

Identity is known.

Permissions are being evaluated.

---

# API Authorization Example

Request:

```http
DELETE /users/101
Authorization: Bearer abc123
```

Authentication:

```text
Caller = Sushant
```

Authorization:

```text
Can Sushant delete users?
```

---

Possible result:

```text
No
```

Response:

```http
403 Forbidden
```

---

# Authentication vs Authorization

| Authentication | Authorization |
|---------------|---------------|
| Who are you? | What can you do? |
| Identity verification | Permission verification |
| Happens first | Happens second |
| Login related | Access control related |
| Token validation | Permission checks |

---

# Complete Security Flow

```text
Request Arrives
       ↓
Authentication
       ↓
Who are you?
       ↓
Authorization
       ↓
What can you do?
       ↓
Business Logic Executes
```

---

# Example: Banking API

Request:

```http
POST /transfer
```

Authentication:

```text
Identify User
```

Result:

```text
User = Sushant
```

---

Authorization:

```text
Can Sushant perform transfers?
```

Result:

```text
Yes
```

---

Business Logic:

```text
Process Transfer
```

---

# Common Authentication Methods

APIs use several authentication mechanisms.

---

# 1. Basic Authentication

Client sends:

```text
Username
Password
```

Example:

```http
Authorization: Basic abc123
```

The header contains encoded credentials.

---

## Drawback

Credentials may be sent frequently.

Modern APIs rarely use this approach directly.

---

# 2. API Keys

The caller receives a unique key.

Example:

```http
X-API-Key: 12345ABCDE
```

The API identifies the caller using the key.

---

## Common Use Cases

- Weather APIs
- Public APIs
- Internal applications

---

# Example

```http
GET /weather

X-API-Key: ABC123
```

---

# 3. Token-Based Authentication

Most modern APIs use tokens.

Example:

```http
Authorization: Bearer eyJ123...
```

The token contains identity information.

The API validates the token.

---

## Advantages

✅ Secure

✅ Scalable

✅ Stateless

✅ Widely supported

---

# Authentication Token Flow

```text
User Login
     ↓
Credentials Verified
     ↓
Token Issued
     ↓
Token Stored
     ↓
API Requests
     ↓
Token Sent
     ↓
Token Validated
```

---

# JWT (JSON Web Token)

One of the most common token formats.

Example:

```text
eyJhbGciOi...
```

Usually sent through:

```http
Authorization: Bearer <token>
```

JWT commonly contains:

```text
User ID
Roles
Permissions
Expiration Time
```

---

# Authorization Models

Once identity is known, permissions must be evaluated.

---

# Role-Based Access Control (RBAC)

Users are assigned roles.

Example:

```text
Admin
Manager
Employee
```

Permissions come from the role.

---

## Example

Admin:

```text
Create User
Delete User
View User
```

Employee:

```text
View User
```

only.

---

# RBAC Example

User:

```text
Sushant
```

Role:

```text
Employee
```

Request:

```http
DELETE /users/101
```

Authorization result:

```text
Denied
```

because employees cannot delete users.

---

# OAuth 2.0

OAuth is a widely used authorization framework.

Examples:

```text
Login with Google
Login with Microsoft
Login with GitHub
```

OAuth allows applications to:

```text
Access resources
without exposing user passwords.
```

---

# Example

You click:

```text
Sign In With Google
```

Google authenticates you and issues tokens.

The application uses those tokens for authorization.

---

# Authentication vs Authorization in an API Call

Request:

```http
DELETE /users/101
Authorization: Bearer xyz123
```

---

## Step 1: Authentication

Validate token.

Determine:

```text
User = Sushant
```

---

## Step 2: Authorization

Check permissions.

```text
Can User Delete Users?
```

---

## Step 3: Business Logic

If authorized:

```text
Delete User
```

Otherwise:

```http
403 Forbidden
```

---

# Common HTTP Status Codes

## Authentication Failure

```http
401 Unauthorized
```

Meaning:

```text
Identity cannot be verified.
```

Examples:

- Missing token
- Invalid token
- Expired token

---

## Authorization Failure

```http
403 Forbidden
```

Meaning:

```text
Identity is known
but permissions are insufficient.
```

Examples:

- Insufficient privileges
- Access denied
- Restricted operation

---

# Visual Flow

```text
Client
   ↓
API Request
   ↓
Authentication
   ↓
Who Are You?
   ↓
Authorization
   ↓
What Can You Do?
   ↓
Business Logic
   ↓
Response
```

---

# Real-World Example

Imagine Microsoft 365.

Authentication:

```text
Are you Sushant?
```

You sign in with your account.

---

Authorization:

```text
Can Sushant access this file?
```

Permissions are checked.

---

Only then is access granted.

---

# Easy Memory Trick

Suppose you arrive at a company office.

Authentication:

```text
Show ID Card
```

Result:

```text
You are Sushant.
```

Authorization:

```text
Can Sushant enter the Server Room?
```

Result:

```text
Yes or No
```

---

# Key Takeaways

✅ Authentication verifies identity

✅ Authorization verifies permissions

✅ Authentication answers:

```text
Who are you?
```

✅ Authorization answers:

```text
What are you allowed to do?
```

✅ Authentication occurs before authorization

✅ Modern APIs commonly use:

- API Keys
- Bearer Tokens
- JWT
- OAuth

✅ Common security-related status codes:

```http
401 Unauthorized
```

Identity cannot be verified.

```http
403 Forbidden
```

Identity verified, but permission denied.

### One-Line Summary

> Authentication determines who is making an API request, while authorization determines what actions that authenticated caller is allowed to perform.