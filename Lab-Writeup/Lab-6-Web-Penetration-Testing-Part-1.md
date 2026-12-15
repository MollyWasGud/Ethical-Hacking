# Lab 6 — Web Penetration Testing (Part 1)

## Overview

A race registration portal displayed RM30.00 for one entry and later displayed RM1.00 for the same category and quantity. What could I conclude from that difference? The checkout calculation had changed. Whether the application saved the order or collected a payment was a separate question.

I assessed eight areas of the portal during this undergraduate lab. For each one, I recorded what the application returned, considered possible causes and identified server-side controls worth checking.

## Table of Contents

- [Assessment Objectives](#assessment-objectives)
- [Authorised Scope and Environment](#authorised-scope-and-environment)
- [Tools and Technologies](#tools-and-technologies)
- [Assessment Methodology](#assessment-methodology)
- [Summary of Findings](#summary-of-findings)
- [Detailed Findings](#detailed-findings)
  - [1. Sensitive Information Disclosure](#1-sensitive-information-disclosure)
  - [2. Improper Input Validation and Price Tampering](#2-improper-input-validation-and-price-tampering)
  - [3. Insecure Direct Object References](#3-insecure-direct-object-references)
  - [4. Broken Authentication](#4-broken-authentication)
  - [5. SQL Syntax Error Disclosure and Potential SQL Injection](#5-sql-syntax-error-disclosure-and-potential-sql-injection)
  - [6. Cross-Site Request Forgery Assessment — Inconclusive](#6-cross-site-request-forgery-assessment--inconclusive)
  - [7. Potential PHP Code Injection](#7-potential-php-code-injection)
  - [8. Evidence Consistent with OS Command Injection](#8-evidence-consistent-with-os-command-injection)
- [Security Recommendations](#security-recommendations)
- [Assessment Limitations](#assessment-limitations)
- [Skills Demonstrated](#skills-demonstrated)
- [Key Learning Outcomes](#key-learning-outcomes)
- [Conclusion](#conclusion)
- [References](#references)
- [Ethical Disclaimer](#ethical-disclaimer)

## Assessment Objectives

- Determine which information the portal exposed before sign-in.
- Assess how the portal established identity, restricted access to individual records and calculated registration fees.
- Examine how search, scripting and diagnostic features handled user input.
- Distinguish application messages from independently verified changes to stored data.

## Authorised Scope and Environment

I assessed a designated training application using authorised laboratory accounts. The exercise covered the registration workflow, e-tickets, account settings and diagnostic features. I began the page-source review in Firefox on Kali Linux and continued the assessment in a Windows 11 environment. My evidence came from the browser and intercepted application traffic. I had no access to backend source code or database records.

## Tools and Technologies

| Tool | How I used it |
| --- | --- |
| Firefox and browser source view | Compared rendered pages with the HTML delivered to the browser. |
| Burp Suite Proxy | Reviewed HTTP exchanges and the values submitted during checkout. |
| Burp Suite Repeater and Inspector | Compared rendered responses and examined how the application represented identity. |
| Burp Suite Intruder | Reviewed the selected e-ticket response against the authorised baseline. |

## Assessment Methodology

Where possible, I recorded an ordinary transaction first and compared it with the outcome of the authorised exercise. I kept the category and quantity constant when comparing prices. For access control, I recorded the signed-in account context separately from the record returned by the application.

I also checked the order of captures. Two dashboard baselines came after the impersonation result. For the password-change exercise, I separated two requests that reached different outcomes. These details affected what I could reasonably report.

## Summary of Findings

The table separates observed behaviour from possible causes. The CWE links lead to MITRE’s definitions. A suspected classification indicates that the evidence does not establish the underlying weakness.

| Assessment area | Main observation | CWE and evidence status |
| --- | --- | --- |
| [1. Sensitive information disclosure](#1-sensitive-information-disclosure) | Sensitive information in a public HTML comment | [CWE-615](https://cwe.mitre.org/data/definitions/615.html) |
| [2. Price tampering](#2-improper-input-validation-and-price-tampering) | Inconsistent checkout totals | Likely mechanism [CWE-472](https://cwe.mitre.org/data/definitions/472.html) |
| [3. Direct object references](#3-insecure-direct-object-references) | Another account's e-ticket returned | [CWE-639](https://cwe.mitre.org/data/definitions/639.html) |
| [4. Broken authentication](#4-broken-authentication) | Dashboard identity changed | Likely mechanism [CWE-565](https://cwe.mitre.org/data/definitions/565.html) |
| [5. SQL Syntax Error Disclosure and Potential SQL Injection](#5-sql-syntax-error-disclosure-and-potential-sql-injection) | Search exposed a database syntax error | Observed [CWE-209](https://cwe.mitre.org/data/definitions/209.html), suspected [CWE-89](https://cwe.mitre.org/data/definitions/89.html) |
| [6. Cross-Site Request Forgery Assessment — Inconclusive](#6-cross-site-request-forgery-assessment--inconclusive) | Cross-site attempt redirected to login | [CWE-352](https://cwe.mitre.org/data/definitions/352.html) under assessment, unconfirmed |
| [7. Potential PHP Code Injection](#7-potential-php-code-injection) | Editor displayed the expected test output | Suspected [CWE-94](https://cwe.mitre.org/data/definitions/94.html) |
| [8. Evidence Consistent with OS Command Injection](#8-evidence-consistent-with-os-command-injection) | Diagnostic output included a directory listing | Consistent with [CWE-78](https://cwe.mitre.org/data/definitions/78.html) |

## Detailed Findings

### 1. Sensitive Information Disclosure

**Observation.** I compared the sign-in page with its HTML source and later reviewed the response in Burp Suite. A comment near the footer contained sensitive test account information. Anyone who could retrieve the page could read the comment before signing in.

**Likely cause and impact.** Development material appears to have remained in the deployed page. Browsers hide comments in the rendered view but still receive their contents. Valid account details could allow unauthorised access within that account's permissions.

**Remediation.** Remove sensitive comments, rotate exposed secrets and check the final HTML delivered by the application as part of release testing.

**Evidence limit.** A later signed-in dashboard did not establish which password was used. The original sign-in exchange and its status were unavailable. I did not test for an exposed environment file.

### 2. Improper Input Validation and Price Tampering

**Observation.** The registration form submitted both quantities and prices. I inspected the original intercepted request and dropped it without forwarding it. A separate baseline checkout established the ordinary fee. I then compared the two checkout summaries.

![One race entry with a total of RM30.00](images/Lab-6/02-Checkout-Baseline.png)

*Figure 1. The baseline checkout shows one 5KM Fun Run entry totalling RM30.00.*

![The same race category and quantity with a total of RM1.00](images/Lab-6/02-Modified-Checkout.png)

*Figure 2. The second checkout displays RM1.00 for the same entry, a reduction of RM29.00.*

**Likely cause and impact.** The result suggests the application relied on a submitted price without reconciling it against the official fee. A payment service using that total could undercharge a participant.

**Remediation.** Validate the category and quantity, retrieve the current fee from the server-side catalogue and calculate the total again at confirmation. Reconcile the settled amount and currency before issuing a paid registration.

**Evidence limit.** A subsequent receipt showed a file-write permission warning. I could not verify order persistence or payment settlement. The captures establish the displayed amounts, without independently documenting the modified request or its HTTP status.

### 3. Insecure Direct Object References

**Observation.** I compared my test account’s e-ticket with a successful HTTP response containing another account’s ticket. My private assessment notes and evidence index support the attribution of the request to my test session and identify the owner of each record.

![Ticket category 10KM Challenge and registration status Approved](images/Lab-6/03-Own-Record.png)

*Figure 3. The baseline record shows an approved 10KM Challenge registration.*

![VIP E-Ticket with registration status In Review](images/Lab-6/03-Cross-Account-Record.png)

*Figure 4. The second record shows a different ticket category and registration status.*

**Likely cause and impact.** The application appeared to retrieve a record by its identifier without adequately checking the user's right to read it. This could expose another participant's registration details.

**Remediation.** Restrict each lookup to records the authenticated user owns or has explicit permission to view. Deny access by default and return only the fields required for that view.

**Evidence limit.** The public screenshots show different records. They do not independently establish ownership or session continuity. I could not inspect backend permissions. A separate signed-out capture showed a login page without establishing the redirect or its status.

### 4. Broken Authentication

**Observation.** I reviewed a rendered response that displayed a different account's dashboard and explicitly reported impersonation. I captured the original account's dashboard and the corresponding identity information later for comparison.

![Application message confirming impersonation with technical details removed](images/Lab-6/04-Identity-Change.png)

*Figure 5. The application reported impersonation of another user. The message does not establish that user's permissions.*

**Likely cause and impact.** The behaviour suggests that the application accepted identity information supplied by the browser without adequately verifying its integrity. Other features relying on the same identity could disclose records or attribute actions to the wrong person.

**Remediation.** Bind identity to a verified server-side session, renew the session after authentication or privilege changes and invalidate it on logout. Check authorisation separately for each protected action.

**Evidence limit.** I demonstrated dashboard impersonation. The backend authentication logic, HTTP status and broader privileges remain unverified. Earlier session and logout captures were unavailable for review.

### 5. SQL Syntax Error Disclosure and Potential SQL Injection

**Observation.** An ordinary registration search produced a matching entry. During the input-handling exercise, the results page instead displayed a database syntax error.

![Search error identifying a SQL syntax problem with diagnostic details removed](images/Lab-6/05-Database-Error.png)

*Figure 6. The application exposed a SQL syntax error in the search interface.*

**Possible cause and impact.** The error disclosed database diagnostics (CWE-209). The response suggests that search input may have affected query syntax, so SQL injection (CWE-89) remains a suspected cause. If input can change query logic, records may be exposed or altered within the application’s database permissions.

**Remediation.** Use prepared statements with bound parameters so the database handles search values as data within a fixed query. Restrict database permissions, log diagnostic details privately and return a generic message to the user.

**Evidence limit.** I observed the error in the browser. I could not confirm query manipulation, the exact query, backend implementation, HTTP status, data extraction or modification.

### 6. Cross-Site Request Forgery Assessment — Inconclusive

**Observation.** Cross-site request forgery (CSRF) concerns whether another site can cause a browser to perform an authenticated action without the user's intent. My earlier cross-site request received an HTTP 302 redirect to login. A later submission through the application's own form returned a success message.

![Empty current password, new password and confirmation fields](images/Lab-6/06-Password-Form.png)

*Figure 7. The password-change interface shows three empty fields and an update button. This image documents the interface only.*

**Possible cause and impact.** I assessed whether a forged request could change a password and lock the account owner out. The two responses leave CWE-352 unconfirmed. They do not establish whether the server checked for CSRF.

**Remediation.** Validate a session-bound anti-CSRF value and check the request origin. Verify the current password on the server before accepting a replacement. Apply SameSite restrictions as an additional safeguard against cross-site requests carrying an authenticated session.

**Evidence limit.** The reason the earlier request reached login remains unknown. Successful cross-site exploitation and a stored password change remain unverified.

### 7. Potential PHP Code Injection

**Observation.** I compared the application's script editor with its execution panel. A harmless test produced the expected text. The editor also displayed a completion message during the exercise.

![Execution panel displaying Code Injection Test](images/Lab-6/07-Execution-Output.png)

*Figure 8. The output panel displays the harmless test message “Code Injection Test”.*

**Possible cause and impact.** The output is consistent with the editor interpreting PHP instructions. A script editor may intentionally run submitted code. I classified code injection (CWE-94) as suspected because I could not establish whether the test exceeded the editor’s intended execution boundary. Unauthorised execution could expose or change application data within the runtime’s permissions.

**Remediation.** Remove the live editor from user-facing workflows. Provide predefined operations with typed inputs and enforce permissions for each operation.

**Evidence limit.** The harmless output alone does not demonstrate unauthorised code execution. The intended execution boundary, exact submitted request, HTTP status, backend implementation and wider privileges remain unverified. The editor could redisplay its prefilled content after execution.

### 8. Evidence Consistent with OS Command Injection

**Observation.** I compared the normal output of a connectivity diagnostic with a later result. The first response contained connectivity statistics. The second also contained a directory listing, which the diagnostic had no apparent reason to return.

**Likely cause and impact.** The unexpected directory listing disclosed filesystem information and was consistent with OS command injection (CWE-78). The diagnostic may have passed user input to an operating-system command. This differs from PHP code injection, where the application runtime interprets instructions. Further impact would depend on the process’s permissions.

**Remediation.** Use a networking library that avoids invoking a shell. If an external utility is essential, fix the executable and permitted options, validate destinations strictly and pass each argument separately. Run the diagnostic with minimal privileges.

**Evidence limit.** The browser output did not establish the shell invocation, exact backend implementation, HTTP status, server privileges or broader system compromise.

## Security Recommendations

I would prioritise the following checks when reviewing a revised application.

| Control | Evidence I would seek during an authorised retest |
| --- | --- |
| Identity and access | Each account can access only its permitted records, including after a session change. |
| Transaction integrity | The catalogue, checkout, saved order and payment confirmation agree on the amount. |
| Input handling | Unexpected input produces a controlled response without exposing diagnostic information or triggering unintended execution. |
| Account changes | Unauthorised requests leave stored account details unchanged, with the outcome confirmed independently. |

## Assessment Limitations

I assessed selected features through the browser and intercepted traffic. I could not inspect backend code or stored records. Some conclusions rely on private notes and the evidence index because I removed sensitive details from the public images or summarised them in writing. The recommendations describe proposed controls and retest criteria. I did not verify a corrected deployment.

## Skills Demonstrated

- Compared HTML source, rendered pages and HTTP responses to identify where information became visible.
- Distinguished identity verification from permission checks on individual records.
- Classified observations by evidence strength and prepared sanitised screenshots.

## Key Learning Outcomes

For future access-control reviews, I would record the active account and resource owner together. One user can legitimately hold several tickets, so a second record alone proves little.

For sensitive account changes, I would plan an independent check of the stored state before the assessment begins.

## Conclusion

The clearest results were the RM29.00 checkout discrepancy and the change in dashboard identity. I would prioritise server-side pricing and account access checks in a retest. The CSRF assessment remains inconclusive.

## References

The observations come from my private laboratory record. The following public references informed the classifications and defensive recommendations.

- [MITRE — Common Weakness Enumeration](https://cwe.mitre.org/). Individual weakness definitions are linked in the [summary table](#summary-of-findings).
- [OWASP — Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [OWASP — Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)

## Ethical Disclaimer

I carried out this work within an authorised educational environment. The observations apply to the training application assessed. Obtain explicit permission and agree on scope before assessing any other system.
