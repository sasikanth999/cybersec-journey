# Web Applications Basics — Quiz and Revision Log

This file records only quiz information that can be verified from the study history. It does not reconstruct missing question wording or invent scores.

## 1. HTTP knowledge check — 2026-12-28

- **Result:** 5/5
- **Status:** Completed
- **Topics reviewed:** HTTP request and response direction, HTTP message structure, status code 200 OK, and common HTTP methods.

The review reinforced:
- Requests travel from client to server.
- Responses travel from server to client.
- HTTP messages use a start line, headers, a blank-line separator, and an optional body.
- 200 OK indicates that the request succeeded.
- GET and POST were compared, and PUT, PATCH, and DELETE were introduced.

The original five question wordings and options are not available in the retrieved record, so they are not reproduced.

## 2. Request headers and body formats quiz — 2026-12-29

- **Submitted answers:** B, A, C, A, C, A, B, A, B, B
- **Score:** Not recorded
- **Status:** Answers submitted; grading not available in the retrieved record

Topics covered before the quiz:
- Host, User-Agent, Referer, Cookie, and Content-Type request headers.
- URL-encoded form data.
- Multipart form data.
- JSON.
- XML.

The original ten questions and answer options are not available in the retrieved record. The answer sequence is preserved as submitted, without assigning a score or claiming correctness.

## 3. CSP question — 2026-12-29

**Question:** In a Content Security Policy (CSP) configuration, which property can be set to define where scripts can be loaded from?

**Correct answer:** `script-src`.

**Explanation:** `script-src` is the CSP directive that controls permitted sources for JavaScript.

## 4. Quick revision table

| Concept | Remember |
|---|---|
| HTTP request | Client to server |
| HTTP response | Server to client |
| 200 OK | Request succeeded |
| GET | Usually retrieves a resource |
| POST | Usually submits data or requests an operation |
| Content-Type | Describes the media type of a request or response body |
| JSON | Structured data format common in APIs |
| Multipart form data | Commonly used for forms with file uploads |
| Authentication | Establishes identity |
| Authorization | Determines permissions |
| CSP | Browser policy controlling resource sources |
| script-src | CSP directive for JavaScript sources |
| HSTS | Tells supporting browsers to use HTTPS for future connections |
| nosniff | Prevents MIME-type sniffing in covered situations |
| Referrer-Policy | Controls referrer information sent by the browser |

## 5. Topics to practice next

- Identify each part of a raw HTTP request and response.
- Compare GET, POST, PUT, PATCH, and DELETE.
- Identify request body formats from Content-Type.
- Inspect API requests and responses in an authorized lab.
- Read CSP and other security headers from real lab responses.
- Practice explaining authentication versus authorization.

---
*Accuracy note: This revision log preserves verified scores and submitted answers only. Missing quiz questions, options, and grades have not been reconstructed.*
