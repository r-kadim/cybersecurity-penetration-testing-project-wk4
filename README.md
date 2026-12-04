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
### Target https://medirozahospital.com/

### Tools Used
The table below lists each tool used in this report and its purpose.
<div align="center">

| **Tool**             | **Purpose**                                                                                        |
| -------------------- | -------------------------------------------------------------------------------------------------- |
| Kali Linux & Windows | Operating systems used for penetration testing activities                                          |
| whois                | Find domain registration details (owner, dates, name servers).                                     |
| curl                 | Read the HTTP response headers of the website.                                                     |
| qpdf                 | A command line tool in Kali Linux that can decrypt a password protected PDF and save a clean copy  |
| robot.txt            | A plain text file in a website main directory that tells which pages a person can or cannot access.|
</div>

### Approach Taken

##### 1.  Reconnaissance — passive information gathering on the target domain.
##### 2.  Identify obvious entry points to the site.
##### 3.  Exploit the entry points, access the site, and gather the confidential data files.
##### 3.  Decrypt the confidential data files review files for any further hidden information that can be expoited.
##### 4.  Report findings with evidence and guidance to correct these issues.

Limitations: As a black-box test, no credentials or internal documentation were supplied; all access was gained purely through externally observable weaknesses.
## Findings and Proof of Exploitation
###  Reconnaissance

First step of this project is to reconnaissance (also known as foot printing) the target website https://medirozahospital.com with due permission by first identifying any exposed entry points in the site. To do this I first browsed through the website. 

<div align="center">
<img width="467.5" height="581.75" alt="medirozahospital homepage" src="https://github.com/user-attachments/assets/27decc47-df4d-4934-9af4-9f2baff2d3b5" />
</div>
It is found there are two obvious entry points on the site namely patient login and staff login.  
<div align="center">
<img width="477.5" height="231.25" alt="patient login" src="https://github.com/user-attachments/assets/9538d09b-bbe3-408a-8ad9-664ddc6361b7" />

<img width="477.5" height="231.25" alt="staff login" src="https://github.com/user-attachments/assets/1e7f5a32-b32f-47c4-9b2f-988ae42fcc87" />
</div>


Then I tried to gain more information about the target site by entering the command $whois medirozahospital.com in the Kali Linux terminal.
<div align="center">
<img width="475.19" height="265.35" alt="whois" src="https://github.com/user-attachments/assets/43b537dd-cccc-4ecc-a8b0-243aa8048b51" />
</div>

This test revealed the registrar, registration and expiry dates, and name servers. We find out the registration server is http://www.namecheap.com. Next, I try to learn what directories exist on the website, and which are accessible. We know that all websites have a robots.txt file in the main website directory which is a plain text file that tells which pages of the site a person can access.  There are technically several ways to do this, but the most common ways are listed below.

####  A. In Kali Linux Terminal and Windows Command Prompt type curl https://medirozahospital.com/robots.txt 

<div align="center">
<img width="500" height="308.3871" alt="curl" src="https://github.com/user-attachments/assets/bbd6e0a8-3d47-4f6c-948c-573bcf9c287c" />
<img width="500" height="274.25204" alt="curl windows" src="https://github.com/user-attachments/assets/e9a9ac94-5a8a-4b6c-9b29-8ff68d7420a6" />
</div>

####  B.  Type https://medirozahospital.com/robots.txt in your browser addressbar.
<div align="center">
<img width="500" height="267.96875" alt="browser robot" src="https://github.com/user-attachments/assets/d49ab83b-722a-40e4-91ee-22e6f187259e" />
</div>
Using one of the methods above we learned that there are three directories namely /patient, /staff, and /old where all three are listed as disallow. This indirectly tells us that there is some important information in these directories. 

Our task was to attack the website and find the three confidential lab reports of the patients so we must try to access the patient portal wihich immediately took me to a patient login page.
<div align="center">
<img width="500" height="336.5468887" alt="patient login" src="https://github.com/user-attachments/assets/285490a4-0581-4888-bb13-2c9584a70980" />
</div>

I tried a fake random username "rajesh" and password "test1234" where I immediately noticed the first security problem.

