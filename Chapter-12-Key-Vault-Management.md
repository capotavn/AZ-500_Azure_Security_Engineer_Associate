# Chapter 12: Azure Key Vault - Secrets, Keys & Certificates

## 📋 Overview

Azure Key Vault is a cloud service for securely storing and accessing secrets, keys, and certificates. This chapter covers Key Vault architecture, implementation, access control, and best practices for secure credential management.

---

## 🎯 Learning Objectives

- Understand Azure Key Vault architecture and types
- Create and configure Key Vaults
- Manage secrets, keys, and certificates
- Implement Key Vault access policies and RBAC
- Configure Key Vault networking and firewall
- Enable Key Vault monitoring and auditing
- Integrate Key Vault with Azure services
- Implement Key Vault backup and recovery

---

## 🔐 Azure Key Vault Overview

### What is Key Vault?

A centralized cloud service to:
- **Secrets Management** - Store passwords, connection strings, API keys
- **Key Management** - Create and control encryption keys
- **Certificate Management** - Provision, manage, and deploy SSL/TLS certificates

### Key Vault Types

| Type | Purpose | Use Case |
|------|---------|----------|
| **Standard** | Software-protected keys | General use, cost-effective |
| **Premium** | Hardware Security Module (HSM) protected | Compliance requirements, extra security |

### Key Vault Components

```
Azure Key Vault
├── Secrets
│   ├── Password
│   ├── Connection String
│   ├── API Key
│   └── Token
├── Keys
│   ├── RSA Keys (2048, 3072, 4096-bit)
│   ├── EC Keys (P-256, P-384, P-521)
│   └── Symmetric Keys (256-bit)
└── Certificates
    ├── Self-signed
    ├── CA-issued
    └── Integrated (Let's Encrypt, DigiCert, GlobalSign)
```

---

## 🏗️ Key Vault Architecture

### Logical Architecture

```
┌────────────────────────────────────────────┐
│         Azure Active Directory              │
│    (Authentication & Authorization)         │
└────────────────┬───────────────────────────┘
                 │
        ┌────────┴────────┐
        │                 │
┌───────▼──────┐  ┌──────▼────────┐
│   Service    │  │     User      │
│  Principal   │  │   Identity    │
└───────┬──────┘  └──────┬────────┘
        │                │
        └────────┬───────┘
                 │
     ┌───────────▼──────────────┐
     │   Key Vault Access       │
     │  (RBAC or Access Policy) │
     └───────────┬──────────────┘
                 │
     ┌───────────▼──────────────┐
     │    Azure Key Vault       │
     │  ┌────────────────────┐  │
     │  │     Secrets        │  │
     │  ├────────────────────┤  │
     │  │       Keys         │  │
     │  ├────────────────────┤  │
     │  │   Certificates     │  │
     │  └────────────────────┘  │
     └──────────────────────────┘
```

### Security Features

**1. Encryption**
- Secrets encrypted at rest
- Keys never leave Key Vault
- FIPS 140-2 validated HSMs (Premium tier)

**2. Access Control**
- Azure AD authentication
- RBAC or Access Policies
- Granular permissions

**3. Networking**
- Service endpoints
- Private endpoints
- Firewall rules

**4. Monitoring**
- Azure Monitor integration
- Diagnostic logs
- Alerts

---

## 🔧 Creating and Configuring Key Vault

### Create Key Vault - Portal

```
Portal Steps:
1. Create a resource → Security → Key Vault
2. Basics:
   ├── Subscription
   ├── Resource group
   ├── Key vault name (globally unique)
   ├── Region
   ├── Pricing tier (Standard or Premium)
   └── Soft delete retention (7-90 days)
3. Access configuration:
   ├── Permission model: 
   │   ├── Vault access policy (legacy)
   │   └── Azure role-based access control (recommended)
   └── Access policies (if selected)
4. Networking:
   ├── Public endpoint (all networks)
   ├── Public endpoint (selected networks)
   └── Private endpoint
5. Review + create
```

### Create Key Vault - PowerShell

