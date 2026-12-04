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

Limitations: No credentials were supplied; all access was gained purely through externally observable weaknesses.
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
This time it showed username admin is correct, but password is incorrect. So, I know username admin is correct. Next I conducted a SQL injection test by placing " ' " after admin in the username field "admin' "
<div align="center">
<img width="500" height="391.593" alt="Sql proof" src="https://github.com/user-attachments/assets/028dba2a-7652-459f-8c51-963d537ed53c" />
</div>
This proves the patient login page is vulnerable to SQL injection so now all we had to do is add "--" and enter username as admin' -- . What this did was comment out everything after the username which bypassed the password check logging into the patient portal.
<div align="center">
<img width="700" height="395.38087" alt="patient reports visible" src="https://github.com/user-attachments/assets/c875adca-2feb-442f-b6fa-51d17639722f" />
</div>
Downloaded the 3 patient files.

###   Decrypt the downloaded patient files.

   1.     To decrypt the obtained pdf files I went to https://networkwalks.com/hash-calculator/ uploaded each patient pdf files obtained each hash and then went to https://networkwalks.com/password-cracker/ and pasted each hash.
####   patient_report_1.pdf
<div align="center">
   <img width="389.5" height="404" alt="report 1 hash" src="https://github.com/user-attachments/assets/b5a9754b-e67e-4883-9e35-644f07420f9c" />
<img width="382" height="456.5" alt="report 1 password" src="https://github.com/user-attachments/assets/9b27ac53-dd63-4901-8dbe-bf7ad0bb3c56" />
</div>

<div align="center">
Report screenshot excluded from report due to patient privacy issues.
</div>

#### patient_report_2.pdf   
<div align="center">
<img width="387" height="404" alt="report 2 hash" src="https://github.com/user-attachments/assets/7ea2cce0-ac09-4422-b4f8-ef3630affc1a" />
<img width="347.5" height="457.5" alt="report 2 password" src="https://github.com/user-attachments/assets/3037adbe-830e-4a31-9d1c-7eb3593574d9" />
</div>

<div align="center">
Report screenshot excluded from report due to patient privacy issues.
</div>

#### patient_report_3.pdf 
<div align="center">
<img width="387" height="404" alt="report 3 hash" src="https://github.com/user-attachments/assets/160287f4-6ddf-406b-9a66-485af91a9bba" />


<img width="378.5" height="451" alt="report 3 password" src="https://github.com/user-attachments/assets/a0553103-8a5b-48f7-944e-9bb936173669" />

</div>

   2.     For patient 3 report the decrypter site did not have a sufficient wordlist to decrypt the file so I sought another method to decrypt it by uploading a personal password list JTR_default_password.txt to https://networkwalks.com/password-cracker/ and retried cracking the file with success. 

   <div align="center">
Report screenshot excluded from report due to patient privacy issues. 
      
</div>
        <div align="center">
<img width="400" height="488.2431" alt="report 3 password with uploaded list" src="https://github.com/user-attachments/assets/f455c893-d6df-4ba7-95a1-0483c35079fe" />


   </div>

###   Find the Critical Data exposure.

Final task of this project was to find the salaries of all hospital employees and the shareholder information of the hospital. To do this I assumed something must be hidden in the metadata of the patient files I gained access to. To read the metadata I first made a decrypted copy of the three patient files by using qpdf tool which is a command line tool that can decrypt a password protected PDF and save a clean copy in Kali Linux. 

qpdf --password='123456' --decrypt patient_report_1.pdf report1_open.pdf

<div align="center">

   Decrypted report file excluded from report due to patient privacy issues. 

</div>

qpdf --password='password' --decrypt patient_report_2.pdf report2_open.pdf

<div align="center">

   Decrypted report file excluded from report due to patient privacy issues. 
</div>

qpdf --password='!@#$%^&' --decrypt patient_report_3.pdf report3_open.pdf   

<div align="center">

   Decrypted report file excluded from report due to patient privacy issues. 

</div>

Then I obtained the metadata of each of the decrypted pdf files using the tool exiftool in Kali Linux .

<div align="center">
   
<img width="389.5" height="242.5" alt="metadata report 1" src="https://github.com/user-attachments/assets/bb219d91-40a3-4630-b197-6de5397680c4" />

