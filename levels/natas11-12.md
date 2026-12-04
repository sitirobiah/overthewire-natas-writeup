# Natas 11 → 12

- **Vulnerability:** Use of a Weak Cryptographic Algorithm (XOR with a Short, Repeating Key) and Known-Plaintext Attack (CWE-327, CWE-326), OWASP A02:2021 Cryptographic Failures
- **Difficulty:** Medium
- **Tools:** Browser DevTools (Storage tab), CyberChef

## Description
The level page lets the visitor choose a background color and whether to show the password. These preferences are stored in a single cookie, sent as a base64-encoded, XOR-encrypted value.

## Analysis
The cookie is produced by serializing a PHP array of preferences (e.g. `{"showpassword":"no","bgcolor":"#ffffff"}`), XOR-ing it with a short repeating key, and base64-encoding the result. Because the default preference values are predictable (a known plaintext), and XOR has the property that `plaintext XOR ciphertext = key`, the encryption key can be recovered directly from an intercepted cookie without brute-forcing anything. Once the key is known, any desired plaintext (such as `showpassword:yes`) can be encrypted the same way and submitted as a forged cookie.

## Exploitation
1. Log in with the credentials provided by OverTheWire and open the level page.
2. Open DevTools (`F12`), go to **Storage → Cookies**, and copy the current cookie value.
3. In CyberChef, build a recipe: **From Base64** → **XOR** against the known default plaintext (`{"showpassword":"no","bgcolor":"#ffffff"}`) to recover the repeating key. Since the key repeats, only the first few bytes (4 characters) are needed.
4. Build the desired plaintext with the password revealed (`{"showpassword":"yes","bgcolor":"#ffffff"}`), XOR it with the recovered key, then **To Base64** the result.
5. Replace the cookie's value in DevTools with this new base64 string and reload the page. The server decrypts it, sees `showpassword:yes`, and displays the password for the next level.

```text
known plaintext  XOR  ciphertext (base64-decoded cookie)  =  XOR key
desired plaintext  XOR  key  =  new ciphertext  →  base64-encode  →  new cookie
```

## Screenshot
![Natas 11 initial encrypted cookie value in DevTools Storage](../assets/screenshots/natas11-12.png)

![Natas 11 CyberChef recipe recovering the XOR key, key redacted](../assets/screenshots/natas11-12-cybercheff.png)

![Natas 11 access granted with password redacted](../assets/screenshots/natas11-12-result.png)

## Root Cause & Mitigation
- **Cause:** The application used XOR with a short, repeating key as its only protection for cookie data. XOR with a reused key is not cryptographically secure, and because the plaintext structure (a predictable default preferences object) was guessable, the key itself could be derived directly from a single observed cookie.
- **Fix:** Never implement custom "encryption" with XOR or similar reversible, keyless-feeling schemes for data whose integrity or confidentiality matters. Use authenticated encryption (e.g. AES-GCM) with a properly managed, sufficiently long, non-reused key, or avoid storing meaningful data in cookies at all by keeping state server-side and referencing it with an opaque session ID. Sign or MAC any client-stored data so tampering is detectable.

## References
- [CWE-327: Use of a Broken or Risky Cryptographic Algorithm](https://cwe.mitre.org/data/definitions/327.html)
- [CWE-326: Inadequate Encryption Strength](https://cwe.mitre.org/data/definitions/326.html)
- [OWASP Top 10 A02:2021 Cryptographic Failures](https://owasp.org/Top10/A02_2021-Cryptographic_Failures/)

---
[⬅ Previous](natas10-11.md) · [All levels](../README.md) · [Next ➡](natas12-13.md)