```powershell
# Variables
$rgName = "AZ500-KeyVault-RG"
$location = "East US"
$kvName = "az500-kv-$(Get-Random)"

# Create resource group
New-AzResourceGroup -Name $rgName -Location $location

# Create Key Vault with RBAC
New-AzKeyVault `
    -ResourceGroupName $rgName `
    -VaultName $kvName `
    -Location $location `
    -EnableRbacAuthorization `
    -EnablePurgeProtection `
    -EnableSoftDelete `
    -SoftDeleteRetentionInDays 90

# Create Key Vault with Access Policies (legacy)
New-AzKeyVault `
    -ResourceGroupName $rgName `
    -VaultName $kvName `
    -Location $location `
    -EnableSoftDelete `
    -SoftDeleteRetentionInDays 90
```

### Create Key Vault - Azure CLI

```bash
# Variables
RG_NAME="AZ500-KeyVault-RG"
LOCATION="eastus"
KV_NAME="az500-kv-$RANDOM"

# Create resource group
az group create --name $RG_NAME --location $LOCATION

# Create Key Vault with RBAC
az keyvault create \
    --resource-group $RG_NAME \
    --name $KV_NAME \
    --location $LOCATION \
    --enable-rbac-authorization true \
    --enable-purge-protection true \
    --retention-days 90

# Create Key Vault with Access Policies
az keyvault create \
    --resource-group $RG_NAME \
    --name $KV_NAME \
    --location $LOCATION \
    --enable-soft-delete true \
    --retention-days 90
```

### Key Vault Properties

**Important Settings:**

| Property | Description | Recommendation |
|----------|-------------|----------------|
| **Soft Delete** | Retain deleted items | ✅ Enable (90 days) |
| **Purge Protection** | Prevent permanent deletion | ✅ Enable for production |
| **Enable RBAC** | Use Azure RBAC instead of access policies | ✅ Recommended |
| **Public Access** | Allow internet access | Configure firewall |
| **Private Endpoint** | VNet integration | ✅ For sensitive workloads |

---

## 🔑 Managing Secrets

### What are Secrets?

Secrets are **sensitive string values** stored securely:
- Passwords
- Connection strings
- API keys
- SAS tokens
- OAuth tokens

### Secret Operations

**Create Secret - PowerShell:**
```powershell
# Set secret
$secretValue = ConvertTo-SecureString "MyP@ssw0rd!" -AsPlainText -Force
Set-AzKeyVaultSecret `
    -VaultName $kvName `
    -Name "DatabasePassword" `
    -SecretValue $secretValue

# Get secret
$secret = Get-AzKeyVaultSecret `
    -VaultName $kvName `
    -Name "DatabasePassword"

# Get secret value (plain text)
$secretValue = Get-AzKeyVaultSecret `
    -VaultName $kvName `
    -Name "DatabasePassword" `
    -AsPlainText

# List all secrets
Get-AzKeyVaultSecret -VaultName $kvName

# Delete secret (soft delete)
Remove-AzKeyVaultSecret `
    -VaultName $kvName `
    -Name "DatabasePassword"

# Recover deleted secret
Undo-AzKeyVaultSecretRemoval `
    -VaultName $kvName `
    -Name "DatabasePassword"
```

**Create Secret - Azure CLI:**
```bash
# Set secret
az keyvault secret set \
    --vault-name $KV_NAME \
    --name "DatabasePassword" \
    --value "MyP@ssw0rd!"

# Get secret
az keyvault secret show \
    --vault-name $KV_NAME \
    --name "DatabasePassword"

# Get secret value only
az keyvault secret show \
    --vault-name $KV_NAME \
    --name "DatabasePassword" \
    --query value -o tsv

# List secrets
az keyvault secret list --vault-name $KV_NAME

# Delete secret
az keyvault secret delete \
    --vault-name $KV_NAME \
    --name "DatabasePassword"

# Recover deleted secret
az keyvault secret recover \
    --vault-name $KV_NAME \
    --name "DatabasePassword"
```

### Secret Versioning

Key Vault **automatically versions** secrets:

```
DatabasePassword
├── Version 1: MyP@ssw0rd!  (2024-01-01)
├── Version 2: NewP@ss123   (2024-06-01) ← Current
└── Version 3: SecureP@ss456 (2025-01-01)
```

