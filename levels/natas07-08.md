# Natas 7 → 8

- **Vulnerability:** Local File Inclusion / Path Traversal (CWE-98, CWE-22), OWASP A03:2021 Injection
- **Difficulty:** Easy
- **Tools:** Browser, Browser DevTools

## Description
The level page has "Home" and "About" links. Clicking them changes the `page` parameter in the URL, which the application uses to decide what content to display.

## Analysis
The page's HTML contains a comment revealing the path to the next level's password file on the server (`/etc/natas_webpass/natas8`). Since the `page` parameter controls which file the application includes and renders, supplying a path directly may cause the server to include and display an arbitrary file instead of one of the intended pages.

## Exploitation
1. Log in with the credentials provided by OverTheWire and open the level page.
2. View the page source. A comment reveals the path `/etc/natas_webpass/natas8`.
3. Change the `page` parameter in the URL to that path:

```text
http://natas7.natas.labs.overthewire.org/index.php?page=/etc/natas_webpass/natas8
```

4. The server includes the file directly and displays its contents, which is the password for the next level.

## Screenshot
![Natas 7 home page with Home and About links](../assets/screenshots/natas07-08.png)

![Natas 7 HTML comment revealing the password file path](../assets/screenshots/natas07-08-source.png)

![Natas 7 LFI via the page parameter, password redacted](../assets/screenshots/natas07-08-lfi.png)

## Root Cause & Mitigation
- **Cause:** The application used an unvalidated user-supplied value (`page`) directly in a file include operation, allowing an attacker to specify an arbitrary file path instead of one of the intended page names. The path to a sensitive file was also disclosed in an HTML comment.
- **Fix:** Never pass user input directly into a file include or path operation. Use a fixed allow-list of valid page names (e.g. `home`, `about`) and map them internally to file paths, rejecting anything not on the list. Store sensitive files outside the web root and restrict file-system permissions so the web server cannot read them. Remove debug comments and internal paths from production code.

## References
- [CWE-98: Improper Control of Filename for Include/Require Statement in PHP Program](https://cwe.mitre.org/data/definitions/98.html)
- [CWE-22: Improper Limitation of a Pathname to a Restricted Directory (Path Traversal)](https://cwe.mitre.org/data/definitions/22.html)
- [OWASP Top 10 A03:2021 Injection](https://owasp.org/Top10/A03_2021-Injection/)

---
[⬅ Previous](natas06-07.md) · [All levels](../README.md) · [Next ➡](natas08-09.md)
