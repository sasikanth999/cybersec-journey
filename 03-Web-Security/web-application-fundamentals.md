# Web Application Fundamentals

- **Study dates:** 2026-12-28 to 2026-12-29
- **Learning area:** Web Security
- **Type:** Concept lessons and review

## 1. What is a web application?

A web application is software that users access through a web browser or another HTTP-capable client. Instead of installing all application logic locally, the client communicates with servers that process requests and return information.

Examples include online banking, shopping websites, email platforms, learning portals, and social networks.

## 2. Client and server

- **Client:** The browser or application that sends a request.
- **Server:** The system that receives the request, applies application logic, may communicate with databases or other services, and sends a response.

A simple flow:

1. The user opens a page or performs an action.
2. The client sends an HTTP request.
3. The server processes it.
4. The server returns an HTTP response.
5. The browser renders the page or updates its interface.

A request may pass through additional components such as a reverse proxy, load balancer, API gateway, application server, or database. This diagram is a simplified learning model, not a claim about every application's architecture.

## 3. Front-end technologies

| Technology | Main responsibility |
|---|---|
| HTML | Page structure and content |
| CSS | Appearance, layout, and styling |
| JavaScript | Browser-side behavior and interactivity |

These technologies are commonly used together. They do not replace server-side validation or authorization: users can inspect and modify client-side code and requests.

## 4. URLs

A URL identifies a resource or destination. A URL may contain:
- **Scheme:** such as `https`
- **Host:** the domain name or IP address
- **Port:** optional service port
- **Path:** resource or endpoint path
- **Query string:** optional key-value parameters
- **Fragment:** optional location within a document

Example:

```text
https://example.com:443/products?id=25#details
```

In this example, `https` is the scheme, `example.com` is the host, `443` is the port, `/products` is the path, `id=25` is the query string, and `details` is the fragment.

## 5. HTTP and HTTPS

HTTP is an application-layer protocol used for request-response communication between clients and servers.

HTTPS is HTTP protected by TLS. TLS helps provide confidentiality and integrity in transit and helps the client authenticate the server when certificate validation succeeds. HTTPS does not, by itself, make an application free of vulnerabilities or guarantee correct authorization.

## 6. Why web application structure matters to security

A security tester needs to understand:
- Which data is controlled by the client.
- Which operations are performed by the server.
- Where input validation happens.
- How identity and permissions are checked.
- Which endpoints and APIs are exposed.
- How cookies, sessions, and browser security policies are used.

**Key lesson:** Never assume that a button being hidden or a field being disabled in the browser prevents a user from sending a crafted request. Security checks must be enforced by the server.

## 7. Revision points

- A browser is a client; it communicates with a server.
- HTML structures a page, CSS styles it, and JavaScript adds behavior.
- A URL identifies a resource and can include a path and query string.
- HTTP is request-response communication; HTTPS adds TLS protection in transit.
- Client-side controls are not a substitute for server-side security checks.

## 8. Practical follow-up

In an authorized training environment, use browser developer tools to observe a page request and identify its URL, method, request headers, response status, and response content. Record actual observations separately; none are claimed in this conceptual note.
