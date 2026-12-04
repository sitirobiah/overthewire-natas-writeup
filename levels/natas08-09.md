# Natas 8 → 9

- **Vulnerability:** Security through Obscurity / Reversible Encoding Used as Protection (CWE-656), OWASP A02:2021 Cryptographic Failures
- **Difficulty:** Easy
- **Tools:** Browser, Browser DevTools, online or CLI decoder (base64 / hex)

## Description
The level page shows a form asking for a secret. A "View sourcecode" link reveals the PHP source, which contains the secret in an encoded form along with the function used to encode it.

## Analysis
The source defines a function that encodes the secret in three steps: convert to hex, reverse the string, then base64-encode it. Each step is a simple, well-known, and fully reversible transformation. None of them is actual encryption, so anyone with the encoded value and the encoding function can recover the original secret by reversing the steps in the opposite order.

```php
function encodeSecret($secret) {
    return base64_encode(strrev(bin2hex($secret)));
}
```

## Exploitation
1. Log in with the credentials provided by OverTheWire and open the level page.
2. Click "View sourcecode" and copy the value of the encoded secret variable.
3. Reverse the encoding, one layer at a time, in the opposite order of the function:
   - **Base64 decode** the value → produces a reversed hex string
   - **Reverse** the resulting string → produces a correct hex string
   - **Hex decode** the result → produces the original plaintext secret
4. Submit the decoded secret in the form. The server returns "Access granted" and the password for the next level.

```text
$encodedSecret   --base64 decode-->   reversed hex   --reverse-->   hex   --hex decode-->   secret
```

## Screenshot
![Natas 8 PHP source showing encodeSecret function, encoded value redacted](../assets/screenshots/natas08-09.png)

![Natas 8 access granted with password redacted](../assets/screenshots/natas08-09-result.png)

## Root Cause & Mitigation
- **Cause:** The application protected a secret using reversible, publicly known encoding functions (hex, string reversal, base64) instead of real cryptographic protection. Exposing both the encoded value and the exact encoding algorithm in client-accessible source code let anyone reverse it.
- **Fix:** Never rely on encoding (as opposed to encryption or hashing) to protect secrets — encoding provides no confidentiality. Store secrets as salted cryptographic hashes and compare hashes during verification, never decode a value back to plaintext. Keep server-side logic and verification secrets out of code that is ever exposed to the client.

## References
- [CWE-656: Reliance on Security through Obscurity](https://cwe.mitre.org/data/definitions/656.html)
- [OWASP Top 10 A02:2021 Cryptographic Failures](https://owasp.org/Top10/A02_2021-Cryptographic_Failures/)

---
[⬅ Previous](natas07-08.md) · [All levels](../README.md) · [Next ➡](natas09-10.md)
