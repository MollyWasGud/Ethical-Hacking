# 🧰 Android Debug Bridge (Log Analysis)

Android Debug Bridge (ADB) connects a computer to an Android device or emulator. These notes cover diagnostic messages from an authorised lab emulator.

## 📌 When I use it

When I need to relate a message in an Android log to an event visible in the app.

## 📝 Lab note

In [Lab 08](../Lab-Writeup/Lab-8-Mobile-Hacking.md), diagnostic logs and local storage were separate sources of evidence. A value appearing in a log tells me that the app recorded it there. That observation alone cannot tell me how long the app retained it.

## 🔎 Reading the evidence

| Detail | Why it matters |
| --- | --- |
| Timestamp | Places the message in the sequence of events |
| Source | Helps distinguish app messages from emulator activity |
| Message | Supports a specific observation about what the app logged |

For public notes, I describe the type of data involved and omit private values.

[Back to portfolio](../README.md) · [All tool notes](README.md)
