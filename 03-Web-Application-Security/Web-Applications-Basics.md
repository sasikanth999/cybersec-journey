# Web Applications Basics — Complete Web Application Security Notes

- **Study dates:** 2026-12-27 to 2026-12-29
- **Learning area:** Web Application Security
- **Record type:** Guided concept lessons, explanations, and knowledge checks
- **Status:** Concept study documented; practical lab completion is not claimed

This is the single consolidated subject-notes document for the web-application topics covered in the study chats. The material is kept together here instead of being split across separate lesson files.

## 1. What is a web application?

A web application is software that users access through a web browser or another HTTP-capable client. The client communicates with servers that process requests and return information. Examples include online banking, shopping websites, email platforms, learning portals, and social networks.

A simplified flow is:

1. A user opens a page or performs an action.
2. The browser sends an HTTP or HTTPS request.
3. The web server receives the request and may forward it to application components.
4. The back-end application processes the request and may communicate with a database.
5. The server sends an HTTP response.
6. The browser renders the page or updates its interface.

Real systems may include reverse proxies, load balancers, API gateways, caches, identity services, and other infrastructure.

## 2. Front end and back end

The **front end** is the browser-facing part of an application. It presents the interface and handles user interaction.

| Technology | Main role | Easy memory aid |
|---|---|---|
| HTML | Defines page structure and content | Structure |
| CSS | Controls appearance and layout | Style |
| JavaScript | Adds behavior and interactivity | Behavior |

The **back end** performs server-side processing. It can apply business rules, authenticate users, authorize actions, communicate with databases, and return responses.

**Security principle:** Users can inspect and modify client-side code and requests. Hiding a button or disabling a field in the browser is not a security boundary. Validation and authorization must be enforced on the server.

## 3. Browser, web server, database, and WAF

- **Web browser:** A client application that requests, receives, and displays web content.
- **Web server:** Software or infrastructure that receives HTTP requests and serves responses or forwards requests to application components.
- **Application server / back end:** Runs application logic and applies business rules.
- **Database:** Stores application data such as accounts, products, orders, and messages. It should be accessed through controlled server-side logic, not exposed directly to untrusted clients.
- **WAF (Web Application Firewall):** Monitors HTTP traffic and may block or flag requests that match configured rules.

A WAF is an additional defensive layer. It does not replace secure application code, server-side input validation, authentication, or authorization.

### Simplified architecture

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

This is a learning model, not a claim that every application uses this exact architecture.

## 4. URLs: scheme, host, path, query, and fragment

A URL identifies a resource or destination. It can contain a scheme, host, optional port, path, query string, and fragment.

Example:

```text
https://example.com:443/products?category=books&page=2#reviews
```

| Component | Example | Meaning |
|---|---|---|
| Scheme | https | Protocol used to access the resource |
| Host | example.com | Server name |
| Port | 443 | Destination service port |
| Path | /products | Resource or route |
| Query string | ?category=books&page=2 | Parameters associated with the request |
| Fragment | #reviews | Location or client-side reference within the resource |

### Query strings (?)

A query string begins with `?` and commonly contains key-value parameters. An ampersand (`&`) separates parameters. For example, `?category=books&page=2`.

Query parameters are normally included in the HTTP request target and sent to the server. Users can change their values, so applications must treat them as untrusted input. If a server builds database queries unsafely from user-controlled values, SQL injection may result. A query string by itself does not mean that an application is vulnerable.

### URL fragments (#)

A fragment begins with `#` and commonly identifies a section of a document or client-side state. The fragment is normally processed by the browser and is **not sent as part of the HTTP request to the server**.

JavaScript can read fragment data. If client-side code inserts that data into a page unsafely, it may create a DOM-based cross-site scripting (DOM XSS) vulnerability. The fragment itself is not automatically dangerous; the risk depends on how the application uses it.

