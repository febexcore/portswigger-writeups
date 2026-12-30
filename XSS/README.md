# Cross-Site Scripting (XSS)

## PortSwigger Web Security Academy

I have completed six hands-on Cross-Site Scripting labs, focusing on reflected, stored, and DOM-based XSS vulnerabilities.

## Completed Labs

### 1. Reflected XSS into HTML Context with Nothing Encoded
Category: Reflected XSS
Difficulty: Apprentice
Status: Solved
vulnerability: The search box puts my input straight into the page without encoding it.

How I found it: I typed a random word in the search box and saw it appear in the page. That told me my input was being reflected.

Exploit: I entered a script tag with an alert inside, and the browser ran it.

Fix: The site should encode user input before showing it on the page.


### 2. Stored XSS into HTML Context with Nothing Encoded
Category: Stored XSS
Difficulty: Apprentice
Status: Solved


### 3. DOM XSS in document.write Sink Using Source location.search
Category: DOM-based XSS
Difficulty: Apprentice
Status: Solved


### 4. DOM XSS in innerHTML Sink Using Source location.search
Category: DOM-based XSS
Difficulty: Apprentice
Status: Solved


### 5. DOM XSS in jQuery Anchor href Attribute Sink Using Source location.search
Category: DOM-based XSS
Difficulty: Apprentice
Status: Solved


### 6. DOM XSS in jQuery Selector Sink Using a hashchange Event
Category: DOM-based XSS
Difficulty: Apprentice
Status: Solved


## Skills Practiced

Cross-Site Scripting (XSS)
Reflected XSS
Stored XSS
DOM-based XSS
JavaScript security concepts
Web application security testing
Burp Suite


## Platform

[PortSwigger Web Security Academy](https://portswigger.net/web-security)

## Disclaimer

These write-ups are for educational purposes and document
hands-on practice in authorized lab environments.
