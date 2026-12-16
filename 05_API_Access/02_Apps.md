# Applications (Apps) in the Context of APIs

Before learning OAuth, API Integrations, and Enterprise Architectures, it is important to understand:

> What exactly is an Application (App)?

In API discussions, applications are the systems that send requests and receive responses.

---

# What is an Application?

An application is simply:

```text
A software program
that performs a useful task.
```

Examples:

- WhatsApp
- Instagram
- Amazon
- Gmail
- Spotify
- Microsoft Word
- Banking Apps
- Company Internal Software

---

# Applications and APIs

Applications rarely work alone.

They constantly communicate with:

- Other applications
- Databases
- Cloud services
- Third-party APIs

Example:

```text
Weather App
      ↓
Weather API
      ↓
Weather Service
```

The app is consuming an API.

---

# Application and API Relationship

Recall our API model:

```text
Interface (I)
      ↓
Program (P)
      ↓
Application (A)
```

Now let's look at things from another perspective.

An application can be:

```text
API Consumer
```

or

```text
API Provider
```

or both.

---

## API Consumer

Example:

```text
Mobile App
      ↓
Google Maps API
```

The mobile app consumes APIs.

---

## API Provider

Example:

```text
Amazon API
```

Amazon exposes APIs for others to use.

---

## Both

Example:

```text
Uber App
      ↓
Calls Google Maps API

Uber App
      ↓
Exposes Uber APIs
```

Many modern applications are both consumers and providers.

---

# Major Application Types

Applications are commonly divided into:

```text
1. Desktop Applications

2. Web Applications

3. Mobile Applications

4. Progressive Web Applications (PWAs)

5. Backend Applications / Services

6. Enterprise Applications
```

Let's understand each.

---

# 1. Desktop Applications

Installed directly on a computer.

Examples:

- Microsoft Word
- Excel
- Photoshop
- VS Code
- SQL Server Management Studio

---

## Characteristics

```text
Installed locally

Runs on operating system

Uses local CPU and RAM
```

---

## Architecture

```text
Desktop App
      ↓
API Calls
      ↓
Backend Service
```

Modern desktop applications frequently call APIs.

Example:

```text
VS Code
      ↓
GitHub API
```

---

# Native Applications

Many desktop and mobile applications are called:

```text
Native Applications
```

A native application is built specifically for a particular platform.

Examples:

```text
Windows Application

macOS Application

Android Application

iOS Application
```

---

## Example

Android:

```text
WhatsApp Android App
```

Built specifically for Android.

---

iOS:

```text
WhatsApp iPhone App
```

Built specifically for iOS.

---

# Native Apps Advantages

✅ High performance

✅ Full device access

✅ Better user experience

✅ Camera access

✅ GPS access

✅ Notifications

---

# Native Apps Disadvantages

❌ Different codebase per platform

Example:

```text
Android Code

iOS Code
```

may need separate development efforts.

---

# 2. Web Applications

A Web Application runs through a browser.

Examples:

- Gmail
- Amazon
- LinkedIn
- Facebook
- Microsoft 365 Web Apps

---

# How Web Apps Work

```text
Browser
     ↓
HTTP Requests
     ↓
Web Server
     ↓
Database
```

---

## Examples

You visit:

```text
https://www.amazon.com
```

Browser:

```text
Client
```

Amazon servers:

```text
Backend Application
```

---

# Web App Architecture

```text
Browser
      ↓
REST API
      ↓
Backend Application
      ↓
Database
```

Notice:

```text
APIs are everywhere.
```

---

# Web App Advantages

✅ No installation

✅ Platform independent

✅ Easy updates

✅ Accessible from anywhere

---

# Disadvantages

❌ Internet usually required

❌ Limited device integration

❌ Lower performance than native apps in some cases

---

# 3. Mobile Applications

Applications installed on:

```text
Android

iOS
```

Examples:

- WhatsApp
- Uber
- Spotify
- Instagram

---

# Mobile API Architecture

```text
Mobile App
      ↓
HTTPS Request
      ↓
REST API
      ↓
Database
```

Every time you:

```text
Open Instagram

Refresh Feed

Send Message

Upload Photo
```

multiple API calls happen behind the scenes.

---

# Mobile Apps Are Usually API Consumers

Example:

```text
Instagram App
      ↓
Instagram APIs
```

The mobile app interacts with backend services through APIs.

---

# 4. Progressive Web Applications (PWA)

A PWA is a hybrid between:

