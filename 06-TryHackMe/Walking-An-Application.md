# Walking an Application

**Platform:** TryHackMe  
**Date studied:** 30 December 2026 – 1 January 2027  
**Area:** Web Application Security  
**Status:** Room lessons reviewed. Flags confirmed for Tasks 5 and 6. Task 7 practical details are not yet confirmed.

## Introduction

In this room, I practised looking at a web application manually using the browser. The main idea is to understand how a website works before using automated tools.

I learned to look at the pages, source code, developer tools, network requests and browser storage.

## Task 1 – Introduction

This was the room introduction, not a practical task.

## Task 2 – Exploring the Website

I learned that before testing a website, I should explore it and understand its normal features.

Things to look for include:

- Login and registration pages
- Password reset
- Contact forms
- Customer account pages
- Ticket creation
- News and article pages
- URLs and parameters

Example:

```text
/news/article?id=1
```

Here, `id` is a URL parameter. In an authorised lab, changing parameter values can help me understand how the application retrieves information.

**Authentication** means proving who you are.  
**Authorization** means checking what you are allowed to access.

## Task 3 – Viewing Page Source

Shortcut: `Ctrl + U`

Page source shows the HTML returned to the browser. It can contain information that is not immediately visible on the webpage.

Things I learned to look for:

- HTML comments
- Links and their destinations
- JavaScript and CSS file paths
- Hidden or interesting page references
- Accidentally exposed files

Example of an HTML comment:

```html
<!-- developer note -->
```

Comments are not normally displayed on the page, but anyone who can view the source can read them.

Example of a link:

```html
<a href="/example">Example</a>
```

The `href` attribute shows where the link goes.

**Security lesson:** Developers should avoid leaving sensitive information in comments and should not expose backup files or private resources publicly.

## Task 4 – Developer Tools: Inspector

Shortcut: `F12`

The Inspector (called Elements in Chrome) lets me examine the HTML and CSS used to display a webpage.

In the exercise, I inspected an element with this class:

```html
<div class="premium-customer-blocker">
```

I learned that changing a CSS property such as `display: block` to `display: none` can hide an element in my own browser.

This is only a local visual change. It does not automatically give me permission to access protected information. A refresh can restore the original page.

**Important security point:** Hiding content with CSS is not proper access control if the sensitive content has already been sent to the browser. The server must check permissions before returning protected data.

**Practical completion:** I studied this Inspector exercise. I have not separately confirmed the final practical result in these notes.

## Task 5 – Developer Tools: Debugger

The Debugger helps me inspect JavaScript and understand what happens when code runs.

- Firefox and Safari call this tool **Debugger**.
- Chrome calls it **Sources**.
- Minification removes unnecessary spaces, tabs and line breaks to reduce file size.
- Obfuscation makes code harder to understand.
- Pretty Print formats minified code so it is easier to read.
- A breakpoint pauses JavaScript execution at a selected line.

In the TryHackMe exercise, I opened `flash.min.js`, used Pretty Print and found this line:

```javascript
flash['remove']();
```

I placed a breakpoint on the line and refreshed the page. The debugger paused before the flash message was removed, allowing me to inspect what was happening and reveal the lab flag.

**Result:** I found the flag in the lab.

**Real-world use:** A pentester can use the debugger to understand JavaScript execution, inspect variables and investigate client-side application logic.

## Task 6 – Developer Tools: Network

The Network tab records requests made by the browser when a webpage loads or when I interact with it.

I learned that it can show requests for:

- HTML pages
- CSS and JavaScript files
- Images
- API data
- Form submissions

### AJAX

AJAX allows a webpage to send and receive data in the background without needing to reload the whole page.

In the exercise, I opened the Contact page, kept the Network tab open, filled in the contact form and clicked **Send Message**. A new request appeared in the Network tab.

I examined the request and learned about:

- **Headers:** Information about the request and response.
- **Cookies:** Cookie data sent with the request.
- **Request / Payload:** Data submitted by the form.
- **Response:** Data returned by the server.

I followed the page used to process the form submission and found the lab flag.

**Result:** I found the flag in the lab.

**Real-world use:** The Network tab helps me understand how the browser communicates with the server and inspect form submissions, request parameters, cookies, headers and responses.

## Task 7 – Developer Tools: Storage

The Storage tab shows data that a website stores in the browser.

I learned about four storage options:

| Storage | What it does |
|---|---|
| Local Storage | Keeps data in the browser until it is removed. It normally remains after closing the browser. |
| Session Storage | Stores data for a particular tab/session and is normally cleared when that tab is closed. |
| Cookies | Small pieces of data used for things such as session management and preferences. |
| Cache Storage | Stores resources such as scripts and images for reuse. |

### Cookie security attributes

Cookies are important during a manual web application assessment because they may contain session identifiers or other authentication-related data.

I learned these three attributes:

| Attribute | Purpose |
|---|---|
| `HttpOnly` | Prevents JavaScript from reading the cookie. |
| `Secure` | Allows the cookie to be sent only over HTTPS. |
| `SameSite` | Controls when cookies are sent with cross-site requests and helps reduce CSRF risk. |

A session cookie should be protected carefully. If an attacker gets a valid session cookie, they may be able to act as that user, depending on the application's protections.

**Practical exercise described by the room:** Create an account at the lab's signup page, open the Storage tab and inspect the website's cookies.

**Practical completion:** I reviewed the task instructions and concepts. I have not recorded the signup and cookie-inspection result, so I am not marking that practical step as completed yet.

**Safety note:** Do not share real session cookies, tokens or passwords in public notes or screenshots.

## Final Room Summary

This room taught me to manually inspect a web application using only the browser.

The main things I practised or studied were:

1. Exploring the website and understanding its features.
2. Checking page source for comments, links and exposed information.
3. Inspecting HTML and CSS with the Inspector.
4. Using the Debugger, Pretty Print and breakpoints to understand JavaScript.
5. Watching network requests and form submissions in the Network tab.
6. Understanding browser storage and cookie security attributes.

The main lesson for me is that I should understand how an application works before depending on automated scanners. Careful observation can reveal useful information and possible security weaknesses.

## What I Need to Remember

- A client-side change does not mean server-side access control has been bypassed.
- Minification and obfuscation are different.
- Breakpoints pause JavaScript execution.
- AJAX sends and receives data in the background.
- Network requests can reveal how forms and other features communicate with the server.
- Cookies and browser storage may contain sensitive session-related information.
- Never publish real credentials, session tokens or private user data.

## Scope and Notes

All practical testing described here belongs to the authorised TryHackMe training environment. I have recorded only the results I confirmed during the exercises. Where I have not confirmed a practical result, I have left it marked as unconfirmed.
