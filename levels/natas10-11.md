# Natas 10 → 11

- **Vulnerability:** OS Command Injection via Insufficient Blacklist Filtering (CWE-78, CWE-184), OWASP A03:2021 Injection
- **Difficulty:** Medium
- **Tools:** Browser, Browser DevTools

## Description
This level is similar to the previous one: a "needle" search form runs `grep` on the server. The source code now blocks the characters `;` and `|` before building the command, apparently to prevent command chaining.

## Analysis
The filter only blocks a specific blacklist of characters (`;` and `|`). It does not account for every way a shell can run a second command. Shell command separators and command-chaining techniques are not limited to those two characters, so a payload built around something the blacklist does not check can still break out of the intended `grep` command and run an additional command on the server.

```php
if (preg_match('/[;|]/', $needle)) {
    // reject input
}
passthru("grep -i $needle dictionary.txt");
```

## Exploitation
1. Log in with the credentials provided by OverTheWire and open the level page.
2. View the page source and confirm the filter only blocks `;` and `|`.
3. Build a `needle` payload that does not use either blocked character but still causes the server to read the password file, for example by starting the injected part with `.` (the shell's `source` command) instead of using `;cat`.
4. Submit the payload. The response includes a PHP warning about PCRE JIT (an unrelated server configuration notice) followed by the contents of the password file for the next level.

## Screenshot
![Natas 10 PHP source showing a blacklist filter for ; and |](../assets/screenshots/natas10-11.png)

![Natas 10 command injection output with password redacted](../assets/screenshots/natas10-11-result.png)

## Root Cause & Mitigation
- **Cause:** The application tried to prevent command injection with a blacklist of specific characters instead of properly avoiding shell execution altogether. Blacklists are inherently incomplete, since there is almost always another character, syntax, or shell built-in that achieves the same result without matching the filtered pattern.
- **Fix:** Never rely on a blacklist to neutralize shell metacharacters. Avoid invoking a shell with user input entirely by using parameterized APIs or native library functions (e.g. PHP's own string search instead of shelling out to `grep`). If shelling out is unavoidable, use `escapeshellarg()` on every argument and invoke the binary directly without a shell (no string concatenation). Apply the principle of least privilege to the process running the command.

## References
- [CWE-78: OS Command Injection](https://cwe.mitre.org/data/definitions/78.html)
- [CWE-184: Incomplete List of Disallowed Inputs](https://cwe.mitre.org/data/definitions/184.html)
- [OWASP Top 10 A03:2021 Injection](https://owasp.org/Top10/A03_2021-Injection/)

---
[⬅ Previous](natas09-10.md) · [All levels](../README.md) · [Next ➡](natas11-12.md)
