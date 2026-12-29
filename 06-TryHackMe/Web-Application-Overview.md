# TryHackMe — Web Application Overview

- **Study date:** 2026-12-27
- **Platform:** TryHackMe (THM)
- **Topic:** Web Application Overview
- **Record type:** Concept study and knowledge quiz
- **Quiz result:** 6/6
- **Room completion:** Not confirmed in the available study record

> This write-up documents the concepts discussed during the THM study. It does not claim that a room was fully completed or that any vulnerability was exploited.

## 1. Learning objectives

Understand web application architecture and distinguish the front end, back end, browser, web server, database, WAF, and URL components.

## 2. Front end and back end

The **front end** is the browser-facing part of an application. It presents the interface and handles user interaction.

| Technology | Role |
|---|---|
| HTML | Defines page structure and content |
| CSS | Controls appearance and layout |
| JavaScript | Adds behavior and interactivity |

Memory aid: HTML is the structure, CSS is the appearance, and JavaScript is the behavior.

The **back end** performs server-side processing. It can receive requests, apply business rules, authenticate users, authorize actions, communicate with databases, and return responses.

Important security principle: browser-side controls can be changed by users. Security-sensitive validation and authorization must be enforced on the server.

## 3. Browser versus web server

- **Web browser:** A client application that requests, receives, and displays web content.
- **Web server:** Software or infrastructure that receives HTTP requests and serves responses or forwards requests to application components.

Memory aid: the browser requests and displays; the web server receives and serves.

## 4. Database and infrastructure

A **database** stores and organizes application data, such as accounts, products, orders, or messages. The back end communicates with it to retrieve or update information. It should not be directly exposed to untrusted clients.

A web application may also use:
- **Web server:** Handles incoming web requests.
- **Application server / backend:** Runs application logic.
- **WAF (Web Application Firewall):** Monitors HTTP traffic and may block or flag requests that match configured rules.
- **Supporting infrastructure:** Load balancers, caches, identity services, and network controls.

A WAF is an additional defensive layer. It does not replace secure application code, input validation, authentication, or authorization.

## 5. Simplified application flow

```text
User
  |
  v
Web Browser (Front End)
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

This is a simplified learning model. Real architectures may contain additional components or use a different arrangement.

## 6. URL structure

Example URL:

```text
https://example.com/products?category=books#reviews
```

| Component | Example | Meaning |
|---|---|---|
| Scheme | https | Protocol used to access the resource |
| Host | example.com | Server name |
| Path | /products | Requested resource or route |
| Query string | ?category=books | Parameters associated with the request |
| Fragment | #reviews | A location or reference within the resource |

## 7. Query strings (?)

A query string begins with a question mark and commonly contains key-value parameters. For example, a product listing might use category=books and page=2. An ampersand separates parameters.

Users can modify query parameter values in the URL. Applications must treat these values as untrusted input. If a server constructs database queries unsafely from user-controlled values, injection vulnerabilities such as SQL injection may result. A query string by itself does not prove that an application is vulnerable.

## 8. URL fragments (#)

A fragment begins with a hash symbol and commonly identifies a section or client-side state. For example, a document URL may end with #chapter-2.

The fragment is normally processed by the browser and is **not sent as part of the HTTP request to the server**.

JavaScript running in the browser can read the fragment. If an application inserts fragment content into a page unsafely, it may create a DOM-based cross-site scripting (DOM XSS) vulnerability. The fragment itself is not automatically dangerous; the risk depends on how client-side code uses it.

## 9. Query string versus fragment

| Feature | Query string (?) | Fragment (#) |
|---|---|---|
| Typical purpose | Pass parameters to a resource | Identify a section or client-side state |
| Sent in HTTP request? | Yes, as part of the request target | No, normally excluded from the HTTP request |
| Security concern | Unsafe server-side input handling, possibly SQL injection | Unsafe client-side use, potentially DOM-based XSS |

Remember: query strings are sent to the server; fragments are normally handled by the browser.

## 10. Security review questions

1. Which parts run in the browser and which run on the server?
2. What does the front end send to the back end?
3. Does the server validate user-controlled query parameters?
4. Does the server enforce authorization for requested records?
5. Does client-side JavaScript use URL fragments safely?
6. What role does the WAF play, and what application-level controls are still required?

## 11. Knowledge check — 2026-12-27

- **Quiz result:** 6/6
- **Topics included:** CSS, HTML, JavaScript, database, WAF, and front-end/back-end concepts.

The study record also confirms that a browser-related question was answered correctly and that the distinction between a browser (client) and web server (which hosts or delivers web content) was discussed. The exact original quiz wording and options are not available, so they are not reconstructed.

## 12. Follow-up discussion

URL components were discussed in a follow-up:
- Query strings begin with a question mark, can contain parameters, and are sent to the server.
- Fragments begin with a hash symbol and are normally not sent to the server.
- Modifying input values can be security-relevant when an application handles them unsafely.
- SQL injection was discussed as a possible server-side risk from unsafe query handling.
- DOM-based XSS was discussed as a possible client-side risk when JavaScript uses fragment data unsafely.

HTTP request and response structure was suggested as the next topic, but completion of that next topic is not confirmed in this THM study record.

## 13. Practical evidence and limitations

This file records conceptual learning and quiz performance only.
- No target URL or live application was tested as part of this write-up.
- No SQL injection or DOM XSS exploit was performed or verified.
- No WAF bypass was attempted.
- No flags, credentials, or lab-specific answers are included.
- Room completion is not claimed because the available record does not confirm it.

When practical work is performed in a permitted THM room, add a separate dated evidence section with the room, steps, actual observations, and screenshots where allowed.

## 14. Key takeaways

- The front end is the browser-facing interface; the back end performs server-side processing.
- HTML structures content, CSS styles it, and JavaScript adds behavior.
- A browser is a client; a web server receives requests and serves or forwards responses.
- Databases store application data and should be accessed through controlled server-side logic.
- A WAF is a defensive layer, not a substitute for secure application design.
- Query strings are sent to the server and must be treated as untrusted input.
- Fragments are normally not sent to the server, but client-side JavaScript can use them unsafely.
- SQL injection and DOM-based XSS are different vulnerability classes involving different processing contexts.

---
*Prepared from the concepts and quiz details recorded during the 2026-12-27 THM study. Unverified practical activity and room completion are deliberately not claimed.*