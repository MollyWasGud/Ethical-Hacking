# 🧰 Burp Suite (HTTP Analysis)

Burp Suite records HTTP traffic between a browser and a web application. My notes focus on how to describe what a response shows.

## 📌 When I use it

When I need to distinguish the content a server returned from what appeared on screen.

## 📝 Lab note

In [Lab 06](../Lab-Writeup/Lab-6-Web-Penetration-Testing-Part-1.md), the checkout page displayed different totals for the same registration. The screenshots documented a pricing discrepancy. A payment record would be needed to establish the amount charged.

## 🔎 Reading the evidence

| Evidence | What it tells me |
| --- | --- |
| HTTP response | What the server sent to the browser |
| Rendered page | What the user saw after the browser processed the response |
| Payment record | Whether a charge was recorded and for how much |

[Back to portfolio](../README.md) · [All tool notes](README.md)
