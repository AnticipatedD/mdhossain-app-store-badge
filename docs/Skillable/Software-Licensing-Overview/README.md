---
title: "Software Licensing Overview"
slug: "software-licensing-overview"
updated: 2025-12-08T19:33:41Z
published: 2025-12-08T19:33:41Z
canonical: "docs.skillable.com/software-licensing-overview"
stale: true
---

> ## Documentation Index
> Fetch the complete documentation index at: [Skillable Docs](https://docs.skillable.com/llms.txt)
> Use this file to discover all available pages before exploring further.

# Software Licensing Overview

Skillable labs use real software to create authentic learning environments. Since these labs run full software products, it’s important to ensure that all licensing requirements are met. This article explains licensing responsibilities, strategies to minimize licensing needs, and the licensing options Skillable can provide.

## Responsibility for Software Activation

**Lab builders and their Organizations** are responsible for ensuring that any software used in a lab is properly licensed.

Skillable provides the platform and tools to install software in virtual machines (VMs) or cloud environments; however, **software licensing and compliance remain the responsibility of the builder** in most cases.

Always confirm that any software you include in a lab is legally obtained and licensed for your intended use.

## Minimizing Licensing Requirements

To help reduce or eliminate licensing needs, Skillable recommends the following approaches:

### 1. Use Free or Open-Source Alternatives

Look for software that achieves the same goals without licensing costs.

**Examples:**

| Software Type | Licensed Software | Open-Source Alternative |
| --- | --- | --- |
| Firewall | [FortiGate NGFW](https://www.fortinet.com/products/next-generation-firewall) | [pfSense](https://www.pfsense.org/download/) |
| Word Processing | [Microsoft Word](https://www.microsoft.com/en-us/microsoft-365/word-a) | [LibreOffice](https://www.libreoffice.org/) |
| Developer IDE | [Microsoft Visual Studio](https://visualstudio.microsoft.com/) | [Visual Studio Code](https://code.visualstudio.com/) |

✅ **Pros:** No licensing costs. ❌ **Cons:** May differ in features or workflows.

### 2. Use Trial, Developer, or Education License

Many vendors offer free trial versions, developer editions, or education licenses.

**Example:** **Microsoft SQL Server Developer Edition** provides full Enterprise features and is free for non-commercial use—an ideal option for labs.

✅ **Pros:** Access to the exact software required. ❌ **Cons:** License terms may be time-limited or have feature restrictions.

### 3. Use Skillable-Provided Licensing

In some cases, Skillable can provide licensing on your behalf. Current options include:

- [Windows Client (10/11)](/v1/docs/windows-licensing)
- [Windows Server (2012 R2 & up)](/v1/docs/windows-licensing)
- [Microsoft Office and Microsoft 365](/v1/docs/microsoft-365-labs-solution)
- Microsoft Azure
- Amazon AWS

Skillable offers both manual and automatic activation methods depending on your environment. Contact your Skillable Account Manager for availability and cost details.

## Known Licensing Solutions

Skillable currently maintains documented licensing solutions for the following software:

- [Windows Client (10/11)](/v1/docs/software-licensing-overview#windows-client-1011)
- [Windows Server (2012 R2 & Up)](/v1/docs/software-licensing-overview#windows-server)
- [Microsoft SQL Server](/v1/docs/software-licensing-overview#microsoft-sql-server)
- [Tableau Desktop](/v1/docs/software-licensing-overview#tableau-desktop)

### Windows Client (10/11)

Skillable can optionally provide Windows Client licensing. If you prefer to use your organization’s own licensing, Skillable recommends obtaining a Microsoft [Volume Licensing](https://learn.microsoft.com/en-us/windows/deployment/volume-activation/volume-activation-windows) agreement and following the manual activation method below.

Whether using Skillable provided or your own Volume Licensing, ensure you are using [Windows 10 Enterprise](https://www.microsoft.com/en-us/evalcenter/evaluate-windows-10-enterprise) or [Windows 11 Enterprise](https://www.microsoft.com/en-us/evalcenter/evaluate-windows-11-enterprise).

#### **Manual Activation**

If you are using your own Microsoft Volume Licensing agreement, you must apply your product key to each lab environment. Refer to Microsoft’s documentation for instructions on how to [change the Volume Licensing product key](https://learn.microsoft.com/en-us/troubleshoot/windows-server/licensing-and-activation/change-volume-licensing-product-key).

This method requires an active Microsoft licensing agreement.

#### **Automatic Activation**

For Windows Client VMs running on Hyper-V or ESX, Skillable offers an automatic [Windows Client Licensing](/v1/docs/windows-licensing) option. If the VM runs in a cloud platform, activation is handled by the cloud provider.

This method does not require a Microsoft licensing agreement but does require a service contract (and additional costs) with Skillable. Contact your Account Manager for details.

### Windows Server

Windows Server, like Windows Client, must be activated on all installations.

#### **Manual Activation**

If you are using your own Microsoft Volume Licensing agreement, each lab must have your key applied. Refer to Microsoft’s documentation for instructions on how to [change the Volume Licensing product key](https://learn.microsoft.com/en-us/troubleshoot/windows-server/licensing-and-activation/change-volume-licensing-product-key).

This method requires an active Microsoft licensing agreement.

#### **Automatic Activation**

**Hyper-V/ESX Hosted:** Skillable offers an automatic [Windows Server Licensing](/v1/docs/windows-licensing) option for VMs hosted on Hyper-V or ESX.

This method does not require a Microsoft licensing agreement but does require a service contract (and additional costs) with Skillable. Contact your Account Manager for details.

**Cloud Hosted:** Windows Server VMs deployed into Microsoft Azure, Amazon AWS, or Google Cloud are automatically activated by the provider.

Only Microsoft Azure automatically licenses Windows Client VMs.

This method does not require a Microsoft licensing agreement, but these VMs may qualify for [Azure Hybrid Benefit for Windows Server](https://learn.microsoft.com/en-us/windows-server/get-started/azure-hybrid-benefit?tabs=azure) if your organization already holds eligible licenses.

### Microsoft SQL Server

For SQL Server labs, consider using the free SQL Server [Developer Edition](https://www.microsoft.com/en-us/sql-server/sql-server-downloads) or deploying [Azure SQL Database](https://azure.microsoft.com/en-us/products/azure-sql/database) in a Cloud Slice environment.

For traditional on-premises SQL Server installations, [Developer Edition](https://www.microsoft.com/en-us/sql-server/sql-server-downloads) is recommended. It includes the full Enterprise feature set and is free for development, testing, and education use—all of which apply to Skillable labs.

Enterprise Edition is permitted only for production use and requires a paid license.

### Tableau Desktop

Organizations teaching the Tableau Desktop or Tableau Prep Builder may use Tableau’s **Lab License**, available under their [Tableau for Teaching](https://www.tableau.com/academic/teaching) program.

### Additional Microsoft Licensing

Skillable uses a specific Microsoft licensing program to activate certain Microsoft products. We currently support only the products listed in the [Software-Licensing-Overview](https://docs.skillable.com/docs/software-licensing-overview) section, though the program may cover additional Microsoft products.

If you have a viable need, potentially supported Microsoft products include:

- SharePoint Server
- System Center Standard Core
- Visual Studio Team Foundation Server
- Visual Studio (Enterprise, Professional, and Test Professional)
- BizTalk Server (Branch, Standard, and Enterprise)
- Dynamics 365 for Customer Services, Sales, and Team Members
- Exchange Server

> [!NOTE]
> Requesting Access
> 
> To discuss licensing needs for any of the products listed above—or to request other Skillable-provided licensing—contact your primary Skillable representative.

## **Summary**

Software used in Skillable labs must be properly licensed, and organizations are responsible for ensuring compliance. Skillable offers several options to help reduce licensing needs, including open-source alternatives, trial or developer editions, and select licensing services for Microsoft and cloud-based products. When additional licensing is required, Skillable provides both manual and automatic activation paths for supported software. If you need licensing beyond the options outlined here, contact your Skillable representative to discuss available solutions.

If you’re experiencing an issue with a lab, platform feature, or your account, our Support team can help you troubleshoot errors, resolve access issues, and answer questions specific to your environment.

If you noticed an error or have suggestions for improving this documentation, use the **Was this article helpful?** section below. Your input helps us keep our documentation accurate and up to date.

> [!NOTE]
> Was this article helpful?
> 
> Please note that this feedback is for documentation only. Be sure to log in to your Skillable account when leaving feedback so we can respond directly.

Organizations are the containers in which all objects in Skillable Studio reside. Each organization has two child orgs, Development and Production. Development is used for content creation and testing. Production is used only for content that is ready for consumption. Organizations also provide one of the security boundaries within the Skillable Studio platform.
