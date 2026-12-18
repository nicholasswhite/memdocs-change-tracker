---
title: Available third-party software update catalogs
description: List of third-party update catalogs available for import into Configuration Manager
ms.date: "2024-04-18T00:00:00Z"
ms.subservice: software-updates
ms.topic: reference
ms.collection: tier3
author: iceorbital
cmProducts:
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/4c50f262-d533-4ba4-9d4a-08899ec3a3d1
moniker_range_name: ''
ms.author: acabello
ms.reviewer:
- brianhun
- hugowu
- payur
- qiani
- umaikhan
ms.service: configuration-manager
spProducts:
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/6a8c83be-f1de-4e90-bde0-bd097999a60c
ai-usage: ai-assisted
ms.custom: msecd-doc-authoring-1032
---

# Available third-party software update catalogs

*Applies to: Configuration Manager (current branch)*

The **Third-Party Software Update Catalogs** node in the Configuration Manager console allows you to subscribe to third-party catalogs, publish their updates to your software update point (SUP), and then deploy them to clients. You can [add custom catalogs](third-party-software-updates.md#add-a-custom-catalog) from third-party vendors.

## Third-party update catalogs available for import

To make it easier to find custom catalogs, we're providing a list of links as a convenience. Some catalogs are freely available and some catalogs have an additional cost associated with them. This list includes catalogs that may only work with [System Center Updates Publisher](../tools/updates-publisher.md) and not the **Third-Party Software Update Catalogs** node in the Configuration Manager console. Check with the catalog provider for details including pricing, support, and if the catalog supports in-console third-party updates.

| Custom catalog provider | URL |
| --- | --- |
| Adobe | Multiple catalogs are available from Adobe.   <https://www.adobe.com/devnet-docs/acrobatetk/tools/DesktopDeployment/sccm.html> |
| ASUS | <https://dlcdnccls.asus.com/data/ASUSCatalog/ASUSCatalog.cab> |
| Centero Software Manager | <https://docs.software-manager.com/docs/csm-for-sccm> |
| Dell | *Partner catalog* available in the **Third-Party Software Update Catalogs** node   <https://www.dell.com/support/article/sln311138/>    <https://downloads.dell.com/Catalog/DellSDPCatalogPC.cab>   https://downloads.dell.com/Catalog/DellSDPCatalog.cab |
| Fujitsu | <https://support.ts.fujitsu.com/GFSMS/globalflash/FJSVUMCatalogForSCCM.cab> |
| HP | *Partner catalog* available in the **Third-Party Software Update Catalogs** node   <https://hpia.hpcloud.hp.com/downloads/sccmcatalog/HpCatalogForSms.latest.cab>   `http://ftp.hp.com/pub/softlib/software/sms_catalog/HpCatalogForSms.latest.cab` |
| Ivanti Patch for MEM | <https://www.ivanti.com.au/products/patch-management-for-mem> |
| Lenovo | *Partner catalog* available in the **Third-Party Software Update Catalogs** node   <https://download.lenovo.com/luc/v3/LenovoUpdatesCatalogv3.cab>    Lenovo updates catalog V3 information   <https://thinkdeploy.blogspot.com/2020/06/lenovo-updates-catalog-v3-for-sccm.html>    Lenovo Patch   <https://www.lenovo.com/us/en/software/lenovo-patch-sccm> |
| ManageEngine Patch Connect Plus | <https://www.manageengine.com/sccm-third-party-patch-management> |
| Patch My PC | Full catalog   <https://patchmypc.com/third-party-patch-management-for-sccm-and-intune>    Limited catalog   <https://patchmypc.com/frequently-asked-questions#trial-catalog> |
| SolarWinds Patch Manager | <https://www.solarwinds.com/patch-manager/use-cases/third-party-patch-management-sccm> |

## Open this article from the Configuration Manager console

Starting in Configuration Manager 2107, you can choose **More Catalogs** from the ribbon in the **Third-party software update catalogs** node to get to this article. Right-clicking on **Third-Party Software Update Catalogs** node displays a **More Catalogs** menu item. Selecting **More Catalogs** opens a link to this page.

![Screenshot of the Third-Party Software Update Catalogs node with the More Catalogs icon in the ribbon](media/9989251-more-catalogs.png)

## Next steps

- [Add custom catalogs for third party software updates](third-party-software-updates.md#add-a-custom-catalog)
- [Configure the SUP to synchronize the product](../get-started/configure-classifications-and-products.md#to-configure-classifications-and-products-to-synchronize) into Configuration Manager
