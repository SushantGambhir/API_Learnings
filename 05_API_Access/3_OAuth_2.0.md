# OAuth 2.0: Detailed Notes

> OAuth 2.0 is an **authorization framework** for giving an application limited access to protected resources without sharing the resource owner's password with that application.

## 1. Why OAuth 2.0 Exists

Imagine **PhotoEditor** wants to read photos in your **Google Photos** account. Giving PhotoEditor your Google password would grant excessive access and expose a sensitive credential. Instead, OAuth enables PhotoEditor to request limited authorization, receive an **access token**, and use that token to call the photos API.

**Key distinction:** OAuth 2.0 is primarily about **authorization** (what an application may access), not confirming a user's identity. **OpenID Connect (OIDC)** provides a standardized authentication layer on top of OAuth 2.0.

---

## 2. Four OAuth Roles

| Role | Meaning | Example |
|---|---|---|
| **Resource Owner** | Entity that controls access to a protected resource | You, who control your photos |
| **Client** | Application requesting access | PhotoEditor |
| **Authorization Server** | Obtains/determines authorization and issues tokens | Google's authorization infrastructure |
| **Resource Server** | Hosts protected resources and accepts valid access tokens | The Google Photos API |

A **Client** can be a browser application, mobile app, desktop program, backend service, or automation script. The Authorization Server and Resource Server may be separate systems.

---

## 3. Vocabulary You Must Know

### Protected resource

Data or functionality requiring authorization, such as photos, emails, calendar events, or private API data.

### Authorization request

The Client initiates a request to the Authorization Server, usually using the user's browser, specifying its identity, requested **scope**, redirect URI, and response type.

Illustrative authorization URL (not a real Google endpoint):

```text
https://auth.example.com/authorize?response_type=code&client_id=photoeditor123&redirect_uri=https%3A%2F%2Fphotoeditor.example.com%2Fcallback&scope=photos.read&state=RANDOM_STATE&code_challenge=CHALLENGE&code_challenge_method=S256
```

| Parameter | Purpose |
|---|---|
| `response_type=code` | Request an authorization code |
| `client_id` | Identify the Client application |
| `redirect_uri` | Where the browser returns after authorization |
| `scope` | Permissions requested |
| `state` | Bind the response to the initiating request and help prevent attacks |
| `code_challenge` | PKCE value derived from a secret verifier |
| `code_challenge_method=S256` | Use SHA-256-based PKCE |

### Authorization grant

A credential representing authorization that the Client can use to obtain an access token. With the **Authorization Code grant**, the credential is an **authorization code**. Other grant types work differently.

### Authorization code

A **short-lived, single-use code** that the Client exchanges at the token endpoint. A code is **not** an API access token.

### Access token

A credential presented to the Resource Server to request protected data or actions. Tokens can be opaque strings or structured formats such as JWT. Their lifetime, permitted scopes, and intended audience matter.

### Scope

A named permission, such as the illustrative `photos.read` or `photos.write`. Granting a scope does not override resource ownership and other access-control rules. Request only scopes needed for the task.

### Refresh token

A credential presented **only to the Authorization Server** to request a new access token. Not all flows issue refresh tokens; they can expire, be revoked, or be rotated.

---

## 4. Three Important Endpoints

| Endpoint | Hosted by | Purpose |
|---|---|---|
| **Authorization endpoint** | Authorization Server | Browser-based user authorization |
| **Token endpoint** | Authorization Server | Exchange a grant or refresh token for access tokens |
| **Redirect URI/callback** | Client | Receive authorization response through browser redirect |

The **Resource Server's API endpoint** is separate: that is where the Client actually requests photos or other protected data.

---

## 5. Authorization Code + PKCE: Complete Example

**Scenario:** You choose “Import photos from Google” inside PhotoEditor.

1. **Registration:** PhotoEditor is registered with the authorization provider and gets a `client_id` and authorized redirect URI. Confidential Clients additionally have an authentication mechanism.
2. **Request:** PhotoEditor generates a fresh PKCE `code_verifier`, derives a `code_challenge`, associates a secure `state` with your session, and redirects your browser to the authorization endpoint.
3. **Authentication:** The provider authenticates you if necessary. This happens with the provider, not PhotoEditor.
4. **Authorization:** The provider obtains or determines whether PhotoEditor may access the requested photos. A consent screen may appear.
5. **Redirect:** Your browser goes back to PhotoEditor's registered callback with `code=...` and `state=...`.
6. **Validation:** PhotoEditor checks the response matches its initiating request, including state as applicable.
7. **Exchange:** PhotoEditor sends the authorization code and original PKCE verifier to the **token endpoint**.
8. **Token issuance:** The server checks the code, Client binding, redirect URI and PKCE proof, and issues an access token if valid. A refresh token may also be issued.
9. **API request:** PhotoEditor sends the access token to the **Resource Server** (photos API).
10. **Access decision:** The Resource Server checks token validity, audience, scope and resource authorization, then returns permitted photos or an error.

