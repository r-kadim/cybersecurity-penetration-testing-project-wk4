# cybersecurity-penetration-testing-project-wk4
Full black-box penetration test by identifying vulnerabilities and exploiting them to demonstrate their impact, and document the findings in a professional report.

##  Reconnaissance

First step of this project is to reconnaissance (also known as foot printing) the target website https://medirozahospital.com with due permission which we do by using the six Kali Linux tools we learned about in week 2 namely whois, whatweb, nslookup, curl, wafw00f and dnsrecon. Each tool reveals a different piece of the
target, and together they build a full profile of the target.

### $whois medirozahospital.com
<img width="779" height="435" alt="whois" src="https://github.com/user-attachments/assets/43b537dd-cccc-4ecc-a8b0-243aa8048b51" />

This test reveals the registrar, registration and expiry dates, and name servers. We find out the registration server is http://www.namecheap.com. 