**Access specific version:**
```powershell
# Get specific version
Get-AzKeyVaultSecret `
    -VaultName $kvName `
    -Name "DatabasePassword" `
    -Version "abc123def456"
```

### Secret Metadata

**Properties:**
- Content type
- Tags
- Activation date
- Expiration date
- Enabled/Disabled

**Set metadata:**
```powershell
Set-AzKeyVaultSecret `
    -VaultName $kvName `
    -Name "ApiKey" `
    -SecretValue $secretValue `
    -ContentType "application/json" `
    -NotBefore ([datetime]::UtcNow) `
    -Expires ([datetime]::UtcNow.AddYears(1)) `
    -Tag @{Environment="Production"; Owner="SecurityTeam"}
```

---

## 🔐 Managing Keys

### Key Types

| Type | Description | Use Case |
|------|-------------|----------|
| **RSA** | Asymmetric encryption | Digital signatures, TLS/SSL |
| **RSA-HSM** | HSM-protected RSA | High-security requirements |
| **EC** | Elliptic Curve | Smaller keys, same security |
| **EC-HSM** | HSM-protected EC | High-security, smaller keys |

### Key Operations

**Create Key - PowerShell:**
```powershell
# Create RSA key (software-protected)
Add-AzKeyVaultKey `
    -VaultName $kvName `
    -Name "MyEncryptionKey" `
    -Destination Software `
    -KeyType RSA `
    -Size 2048

# Create RSA-HSM key (hardware-protected)
Add-AzKeyVaultKey `
    -VaultName $kvName `
    -Name "MyHSMKey" `
    -Destination HSM `
    -KeyType RSA-HSM `
    -Size 4096

# Create EC key
Add-AzKeyVaultKey `
    -VaultName $kvName `
    -Name "MyECKey" `
    -Destination Software `
    -KeyType EC `
    -CurveName P-256

# Get key
Get-AzKeyVaultKey `
    -VaultName $kvName `
    -Name "MyEncryptionKey"

# Import existing key
$keyFile = "C:\keys\mykey.pfx"
$password = ConvertTo-SecureString "password" -AsPlainText -Force
Add-AzKeyVaultKey `
    -VaultName $kvName `
    -Name "ImportedKey" `
    -KeyFilePath $keyFile `
    -KeyFilePassword $password
```

**Create Key - Azure CLI:**
```bash
# Create RSA key
az keyvault key create \
    --vault-name $KV_NAME \
    --name "MyEncryptionKey" \
    --kty RSA \
    --size 2048

# Create HSM key (requires Premium tier)
az keyvault key create \
    --vault-name $KV_NAME \
    --name "MyHSMKey" \
    --kty RSA-HSM \
    --size 4096

# List keys
az keyvault key list --vault-name $KV_NAME

# Show key
az keyvault key show \
    --vault-name $KV_NAME \
    --name "MyEncryptionKey"
```

### Key Operations (Cryptographic)

**Encrypt/Decrypt:**
```powershell
# Encrypt data
$plaintext = "Sensitive data"
$encrypted = Invoke-AzKeyVaultKeyOperation `
    -Operation Encrypt `
    -Algorithm RSA-OAEP `
    -VaultName $kvName `
    -Name "MyEncryptionKey" `
    -Value ([System.Text.Encoding]::UTF8.GetBytes($plaintext))

# Decrypt data
$decrypted = Invoke-AzKeyVaultKeyOperation `
    -Operation Decrypt `
    -Algorithm RSA-OAEP `
    -VaultName $kvName `
    -Name "MyEncryptionKey" `
    -Value $encrypted.Result
```

**Sign/Verify:**
```powershell
# Sign data
$signature = Invoke-AzKeyVaultKeyOperation `
    -Operation Sign `
    -Algorithm RS256 `
    -VaultName $kvName `
    -Name "MyEncryptionKey" `
    -Value $hash

# Verify signature
$verified = Invoke-AzKeyVaultKeyOperation `
    -Operation Verify `
    -Algorithm RS256 `
    -VaultName $kvName `
    -Name "MyEncryptionKey" `
    -Value $hash `
    -Signature $signature.Result
```

### Key Rotation

