# TryHackMe — Web Application Overview (Consolidated Room Study)

- **Study dates recorded:** 2026-12-27 to 2026-12-29
- **Platform:** TryHackMe study track
- **Room/topic recorded in the study history:** Web Application Overview
- **Record type:** One consolidated room-study document covering the web-application topics discussed across the related chats
- **Architecture quiz:** 6/6
- **HTTP quiz:** 5/5
- **Request-body quiz:** Answers submitted; score not recorded
- **Room completion:** Not confirmed

> This is the single consolidated THM study record for the web-application topics covered in the related study chats. It records what was discussed and assessed. It does not claim that the official room was fully completed, that all platform tasks were solved, or that an exploit was performed.

## 1. Learning objectives

Understand how web applications work and identify the roles of the front end, back end, browser, web server, database, WAF, URLs, HTTP, request bodies, APIs, and browser security headers. Learn how these components relate to web application security.

## 2. Front end and back end

The **front end** is the browser-facing interface that presents content and handles user interaction.

| Technology | Role | Memory aid |
|---|---|---|
| HTML | Defines page structure and content | Structure |
| CSS | Controls appearance and layout | Style |
| JavaScript | Adds behavior and interactivity | Behavior |

The **back end** performs server-side processing. It may apply business rules, authenticate users, authorize actions, communicate with databases, and return responses.

Security principle: client-side code and controls can be inspected or changed by users. Hiding a button or disabling a field does not prevent a crafted request. Enforce validation and authorization on the server.

## 3. Browser, web server, database, and WAF

- **Browser:** A client application that requests, receives, and displays web content.
- **Web server:** Receives HTTP requests and serves responses or forwards requests to application components.
- **Back-end application:** Runs application logic and business rules.
- **Database:** Stores information such as accounts, products, orders, and messages. It should be accessed through controlled server-side logic.
- **WAF (Web Application Firewall):** Monitors HTTP traffic and may block or flag requests matching configured rules.

A WAF is an additional defensive layer. It does not replace secure code, input validation, authentication, or authorization.

### Simplified application flow

```text
User
  |
  v
Browser (Front End)
  | HTTP / HTTPS request
  v
Web Server / WAF
  |
  v
Back-End Application
  |
  v
Database
  |
  v
Back-End Application
  | HTTP / HTTPS response
  v
Browser displays the result
```

This is a simplified model; real architectures may include additional components.

## 4. URL structure

Example:

```text
https://example.com/products?category=books#reviews
```

| Component | Example | Meaning |
|---|---|---|
| Scheme | https | Protocol |
| Host | example.com | Server name |
| Path | /products | Requested resource or route |
| Query string | ?category=books | Parameters associated with the request |
| Fragment | #reviews | Document location or client-side reference |

### Query strings (?)

A query string begins with `?` and commonly contains key-value parameters. It is normally included in the HTTP request target and sent to the server. Users can modify it, so applications must treat it as untrusted input.

If a server builds database queries unsafely from user-controlled values, SQL injection may result. A query parameter alone does not prove that a vulnerability exists.

### Fragments (#)

A fragment begins with `#` and is normally processed by the browser. It is **not sent as part of the HTTP request to the server**.

JavaScript can read fragment data. If client-side code inserts that data into a page unsafely, it may cause DOM-based XSS. A fragment itself is not automatically dangerous; the risk depends on how the application uses it.

| Feature | Query string | Fragment |
|---|---|---|
| Typical use | Pass parameters | Identify a section or client-side state |
| Sent to server? | Yes, in the request target | No, normally excluded |
| Security concern | Unsafe server-side input handling, possibly SQL injection | Unsafe client-side use, potentially DOM XSS |

Memory aid: query strings go to the server; fragments are normally handled by the browser.

## 5. HTTP and HTTPS

HTTP (Hypertext Transfer Protocol) is an application-layer request-response protocol used by clients and servers.

HTTPS is HTTP protected by TLS. TLS helps protect confidentiality and integrity in transit and helps authenticate the server when certificate validation succeeds. HTTPS does not guarantee that the application itself is secure.

A request travels from client to server. A response travels from server to client.

## 6. HTTP request structure

An HTTP request commonly contains:

1. Request line / start line: method, target path, and HTTP version (in HTTP/1.x).
2. Headers: request metadata.
3. Blank line: separates headers from the optional body.
4. Body: optional submitted data.

Example:

