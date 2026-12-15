---
title: Networking
slug: networking
doc_type: concept
section: platform
topics:
  - networking
  - security
  - vnet
products:
  - azure-app-service
prerequisites:
  - how-app-service-works
related:
  - scaling
  - networking-best-practices
summary: Inbound and outbound networking controls - access restrictions, private endpoints, VNet integration.
status: stable
last_reviewed: 2026-07-16
content_sources:
  diagrams:
    - id: networking-model-overview
      type: flowchart
      source: mslearn-adapted
      mslearn_url: https://learn.microsoft.com/en-us/azure/app-service/networking-features
      description: "Shows the split between inbound networking features and outbound networking features in multitenant App Service."
    - id: access-restrictions-flow
      type: flowchart
      source: mslearn-adapted
      mslearn_url: https://learn.microsoft.com/en-us/azure/app-service/overview-access-restrictions
      description: "Illustrates how front-end access restriction rules allow or deny requests before the app handles them."
    - id: private-endpoint-inbound
      type: flowchart
      source: mslearn-adapted
      mslearn_url: https://learn.microsoft.com/en-us/azure/app-service/networking-features
      description: "Shows private endpoint ingress from a client in the virtual network to the App Service app."
    - id: vnet-integration-outbound
      type: flowchart
      source: mslearn-adapted
      mslearn_url: https://learn.microsoft.com/en-us/azure/app-service/overview-vnet-integration
      description: "Shows outbound virtual network integration from the app into private dependencies on the delegated subnet path."
    - id: private-inbound-outbound-pattern
      type: flowchart
      source: mslearn-adapted
      mslearn_url: https://learn.microsoft.com/en-us/azure/app-service/networking-features
      description: "Combines private endpoint ingress with outbound VNet integration for end-to-end private application patterns."
    - id: private-endpoint-dns-resolution
      type: sequenceDiagram
      source: mslearn-adapted
      mslearn_url: https://learn.microsoft.com/en-us/azure/app-service/networking-features
      description: "Shows the CNAME-to-private-DNS resolution flow used by App Service private endpoints."
content_validation:
  status: verified
  last_reviewed: "2026-07-16"
  reviewer: agent
  core_claims:
    - claim: "By default, an app has a public endpoint."
      source: "https://learn.microsoft.com/en-us/azure/app-service/networking-features"
      verified: true
    - claim: "Access restrictions provide allow/deny controls evaluated before traffic reaches your app process."
      source: "https://learn.microsoft.com/en-us/azure/app-service/networking-features"
      verified: true
    - claim: "A private endpoint assigns a private IP for app access within your network boundary."
      source: "https://learn.microsoft.com/en-us/azure/app-service/networking-features"
      verified: true
    - claim: "VNet integration lets app outbound traffic reach private resources."
      source: "https://learn.microsoft.com/en-us/azure/app-service/overview-vnet-integration"
      verified: true
    - claim: "VNet integration controls outbound connectivity. It does not make your app privately reachable from clients."
      source: "https://learn.microsoft.com/en-us/azure/app-service/overview-vnet-integration"
      verified: true
    - claim: "On plans that return a stable listed set, possibleOutboundIpAddresses reports the currently known set of all possible outbound IPs and must be used for firewall allowlists; that reported set can increase over time as App Service adds new tiers or options. Premium V4 does not provide a stable set of outbound IPs and ARM/CLI return empty strings for both outboundIpAddresses and possibleOutboundIpAddresses on that tier."
      source: "https://learn.microsoft.com/en-us/azure/app-service/overview-inbound-outbound-ips"
      verified: true
    - claim: "Outbound IPs change when scaling the App Service Plan, migrating to a different scale unit, or enabling VNet Integration."
      source: "https://learn.microsoft.com/en-us/azure/app-service/overview-inbound-outbound-ips"
      verified: true
    - claim: "When publicNetworkAccess is unset (null), default-endpoint access is enabled unless a private endpoint exists, which disables it; an explicit Enabled value keeps default-endpoint access on."
      source: "https://learn.microsoft.com/en-us/azure/app-service/overview-access-restrictions"
      verified: true
    - claim: "With Route All enabled, for public internet egress the source IP of outbound traffic is still one of the app's listed outbound IPs unless a NAT gateway or a firewall/NVA configured to SNAT through a known public IP sits in the path; for a VM or private endpoint in the integrated or peered virtual network, the source address is from the integration subnet."
      source: "https://learn.microsoft.com/en-us/azure/app-service/overview-vnet-integration"
      verified: true
    - claim: "Microsoft Learn recommends the outboundVnetRouting.allTraffic site property to route all outbound traffic through the virtual network integration, and the legacy vnetRouteAllEnabled site setting and WEBSITE_VNET_ROUTE_ALL app setting are still supported for backward compatibility."
      source: "https://learn.microsoft.com/en-us/azure/app-service/configure-vnet-integration-routing"
      verified: true
    - claim: "Connectivity to global Azure Storage can fail for VNet-integrated apps when Route All is enabled and the app does not use service endpoints, private endpoints, or UDRs, because traffic falls back to the default internet route."
      source: "https://learn.microsoft.com/en-us/azure/app-service/overview-vnet-integration"
      verified: true
