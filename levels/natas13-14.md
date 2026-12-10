# Natas 12 → 13

- **Vulnerability:** Unrestricted File Upload via Magic Byte Spoofing, leading to Remote Code Execution (CWE-434, CWE-646), OWASP A04:2021 Insecure Design
- **Difficulty:** Hard
- **Tools:** Browser, Burp Suite

## Description
The level page provides an image upload form. Client-side JavaScript restricts the selectable file extension to image types (e.g. `.jpg`), and the server additionally checks whether the uploaded file's content actually looks like an image before accepting it.

## Analysis
Two separate checks protect this upload: a client-side extension check (easily bypassed by intercepting the request) and a server-side content check that inspects the file's magic bytes — the first few bytes of a file that identify its real type, regardless of its extension or declared content type. A GIF file's magic bytes are the ASCII string `GIF89a`. By prepending exactly this string to a PHP script, the file satisfies the server's content check (it "looks like" a GIF) while the rest of the file still contains valid, executable PHP code. PHP ignores the leading `GIF89a` text as harmless output; it is simply printed before the real output of the script.

`read.php`:
```php
GIF89a<?php
echo file_get_contents("/etc/natas_webpass/natas13");
?>
```

## Exploitation
1. Log in with the credentials provided by OverTheWire and open the level page.
2. Create a file named `read.php` whose very first bytes are the literal string `GIF89a`, immediately followed by a PHP script that reads and outputs the contents of `/etc/natas_webpass/natas13`.
3. Rename the file locally to end in `.jpg` (e.g. `read.php.jpg`) so the browser's client-side check allows it to be selected and submitted.
4. Start Burp Suite, enable intercept, and submit the upload form through the proxy.
5. In the intercepted request, edit the filename so the extension is `.php` instead of `.jpg`, then forward the request. The file content (starting with `GIF89a`) passes the server's content check unchanged.
6. The server stores the file as a `.php` file and returns a link to it. Opening that link causes the server to execute the PHP code. The `GIF89a` text is printed first, followed on the next line by the password for the next level.
7. Remove the leading `GIF89a` text from the output before using the remaining string as the password — it is not part of the password itself.

## Screenshot
![Natas 12 upload form and read.php source with GIF89a header before upload](../assets/screenshots/natas12-13.png)

![Natas 12 Burp Suite intercept with filename changed from .jpg to .php](../assets/screenshots/natas12-13-burp.png)

![Natas 12 uploaded script output with password redacted](../assets/screenshots/natas12-13-result.png)

## Root Cause & Mitigation
- **Cause:** The application validated uploaded files using only their magic bytes (file signature) and relied on the client to send the correct extension. Checking magic bytes alone cannot distinguish "a GIF" from "a PHP script with a GIF signature prepended", and neither check restricted what the webserver would actually execute from the upload directory.
- **Fix:** Validate uploads server-side using multiple independent checks: enforce an allow-list of file extensions, verify the MIME type reported by a trusted content-inspection library (not just leading bytes), and reject files containing executable code regardless of their declared type. Store uploaded files outside the web root, or in a directory configured to never execute scripts (e.g. disable PHP execution for the upload folder via web server configuration). Rename uploaded files to a generated identifier and serve them through a controlled handler rather than directly from the filesystem.

## References
- [CWE-434: Unrestricted Upload of File with Dangerous Type](https://cwe.mitre.org/data/definitions/434.html)
- [CWE-646: Reliance on File Name or Extension of Externally-Supplied File](https://cwe.mitre.org/data/definitions/646.html)
- [OWASP Top 10 A04:2021 Insecure Design](https://owasp.org/Top10/A04_2021-Insecure_Design/)

---
[⬅ Previous](natas11-12.md) · [All levels](../README.md) · [Next ➡](natas13-14.md)
