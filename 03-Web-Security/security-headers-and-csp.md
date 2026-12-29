# Security Headers and Content Security Policy (CSP)

- **Study date:** 2026-12-29
- **Learning area:** Web Security
- **Type:** Concept lesson and question review

## 1. What are HTTP security headers?

HTTP security headers are response headers through which a server can communicate security-related policies to a browser. They help the browser handle content and connections more safely.

Headers are only one part of application security. They do not replace secure coding, server-side authorization, input validation, or correct session management.

## 2. Content Security Policy (CSP)

Content Security Policy is a browser-enforced policy that helps control which sources a page may load resources from. It can reduce the impact of some content-injection attacks, including certain cross-site scripting (XSS) attacks.

A server commonly delivers CSP using the `Content-Security-Policy` response header.

Example policy:

```http
Content-Security-Policy: default-src 'self'; script-src 'self'
```

This illustrative policy uses the page's own origin as the default allowed source and restricts scripts to that origin. Real policies need to be tailored to an application's requirements and tested for compatibility.

### CSP directives

| Directive | Purpose |
|---|---|
| `default-src` | Fallback source policy for resource types without a more specific directive |
| `script-src` | Controls permitted sources for JavaScript |
| `style-src` | Controls permitted sources for styles |
| `img-src` | Controls permitted image sources |
| `connect-src` | Controls destinations for script-driven connections such as fetch and XMLHttpRequest |

### Important question from the lesson

**Question:** In a Content Security Policy (CSP) configuration, which property can be set to define where scripts can be loaded from?

**Answer:** `script-src`.

**Why:** The directive name combines `script` (the resource type) and `src` (the source). It specifies permitted sources for JavaScript.

## 3. HTTP Strict Transport Security (HSTS)

HSTS is delivered through the `Strict-Transport-Security` response header. It tells supporting browsers to use HTTPS for future connections to the host for the policy's lifetime.

HSTS helps reduce downgrade and accidental insecure-HTTP connection risks. It must be deployed carefully, especially when using subdomain or preload options.

## 4. X-Content-Type-Options: nosniff

The response header:

```http
X-Content-Type-Options: nosniff
```

instructs browsers not to perform MIME-type sniffing in situations covered by the policy. This helps reduce risks caused by browsers interpreting content as a different type from the one declared by the server.

Memory aid: **nosniff = do not guess the content type.**

## 5. Referrer-Policy

The `Referrer-Policy` response header controls how much referrer information the browser sends when navigating from one page to another.

It helps limit unintended disclosure of URL information. The policy should balance privacy and application requirements.

Memory aid: **Referrer-Policy = control what previous-page information is shared.**

## 6. Quick comparison

| Header / policy | Easy memory aid |
|---|---|
| Content-Security-Policy | Restrict where resources can load from |
| `script-src` | Restrict sources for JavaScript |
| Strict-Transport-Security (HSTS) | Prefer HTTPS for future connections |
| X-Content-Type-Options: nosniff | Do not MIME-sniff |
| Referrer-Policy | Control referrer information |

## 7. Common misunderstandings

- CSP is not a single source list; it is a policy with directives.
- `script-src` is the CSP directive for script sources.
- HSTS does not fix insecure application logic; it enforces HTTPS behavior in supporting browsers.
- `nosniff` does not validate uploaded files or replace correct Content-Type handling.
- Referrer-Policy does not hide all browsing activity; it controls referrer information sent by the browser.

## 8. Practical follow-up

In an authorized lab, inspect a response's headers using browser developer tools or Burp Suite. Record which security headers are present and explain what each policy does. Do not infer that a site is secure merely because these headers are present.
