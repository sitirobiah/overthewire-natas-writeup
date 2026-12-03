# Natas 0 → 1
- **Vulnerability:** Information Disclosure (CWE-615), OWASP A05:2021 Security Misconfiguration
- **Difficulty:** Easy
- **Tools:** Browser DevTools

## Description
The level shows a plain page stating that the password for the next level is on this page. There is no visible link, form, or input.

## Analysis
The password is not visible in the rendered page, so it must exist in the page source. Anything the server sends to the browser can be read by the user, including HTML comments, which are not displayed but are still delivered.

## Exploitation
1. Open the level page in the browser and log in with the credentials provided by OverTheWire.
2. Open DevTools (`F12`) and go to the **Elements** tab.
3. Expand the `<body>` tag and read the HTML comment inside it. It contains the password for the next level.

```html
<!-- The password for natas1 is [REDACTED] -->
```

## Screenshot
![Natas 0 HTML comment in DevTools](../assets/screenshots/natas00-01-page.png)

## Root Cause & Mitigation
- **Cause:** A credential was placed in an HTML comment. Comments are sent to every visitor, so hiding data there provides no protection.
- **Fix:** Never store secrets, credentials, or internal notes in client-side code. Keep them on the server, and strip comments from production HTML.

## References
- [CWE-615: Inclusion of Sensitive Information in Source Code Comments](https://cwe.mitre.org/data/definitions/615.html)
- [OWASP Top 10 A05:2021 Security Misconfiguration](https://owasp.org/Top10/A05_2021-Security_Misconfiguration/)

---
[All levels](../README.md) · [Next ➡](natas01-02.md)
