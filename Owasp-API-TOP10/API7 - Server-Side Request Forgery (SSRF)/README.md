# API7: Server-Side Request Forgery (SSRF)

**Vulnerability Name:** Server-Side Request Forgery (SSRF)

**OWASP Category:** OWASP API Security Top 10 — API7:2023

**Application:** crAPI / PortSwigger Web Security Academy

**Tools:** Burp Suite (Proxy, Repeater) / Postman

**Difficulty:** Medium–Hard

## 1. Definition

Server-Side Request Forgery (SSRF) happens when an attacker tricks an application into sending HTTP requests to unintended destinations.

The application acts as a middleman and sends requests on behalf of the attacker.

An attacker may abuse this behaviour to access internal services, interact with restricted network resources or retrieve information that should not be publicly accessible.

## 2. How It Works

Some applications accept URLs from users and fetch information from those URLs.

For example, an application might provide a feature that accepts a URL to download an image.

If the backend does not properly validate the supplied URL, an attacker may modify it to point to an unintended destination.

Possible targets include:

- Internal services.
    
- Localhost (127.0.0.1).
    
- Private network addresses.
    
- Cloud metadata services.
    
- Internal administrative interfaces.
    

The important point is that the request originates from the vulnerable server, not directly from the attacker's machine.

SSRF can be classified into:

- **Basic SSRF:** The server sends a request and returns the response to the attacker.
    
- **Blind SSRF:** The server sends a request, but its response is not directly returned to the attacker.
    

## 3. What to Look For

- **URL parameters:** Parameters such as `url`, `imageUrl`, `callback`, `webhook` and `endpoint`.
    
- **URL-based functionality:** Image fetching, file imports, webhook integrations and URL previews.
    
- **Internal addresses:** Localhost, private IP ranges and internal hostnames.
    
- **HTTP requests:** Check whether the backend makes requests to user-supplied destinations.
    
- **Response behaviour:** Check whether the application returns the fetched response.
    
- **URL validation:** Look for weak or missing URL validation.
    
- **Redirect handling:** Check whether redirects can bypass URL restrictions.
    

## 4. Practical Investigation

- **Objective:** Identify whether the API can be manipulated into sending HTTP requests to unintended destinations.
    
- **Hypothesis:** An API endpoint that accepts a URL may fetch the supplied destination without properly validating it.
    
- **Testing:**
    
    - Identify API functionality that accepts URLs.
        
    - Intercept the request using Burp Suite.
        
    - Send the request to Repeater.
        
    - Identify the URL parameter.
        
    - Understand how the application processes the supplied URL.
        
    - Test with controlled destinations.
        
    - Observe whether the backend fetches the requested resource.
        
    - Investigate URL validation and redirect handling.
        
- **Important observations:**
    
    - Does the server actually make an outbound request?
        
    - Does the response contain fetched data?
        
    - Can the destination be changed?
        
    - Are internal destinations properly restricted?
        
    - Does the application follow redirects?
        
- **Result:** Document the actual request, response and evidence. Include whether the SSRF was basic or blind.
    

## 5. Impact

An attacker may:

- Access internal services.
    
- Retrieve sensitive information.
    
- Interact with internal administrative interfaces.
    
- Access cloud metadata endpoints.
    
- Scan internal network resources.
    
- Abuse the server's network access.
    

## 6. Root Cause

- Missing URL validation.
    
- Improper destination filtering.
    
- Trusting user-controlled URLs.
    
- Unsafe redirect handling.
    
- Allowing unrestricted outbound requests.
    

## 7. Remediation

- Validate user-supplied URLs.
    
- Use strict allowlists for permitted destinations.
    
- Block requests to localhost and private network ranges where not required.
    
- Validate DNS resolution and resolved IP addresses.
    
- Revalidate destinations after redirects.
    
- Restrict unnecessary outbound network access.
    
- Avoid returning sensitive internal responses to users.
    

## 8. My Understanding

SSRF happens when an attacker makes the server send requests on their behalf.

The important difference is that the attacker does not need direct access to the target system. They abuse the vulnerable application's network access to reach it.