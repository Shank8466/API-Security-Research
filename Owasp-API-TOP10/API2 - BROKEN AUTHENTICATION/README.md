
# API2: Broken User Authentication — crAPI Notes

**Vulnerability Name:** Broken User Authentication
  
**OWASP Category:** OWASP API Security Top 10 — API2: Broken User Authentication
  
**Discovered In:** crAPI (`127.0.0.1:8888`, MailHog on `8025`)
  
**Tools:** Burp Suite (Proxy, HTTP History, Intruder) / Postman
  
**Difficulty:** Easy–Medium
  

## 1. Definition

Broken User Authentication happens when the login, token, or password-recovery flow is implemented weakly enough that an attacker can bypass checks and take over another user's identity—temporarily or permanently.
  

## 2. How It Works

Authentication endpoints must verify credentials and enforce controls like rate limiting, attempt caps, and expiration on one-time codes. If brute-force protections are missing—or left enabled on an older API version while patched on a newer one—an attacker can guess short OTPs and hijack accounts.
  

## 3. What to Look For

- **Interesting endpoints:** Forgot-password and OTP verification endpoints (such as versioned `check_otp` routes like `v3` vs `v2`).
    
- **HTTP methods:** `POST` (and `PUT`/`PATCH`) on password-reset and verification flows.
    
- **Parameters:** Target `email`, `otp` code, and new password fields; also watch API version segments in the path.
    
- **Request body:** JSON payloads containing account email, OTP guess, and password/confirmation values.
    
- **Authentication requirements:** Unauthenticated or pre-auth recovery flow (only requires knowing a victim's email address, such as `jim@jim.com`).
    
- **Authorization checks:** Rate limiting, lockout/expiration after failed OTP attempts, and consistent enforcement across all API versions.
    

## 4. Practical Investigation

- **Objective:** Test whether the password-reset OTP check can be brute-forced to reset another user's password without access to their inbox.
    
- **Hypothesis:** The OTP verification endpoint may lack sufficient brute-force protection—especially if an older API version lacks controls present in the newer version.
    
- **Request:** Scope Burp Suite HTTP History to `127.0.0.1:8888`, trigger Forgot Password for `Jignesh@lma0.com`, submit a dummy OTP (`1111`), capture the OTP-check request, and send it to Intruder with a `0000`–`9999` numeric payload (URL encoding disabled).
    
- **Response:**
    
    - On the `v3` endpoint, repeated guesses quickly triggered throttling/errors (length shifts and `500`-style error responses after a few attempts).
        
    - Switching the path from `v3` to `v2` on a fresh reset flow allowed brute-forcing across the `0000`–`9999` range until a response with a distinct length indicated OTP verification.
        
- **Testing:** Ran a sequential 4-digit Intruder attack on `v3` (observed lockout/errors), then re-initiated the reset flow, changed the endpoint version to `v2`, and re-ran the `0000`–`9999` attack.
    
- **Result:** Sorting Intruder results by response length surfaced the valid OTP verification response, resetting the account password and allowing login as `jim@jim.com`.

![Pasted image 20261224123244](Pasted%20image%2020261224123244.png)

![Pasted image 20261224123230](Pasted%20image%2020261224123230.png)

![Pasted image 20261224123208](Pasted%20image%2020261224123208.png)

## 5. Impact

Full account takeover using only a known email address, enabling unauthorized access to personal data, vehicles, orders, and actions performed as the victim.
  

## 6. Root Cause

Weak OTP brute-force controls combined with inconsistent API lifecycle/version management (leaving an unhardened `v2` endpoint active alongside `v3`, overlapping with Improper Asset Management).
  

## 7. Remediation

- Enforce strict rate limiting, account/flow lockouts, short OTP TTLs, and single-use invalidation on all OTP and reset endpoints.
    
- Retire or patch legacy API versions (`v2`) so security controls are uniform across every active route.
    
- Monitor for abnormal failed verification spikes and alert on repeated reset attempts.
    

## 8. My Understanding

If a reset flow only needs an email and a short code—and an older API version skips the rate limit—brute-forcing turns password recovery into account takeover.





