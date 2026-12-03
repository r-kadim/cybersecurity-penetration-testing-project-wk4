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
| Rules |  Testing limited to the target domain only. No social engineering, no denial of service and no testing outside of agreed scope. <br />|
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

First step of this project is to reconnaissance (also known as foot printing) the target website https://medirozahospital.com with due permission by first identifying any exposed entry points in the site. To do this I first browsed through the website. 

<img width="467.5" height="581.75" alt="medirozahospital homepage" src="https://github.com/user-attachments/assets/27decc47-df4d-4934-9af4-9f2baff2d3b5" />

It is found there are two obvious entry points on the site namely patient login and staff login.  
<img width="955" height="462.5" alt="patient login" src="https://github.com/user-attachments/assets/9538d09b-bbe3-408a-8ad9-664ddc6361b7" />

<img width="955" height="462.5" alt="staff login" src="https://github.com/user-attachments/assets/1e7f5a32-b32f-47c4-9b2f-988ae42fcc87" />


using the six Kali Linux tools we learned about in week 2 namely whois, whatweb, nslookup, curl, wafw00f and dnsrecon. Each tool reveals a different piece of the
target, and together they build a full profile of the target.

### $whois medirozahospital.com
<img width="779" height="435" alt="whois" src="https://github.com/user-attachments/assets/43b537dd-cccc-4ecc-a8b0-243aa8048b51" />

This test reveals the registrar, registration and expiry dates, and name servers. We find out the registration server is http://www.namecheap.com. 

Next, I try to learn what directories exist on the website and which are accessible. We know that all websites have a robots.txt file in the main website directory which is a plain text file that tells which pages of the site a person can access. There are technically several ways to do this.

####  1. In Kali Linux Terminal and Command Prompt type curl https://medirozahospital.com/robots.txt 


<img width="775" height="478" alt="curl" src="https://github.com/user-attachments/assets/bbd6e0a8-3d47-4f6c-948c-573bcf9c287c" />
<img width="1103" height="605" alt="curl windows" src="https://github.com/user-attachments/assets/e9a9ac94-5a8a-4b6c-9b29-8ff68d7420a6" />


####  2.  Type https://medirozahospital.com/robots.txt in your browser addressbar.

<img width="1920" height="1029" alt="browser robot" src="https://github.com/user-attachments/assets/d49ab83b-722a-40e4-91ee-22e6f187259e" />

Using one of the methods above we learned that there are three directories namely /patient, /staff, and /old where all three are listed as disallow. This indirectly tells us that there is important information in these directories. 

Our task is to attack the website and find the three confidential lab reports of the patients so we must try to access the patient portal wihich immediately took us to a patient login page.

<img width="1141" height="768" alt="patient login" src="https://github.com/user-attachments/assets/285490a4-0581-4888-bb13-2c9584a70980" />

We tried a fake random username "rajesh" and password "test1234" where immediately we noticed the first security problem.

<img width="1119" height="858" alt="patient login error" src="https://github.com/user-attachments/assets/d4a97850-06b6-43e0-9da5-472978b9b623" />

It specifically tells us that the username does not exist instead of saying either username or password is incorrect. So now we tried username admin with the random password "test 1234" again.

<img width="1132" height="888" alt="admin error" src="https://github.com/user-attachments/assets/eff4673f-99ec-4df9-9a16-5b8c607e32c4" />

This showed username admin is correct, but password is incorrect. So we now know username admin is correct. Next we conducted a SQL injection test by placing " ' " after admin in the username field "admin' "

<img width="1130" height="885" alt="Sql proof" src="https://github.com/user-attachments/assets/028dba2a-7652-459f-8c51-963d537ed53c" />

This proves the patient login page is vulnerable to SQL injection so now all we had to do is add "--" and enter username as admin' -- . What this did was comment out everything after the username which bypassed the password check logging into the patient portal.

<img width="1234" height="691" alt="patient reports visible" src="https://github.com/user-attachments/assets/c875adca-2feb-442f-b6fa-51d17639722f" />

Downloaded the 3 patient files.
[patient_report_1.pdf](https://github.com/user-attachments/files/35772235/patient_report_1.pdf)
[patient_report_2.pdf](https://github.com/user-attachments/files/35772236/patient_report_2.pdf)
[patient_report_3.pdf](https://github.com/user-attachments/files/35772237/patient_report_3.pdf)


## Findings and Proof of Exploitation

## Risk Rating

## Recommendations and Remediation