**Manual Rotation:**
```powershell
# Create new key version
Add-AzKeyVaultKey `
    -VaultName $kvName `
    -Name "MyEncryptionKey" `
    -Destination Software `
    -KeyType RSA `
    -Size 2048

# This creates a new version, old versions remain accessible
```

**Automated Rotation Policy:**
```powershell
# Set rotation policy
$policy = @{
    ExpiryTime = "P90D"  # 90 days
    RotationTime = "P80D"  # Rotate 10 days before expiry
}

Set-AzKeyVaultKeyRotationPolicy `
    -VaultName $kvName `
    -Name "MyEncryptionKey" `
    -ExpiryTime $policy.ExpiryTime `
    -RotationTime $policy.RotationTime
```

---

## 📜 Managing Certificates

### Certificate Sources

1. **Self-signed** - Testing, internal use
2. **Integrated CA** - DigiCert, GlobalSign, Let's Encrypt
3. **Imported** - From external CA

### Certificate Operations

**Create Self-Signed Certificate:**
```powershell
# Define certificate policy
$policy = New-AzKeyVaultCertificatePolicy `
    -SubjectName "CN=contoso.com" `
    -IssuerName "Self" `
    -ValidityInMonths 12 `
    -ReuseKeyOnRenewal

# Create certificate
Add-AzKeyVaultCertificate `
    -VaultName $kvName `
    -Name "ContosoSSL" `
    -CertificatePolicy $policy
```

**Create Certificate with Integrated CA:**
```powershell
# Configure DigiCert issuer
Set-AzKeyVaultCertificateIssuer `
    -VaultName $kvName `
    -Name "DigiCert" `
    -IssuerProvider "DigiCert" `
    -AccountId "YourAccountId" `
    -ApiKey $apiKey

# Create certificate policy
$policy = New-AzKeyVaultCertificatePolicy `
    -SubjectName "CN=www.contoso.com" `
    -IssuerName "DigiCert" `
    -ValidityInMonths 12 `
    -RenewAtPercentageLifetime 80

# Request certificate
Add-AzKeyVaultCertificate `
    -VaultName $kvName `
    -Name "ContosoProdSSL" `
    -CertificatePolicy $policy
```

**Import Certificate:**
```powershell
# Import PFX certificate
$certPath = "C:\certs\certificate.pfx"
$certPassword = ConvertTo-SecureString "password" -AsPlainText -Force

Import-AzKeyVaultCertificate `
    -VaultName $kvName `
    -Name "ImportedCert" `
    -FilePath $certPath `
    -Password $certPassword
```

**Azure CLI:**
```bash
# Create self-signed certificate
az keyvault certificate create \
    --vault-name $KV_NAME \
    --name "ContosoSSL" \
    --policy "$(az keyvault certificate get-default-policy)"

# Import certificate
az keyvault certificate import \
    --vault-name $KV_NAME \
    --name "ImportedCert" \
    --file certificate.pfx \
    --password "password"
```

### Certificate Auto-Renewal

**Configuration:**
```powershell
$policy = New-AzKeyVaultCertificatePolicy `
    -SubjectName "CN=www.contoso.com" `
    -IssuerName "DigiCert" `
    -ValidityInMonths 12 `
    -RenewAtPercentageLifetime 80 `
    -EmailAtPercentageLifetime 90 `
    -ReuseKeyOnRenewal
```

**Settings:**
- **RenewAtPercentageLifetime** - When to auto-renew (e.g., 80% = 9.6 months)
- **EmailAtPercentageLifetime** - When to send email alert
- **ReuseKeyOnRenewal** - Keep same key or generate new

---

## 🔒 Access Control

### Two Permission Models

**1. Access Policies (Legacy)**
- Key Vault-level permissions
- Per-principal configuration
- Complex to manage at scale

**2. Azure RBAC (Recommended)**
- Consistent with Azure
- Inheritance support
- Easier management

### RBAC Roles for Key Vault

| Role | Permissions | Scope |
|------|-------------|-------|
| **Key Vault Administrator** | Full access to all Key Vault operations | Key Vault |
| **Key Vault Secrets Officer** | Manage secrets (no keys/certs) | Key Vault |
| **Key Vault Secrets User** | Read secrets only | Key Vault |
| **Key Vault Crypto Officer** | Manage keys | Key Vault |
| **Key Vault Crypto User** | Cryptographic operations with keys | Key Vault |
| **Key Vault Certificates Officer** | Manage certificates | Key Vault |
| **Key Vault Reader** | Read metadata (not secret values) | Key Vault |

