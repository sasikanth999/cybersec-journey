## Complete chapter material

This lesson is now organized into detailed topic files:

- [Web application fundamentals](web-application-fundamentals.md)
- [HTTP requests and responses](http-requests-and-responses.md)
- [HTTP request body formats](request-body-formats.md)
- [APIs and API security](apis-and-api-security.md)
- [Security headers and CSP](security-headers-and-csp.md)
- [Quiz and revision log](quiz-and-revision.md)

The overview below is a quick summary. Use the linked files for the expanded explanations and examples.

---

# Web Applications Basics

- **Date:** 2026-12-29
- **Learning area:** Web Security
- **Type:** Guided lesson and knowledge review
- **Status:** Learning notes recorded; no practical lab completion claimed
- **Platform:** ChatGPT-guided study

## 1. Objective

Understand how web applications work and learn the basic web concepts that are useful when studying web application security and penetration testing.

## 2. How a web application works

A web application commonly involves a client (such as a browser) communicating with a web server.

A simplified flow is:

1. A user enters a URL or interacts with a page.
2. The browser sends an HTTP request to the server.
3. The server processes the request.
4. The server sends an HTTP response.
5. The browser interprets the response and displays or updates the page.

The browser and server communicate using HTTP or HTTPS. HTTPS protects data in transit using TLS.

### Front-end building blocks

- **HTML:** Defines the structure and content of a web page.
- **CSS:** Controls the visual presentation and layout.
- **JavaScript:** Adds behavior and interactivity in the browser.

Understanding the difference between client-side and server-side behavior helps identify where an application processes data and where security controls need to be enforced.

## 3. URLs and HTTP

A URL identifies a resource that a client wants to access. Its parts can include a scheme, host, port, path, query string, and fragment.

HTTP follows a request-response model. A request can contain:
- A method, such as GET or POST
- A path or target URL
- Headers containing request metadata
- An optional body containing data

A response commonly contains:
- A status code
- Response headers
- An optional response body

### Common HTTP methods

| Method | Typical purpose |
|---|---|
| GET | Retrieve a resource |
| POST | Submit data or request an operation that may create a resource |
| PUT | Create or replace a resource at a specified URI, depending on the API |
| PATCH | Apply a partial update |
| DELETE | Request deletion of a resource |
| HEAD | Retrieve response headers without the usual response body |
| OPTIONS | Discover communication options supported by a resource |

The method alone does not guarantee that an operation is secure or authorized. The server must enforce authentication and authorization.

### HTTP status-code groups

| Range | Meaning |
|---|---|
| 1xx | Informational |
| 2xx | Successful |
| 3xx | Redirection |
| 4xx | Client-side error |
| 5xx | Server-side error |

Examples:
- **200 OK:** Request succeeded.
- **201 Created:** A resource was created.
- **301 / 302:** Redirection.
- **400 Bad Request:** The request could not be processed due to a client-side problem.
- **401 Unauthorized:** Authentication is required or has failed.
- **403 Forbidden:** The server refuses the request.
- **404 Not Found:** The requested resource was not found.
- **500 Internal Server Error:** The server encountered an unexpected condition.

## 4. HTTP request headers

Headers carry metadata about a request. The lesson covered these examples:

| Header | Purpose |
|---|---|
| Host | Identifies the host being requested |
| User-Agent | Describes the client software making the request |
| Referer | Indicates the page or resource that led to the request, when sent |
| Cookie | Sends stored cookies to the server |
| Content-Type | Describes the media type of the request body |

Headers can reveal useful context during web traffic analysis. They should not automatically be trusted as proof of a user's identity or authorization.

## 5. Request-body formats

A request body is commonly used when a client submits data to a server. The lesson covered these formats:

### URL-encoded form data

Often uses the media type application/x-www-form-urlencoded. Form fields are represented as key-value pairs, with special characters encoded.

### Multipart form data

Uses multipart/form-data. It is commonly used for forms that include file uploads, because the body can contain separate parts for different fields and files.

