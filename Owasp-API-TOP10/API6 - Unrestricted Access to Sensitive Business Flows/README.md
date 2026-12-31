# API6: Unrestricted Access to Sensitive Business Flows

**Vulnerability Name:** Unrestricted Access to Sensitive Business Flows

**OWASP Category:** OWASP API Security Top 10 — API6:2023

**Application:** crAPI / Other API Testing Environments

**Tools:** Burp Suite (Proxy, Repeater) / Postman

**Difficulty:** Medium

## 1. Definition

Unrestricted Access to Sensitive Business Flows happens when an API allows users to abuse important business operations through excessive or automated requests.

The API may work correctly from a technical point of view, but it does not properly protect business processes from abuse.

For example, an application might allow users to repeatedly claim promotional offers, purchase limited-stock products or create multiple accounts to abuse referral rewards.

## 2. How It Works

Applications contain business operations that are expected to be used in a controlled way.

Examples include:

- Claiming promotional coupons.
    
- Booking appointments.
    
- Purchasing limited-stock products.
    
- Creating referral accounts.
    
- Submitting product reviews.
    
- Requesting refunds.
    

If the API does not enforce business restrictions, an attacker can automate legitimate requests and abuse these operations.

Unlike API4 (Unrestricted Resource Consumption), which focuses on excessive resource usage, API6 focuses on abusing sensitive business functionality.

## 3. What to Look For

- **Sensitive business operations:** Coupon claims, purchases, refunds, bookings and referral systems.
    
- **Repeated requests:** Check whether the same operation can be performed multiple times.
    
- **Business restrictions:** Check whether the application limits how many times an operation can be performed.
    
- **Automation protection:** Look for missing anti-automation controls.
    
- **User restrictions:** Check whether business operations are limited per account.
    
- **Server-side validation:** Verify whether business rules are enforced by the backend.
    
- **Request parameters:** Look for coupon IDs, product IDs, transaction IDs and account identifiers.
    

## 4. Practical Investigation

- **Objective:** Identify whether sensitive business operations can be abused through repeated or automated API requests.
    
- **Hypothesis:** The API may allow users to perform a business operation more times than intended because it does not properly enforce business restrictions.
    
- **Testing:**
    
    - Identify sensitive business operations in the application.
        
    - Intercept the corresponding API requests using Burp Suite.
        
    - Send the original request to Repeater.
        
    - Understand the normal request and response.
        
    - Repeat the operation where permitted.
        
    - Check whether the application enforces business restrictions.
        
    - Compare the responses and application state.
        
- **Important observations:**
    
    - Can the same coupon be claimed repeatedly?
        
    - Can the same transaction be processed multiple times?
        
    - Can an operation be performed beyond its intended limit?
        
    - Does the backend enforce restrictions independently of the frontend?
        
- **Result:** Document the actual behaviour observed during testing. Do not report a vulnerability unless you demonstrate that a business restriction can be bypassed.
    

## 5. Impact

An attacker may:

- Abuse promotional campaigns.
    
- Claim multiple rewards.
    
- Manipulate referral systems.
    
- Abuse booking or purchasing operations.
    
- Cause financial losses to the organization.
    
- Damage the application's business processes.
    

## 6. Root Cause

- Missing business-level restrictions.
    
- Lack of server-side validation.
    
- Missing limits on sensitive operations.
    
- Weak anti-automation mechanisms.
    
- Incorrect handling of repeated transactions.
    

## 7. Remediation

- Implement server-side business rules.
    
- Limit sensitive operations per user.
    
- Use transaction IDs and idempotency controls where appropriate.
    
- Implement anti-automation mechanisms.
    
- Monitor unusual patterns of business operations.
    
- Validate every operation on the backend.
    

## 8. My Understanding

API6 is not simply about sending too many requests. It is about abusing legitimate business functionality.

An API can have proper authentication and still be vulnerable if it does not enforce the rules that control how its business operations should work.