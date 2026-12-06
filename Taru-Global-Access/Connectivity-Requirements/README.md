---
title: "Connectivity Requirements"
slug: "lab-connectivity-requirements"
updated: 2026-11-05T10:16:18Z
published: 2026-12-03T18:00:00Z
canonical: "docs.skillable.com/lab-connectivity-requirements"
---

> ## Documentation Index
> Fetch the complete documentation index at: [Skillable](https://docs.skillable.com/llms.txt)
> Use this file to discover all available pages before exploring further.

# Connectivity Requirements

This document describes the system requirements for the product. System requirements are the criteria that a device or software needs to meet in order to function properly. They include hardware, software, network, and performance aspects. System requirements can be classified as minimum or recommended, depending on the desired level of quality or performance. The following sections provide more details on each type of system requirement and the specific requirements for the product.

## Launch the Lab Orientation & Connectivity Check

Select the following link to launch a test lab: [Launch the Lab Orientation & Connectivity Check.](https://labondemand.com/Launch/949F2C16) This will allow you to see if you are able to connect and function within the lab environment.

## Speed Test

If you are experiencing frequent disconnects or lag when controlling your machines, you may run a [speed test](https://www.skillable.com/speedtest/). This page allows you to run a connection assessment test. A connection assessment test is a very deep and thorough test that measures throughput speed, capacity, and packet quality to assess the user experience of a connection to their respective data center. This includes efficiency, data loss, recovery, duplication of data, retransmissions and even corruption.

## General Requirements

| Requirement | Details |
| --- | --- |
| Use a supported operating system | - Windows 7 or later - Ubuntu 14.04 or later (or comparable distribution) - macOS 10.12 or later |
| Have a supported browser. Edge, Chrome, Firefox, Safari. | - Latest version is preferred, but full support details can be found below - Chromium based browsers such as Opera or Vivaldi can connect, but default hotkeys they set may interfere with lab inputs |
| Be connected to a network that allows at least one of the following | - Secure Web sockets on HTTPS port 443 and 43443 - RDP over port 21xxx or 443 (Enhanced control) - For more information see Browser/Controller Support below |

## Bandwidth Requirements

In addition to the software requirements above we recommend the following:

| Requirement | Details |
| --- | --- |
| Minimum 200kbps consistent bandwidth with 1mbps burst per student | - Machine controller bandwidth consumption is based on the rate onscreen content changes, some scenarios (i.e. web browsing inside the lab) may require more - For optimal experience, we recommend at least 1mbps per student |
| When utilizing the instructions interface, bandwidth needs may increase based on what features are utilized, examples include | - Embedded audio - Embedded video - Large numbers of embedded images - Bandwidth usage is highly dependent on the media being used. An embedded MP3 may fit into 1mbps burst capacity, while a 1080P video can require up to 10mbps for its Duration |
| When using Cloud Slice labs where the target environment is a website additional bandwidth may be required | - For the Azure and AWS management portals, we recommend at least 512kbps per student |

## Firewall Exception Rule Information

For those that need to create a firewall exception rule to allow connectivity to the Skillable Studio servers (this isn't common), the following information can be used to create a limited destination rule to only allow the above protocols and ports from your network to the Skillable Studio cloud.

|  |  |
| --- | --- |
| Domain Names | *.skillable.com *.labondemand.com *.learnondemand.net *.holsystems.com |
| Authentication domains | learnondemandsystemsb2c.b2clogin.com |
| IP Addresses | 40.119.12.82 13.66.38.99 |

Certain lab environments utilize GitHub; therefore, the following URL should be added as a firewall exception: `https://githubusercontent.com`

The Skillable Studio system is a cloud platform that automatically provisions and connects the learner with private sandboxed resources. There is no way to predict which IP address in the cloud the learner will connect to for the provisioning of their virtual machines. Therefore, we provide a range of IP addresses and only a second level domain name.

For Hyper-V and Hyper-V w/RDP only labs, the domains and IP addresses in the table below may also be required as firewall exceptions. We strongly encourage using names, and not IP addresses, for firewall and proxy configuration if possible, as the IP addresses may change without warning (and without documentation update). This allows access even in network failover and future geographic targeting scenarios.

If specific IP addresses are required, use the following table as a guide for IP addresses:

| DNS **name** | **IP Address 1** | **IP Address 2** |
| --- | --- | --- |
| labondemand.com | 20.114.65.34 | 104.214.106.31 |
| LMS.learnondemand.net | 13.66.39.88 |  |
| rds01.eu.learnondemandsystems.com | 185.254.59.3 |  |
| console.eu.learnondemandsystems.com | 185.254.59.8 |  |
| sea-rds.labondemand.com | 163.47.101.8 | 163.47.101.9 |
| sea-console.labondemand.com | 163.47.101.13 |  |

## When Connections Traverse a Proxy

When connecting to a lab over a proxy, there are several restrictions to keep in mind. Depending on your proxy setup, certain remote controllers may fail to connect. In general, anything that alters traffic may interfere with connections to our environments. We recommend whitelisting Lab instance traffic and ensuring all required ports are open.

To connect to a lab over a proxy, the following requirements must be met for each remote controller.

#### HTML5:

1. Secure websocket connections over port 443 must be supported.
2. Websocket connection upgrade request (ws:// or wss://) headers must not be altered.
3. Certificates must not be altered or repackaged.

## When Using Windows Server Operating Systems

When connecting to our Skillable Training Management System (TMS) portals from a computer running a Windows Server operating system, you may experience difficulty connecting to the sign-in page or selecting some buttons.

If this occurs, ensure that you are signed in as a user with administrative privileges and do the following to turn off Enhanced Security Configuration:

1. Close any open browser windows.
2. Open **Server Manager** (if it’s not already open).
3. Select **Local Server**.
4. On the right side of the **Properties** pane, select **IE Enhanced Security Configuration**.
5. Set the configuration to **Off** for both **Administrators** and **Users**.
6. Click **OK**.
7. Open your browser.
8. Navigate to the TMS.
9. Sign in normally.

## In-Lab Software Whitelisting Information for Lab Developers

Software that communicates with remote servers outside of the lab environment may need addresses whitelisted with the vendor to work.

### Address Ranges used by NAT Internet Access Labs

|  |  |
| --- | --- |
| IP addresses | 103.18.87.250 103.18.87.251 103.18.87.252 103.18.87.253 103.18.87.254 163.47.101.4 163.47.101.112 163.47.101.130 163.47.101.134 168.245.203.4 185.254.56.125 199.101.110.1 199.101.110.20 199.101.110.32 |
| IP Ranges | 103.18.87.240 - 103.18.87.249 163.47.101.118 - 163.47.101.126 168.245.203.241 - 168.245.203.254 185.254.59.118 - 185.254.59.127 |

### Address Ranges are used by Public IP Internet Access Labs

|  |  |
| --- | --- |
| Scope | 103.8.28.0/24 |
| Scope | 103.152.3.0/24 |
| Scope | 103.177.46.0/25 |
| Scope | 103.177.47.0/24 |
| Scope | 168.245.200.0/23 |
| Scope | 168.245.202.0/24 |
| Scope | 168.245.203.0/24 |
| Scope | 185.254.57.0/24 |
| Scope | 185.254.58.0/24 |
| Scope | 185.254.59.0/24 |
| Scope | 199.101.108.0/23 |
| Scope | 199.101.111.0/24 |

## Browser Support

The majority of Virtual Machine or container-based labs can be accessed via HTML5 websocket controllers. ESX, Hyper-V, and Docker1 labs all utilize this technology.

1 Docker labs that expose an external service port do so over ports 41952-65534. Connection requirements are dependent on the exposed service.

### Custom Integrations and Iframes:

If a lab uses an Iframe Integration, the lab keeps working when the browser blocks 3rd party cookies. The lab client uses partitioned cookies, which browsers keep separately for each site that embeds the lab. A browser that blocks 3rd party cookies and doesn't support partitioned cookies (Safari before 26.2 and older iOS browsers) is offered the lab in a new window instead.

All connections utilize secure WebSockets connections over port 443. No plugin installation is required.

| Browser | Version |
| --- | --- |
| Chrome | 16+ |
| Firefox1 | 11+ |
| Microsoft Edge | 1+ |

1 In some cases, the Firefox browser can cause repeating characters in ESX labs.

## Experiencing Issues?

If you are experiencing issues, please see our recommendations in our [Resolving Connectivity Issues documentation](/v1/docs/how-do-i-resolve-connectivity-issues).

The expected amount of time it will take a user to complete the lab. After setting the duration, the maximum duration of the lab will be set to 150% of the duration.

Cloud Slice is Skillable's proprietary technology that enables you to take a single cloud subscription and provide isolated access to a high volume of users at a single time.

Azure represents Microsoft Azure - Microsoft's public cloud computing platform.

AWS is the acronym for Amazon Web Services - Amazon's public cloud computing platform.

Skillable's lab building & authoring platform.

Microsoft hardware virtualization platform that enables the use of virtual machines.

The domain name system is how computers convert human-readable domain names and host names to numerical IP addresses. When you type enter a URL into your web browser’s address bar, your computer contacts its DNS server and the DNS server replies with the numerical IP address of the server, which is what your computer connects to.

A Learning Management System (LMS) is a software application that manages learning processes. It handles administrative tasks, class and course management, tracks learner progress, delivers educational content, and automates processes like enrollment and reporting and more.

A lab instance is the individual occurrence of a lab profile launch. Each lab instance is unique for each lab launch, and all details related to the lab launch are displayed on the lab instance.

A virtual machine is the virtualization or emulation of a computer system. Virtual machines are based on computer architectures and provide the functionality of a physical computer.

ESX hardware virtualization platform that enables the use of virtual machines.

Skillable Studio supports containers via Docker. Docker containers are a lightweight option compared to full Virtual Machines. Docker container images use virtualization that focuses on a specific application or software, rather than a full operating system.

Iframes allow web pages to be embedded within other pages. While they enhance user experience during lab launches, it's crucial to note that iframes can sometimes introduce hidden issues compared to launching the lab directly in Skillable Studio.

An integration, in the context of software, is a connection between one software application and another. This connection is used to exchange data and updates between the systems in near real-time. APIs and webhooks are two common examples of methods for integrating. At Skillable, integrations are often used to connect with your LMS of choice.
