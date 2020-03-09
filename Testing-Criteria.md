This Page is to detail possible avenues of testing we were considering using when developing our website and is by no means an exhaustive listing of tests we ran.

Best practices dictate that when following best practices for web application development that we look and test for the follow items.

* 1. Types of Injection to harden against
* SQLi
* Proper handling of special characters such is the case of handle characters / Escaped character handling.
* Script Injection and general hardening our website against Weird behavior.

* 2. URL Manipulation
* 3.XSS
      Testing the HTTP protocol and forcing redirects to HTTPS
      URL manipulation via GET and using POST especially when handling sensitive content.
* 4.MISC.
Password Cracking (Running a list of the most commonly used PWords / Unames)
	Cookie handling 
( Making sure the site does not store cookies and if it must, have tokens expire and stored credentials are encrypted)
		
* Static Code analysis
* Ensuring accounts and resources that are unneeded are removed / disabled and defaults are changed

