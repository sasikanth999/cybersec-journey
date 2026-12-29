# HTTP Requests and Responses

- **Study date:** 2026-12-28
- **Learning area:** Web Security
- **Type:** Concept lesson and knowledge quiz

## 1. What is HTTP?

HTTP stands for **Hypertext Transfer Protocol**. It is a protocol that allows a client (for example, a browser) and a server to communicate.

Think of it as a conversation:
- The **request** is the client's message to the server.
- The **response** is the server's reply to the client.

Example: when a user opens a webpage, the browser sends a request and the server returns a response containing a status and often page content.

## 2. Structure of an HTTP request

An HTTP request has these main parts:

1. **Request line / start line:** method, target path, and HTTP version.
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

This is an educational example only. Never use real passwords in notes or screenshots.

- `POST` is the method.
- `/login` is the request target.
- `HTTP/1.1` is the protocol version.
- `Host` identifies the target host.
- `Content-Type` describes the body format.
- The blank line marks the end of headers.
- The body contains submitted form fields.

## 3. Structure of an HTTP response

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

## 4. Common HTTP methods

| Method | Typical use |
|---|---|
| GET | Retrieve a resource |
| POST | Submit data or request an operation, often creating a resource |
| PUT | Create or replace a resource at a specified URI, depending on the API |
| PATCH | Apply a partial update |
| DELETE | Request deletion of a resource |

A method describes the intended operation. It does not prove that the caller is allowed to perform it. The server must check permissions.

## 5. Common request headers

| Header | Meaning |
|---|---|
| Host | Identifies the host being requested |
| User-Agent | Describes the client software |
| Content-Type | Describes the media type of the request body |
| Accept | Indicates response media types the client can handle |
| Authorization | Carries credentials or an authorization token, depending on the scheme |
| Cookie | Sends cookies associated with the request |
| Referer | May identify the page that led to the request |

Headers are useful during traffic analysis, but a header supplied by a client should not automatically be trusted as proof of identity or permission.

## 6. Common response status codes

Status codes are grouped by their first digit:

| Range | Meaning |
|---|---|
| 1xx | Informational |
| 2xx | Success |
| 3xx | Redirection |
| 4xx | Client error |
| 5xx | Server error |

Examples:
- **200 OK:** The request succeeded.
- **201 Created:** A resource was created.
- **301 / 302:** Redirection.
- **400 Bad Request:** The server could not process the request as sent.
- **401 Unauthorized:** Authentication is required or failed.
- **403 Forbidden:** The server refuses the operation.
- **404 Not Found:** The requested resource was not found.
- **500 Internal Server Error:** The server encountered an unexpected condition.

Remember: **401 relates to authentication; 403 indicates refusal/insufficient permission for the requested action.**

## 7. Why HTTP matters in cybersecurity

Understanding HTTP helps a tester:
- Inspect what data the browser sends.
- Identify methods, paths, headers, and body parameters.
- Understand server responses and status codes.
- Recognize where authentication information is transmitted.
- Investigate access-control and input-validation behavior in authorized labs.

## 8. Burp Suite connection

Burp Suite can act as an intercepting proxy during authorized web testing. It allows a tester to inspect HTTP requests and responses, understand parameters, and observe how an application behaves when requests are changed.

Do not intercept or modify traffic belonging to other people or systems without authorization.

## 9. Knowledge check recorded on 2026-12-28

The user completed a five-question HTTP quiz and received **5/5**. The lesson review reinforced that:
- A request travels from client to server.
- A response travels from server to client.
- HTTP messages have a start line, headers, a blank-line separator, and an optional body.
- `200 OK` means the request succeeded.
- GET and POST have different typical purposes; PUT, PATCH, and DELETE were introduced for comparison.

The exact original quiz wording and all answer options are not reproduced here because they are not available in the retrieved lesson record.

## 10. Practical follow-up

In a legal training lab, inspect one GET request and one POST request. Record their methods, paths, headers, bodies (if present), status codes, and response headers. Do not include credentials or session tokens in public notes.
