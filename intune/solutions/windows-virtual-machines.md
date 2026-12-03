---
title: "Using Windows virtual machines with Intune"
description: This article describes the general guidelines for using Windows virtual machines with Microsoft Intune.
ms.date: '2026-11-19T00:00:00Z'
ms.topic: article
ms.reviewer: priyar
ms.collection: M365-identity-device-management
author: iceorbital
cmProducts:
- https://authoring-docs-microsoft.poolparty.biz/devrel/2ed91286-6cf7-4b83-810d-75d0ee3b09dd
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/a72e95ff-4b4f-4cc1-90c6-7dcba67ff05f
moniker_range_name: ''
ms.author: acabello
ms.service: microsoft-intune
spProducts:
- https://authoring-docs-microsoft.poolparty.biz/devrel/6735bd7e-4f7b-457d-b58c-29e6f0198677
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/24dc3ccd-591a-4415-a1fe-8759afafcb12
---

# Using Windows virtual machines with Intune

Intune supports managing virtual machines (VMs) that run Windows Enterprise with certain limitations. Intune management doesn't depend on or interfere with Azure Virtual Desktop management of the same virtual machine.

## Enrollment

- Don't use Intune to manage on-demand, session-host virtual machines, also known as *non-persistent virtual desktop infrastructure* (VDI). You must enroll each VM when you create it. Also, regularly deleting VMs creates orphaned device records in Intune until you [clean up](../governance/configure-cleanup-rules.md) them.
- Windows Autopilot self-deploying and pre-provisioning deployment types aren't supported because they require a physical Trusted Platform Module (TPM).
- Out of Box Experience (OOBE) enrollment isn't supported on non-persistent VMs that you can only access by using RDP, such as VMs that are hosted on Azure. This restriction means:

  - Windows Autopilot and Commercial OOBE aren't supported.
  - Enrollment Status Page isn't supported.

## Configuration

Intune doesn't support any configuration that uses a Trusted Platform Module or hardware management, including:

- [BitLocker settings](../device-configuration/overview.md#endpoint-protection)
- [Device Firmware Configuration Interface settings](../device-configuration/overview.md#bios-configuration-and-dfci)

## Reporting

Intune automatically detects virtual machines and reports them as *Virtual Machine* in the **Devices** &gt; **All devices** &gt; choose a device &gt; **Overview** &gt; **Model** field.

Deallocated virtual machines can contribute to noncompliant device reports because they're unable to [check in with the Intune service](../device-configuration/troubleshoot-device-profiles.md#policy-refresh-intervals).

## Retirement

If you only have RDP access, don't use the [Wipe action](../device-management/actions/wipe.md). The Wipe action deletes the virtual machine's RDP settings and prevents you from ever connecting again.

## Limitations

Intune doesn't support using a cloned image of a computer that is already enrolled. This limitation applies to both physical and virtual devices, such as Azure Virtual Desktop (AVD). When you replicate device enrollment or identity tokens between devices, Intune device enrollment or synchronization fails.

- For more information, see [Mobile device enrollment - Windows Client Management](https://learn.microsoft.com/en-us/windows/client-management/mobile-device-enrollment) and [Certificate authentication device enrollment - Windows Client Management](https://learn.microsoft.com/en-us/windows/client-management/certificate-authentication-device-enrollment).
- For information about disabling token roaming in AVD, see [Using Azure Virtual Desktop multi-session with Microsoft Intune](azure-virtual-desktop-multi-session.md#prerequisites).
- For information about troubleshooting issues related to image cloning, see [Error hr 0x8007064c: The machine is already enrolled](https://learn.microsoft.com/en-us/troubleshoot/mem/intune/troubleshoot-windows-enrollment-errors#error-hr-0x8007064c-the-machine-is-already-enrolled).

## Next step

[Learn about using Azure Virtual Desktop with Intune](azure-virtual-desktop.md)