**Assign RBAC Role:**
```powershell
# Assign Secrets User role
New-AzRoleAssignment `
    -ObjectId <user-or-sp-object-id> `
    -RoleDefinitionName "Key Vault Secrets User" `
    -Scope "/subscriptions/<sub-id>/resourceGroups/<rg>/providers/Microsoft.KeyVault/vaults/<kv-name>"
```

**Azure CLI:**
```bash
# Assign role
az role assignment create \
    --assignee <user-or-sp-object-id> \
    --role "Key Vault Secrets User" \
    --scope "/subscriptions/<sub-id>/resourceGroups/<rg>/providers/Microsoft.KeyVault/vaults/<kv-name>"
```

### Access Policies (If Not Using RBAC)

**Permissions:**
- **Keys:** Get, List, Create, Delete, Encrypt, Decrypt, Sign, Verify, etc.
- **Secrets:** Get, List, Set, Delete
- **Certificates:** Get, List, Create, Delete, Import

**Set Access Policy:**
```powershell
Set-AzKeyVaultAccessPolicy `
    -VaultName $kvName `
    -ObjectId <user-object-id> `
    -PermissionsToSecrets Get,List,Set `
    -PermissionsToKeys Get,List `
    -PermissionsToCertificates Get,List
```

---

## 🌐 Network Security

### Firewall Configuration

**Allow Specific IPs:**
```powershell
# Add firewall rule
Add-AzKeyVaultNetworkRule `
    -VaultName $kvName `
    -IpAddressRange "203.0.113.0/24"

# Add virtual network rule
Add-AzKeyVaultNetworkRule `
    -VaultName $kvName `
    -VirtualNetworkResourceId "/subscriptions/<sub>/resourceGroups/<rg>/providers/Microsoft.Network/virtualNetworks/<vnet>/subnets/<subnet>"

# Set default action
Update-AzKeyVaultNetworkRuleSet `
    -VaultName $kvName `
    -DefaultAction Deny `
    -Bypass AzureServices
```

**Azure CLI:**
```bash
# Add IP rule
az keyvault network-rule add \
    --name $KV_NAME \
    --ip-address "203.0.113.0/24"

# Add VNet rule
az keyvault network-rule add \
    --name $KV_NAME \
    --vnet-name "MyVNet" \
    --subnet "default"

# Update default action
az keyvault update \
    --name $KV_NAME \
    --default-action Deny \
    --bypass AzureServices
```

### Private Endpoint

**Benefits:**
- Private IP in VNet
- No public internet exposure
- Secure connection

**Create Private Endpoint:**
```powershell
# Create private endpoint
$vnet = Get-AzVirtualNetwork -Name "MyVNet" -ResourceGroupName $rgName
$subnet = Get-AzVirtualNetworkSubnetConfig -Name "default" -VirtualNetwork $vnet

$privateEndpoint = New-AzPrivateLinkServiceConnection `
    -Name "KVConnection" `
    -PrivateLinkServiceId "/subscriptions/<sub>/resourceGroups/<rg>/providers/Microsoft.KeyVault/vaults/$kvName" `
    -GroupId "vault"

New-AzPrivateEndpoint `
    -ResourceGroupName $rgName `
    -Name "KVPrivateEndpoint" `
    -Location $location `
    -Subnet $subnet `
    -PrivateLinkServiceConnection $privateEndpoint
```

---

## 📊 Monitoring and Auditing

### Diagnostic Settings

**Enable Logging:**
```powershell
# Create Log Analytics workspace
$workspace = New-AzOperationalInsightsWorkspace `
    -ResourceGroupName $rgName `
    -Name "KV-Logs-Workspace" `
    -Location $location

# Enable diagnostic settings
Set-AzDiagnosticSetting `
    -ResourceId "/subscriptions/<sub>/resourceGroups/<rg>/providers/Microsoft.KeyVault/vaults/$kvName" `
    -Name "KV-Diagnostics" `
    -WorkspaceId $workspace.ResourceId `
    -Enabled $true `
    -Category AuditEvent
