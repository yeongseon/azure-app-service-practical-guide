---
content_sources:
  diagrams:
    - id: diagram-1
      type: flowchart
      source: mslearn-adapted
      mslearn_url: https://learn.microsoft.com/en-us/azure/app-service/configure-common
    - id: diagram-2
      type: flowchart
      source: mslearn-adapted
      mslearn_url: https://learn.microsoft.com/en-us/azure/app-service/configure-common
---
# 03. Configuration

**Time estimate: 20 minutes**

Manage environment variables, secrets, and identity for your Node.js application in Azure.

!!! info "Infrastructure Context"
    **Service**: App Service (Linux, Standard S1) | **Network**: VNet integrated | **VNet**: ✅

    This tutorial assumes a production-ready App Service deployment with VNet integration, private endpoints for backend services, and managed identity for authentication.

<!-- diagram-id: diagram-1 -->
```mermaid
flowchart TD
    INET[Internet] -->|HTTPS| WA["Web App\nApp Service S1\nLinux Node 24 LTS"]

    subgraph VNET["VNet 10.0.0.0/16"]
        subgraph INT_SUB["Integration Subnet 10.0.1.0/24\nDelegation: Microsoft.Web/serverFarms"]
            WA
        end
        subgraph PE_SUB["Private Endpoint Subnet 10.0.2.0/24"]
            PE_KV[PE: Key Vault]
            PE_SQL[PE: Azure SQL]
            PE_ST[PE: Storage]
        end
    end

    PE_KV --> KV[Key Vault]
    PE_SQL --> SQL[Azure SQL]
    PE_ST --> ST[Storage Account]

    subgraph DNS[Private DNS Zones]
        DNS_KV[privatelink.vaultcore.azure.net]
        DNS_SQL[privatelink.database.windows.net]
        DNS_ST[privatelink.blob.core.windows.net]
    end

    PE_KV -.-> DNS_KV
    PE_SQL -.-> DNS_SQL
    PE_ST -.-> DNS_ST

    WA -.->|System-Assigned MI| ENTRA[Microsoft Entra ID]
    WA --> AI[Application Insights]

    style WA fill:#0078d4,color:#fff
    style VNET fill:#E8F5E9,stroke:#4CAF50
    style DNS fill:#E3F2FD
```

<!-- diagram-id: diagram-2 -->
```mermaid
flowchart TD
    A[Define config needs] --> B[Set App Settings]
    B --> C[Set Connection Strings]
    C --> D[Enable Managed Identity]
    D --> E[Mark slot-sticky values]
    E --> F[Verify via /info and logs]
```

## Prerequisites

- Application deployed to Azure ([02. Deploy Application](./02-first-deploy.md))
- Azure CLI logged in and source loaded: `source infra/.deploy-output.env`

## What you'll learn

- How to manage Application Settings (standard environment variables)
- How to use typed Connection Strings for databases
- Managed Identity basics for passwordless access
- Slot-sticky settings for multi-environment deployments

## App Settings (Standard Environment Variables)

In App Service, Application Settings are injected into your Node.js app as standard environment variables available via `process.env`.

### List Current Settings
```bash
az webapp config appsettings list \
  --resource-group $RG \
  --name $APP_NAME \
  --query "[].{name:name,slotSetting:slotSetting}" \
  --output table
```

| Command/Code | Purpose |
|--------------|---------|
| `az webapp config appsettings list` | Lists the current App Service application settings |
| `--query "[].{name:name,slotSetting:slotSetting}"` | Projects only the setting name and slot-sticky flag, excluding the `value` field so connection strings, keys, and tokens never print |
| `--output table` | Formats the name/slotSetting projection as a table for quick scanning |

!!! note "Historical capture used `--output table` without `--query`"
    The dated capture below reproduces an earlier, unprojected `az webapp config appsettings list --resource-group $RG --name $APP_NAME --output table` run from 2026-05-01. Its `Value` column is non-secret (`NODE_ENV`, `LOG_LEVEL`, `TELEMETRY_MODE`, and similar build/runtime flags), and the output is preserved verbatim as dated evidence rather than rewritten. For any new run, use the projected command above, which never prints the `value` field.

**Example output (historical, unprojected capture):**
<!-- Verified: real az CLI output from koreacentral, 2026-05-01 -->
```
Name                                SlotSetting    Value
----------------------------------  -------------  ----------
NODE_ENV                            False          production
LOG_LEVEL                           False          info
TELEMETRY_MODE                      False          basic
SCM_DO_BUILD_DURING_DEPLOYMENT      False          true
WEBSITE_NODE_DEFAULT_VERSION        False          ~20
WEBSITE_HTTPLOGGING_RETENTION_DAYS  False          7
```

!!! note "`~20` is the captured value, not the current one"
    This output was captured on 2026-05-01, before this guide moved to Node 24.
    Following the tutorial today provisions `NODE|24-lts`, so the same command now
    reports `~24`. The capture is kept verbatim rather than rewritten, because it is
    dated evidence of a real run.

