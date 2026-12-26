
# API1: Broken Object Level Authorization (BOLA / IDOR) — crAPI Lab Notes

**Vulnerability Name:** Broken Object Level Authorization (BOLA) / Insecure Direct Object Reference (IDOR)

  

**OWASP Category:** OWASP API Security Top 10 — API1: Broken Object Level Authorization

  

**Discovered In:** crAPI (running locally on `127.0.0.1:8888`, with MailHog on `8025`)

  

**Tools:** Burp Suite (Proxy, HTTP History, Repeater) / Postman

  

**Difficulty:** Easy–Medium

  

## 1. Definition

In simple words, BOLA (also known as IDOR) happens when an app lets you look at or change someone else's data just by changing an ID number or code in the request—like a report number, order ID, or car ID.

  

Think of it like a school website: you log in with your own account, enter your roll number, and see your profile. If you change that roll number to a classmate's number and the website happily shows you _their_ grades and address, that's BOLA/IDOR. The app checked who you are (logged in), but forgot to check if you actually own the data you asked for.

  

## 2. How It Works

Most APIs use IDs to figure out what data to grab from the database. You send a request saying _"Give me report #18"_ or _"Show me the location for car `4bae9968-ec7f-4de3-a3a0-ba1b2ab5e5e5`."_

  

For this to be safe, the server has to do a quick check every single time:

  

1. Who is asking for this data? (From your login token/session)
    
2. Does this specific item actually belong to them?
    

When developers forget step 2, the server blindly trusts whatever ID you put in the URL, parameters, or request body. You swap the ID for someone else's, and the server hands over their private data.

  

## 3. What to Look For

- **Interesting endpoints:** Anywhere the app shows personal or specific items—like mechanic service reports (`/workshop/api/mechanic/mechanic_report`), vehicle location/tracking pages (`/identity/api/v2/vehicle/{vehicle_id}/location`), order histories, or profile details.
    
- **HTTP methods:** Usually `GET` when trying to view someone else's data, though it's also worth testing `POST`, `PUT`, `PATCH`, and `DELETE` to see if you can edit or delete their stuff.
    
- **Parameters:** Look closely at IDs in the URL or query string—things like `report_id=18`, sequential numbers, or long UUIDs (like `4bae9968-ec7f-4de3-a3a0-ba1b2ab5e5e5`).
    
- **Request body:** JSON data sent when creating or updating a request (like calling a mechanic using `POST /workshop/api/merchant/contact_mechanic` with a specific `vin` and `mechanic_code`). Also keep an eye on _responses_ from other pages—for example, a public community post might accidentally include a user's hidden vehicle ID in the raw JSON even though the webpage doesn't show it.
    
- **Authentication requirements:** You still need a normal, logged-in account (sending a valid `Authorization: Bearer <JWT>` header and session cookie).
    
- **Authorization checks:** The main thing to test is whether the server stops you when you ask for an ID that doesn't belong to your account.
    

## 4. Practical Investigation

- **Objective:** Find out if a normal logged-in user can view another user's mechanic service report or track the live location of another user's car just by swapping IDs.
    
- **Hypothesis:** The report lookup and vehicle location APIs probably don't double-check ownership. Also, another part of the app might leak the IDs needed to target other users.
    
- **Request:**
    
    1. Set Burp Suite's target scope to `127.0.0.1:8888` so HTTP History only shows crAPI traffic.
        
    2. In the app, send a service request to a mechanic for your car (`POST /workshop/api/merchant/contact_mechanic` with `mechanic_code: "TRAC_JHN"` or `"TRAC_JME"`).
        
    3. Find the report URL returned by the API (`/workshop/api/mechanic/mechanic_report?report_id=11` or `18`) and the `GET` request used when refreshing a vehicle's location (`/identity/api/v2/vehicle/4bae9968-ec7f-4de3-a3a0-ba1b2ab5e5e5/location`). Send both to Burp Repeater.
        
- **Response:**
    
    - Sending a mechanic request gives back a `200 OK` JSON response containing a report number (`"id": 11` / `"id": 18`) and a direct `report_link` URL to view that report.
        
    - Refreshing the car's location returns its exact GPS coordinates (`latitude` and `longitude`), along with the owner's `fullName` and `email`.
        
    - Checking the API response for the **Community** posts reveals a surprise: even though the webpage only shows the post title, text, and username, the raw JSON response includes each poster's `vehicle_id`.
        
- **Testing:**
    
    - **Test 1 (Mechanic Report):** Took the report URL (`GET /workshop/api/mechanic/mechanic_report?report_id=18`) and simply changed the `report_id` down to `2`.
        
    - **Test 2 (Vehicle Location):** Replaced the `vehicle_id` in the `GET /identity/api/v2/vehicle/{id}/location` request inside Burp Repeater with another user's UUID (`4bae9968-ec7f-4de3-a3a0-ba1b2ab5e5e5`).
        
- **Result:** Both tests worked without any error:
    
    - Changing `report_id` to `2` pulled up another user's mechanic report (`admin@example.com`, phone `9010203040`, VIN `6NBBY70FWUM324316`, assigned mechanic `jhon@example.com`), exposing their contact info and car problem details.
        
    - Swapping the `vehicle_id` to `4bae9968-ec7f-4de3-a3a0-ba1b2ab5e5e5` returned the exact coordinates (`latitude: 37.746880`, `longitude: -84.301460`), name (`Robot`), and email (`robot001@example.com`) of another user's car.


![Pasted image 20261223132145](Pasted%20image%2020261223132145.png)

![Pasted image 20261223132322](Pasted%20image%2020261223132322.png)

![Pasted image 20261223133302](Pasted%20image%2020261223133302.png)
## 5. Impact

A logged-in attacker can easily gather other users' personal details (emails like `admin@example.com` and `robot001@example.com`, phone numbers, VINs), read private service records, and even track the real-time physical location of other people's vehicles. If the same mistake exists on endpoints that update or delete data, an attacker could also mess with or wipe out other accounts' information.

  

## 6. Root Cause

The backend trusts the ID sent by the user as proof that they're allowed to see the data, skipping the ownership check completely. On top of that, the community API leaks internal IDs in its JSON responses (Excessive Data Exposure), which makes it super easy for an attacker to find valid IDs to target even when they aren't simple numbers like `2`, `11`, and `18`.

  

## 7. Remediation

- **Check ownership on every request:** Whenever an endpoint grabs or changes a record using an ID, verify on the server side that the item actually belongs to the currently logged-in user (or that they have permission to view it).
    
- **Stop leaking extra data:** Only send back the exact fields the frontend actually needs to display. Strip internal IDs like `vehicle_id` from public responses like community posts.
    
- **Use harder-to-guess IDs as a bonus layer:** Random UUIDs are better than sequential numbers (`2`, `11`, `18`), _but_ remember they don't fix the bug on their own—if another endpoint leaks the UUID, it's still vulnerable without proper ownership checks.
    

## 8. My Understanding

Just being logged in isn't enough security. Every time an API uses an ID from my request to look something up, it needs to ask: _"Wait, does this actually belong to this user?"_ If it skips that question, changing a single number—or grabbing a leaked ID from another page's JSON response—lets anyone walk right into someone else's data.








