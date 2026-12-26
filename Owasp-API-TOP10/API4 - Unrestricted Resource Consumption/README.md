# API4: Unrestricted Resource Consumption — crAPI Notes

**Vulnerability Name:** Unrestricted Resource Consumption (formerly Lack of Resources & Rate Limiting)
  
**OWASP Category:** OWASP API Security Top 10 — API4:2023 Unrestricted Resource Consumption
  
**Discovered In:** crAPI (`127.0.0.1:8888`, MailHog on `8025`)
  
**Tools:** Burp Suite (Proxy, HTTP History, Repeater) / Postman
  
**Difficulty:** Easy–Medium
  

## 1. Definition

In plain terms, this happens when an API lets a client ask for way too much work or too many repetitions at once without putting a ceiling on it. Instead of needing a massive external flood, a single crafted request can exhaust backend threads, queues, or downstream services—and missing limits on auth/OTP flows also leave the door open to brute-forcing.
  

## 2. How It Works

APIs often accept client-controlled sizing or retry instructions (like counts, batch sizes, or retry loops) and forward them straight to workers or upstream services. Without strict quotas, concurrency caps, or rate limiting at the API gateway and application layer, one request can fan out into thousands of internal operations and trigger `5xx` degradation or denial of service.
  

## 3. What to Look For

- **Interesting endpoints:** Workflow/action routes that trigger retries, notifications, bookings, or downstream calls (such as crAPI's mechanic contact endpoint).
    
- **HTTP methods:** `POST`, `PUT`, `PATCH` on action/retry endpoints, plus `GET` routes with pagination or bulk parameters.
    
- **Parameters:** Loop/retry counts, quantities, batch arrays, page sizes, and retry flags.
    
- **Request body:** JSON fields like `repeat_request_if_failed` and `number_of_repeats` alongside target identifiers (`mechanic_code`, `vin`, `mechanic_api`).
    
- **Authentication requirements:** Authenticated user session (`Jignesh@lma0.com`) for user-scoped workflows, or unauthenticated entry points for rate-limit checks.
    
- **Authorization checks:** Server-side enforcement of per-user/per-token quotas, max retry bounds, and `429 Too Many Requests` throttling (not just trusting client-supplied counts).
    

## 4. Practical Investigation

- **Objective:** Check whether crAPI's mechanic service request allows unbounded client-driven retries that degrade or fail the service.
    
- **Hypothesis:** The backend honors oversized retry/repeat parameters without clamping them, causing internal amplification and `5xx` errors.
    
- **Request:** Scope Burp Suite HTTP History to `127.0.0.1:8888`, submit a mechanic request (e.g., `TRAC_JME` with problem details and `vin`), send the captured `POST` request to Repeater, enable `repeat_request_if_failed`, and set `number_of_repeats` to `10000`.
    
- **Response:** Replaying the inflated request returned a `5xx`/service-unavailable style response indicating the backend could not handle the resulting load.
    
- **Testing:** Compared normal single-request behavior against a Repeater replay with `repeat_request_if_failed` enabled and `number_of_repeats` inflated to `10000`.
    
- **Result:** Confirmed lack of strict server-side clamping/throttling on the retry amplification path, resulting in a Layer 7 service disruption (`5xx` response).
  ![Pasted image 20261224135028](Pasted%20image%2020261224135028.png)

	![Pasted image 20261224135259](Pasted%20image%2020261224135259.png)

	![Pasted image 20261224135314](Pasted%20image%2020261224135314.png)
## 5. Impact

A single abusive client can degrade API availability (`503`/timeout errors), saturate worker pools or downstream APIs, and—where rate limits are missing on auth routes—enable credential or OTP brute-forcing.
  

## 6. Root Cause

Missing server-side bounds validation on client-controlled retry/quantity fields combined with absent rate limiting and backpressure controls.
  

## 7. Remediation

- Clamp and validate all retry, quantity, pagination, and batch limits on the server (rejecting out-of-range values with `400`/`422`).
    
- Enforce rate limiting, concurrency caps, and timeouts per user/token/IP at the gateway and service layers.
    
- Use bounded queues, circuit breakers, and idempotency keys so retries cannot amplify into `5xx` cascades.
    

## 8. My Understanding

Blindly flooding traffic usually gets absorbed by modern edge defenses, so the sharper API4 angle is logic amplification—making one request do `10,000`x the work because the server trusted a retry count.






