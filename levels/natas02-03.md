# Natas 2 → 3

- **Vulnerability:** Directory Listing / Information Disclosure (CWE-548), under OWASP A05:2021 Security Misconfiguration.
- **Difficulty:** Easy
- **Tools:** Browser, Browser DevTools

## Description
The level page states that there is nothing on the page. The rendered page shows no visible link, form, or input.

## Analysis
Inspecting the HTML shows an image loaded from a `/files/` path. Since the page itself contains nothing useful, the `/files/` folder is worth checking. Requesting the folder directly, without a filename, returns a listing instead of an error, which means the web server has directory listing enabled.

## Exploitation
1. Log in with the credentials provided by OverTheWire and open DevTools (`F12`).
2. In the **Elements** tab, find the `<img>` tag in the `<body>` and note its `src` path, which points to the `/files/` folder.
3. Open `http://natas2.natas.labs.overthewire.org/files/` in the browser. The server lists 3 files.
4. Open the `.txt` file from the listing. It contains credentials, including the password for the next level.

## Screenshot
![Natas 2 directory listing of /files/](../assets/screenshots/natas02-03.png)

![Natas 2 text file contents with credentials redacted](../assets/screenshots/natas02-03-filee.png)

## Root Cause & Mitigation
- **Cause:** Directory listing is enabled on the web server, so anyone can browse a folder's contents. A file containing credentials was also stored in a publicly accessible web directory.
- **Fix:** Disable directory listing (for Apache, remove `Indexes` from the `Options` directive). Never store credentials or other sensitive files in the web root. Restrict access to non-public folders.

## References
- [CWE-548: Exposure of Information Through Directory Listing](https://cwe.mitre.org/data/definitions/548.html)
- [OWASP Top 10 A05:2021 Security Misconfiguration](https://owasp.org/Top10/A05_2021-Security_Misconfiguration/)

---
[⬅ Previous](natas01-02.md) · [All levels](../README.md) · [Next ➡](natas03-04.md)
