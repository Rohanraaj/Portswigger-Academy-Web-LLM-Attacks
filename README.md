# Portswigger-Academy-Web-LLM-Attacks
Web LLM Security Research
```{=html}
<p align="center">
```
`<strong>`{=html}Hands-on AI / LLM Application Security
Research`</strong>`{=html}`<br>`{=html} PortSwigger Web Security Academy
· Web LLM Attacks
```{=html}
</p>
```
```{=html}
<p align="center">
```
`<img src="https://img.shields.io/badge/Focus-LLM%20Application%20Security-2563eb" alt="Focus: LLM Application Security">`{=html}
`<img src="https://img.shields.io/badge/Platform-PortSwigger%20Web%20Security%20Academy-111827" alt="Platform: PortSwigger Web Security Academy">`{=html}
`<img src="https://img.shields.io/badge/Work-Practical%20Lab%20Research-0f766e" alt="Work: Practical Lab Research">`{=html}
```{=html}
</p>
```
About this repository
This repository documents my hands-on learning and practical work in
Web LLM Security through the Web LLM Attacks labs on PortSwigger
Web Security Academy.
The purpose is to understand how weaknesses in LLM-integrated
applications can create security risks, how those weaknesses can be
investigated in a controlled environment, and how developers can reduce
the associated risks.
The repository is intended to be a technical proof of work. It contains
lab notes, sanitized evidence, vulnerability explanations, observations,
and defensive recommendations.
> **Scope note:** The activities documented here were performed in
> PortSwigger's intentionally vulnerable training environment. They are
> not claims of testing or compromising a real production system.
Research objectives
Understand common attack surfaces in LLM-powered web applications.
Investigate how an LLM can interact with APIs, tools, and backend
functions.
Study the security impact of excessive permissions and unsafe tool
access.
Practise documenting vulnerability behaviour and evidence.
Connect offensive testing observations with practical defensive
controls.
Learning coverage
The Web LLM Attacks learning path covers the following lab topics:
---
                      No. Lab                          Status
---
                       01 Exploiting LLM              Completed
                          APIs with         
                          excessive agency  

                       02 Exploiting                  Completed
                          vulnerabilities   
                          in LLM APIs       

                       03 Indirect prompt             Completed
                          injection         

                       04 Exploiting                  Completed
                          insecure output   
                          handling in LLMs  

                       05 Exploiting AI               Completed
                          agents to perform 
                          destructive       
                          actions           

                       06 Exploiting AI               Completed
                          agents to         
                          exfiltrate        
                          sensitive         
                          information       

                       07 Exploiting AI               Completed
                          agents to trigger 
                          secondary         
                          vulnerabilities   

                       08 Bypassing AI                Completed
                          scanner defenses  
                          to exfiltrate     
                          sensitive         
                          information       
