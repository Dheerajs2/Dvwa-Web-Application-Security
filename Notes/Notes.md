# Learning Notes

## SQL Injection

Occurs when user input is directly concatenated into SQL queries without proper parameterization.

Mitigation:
- Prepared Statements
- Parameterized Queries

---

## Command Injection

Occurs when user input is executed by the operating system.

Mitigation:
- Input Validation
- Avoid Shell Execution
- Least Privilege

---

## Reflected XSS

User input is immediately reflected back to the browser.

Mitigation:
- Output Encoding
- CSP
- Input Validation

---

## Stored XSS

Malicious input is stored on the server and executed whenever viewed.

Mitigation:
- Output Encoding
- Sanitization
- CSP

---

## File Inclusion

Improper validation allows arbitrary local files to be included.

Mitigation:
- Allowlists
- Path Validation

---

## CSRF

An authenticated user's browser is tricked into sending unintended requests.

Mitigation:
- Anti-CSRF Tokens
- SameSite Cookies
- Origin Validation

---

## File Upload

Improper validation may allow attackers to upload executable content.

Mitigation:
- File Type Validation
- Rename Files
- Store Outside Web Root

---

## Brute Force

Repeated login attempts against authentication mechanisms.

Mitigation:
- Rate Limiting
- MFA
- Account Lockout