<img width="388" height="242" alt="metadata report 2" src="https://github.com/user-attachments/assets/edcd15c2-7595-4a73-86df-3d33dfe79836" />

 </div>
<div align="center">
   
<img width="389.5" height="240" alt="metadata report 3" src="https://github.com/user-attachments/assets/4b048aa8-4bbe-42fa-9f1a-c6110fcde787" />
</div>

In report 3 it revealed the author is j.malik and he revealed /old directory I saw in robots.txt is the backup of the domain. I opened the directory in my browser which was not locked despite saying disallowed in robot.txt. This directory has a file named mediroza_db_backup_2019.sql which I downloaded to see what information it contained. With the help of ChatGPT I converted the file to a more readable format listing the employees with salary information and shareholders with their holdings.

<div align="center">

| **Mediroza General Hospital** | **- Staff Salary Database**| | | |
|---|---|---|---|---|
| **No.** | **Employee Name** | **Job Title** | **Department** | **Monthly Salary (ZAR)** |
| 1 | Dr. Rajesh Naidoo | Chief Pathologist | Diagnostics Lab | 138,000 |
| 2 | Sarah Botha | Chief Financial Officer | Finance | 152,000 |
| 3 | Dr. Johan van der Merwe | Medical Director | Management | 160,000 |
| 4 | Dr. Anita Naicker | Consultant Cardiologist | Cardiology | 132,000 |
| 5 | Dr. Ahmed Kara | Consultant Physician | Internal Medicine | 128,000 |
| 6 | Dr. Yusuf Cassim | Senior Registrar | Emergency & Trauma | 74,000 |
| 7 | Michael Roberts | HR Director | Human Resources | 96,000 |
| 8 | Susan Pretorius | HR Officer | Human Resources | 32,000 |
| 9 | Jameel Malik | IT Systems Administrator | IT | 58,000 |
| 10 | Thabo Molefe | Network Engineer | IT | 46,000 |
| 11 | Nomvula Khumalo | Registered Nurse | Emergency & Trauma | 34,000 |
| 12 | Lerato Mokoena | Registered Nurse | Pediatrics | 33,000 |
| 13 | Bongani Ndlovu | Registered Nurse | Cardiology | 35,000 |
| 14 | Zanele Mahlangu | Nursing Sister | Theatre | 42,000 |
| 15 | Kagiso Sithole | Pharmacist | Pharmacy | 61,000 |
| 16 | Naledi Zulu | Pharmacy Assistant | Pharmacy | 26,000 |
| 17 | Themba Nkosi | Radiographer | Radiology | 44,000 |
| 18 | Palesa Radebe | Radiographer | Radiology | 43,000 |
| 19 | Deepak Pillay | Lab Technologist | Diagnostics Lab | 41,000 |
| 20 | Kavitha Govender | Lab Technician | Diagnostics Lab | 35,000 |
| 21 | Dr. Suresh Moodley | Consultant Radiologist | Radiology | 130,000 |
| 22 | Dr. Fatima Patel | Pediatrician | Pediatrics | 118,000 |
| 23 | Nisha Singh | Physiotherapist | Rehabilitation | 48,000 |
| 24 | Dr. Vikram Chetty | Anaesthetist | Theatre | 135,000 |
| 25 | David Smith | Facilities Manager | Operations | 52,000 |
| 26 | Karen O'Connor | Billing Administrator | Finance | 29,000 |
| 27 | James Wilson | Security Supervisor | Operations | 27,000 |
| 28 | Linda Fourie | Receptionist | Front Office | 19,000 |
| 29 | Peter van Wyk | Procurement Officer | Supply Chain | 38,000 |
| 30 | Andile Mbeki | Ward Clerk | Administration | 21,000 |
| | | | | |
|**Salary Summary**|||||
||||||
| **TOTAL EMPLOYEES:**|  **30** | | **Monthly Payroll** | **R1,774,000** |
||||||
|Total Monthly Payroll:|R1,774,000||Average Monthly Salary:|R59,133.33|
||||||
|Highest Salary::|R160,000||Lowest Salary:|R19,000|
||||||

 </div>

