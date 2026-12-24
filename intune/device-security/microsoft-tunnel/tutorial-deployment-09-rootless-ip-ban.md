---
title: 'Tutorial: Configure rootless Microsoft Tunnel and IP bans'
description: Configure rootless Microsoft Tunnel and IP bans. Review installation requirements, penalty thresholds, and PROXY
  protocol settings for load-balanced sites.
ms.date: '2026-12-18T00:00:00Z'
ai-usage: ai-generated
author: CharlotteChristenson-MSFT
cmProducts:
- https://authoring-docs-microsoft.poolparty.biz/devrel/a3955c7b-f5ee-420d-aff5-d7119738f38b
- https://authoring-docs-microsoft.poolparty.biz/devrel/f98c9a19-e481-4f15-8047-76b641e6ed57
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/a72e95ff-4b4f-4cc1-90c6-7dcba67ff05f
moniker_range_name: ''
ms.author: cchristenson
ms.collection:
- M365-identity-device-management
- sub-infrastructure
ms.custom: msecd-doc-authoring-1033
ms.reviewer: ochukwunyere
ms.service: microsoft-intune
ms.subservice: protect
ms.topic: tutorial
spProducts:
- https://authoring-docs-microsoft.poolparty.biz/devrel/b31948f4-2f38-404b-ac93-c3c8c5b3ae33
- https://authoring-docs-microsoft.poolparty.biz/devrel/f5685781-a4fd-40f1-8126-59abde4643bf
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/24dc3ccd-591a-4415-a1fe-8759afafcb12
---

# Tutorial: Configure rootless Microsoft Tunnel and IP bans

This is part 9 of the Microsoft Tunnel Gateway deployment guide series for IT administrators. Use this part to configure rootless Microsoft Tunnel and IP bans. Review the prerequisites before you begin.

In this tutorial, you:

- Review rootless installation and migration
- Review the IP-ban thresholds and commands
- Review the Azure Load Balancer and PROXY Protocol guidance

## Prerequisites

- Review the preceding part: [Tutorial: Install highly available Microsoft Tunnel gateways](tutorial-deployment-08-advanced-gateway.md).
- Review the [deployment guide index](index.yml) for the complete tutorial sequence.

## Install MTG server in rootless mode

This is optional. The MTG containers can be installed on RHEL servers and configured to run under a non-root user for enhanced security.

Using rootless containers helps mitigate risks associated with container escapes, as all files within and beneath the “/etc/mstunnel” directory on the server are owned by a non-privileged service account. While the service account name on the Linux server remains the same as in a standard installation, it is created without root user permissions.

The decision to run the containers in rootful or rootless mode must be made before installing the MTG. Switching from rootful to rootless mode requires reinstallation of the MTG.

While not recommended, it is possible to have both rootful and rootless mode servers as part of the same MTG site. This scenario may occur when transitioning from one mode to the other, allowing you to switch servers individually without affecting the overall service.