### Illustrative code exchange

```http
POST /token HTTP/1.1
Host: auth.example.com
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&code=ONE_TIME_CODE&redirect_uri=https%3A%2F%2Fphotoeditor.example.com%2Fcallback&client_id=photoeditor123&code_verifier=ORIGINAL_RANDOM_VERIFIER
```

A confidential Client additionally authenticates according to its configured method.

### Illustrative token response

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{
  "access_token": "EXAMPLE_ACCESS_TOKEN",
  "token_type": "Bearer",
  "expires_in": 3600,
  "scope": "photos.read",
  "refresh_token": "EXAMPLE_REFRESH_TOKEN"
}
```

`expires_in` is seconds. The values and lifetime here are illustrations, not universal defaults.

### Using the access token

```http
GET /photos HTTP/1.1
Host: photos.example.com
Authorization: Bearer EXAMPLE_ACCESS_TOKEN
```

The **Resource Server** receives this request, not the Authorization Server.

---

## 6. PKCE (Proof Key for Code Exchange)

PKCE (pronounced *pixy*) helps prevent an intercepted authorization code from being exchanged by a different party.

- The Client first creates a cryptographically secure random **`code_verifier`**.
- It derives the **`code_challenge`** using `BASE64URL(SHA256(code_verifier))`.
- It includes the challenge in the initial authorization request but keeps the verifier private.
- In the token request, it includes the original verifier.
- The Authorization Server repeats the transformation and checks it matches the saved challenge.

**Use `S256`.** PKCE is required for public Clients under current OAuth security best practice and recommended for confidential Clients too. It supplements, rather than replaces, applicable Client authentication.

---

## 7. Access Tokens, Bearer Tokens, and Refresh Tokens

### Bearer token

```http
Authorization: Bearer EXAMPLE_ACCESS_TOKEN
```

A bearer token is usable by its possessor, within its validity and authorization restrictions. Treat it like a secret: use HTTPS, avoid putting it in URLs or logs, and store it securely.

### Refreshing a token

```http
POST /token HTTP/1.1
Host: auth.example.com
Content-Type: application/x-www-form-urlencoded

