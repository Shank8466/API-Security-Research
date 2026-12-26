# API3: Excessive Data Exposure — crAPI Notes (Community Feed Example)

**Vulnerability Name:** Excessive Data Exposure
  
**OWASP Category:** OWASP API Security Top 10 — API3: Excessive Data Exposure
  
**Discovered In:** crAPI (`127.0.0.1:8888`, MailHog on `8025`)
  
**Tools:** Burp Suite (Proxy, HTTP History) / Postman
  
**Difficulty:** Easy–Medium
  

## 1. Definition

Excessive Data Exposure is basically when an API overshares. Even if the webpage looks clean and only shows a username and a message, the server might actually be sending a bunch of extra details in the background—and anyone looking at the raw traffic can read all of it.
  

## 2. How It Works

A lot of times, devs take the easy route: instead of picking out just the 2 or 3 fields the frontend needs, the backend just dumps the whole database object into the JSON response and lets the frontend (JavaScript or mobile UI) hide the rest. That looks totally fine in a normal browser, until you open Burp Suite and see the raw, unfiltered response sitting right there.
  

## 3. What to Look For

- **Interesting endpoints:** Community feeds, comment sections, user profiles—anywhere the UI only shows a small summary of a bigger object.
    
- **HTTP methods:** Mostly `GET` requests that pull lists or feed items.
    
- **Parameters:** Keep an eye on extra IDs tucked inside the JSON response, like `author_id`, `vehicle_id`, or internal user IDs.
    
- **Request body:** Usually nothing on a `GET` feed request—the real gold is in comparing what the UI displays versus what the JSON response actually sends back.
    
- **Authentication requirements:** Just a regular logged-in account (like `jim@jim.com`).
    
- **Authorization checks:** Make sure the server is actually stripping sensitive or internal fields before sending the response, instead of trusting the browser to hide them.
    

## 4. Practical Investigation

- **Objective:** See if crAPI's Community feed leaks hidden user or vehicle details in the raw API response that aren't shown on the page.
    
- **Hypothesis:** The browser UI is hiding extra fields on Community post cards, leaving things like `vehicle_id`, author IDs, and email-like handles exposed in the raw JSON.
    
- **Request:** Scoped Burp Suite HTTP History to `127.0.0.1:8888` (showing only in-scope items), clicked into the Community tab, and checked the request that loads recent posts.
    
- **Response:** On the webpage, each post only showed basic stuff—title, body, author name, and date. In Burp Suite, the raw response had way more than that: internal post/user IDs, nickname/email-style identifiers, `author_id`, profile picture URL (if set), and the poster's `vehicle_id`.
    
- **Testing:** Put the rendered Community page side-by-side with the raw HTTP History response to see what was being sent vs. what was actually displayed.
    
- **Result:** Confirmed the API was leaking extra fields in the Community feed—most notably `vehicle_id`, which can easily be chained into a BOLA/IDOR attack (like pulling up someone else's live vehicle location).


![Pasted image 20261224131018](Pasted%20image%2020261224131018.png)

![Pasted image 20261224131054](Pasted%20image%2020261224131054.png)

## 5. Impact

On its own, leaking internal IDs and contact details gives attackers free recon on other users. The real damage happens when you chain it—taking a leaked `vehicle_id` from a public post and plugging it straight into an IDOR-vulnerable endpoint.
  

## 6. Root Cause

The backend returns full, unfiltered objects and relies on the client-side UI to decide what the user shouldn't see, instead of explicitly choosing which fields are safe to send.
  

## 7. Remediation

- Only send back the exact fields the frontend actually needs—do the filtering on the server.
    
- Strip internal IDs (like `vehicle_id` and `author_id`) and any unnecessary personal info from public or feed endpoints.
    
- Never treat hiding data in JavaScript or the UI as actual security.
    

## 8. My Understanding

Just because you can't see it on the webpage doesn't mean the server didn't send it. With the Community feed, Burp Suite shows you all the extra luggage the API threw into the response—and sometimes that extra data is the exact key you need to pivot into another bug like IDOR.



