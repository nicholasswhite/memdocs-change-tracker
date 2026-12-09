---
title: "Remove device from Company Portal for iOS app"
description: Remove an iOS device from Intune with the Company Portal app. Learn what happens after unenrollment and how to
  delete data stored on your iPhone or iPad.
ms.date: '2026-12-01T00:00:00Z'
author: rishitasarin-ms
cmProducts:
- https://authoring-docs-microsoft.poolparty.biz/devrel/fcc3cd4a-59ea-47a2-9cc1-784142a5a25d
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/a72e95ff-4b4f-4cc1-90c6-7dcba67ff05f
moniker_range_name: ''
ms.author: rishitasarin
ms.service: microsoft-intune
ms.subservice: end-user
ms.topic: end-user-help
spProducts:
- https://authoring-docs-microsoft.poolparty.biz/devrel/d7a55faf-a992-4e27-aa3a-eadc9830e778
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/24dc3ccd-591a-4415-a1fe-8759afafcb12
---

# Remove device from Company Portal for iOS app

You can use the Company Portal app for iOS to remove an Intune-enrolled device so that it's no longer managed by your organization. After you remove the device:

- The device is removed from Company Portal.
- You lose access to internal file shares and websites from your device.
- You lose access to school or work apps from your device.
- You might be blocked from connecting to your organization's network by using Wi-Fi or virtual private network (VPN).
- Work or school email profiles are removed from the device.
- You can't install apps for the device from the Company Portal anymore.
- Changes to device settings, such as disabling the camera or requiring a certain password length, are no longer required.

## Remove a device

Follow these steps to remove a device you no longer need for work or school from Intune.

1. Sign in to the Company Portal app and select **Devices**.
2. Select the device you want to remove. If you only have one device, skip to step 3.
3. Next to **Rename**, select the ellipses menu. Then select **Remove device** &gt; **Remove**.

   ![Screenshot of the Company Portal app Devices screen, showing options after user selected Remove, showing Remove Device button, Factory Reset button, and Cancel button.](media/remove-enrollment-ios/cp_ios_unenroll_after_1804_001.PNG)

   ![Screenshot of the Company Portal app Devices screen, showing options after user selected Remove Device, showing red highlighted Remove button, and blue highlighted Learn More and Cancel buttons.](media/remove-enrollment-ios/cp_ios_unenroll_after_1804_002.PNG)

## Remove data collected by the Company Portal app

There are three places the Company Portal app stores local data on your device.

- **Information logs**: Standard app activity data that Microsoft collects, such as how long the app was open or if it crashed, is automatically erased when you remove the device from the Company Portal.
- **Apple analytics**: Standard app crash activity data that Apple collects. This information can only be removed by resetting your device back to factory settings. This action erases all personal information on your device. To do this, open **Settings** &gt; **General**. Select the **Transfer or Reset** option, and then select **Erase All Content and Settings**.
- **Keychain**: Your device stores your passwords and other information used for sign-ins in your Keychain. Microsoft apps share your sign-in information across any Microsoft-developed apps that you have on your device, including Microsoft Outlook and Microsoft Authenticator. Like Apple analytics, this information can only be removed by resetting your device back to factory settings. This action erases all personal information on your device. To do this, open **Settings** &gt; **General**. Tap the **Transfer or Reset** option, and then select **Erase All Content and Settings**.

## Next steps

Still need help? Contact your IT support person. For contact information, check the [Company Portal website](https://go.microsoft.com/fwlink/?linkid=2010980).