```http
POST /login HTTP/1.1
Host: example.com
Content-Type: application/x-www-form-urlencoded

username=alex&password=example
```

The method is POST, the target is /login, Host identifies the requested host, Content-Type describes the body, and the body contains submitted fields. This is an educational example; never save real credentials in notes.

## 7. HTTP response structure

A response commonly contains:

1. Status line: HTTP version, status code, and reason phrase (in HTTP/1.x).
2. Headers: response metadata.
3. Blank line: separates headers from the optional body.
4. Body: returned content, if any.

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/html

<h1>Welcome</h1>
```

200 OK indicates success.

## 8. HTTP methods

| Method | Typical purpose |
|---|---|
| GET | Retrieve a resource |
| POST | Submit data or request an operation |
| PUT | Create or replace a resource at a specified URI, depending on the API |
| PATCH | Apply a partial update |
| DELETE | Request deletion |
| HEAD | Retrieve headers without the usual response body |
| OPTIONS | Discover communication options supported by a resource |

A method does not prove that the caller is authorized. The server must enforce permissions.

## 9. HTTP status codes

| Range | Meaning |
|---|---|
| 1xx | Informational |
| 2xx | Success |
| 3xx | Redirection |
| 4xx | Client error |
| 5xx | Server error |

Common codes:
- 200 OK — request succeeded.
- 201 Created — a resource was created.
- 301 / 302 — redirection.
- 400 Bad Request — request could not be processed as sent.
- 401 Unauthorized — authentication is required or failed.
- 403 Forbidden — server refuses the operation, commonly due to insufficient permission.
- 404 Not Found — resource was not found.
- 500 Internal Server Error — unexpected server condition.

Remember: 401 is about authentication; 403 is about refusal or insufficient permission.

## 10. HTTP headers

| Header | Purpose |
|---|---|
| Host | Identifies the requested host |
| User-Agent | Describes the client software |
| Referer | May identify the page that led to the request |
| Cookie | Sends stored cookies associated with the request |
| Content-Type | Describes the body media type |
| Accept | Indicates response media types the client can handle |
| Authorization | Carries credentials or an authorization token, depending on scheme |

Headers help with traffic analysis, but client-supplied values should not automatically be trusted as proof of identity or permission.

## 11. HTTP request body formats

The request body carries data to the server. Content-Type describes the media type the body claims to use. The server must parse and validate it.

### URL-encoded form data

Media type: `application/x-www-form-urlencoded`

Example:

```text
username=alex&city=Guntur
```

Fields are key-value pairs separated by ampersands. This is common in traditional HTML form submissions.

### Multipart form data

Media type: `multipart/form-data`

The body contains separate parts divided by a boundary. It is commonly used for file uploads.

Security checks include upload size limits, server-side file type and content validation, safe storage, preventing unintended execution, and authorization for upload/download operations. Do not rely only on filenames or client-provided Content-Type values.

### JSON

Media type: `application/json`

JSON (JavaScript Object Notation) is a structured format widely used by APIs.

```json
{
  "username": "alex",
  "active": true,
  "roles": ["learner", "tester"]
}
```

JSON supports objects, arrays, strings, numbers, booleans, and null values. Validate structure and values on the server.

### XML

Media type: `application/xml` (other XML media types also exist)

```xml
<user>
  <username>alex</username>
  <active>true</active>
