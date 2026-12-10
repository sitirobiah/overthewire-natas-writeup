# Natas 12 → 13

- **Vulnerability:** Unrestricted File Upload leading to Remote Code Execution (CWE-434), OWASP A04:2021 Insecure Design
- **Difficulty:** Hard
- **Tools:** Browser, Burp Suite

## Description
The level page provides an image upload form. Client-side JavaScript restricts the selectable file extension to image types (e.g. `.jpg`) before the file is submitted.

## Analysis
The restriction is enforced only in the browser, which means it only prevents selecting a disallowed file through the file picker UI — it does not stop the actual HTTP request from containing anything else. Since the upload request passes through the network as a normal POST request, an intercepting proxy can modify it after the client-side check has already passed. If the server does not independently verify the uploaded file's extension or content type, a file with executable code can be stored and later executed by the server.

`read.php`:
```php
<?php
echo file_get_contents("/etc/natas_webpass/natas13");
?>
```

## Exploitation
1. Log in with the credentials provided by OverTheWire and open the level page.
2. Create a file named `read.php` containing a short PHP script that reads and outputs the contents of `/etc/natas_webpass/natas13`.
3. Rename the file locally to end in `.jpg` (e.g. `read.php.jpg`) so the browser's client-side check allows it to be selected and submitted.
4. Start Burp Suite, enable intercept, and submit the upload form through the proxy.
5. In the intercepted request, edit the filename so the extension is `.php` instead of `.jpg`, then forward the request.
6. The server stores the file as a `.php` file and returns a link to the uploaded file. Opening that link causes the server to execute the PHP code instead of serving it as an image, revealing the password for the next level.

## Screenshot
![Natas 12 upload form and read.php source before upload](../assets/screenshots/natas12-13.png)

![Natas 12 Burp Suite intercept with filename changed from .jpg to .php](../assets/screenshots/natas12-13-burp.png)

![Natas 12 uploaded script output with password redacted](../assets/screenshots/natas12-13-result.png)

## Root Cause & Mitigation
- **Cause:** File type validation was performed only on the client. The server trusted the uploaded filename and stored it as-is in a location where it would be executed, without verifying the file's actual content or restricting what the webserver would execute.
- **Fix:** Validate file uploads on the server, not the client: check actual file content (e.g. magic bytes, MIME sniffing) rather than trusting the filename or extension. Store uploaded files outside the web root, or in a location configured to never execute scripts (e.g. disable PHP execution in the upload directory). Rename uploaded files to a generated, extension-less or fixed-extension identifier, and serve them through a controlled handler rather than directly from the filesystem.

## References
- [CWE-434: Unrestricted Upload of File with Dangerous Type](https://cwe.mitre.org/data/definitions/434.html)
- [OWASP Top 10 A04:2021 Insecure Design](https://owasp.org/Top10/A04_2021-Insecure_Design/)

---
[⬅ Previous](natas11-12.md) · [All levels](../README.md) · [Next ➡](natas13-14.md)
