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

Vulnerability: The comment box saves my input and shows it to every visitor without encoding it.

How I found it: I posted a comment with a random word, and it showed up on the page every time I reloaded. That told me the input was stored.

Exploit: I posted a comment with a script tag and an alert inside, and it ran when the page loaded.

Fix: The site should encode comments before showing them on the page.

### 3. DOM XSS in document.write Sink Using Source location.search
Category: DOM-based XSS
Difficulty: Apprentice
Status: Solved

Vulnerability: The page takes the search term from the URL and writes it into the page with document.write, without cleaning it.

How I found it: I put a random word in the search box and checked the page source. My word was inside an image tag that the page built with JavaScript.

Exploit: I closed the image tag's attribute and added a new tag that ran an alert.

Fix: The site should not use document.write with URL data. It should encode the input, or use safer methods like textContent.


### 4. DOM XSS in innerHTML Sink Using Source location.search
Category: DOM-based XSS
Difficulty: Apprentice
Status: Solved


Vulnerability: The page takes the search term from the URL and puts it into the page with innerHTML, without cleaning it.

How I found it: I searched a random word and checked the page with the browser's inspect tool. My word was inside an element that JavaScript had filled in.

Exploit: I used an image tag with a broken source and an error handler that ran an alert. A plain script tag doesn't run with innerHTML, so this was the way around it.

Fix: The site should use textContent instead of innerHTML, or encode the input first.

### 5. DOM XSS in jQuery Anchor href Attribute Sink Using Source location.search
Category: DOM-based XSS
Difficulty: Apprentice
Status: Solved


ulnerability: The page takes a return path from the URL and puts it into a link's href with jQuery, without checking it.

How I found it: I changed the return path in the URL and saw the Back link change to match it. That told me the URL controlled the link.

Exploit: I set the return path to a javascript link with an alert. When I clicked Back, the alert ran.

Fix: The site should only allow safe web addresses in links, and block javascript links.

### 6. DOM XSS in jQuery Selector Sink Using a hashchange Event
Category: DOM-based XSS
Difficulty: Apprentice
Status: Solved

Vulnerability: The page reads the part of the URL after the hash and passes it into a jQuery selector without cleaning it.

How I found it: I looked at the page source and saw a script that scrolls to a post using the hash. I tested it by changing the hash and watching the page react.

Exploit: I put an image tag with an error handler in the hash, then triggered the hashchange so the page ran my alert.

Fix: The site should not pass URL data into a jQuery selector. It should check the value first.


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
