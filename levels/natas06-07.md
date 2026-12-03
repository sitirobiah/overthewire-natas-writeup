# Natas 6 → 7

- **Vulnerability:** Sensitive Include File Exposed in Web Root (CWE-540, CWE-538, CWE-798), OWASP A05:2021 Security Misconfiguration
- **Difficulty:** Easy
- **Tools:** Browser, Browser DevTools

## Description
The level page shows a form asking for a secret. Submitting a wrong value returns an error. The page also offers a link to view its source code.

## Analysis
The page source shows that the secret is loaded from a separate file through an `include` statement. The path of that file is visible in the source. The file uses the `.inc` extension, which the web server does not execute as code, so it is returned as plain text to anyone who requests it. This exposes the value that the form is supposed to protect.

## Exploitation
1. Log in with the credentials provided by OverTheWire and open the level page.
2. View the page source and find the `include` statement that loads the secret from a file.
3. Open that path directly in the browser: `http://natas6.natas.labs.overthewire.org/includes/secret.inc`.
4. Read the secret value shown in the response.
5. Enter the secret in the form on the level page and submit it. The server returns "Access granted" and the password for the next level.

```php
include "includes/secret.inc";
```

```text
GET /includes/secret.inc   →   $secret = "[REDACTED]";
```

## Screenshot
![Natas 6 page source showing the include statement](../assets/screenshots/natas06-07.png)

![Natas 6 secret.inc served as plain text, secret redacted](../assets/screenshots/natas06-07-secret.png)

![Natas 6 access granted with password redacted](../assets/screenshots/natas06-07-result.png)

## Root Cause & Mitigation
- **Cause:** A file containing a hard-coded secret was stored inside the web root with an extension (`.inc`) that the server does not process, so its contents were served as plain text. The path was also revealed in the page source.
- **Fix:** Store include files and secrets outside the web root. Use the `.php` extension for include files so the server executes them instead of displaying them, or block direct access to the `includes/` folder in the server configuration. Do not hard-code secrets in source files. Use environment variables or a secrets manager, and compare user input against a stored hash rather than a plain value.

## References
- [CWE-540: Inclusion of Sensitive Information in Source Code](https://cwe.mitre.org/data/definitions/540.html)
- [CWE-538: Insertion of Sensitive Information into Externally-Accessible File or Directory](https://cwe.mitre.org/data/definitions/538.html)
- [CWE-798: Use of Hard-coded Credentials](https://cwe.mitre.org/data/definitions/798.html)
- [OWASP Top 10 A05:2021 Security Misconfiguration](https://owasp.org/Top10/A05_2021-Security_Misconfiguration/)

---
[⬅ Previous](natas05-06.md) · [All levels](../README.md) · [Next ➡](natas07-08.md)
