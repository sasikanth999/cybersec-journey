# APIs and API Security

- **Study date:** 2026-12-29
- **Learning area:** Web Security
- **Type:** Concept lesson

## 1. What is an API?

API stands for **Application Programming Interface**. It is a defined way for one software component to communicate with another.

A web API commonly exposes endpoints that clients can call using HTTP. The server processes the request and returns a response, often in JSON format.

### Simple analogy

Think of a restaurant:
- The customer is the client.
- The menu describes available operations.
- The waiter carries the order to the kitchen.
- The kitchen processes the order.
- The waiter returns the result.

The API defines how the client can request a service and what kind of response it can expect. The analogy is only a learning aid; real APIs have formal request and response rules.

## 2. Website versus API

A website is commonly designed to present information and interactive pages to people through a browser. An API is designed to expose data or operations to other software.

They can be part of the same application. A browser-based website may use APIs behind the scenes to load account details, products, or messages.

## 3. Endpoints and HTTP methods

An **endpoint** is a URL or route through which an API exposes an operation or resource.

Examples of illustrative endpoint patterns:

| Example endpoint | Possible purpose |
|---|---|
| `GET /api/products` | Retrieve a product list |
| `GET /api/products/25` | Retrieve one product |
| `POST /api/orders` | Submit a new order |
| `PATCH /api/profile` | Update part of a profile |

These are examples, not claims about a real service. Actual API behavior depends on its documentation and implementation.

## 4. JSON API response

An API may return structured JSON, for example:

```json
{
  "temperature": 29,
  "unit": "C",
  "condition": "Cloudy"
}
```

The client can read the fields and display the information in its interface.

## 5. API security fundamentals

### Authentication

Authentication establishes who or what is making a request. Examples include sessions, API keys, and tokens. The correct mechanism depends on the application.

### Authorization

Authorization determines what an authenticated user or service is allowed to do. Authentication does not automatically grant permission to every resource or operation.

### Object-level authorization (BOLA / IDOR)

An API may accept an object identifier, such as an account ID or order ID. The server must check that the current user is allowed to access that specific object. Changing an identifier must not allow one user to access another user's data.

BOLA (Broken Object Level Authorization) is a common API security risk. IDOR (Insecure Direct Object Reference) is a term often used when an object reference can be manipulated to access data without proper authorization.

### Excessive data exposure

An API should return only the information the client needs and is authorized to receive. Sensitive fields should not be exposed merely because the client interface does not display them.

### Rate limiting and abuse controls

Rate limiting can help control excessive request volume. It should be combined with appropriate authentication, monitoring, and business-logic protections.

## 6. Tools for learning and inspection

In authorized environments, useful tools include:
- **Browser developer tools:** inspect requests initiated by a web page.
- **Burp Suite:** intercept and inspect HTTP traffic in a test environment.
- **Postman:** construct and send API requests.
- **curl:** send HTTP requests from a command line.

A tool does not grant permission to test a system. Only assess systems you own or have explicit authorization to test.

## 7. API testing questions

When reviewing an API in a lab, ask:
1. What endpoint is being called?
2. Which HTTP method is used?
3. What parameters or body fields are sent?
4. How does the client authenticate?
5. Does the server check authorization for the requested object?
6. Does the response contain only permitted data?
7. Are errors and rate limits handled safely?

## 8. Key distinction

- **Authentication:** Who are you?
- **Authorization:** What are you allowed to access or do?

Both must be enforced by the server. Hiding a button in the browser is not an authorization control.
