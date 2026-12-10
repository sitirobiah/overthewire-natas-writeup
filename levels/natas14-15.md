# Natas 14 → 15

- **Vulnerability:** SQL Injection — Authentication Bypass (CWE-89), OWASP A03:2021 Injection
- **Difficulty:** Medium
- **Tools:** Browser

## Description
The level page shows a username and password login form. There is no visible hint beyond the form itself.

## Analysis
The form's input is likely concatenated directly into a SQL query on the server, in a pattern similar to:

```sql
SELECT * FROM users WHERE username="<username>" AND password="<password>"
```

Because the username value is inserted into the query without sanitization, special SQL characters typed into that field are interpreted as part of the query itself rather than as plain text to search for.

## Exploitation
1. Log in with the credentials provided by OverTheWire and open the level page.
2. In the **Username** field, enter a payload that closes the intended string, adds an always-true condition, and comments out the rest of the query:

Username: " OR 1=1#
Password: tes

3. Submit the form. The resulting query effectively becomes:

```sql
SELECT * FROM users WHERE username="" OR 1=1#" AND password="test"
```

4. Since `OR 1=1` is true for every row, and everything after `#` is treated as a comment, the query matches a valid user regardless of the password supplied. The server grants access and displays the password for the next level.

## Screenshot
![Natas 14 empty login form](../assets/screenshots/natas14-15.png)

![Natas 14 access granted via SQL injection payload, password redacted](../assets/screenshots/natas14-15-result.png)

## Root Cause & Mitigation
- **Cause:** User input was concatenated directly into a SQL query string without sanitization or parameterization, allowing SQL syntax typed into an input field to alter the query's logic.
- **Fix:** Never build SQL queries by concatenating user input. Use parameterized queries / prepared statements (e.g. PDO with bound parameters in PHP), which treat user input strictly as data, never as part of the query structure. Apply input validation as defense in depth, and run the database account used by the application with the least privilege necessary.

## References
- [CWE-89: Improper Neutralization of Special Elements used in an SQL Command (SQL Injection)](https://cwe.mitre.org/data/definitions/89.html)
- [OWASP Top 10 A03:2021 Injection](https://owasp.org/Top10/A03_2021-Injection/)

---
[⬅ Previous](natas13-14.md) · [All levels](../README.md) · [Next ➡](natas15-16.md)