grant_type=refresh_token&refresh_token=EXAMPLE_REFRESH_TOKEN
```

Applicable Client authentication is additionally supplied. If valid, the server may issue a replacement access token and possibly rotate the refresh token.

| Access token | Refresh token |
|---|---|
| Sent to Resource Server | Sent to Authorization Server |
| Used to access protected APIs | Used to get new access tokens |
| Usually shorter-lived | Often longer-lived |
| Must be protected | Must be protected especially carefully |

---

## 8. Main Grant Types

| Grant type | Typical scenario | Modern guidance |
|---|---|---|
| **Authorization Code + PKCE** | User-authorized web, mobile and desktop clients | Recommended |
| **Client Credentials** | Backend service accessing an API as itself | Appropriate for machine-to-machine use |
| **Device Authorization** | Smart TVs or devices with limited input | Appropriate for supported devices |
| **Implicit** | Legacy browser apps | Avoid for new deployments |
| **Resource Owner Password Credentials** | Legacy cases where a Client collects the user's password | **MUST NOT be used** under RFC 9700 |

### Client Credentials example

A scheduled Python ETL job needs to access a company API, with no interactive user.

```http
POST /token HTTP/1.1
Host: auth.example.com
Authorization: Basic BASE64_ENCODED_CLIENT_CREDENTIALS
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials&scope=data.read
```

The Authorization Server authenticates the **Client application** itself, issues an access token, and the ETL job calls the Resource Server. Client Credentials normally does not involve a Resource Owner's interactive consent screen or a refresh token.

---

## 9. Public vs Confidential Clients

| Public Client | Confidential Client |
|---|---|
| Cannot reliably protect a shared secret | Can secure authentication credentials |
| Examples: installed mobile apps, browser-distributed JavaScript | Examples: properly secured server-side services |
| Uses PKCE for Authorization Code flow | Uses Client authentication and should also use PKCE |

- **Client ID:** Public identifier for the application, not an access credential.
- **Client Secret:** A confidential Client credential; never embed it in a public/mobile application or GitHub repository.
- **Resource Owner password:** Belongs to the user; is **not** the Client Secret.

---

## 10. Access Token vs JWT vs ID Token

**OAuth** is a framework, whereas **JWT** is a token format.

- **Opaque access token:** The string does not expose its authorization information directly to the Client.
- **JWT access token:** Structured token with claims, often signed; a readable JWT is *not necessarily encrypted*.
- **ID token (OpenID Connect):** Informs the Client about the user's authentication and identity claims. It is not a substitute for an API access token.

| Item | Purpose | Intended recipient |
|---|---|---|
| Access token | Access protected resource | Resource Server |
| Refresh token | Obtain new access token | Authorization Server |
| ID token | Communicate authentication information under OIDC | Client |

Example JWT claims (illustrative):

```json
{
  "iss": "https://auth.example.com",
  "sub": "user123",
  "aud": "https://api.example.com",
  "exp": 1730000000,
  "scope": "photos.read"
}
```

A Resource Server must validate tokens properly; simply decoding a JWT does **not** verify it.

---

## 11. Authentication vs Authorization vs OIDC

| Topic | Question answered |
|---|---|
| **Authentication** | Who are you? |
| **Authorization** | What may you access? |
| **OAuth 2.0** | How can Client obtain limited authorization to access a resource? |
| **OpenID Connect (OIDC)** | How can a Client verify a user's authentication using a standard protocol built on OAuth? |

**“Sign in with Google”** typically uses OIDC for identity, while permission to call Google APIs uses OAuth access tokens.

---

## 12. Common Errors

| Error | Typical significance |
|---|---|
| `access_denied` | Authorization was denied |
| `invalid_grant` | Grant is invalid, expired, reused or otherwise unacceptable |
| `invalid_client` | Client authentication failed |
| `invalid_scope` | Requested scope is invalid or unsupported |
| HTTP `401` from Resource Server | Token missing, invalid or expired (depending on context) |
| HTTP `403` from Resource Server | Authenticated request lacks required permission (depending on context) |

OAuth error responses and Resource Server HTTP response details vary by flow, endpoint, and applicable specifications.

---

## 13. Security Checklist

1. Use **HTTPS** for OAuth communication.
2. Use **Authorization Code + PKCE** for user-facing applications.
3. Generate fresh PKCE verifiers; prefer `S256`.
4. Validate redirect URIs and authorization responses; protect against CSRF and code injection.
5. Ask for the smallest scopes needed.
6. Validate token issuer, intended audience, expiration, signature or introspection outcome, and authorization claims as applicable.
7. Keep access tokens, refresh tokens and Client Secrets out of logs and public repositories.
8. Secure refresh tokens; public Clients need sender-constrained refresh tokens or rotation under RFC 9700.
9. Handle expiry, withdrawal of consent, failed authentication and revocation.
10. Avoid Implicit and never use the Resource Owner Password Credentials grant for new implementations.

---

## 14. Final Mental Model

**PhotoEditor scenario:**

1. **Resource Owner (you)** controls protected photos.
2. **Client (PhotoEditor)** requests `photos.read` scope.
3. **Authorization Server** authenticates you as needed and obtains/determines permission.
4. **Authorization Code** returns to PhotoEditor's callback.
5. PhotoEditor exchanges the code + **PKCE verifier** at the **Token Endpoint**.
6. Authorization Server issues an **Access Token**.
7. PhotoEditor calls the **Resource Server (photos API)** carrying the token.
8. Resource Server validates authorization before returning photos.
9. A **Refresh Token**, if issued, can help PhotoEditor obtain another access token later.

> **Remember:** Authorization code = temporary exchange credential. Access token = credential for the API. Refresh token = credential for getting a new access token. Scope = permitted operations. OIDC ID token = authentication information for the Client.

---

## Official References

- [RFC 6749: OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749.html)
- [RFC 6750: Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750.html)
- [RFC 7636: PKCE](https://www.rfc-editor.org/rfc/rfc7636.html)
- [RFC 8628: Device Authorization Grant](https://www.rfc-editor.org/rfc/rfc8628.html)
- [RFC 9700: OAuth 2.0 Security Best Current Practice](https://www.rfc-editor.org/rfc/rfc9700.html)
