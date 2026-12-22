# 🧰 JADX (Android Package Analysis)

JADX presents Android application code in a readable form. It also displays packaged resources such as the app manifest.

## 📌 When I use it

When I need to explain how an Android app is organised and distinguish information in the package from behaviour observed while the app runs.

## 📝 Lab note

In [Lab 08](../Lab-Writeup/Lab-8-Mobile-Hacking.md), NorthBank was the Android application in scope. I kept observations about the APK separate from observations about data stored on the emulator.

## 🔎 Reading the evidence

| Evidence | What it tells me |
| --- | --- |
| Android manifest | Which components the package declares |
| Decompiled code | How JADX reconstructs the app's logic |
| Runtime observation | What happened during a particular run |

Decompiled code can differ from the original source. A code path appearing in the package does not establish that it ran during the lab.

[Back to portfolio](../README.md) · [All tool notes](README.md)