| Feature | Query string (?) | Fragment (#) |
|---|---|---|
| Typical purpose | Pass parameters to a resource | Identify a section or client-side state |
| Sent in HTTP request? | Yes, as part of request target | No, normally excluded |
| Security concern | Unsafe server-side input handling, possibly SQL injection | Unsafe client-side use, potentially DOM-based XSS |

**Memory aid:** Query strings are sent to the server; fragments are normally handled by the browser.

## 5. HTTP and HTTPS

HTTP stands for **Hypertext Transfer Protocol**. It is an application-layer protocol that enables request-response communication between clients and servers.

HTTPS is HTTP protected by TLS. TLS helps provide confidentiality and integrity in transit and helps the client authenticate the server when certificate validation succeeds. HTTPS does not, by itself, make an application free of vulnerabilities or guarantee correct authorization.

Think of HTTP as a conversation:
- A **request** is the client's message to the server.
- A **response** is the server's reply to the client.

## 6. Structure of an HTTP request

An HTTP request commonly contains:

1. **Request line / start line:** method, target path, and HTTP version (in HTTP/1.x).
2. **Headers:** metadata about the request.
3. **Blank line:** separates headers from the optional body.
4. **Body:** optional data sent to the server.

Example:

```http
POST /login HTTP/1.1
Host: example.com
Content-Type: application/x-www-form-urlencoded

username=alex&password=example
```

- `POST` is the method.
- `/login` is the request target.
- `HTTP/1.1` is the protocol version.
- `Host` identifies the target host.
- `Content-Type` describes the body format.
- The blank line marks the end of headers.
- The body contains submitted form fields.

This is an educational example. Never put real passwords, tokens, or session cookies in public notes or screenshots.

## 7. Structure of an HTTP response

A response commonly contains:

1. **Status line:** HTTP version, status code, and reason phrase (in HTTP/1.x).
2. **Headers:** metadata about the response.
3. **Blank line:** separates headers from the optional body.
4. **Body:** returned content, if any.

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/html

<h1>Welcome</h1>
```

`200 OK` indicates that the request succeeded. The response body in this simplified example contains HTML.

## 8. Common HTTP methods

| Method | Typical purpose |
|---|---|
| GET | Retrieve a resource |
| POST | Submit data or request an operation, often creating a resource |
| PUT | Create or replace a resource at a specified URI, depending on the API |
| PATCH | Apply a partial update |
| DELETE | Request deletion of a resource |
| HEAD | Retrieve response headers without the usual response body |
| OPTIONS | Discover communication options supported by a resource |

A method describes the intended operation. It does not prove that the caller is allowed to perform it. The server must enforce authentication and authorization.

## 9. HTTP status-code groups

| Range | Meaning |
|---|---|
| 1xx | Informational |
| 2xx | Success |
| 3xx | Redirection |
| 4xx | Client error |
| 5xx | Server error |

Common examples:

- **200 OK:** The request succeeded.
- **201 Created:** A resource was created.
- **301 / 302:** Redirection.
- **400 Bad Request:** The server could not process the request as sent.
- **401 Unauthorized:** Authentication is required or failed.
- **403 Forbidden:** The server refuses the operation, commonly because permission is insufficient.
- **404 Not Found:** The requested resource was not found.
- **500 Internal Server Error:** The server encountered an unexpected condition.

Remember: **401 relates to authentication; 403 indicates refusal or insufficient permission for the requested action.**

## 10. HTTP headers

Headers carry metadata about a request or response.

| Header | Purpose |
|---|---|
| Host | Identifies the host being requested |
| User-Agent | Describes the client software |
| Referer | May identify the page or resource that led to the request |
| Cookie | Sends stored cookies associated with the request |
| Content-Type | Describes the media type of the request or response body |
| Accept | Indicates response media types the client can handle |
| Authorization | Carries credentials or an authorization token, depending on the scheme |

Headers are useful during traffic analysis, but a value supplied by a client should not automatically be trusted as proof of identity or permission.

## 11. HTTP request body formats

A request body carries data to the server. It is commonly used with POST and PUT and may be used with other methods depending on the application. The `Content-Type` header tells the server which media type the body claims to use. The server must parse and validate the submitted data.

### URL-encoded form data

Common media type: `application/x-www-form-urlencoded`

Fields are represented as key-value pairs:

```text
username=alex&city=Guntur
```

The ampersand separates fields. This format is common in traditional HTML form submissions.

### Multipart form data

Common media type: `multipart/form-data`

The body is divided into separate parts, each with its own headers and content. It is commonly used for forms that submit files. A boundary separates the parts.

Security considerations:
- Enforce upload size limits.
- Validate file type and content on the server.
- Do not rely only on the filename or client-provided Content-Type.
- Store uploads safely and prevent unintended execution.
- Apply authorization checks to upload and download operations.

### JSON

Common media type: `application/json`

JSON (JavaScript Object Notation) is widely used by web APIs.

```json
{
  "username": "alex",
  "active": true,
  "roles": ["learner", "tester"]
}
```

JSON supports objects, arrays, strings, numbers, booleans, and null values. Servers should validate structure and values, enforce authorization, and avoid returning unnecessary sensitive fields.

### XML

Common media type: `application/xml` (other XML media types also exist)

XML (Extensible Markup Language) represents structured information using elements and attributes.

```xml
<user>
  <username>alex</username>
  <active>true</active>
</user>
```

Applications processing untrusted XML should configure parsers securely, disable external entity processing when it is not required, and consider XML External Entity (XXE) risks.

### Identifying a body format

| Content-Type | Likely format |
|---|---|
| application/x-www-form-urlencoded | URL-encoded form fields |
| multipart/form-data; boundary=... | Multipart form |
| application/json | JSON |
| application/xml | XML |

The header is a clue, not proof that the body is valid or safe. Client-side validation improves usability but can be bypassed. Validate data on the server.

## 12. APIs and API security

API stands for **Application Programming Interface**. It is a defined way for software components to communicate. A web API commonly exposes endpoints that clients call using HTTP and often returns JSON.

A website is commonly designed to present pages to people through a browser. An API exposes data or operations to other software. Both can be part of the same application: a browser-based website may call APIs to load account details, products, or messages.

An **endpoint** is a URL or route through which an API exposes an operation or resource.

Illustrative examples:

| Endpoint | Possible purpose |
|---|---|
| `GET /api/products` | Retrieve a product list |
| `GET /api/products/25` | Retrieve one product |
| `POST /api/orders` | Submit a new order |
| `PATCH /api/profile` | Update part of a profile |

### Authentication versus authorization

- **Authentication:** Establishes who or what is making a request. Examples include sessions, API keys, and tokens.
- **Authorization:** Determines what an authenticated user or service is allowed to do.

Memory aid: **Authentication = Who are you? Authorization = What are you allowed to do?**

Both must be enforced by the server. A logged-in user is not automatically allowed to access every object or perform every operation.

### Object-level authorization (BOLA / IDOR)

An API may accept an object identifier, such as an account ID or order ID. The server must check that the current user is allowed to access that specific object. Changing an identifier must not allow one user to access another user's data.

BOLA means Broken Object Level Authorization. IDOR means Insecure Direct Object Reference and is often used when a reference can be manipulated to access data without proper authorization.

### Other API security principles

- **Data minimization:** Return only the information the client needs and is authorized to receive.
- **Rate limiting:** Help control excessive request volume and abuse.
- **Input validation:** Validate parameters and body fields on the server.
- **Error handling:** Avoid exposing sensitive internal details in error messages.
- **Business-logic controls:** Enforce limits and rules on the server, not only in the interface.

Tools that can help inspect API traffic in authorized environments include browser developer tools, Burp Suite, Postman, and curl. A tool does not grant permission to test a system.

## 13. HTTP security headers and Content Security Policy

HTTP security headers are response headers through which a server communicates security-related policies to a browser. They are one layer of defense and do not replace secure coding, server-side authorization, input validation, or correct session management.

### Content Security Policy (CSP)

Content Security Policy is a browser-enforced policy that helps control which sources a page may load resources from. It can reduce the impact of some content-injection attacks, including certain XSS scenarios.

A server commonly sends CSP using the `Content-Security-Policy` response header.

Example:

```http
Content-Security-Policy: default-src 'self'; script-src 'self'
```

This illustrative policy uses the page's own origin as the default allowed source and restricts scripts to that origin. Real policies must be tailored and tested.

| CSP directive | Purpose |
|---|---|
| `default-src` | Fallback source policy for resource types without a more specific directive |
| `script-src` | Controls permitted sources for JavaScript |
| `style-src` | Controls permitted sources for styles |
| `img-src` | Controls permitted image sources |
| `connect-src` | Controls destinations for script-driven connections such as fetch and XMLHttpRequest |

**Question from the lesson:** In a CSP configuration, which property can be set to define where scripts can be loaded from?

**Answer: `script-src`.** The directive specifies permitted sources for JavaScript.

### Other security headers

- **Strict-Transport-Security (HSTS):** Tells supporting browsers to use HTTPS for future connections to the host for the policy's lifetime. It helps reduce downgrade and accidental insecure-HTTP risks.
- **X-Content-Type-Options: nosniff:** Instructs browsers not to perform MIME-type sniffing in covered situations. Memory aid: do not guess the content type.
- **Referrer-Policy:** Controls how much referrer information the browser sends when navigating from one page to another.

These headers improve browser-side protections but do not prove that an application is secure.

## 14. How these concepts help a web security tester

In an authorized lab, ask:

1. What does the browser send to the server?
2. Which method, path, headers, and body are used?
3. What does the server return?
4. Which parts of the application run in the browser and which run on the server?
5. Does the server validate user-controlled input?
6. Are authentication and authorization checked for every requested operation and object?
7. Are cookies and sessions handled securely?
8. Are file uploads restricted and validated?
9. Do API responses expose only permitted data?
10. Are security headers and CSP configured appropriately?
11. Does client-side JavaScript use URL fragments safely?

Burp Suite can act as an intercepting proxy in an authorized test environment to inspect HTTP requests and responses. Browser developer tools, Postman, and curl are also useful for learning. Do not intercept or modify other people's traffic or test systems without permission.

## 15. Knowledge checks — original questions, options, and recorded answers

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

## 16. Practical evidence and completion status

This consolidated document records conceptual study and knowledge checks.

- No hands-on penetration test is claimed here.
- No Burp Suite capture, API request, server response, or lab output is claimed.
- No SQL injection, DOM XSS, or WAF bypass was performed or verified in the recorded sessions.
- No vulnerability discovery is claimed.
- Do not add credentials, session tokens, private data, or sensitive screenshots to this public repository.

When practical work is completed in an authorized training environment, add the date, lab name, objective, steps actually performed, observed output, screenshots where allowed, security impact, remediation, and reflection.

## 17. Key takeaways

- HTML structures a page, CSS styles it, and JavaScript adds browser-side behavior.
- The browser is a client; the web server receives requests and serves or forwards responses.
- Query strings are normally sent to the server; URL fragments are normally not.
- HTTP requests and responses have a structured format.
- Request bodies can use URL-encoded data, multipart form data, JSON, or XML.
- APIs expose operations and data to other software.
- Authentication and authorization are different and both must be enforced server-side.
- A WAF and security headers are defense-in-depth controls, not substitutes for secure application design.
- CSP's `script-src` directive controls permitted JavaScript sources.

---

*Consolidated from the web-application study chats dated 2026-12-27 to 2026-12-29. Only verified quiz results and submitted answers are recorded; practical work and room completion are not invented.*
