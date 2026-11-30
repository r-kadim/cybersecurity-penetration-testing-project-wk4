<div align="center">

#  PENETRATION TESTING REPORT
PENETRATION TESTING PROJECT - Mediroza General Hospital - 
W4 | CYBERSECURITY |  NETWORKWALKS

</div>

| <br>Pentester Name<br /> Cybersecurity Professional | Rajesh Kadim |
| :---: | :--- |
| Program/Batch | Networkwalks - B084 |
| Date | November 29, 2026 |
| Project Type |  W4 - Penetration Testing & Vulnerability Assessment <br />|
| Client Name |  Mediroza General Hospital <br />|
| Client Target |  https://medirozahospital.com <br />|
| Scope |  Full black-box penetration test. Identify vulnerabilities, exploit them to demonstrate real impact, and document all findings in a professional report. <br />|
| Rules |  Testing limited to the target domain only. No social engineering. No denial of service. No testing outside agreed scope. <br />|
| Authorization | Yes |

## 1. Liability Disclaimer
The activities performed on these devices were performed with secured written permission using my own permitted devices. Please do not repeat any of the steps below without written permission as unauthorized access can lead to criminal charges.

# 

## Executive Summary 

We were tasked with a black-box penetration test of the website medirozahospital.com identifying vulnerabilities and exploiting them to demonstrate their impact and document the findings. The testing is limited to the target domain only. No social engineering, denial of service, and no testing outside of agreed scope. Written authorisation was provided by client to conduct security testing on their web infrastructure.

We were tasked with attacking the website and find the 3 confidential PDF lab reports, crack the encryption of these files and then finding the staff salaries and shareholder information of the hospital. After these are obtained we were tasked to write up a penetration report for the client.
patients 





## Scope and Methodology

###  Reconnaissance

First step of this project is to reconnaissance (also known as foot printing) the target website https://medirozahospital.com with due permission which we do by using the six Kali Linux tools we learned about in week 2 namely whois, whatweb, nslookup, curl, wafw00f and dnsrecon. Each tool reveals a different piece of the
target, and together they build a full profile of the target.

### $whois medirozahospital.com
<img width="779" height="435" alt="whois" src="https://github.com/user-attachments/assets/43b537dd-cccc-4ecc-a8b0-243aa8048b51" />

This test reveals the registrar, registration and expiry dates, and name servers. We find out the registration server is http://www.namecheap.com. 

## Findings and Proof of Exploitation

## Risk Rating

## Recommendations and Remediation