---
# Networking

Azure App Service networking controls define who can reach your application and how your application reaches downstream services. Correct networking design is fundamental for security, compliance, and predictable performance.

## Prerequisites

- Familiarity with virtual networks, subnets, DNS, and private IP ranges
- Understanding of ingress vs egress traffic
- Access to configure App Service networking features

## Main Content

### Networking model overview

<!-- diagram-id: networking-model-overview -->
```mermaid
graph TD
    Internet[Internet Clients] --> Ingress{Inbound Path}
    Ingress --> Public[Public Endpoint + Access Rules]
    Ingress --> Private[Private Endpoint]

    App[App Service App] --> Egress{Outbound Path}
    Egress --> Default[Platform Outbound]
    Egress --> VNet[VNet Integration]
    VNet --> PrivateResources[Private Resources in VNet]
```

#### Portal view: Networking blade

[[[ shot("platform--networking--01-networking-blade") ]]]

The Networking blade separates App Service networking into the two planes operators actually manage: ingress and egress. On the inbound side, `Public network access`, `Access restriction status`, and `Private endpoints` display the configured inbound posture: an open public edge, a rule-filtered access path, or Private Link. Configuration alone does not establish which path a particular request actually used. On the outbound side, `Virtual network integration` shows whether outbound VNet routing is configured, and the listed `Outbound addresses` are the platform's potential outbound address pool rather than a measured egress address; an observed egress address needs evidence from the app itself. This is the core distinction behind VNet integration versus private inbound publishing.

### Inbound traffic controls

By default, an app has a public endpoint. You can tighten inbound access using:

- Access restrictions (IP, service tags, priority rules)
- Private endpoint (private ingress over Private Link)
- Authentication/authorization policy at the edge

#### Access restrictions

Access restrictions provide allow/deny controls evaluated before traffic reaches your app process.

<!-- diagram-id: access-restrictions-flow -->
```mermaid
graph TD
    Client[Client] --> FE[App Service Frontend]
    FE --> Rules[Access Restriction Rules]
    Rules -->|Allow| App[Application]
    Rules -->|Deny| Reject[403 Response]
```

Best practices:

- Use explicit allowlist rules
- Keep rule priorities documented
- Apply equivalent restrictions to SCM site where needed

!!! note
    Misconfigured access rules are a common cause of "app is up but unreachable" incidents.

#### Private endpoint for inbound isolation

A private endpoint assigns a private IP for app access within your network boundary.

<!-- diagram-id: private-endpoint-inbound -->
```mermaid
graph TD
    Internet[Public Internet] -- blocked or restricted --> App[App Service]
    subgraph VNet[Virtual Network]
        Client[VNet Client] --> PE[Private Endpoint]
    end
    PE --> App
```

Benefits:

- Reduces internet exposure
- Enables private-only ingress architectures
- Supports strict network segmentation requirements

### Outbound traffic controls

Outbound traffic covers calls from your app to databases, APIs, and service dependencies.

#### VNet integration for outbound connectivity

VNet integration lets app outbound traffic reach private resources.

