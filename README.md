# Ethical Hacking Portfolio

I'm [@MollyWasGud](https://github.com/MollyWasGud), a cybersecurity undergraduate at UniKL MIIT. These reports cover two web application labs and one Android lab. In each report, I explain what I observed, where the evidence falls short and how I would assess a proposed fix.

## 📂 Assessment Portfolio

| Assessment | Scope and focus |
| --- | --- |
| [Lab 06 - Web Penetration Testing (Part 1)](Lab-Writeup/Lab-6-Web-Penetration-Testing-Part-1.md) | Training portal · Checkout pricing, account identity and ticket ownership |
| [Lab 07 - Web Penetration Testing (Part 2)](Lab-Writeup/Lab-7-Web-Penetration-Testing-Part-2.md) | Web application · Access controls, input handling and file uploads |
| [Lab 08 - Mobile Application Penetration Testing (Android)](Lab-Writeup/Lab-8-Mobile-Hacking.md) | NorthBank · Android app storage, diagnostic logs and receipt ownership |

## 🎯 Technical Skills

| Skill | Example from my work |
| --- | --- |
| HTTP analysis | I compared the HTML a server returned with the page the browser displayed. |
| Access control review | I distinguished the identity of the signed-in user from the owner of a ticket or receipt. |
| Android application analysis | I reviewed the packaged app, its local storage and the messages it wrote to diagnostic logs. |
| Security reporting | I mapped findings to CWE categories and explained which conclusions the evidence supported. |

## 🧰 Tools

| Tool | Notes |
| --- | --- |
| [Burp Suite](Tools/BurpSuite.md) | HTTP responses and browser behaviour |
| [JADX](Tools/JADX.md) | Android package structure and decompiled code |
| [Android Debug Bridge (ADB)](Tools/ADB.md) | Android diagnostic logs and event timing |

## 📝 How I Report Findings

In [Lab 06](Lab-Writeup/Lab-6-Web-Penetration-Testing-Part-1.md#summary-of-findings), checkout showed two totals for the same registration. I could document the price difference, but I had no payment record to show which amount, if any, was charged. I recommended calculating the price on the server.

## 🔗 Related Projects

- [WebGuard Audit](https://github.com/MollyWasGud/WebGuard-Audit) · A Python tool for checking web server and TLS configurations against security policies.
- [Vulnerability Analysis](https://github.com/MollyWasGud/Vulnerability-Analysis) · Assessment reports and notes on interpreting results.

## 🛡️ Security and Ethics

I worked in authorised training environments. My conclusions apply only to the applications and features covered in these labs. Please use the [security policy](SECURITY.md) to report a possible disclosure privately.
