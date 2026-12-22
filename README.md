# Ethical Hacking

Practical web and Android security assessments, sanitised evidence and recommendations for safer application design.

## About Me

I'm [@MollyWasGud](https://github.com/MollyWasGud), a cybersecurity undergraduate. I use authorised labs to practise assessing web and Android applications. I document what I observed, what I still need to verify and how I would check whether a proposed fix works.

## About This Repository

Each write-up follows a feature from its expected behaviour through to the security finding. For example, in Lab 6 I compared two checkout totals for the same registration. The difference showed a pricing problem. Establishing whether a payment went through would have required separate evidence.

## 🗂️ Repository Structure

| Location | Contents |
| --- | --- |
| [Lab Write-ups](Lab-Writeup/) | Markdown reports with evidence, findings and remediation guidance |
| [Lab 6 images](Lab-Writeup/images/Lab-6/) | Eight sanitised screenshots used in the assessment |
| [Lab 7 images](Lab-Writeup/images/Lab-7/) | Nine sanitised screenshots used in the assessment |
| [Lab 8 images](Lab-Writeup/images/Lab-8/) | Redacted NorthBank Android evidence, including SharedPreferences and the admin console |
| [Security policy](SECURITY.md) | Responsible use and guidance for reporting accidental disclosures |

## 🧪 Lab Write-ups

| Lab | Assessment | Focus |
| --- | --- | --- |
| Lab 6 | [Web Penetration Testing (Part 1)](Lab-Writeup/Lab-6-Web-Penetration-Testing-Part-1.md) | Manual assessment of a training portal, evidence interpretation and server-side remediation |
| Lab 7 | [Web Penetration Testing (Part 2)](Lab-Writeup/Lab-7-Web-Penetration-Testing-Part-2.md) | Reflected and stored XSS, directory listing, broken access control, insecure file upload, path traversal and Boolean-based SQL injection |
| Lab 8 | [NorthBank Android Security](Lab-Writeup/Lab-8-Mobile-Hacking.md) | APK inspection, sensitive storage and logs, exported components, API authentication, SQL injection, fee validation and receipt ownership |

The Lab 6 [findings table](Lab-Writeup/Lab-6-Web-Penetration-Testing-Part-1.md#summary-of-findings) links to eight areas of assessment.

- **Data exposure and transaction integrity** — a public HTML comment exposed test account information, and checkout displayed two prices for the same registration.
- **Access and identity** — private records support cross-account ticket access. The dashboard also reported impersonation.
- **Request integrity** — the cross-site request redirected to login. Only the direct submission returned a success message. The cross-site request forgery (CSRF) assessment was inconclusive, and I could not verify a stored password change.
- **Input handling** — the search exposed a SQL syntax error. SQL injection and PHP code injection remain suspected. Unexpected diagnostic output was consistent with OS command injection.

## Technical Skills

| Skill | Practical example |
| --- | --- |
| HTTP response analysis | Compared rendered pages with the HTML delivered to the browser. |
| Access control assessment | Distinguished the signed-in identity from ownership of the requested record. |
| Evidence interpretation | Distinguished an exposed database error from suspected SQL injection and compared cross-site and direct form outcomes. |
| Defensive design | Recommended server-side price calculation, object-level authorisation and parameterised queries. |
| Technical reporting | Prepared permanently redacted images and explained which conclusions depend on private evidence. |

## 🛠️ Tools and Technologies

- **Burp Suite** — Proxy for HTTP review, Repeater and Inspector for response comparisons, and Intruder for reviewing the selected ticket result.
- **Firefox and browser source view** — inspection of rendered forms and client-facing HTML.
- **LDPlayer, JADX and ADB** — Android emulation, APK inspection, local storage and diagnostic log review in Lab 8.
- **sqlmap** — confirmation of the authorised loan-lookup finding in Lab 8.
- **Kali Linux and Windows 11** — environments used during the assessment.

## Related Cybersecurity Projects

| Project | Focus |
| --- | --- |
| [Vulnerability Analysis](https://github.com/MollyWasGud/Vulnerability-Analysis) | Vulnerability assessment methodology, tool notes and practical write-ups on interpreting and validating findings. |
| [WebGuard Audit](https://github.com/MollyWasGud/WebGuard-Audit) | A Python project for assessing web server and TLS configurations against defined policies and reporting remediation recommendations. |

## 🛡️ Security and Ethics

I worked within an authorised training environment. I publish under my GitHub username and omit private laboratory identifiers, participant identifiers and private assessment records. If you notice a possible disclosure, follow the [security policy](SECURITY.md) and keep sensitive details out of public discussions.

## Educational Disclaimer

These observations apply to the training application and the features assessed. They do not establish the security of a production system. Obtain explicit permission and agree on scope before assessing any system.