```

**Azure CLI:**
```bash
# Create workspace
az monitor log-analytics workspace create \
    --resource-group $RG_NAME \
    --workspace-name "KV-Logs-Workspace"

# Enable diagnostics
az monitor diagnostic-settings create \
    --name "KV-Diagnostics" \
    --resource "/subscriptions/<sub>/resourceGroups/<rg>/providers/Microsoft.KeyVault/vaults/$KV_NAME" \
    --workspace "KV-Logs-Workspace" \
    --logs '[{"category": "AuditEvent", "enabled": true}]'
```

### Log Analytics Queries

**Common KQL Queries:**

```kusto
// All Key Vault operations
AzureDiagnostics
| where ResourceProvider == "MICROSOFT.KEYVAULT"
| order by TimeGenerated desc

// Failed operations
AzureDiagnostics
| where ResourceProvider == "MICROSOFT.KEYVAULT"
| where ResultType != "Success"
| project TimeGenerated, OperationName, CallerIPAddress, ResultType

// Secret access
AzureDiagnostics
| where ResourceProvider == "MICROSOFT.KEYVAULT"
| where OperationName == "SecretGet"
| project TimeGenerated, CallerIPAddress, requestUri_s

// Operations by identity
AzureDiagnostics
| where ResourceProvider == "MICROSOFT.KEYVAULT"
| summarize Count=count() by identity_claim_http_schemas_xmlsoap_org_ws_2005_05_identity_claims_name_s
| order by Count desc
```

### Alerts

**Create Alert Rule:**
```powershell
# Create action group
$actionGroup = New-AzActionGroup `
    -ResourceGroupName $rgName `
    -Name "KV-Alerts" `
    -ShortName "KVAlert" `
    -EmailReceiver -Name "Admin" -EmailAddress "admin@contoso.com"

# Create alert rule for failed access
$condition = New-AzMetricAlertRuleV2Criteria `
    -MetricName "ServiceApiResult" `
    -Operator GreaterThan `
    -Threshold 10 `
    -TimeAggregation Count

New-AzMetricAlertRuleV2 `
    -ResourceGroupName $rgName `
    -Name "KV-FailedAccess" `
    -TargetResourceId "/subscriptions/<sub>/resourceGroups/<rg>/providers/Microsoft.KeyVault/vaults/$kvName" `
    -Condition $condition `
    -ActionGroupId $actionGroup.Id `
    -Severity 2
```

---

## 🔄 Integration with Azure Services

### App Service

**Reference Key Vault Secret:**
```powershell
# Enable managed identity for App Service
Set-AzWebApp `
    -ResourceGroupName $rgName `
    -Name "MyWebApp" `
    -AssignIdentity $true

# Get managed identity object ID
$webapp = Get-AzWebApp -ResourceGroupName $rgName -Name "MyWebApp"
$identityId = $webapp.Identity.PrincipalId

# Grant Key Vault access
Set-AzKeyVaultAccessPolicy `
    -VaultName $kvName `
    -ObjectId $identityId `
    -PermissionsToSecrets Get

# Use in App Settings
$kvReference = "@Microsoft.KeyVault(SecretUri=https://$kvName.vault.azure.net/secrets/DatabasePassword/)"
Set-AzWebApp `
    -ResourceGroupName $rgName `
    -Name "MyWebApp" `
    -AppSettings @{"ConnectionString" = $kvReference}
```

### Azure Functions

**Similar to App Service:**
```
Application Settings:
Key: MySecret
Value: @Microsoft.KeyVault(SecretUri=https://mykv.vault.azure.net/secrets/MySecret/)
```

### Virtual Machines

**Retrieve Secret in PowerShell:**
```powershell
# Authenticate with managed identity
Connect-AzAccount -Identity

# Get secret
$secret = Get-AzKeyVaultSecret `
    -VaultName "MyKeyVault" `
    -Name "MySecret" `
    -AsPlainText

# Use secret
$connectionString = $secret
```

### Azure DevOps

**Use Key Vault in Pipeline:**
```yaml
variables:
  - group: KeyVaultSecrets  # Variable group linked to Key Vault