Before installing Microsoft Tunnel in rootless mode, meet the [additional prerequisites for rootless Podman containers](https://learn.microsoft.com/en-us/mem/intune/protect/microsoft-tunnel-configure#additional-prerequisites-for-rootless-podman-containers).

The installation script and process are the same as those used for rootful mode; however, the command to install MTG in rootless mode changes. Use the following command to initiate the installation in rootless mode:

```bash
mst_rootless_mode=1 ./mstunnel-setup
```

## IP-Ban system

### Overview

The IP-ban system is a built-in security feature in MTG designed to protect the VPN endpoint from brute-force attacks, credential stuffing, and Denial-of-Service (DoS) attempts. The feature evaluates connection activity in real time and can temporarily block source IP addresses that exceed configured thresholds, helping protect the VPN endpoint from malicious or abusive traffic.

### How it works

MTG assigns penalty points to source IP addresses when failed authentication attempts or other invalid connection events occur, such as presenting invalid certificates or sending malformed connection requests.

Rather than blocking an IP address after a single error, MTG tracks penalty points over time:

1. When a failure event occurs, MTG adds a predefined penalty score to the source IP address.
2. If the accumulated score reaches the configured threshold (max-ban-score), MTG rejects subsequent connection attempts from that IP address for the configured ban period (ban-time).
3. If no additional violations occur, accumulated penalty points are automatically removed after the configured reset period (ban-reset-time).

### Configuration

IP-ban settings are configured in the Tunnel server configuration file – ocserv.conf located at /etc/mstunnel/ocserv.conf.

> [!NOTE]
>
> To ensure these settings persist across server upgrades, deploy them by using custom server configuration settings. See the [Deploying Custom Settings](tutorial-deployment-10-advanced-silent-install.md#source-deploy-custom-server-configuration-settings) section later in this document.

- Maximum penalty points an IP address can accumulate before triggering a ban

  ```ini
  max-ban-score = 80
  ```
- Duration (in seconds) an IP address remains banned once max-ban-score is hit

  ```ini
  ban-time = 300
  ```
- Time window (in seconds) after which an IP's accumulated points reset if no new violations occur

  ```ini
  ban-reset-time = 1200
  ```

Optional: The penalty assigned to specific connection events can also be customized. The following are default values.

- Penalty points assigned for an incorrect authentication attempt.

  ```ini
  ban-points-wrong-password = 10
  ```
- Penalty points added to an IP address for each connection, including valid connection

```ini
ban-points-connection = 1
```

> [!NOTE]
>
> To disable the feature, set max-ban-score to 0.

### Monitoring and management

Use mst-cli to view active IP bans, review accumulated penalty scores, and manage blocked IP addresses.

- To display all IP addresses currently blocked by the server along with their remaining ban duration:

  ```bash
  mst-cli server show ip ban
  ```
- To check addresses that have incurred penalties but have not yet reached the ban threshold:

  ```bash
  mst-cli server show ip ban points
  ```
- If a legitimate user is locked out, clear their accumulated points and remove the ban immediately:

  ```bash
  mst-cli server unban ip 192.0.2.45
  ```

### Considerations for load-balanced environments

When MTG servers are deployed behind a load balancer that terminates or proxies TCP connections without preserving the original client IP address, MTG identifies the load balancer's IP address as the source of all incoming connections.

This can create a significant operational risk.

If an attacker generates failed authentication attempts or invalid connection requests, MTG may assign penalty points to the load balancer's IP address instead of the original client IP address. If the configured max-ban-score threshold is reached, MTG can block the load balancer's IP address, preventing new VPN connections and disrupting access for users behind that load balancer.

### Resolution: PROXY protocol (v1 or v2)

To safely use the IP-ban feature behind a Load Balancer or reverse proxy, both the Load Balancer and MTG servers must be configured to use **PROXY Protocol**.

PROXY Protocol adds a header to each incoming TCP connection that contains the original client IP address and source port before the connection is forwarded to MTG. This allows MTG to evaluate penalty points and enforce bans against the actual client IP address instead of the Load Balancer.

### Enable PROXY protocol

In /etc/mstunnel/ocserv.conf, add the following setting to enable PROXY protocol:

```ini
listen-proxy-proto = true
```

Like other IP-ban settings, `listen-proxy-proto = true` can be deployed centrally by using custom server configuration settings. See the [Deploying Custom Settings](tutorial-deployment-10-advanced-silent-install.md#source-deploy-custom-server-configuration-settings) section for deployment instructions.

> [!IMPORTANT]
>
> When `listen-proxy-proto = true` is enabled, MTG accepts only connections that include a valid PROXY Protocol header. Direct connections that bypass the Load Balancer, or connections forwarded through a Load Balancer that isn't configured to send PROXY Protocol headers, will fail.
>
> Configure the Load Balancer to send PROXY Protocol headers before enabling this setting on the Tunnel server.

## Next step

[Tutorial: Configure Microsoft Tunnel settings and silent installation](tutorial-deployment-10-advanced-silent-install.md)

## Related content

- [Microsoft Tunnel Gateway deployment guide](index.yml)
