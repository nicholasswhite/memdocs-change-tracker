---
title: "Delivery Optimization settings in Microsoft Intune"
description: Configure device configuration policy to manage Delivery Optimization settings on Windows devices you manage with Intune.
ms.date: '2026-12-07T00:00:00Z'
ms.topic: how-to
ms.reviewer: juidaewo; davguy
author: iceorbital
cmProducts:
- https://authoring-docs-microsoft.poolparty.biz/devrel/bcbcbad5-4208-4783-8035-8481272c98b8
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/a72e95ff-4b4f-4cc1-90c6-7dcba67ff05f
moniker_range_name: ''
ms.author: acabello
ms.collection: M365-identity-device-management
ms.service: microsoft-intune
ms.subservice: configuration
spProducts:
- https://authoring-docs-microsoft.poolparty.biz/devrel/43b2e5aa-8a6d-4de2-a252-692232e5edc8
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/24dc3ccd-591a-4415-a1fe-8759afafcb12
---

# Delivery Optimization settings in Microsoft Intune

With Intune, you can use Delivery Optimization settings for your Windows devices to reduce bandwidth consumption when those devices download applications and updates. This article describes how to configure Delivery Optimization settings as part of an Intune device configuration profile. After you create a profile, you then assign or deploy that profile to your Windows devices.

> [!IMPORTANT]
>
> In April 2025, the settings format of the Delivery Optimization template was updated. Profiles for this new platform use the settings format as found in the Settings Catalog. With this change, you can no longer create new versions of the old profile. Your existing instances of the old profile remain available to use.
>
> For more information, see the Intune Customer Success blog at [Support tip: Windows device configuration policies migrating to unified settings platform in Intune](https://techcommunity.microsoft.com/blog/intunecustomersuccess/support-tip-windows-device-configuration-policies-migrating-to-unified-settings-/4189665).

Learn about [Delivery Optimization updates](https://learn.microsoft.com/en-us/windows/deployment/update/waas-delivery-optimization).

This feature applies to:

- Windows

## Create the profile

1. Sign in to the [Microsoft Intune admin center](https://go.microsoft.com/fwlink/?linkid=2109431).
2. Select **Devices** &gt; **Manage devices** &gt; **Configuration** &gt; **Create** &gt; **New Policy**.
3. Enter the following properties:

   - **Platform**: Select **Windows 10 and later**.
   - **Profile type**: Select **Templates** &gt; **Delivery Optimization**.
4. Select **Create**.
5. On the **Basics** page, enter the following properties:

   - **Name**: Enter a descriptive name for the new profile.
   - **Description**: Enter a description for the profile.
6. Select **Next**.
7. On the **Configuration settings** page, define how you want updates and apps to download. For information about the settings that are available in the template, select the information icon and then select **Learn more** to view that settings Configuration Service Provider (CSP) details directly from Windows.

   When you finish configuring settings, select **Next**.
8. On the **Scope tags** page (optional), assign scope tags to filter the profile to specific IT groups, such as `US-NC IT Team` or `JohnGlenn_ITDepartment`. For more information, see [Use RBAC and scope tags for distributed IT](../../fundamentals/role-based-access-control/scope-tags.md).

   Select **Next** to continue.
9. On the **Assignments** page, select the groups that receive this profile. For more information, see [Assign user and device profiles](../assign-device-profile.md).

   Select **Next**.
10. On the **Review + create** page, choose **Create**. The profile is created and is shown in the list.

The next time each device checks in, the policy is applied.

## Related content

- [Monitor the profiles status](../monitor-device-profile.md).
- [Review available settings for the older profile format](ref-delivery-optimization-settings-windows.md). *Applies to profiles created before April 24, 2025*
