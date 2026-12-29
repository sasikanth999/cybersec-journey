# HTTP Request Body Formats

- **Study date:** 2026-12-29
- **Learning area:** Web Security
- **Type:** Concept lesson

## 1. What is a request body?

An HTTP request body is the part of a request that carries data to the server. It is commonly used with methods such as POST and PUT, and may also be used with other methods depending on the application.

The `Content-Type` request header tells the server what media type the body uses. The server should parse the body according to the expected format and validate the submitted data.

## 2. URL-encoded form data

Common media type: `application/x-www-form-urlencoded`

Form fields are represented as key-value pairs. Special characters are encoded so they can be safely represented in the form body.

Example:

```text
username=alex&city=Guntur
```

- `username` and `city` are field names.
- `alex` and `Guntur` are their values.
- `&` separates fields.

This format is commonly used for traditional HTML form submissions.

## 3. Multipart form data

Common media type: `multipart/form-data`

This format divides a body into separate parts, each with its own headers and content. It is commonly used when a form submits a file along with ordinary fields.

A multipart request uses a boundary to separate the parts. The browser typically generates the correct boundary when submitting a multipart form.

Security considerations:
- Enforce upload size limits.
- Validate file type and content on the server.
- Do not rely only on the filename or client-provided Content-Type.
- Store uploads safely and prevent unintended execution.
- Apply authorization checks to upload and download operations.

## 4. JSON

Common media type: `application/json`

JSON (JavaScript Object Notation) is a structured data format widely used by web APIs.

Example:

```json
{
  "username": "alex",
  "active": true,
  "roles": ["learner", "tester"]
}
```

JSON supports objects, arrays, strings, numbers, booleans, and null values.

Security considerations:
- Validate the structure and values on the server.
- Enforce authorization for every requested operation and object.
- Avoid returning sensitive fields unnecessarily.
- Handle unexpected or malformed input safely.

## 5. XML

Common media type: `application/xml` (other XML media types also exist)

XML (Extensible Markup Language) represents structured information using elements and attributes.

Example:

```xml
<user>
  <username>alex</username>
  <active>true</active>
</user>
```

Security considerations:
- Configure XML parsers securely.
- Disable external entity processing when it is not required.
- Be aware of XML External Entity (XXE) risks in applications that process untrusted XML.
- Validate data and handle parsing errors safely.

## 6. How to identify a body format

When inspecting an authorized HTTP request, look at the `Content-Type` header and then inspect the body.

| Content-Type | Likely format |
|---|---|
| application/x-www-form-urlencoded | URL-encoded form fields |
| multipart/form-data; boundary=... | Multipart form |
| application/json | JSON |
| application/xml | XML |

The header is a clue, not a guarantee that the body is valid or safe. The server must validate it.

## 7. Important security principle

Client-side validation improves usability but can be bypassed. Treat all client-submitted data as untrusted and validate it on the server.

## 8. Knowledge review

The user answered a ten-question review on request headers and body formats on 2026-12-29. The submitted answer sequence was:

`B, A, C, A, C, A, B, A, B, B`

The original quiz questions and answer options were not available in the retrieved record, so this answer sequence is preserved without assigning a score or inventing explanations.

## 9. Practical follow-up

Use browser developer tools or Burp Suite in an authorized lab to observe one request for each format where available. Record the actual Content-Type and body structure, removing credentials and personal data before saving evidence.
