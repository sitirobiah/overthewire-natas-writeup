# Natas 4 → 5

- **Vulnerability:** Reliance on the HTTP Referer header for access control (CWE-293, CWE-807), OWASP A01:2021 Broken Access Control
- **Difficulty:** Easy
- **Tools:** Browser, curl

## Description
The level page shows an "Access disallowed" message, stating that visitors must come from the Natas 5 page. Access is granted only if the request appears to originate from that page.

## Analysis
The server decides whether to grant access by reading the `Referer` header, which tells the server which page the visitor came from. This header is set by the client, so the client can set it to any value. A check that depends on it can be bypassed by sending a forged header.

## Exploitation
1. Log in with the credentials provided by OverTheWire and open the level page. Note the message stating the required origin.
2. Send the request with curl, using `-e` to set the `Referer` header to the required origin and `-u` to provide the login credentials.
3. Read the response. The server now returns "Access granted" and the password for the next level.

```bash
curl -u natas4:[REDACTED] -e "http://natas5.natas.labs.overthewire.org/" http://natas4.natas.labs.overthewire.org/
```

| Flag | Purpose |
|------|---------|
| `-u natas4:[REDACTED]` | HTTP Basic Auth credentials for the level |
| `-e "http://natas5.natas.labs.overthewire.org/"` | Sets the `Referer` header to the origin the server expects |
| `http://natas4.natas.labs.overthewire.org/` | The target page |

## Screenshot
![Natas 4 access disallowed message](../assets/screenshots/natas04-05.png)

![Natas 4 curl request with forged Referer header, credentials redacted](../assets/screenshots/natas04-05-curl.png)

## Root Cause & Mitigation
- **Cause:** The application trusted the `Referer` header to decide who may access the page. Headers are controlled by the client, so they can be edited or forged with tools such as curl or a proxy.
- **Fix:** Never base authorization on client-controlled values such as `Referer`, `Origin`, or `User-Agent`. Enforce access control on the server using authenticated sessions and permission checks. Use these headers only as a supplementary signal (for example, CSRF defense in depth), never as the only check.

## References
- [CWE-293: Using Referer Field for Authentication](https://cwe.mitre.org/data/definitions/293.html)
- [CWE-807: Reliance on Untrusted Inputs in a Security Decision](https://cwe.mitre.org/data/definitions/807.html)
- [OWASP Top 10 A01:2021 Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)

---
[⬅ Previous](natas03-04.md) · [All levels](../README.md) · [Next ➡](natas05-06.md)