This revealed there are 30 staff members and that Dr. Johan van der Merwe is the highest paid staff member in Mediroza Hospital as its medical director. It also revealed that the hospital spends R1,774,000 monthly to pay its entire staff.
 
<div align="center">

| **Mediroza General Hospital**  | **–  Shareholder Database**| | |
|---|---|---|---|
| **No.** | **Shareholder Name** | **Share Percentage** | **Share Class** |
| 1 | Dr. Rajesh Naidoo | 18% | Ordinary |
| 2 | Cedar Health Holdings (Pty) Ltd | 15% | Ordinary |
| 3 | Dr. Johan van der Merwe | 12% | Ordinary |
| 4 | Reddy Family Trust | 11% | Ordinary |
| 5 | Thabo Molefe | 10% | Ordinary |
| 6 | Sarah Botha | 9% | Ordinary |
| 7 | Dr. Ahmed Kara | 8% | Preferential |
| 8 | Naledi Zulu | 7% | Ordinary |
| 9 | Michael Roberts | 6% | Ordinary |
| 10 | Dr. Vikram Chetty | 4% | Preferential |
| | | | |
| **TOTAL SHAREHOLDERS:** | 10| **100%** | |
| | | | |
| **Shareholding Summary** | | | |
| **Metric** | **Result** | | |
| Total Shareholders | 10 | | |
| Total Ownership | 100% | | |
| Ordinary Shareholding | 78% | | |
| Preferential Shareholding | 22% | | |
| Total Shares Held | 1,000,000 | | |

 </div>

This revealed that some staff members are also shareholders of the hospital. It revealed Dr. Rajesh Naidoo is the largest shareholder as well as staff followed by Dr. Johan van der Merwe who is the second highest individual shareholder. We also learned there are a total of 10 shareholders.
 

In the staff list I noticed an employee named Jameel Malik whose email address is j.malik linking him back to the author of report3 metadata who left the comment for the backup data. He happens to be the IT Systems Administrator of Mediroza Hospital.

<img width="500" height="256.74326" alt="jmalik" src="https://github.com/user-attachments/assets/cff3a681-5d75-4758-b895-777a2a9705ed" />

## Risk Rating

| No. | Vulnerability | Location | Risk |
|:---:|---|---|:---:|
| 1 | Username enumeration on patient login page | `patient/login.php` | Medium |
| 2 | SQL detection in patient login | `patient/login.php` | Medium |
| 3 | SQL injection login bypass | `patient/login.php` | Critical |
| 4 | Encrypted PDFs accessible after login bypass | `patient/reports/` | High |
| 5 | Weak PDF passwords easily crackable with a wordlist | `patient_report_*.pdf` | High |
| 6 | Sensitive metadata left in patient PDF files | `patient_report_3.pdf` | Medium |
| 7 | Forgotten backup folder with directory listing enabled | `old/` | Critical |
| 8 | Confidential staff salaries and shareholder data in plain text | `old/mediroza_db_backup_2019.sql` | Critical |

### Risk Summary

| Risk Level | Count |
|---|:---:|
| Critical | 3 |
| High | 2 |
| Medium | 2 |
| **Total** | **7** |

## Recommendations and Remediation

There are a few security vulnerabilities for https://medirozahospital.com which needs to be reviewed. The patient login page specifically points out a username is incorrect instead of vaguely telling either your username or password is incorrect. This vulnerability allows a malicious person to easily guess a username and go on from there.  It is highly recommended that the login page gives the same error message for incorrect username or password and never reveal which one is actually incorrect. SQL injections raw user input should be disabled by default and bypass commands should not be allowed. The patient report pdf files have relatively weak passwords and should be changed immediately to passwords that cannot be easily guessed by a wordlist. Patient report pdf files should not contain any server side metadata and should be stripped before distribution unlike what happened with patient_report_3.pdf. The command exiftool -all= filename.pdf will clean all the metadata from the file. Directory listing should be disabled for inaccessible folders and highly recommended not to list any backup files within these directories and moved to a hidden portion of the site that is not openly accessible like /old or /old directory should be locked from public access. It is ill advisable to have shareholder information within the same file as the staff information and recommended put each information in a separate file.
