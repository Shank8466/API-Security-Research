# API10: Unsafe Consumption of APIs

**Vulnerability Name:** Unsafe Consumption of APIs

**OWASP Category:** OWASP API Security Top 10 — API10:2023

**Application:** crAPI / Other API Testing Environments

**Tools:** Burp Suite / Postman / Controlled Test APIs

**Difficulty:** Medium–Hard

## 1. Definition

Unsafe Consumption of APIs happens when an application consumes data from external APIs without properly validating, sanitizing or handling that data.

Applications often communicate with third-party APIs to retrieve information or perform operations.

If the application blindly trusts the responses received from these external services, attackers may exploit that trust.

For example, an application might retrieve product information from an external API and directly use the returned data without checking whether it is valid or safe.

## 2. How It Works

Modern applications frequently communicate with other APIs.

For example:

Application A → External API B → Response to Application A.

Application A expects API B to return valid and trusted information.

However, external APIs can return:

- Unexpected data.
    
- Malformed responses.
    
- Incorrect data types.
    
- Unexpected HTTP status codes.
    
- Malicious or manipulated content.
    
- Unexpected redirects.
    

If Application A does not properly validate the received data, the external response may affect its behaviour.

An attacker may exploit this by compromising an external API, manipulating an integration or abusing an insecure communication channel.

## 3. What to Look For

- **External API Integrations:** Identify APIs used by the application.
    
- **Trust Boundaries:** Determine which data comes from external services.
    
- **Response Validation:** Check whether external responses are validated.
    
- **Data Types:** Investigate whether unexpected data types are handled safely.
    
- **Response Handling:** Check how the application processes external API responses.
    
- **Redirect Handling:** Investigate whether external redirects are trusted.
    
- **TLS Validation:** Check whether external communication uses proper certificate validation.
    
- **Error Handling:** Investigate how the application handles failed or malformed external responses.
    
- **Data Sanitization:** Check whether external data is safely processed before being used.
    

## 4. Practical Investigation

- **Objective:** Identify whether the application trusts external API responses without properly validating or handling them.
    
- **Hypothesis:** The application may consume external API data without checking whether the received information is valid, expected or safe.
    
- **Testing:**
    
    - Identify external API integrations.
        
    - Understand how the application communicates with external services.
        
    - Identify the data received from those services.
        
    - Investigate how external responses are processed.
        
    - Check whether the application validates response structures and data types.
        
    - Investigate how unexpected responses are handled.
        
    - Where possible, use a controlled test API to observe how the application handles modified or malformed responses.
        
- **Important observations:**
    
    - Does the application validate external API responses?
        
    - Does it trust external data without verification?
        
    - Are unexpected data types handled safely?
        
    - Can malformed responses affect application behaviour?
        
    - Does the application validate TLS certificates?
        
    - Are external redirects handled securely?
        
- **Result:** Document the external integration, its trust boundaries, response validation behaviour and any demonstrated security impact.
    

## 5. Impact

An attacker may:

- Manipulate application behaviour through untrusted external data.
    
- Cause unexpected application errors.
    
- Introduce malicious data into the application.
    
- Exploit unsafe processing of external responses.
    
- Affect application functionality.
    
- Trigger further vulnerabilities through improperly handled data.
    

The actual impact depends on how the application processes the external response.

## 6. Root Cause

- Blindly trusting external API responses.
    
- Missing response validation.
    
- Improper handling of unexpected data.
    
- Weak TLS certificate validation.
    
- Unsafe redirect handling.
    
- Insufficient error handling.
    
- Lack of security controls at external API trust boundaries.
    

## 7. Remediation

- Treat all external API responses as untrusted input.
    
- Validate response structures and data types.
    
- Sanitize data before using it in sensitive operations.
    
- Enforce HTTPS and proper TLS certificate validation.
    
- Validate external API destinations.
    
- Handle unexpected responses safely.
    
- Implement proper timeout and error handling.
    
- Monitor external API integrations.
    
- Use strict schemas for expected API responses.
    

## 8. My Understanding

Unsafe Consumption of APIs happens when an application trusts external API responses too much.

Even if an application's own API is secure, an external service can introduce security risks if its responses are not properly validated and handled.

The important thing is to investigate how the application consumes external data, not just how it sends API requests.