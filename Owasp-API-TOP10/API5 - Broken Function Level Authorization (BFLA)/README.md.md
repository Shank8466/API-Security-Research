# API5: Broken Function Level Authorization — crAPI Notes

**Vulnerability Name:** Broken Function Level Authorization (Vertical IDOR)
  
**OWASP Category:** OWASP API Security Top 10 — API5: Broken Function Level Authorization
  
**Discovered In:** crAPI (`127.0.0.1:8888`)
  
**Tools:** Burp Suite (Repeater) / Postman
  
**Difficulty:** Easy–Medium
  

## 1. Definition

Broken Function Level Authorization (often called vertical IDOR) happens when a normal user can run admin or higher-privilege actions because the API doesn't properly check roles on its endpoints.
  

## 2. How It Works

Apps sometimes hide admin buttons in the UI or assume nobody will guess admin paths. If the backend checks login (JWT/cookie) without verifying admin permissions on the route, a regular user can switch HTTP methods or swap path segments (like `user` to `admin`) and execute privileged actions.
  

## 3. What to Look For

- **Interesting endpoints:** Profile/media routes like `/identity/api/v2/user/videos/{id}` and guessed admin equivalents like `/identity/api/v2/admin/videos/{id}`.
    
- **HTTP methods:** `OPTIONS` (to inspect `Allow` methods), plus `DELETE`, `PUT`, `PATCH`, and `POST`.
    
- **Parameters:** Object IDs in the path (such as video ID `52`) and role/group segments in the URL.
    
- **Request body:** JSON fields like `{"videoName":"Jignesh.mp4"}` on media requests.
    
- **Authentication requirements:** Standard logged-in user token/cookie (`Authorization: Bearer ...`, `chat_session_id`).
    
- **Authorization checks:** Server-side role/admin checks on every privileged endpoint, not just UI hiding.
    

## 4. Practical Investigation

- **Objective:** Check if a normal user can delete a video (`52`) by changing the HTTP method or switching to an admin route.
    
- **Hypothesis:** The `user` video endpoint blocks `DELETE` or lacks admin handling, while an `admin` path might accept the request without proper role enforcement.
    
- **Request:**
    
    - `OPTIONS /identity/api/v2/user/videos/52` with `{"videoName":"Jignesh.mp4"}`
        
    - `DELETE /identity/api/v2/user/videos/52`
        
    - `DELETE /identity/api/v2/admin/videos/52`
        
- **Response:**
    
    - `OPTIONS` returned `200` with `Allow: GET, HEAD, DELETE, PUT, OPTIONS`.
        
    - `DELETE` on `/user/videos/52` returned `404` with a JSON message saying it's an admin function (`"status":403`).
        
    - `DELETE` on `/admin/videos/52` first returned `404` (`"status":403`), then on replay returned `200` with `{"message":"User video deleted successfully.","status":200}`.
        
- **Testing:** Checked allowed methods with `OPTIONS`, tried `DELETE` on the user path, then rewrote the path segment from `user` to `admin` in Burp Repeater.
    
- **Result:** The admin video delete action succeeded with the regular user's session, confirming broken function-level authorization.

![Pasted image 20261224141334](Pasted%20image%2020261224141334.png)

![Pasted image 20261224141417](Pasted%20image%2020261224141417.png)

![Pasted image 20261224141453](Pasted%20image%2020261224141453.png)

![Pasted image 20261224141531](Pasted%20image%2020261224141531.png)
## 5. Impact

A regular user can perform restricted administrative actions—here deleting user videos—and potentially escalate to broader account or data impact on similarly unprotected admin routes.
  

## 6. Root Cause

Missing or inconsistent server-side role/authorization checks across user and admin API paths.
  

## 7. Remediation

- Enforce strict role-based access control (RBAC) on every function/handler server-side, independent of URL guessing.
    
- Deny unauthorized requests with proper `401`/`403` responses and avoid leaking admin-endpoint hints in error bodies.
    
- Test all HTTP methods (`GET`, `POST`, `PUT`, `DELETE`, `OPTIONS`) against least-privilege tokens.
    

## 8. My Understanding

Don't trust a `403` message on a user route to mean the admin route is safe—if changing `user` to `admin` with a normal token still works, function-level authorization is broken.