### Add or Update Settings
```bash
az webapp config appsettings set \
  --resource-group $RG \
  --name $APP_NAME \
  --settings LOG_LEVEL=debug CUSTOM_VAR=value \
  --output json
```

| Command/Code | Purpose |
|--------------|---------|
| `az webapp config appsettings set ...` | Adds or updates application settings for the web app |
| `LOG_LEVEL=debug` | Raises the application log verbosity |
| `CUSTOM_VAR=value` | Demonstrates storing a custom environment variable |

### Verification
After setting a value, it should be reflected in the app's environment. You can verify this by checking the `/info` endpoint of the sample app if available, or using Log Stream to see logs influenced by these settings.

## Connection Strings (Typed Secrets)

Connection Strings are similar to App Settings but allow for specific types (SQLServer, MySQL, etc.). These are exposed as environment variables with a prefix.

```bash
az webapp config connection-string set \
  --resource-group $RG \
  --name $APP_NAME \
  --connection-string-type Custom \
  --settings DATABASE_URL="mongodb://example.com" \
  --output json
```

| Command/Code | Purpose |
|--------------|---------|
| `az webapp config connection-string set ...` | Creates or updates a typed connection string in App Service |
| `--connection-string-type Custom` | Stores the connection string as a custom value |
| `DATABASE_URL="mongodb://example.com"` | Sets the sample database connection string value |

In Node.js, this is accessed as `process.env.CUSTOMCONNSTR_DATABASE_URL`.

## Managed Identity Basics

Instead of storing database passwords or API keys in App Settings, you can use **System Assigned Managed Identity** to give your application its own identity in Azure AD (Entra ID).

### Enable Managed Identity
```bash
az webapp identity assign \
  --resource-group $RG \
  --name $APP_NAME \
  --output json
```

| Command/Code | Purpose |
|--------------|---------|
| `az webapp identity assign ... --output json` | Enables a system-assigned managed identity and returns its details |

For detailed security setup and authentication, see [Security & Authentication (Easy Auth)](../../../operations/security.md).

## Slot-Sticky Settings

Deployment Slots (e.g., `production` vs `staging`) often require different configurations (e.g., pointing to a development database).

- **Standard Setting**: Swaps along with the code.
- **Slot-Sticky Setting**: Stays with the slot during a swap.

### Create a Slot-Sticky Setting
```bash
az webapp config appsettings set \
  --resource-group $RG \
  --name $APP_NAME \
  --slot-settings \
    ENVIRONMENT_NAME=production \
  --output json
```

| Command/Code | Purpose |
|--------------|---------|
| `az webapp config appsettings set ... --slot-settings ...` | Creates settings that stay with the slot during swaps |
| `ENVIRONMENT_NAME=production` | Stores an environment-specific slot-sticky value |

## Verification

1. **Check values** in the [Azure Portal](https://portal.azure.com) under your App Service → Configuration.
2. **Restart the app** after significant configuration changes to ensure they are picked up:
   ```bash
   az webapp restart --name $APP_NAME --resource-group $RG --output json
   ```

   | Command/Code | Purpose |
   |--------------|---------|
   | `az webapp restart --name $APP_NAME --resource-group $RG --output json` | Restarts the web app so configuration changes are fully applied |

## Next Steps

- [04. Logging & Monitoring](./04-logging-monitoring.md) - Track your app's health and performance.
- [Security Operations](../../../operations/security.md) - Go deeper into authentication and managed identity.

---

## Advanced Options

!!! info "Coming Soon"
    - Key Vault Integration for secrets
    - App Configuration service for dynamic settings
- [Contribute](https://github.com/yeongseon/azure-app-service-practical-guide/issues)

## Run It in the Portal

#### Portal view: Configuration > General settings blade (Portal counterpart to `az webapp config set`)

[[[ shot("best-practices--production-baseline--01-configuration-general") ]]]

Purpose: Show where the platform settings discussed in this section are reviewed and changed.

Look for: `FTP state`, `HTTP version`, `Always on`, `HTTPS only`, and `Minimum Inbound TLS Version`.

Expected result: This capture shows `FTPS only`, `Always on` and `HTTPS only` cleared, and minimum TLS `1.2`; compare each value with the setting this page recommends.

The `Configuration > General settings` blade is the Portal verification surface for the `az webapp config set` steps in this Node.js tutorial. In the visible Platform settings list, `HTTPS only`, `Always on`, `WebJobs runtime`, `Session affinity`, and `Minimum Inbound TLS Version` are the same runtime controls you configure from the CLI. This screenshot also makes the default state concrete: `Always on` and `HTTPS only` are both unchecked here, so you should not assume production-ready defaults after `az webapp up` first creates the Express app. Use this blade after the CLI steps to confirm the runtime settings applied to the Node.js app.

## See Also
- [Security Operations](../../../operations/security.md)

## Sources
- [Azure App Configuration documentation](https://learn.microsoft.com/en-us/azure/azure-app-configuration/overview)
- [Configure app settings in App Service (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/app-service/configure-common)