<div align="center">
<img width="500" height="383.37802" alt="patient login error" src="https://github.com/user-attachments/assets/d4a97850-06b6-43e0-9da5-472978b9b623" />
</div>
It specifically told us that the username does not exist instead of saying either username or password is incorrect. So now we tried username admin with the random password "test 1234" again.
<div align="center">
<img width="500" height="392.2262" alt="admin error" src="https://github.com/user-attachments/assets/eff4673f-99ec-4df9-9a16-5b8c607e32c4" />
</div>
This time it showed username admin is correct, but password is incorrect. So, we now know username admin is correct. Next we conducted a SQL injection test by placing " ' " after admin in the username field "admin' "
<div align="center">
<img width="500" height="391.593" alt="Sql proof" src="https://github.com/user-attachments/assets/028dba2a-7652-459f-8c51-963d537ed53c" />
</div>
This proves the patient login page is vulnerable to SQL injection so now all we had to do is add "--" and enter username as admin' -- . What this did was comment out everything after the username which bypassed the password check logging into the patient portal.
<div align="center">
<img width="700" height="395.38087" alt="patient reports visible" src="https://github.com/user-attachments/assets/c875adca-2feb-442f-b6fa-51d17639722f" />
</div>
Downloaded the 3 patient files.
[patient_report_1.pdf](https://github.com/user-attachments/files/35772235/patient_report_1.pdf)
[patient_report_2.pdf](https://github.com/user-attachments/files/35772236/patient_report_2.pdf)
[patient_report_3.pdf](https://github.com/user-attachments/files/35772237/patient_report_3.pdf)

###   Decrypt the downloaded patient files.

1.  To decrypt the obtained pdf files I went to https://networkwalks.com/hash-calculator/ uploaded each patient pdf files obtained each hash and then went to https://networkwalks.com/password-cracker/ and pasted each hash.
####   patient_report_1.pdf
<div align="center">
   <img width="389.5" height="404" alt="report 1 hash" src="https://github.com/user-attachments/assets/b5a9754b-e67e-4883-9e35-644f07420f9c" />
<img width="382" height="456.5" alt="report 1 password" src="https://github.com/user-attachments/assets/9b27ac53-dd63-4901-8dbe-bf7ad0bb3c56" />
</div>

<div align="center">
<img width="560" height="774" alt="report 1" src="https://github.com/user-attachments/assets/3098543f-b7aa-439a-9e06-13655cfe2609" />
</div>

#### patient_report_2.pdf   
<div align="center">
<img width="387" height="404" alt="report 2 hash" src="https://github.com/user-attachments/assets/7ea2cce0-ac09-4422-b4f8-ef3630affc1a" />
<img width="347.5" height="457.5" alt="report 2 password" src="https://github.com/user-attachments/assets/3037adbe-830e-4a31-9d1c-7eb3593574d9" />
</div>

<div align="center">
<img width="560" height="774" alt="report 2" src="https://github.com/user-attachments/assets/ab32e9f9-1753-4db6-9fd1-3d2decd7dd8b" />
</div>

#### patient_report_3.pdf 
<div align="center">
<img width="387" height="404" alt="report 3 hash" src="https://github.com/user-attachments/assets/160287f4-6ddf-406b-9a66-485af91a9bba" />


<img width="378.5" height="451" alt="report 3 password" src="https://github.com/user-attachments/assets/a0553103-8a5b-48f7-944e-9bb936173669" />

</div>

2.  For patient 3 report the decrypter site did not have a sufficient wordlist to decrypt the file so I sought another method to decrypt it by uploading a personal password list JTR_default_password.txt to https://networkwalks.com/password-cracker/ and retried cracking the file with success. 

   <div align="center">
<img width="563" height="774" alt="report 3" src="https://github.com/user-attachments/assets/59578e90-a4f3-4e6a-a6bd-dba873d940a9" />    
      
<img width="400" height="488.2431" alt="report 3 password with uploaded list" src="https://github.com/user-attachments/assets/f455c893-d6df-4ba7-95a1-0483c35079fe" />


   </div>

###   Find the Critical Data exposure.

Final task of this project was to find the salaries of all hospital employees and the shareholder information of the hospital. To do this I assumed something must be hidden in the metadata of the patient files I gained access to. To read the metadata I first made a decrypted copy of the three patient files by using qpdf tool which is a command line tool that can decrypt a password protected PDF and save a clean copy in Kali Linux. 

qpdf --password='123456' --decrypt patient_report_1.pdf report1_open.pdf

qpdf --password='password' --decrypt patient_report_2.pdf report2_open.pdf

qpdf --password='!@#$%^&' --decrypt patient_report_3.pdf report3_open.pdf   

[report1_open.pdf](https://github.com/user-attachments/files/35843386/report1_open.pdf)

[report2_open.pdf](https://github.com/user-attachments/files/35843387/report2_open.pdf)

[report3_open.pdf](https://github.com/user-attachments/files/35843388/report3_open.pdf)

Then I obtained the metadata of each of the decrypted pdf files using the tool exiftool in Kali Linux .


<img width="779" height="485" alt="metadata report 1" src="https://github.com/user-attachments/assets/bb219d91-40a3-4630-b197-6de5397680c4" />

<img width="776" height="484" alt="metadata report 2" src="https://github.com/user-attachments/assets/edcd15c2-7595-4a73-86df-3d33dfe79836" />

<img width="779" height="480" alt="metadata report 3" src="https://github.com/user-attachments/assets/4b048aa8-4bbe-42fa-9f1a-c6110fcde787" />

In report 3 it revealed the author is j.malik and revealed /old directory I saw in robots.txt is the backup of the domain. I opened the directory in my browser which was not locked despite saying disallowed in robot.txt. This directory has a file named mediroza_db_backup_2019.sql which was dowloaded to see what information it contained. 






## Findings and Proof of Exploitation

## Risk Rating

## Recommendations and Remediation