</user>
```

XML uses elements and attributes. Applications processing untrusted XML should configure parsers securely and consider XXE risks.

| Content-Type | Likely format |
|---|---|
| application/x-www-form-urlencoded | URL-encoded form |
| multipart/form-data; boundary=... | Multipart form |
| application/json | JSON |
| application/xml | XML |

Client-side validation can be bypassed. Validate all client-submitted data on the server.

## 12. APIs and API security

API means **Application Programming Interface**. It defines how software components communicate. A web API commonly exposes HTTP endpoints and often returns JSON.

A website presents pages and interactive content to people. An API exposes data or operations to software. A website can use APIs behind the scenes to retrieve account details, products, or messages.

Illustrative endpoint examples:

| Endpoint | Possible purpose |
|---|---|
| `GET /api/products` | Retrieve product list |
| `GET /api/products/25` | Retrieve one product |
| `POST /api/orders` | Submit an order |
| `PATCH /api/profile` | Update part of a profile |

### Authentication and authorization

- **Authentication:** Establishes who or what is making a request.
- **Authorization:** Determines what that identity is allowed to access or do.

Memory aid: Authentication = Who are you? Authorization = What are you allowed to do?

### BOLA / IDOR

When an API accepts an object identifier, the server must check that the current user is permitted to access that exact object. Changing an account or order ID must not allow access to another user's data.

BOLA means Broken Object Level Authorization. IDOR means Insecure Direct Object Reference.

Other important controls include data minimization, rate limiting, input validation, safe error handling, and server-side business-logic enforcement.

Tools used for learning and authorized inspection can include browser developer tools, Burp Suite, Postman, and curl. Tool availability does not grant permission to test a system.

## 13. Security headers and CSP

HTTP security headers let a server communicate security-related policies to a browser. They are defense-in-depth controls, not replacements for secure application code or server-side authorization.

### Content Security Policy (CSP)

CSP is a browser-enforced policy that restricts the sources from which a page may load resources. It can reduce the impact of some content-injection attacks, including certain XSS scenarios.

Example:

```http
Content-Security-Policy: default-src 'self'; script-src 'self'
```

| Directive | Purpose |
|---|---|
| `default-src` | Fallback policy for resource types without a specific directive |
| `script-src` | Controls permitted JavaScript sources |
| `style-src` | Controls permitted style sources |
| `img-src` | Controls permitted image sources |
| `connect-src` | Controls destinations for script-driven connections such as fetch and XMLHttpRequest |

**Study question:** Which CSP directive defines where scripts can be loaded from?

**Answer: `script-src`.**

### Other headers

- **Strict-Transport-Security (HSTS):** Tells supporting browsers to use HTTPS for future connections for the policy's lifetime.
- **X-Content-Type-Options: nosniff:** Prevents MIME-type sniffing in covered situations. Memory aid: do not guess the content type.
- **Referrer-Policy:** Controls how much referrer information the browser sends when navigating between pages.

These headers do not prove that an application is secure.

## 14. Knowledge checks — original questions, options, and recorded answers

This section preserves the questions that could be recovered from the study chats. Where the original choices or answers were not present in the conversation history, that is stated clearly rather than reconstructed.

### A. TryHackMe Web Application Overview — architecture quiz (2026-12-27)

**Recorded result: 6/6**

1. **Which technology gives a button its blue colour?**
   - Recorded answer: CSS

2. **Which technology creates the button?**
   - Recorded answer: HTML

3. **Which technology makes the button perform an action when clicked?**
   - Recorded answer: JavaScript

4. **Where is user account information generally stored?**
   - Recorded answer: Database

5. **Which component helps filter malicious web requests?**
   - Recorded answer: WAF (Web Application Firewall)

6. **What is the difference between front end and back end?**
   - Recorded answer: Front end is the browser-facing interface; back end handles server-side operations.

The original multiple-choice options for these six questions were not present in the recovered chat record, so they are not invented here.

### B. TryHackMe URL quiz (2026-12-27)

The exact questions and options were recovered, but no submitted answers or score were found.

1. **In the URL `https://example.com/search?q=linux`, which part is the query string?**
   - A. `https://example.com`
   - B. `/search`
   - C. `?q=linux`

2. **What is the purpose of `#about` in a URL?**
   - A. Sends a password
   - B. Points to a section of a webpage
   - C. Connects to a database

3. **Which part is not normally sent to the server in an HTTP request?**
   - A. Query String
   - B. Fragment
   - C. Both

**Recorded answers:** Not available. **Score:** Not recorded.

### C. HTTP request and response quiz (2026-12-28)

**Recorded result: 5/5**

1. **Which of the following represents the start line of an HTTP request?**
   - A. `Host`
   - B. `POST /register HTTP/1.1`
   - C. The request body
   - **User's answer:** B

2. **Which of the following is an example of an HTTP request body?**
   - A. `Content-Type`
   - B. The start line
   - C. `{"name":"Rahul","age":21}`
   - **User's answer:** C

3. **What is the purpose of the empty line in an HTTP request?**
   - A. Separates headers from the body
   - B. Stores passwords
   - C. Connects to a database
   - **User's answer:** A

4. **Who sends an HTTP request?**
   - A. Server
   - B. Client
   - **User's answer:** B

5. **What does the HTTP status code `200 OK` mean?**
   - A. Page not found
   - B. Request succeeded
   - C. Server error
   - **User's answer:** B

### D. Request headers and body formats quiz (2026-12-29)

**User's submitted answer sequence:** `B, A, C, A, C, A, B, A, B, B`