```text
Web App
```

and

```text
Mobile App
```

---

# Characteristics

Runs in browser.

Can often:

✅ Work offline

✅ Be installed

✅ Send notifications

✅ Use device features

---

Examples:

```text
Twitter PWA

Starbucks PWA

Pinterest PWA
```

---

# PWA Architecture

```text
Browser
     ↓
REST APIs
     ↓
Backend Services
```

Similar to web apps but with enhanced capabilities.

---

# 5. Backend Applications / Services

These applications are not used directly by humans.

Instead:

```text
Application
      ↓
Application
```

communication occurs.

---

## Example

```text
Order Service
      ↓
Payment Service
      ↓
Shipping Service
```

Each may expose APIs.

---

# Microservices

Modern systems often split functionality into:

```text
Small Services
```

instead of one giant application.

Example:

```text
E-Commerce Platform
        │
        ├── User Service
        ├── Product Service
        ├── Cart Service
        ├── Payment Service
        └── Shipping Service
```

Each service communicates through APIs.

---

# 6. Enterprise Applications

Large organizations often run:

- SAP
- Salesforce
- Oracle ERP
- Workday
- ServiceNow

These are enterprise applications.

---

# Enterprise Integration Architecture

```text
SAP
   ↓
SOAP API

CRM
   ↓
REST API

Warehouse System
   ↓
Message Queue

Database
```

Complex integrations often involve many APIs.

---

# Single-Page Applications (SPA)

Modern web applications increasingly use:

```text
SPA
```

meaning:

```text
Single Page Application
```

Examples:

- Gmail
- Outlook Web
- Netflix
- LinkedIn

---

# Traditional Website

```text
Click Link
     ↓
Entire Page Reloads
```

---

# SPA

```text
Click Button
      ↓
API Request
      ↓
Update Part Of Page
```

without refreshing the entire website.

---

# SPA Architecture

```text
Browser
     ↓
JavaScript Application
     ↓
REST APIs
     ↓
Backend Services
```

---

# Thick Client vs Thin Client

---

## Thin Client

Most work happens on the server.

Example:

```text
Traditional Web Application
```

```text
Browser
     ↓
Server does most work
```

---

## Thick Client

More work happens on the client.

Example:

```text
Modern SPA
Desktop Software
Mobile Apps
```

```text
Client performs significant processing
```

---

# API View of Applications

From an API perspective:

```text
Native App
      ↓
API

Web App
      ↓
API

Mobile App
      ↓
API

Backend Service
      ↓
API
```

Ultimately:

```text
Applications communicate
through APIs.
```

---

# How Applications Communicate

Typical modern architecture:

```text
React Web App
        ↓
REST API
        ↓
User Service
        ↓
Database
```

or

```text
Mobile App
       ↓
REST API
       ↓
Backend Service
```

or

```text
Service A
      ↓
API
      ↓
Service B
```

---

# Comparison of Application Types

| Type | Installed? | Browser Needed? | API Usage |
|--------|--------|--------|--------|
| Desktop App | Yes | No | Common |
| Native Mobile App | Yes | No | Extensive |
| Web App | No | Yes | Extensive |
| PWA | Optional | Yes | Extensive |
| Backend Service | No | No | Constant |
| Enterprise Application | Usually | Depends | Extensive |

---

# Modern Reality

Today, almost every application is API-driven.

Examples:

```text
Netflix
    ↓
APIs

Uber
    ↓
APIs

Spotify
    ↓
APIs

Instagram
    ↓
APIs
```

The user interacts with the application.

The application interacts with APIs.

---

# Mental Model

```text
User
   ↓
App
   ↓
API
   ↓
Backend System
   ↓
Database
```

The app acts as a client.

The API acts as the interface.

The backend performs the business logic.

---

# Key Takeaways

✅ An application is software that performs useful work

✅ Applications may consume APIs, provide APIs, or both

✅ Major application types include:

- Desktop Applications
- Native Applications
- Web Applications
- Mobile Applications
- Progressive Web Applications (PWAs)
- Backend Services
- Enterprise Applications

✅ Modern applications are heavily API-driven

✅ Mobile apps, web apps, and backend services communicate through APIs

✅ Most modern systems are composed of multiple applications integrating with one another

### One-Line Summary

> In modern software architecture, applications of all types (desktop, web, mobile, enterprise, and backend services) communicate with each other through APIs, making APIs the primary mechanism for software integration and interoperability.