### JSON

Uses application/json. JSON represents structured data using objects, arrays, strings, numbers, booleans, and null values. It is widely used by web APIs.

### XML

Uses application/xml or another XML media type. XML represents structured data using elements and attributes. Applications that parse XML must be configured securely.

### Why this matters for security

- Validate input on the server, regardless of the format.
- Enforce file type, size, and content checks for uploads.
- Handle parsers safely, including secure XML parser configuration.
- Do not assume that client-side validation prevents malicious input.

## 6. APIs

An **Application Programming Interface (API)** is a defined way for software components to communicate. A web API commonly exposes endpoints that clients can call using HTTP.

For example, a client might send a request to an endpoint to retrieve account information, and the server might return a JSON response.

Important API security concepts introduced:
- **Authentication:** Establishes who or what is making a request.
- **Authorization:** Determines what that authenticated user or service is allowed to access.
- **Object-level access control:** The server must check whether a user is allowed to access the specific object requested.
- **Data minimization:** Return only the data the client needs.
- **Rate limiting:** Helps control excessive request volume and abuse.

Tools that can help inspect API traffic during authorized testing include Burp Suite, browser developer tools, Postman, and curl. No API testing or tool-based lab result is claimed in this lesson record.

## 7. Security headers and Content Security Policy

HTTP security headers allow a server to communicate security-related policies to the browser.

The lesson introduced security headers and Content Security Policy (CSP).

CSP is a browser-enforced policy that can restrict the sources from which a page is allowed to load resources. It can help reduce the impact of certain content-injection attacks, including some cross-site scripting (XSS) scenarios.

### CSP directive: script-src

The CSP directive **script-src** specifies permitted sources for JavaScript. For example, a policy can restrict scripts to approved origins rather than allowing scripts from arbitrary locations.

Related directives have different purposes:
- **default-src** provides a fallback for resource types that do not have a more specific directive.
- **style-src** controls permitted sources for stylesheets and style resources.
- **img-src** controls permitted sources for images.
- **connect-src** controls destinations that scripts can connect to, such as through fetch or XMLHttpRequest.

A CSP must be designed and tested carefully. An overly broad policy may provide limited protection, while an overly restrictive policy may break application functionality.

## 8. Security lessons and assessment mindset

When examining a web application in an authorized environment, useful questions include:

1. What does the browser send to the server?
2. Which method, path, headers, and body are used?
3. What does the server return?
4. Does the server validate submitted input?
5. Are authentication and authorization checked on the server?
6. Are cookies and sessions handled securely?
7. Are file uploads restricted and validated?
8. Are API responses limited to data the caller is permitted to see?
9. Are browser security policies, including CSP, configured appropriately?

## 9. Practical work and evidence

This entry records conceptual study and question review only.

- No hands-on penetration test is recorded here.
- No Burp Suite capture, API request, server response, or lab output is claimed.
- No screenshots or tool results are attached.
- No vulnerability was tested or discovered as part of this lesson record.

Practical work can be added later as a separate entry after it has actually been performed in an authorized lab.

## 10. Key takeaways

- A browser and server communicate through HTTP request-response exchanges.
- HTML, CSS, and JavaScript have different roles in a web application.
- HTTP methods, status codes, headers, and bodies each provide different information.
- Request bodies can use formats such as URL-encoded data, multipart form data, JSON, and XML.
- APIs allow software components to communicate, often through HTTP endpoints.
- Authentication and authorization are different and both matter for API security.
- CSP is a browser security policy; script-src controls allowed JavaScript sources.

## 11. Next steps

- Review the HTTP request and response structure.
- Practice identifying methods, headers, body formats, and status codes in a deliberately vulnerable training lab.
- Learn how to inspect requests and responses with Burp Suite.
- Continue studying security headers and CSP directives.
- Practice API authentication and authorization concepts in an authorized lab.

---

*Learning record: written from the concepts covered during the 2026-12-29 study session. Practical results are intentionally not claimed.*
