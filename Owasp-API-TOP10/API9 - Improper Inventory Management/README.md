# API9: Improper Inventory Management

**Vulnerability Name:** Improper Inventory Management

**OWASP Category:** OWASP API Security Top 10 — API9:2023

**Application:** crAPI / Other API Testing Environments

**Tools:** Burp Suite (Target, HTTP History) / Postman / Browser Developer Tools

**Difficulty:** Medium

## 1. Definition

Improper Inventory Management happens when an organization does not properly maintain and monitor its API inventory.

An API inventory is a list of all APIs, their endpoints, versions, environments and purposes.

If an organization does not know which APIs are active, outdated or exposed, attackers may discover forgotten or poorly secured endpoints.

For example, an organization might use API v2 but still have an older API v1 running with weaker security controls.

## 2. How It Works

Applications continuously change.

Developers create new endpoints, update existing APIs and sometimes introduce new versions.

However, old endpoints may remain accessible even after the application has moved to a newer version.

This creates several security risks.

Examples include:

- Deprecated API versions.
    
- Forgotten endpoints.
    
- Undocumented API routes.
    
- Exposed development endpoints.
    
- Unprotected staging environments.
    
- Old endpoints with weaker authentication.
    
- APIs that are no longer maintained.
    

An attacker can discover these endpoints through application traffic, JavaScript files, documentation and endpoint enumeration.

## 3. What to Look For

- **API Versions:** Look for different versions such as `/api/v1/` and `/api/v2/`.
    
- **Deprecated Endpoints:** Identify old routes that may still be accessible.
    
- **Undocumented APIs:** Discover endpoints not listed in official API documentation.
    
- **Hidden Endpoints:** Investigate routes discovered through frontend JavaScript.
    
- **Development Endpoints:** Look for exposed development or testing interfaces.
    
- **API Documentation:** Check whether API specifications are publicly exposed.
    
- **Different Environments:** Investigate development, staging and production API hosts.
    
- **Authentication Differences:** Check whether older endpoints enforce the same security controls as current endpoints.
    

## 4. Practical Investigation

- **Objective:** Discover API endpoints and identify outdated, undocumented or improperly maintained API versions.
    
- **Hypothesis:** The application may expose endpoints or API versions that are not properly documented or maintained.
    
- **Testing:**
    
    - Open Burp Suite and browse the application.
        
    - Navigate to Target → Site Map.
        
    - Review the discovered API endpoints.
        
    - Inspect HTTP History for additional routes.
        
    - Examine frontend JavaScript files for API references.
        
    - Identify API version patterns.
        
    - Check whether older API versions are still accessible.
        
    - Compare authentication and authorization requirements between versions.
        
    - Create an API inventory.
        
- **Important observations:**
    
    - Are multiple API versions exposed?
        
    - Are deprecated endpoints still accessible?
        
    - Are development endpoints publicly available?
        
    - Are undocumented endpoints discoverable?
        
    - Do older endpoints have weaker security controls?
        
    - Is API documentation exposing unnecessary information?
        
- **API Inventory:**
    

|Information|Description|
|---|---|
|Endpoint|Discovered API route|
|HTTP Method|GET / POST / PUT / DELETE|
|API Version|v1 / v2 / Unknown|
|Authentication|Required / Not Required|
|Purpose|Function of the endpoint|
|Discovery Source|Burp / JavaScript / Documentation|
|Status|Active / Deprecated / Unknown|
|Security Observation|Any identified weakness|

- **Result:** Document the discovered API inventory and any actual security issues. An undocumented endpoint alone does not automatically prove a vulnerability.
    

## 5. Impact

An attacker may:

- Discover forgotten API endpoints.
    
- Access outdated API versions.
    
- Exploit weaker security controls in old endpoints.
    
- Discover exposed development functionality.
    
- Identify undocumented application functionality.
    
- Find endpoints that are no longer properly maintained.
    

## 6. Root Cause

- Lack of centralized API inventory.
    
- Poor API version management.
    
- Failure to remove deprecated endpoints.
    
- Missing documentation.
    
- Lack of monitoring for exposed APIs.
    
- Poor management of development and staging environments.
    

## 7. Remediation

- Maintain a centralized API inventory.
    
- Document all API endpoints and versions.
    
- Remove deprecated and unused endpoints.
    
- Restrict access to development and staging environments.
    
- Regularly scan for exposed API endpoints.
    
- Monitor API versions and their lifecycle.
    
- Ensure consistent authentication and authorization across versions.
    

## 8. My Understanding

Improper Inventory Management happens when an organization loses track of its APIs.

An old API endpoint may still be accessible even after a newer version has been introduced.

The main objective during testing is to discover what APIs exist, identify outdated or forgotten endpoints and investigate whether they introduce security risks.