<!-- diagram-id: vnet-integration-outbound -->
```mermaid
graph TD
    App[App Service App] --> Integration[VNet Integration Subnet]
    Integration --> Database[(Private Database)]
    Integration --> Api[Private API]
    Integration --> Vault[Private Secret Store]
```

Key requirements:

- Dedicated integration subnet
- Proper subnet delegation (`Microsoft.Web/serverFarms`)
- Sufficient subnet address space (minimum sizing guidance applies)

!!! warning "Ingress vs egress"
    VNet integration controls outbound connectivity. It does not make your app privately reachable from clients. Use private endpoint for private inbound access.

### Combining inbound and outbound private patterns

High-security architecture commonly combines:

- Private endpoint for inbound
- VNet integration for outbound
- Private DNS zones for name resolution
- Strict NSG and route governance

<!-- diagram-id: private-inbound-outbound-pattern -->
```mermaid
graph TD
    subgraph VNet[Virtual Network]
        Client[VNet Client] --> PE[Private Endpoint]
        Subnet[Integration Subnet] --> DB[(Private Data Service)]
    end
    PE --> App[App Service]
    App --> Subnet
```

### DNS behavior with private endpoint

Private endpoint access typically relies on a CNAME chain and private DNS zone mapping.

<!-- diagram-id: private-endpoint-dns-resolution -->
```mermaid
sequenceDiagram
    participant Client as VNet Client
    participant DNS as DNS Resolver
    participant Zone as Private DNS Zone
    participant PE as Private Endpoint
    participant App as App Service

    Client->>DNS: Resolve app.azurewebsites.net
    DNS-->>Client: CNAME app.privatelink.azurewebsites.net
    Client->>Zone: Resolve app.privatelink.azurewebsites.net
    Zone-->>Client: A record 10.x.x.x
    Client->>PE: Connect to private IP
    PE->>App: Forward over Azure backbone
```

### Outbound SNAT and connection planning

Outbound connections consume SNAT ports. High churn or poor connection reuse can cause intermittent failures.

Common symptoms:

- Sporadic outbound timeout spikes
- Dependency connection resets under burst load
- Recovery after traffic drop

Mitigations:

- Reuse outbound connections
- Use connection pooling in dependency clients
- Consider NAT Gateway with VNet integration for larger outbound capacity

### Hybrid connectivity

To reach on-premises or cross-network systems:

- VNet integration + VPN/ExpressRoute for full network extension
- Hybrid connections for simpler TCP scenarios

Choose based on latency, throughput, protocol support, and operational ownership.

### CLI examples for networking configuration

Show current network-related app configuration:

```bash
az webapp show \
    --resource-group "$RG" \
    --name "$APP_NAME" \
    --query "{defaultHostName:defaultHostName, httpsOnly:httpsOnly, hostNames:hostNames}" \
    --output json
```

| Flag | Description |
|---|---|
| `--resource-group "$RG"` | Reads the web app from the specified resource group. |
| `--name "$APP_NAME"` | Selects the app whose current hostname and HTTPS settings you want to inspect. |
| `--query "{defaultHostName:defaultHostName, httpsOnly:httpsOnly, hostNames:hostNames}"` | Returns the default Azure hostname, the HTTPS-only toggle, and the full hostname bindings list. |
| `--output json` | Formats the selected networking-related properties as JSON. |

Add access restriction rule:

```bash
az webapp config access-restriction add \
    --resource-group "$RG" \
    --name "$APP_NAME" \
    --rule-name "allow-corp" \
    --action Allow \
    --ip-address "203.0.113.0/24" \
    --priority 100
```

| Flag | Description |
|---|---|
| `--resource-group "$RG"` | Applies the new rule to the app in the target resource group. |
| `--name "$APP_NAME"` | Chooses the web app whose inbound access policy will change. |
| `--rule-name "allow-corp"` | Assigns a readable name to the access restriction entry. |
| `--action Allow` | Makes the rule permit matching traffic instead of denying it. |
| `--ip-address "203.0.113.0/24"` | Matches requests originating from that public CIDR range. |
| `--priority 100` | Evaluates this rule before any lower-precedence rules with larger priority numbers. |

List access restriction rules:

```bash
az webapp config access-restriction show \
    --resource-group "$RG" \
    --name "$APP_NAME" \
    --output table
```

| Flag | Description |
|---|---|
| `--resource-group "$RG"` | Reads the app's access restriction document from the target resource group. |
| `--name "$APP_NAME"` | Selects the app whose allow and deny rules you want to review. |
| `--output table` | Renders the restriction settings in a compact human-readable table for quick checks. |

Create private endpoint (conceptual example):

```bash
az network private-endpoint create \
    --resource-group "$RG" \
    --name "$PE_NAME" \
    --vnet-name "$VNET_NAME" \
    --subnet "$SUBNET_NAME" \
    --private-connection-resource-id "$APP_RESOURCE_ID" \
    --group-id "sites" \
    --connection-name "$PE_CONNECTION_NAME"
```

| Flag | Description |
|---|---|
| `--resource-group "$RG"` | Creates the private endpoint resource in the specified resource group. |
| `--name "$PE_NAME"` | Names the private endpoint ARM resource being created. |
| `--vnet-name "$VNET_NAME"` | Places the endpoint inside the chosen virtual network. |
| `--subnet "$SUBNET_NAME"` | Uses the specific subnet that will supply the endpoint's private IP. |
| `--private-connection-resource-id "$APP_RESOURCE_ID"` | Connects the endpoint to the target App Service resource by its ARM resource ID. |
| `--group-id "sites"` | Targets the App Service `sites` subresource so the private endpoint fronts the app site. |
| `--connection-name "$PE_CONNECTION_NAME"` | Sets the name of the private link connection object shown on both sides of the approval flow. |

Example output snippet (PII masked):

<!-- Verified: real az CLI output from koreacentral, 2026-05-01 -->
```json
{
  "customDnsConfigs": [
    {
      "fqdn": "app-<masked>.azurewebsites.net",
      "ipAddresses": [
        "192.0.2.4"
      ]
    },
    {
      "fqdn": "app-<masked>.scm.azurewebsites.net",
      "ipAddresses": [
        "192.0.2.4"
      ]
    }
  ],
  "id": "/subscriptions/<subscription-id>/resourceGroups/rg-<masked>/providers/Microsoft.Network/privateEndpoints/pe-<masked>",
  "name": "pe-<masked>",
  "provisioningState": "Succeeded"
}
```

### IP address behavior and lifecycle

Understanding when and why IP addresses change is critical for firewall allowlists, DNS records, and downstream dependency configurations.

#### Outbound IP addresses

App Service assigns a set of outbound IPs shared within the scale unit. Two fields are relevant:

| Field | Description | When to use |
|---|---|---|
| `outboundIpAddresses` | Currently active outbound IPs | Current state only — not safe for allowlists |
| `possibleOutboundIpAddresses` | The currently reported set of all possible outbound IPs on plans that return it (Basic through PremiumV3 report a stable listed set; the reported set can increase over time if App Service adds new tiers or options) | **Use this for firewall allowlists on those tiers** |

