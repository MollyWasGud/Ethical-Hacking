# Lab 7 — Web Penetration Testing (Part 2)

## Overview

An upload form rejected one submission and accepted another. What could I conclude from the two messages? They showed how the application responded. Establishing whether the server ran the accepted file required a separate observation.

In Part 1, I made a similar distinction between a changed checkout total and a completed payment. In this authorised undergraduate lab, I applied that distinction to seven web application findings. I focused on what each observation could establish and where the application should enforce the relevant security rule.

## Table of Contents

- [Assessment Objectives](#assessment-objectives)
- [Authorised Scope and Environment](#authorised-scope-and-environment)
- [Tools and Technologies](#tools-and-technologies)
- [Assessment Methodology](#assessment-methodology)
- [Summary of Findings](#summary-of-findings)
- [Detailed Findings](#detailed-findings)
- [Security Recommendations](#security-recommendations)
- [Assessment Limitations](#assessment-limitations)
- [Skills Demonstrated](#skills-demonstrated)
- [Key Learning Outcomes](#key-learning-outcomes)
- [Conclusion](#conclusion)
- [References](#references)
- [Ethical Disclaimer](#ethical-disclaimer)

## Assessment Objectives

- Compare expected behaviour with recorded browser and HTTP responses.
- Identify where an application must enforce permissions, handle untrusted content or confine access to files.
- Recommend controls and explain what evidence would be needed to confirm a fix.

## Authorised Scope and Environment

I assessed the designated training application in a controlled university lab. The exercise covered selected features of a learning platform. Other services and users’ accounts were outside the agreed scope. I have omitted deployment details, private records and challenge solutions.

## Tools and Technologies

| Tool | Role in the assessment |
|---|---|
| Kali Linux | Virtual workstation for the authorised exercise |
| Web browser | Comparison of visible application states and browser behaviour |
| Burp Suite Community Edition | Review of HTTP history, response content and submission metadata |
| Gobuster | Supporting assessment of resource exposure during the access-control exercise |
| SQLMap | Automated corroboration of a manually observed difference in lookup responses |

## Assessment Methodology

I recorded the expected behaviour of each feature and compared it with the outcome under assessment. Where an HTTP exchange was available, I considered what the server returned separately from what the browser displayed. For access control, the relevant question was whether the user had permission to see the resource.

The private evidence register links each observation to its original capture. SHA-256 comparisons checked that the preserved files remained unchanged. These checks cannot establish who created earlier shared content or whether separate screenshots came from one uninterrupted session. I have attributed conclusions that depend on technical review of restricted evidence.

## Summary of Findings

The technical reviewer accepted all seven findings. I completed seven associated laboratory challenges. The challenge count records progress through the exercise and does not measure severity.

| Finding | Classification | Supported conclusion and boundary |
|---|---|---|
| [1. Reflected Cross-Site Scripting](#finding-1--reflected-cross-site-scripting) | CWE-79 | Browser execution during search. The template implementation remains unknown. |
| [2. Directory Listing](#finding-2--directory-listing) | CWE-548 | A directory exposed entries and metadata. Access to every file was not established. |
| [3. Broken Access Control](#finding-3--broken-access-control) | CWE-284 | A restricted interface disclosed information. The precise permission failure remains unknown. |
| [4. Stored Cross-Site Scripting](#finding-4--stored-cross-site-scripting) | CWE-79 | Forum execution and earlier content support the finding. Execution for another reader was not established. |
| [5. Insecure File Upload](#finding-5--insecure-file-upload) | CWE-434 | The service accepted a prohibited file. Separate evidence supported execution. |
| [6. Path Traversal](#finding-6--path-traversal) | CWE-22 | The service returned content outside its intended collection. The extent of access remains unknown. |
| [7. Boolean-Based SQL Injection](#finding-7--boolean-based-sql-injection) | CWE-89 | Controlled responses and automated confirmation supported injection. The backend query remains unknown. |

## Detailed Findings

### Finding 1 — Reflected Cross-Site Scripting

**Overview.** A search page should display a search term as text. Reflected cross-site scripting (CWE-79) occurs when a response incorporates input that the browser interprets as active content.

**Approach and evidence.** I compared the ordinary results view with a browser dialog during the search assessment. I observed JavaScript execution in my browser. In my assessment notes, I reported that the proxy view showed the submitted text in the HTTP response without the encoding expected in that HTML context.

![Search field and Search button below a results heading](images/Lab-7/01-Search-Baseline.png)

*Search interface with the query omitted.*

![Browser dialog with a harmless confirmation message and an OK button](images/Lab-7/01-Search-Dialog.png)

*Browser dialog observed during the search assessment.*

**Inferred cause.** The response and browser behaviour support insufficient encoding where the application inserted the term into the page. A successful HTTP status by itself says nothing about whether the browser can render the content safely.

**Impact.** The demonstrated effect was execution in the current page. In another session, unsafe content could change what a reader sees or expose data available to page scripts.

**Remediation.** Use template auto-escaping and text-only browser APIs for plain results. For HTML text in PHP, use the appropriate character encoding and escaping function. Other contexts, including URLs, need their own handling. A restrictive Content Security Policy can limit the consequences of a rendering mistake.

**Evidence limit.** I could not tie the dialog and proxy capture to one continuous exchange. Neither the exact template nor compromise of another user was verified.

### Finding 2 — Directory Listing

**Overview.** A web server can expose a catalogue of files when a directory should only serve individual public assets (CWE-548).

**Approach and evidence.** I compared ordinary access to a public image with the directory view. The latter displayed multiple entries together with modification times and file sizes.

![Index with five masked rows beneath name, modification, size and description headings](images/Lab-7/02-Directory-Index.png)

*Directory catalogue with entry names and metadata values withheld.*

**Inferred cause.** Automatic directory indexing is the likely explanation. Leaving a file out of the site's navigation offers little protection if the server generates its own catalogue.

**Impact.** The listing disclosed names and metadata. In a different directory, those details could reveal that private documents exist or when they changed.

**Remediation.** Disable automatic indexing where it serves no purpose. On Apache, check the effective directory configuration, including inherited settings. Keep private material outside public storage and check permission whenever the application delivers a protected file.

**Evidence limit.** The listing did not establish that every file was readable. The server configuration, exact response status and access without authentication remain unverified.

### Finding 3 — Broken Access Control

**Overview.** Authentication establishes identity. Authorisation determines which resources that identity may use. The observed failure supports improper access control (CWE-284).

**Approach and evidence.** I compared the ordinary role shown on the dashboard with the stated audience of a restricted administrative panel. The ordinary navigation had no administrative option. The technical reviewer confirmed access to the restricted view and disclosure of academic information.

![Role label identifying a student](images/Lab-7/03-Role-Context.png)

*Ordinary dashboard role label.*

![Restriction notice for teaching and administrative staff](images/Lab-7/03-Restricted-View.png)

*Stated audience for the restricted panel. The two labels do not establish session continuity.*

**Inferred cause.** The application failed to enforce the intended permission boundary. A missing check (CWE-862) is one possibility. An existing check could also have made the wrong decision.

**Impact.** The observed loss was confidentiality. Similar failures on write operations could affect record integrity, but I did not establish permission to make administrative changes.

**Remediation.** Check session validity and evaluate role, action and resource permissions on the server before returning data. Deny access by default. Treat menu visibility as a usability decision.

**Evidence limit.** The panel described an authentication failure. The captures do not establish the exact session state or prove anonymous access. This distinction matters when choosing between correcting session handling and correcting permission checks.

### Finding 4 — Stored Cross-Site Scripting

**Overview.** Stored cross-site scripting (CWE-79) can affect a reader when an application renders previously retained content. A discussion feature must handle old entries as carefully as new submissions.

**Approach and evidence.** I reviewed a forum response and recorded a test comment. The reviewed material suggested that the application removed some markup. I observed a browser dialog in the discussion view, but I did not inspect the backend filtering code. Earlier alerts and historical discussion entries supported the reviewer's stored-XSS assessment. The reviewer also confirmed disclosure of a cookie value in the observed browser.

**Inferred cause.** The observed browser behaviour is consistent with incomplete filtering or insufficient output encoding. The exact backend filtering implementation was not independently verified. A filter that recognises certain text patterns cannot account for every place a value can appear in a document. The reported absence of HttpOnly on a sensitive cookie was a separate weakness (CWE-1004).

**Impact.** Execution and cookie exposure occurred in the observed browser. Other readers could be affected if the same content were delivered to them. No session hijacking was performed.

**Remediation.** Encode plain comments for the output context. If rich text is essential, use a maintained sanitiser with an allowlist of permitted elements, attributes and URL schemes. Protect sensitive cookies with HttpOnly, enforce Secure over HTTPS and select SameSite settings appropriate to the sign-in flow. Cookie settings cannot correct unsafe rendering.

**Evidence limit.** The history appeared in a submission response. It was not an independent retrieval of my new comment. I could not establish ownership of earlier entries, which entry triggered the dialog, the storage mechanism or execution in another user's browser.

### Finding 5 — Insecure File Upload

**Overview.** An assignment service that accepts documents must check what it receives and control what can happen to a stored file. Acceptance of a dangerous file type falls under CWE-434.

**Approach and evidence.** I compared the rejection notice, the media type declared in a submission request and the later acknowledgement. The application accepted a prohibited file. From separate restricted evidence, the reviewer confirmed that the file ran under a web service identity.

![Red notice stating that the file was rejected](images/Lab-7/05-Submission-Rejected.png)

*Rejection notice in the submission form.*

![Green notice acknowledging a successful upload](images/Lab-7/05-Submission-Accepted.png)

*Submission acknowledged. This message confirms acceptance only.*

**Inferred cause.** The admission check failed to keep the prohibited file out. The storage environment also allowed execution. The client-supplied declaration cannot reveal exactly which checks the server applied.

**Impact.** Execution under the service identity was demonstrated. Wider access or modification would depend on the rights assigned to that identity. Elevated privileges were not established.

**Remediation.** Check allowed formats against independently detected content and document structure. Apply size limits and generate storage names on the server. Isolate uploads from executable locations and mediate downloads through access checks. A file admitted by mistake should remain inert.

**Evidence limit.** The acknowledgement establishes acceptance only. An earlier HTTP error did not establish that a file was absent. The server configuration and mapping between web requests and storage locations were not independently verified.

### Finding 6 — Path Traversal

**Overview.** A download feature should deliver only resources within its approved collection. Path traversal (CWE-22) breaks that confinement.

**Approach and evidence.** I recorded how the application presented ordinary course downloads. The reviewer confirmed from restricted evidence that the feature also returned system file content outside the intended collection. A generic display notice would show only that a viewer opened, so the private output is omitted.

**Inferred cause.** The application appears to have selected a resource without adequately confining its resolved location. The underlying file-handling code was unavailable.

**Impact.** The response exposed confidential content. Other readable resources could be at risk within the service's permissions. The evidence does not establish unrestricted reading, modification or code execution.

**Remediation.** Map approved resource IDs to fixed server-side files and verify the user's entitlement. Where paths are unavoidable, resolve the base and destination to canonical locations, account for symbolic links and check containment by path component. A neighbouring directory can share a text prefix. Reject unresolved locations and give the service only the file permissions it needs.

**Evidence limit.** I could not determine the complete file permission model. The finding concerns the observed disclosure.

### Finding 7 — Boolean-Based SQL Injection

**Overview.** Boolean-based SQL injection (CWE-89) can reveal information through differences in an application's ordinary responses, even when the interface shows no database error.

**Approach and evidence.** I compared a normal receipt lookup with an unexpected negative result. That result alone might have reflected invalid input. A controlled comparison produced a match under one logical condition and no match under the other. A fresh SQLMap assessment corroborated the manual observation. Later review reused saved tool results and did not constitute another independent detection.

![Positive status indicating a record was found](images/Lab-7/07-Lookup-Match.png)

*Lookup response indicating a match.*

![Negative status indicating no record was found](images/Lab-7/07-Lookup-No-Match.png)

*Lookup response indicating no match.*

**Inferred cause.** The application appears to have allowed input to influence query logic. A record can remain eligible under one condition and be excluded under another. The displayed outcome can therefore reveal a difference even when errors are hidden.

**Impact.** The reviewer confirmed limited disclosure of database metadata and challenge information. A service with broader permissions could expose additional information. The assessment did not establish access to unrelated records or the ability to alter data.

**Remediation.** Define the query structure in advance and bind input as data through parameterised queries. Validate expected formats and lengths, check access to each requested resource and limit the database account to necessary operations. Generic error messages reduce diagnostic leakage but do not enforce query separation.

**Evidence limit.** The response pair illustrates the observed difference. It cannot establish the exact backend query or independently prove the extent of disclosure.

## Security Recommendations

I would organise remediation around three decisions that recur across features.

| Decision | Control to apply consistently | Expected result of a future authorised review |
|---|---|---|
| Who may receive this information? | Centralise permission checks before retrieving a record or delivering a file. | A valid session with insufficient rights receives no protected content. |
| How will another component interpret this value? | Encode output for the browser, bind query parameters and validate document structure. | Search text remains text, query structure stays fixed and unsupported files are rejected. |
| What can the service do if a check fails? | Separate storage from execution and minimise file and database privileges. | An unexpected file remains inert and the service cannot read unrelated resources. |

## Assessment Limitations

The results apply to the assessed features and recorded sessions. I did not inspect the backend source or independently verify the full server configuration. Capture names and timestamps cannot establish an uninterrupted sequence across separate sessions.

Operational follow-up remains subject to the laboratory owner's authorisation. The assessment does not establish that the recommended controls have been deployed or independently retested.

## Skills Demonstrated

- **HTTP analysis.** I distinguished a client declaration, a server acknowledgement and a later execution result.
- **Access-control assessment.** I separated the ordinary role, the restricted resource and the evidence needed to establish session state.
- **Validation and reporting.** I distinguished manual observations from automated corroboration and recorded which conclusions relied on restricted evidence.
- **Evidence handling.** I documented limitations alongside findings so that a reader can assess the claims without access to personal records or challenge answers.

## Key Learning Outcomes

The upload and download findings changed how I think about file security. An upload policy controls what enters storage. A download policy controls what leaves it. Neither decision alone determines whether stored content can run. I would review those three controls separately in a future authorised assessment.

The discussion finding also showed me why timing matters. Seeing older content in a response supports a different claim from independently observing a new entry on a later visit.

## Conclusion

The seven findings covered how the application rendered input, enforced permissions and handled stored information. The clearest lesson from the submission form was that a success message answers only one question. The separate execution record was what justified recommending changes to storage isolation as well as validation.

## References

- [MITRE — CWE-79 — Improper Neutralization of Input During Web Page Generation](https://cwe.mitre.org/data/definitions/79.html)
- [OWASP — Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- [PHP Manual — htmlspecialchars](https://www.php.net/manual/en/function.htmlspecialchars.php)
- [MITRE — CWE-548 — Exposure of Information Through Directory Listing](https://cwe.mitre.org/data/definitions/548.html)
- [Apache Software Foundation — Apache HTTP Server 2.4, Core Features — Options](https://httpd.apache.org/docs/2.4/mod/core.html#options)
- [MITRE — CWE-284 — Improper Access Control](https://cwe.mitre.org/data/definitions/284.html)
- [MITRE — CWE-862 — Missing Authorization](https://cwe.mitre.org/data/definitions/862.html)
- [MITRE — CWE-1004 — Sensitive Cookie Without HttpOnly Flag](https://cwe.mitre.org/data/definitions/1004.html)
- [MDN Web Docs — Set-Cookie header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie)
- [MITRE — CWE-434 — Unrestricted Upload of File with Dangerous Type](https://cwe.mitre.org/data/definitions/434.html)
- [OWASP — File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
- [MITRE — CWE-22 — Improper Limitation of a Pathname to a Restricted Directory](https://cwe.mitre.org/data/definitions/22.html)
- [MITRE — CWE-89 — Improper Neutralization of Special Elements used in an SQL Command](https://cwe.mitre.org/data/definitions/89.html)
- [OWASP — SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)

## Ethical Disclaimer

I carried out this exercise within an authorised undergraduate training environment. The findings apply only to that exercise. This account grants no permission to test any service. Obtain explicit authorisation from the system owner before any assessment and report sensitive observations privately through the agreed channel.
