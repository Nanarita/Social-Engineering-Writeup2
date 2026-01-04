# Social-Engineering-Writeup2
ParrotPost: Phishing Analysis - Write-Up
Lab Objective

In this challenge, I performed a forensic analysis of a sophisticated phishing email reported by a senior executive. The objective was to investigate the email's legitimacy, identify its source, and deobfuscate malicious code used for credential harvesting.

Task 2: Phishing Email Analysis
I began by investigating the suspicious .eml file, URGENTParrotPostAccountUpdateRequired.eml.

Originating IP: I located the source IP address in the email headers as 109.205.120.0.

Geolocation: Using iplocation.net, I confirmed the sending server is located in Latvia.

Reply-To Address: I identified that the Reply-To address was different from the From address, which is a significant red flag for phishing.

Custom Header: I found a non-standard header starting with X- that contained a specific flag/value for the lab.

Task 3: Email Header Forensics
Objective: Trace the network origin and metadata of the suspicious .eml file.

Source IP Attribution: By inspecting the raw SMTP headers, I identified the originating server in the bottom-most Received field.

Finding: The source IP is 109.205.120.0.

Geographic Analysis: Using iplocation.net, the IP resolved to Latvia.

MTA (Mail Transfer Agent) Manipulation: I analyzed the Reply-To header, which is a common vector for Business Email Compromise (BEC).

Finding: The return path was set to no-reply@postparr0t.thm, which differed from the display "From" address.

Flag Extraction: I performed a string search for custom X-headers.

Value: THM{y0u_f0und_7h3_h34d3r}
<img width="1586" height="439" alt="image" src="https://github.com/user-attachments/assets/9d4e3a88-9a7f-4e6f-86c9-a02bf79a1b05" />

Task 4: Static Analysis of Attachment
Objective: Identify the obfuscation techniques used to bypass email security filters (SEG).

Encoding Detection: The attachment ParrotPostACTIONREQUIRED.htm appeared as a blank or scrambled file initially. Inspection of the source code revealed the payload was stored in a variable and encoded in Base64.

JavaScript Execution: The script utilized the atob() function, which is the standard JavaScript method for decoding Base64 strings into plain text for the browser to render.

Layered Obfuscation: After decoding the primary payload, I discovered a secondary hidden flag within a commented section.

Flag: THM{0bfu5c4710n_15_f45c1n471n6}

<img width="1581" height="466" alt="image" src="https://github.com/user-attachments/assets/bbf16cf5-b80b-4d72-9f0f-bb7f779b20f7" />

Task 5, 6, & 7: Deobfuscating HTML, CSS, & JS
Objective: Reverse-engineer the "minified" and encoded front-end code to reveal the attacker's infrastructure.

HTML Entity Decoding (Task 5): The header text used hex-encoded entities (e.g., &#x50;). After decoding these via CyberChef, the hidden title was revealed as: "ParrotPost Account Update".
<img width="1574" height="199" alt="image" src="https://github.com/user-attachments/assets/a0d013dc-1618-49f3-a120-fb0dee322e02" />


Code Normalization (Task 6 & 7): The CSS and JavaScript logic were "minified" to prevent human analysis. I used a Beautifier to restore the code's structure (adding whitespace/indentation).

Task 6: 
<img width="1569" height="207" alt="image" src="https://github.com/user-attachments/assets/07c265ab-4cb3-4c09-aa6a-30fee9b27e18" />

Task 7:
<img width="1567" height="321" alt="image" src="https://github.com/user-attachments/assets/74c3f56c-5efe-4ed6-9977-40a491ba1c38" />


Command & Control (C2) Identification: Analysis of the beautified JavaScript revealed the POST request destination for stolen data.

C2 URL: http://parrot-post.thm/cred-capture.php

Task 8: Dynamic Analysis & Credential Recovery
Objective: Observe the attack in a controlled environment and recover stolen data.

Live Traffic Capture: I executed the .htm file in a sandboxed Firefox browser. With Developer Tools (F12) open, I monitored the Network Tab during a dummy login attempt.

Exfiltration Confirmation: Upon clicking "Sign In," the browser sent the dummy credentials to the attacker's PHP script. The server responded with the session flag.

Session Flag: THM{c4p7ur3d_y0ur_cr3d5}

Data Breach Recovery: I performed a directory traversal search on the attacker's web server and found a log file containing a list of previous victims.

Victim: Chris Smith

Recovered Password: FlyL1ke! A~Bird
<img width="1590" height="463" alt="image" src="https://github.com/user-attachments/assets/2961d077-eeee-477b-9135-4b110dadd2d6" />


<img width="1326" height="859" alt="image" src="https://github.com/user-attachments/assets/17a90608-df3a-4ec2-b259-04ed5102a4cf" />


Tools Used:
CyberChef: Base64 and HTML Entity decoding.

MXToolbox: Analyzing raw email headers.

Beautifier.io: Reversing minified CSS and JavaScript.

Browser DevTools: Monitoring network exfiltration and capturing the flag.