!!! warning "Premium V4 has no stable outbound IP set"
    The **Premium V4** tier does not provide a stable set of outbound IP addresses: this is intentional platform behavior, not a defect. The portal shows **Dynamic** for outbound addresses, and ARM/CLI calls return **empty strings** for both `outboundIpAddresses` and `possibleOutboundIpAddresses`. An allowlist built from an empty `possibleOutboundIpAddresses` response is not a stable set, it is an empty one, and will break outbound dependencies. If a Premium V4 app needs a predictable outbound IP, attach a [NAT Gateway](https://learn.microsoft.com/en-us/azure/app-service/networking/nat-gateway-integration) to the integration subnet instead of allowlisting this property — this requires regional VNet integration, all internet-bound application and configuration traffic routed through that integration, and the NAT Gateway associated with the integration subnet (see [Outbound IP behavior with VNet Integration](#outbound-ip-behavior-with-vnet-integration) below). See [Outbound IPs in Platform limits](../reference/platform-limits.md#networking-and-connections) for the summary.

Query both fields:

```bash
az webapp show \
    --resource-group "$RG" \
    --name "$APP_NAME" \
    --query "{active:outboundIpAddresses, possible:possibleOutboundIpAddresses}" \
    --output json
```

Example output (PII masked):

| Output field | Meaning | Operational use |
|---|---|---|
| `active` | Currently in-use outbound IPs on this plan | Diagnostic snapshot only — do **not** allowlist |
| `possible` | Full candidate set the plan could rotate through (empty string on Premium V4) | Union of active+possible is the correct allowlist on plans that return it |

<!-- Verified: real az CLI output from koreacentral, 2026-05-01; IP values redacted 2026-07-04 -->
```json
{
  "active": "<13 outbound IPv4 addresses; run the command above to retrieve current values>",
  "possible": "<31 additional outbound IPv4 addresses; the union of active + possible is the full allowlist candidate set>"
}
```

!!! warning "Outbound IPs change under these conditions"
    - Scale up or scale down (App Service Plan SKU change)
    - App Service Plan migration to a different scale unit or region
    - Enabling or disabling VNet Integration
    - Platform-side infrastructure updates

    Always allowlist all addresses from `possibleOutboundIpAddresses`, not just the currently active set — except on **Premium V4**, where this property is an empty string by design and a stable outbound address requires a NAT Gateway (see the warning above).

#### Outbound VNet routing properties

Which outbound traffic enters the integration subnet is controlled by routing properties on the site resource, not only by an app setting. **[Documented]** Microsoft Learn recommends `outboundVnetRouting.allTraffic` for routing all traffic, because it can be audited with a built-in policy. The legacy `vnetRouteAllEnabled` site setting and the `WEBSITE_VNET_ROUTE_ALL` app setting (which configure application routing) are **still supported** for backward compatibility, so existing configurations that use them are not wrong.

| Property (`properties.outboundVnetRouting.*`) | Routes through the integration | Legacy equivalent that is still supported |
| :--- | :--- | :--- |
| `allTraffic` (recommended) | All outbound traffic: application traffic and configuration traffic (image pulls, content share, backups, managed identity token acquisition). | none as a single setting: the legacy route-all flags configure application routing only, and configuration routing had its own legacy settings (rows below) |
| `applicationTraffic` | Only traffic your app generates after it starts; configuration traffic keeps using the public route unless set individually. The portal's **Outbound internet traffic** checkbox sets this property. | `vnetRouteAllEnabled`, `WEBSITE_VNET_ROUTE_ALL` (Learn describes the app setting as the way to configure application routing; the ARM reference says the property was previously called `VnetRouteAllEnabled`) |
| `imagePullTraffic` | Container image pulls. | `vnetImagePullEnabled`, `WEBSITE_PULL_IMAGE_OVER_VNET=true` |
| `contentShareTraffic` | Content share access. Firewalls and NSGs on the subnet must allow ports 443 and 445. | `vnetContentShareEnabled`, `WEBSITE_CONTENTOVERVNET=1` |
| `backupRestoreTraffic` | Backup and restore traffic. Database backup is not supported over the integration. | `vnetBackupRestoreEnabled` |
| `managedIdentityTraffic` | Requests to acquire Microsoft Entra tokens for managed identities. | none documented |

`allTraffic=true` already routes all configuration traffic, so the individual configuration properties are needed only when you want application traffic plus selected configuration components. The legacy route-all flags alone do not route configuration traffic. When both a site property and an app setting exist, the site property overrides the app setting. The portal cannot set `allTraffic`; use the Azure CLI or an ARM/Bicep template. For a Linux app that pulls its image or reads its content share over the VNet, set the matching property or `allTraffic`; the storage-specific consequences are in [Storage connectivity](storage-connectivity.md#layer-2-routing), and the operational procedure is in [Networking operations](../operations/networking.md).

To inspect what a site declares, read the unprojected resource at an API version that includes the properties (the ARM reference lists them under `2025-03-01`) and look at `properties.outboundVnetRouting` and the legacy `vnetRouteAllEnabled`:

```bash
az resource show \
  --ids "$APP_RESOURCE_ID" \
  --api-version 2025-03-01 \
  --output json
```

| Command/Parameter | Purpose |
|---|---|
| `az resource show` | Reads the site resource without changing it. |
| `--ids "$APP_RESOURCE_ID"` | Selects the exact production site or slot resource ID. |
| `--api-version 2025-03-01` | Pins an API version that defines `outboundVnetRouting`, and records which version produced the answer. |
| `--output json` | Returns the full structure so an absent property is visible as absent. |

An absent property is **UNKNOWN**, not `false`: an older API version, or a property that was never set, returns no value, and a projection can invent a null.

**What the property proves.** It states the routing the site is *configured* to apply. It does not prove that a name resolves to the expected address, that a Network Security Group, route table or firewall allows the destination, which source IP a destination sees (see below), or that a private endpoint is reachable. Prove those separately: the DNS answer as the app resolves it, the effective routes and policies on the integration subnet, and a connection test from the app. The existing playbooks cover them: [SNAT or application issue](../troubleshooting/playbooks/outbound-network/snat-or-application-issue.md), [DNS resolution for VNet-integrated apps](../troubleshooting/playbooks/outbound-network/dns-resolution-vnet-integrated-app-service.md) and [private endpoint custom DNS and route confusion](../troubleshooting/playbooks/outbound-network/private-endpoint-custom-dns-route-confusion.md).

**Evidence that contradicts a naive reading.** With all-traffic routing off, private (RFC 1918) traffic and traffic to service endpoints configured on the integration subnet still enter the virtual network, so a private destination can work while the property is `false`. With it on, traffic is subject to network routing only if it is actually sent through the integration, and for public internet egress the source IP does not change unless a NAT gateway or firewall performs it (next section). Inbound private endpoints, VNet egress, a NAT gateway or firewall path and service endpoints are four different mechanisms: enabling one does not establish another.

#### Outbound IP behavior with VNet Integration

When routing of all outbound internet traffic is enabled (application routing: `outboundVnetRouting.applicationTraffic` or the legacy `WEBSITE_VNET_ROUTE_ALL=1` that Learn still supports, or `outboundVnetRouting.allTraffic`, which also routes configuration traffic; "Route All"), outbound traffic is **routed** into the delegated integration subnet, where it becomes subject to the subnet's NSGs and route tables. Routing alone does **not** change your app's source IP for public internet egress. Per Microsoft Learn, when outbound internet traffic routing is enabled, the source address of outbound traffic for public internet egress is still one of the IPs listed in the app's properties (`possibleOutboundIpAddresses`) — unless a service that performs SNAT sits in the path. For a VM or private endpoint in the integrated or peered virtual network, the outbound address is instead an address from the integration subnet, regardless of tier. The public-egress stable-set behavior applies to plans that return a stable listed set (Basic through PremiumV3); on **Premium V4**, `possibleOutboundIpAddresses` is empty and there is no listed set to fall back to, so a NAT Gateway or a firewall/NVA path configured to SNAT through a known public IP is the only way to get a deterministic source IP for public egress:

| Egress configuration | Effective source IP seen by the destination |
|---|---|
| VNet Integration + Route All, no NAT Gateway or firewall, public internet destination (plans that return a stable listed set) | Still one of the app's platform outbound IPs (`possibleOutboundIpAddresses`) |
| VNet Integration + Route All, no NAT Gateway or firewall, public internet destination (Premium V4) | Dynamic and not enumerable; `possibleOutboundIpAddresses` returns empty, so there is no stable set to allowlist |
| VNet Integration, any tier, destination is a VM or private endpoint in the integrated or peered virtual network | An address from the integration subnet |
| VNet Integration + NAT Gateway on the integration subnet (public internet destination) | The NAT Gateway's public IP |
| VNet Integration + route table (UDR) forcing traffic through a firewall/NVA configured to SNAT through a known public IP | The firewall/NVA's public IP |

!!! warning "Route All does not, by itself, give you a dedicated egress IP"
    A common misconception is that enabling Route All makes traffic exit from a single "subnet NAT IP". It does not. The subnet has no NAT IP unless you explicitly attach a [NAT Gateway](https://learn.microsoft.com/en-us/azure/app-service/networking/nat-gateway-integration), which requires regional VNet integration, all internet-bound application and configuration traffic routed through that integration, and the NAT Gateway associated with the integration subnet. On plans that return a stable listed set (Basic through PremiumV3), without a NAT Gateway or a firewall/NVA configured to SNAT through a known public IP, the destination still sees one of the app's `possibleOutboundIpAddresses` for public internet egress — a routed firewall or NVA does not necessarily perform SNAT. On **Premium V4** there is no listed set to fall back to — a NAT Gateway (or a firewall/NVA on a UDR path, configured to SNAT through a known public IP) is required for any deterministic egress IP. A VM or private endpoint in the integrated or peered virtual network always sees an integration-subnet address, regardless of tier or NAT Gateway.

##### Portal view: NAT Gateway configuration

[[[ shot("platform--networking--02-nat-gateway-config") ]]]

A NAT Gateway is the managed Azure egress option for giving a VNet-integrated app a deterministic outbound IP for public internet egress (a firewall/NVA reached via a UDR, configured to SNAT through a known public IP — the last row of the table above — is another). Using it requires regional VNet integration, all internet-bound application and configuration traffic routed through that integration, and the NAT Gateway associated with the integration subnet. The **Public IP addresses** count in the Essentials panel is the pool that outbound traffic is SNATed through — those addresses (not `possibleOutboundIpAddresses`) are what a downstream firewall sees once the integration **Subnets** are associated to the gateway via **Configure networking**. Confirm both the associated subnet and the attached public IP address (or addresses) here before allowlisting the NAT Gateway's IP downstream.

```bash
# Check current VNet integration state
az webapp vnet-integration list \
    --resource-group "$RG" \
    --name "$APP_NAME" \
    --output json
```

| Flag | Description |
|---|---|
| `--resource-group "$RG"` | Reads VNet integration bindings for apps in the specified resource group. |
| `--name "$APP_NAME"` | Selects the app whose current integration subnet attachments you want to inspect. |
| `--output json` | Returns the full integration objects, including subnet resource IDs, in JSON. |

Example output:

<!-- Verified: real az CLI output from koreacentral, 2026-05-01 -->
```json
[
  {
    "name": "snet-integration",
    "vnetResourceId": "/subscriptions/<subscription-id>/resourceGroups/rg-<masked>/providers/Microsoft.Network/virtualNetworks/vnet-net-test/subnets/snet-integration",
    "isSwift": null
  }
]
```

Because Route All by itself does not change the source IP for public internet egress, downstream firewalls on plans that return a stable listed set (Basic–PremiumV3) that already allowlist the app's `possibleOutboundIpAddresses` keep working after you enable integration. You only need to change an allowlist when you add a **NAT Gateway** or route through a **firewall/NVA configured to SNAT through a known public IP** — in that case, allowlist that service's outbound IP instead. On **Premium V4**, there is no `possibleOutboundIpAddresses` set to allowlist in the first place, so a NAT Gateway (requiring regional VNet integration, all internet-bound traffic routed through that integration, and the gateway associated with the integration subnet) or firewall path is required before any downstream allowlist can be built. A VM or private endpoint in the integrated or peered virtual network always sees an integration-subnet address and needs its own allowlist entry for that subnet, independent of tier.

!!! tip "Reaching a firewalled Azure Storage account"
    Route All plus a Storage firewall is a frequent failure mode: per Microsoft Learn, connectivity to global Azure Storage can fail for VNet-integrated apps when Route All is enabled and the app does **not** use service endpoints, private endpoints, or UDRs — traffic falls back to the default internet route, which the Storage firewall then blocks. Prefer a **private endpoint** (or a service endpoint on the integration subnet) over IP allowlisting. See [App Service to Azure Storage connectivity](storage-connectivity.md) for the full decision model.

#### Inbound IP addresses and Private Endpoint

By default, the app's inbound IP is shared and public. When a Private Endpoint is created, the app is assigned a **private IP from the endpoint subnet**. The public endpoint continues to exist but can be blocked via access restrictions.

Query the inbound IP:

```bash
az webapp show \
    --resource-group "$RG" \
    --name "$APP_NAME" \
    --query "inboundIpAddress" \
    --output tsv
```

| Flag | Description |
|---|---|
| `--resource-group "$RG"` | Queries the web app from the specified resource group. |
| `--name "$APP_NAME"` | Selects the app whose currently assigned public inbound IP you want to print. |
| `--query "inboundIpAddress"` | Extracts only the top-level `inboundIpAddress` property from the web app resource. |
| `--output tsv` | Prints just the IP value with no JSON wrapper so it is easy to paste into diagnostics or scripts. |

Query Private Endpoint assigned IP:

```bash
az network private-endpoint show \
    --resource-group "$RG" \
    --name "pe-$APP_NAME" \
    --query "customDnsConfigs[0].ipAddresses" \
    --output json
```

| Flag | Description |
|---|---|
| `--resource-group "$RG"` | Reads the private endpoint resource from the selected resource group. |
| `--name "pe-$APP_NAME"` | Targets the named private endpoint associated with the app. |
| `--query "customDnsConfigs[0].ipAddresses"` | Returns the `ipAddresses` array from the first `customDnsConfigs` entry so you can see the private IPs exposed by that DNS config block. |
| `--output json` | Keeps the returned IP list in JSON array form. |

Example output:

<!-- Verified: real az CLI output from koreacentral, 2026-05-01 -->
```json
[
  "192.0.2.4"
]
```

!!! warning "A Private Endpoint and public access are separate settings"
    A Private Endpoint adds a private inbound path. Whether the default endpoint is still reachable depends on the raw `publicNetworkAccess` value, whether a private endpoint exists, and the main and SCM access restrictions. When the property is unset and a private endpoint exists, the documented default is disabled; an explicit `Enabled` value keeps default-endpoint access on. To intend private-only access:

    1. Create the Private Endpoint and validate DNS, route and TLS from the actual private clients.
    2. Record the raw `publicNetworkAccess` value, then set it deliberately through your change process. A `Deny All` access restriction rule is a different mechanism: it applies only to default-endpoint traffic, because site rules are not evaluated for private endpoint traffic.
    3. Verify main and SCM separately, including a negative control against the default endpoint.

    See [Private Endpoint and Access Restriction Decisions](../troubleshooting/playbooks/private-endpoint-access-restrictions.md) for the decision matrix and a staged cutover.

### Troubleshooting matrix

| Symptom | Likely Cause | Validation Path |
|---|---|---|
| Public clients blocked unexpectedly | Restriction rule precedence | Review priorities/actions |
| Private endpoint unreachable | DNS zone/link issue | Verify CNAME/A resolution in VNet |
| App cannot reach private DB | Missing VNet integration route | Validate subnet/delegation/NSG |
| Intermittent outbound timeouts | SNAT exhaustion | Inspect connection reuse + outbound metrics |

## Advanced Topics

### Zero-trust ingress pattern

Use private endpoint + strict access restrictions + identity-aware upstream gateway for layered controls.

### Route-all outbound strategy

In some designs, all outbound flows through controlled network paths for inspection and policy enforcement. Validate latency impact before broad rollout.

### Multi-environment DNS governance

Separate private DNS zones by environment when strict isolation is required, and document naming conventions to prevent resolution drift.

### Networking readiness checklist

- Inbound path explicitly documented (public/private)
- Access restrictions tested from allowed/denied sources
- Private DNS resolution validated in each subnet
- Outbound dependency inventory mapped to route path
- Alerting enabled for connectivity failures

## Language-Specific Details

For language-specific implementation details, see:
- [Node.js Guide](../language-guides/nodejs/index.md)
- [Python Guide](../language-guides/python/index.md)
- [Java Guide](../language-guides/java/index.md)
- [.NET Guide](../language-guides/dotnet/index.md)

## See Also

- [How App Service Works](./architecture/index.md)
- [Request Lifecycle](./request-lifecycle.md)
- [Scaling](./scaling.md)
- [Resource Relationships](./resource-relationships.md)
- [App Service to Azure Storage connectivity](./storage-connectivity.md)

## Sources

- [App Service networking features (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/app-service/networking-features)
- [VNet integration overview (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/app-service/overview-vnet-integration)
- [NAT gateway integration (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/app-service/networking/nat-gateway-integration)
