---
title: "Resolve Company Portal device registration errors on Macs"
description: Fix Company Portal device registration errors on Macs managed by Jamf Pro. Learn how to resolve Account not onboarded
  and Device is already enrolled issues.
ms.date: '2026-12-01T00:00:00Z'
ms.reviewer: beflamm
author: iceorbital
cmProducts:
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/a72e95ff-4b4f-4cc1-90c6-7dcba67ff05f
moniker_range_name: ''
ms.author: acabello
ms.service: microsoft-intune
ms.subservice: end-user
ms.topic: end-user-help
spProducts:
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/24dc3ccd-591a-4415-a1fe-8759afafcb12
---

# Resolve Company Portal device registration errors on Macs

**Applies to macOS**

This article is for employees and students setting up a Mac for work or school access using Intune Company Portal. It describes how to resolve device registration issues on Macs managed by Jamf Pro. The Intune Company Portal app flags Jamf Pro-managed devices for the following device registration issues:

- Account not onboarded.
- Device is already enrolled.

## Account not onboarded

For a device to successfully enroll and register for work, use Jamf Self Service to open the Intune Company Portal. If you open the Company Portal app any other way, the device enrolls and registers without its connection to Jamf, which results in the *Account not onboarded* message.

To resolve this issue, exit Company Portal. Then open the Jamf Self Service app and select the Company Portal app that's available there to begin device registration.

## Device is already enrolled

The following actions can result in multiple instances of your device showing up in the Intune Company Portal and failed enrollment:

- The device you're using was previously enrolled, and it unenrolled from the Jamf service correctly but didn't successfully unenroll from the Microsoft Intune service.
- Several attempts to register the device were made.

Contact your support person for help with unenrolling your device, or see [Troubleshoot Jamf Pro integration- The device was previously enrolled in Intune](https://learn.microsoft.com/en-us/troubleshoot/mem/intune/device-protection/troubleshoot-jamf#cause-6---the-device-was-previously-enrolled-in-intune) for steps to properly unenroll the device. Sign in to the Intune Company Portal app or [Company Portal website](https://go.microsoft.com/fwlink/?linkid=2010980) and go to **Help &amp; support** for your organization's support information.
