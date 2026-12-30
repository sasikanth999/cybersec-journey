# Walking an Application

Date: 30 December 2026
Platform: TryHackMe

## Task 1 – Introduction
Introduction to exploring a web application from a security testing perspective.

## Task 2 – Exploring the Website

I learned that before testing a website, I should understand what it does and map its features. I looked at pages such as the homepage, news, contact, customer login, signup, password reset and support tickets.

Important concepts:
- Endpoints: paths such as `/news` or `/customers/login`.
- Query parameters: `/news/article?id=1` uses an ID to request an article.
- Authentication: checking who a user is.
- Authorization: checking what that user can access.
- Hidden links are not a substitute for access control.

## Task 3 – Viewing Page Source

I used the page source concept (Ctrl+U) to learn how HTML can expose useful information.

- HTML comments (`<!-- comment -->`) can contain developer notes.
- Links use `<a href="...">`.
- CSS and JavaScript references can reveal directories worth reviewing in an authorized lab.
- Directory listing can expose files if the server allows it.
- Public backup files and exposed framework details can create security risks.
- Sensitive files should be removed from public access, and access should be enforced server-side.

I worked through the lab clues and reached the administration login. Lab credentials and flags are omitted from these public notes.

## Task 4 – Developer Tools (Pending)

Topics reviewed conceptually: Inspector, Debugger and Network tab. The practical exercise is still pending. Changing a page locally does not necessarily bypass server-side authorization.

## Next session
Complete Task 4 practical and continue the remaining room tasks.