**Score:** Not recorded in the recovered record. The questions and choices are preserved below; no score is assigned.

1. **Which request header tells the server which website the request is intended for?**
   - A. Cookie
   - B. Host
   - C. Referer
   - **User's answer:** B

2. **Which header identifies the client software making the request?**
   - A. User-Agent
   - B. Content-Type
   - C. Host
   - **User's answer:** A

3. **Which header indicates the webpage from which a request originated?**
   - A. Cookie
   - B. Host
   - C. Referer
   - **User's answer:** C

4. **Which header tells the server the format of the request body?**
   - A. Content-Type
   - B. User-Agent
   - C. Referer
   - **User's answer:** A

5. **Identify this body format: `name=Rahul&age=21`.**
   - A. JSON
   - B. XML
   - C. URL Encoded
   - **User's answer:** C

6. **Identify this body format: `{"name":"Rahul","age":21}`.**
   - A. JSON
   - B. XML
   - C. Multipart
   - **User's answer:** A

7. **Identify this body format: `<name>Rahul</name>`.**
   - A. URL Encoded
   - B. XML
   - C. JSON
   - **User's answer:** B

8. **Which format is commonly used to send an image/file together with text fields in one form submission?**
   - A. Multipart/Form-Data
   - B. URL Encoded
   - C. Plain text
   - **User's answer:** A

9. **Which character separates fields in URL-encoded form data?**
   - A. `#`
   - B. `&`
   - C. `?`
   - **User's answer:** B

10. **What separates the individual parts in multipart form data?**
    - A. Cookie
    - B. Boundary
    - C. Host
    - **User's answer:** B

### E. API knowledge quiz (2026-12-29)

**User's submitted answer sequence:** `B, A, C, A, C`. **Score:** Not recorded.

1. **What does API stand for?**
   - A. Application Programming Interface
   - B. Automatic Program Internet
   - C. Application Private Information
   - **User's submitted answer:** B

2. **In the restaurant analogy, which role represents an API?**
   - A. Customer
   - B. Waiter
   - C. Food
   - **User's submitted answer:** A

3. **Which is a common API response format?**
   - A. JSON
   - B. CSS
   - C. PNG only
   - **User's submitted answer:** C

4. **What does `/api/products` represent?**
   - A. Cookie
   - B. API endpoint path
   - C. Status code
   - **User's submitted answer:** A

5. **Is an API always a website with buttons and images?**
   - A. Yes
   - B. No
   - **User's submitted answer:** C (as preserved in the submitted sequence; the recovered question offered only A and B, so this response is ambiguous and is not graded).

### F. CSP question (2026-12-29)

**Question:** In a Content Security Policy (CSP) configuration, which property can be set to define where scripts can be loaded from?

**Answer:** `script-src`.

### G. Questions announced or discussed but not recoverable

A separate HTTP response quiz was announced as an eight-question quiz, but its exact questions, options, and answers are not available in the recovered conversation record. The later API and request-header quizzes are documented above. No missing questions or answer choices have been made up.

## 15. Practical work and room status

This file records concept study and the quiz results listed above.

- No live target or web application is recorded as tested.
- No SQL injection, DOM XSS, or WAF bypass was performed or verified in the available record.
- No Burp Suite capture, API request, or server response is claimed.
- No flags, credentials, or lab-specific answers are included.
- **Official THM room completion is not confirmed.**

When continuing the room in an authorized environment, record only tasks actually completed, observed results, and screenshots allowed by platform rules. Do not publish flags or walkthrough content where THM rules prohibit disclosure.

## 16. Key takeaways

- The front end is browser-facing; the back end performs server-side processing.
- HTML structures content, CSS styles it, and JavaScript adds behavior.
- The browser is a client; the web server receives requests and serves or forwards responses.
- Query strings are sent to the server; fragments are normally not.
- HTTP requests and responses have structured parts.
- Request bodies can use URL-encoded, multipart, JSON, or XML formats.
- APIs expose operations and data to software.
- Authentication and authorization are different and both must be enforced server-side.
- WAF, CSP, HSTS, nosniff, and Referrer-Policy are additional protections, not substitutes for secure design.
- The CSP directive for script sources is `script-src`.

---

*One consolidated THM web-application study record prepared from the related chats dated 2026-12-27 to 2026-12-29. Study progress is recorded honestly; official room completion and practical exploitation are not claimed.*