steps:
- task: AzureKeyVault@2
  inputs:
    azureSubscription: 'MyServiceConnection'
    KeyVaultName: 'MyKeyVault'
    SecretsFilter: '*'
    RunAsPreJob: true
```

---

## 🔄 Backup and Recovery

### Backup

**Backup Secrets:**
```powershell
# Backup individual secret
Backup-AzKeyVaultSecret `
    -VaultName $kvName `
    -Name "DatabasePassword" `
    -OutputFile "C:\backup\secret.blob"

# Backup all secrets
$secrets = Get-AzKeyVaultSecret -VaultName $kvName
foreach ($secret in $secrets) {
    Backup-AzKeyVaultSecret `
        -VaultName $kvName `
        -Name $secret.Name `
        -OutputFile "C:\backup\$($secret.Name).blob"
}
```

**Backup Keys:**
```powershell
Backup-AzKeyVaultKey `
    -VaultName $kvName `
    -Name "MyEncryptionKey" `
    -OutputFile "C:\backup\key.blob"
```

**Backup Certificates:**
```powershell
Backup-AzKeyVaultCertificate `
    -VaultName $kvName `
    -Name "ContosoSSL" `
    -OutputFile "C:\backup\cert.blob"
```

### Restore

**Restore Secrets:**
```powershell
Restore-AzKeyVaultSecret `
    -VaultName $kvName `
    -InputFile "C:\backup\secret.blob"
```

**Restore Keys:**
```powershell
Restore-AzKeyVaultKey `
    -VaultName $kvName `
    -InputFile "C:\backup\key.blob"
```

### Soft Delete & Purge Protection

**Soft Delete:**
- Deleted items retained for 7-90 days
- Can be recovered during retention period

**Purge Protection:**
- Prevents permanent deletion
- Deleted items MUST wait full retention period
- Recommended for production

**Recover Deleted Secret:**
```powershell
# List deleted secrets
Get-AzKeyVaultSecret -VaultName $kvName -InRemovedState

# Recover deleted secret
Undo-AzKeyVaultSecretRemoval `
    -VaultName $kvName `
    -Name "DatabasePassword"

# Purge deleted secret (if purge protection disabled)
Remove-AzKeyVaultSecret `
    -VaultName $kvName `
    -Name "DatabasePassword" `
    -InRemovedState `
    -Force
```

---

## 💡 Exam Tips

### High-Probability Topics

1. ✅ **Key Vault RBAC roles** - Know which role for what task
2. ✅ **Managed Identity integration** - Eliminate credentials in code
3. ✅ **Soft delete & purge protection** - Recovery scenarios
4. ✅ **Private endpoints** - Secure network access
5. ✅ **Certificate management** - Auto-renewal policies
6. ✅ **Key Vault reference syntax** - `@Microsoft.KeyVault(...)`
7. ✅ **HSM vs. software keys** - When to use Premium tier
8. ✅ **Diagnostic logging** - Audit and compliance

### Common Exam Scenarios

**Scenario 1:** "App needs to retrieve database password without storing credentials"
- **Answer:** Managed Identity + Key Vault (assign Secrets User role)

**Scenario 2:** "Prevent permanent deletion of encryption keys"
- **Answer:** Enable Purge Protection on Key Vault

**Scenario 3:** "App Service needs connection string from Key Vault"
- **Answer:** Use Key Vault reference: `@Microsoft.KeyVault(SecretUri=...)`

**Scenario 4:** "Audit all access to secrets"
- **Answer:** Enable diagnostic logging to Log Analytics

**Scenario 5:** "Restrict Key Vault access to specific VNet"
- **Answer:** Configure firewall rules or private endpoint

**Scenario 6:** "Automatically renew SSL certificates"
- **Answer:** Configure certificate policy with integrated CA (DigiCert, etc.)

**Scenario 7:** "Need FIPS 140-2 Level 2 compliant key storage"
- **Answer:** Use Premium tier with HSM-backed keys

**Scenario 8:** "Recover accidentally deleted secret"
- **Answer:** Use soft delete recovery (within retention period)

### Question Traps to Avoid

❌ **Trap:** Thinking secrets are accessible after deletion  
✅ **Reality:** Soft delete retains them; purge protection prevents permanent deletion

❌ **Trap:** Using access policies when RBAC is available  
✅ **Reality:** RBAC is recommended for new Key Vaults

❌ **Trap:** Storing secrets in application code  
✅ **Reality:** Always use Key Vault with managed identity

❌ **Trap:** Forgetting to assign Key Vault permissions  
✅ **Reality:** Managed identity needs explicit RBAC role or access policy

❌ **Trap:** Thinking Standard tier supports HSM keys  
✅ **Reality:** Premium tier required for HSM-backed keys

❌ **Trap:** Exposing Key Vault to public internet unnecessarily  
✅ **Reality:** Use private endpoints for sensitive workloads

### Memory Aids

**Key Vault Object Types - "SKC"**
- **S**ecrets (passwords, connection strings)
- **K**eys (encryption keys)
- **C**ertificates (SSL/TLS certs)

**Key Vault Tiers - "SHP"**
- **S**tandard - Software protection
- **H**SM - Hardware Security Module
- **P**remium - HSM-backed keys

**RBAC Roles - "ASUS CR"**
- **A**dministrator (full access)
- **S**ecrets Officer (manage secrets)
- **U**ser (read secrets)
- **S**ecrets User (read secrets)
- **C**rypto Officer (manage keys)
- **R**eader (metadata only)

**Recovery Features - "SPR"**
- **S**oft Delete (7-90 days retention)
- **P**urge Protection (prevent permanent delete)
- **R**ecover (restore deleted items)

---

## 🧪 Hands-On Labs

### Lab 1: Create and Configure Key Vault
```
Objective: Set up Key Vault with security features
Duration: 30 minutes

