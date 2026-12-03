# Natas 5 → 6

- **Vulnerability:** Reliance on Cookies without Validation and Integrity Checking (CWE-565, CWE-807), OWASP A01:2021 Broken Access Control
- **Difficulty:** Easy
- **Tools:** Browser DevTools (Storage tab)

## Description
The level page shows the message "Access disallowed. You are not logged in", even though the visitor has already authenticated with the level credentials.

## Analysis
The application tracks the login state in a cookie named `loggedin`. In the browser's Storage tab, this cookie has the value `0`, and it is not marked `HttpOnly`. Since cookies are stored on the client, the user can read and edit them. If the server trusts this value without verifying it, changing it is enough to change the login state.

## Exploitation
1. Log in with the credentials provided by OverTheWire and open the level page. The page reports that the visitor is not logged in.
2. Open DevTools (`F12`) and go to the **Storage** tab, then **Cookies**.
3. Find the cookie `loggedin`. Its value is `0`.
4. Edit the value from `0` to `1`.
5. Reload the page. The server now returns "Access granted" and the password for the next level.

```text
Cookie: loggedin=0   →   loggedin=1
```

## Screenshot
![Natas 5 loggedin cookie set to 0](../assets/screenshots/natas05-06.png)

![Natas 5 loggedin cookie edited to 1, access granted with password redacted](../assets/screenshots/natas05-06-edit.png)

## Root Cause & Mitigation
- **Cause:** The server decides whether a user is logged in by reading a plain, client-controlled cookie value, without any integrity check. Anyone can edit a cookie, so the login state can be forged.
- **Fix:** Never store authorization state in a value the client can edit. Keep the login state on the server in a session, and give the client only a random, unguessable session ID. Set cookie flags `HttpOnly`, `Secure`, and `SameSite`. If data must be stored in a cookie, sign it (for example with an HMAC) and verify the signature on the server.

## References
- [CWE-565: Reliance on Cookies without Validation and Integrity Checking](https://cwe.mitre.org/data/definitions/565.html)
- [CWE-807: Reliance on Untrusted Inputs in a Security Decision](https://cwe.mitre.org/data/definitions/807.html)
- [OWASP Top 10 A01:2021 Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)

---
[⬅ Previous](natas04-05.md) · [All levels](../README.md) · [Next ➡](natas06-07.md)