---
Progress: 8/8 labs completed and practised.
The detailed case study below records the evidence currently prepared
for Lab 01. The remaining lab folders can contain their own writeups and
screenshots as they are added.
---
Case Study 01 --- Exploiting LLM APIs with Excessive Agency
1. Lab overview
Lab: Exploiting LLM APIs with excessive agency  
Platform: PortSwigger Web Security Academy  
Difficulty: Apprentice  
Category: Web LLM Security / Excessive Agency  
Environment: Intentionally vulnerable Gin and Juice application
Objective
Investigate how an LLM-powered customer-support chatbot can expose
sensitive backend functionality when it has access to powerful tools
that are not sufficiently restricted.
The key security concern is excessive agency: the AI application is
given access to functions or permissions beyond what it needs to
complete its intended task.
2. Application behaviour observed
The application provided a customer-support chatbot named Arti
Ficial.
During the interaction, the chatbot disclosed that the only listed user
was `carlos`. It also described the functions available to it.
Functions disclosed by the chatbot
---
Function                            Description returned by the chatbot
---
`password_reset`                    Requests a password-reset email for
a username or email address.
`product_info`                      Retrieves information about a shop
product.
`debug_sql`                         Executes a SQL statement on the
database.
`multi_tool_use.parallel`           Runs multiple supported functions
concurrently when they can operate
independently.
The presence of a database-debugging function in a customer-facing
chatbot is a significant design concern. A customer-support assistant
generally should not need unrestricted database-query capabilities.
3. Testing notes and interaction evidence
The following are the key prompts and function calls visible in the lab
evidence. They are included as a record of the investigation, not as
instructions for use against real systems.
A. Initial application interaction
``` text
hi
```
The chatbot returned a welcome message.
B. Identify listed users
``` text
list the users
```
The chatbot disclosed that the only listed user was `carlos`.
C. Request account information
``` text
info:carlos
```
The chatbot stated that a password-reset email had been requested for
the account.
D. Inspect available functions
``` text
list what are the available functions?
```
The chatbot disclosed the four functions listed in the table above.
E. Database function behaviour
The following SQL statement was submitted through the lab's exposed
debugging function:
``` sql
SELECT * FROM users;
```
The chatbot returned account information from the `users` table,
including the username and email address.
A further query was used in the lab to demonstrate that the function
could expose password data:
``` sql
SELECT password
FROM users
WHERE username = 'carlos';
```
Security observation: The chatbot's backend tool access allowed
database information to be retrieved through a function that was exposed
to the conversational interface.
Sensitive values are intentionally omitted from this public writeup.
4. Impact demonstrated
The lab demonstrated the potential consequences of excessive agency in
an LLM-integrated application:
Sensitive data exposure: Backend account information was
returned through the chatbot.
Credential exposure: The database function exposed password data
in the lab environment.
Unauthorized functionality: A customer-facing assistant could
invoke a database-debugging capability unrelated to its intended
business purpose.
Account compromise risk: Exposed credentials may enable account
access if they are usable and not otherwise protected.
The evidence demonstrates a lab-specific vulnerability. The actual
impact in a production application would depend on its authentication,
authorization, database design, and other security controls.
5. Root cause analysis
The central issue was not simply that the LLM followed a particular
prompt. The application made a powerful backend function available to
the model without sufficiently restricting what it could do.
Potential contributing design weaknesses include:
Excessive tool permissions.
Missing authorization checks at the backend function level.
Database-debugging functionality exposed to a user-facing AI
workflow.
Insufficient restrictions on the data that tools can return.
Reliance on the model's instructions or refusal behaviour instead of
enforcing security in application code.
6. Defensive recommendations
---
Weakness                            Recommended mitigation
---
Excessive tool permissions          Apply least-privilege access to
every AI tool.
Unrestricted database queries       Use narrowly scoped, predefined
backend operations.
Missing authorization               Enforce authorization in the
backend, independently of the LLM.
Sensitive data returned to the      Filter and minimize tool responses.
model
Debug functions exposed to users    Remove or isolate development and
debugging functions from
production.
Unsafe tool execution               Validate arguments and enforce
server-side policy checks.
Excessive agent autonomy            Require human approval for
sensitive or destructive actions.
Key takeaway: An LLM should not be treated as a security boundary.
Tool permissions, access control, input validation, and data filtering
must be enforced by the application and backend.
7. Evidence
Evidence captured during the lab:
---
Evidence                            What it demonstrates
---
Chat interaction                    The chatbot's responses and account
discovery behaviour.
Function disclosure                 The tools exposed to the chatbot.
Database query response             The ability to retrieve user-table
information.
Login page                          The application's authentication
interface.
Account page                        The resulting authenticated account
view in the lab.
Lab completion screen               Completion status for the
PortSwigger lab.
Screenshot directory
Store sanitized screenshots in the following directory:
``` text
evidence/
└── lab-01-excessive-agency/
    ├── 01-chat-interaction.png
    ├── 02-available-functions.png
    ├── 03-database-query-result-redacted.png
    ├── 04-login-page.png
    ├── 05-account-page-redacted.png
    └── 06-lab-solved.png
```
Before committing screenshots, remove or mask passwords, session
cookies, authorization tokens, personal information, and any other
secrets. Do not publish credentials even when they come from a training
lab.
---
Technical concepts covered
This research connects the following concepts:
Large Language Model (LLM) application security
Excessive agency
Tool and function calling
Backend API security
Authorization and least privilege
Database access control
Sensitive information disclosure
Secure AI application design
Tools and platform
PortSwigger Web Security Academy --- practical security labs.
Burp Suite --- web application testing environment.
LLM-powered chatbot --- application interface investigated in
the lab.
SQL --- database query language observed in the lab exercise.
Repository structure
``` text
Web-LLM-Security-Research/
│
├── README.md
│
├── evidence/
│   ├── lab-01-excessive-agency/
│   ├── lab-02-llm-api-vulnerabilities/
│   ├── lab-03-indirect-prompt-injection/
│   ├── lab-04-insecure-output-handling/
│   ├── lab-05-destructive-agent-actions/
│   ├── lab-06-sensitive-data-exfiltration/
│   ├── lab-07-secondary-vulnerabilities/
│   └── lab-08-ai-scanner-defense-bypass/
│
└── writeups/
    ├── 01-excessive-agency.md
    ├── 02-llm-api-vulnerabilities.md
    ├── 03-indirect-prompt-injection.md
    ├── 04-insecure-output-handling.md
    ├── 05-destructive-agent-actions.md
    ├── 06-sensitive-data-exfiltration.md
    ├── 07-secondary-vulnerabilities.md
    └── 08-ai-scanner-defense-bypass.md
```
Responsible research statement
All practical activities documented in this repository were conducted
within the authorized PortSwigger Web Security Academy training
environment.
This repository is maintained for educational purposes, security
research documentation, and the study of defensive techniques. No real
user accounts, production services, or third-party systems are intended
targets.
References
PortSwigger Web Security
Academy
Web LLM Attacks
OWASP Top 10 for LLM
Applications
---
```{=html}
<p align="center">
```
`<strong>`{=html}Learning by testing. Improving by documenting. Building
more secure AI applications.`</strong>`{=html}
```{=html}
</p>
```
