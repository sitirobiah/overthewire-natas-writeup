# Natas 1 → 2

- **Vulnerability:** Client-Side Enforcement of Server-Side Security (CWE-602) / Information Disclosure (CWE-615), under OWASP A05:2021 Security Misconfiguration.
- **Difficulty:** Easy
- **Tools:** Browser DevTools

## Description
The level page states that the password is on the page, but that right-clicking is blocked. The page shows no visible link, form, or input.

## Analysis
The right-click restriction is enforced by JavaScript running in the browser. Anything that runs on the client can be bypassed, because the user controls the browser. The block only hides the context menu. It does not stop the browser from receiving or displaying the page source, so the password is still delivered to every visitor.

## Exploitation
1. Open the level page and log in with the credentials provided by OverTheWire.
2. Right-click on the page and choose **Inspect** to open DevTools. The same result is available with `F12` or `Ctrl+U` (View Source).
3. In the **Elements** tab, expand the `<body>` tag and read the HTML comment inside it. It contains the password for the next level.

```html
<!-- The password for natas2 is [REDACTED] -->
```

## Screenshot
![Natas 1 HTML comment in DevTools](../assets/screenshots/natas01-02.png)

## Root Cause & Mitigation
- **Cause:** The developer relied on a client-side restriction (blocking right-click) to protect sensitive data, and the password was left in an HTML comment. Client-side checks are not a security control, since users can bypass them with DevTools, keyboard shortcuts, or by disabling JavaScript.
- **Fix:** Never place secrets in HTML, comments, or JavaScript sent to the browser. Enforce access control on the server. Treat any client-side restriction as a usability feature only, never as protection.

## References
- [CWE-602: Client-Side Enforcement of Server-Side Security](https://cwe.mitre.org/data/definitions/602.html)
- [CWE-615: Inclusion of Sensitive Information in Source Code Comments](https://cwe.mitre.org/data/definitions/615.html)
- [OWASP Top 10 A05:2021 Security Misconfiguration](https://owasp.org/Top10/A05_2021-Security_Misconfiguration/)

---
[⬅ Previous](natas00-01.md) · [All levels](../README.md) · [Next ➡](natas02-03.md)
