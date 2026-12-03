# Natas 3 → 4

- **Vulnerability:** Information Disclosure via robots.txt and Directory Listing (CWE-200, CWE-548), OWASP A05:2021 Security Misconfiguration
- **Difficulty:** Easy
- **Tools:** Browser, Browser DevTools

## Description
The level page states that there is nothing on it, and a hint in the page suggests that even search engines will not find its content. No link, form, or input is visible.

## Analysis
The hint about search engines points to `robots.txt`, a file that tells crawlers which paths not to index. Listing a path there does not protect it. The file is public, so it tells anyone exactly where the hidden content is.

## Exploitation
1. Log in with the credentials provided by OverTheWire and open the level page.
2. Request `/robots.txt` on the level's domain. It contains a `Disallow` entry that reveals a hidden folder.
3. Open that folder in the browser. The server shows a directory listing containing a `.txt` file.
4. Open the `.txt` file. It contains credentials, including the password for the next level.

## Screenshot
![Natas 3 robots.txt with a Disallow entry](../assets/screenshots/natas03-04.png)

![Natas 3 hidden folder listing](../assets/screenshots/natas03-04-folder.png)

![Natas 3 text file contents with credentials redacted](../assets/screenshots/natas03-04-file.png)

## Root Cause & Mitigation
- **Cause:** The developer relied on `robots.txt` to hide a sensitive folder. The file is publicly readable, so it advertises the hidden path instead of protecting it. Directory listing was also enabled, and a file containing credentials was stored in a publicly accessible location.
- **Fix:** Never use `robots.txt` as an access control. Protect sensitive paths with authentication and server-side authorization. Disable directory listing (for Apache, remove `Indexes` from `Options`), and never store credentials in the web root.

## References
- [CWE-200: Exposure of Sensitive Information to an Unauthorized Actor](https://cwe.mitre.org/data/definitions/200.html)
- [CWE-548: Exposure of Information Through Directory Listing](https://cwe.mitre.org/data/definitions/548.html)
- [OWASP Top 10 A05:2021 Security Misconfiguration](https://owasp.org/Top10/A05_2021-Security_Misconfiguration/)

---
[⬅ Previous](natas02-03.md) · [All levels](../README.md) · [Next ➡](natas04-05.md)