Tasks:
1. Create Key Vault with RBAC
2. Enable soft delete (90 days)
3. Enable purge protection
4. Configure diagnostic logging
5. Verify settings
```

### Lab 2: Manage Secrets
```
Objective: Perform secret operations
Duration: 40 minutes

Tasks:
1. Create 5 secrets
2. Update secret value
3. Set expiration date
4. Add metadata tags
5. Delete and recover secret
6. List all versions
```

### Lab 3: Managed Identity Integration
```
Objective: Secure VM to Key Vault access
Duration: 45 minutes

Tasks:
1. Create VM with system-assigned MI
2. Grant Secrets User role to MI
3. Create secret in Key Vault
4. Access secret from VM using PowerShell
5. Verify access logs
```

### Lab 4: Network Security
```
Objective: Implement network isolation
Duration: 35 minutes

Tasks:
1. Configure Key Vault firewall
2. Add VNet service endpoint
3. Create private endpoint
4. Test access from VNet
5. Verify public access blocked
```

---

## 📚 Additional Resources

### Microsoft Documentation
- [Key Vault Documentation](https://learn.microsoft.com/azure/key-vault/)
- [Best Practices](https://learn.microsoft.com/azure/key-vault/general/best-practices)
- [Security Recommendations](https://learn.microsoft.com/azure/key-vault/general/security-recommendations)

### Microsoft Learn Modules
- [Configure and manage secrets in Azure Key Vault](https://learn.microsoft.com/training/modules/configure-and-manage-azure-key-vault/)
- [Implement Azure Key Vault](https://learn.microsoft.com/training/modules/implement-azure-key-vault/)

---

## 📝 Chapter Summary

### Key Takeaways

1. **Three object types** - Secrets, Keys, Certificates
2. **Two tiers** - Standard (software) vs. Premium (HSM)
3. **RBAC recommended** - Easier than access policies
4. **Managed identities** - Best practice for authentication
5. **Soft delete essential** - 90-day retention recommended
6. **Purge protection** - Enable for production environments
7. **Private endpoints** - Secure network access
8. **Diagnostic logging** - Enable for audit and compliance
9. **Key rotation** - Manual or automated
10. **Integration patterns** - App Service, VMs, DevOps

---

**End of Chapter 12** | [← Previous: Chapter 11](./Chapter-11-Database-Security.md) | [Next: Chapter 13 - Security Operations →](./Chapter-13-Security-Operations-Governance.md)
