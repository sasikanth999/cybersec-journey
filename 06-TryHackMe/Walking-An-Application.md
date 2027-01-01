# Walking an Application

**Date:** 30 December 2026  
**Platform:** TryHackMe  
**Status:** Tasks 1–3 covered, Task 4 theory covered, practical pending.

## Task 1 – Introduction
Introduction to manually exploring web applications from a pentester's perspective.

## Task 2 – Exploring the Website
I learned that before testing a website, we should understand how it works instead of randomly trying things.

Things to look for:
- Login and registration pages
- Password reset
- Contact forms
- Customer account pages
- Ticket creation
- News and article pages
- URLs and parameters

Example: `/news/article?id=1`

Here `id` is a parameter. Changing values in an authorized lab can help understand how the application retrieves content.

**Authentication:** Who are you?
**Authorization:** What are you allowed to access?

## Task 3 – Viewing Page Source
Shortcut: Ctrl + U

Page source shows the HTML returned by the server. It can reveal information that is not immediately visible on the webpage.

### HTML comments
```html
<!-- developer note -->
```
Comments are not displayed normally but can be read in the source.

### Links
```html
<a href="/example">Example</a>
```
The href attribute shows the destination.

### Common directories
CSS and JavaScript file paths can reveal shared folders. In the lab, a publicly accessible backup was found through source investigation.

### Backup file
The lab referenced an old backup named tmp.zip. I learned why backup files should not be publicly accessible.

### Framework login
The authorized lab included a framework login endpoint. I obtained the flag in the lab. I also considered changing the password after login, but did not confirm a password-change feature.

### Security lessons
- Remove unnecessary comments from production HTML.
- Restrict access to backups and administration endpoints.
- Avoid exposing sensitive files publicly.
- Use strong credentials and proper access controls.

## Task 4 – Developer Tools (Theory covered)

Shortcut: F12

Developer tools have several useful tabs:
- Inspector / Elements: inspect HTML and CSS.
- Debugger / Sources: inspect JavaScript.
- Network: observe requests and responses.

### Client-side restrictions
The lesson demonstrates a premium content overlay. The example class is:

```html
<div class="premium-customer-blocker">
```

A CSS property such as `display: block` can be changed locally to `display: none`.

This only changes how the current browser renders the page. Refreshing generally resets the local edit.

### Important difference
Hiding an overlay is not necessarily the same as bypassing server-side authorization. If protected content is already sent to the browser, hiding it with CSS does not protect it. The server must verify permissions before sending sensitive content.

**Practical status:** Not completed. I will revisit the exercise tomorrow.

## Task 5 – Debugger / Sources (Theory covered)

**Date:** 31 December 2026

I learned how the browser's JavaScript debugger can help us understand what a web application is doing behind the scenes.

- In Firefox and Safari, this tool is called **Debugger**.
- In Google Chrome, it is called **Sources**.
- JavaScript files can be difficult to read when they are minified. The **Pretty Print** option formats the code so it is easier to inspect.
- A breakpoint pauses JavaScript execution at a selected line. This lets us inspect what happens when the code reaches that point.

### What the TryHackMe exercise covered

- Open the Contact page in the Acme IT Support lab.
- Find the JavaScript file named `flash.min.js`.
- Use Pretty Print to make the minified code easier to read.
- Set a breakpoint on line 110 at:

```javascript
flash['remove']();
```

- Refresh the page to make the code run and pause at the breakpoint. The exercise uses this to investigate the flash message and reveal the lab flag.

**Practical status:** The debugger method was covered in the lesson, but I have not confirmed the flag in my own lab run yet. I am not marking the practical exercise as completed.

## What I learned today
- Explore the website before testing.
- Read URLs and parameters carefully.
- Page source can expose useful information.
- Old backups can create security risks.
- Browser-side restrictions alone are not reliable security.
- Understand the difference between frontend changes and backend access control.

## Next session
- Finish Task 4 practical.
- Continue the remaining tasks in the room.
- Add only verified results and screenshots where appropriate.

## Scope
These notes are based on the authorized TryHackMe training lab and are for educational purposes.
