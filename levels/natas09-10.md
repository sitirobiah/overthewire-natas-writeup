# Natas 9 → 10

- **Vulnerability:** OS Command Injection (CWE-78), OWASP A03:2021 Injection
- **Difficulty:** Medium
- **Tools:** Browser, Browser DevTools

## Description
The level page shows a search form labeled "needle" that searches a word list. The "View sourcecode" link reveals that user input is passed into a shell command executed on the server.

## Analysis
The PHP source builds a `grep` command by directly concatenating the user-supplied `needle` value into a shell command string, without sanitizing shell metacharacters. Since the value is passed straight to the shell, characters such as `;` or `|` can be used to terminate the intended command and run an arbitrary second command on the server.

```php
passthru("grep -i $needle dictionary.txt");
```

## Exploitation
1. Log in with the credentials provided by OverTheWire and open the level page.
2. Click "View sourcecode" and confirm that the `needle` input is concatenated directly into a shell command.
3. Submit a `needle` value that injects an additional command, for example:

```text
needle = ; cat /etc/natas_webpass/natas10
```

4. The server runs the injected command alongside the original one. The response includes the contents of the password file for the next level.

## Screenshot
![Natas 9 PHP source showing unsanitized needle passed to grep](../assets/screenshots/natas09-10.png)

![Natas 9 command injection output with password redacted](../assets/screenshots/natas09-10-result.png)

## Root Cause & Mitigation
- **Cause:** User input was concatenated directly into a shell command string, so shell metacharacters in the input could be used to chain and execute additional, unintended commands.
- **Fix:** Never build shell commands by concatenating user input. Use parameterized APIs that pass arguments without invoking a shell (e.g. `escapeshellarg()` combined with `proc_open()`/`exec()` using an argument array), or avoid shelling out entirely by using a native library function instead of an external command. Apply strict input validation (allow-list expected characters) as defense in depth, and run the process with the least privilege necessary.

## References
- [CWE-78: Improper Neutralization of Special Elements used in an OS Command (OS Command Injection)](https://cwe.mitre.org/data/definitions/78.html)
- [OWASP Top 10 A03:2021 Injection](https://owasp.org/Top10/A03_2021-Injection/)

---
[⬅ Previous](natas08-09.md) · [All levels](../README.md) · [Next ➡](natas10-11.md)
