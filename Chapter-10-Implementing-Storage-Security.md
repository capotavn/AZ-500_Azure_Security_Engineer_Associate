# Chapter 10: Implementing Storage Security

## 📋 Chapter Overview

Storage security covers Azure Storage accounts, files, blobs, and data protection. Essential for AZ-500 Domain 3.

**Exam Weight:** High (Core part of Secure Data and Applications)

---

## 🔑 Key Topics

1. Storage Account Security
2. Azure Storage Encryption
3. Shared Access Signatures (SAS)
4. Storage Firewalls and VNets
5. Azure Storage Service Encryption (SSE)
6. Customer-Managed Keys (CMK)
7. Azure Files Security
8. Blob Storage Security Features
9. Azure Backup and Recovery

---

## 🗄️ Storage Account Security Overview

### Security Layers
1. **Network Security** - Firewalls, VNets, Private Endpoints
2. **Access Control** - RBAC, SAS tokens, Access keys
3. **Encryption** - At rest and in transit
4. **Monitoring** - Logging and alerts
5. **Data Protection** - Backup, versioning, soft delete

---

## 🔐 Azure Storage Encryption

### Storage Service Encryption (SSE)

**Key Facts:**
✅ **Always enabled** - Cannot be disabled
✅ **Transparent** - No performance impact
✅ **Automatic** - No configuration needed
✅ **All data encrypted** - Blobs, files, tables, queues
✅ **256-bit AES** encryption

### Encryption Key Options

**1. Microsoft-Managed Keys (MMK)** - Default ⭐
- No configuration needed
- Microsoft manages key lifecycle
- Simplest option
- Free

**2. Customer-Managed Keys (CMK)**
- Keys stored in Azure Key Vault
- Customer controls key lifecycle
- Required for compliance scenarios
- Requires Premium Key Vault for HSM

### Enable Customer-Managed Keys
```bash
# Create Key Vault
az keyvault create \
  --name myKeyVault \
  --resource-group myRG \
  --enable-soft-delete \
  --enable-purge-protection

# Create key
az keyvault key create \
  --vault-name myKeyVault \
  --name storageKey \
  --protection software

# Enable CMK on storage account
az storage account update \
  --name mystorageaccount \
  --resource-group myRG \
  --encryption-key-source Microsoft.Keyvault \
  --encryption-key-vault "https://myKeyVault.vault.azure.net" \
  --encryption-key-name storageKey
```

### Important CMK Requirements
- Key Vault must have soft delete enabled
- Key Vault must have purge protection enabled
- Storage account needs Key Vault access
- Key Vault in same region recommended

---

## 🎫 Shared Access Signatures (SAS)

### What is SAS?
Provides delegated access to storage resources without sharing account keys.

### SAS Types

**1. User Delegation SAS** ⭐ Most Secure
- Based on Azure AD credentials
- Blob storage only
- Recommended for security
```bash
# Generate user delegation SAS
az storage blob generate-sas \
  --account-name mystorageaccount \
  --container-name mycontainer \
  --name myblob.txt \
  --permissions r \
  --expiry 2024-12-31T23:59:59Z \
  --auth-mode login \
  --as-user
```

**2. Service SAS**
- Access to specific service (Blob, Queue, Table, File)
- Signed with account key
```bash
# Generate service SAS
az storage blob generate-sas \
  --account-name mystorageaccount \
  --account-key accountkey \
  --container-name mycontainer \
  --name myblob.txt \
  --permissions r \
  --expiry 2024-12-31T23:59:59Z
```

**3. Account SAS**
- Access to multiple services
- Most permissive
- Use sparingly

### SAS Best Practices
✅ Use short expiration times
✅ Use HTTPS only
✅ Limit permissions (read-only when possible)
✅ Restrict IP addresses
✅ Use user delegation SAS when possible
✅ Store SAS securely (Key Vault)
✅ Implement stored access policies
✅ Rotate account keys regularly

### SAS Parameters
- **Permissions**: r (read), w (write), d (delete), l (list)
- **Expiry**: End date/time
- **Start time**: Optional start date/time
- **IP range**: Restrict to specific IPs
- **Protocol**: HTTPS only recommended
- **Signed resource**: Blob, container, etc.

---

## 🔥 Storage Firewalls and Virtual Networks

### Firewall Rules

**Default Behavior:**
- Storage accessible from all networks
- Public endpoints enabled

**Secure Configuration:**
```bash
# Deny all traffic by default
az storage account update \
  --name mystorageaccount \
  --resource-group myRG \
  --default-action Deny

# Allow specific IP
az storage account network-rule add \
  --account-name mystorageaccount \
  --resource-group myRG \
  --ip-address 203.0.113.5

# Allow subnet
az storage account network-rule add \
  --account-name mystorageaccount \
  --resource-group myRG \
  --vnet-name myVNet \
  --subnet mySubnet
```

### Service Endpoints vs Private Endpoints

**Service Endpoints:**
- Traffic stays on Azure backbone
- Storage still has public IP
- Free
- Subnet-level configuration

**Private Endpoints:** ⭐ More Secure
- Private IP in your VNet
- Storage accessible only via private IP
- Paid ($0.01/hour)
- Resource-level configuration

```bash
# Create private endpoint
az network private-endpoint create \
  --name myPrivateEndpoint \
  --resource-group myRG \
  --vnet-name myVNet \
  --subnet mySubnet \
  --private-connection-resource-id /subscriptions/.../storageAccounts/mystorageaccount \
  --group-id blob \
  --connection-name myConnection
```

---

## 📁 Azure Files Security

### Authentication Options

**1. Identity-Based (AD/Azure AD)** ⭐ Recommended
- SMB access with AD credentials
- NTFS permissions supported
- Kerberos authentication

```bash
# Enable Azure AD DS authentication
az storage account update \
  --name mystorageaccount \
  --resource-group myRG \
  --enable-files-aadds true
```

**2. Storage Account Key**
- Shared key authentication
- Full access to file share
- Less secure

**3. Shared Access Signature**
- Delegated access
- Time-limited

### File Share Security Features
- **Encryption at rest**: Always enabled
- **Encryption in transit**: SMB 3.0 with encryption
- **NTFS permissions**: When using AD auth
- **Snapshots**: Point-in-time backups
- **Soft delete**: Recover deleted files

---

## 🌊 Blob Storage Security

### Blob Versioning
```bash
# Enable versioning
az storage account blob-service-properties update \
  --account-name mystorageaccount \
  --enable-versioning true
```

### Soft Delete
```bash
# Enable blob soft delete (7 days retention)
az storage account blob-service-properties update \
  --account-name mystorageaccount \
  --enable-delete-retention true \
  --delete-retention-days 7

# Enable container soft delete
az storage account blob-service-properties update \
  --account-name mystorageaccount \
  --enable-container-delete-retention true \
  --container-delete-retention-days 7
```

### Immutable Blob Storage (WORM)
```bash
# Create container with immutability policy
az storage container immutability-policy create \
  --account-name mystorageaccount \
  --container-name mycontainer \
  --period 365

# Lock policy
az storage container immutability-policy lock \
  --account-name mystorageaccount \
  --container-name mycontainer
```

### Blob Access Tiers
- **Hot**: Frequently accessed (highest cost)
- **Cool**: Infrequently accessed (30-day minimum)
- **Archive**: Rarely accessed (180-day minimum)

---

## 🔑 Access Keys Management

### Two Access Keys
- **Key1** and **Key2**
- Full access to storage account
- Rotate regularly

### Rotate Keys
```bash
# Regenerate key1
az storage account keys renew \
  --account-name mystorageaccount \
  --resource-group myRG \
  --key key1

# List keys
az storage account keys list \
  --account-name mystorageaccount \
  --resource-group myRG
```

### Key Rotation Strategy
1. Update apps to use Key2
2. Regenerate Key1
3. Update apps to use new Key1
4. Regenerate Key2
5. Repeat quarterly

---

## 📊 Storage Analytics and Monitoring

### Storage Analytics Logging
```bash
# Enable logging
az storage logging update \
  --account-name mystorageaccount \
  --log rwd \
  --retention 7 \
  --services b

# Logs: read (r), write (w), delete (d)
```

### Metrics and Alerts
```bash
# Enable metrics
az monitor metrics alert create \
  --name StorageHighUsage \
  --resource-group myRG \
  --scopes /subscriptions/.../storageAccounts/mystorageaccount \
  --condition "avg UsedCapacity > 90" \
  --description "Storage usage over 90%"
```

---

## 💻 Essential Commands Reference

### Create Storage Account
```bash
az storage account create \
  --name mystorageaccount \
  --resource-group myRG \
  --location eastus \
  --sku Standard_GRS \
  --kind StorageV2 \
  --https-only true \
  --min-tls-version TLS1_2
```

### Security Configurations
```bash
# Require HTTPS
az storage account update \
  --name mystorageaccount \
  --https-only true

# Set minimum TLS version
az storage account update \
  --name mystorageaccount \
  --min-tls-version TLS1_2

# Disable public access
az storage account update \
  --name mystorageaccount \
  --allow-blob-public-access false
```

---

## 📖 Important Acronyms

| Acronym | Full Form |
|---------|-----------|
| **SSE** | Storage Service Encryption |
| **CMK** | Customer-Managed Key |
| **MMK** | Microsoft-Managed Key |
| **SAS** | Shared Access Signature |
| **WORM** | Write Once Read Many |
| **GRS** | Geo-Redundant Storage |
| **LRS** | Locally Redundant Storage |

---

## 💡 10 Critical Exam Tips

1. **Storage encryption cannot be disabled** - Always on by default

2. **CMK requires Key Vault** in same region with soft delete and purge protection

3. **User delegation SAS is most secure** - Uses Azure AD credentials

4. **Private endpoints provide better security** than service endpoints

5. **Two access keys allow zero-downtime rotation** - Update one at a time

6. **Soft delete protects against accidental deletion** - Enable for blobs and containers

7. **Minimum TLS 1.2 should be enforced** for security

8. **Storage firewall default should be Deny** with specific allow rules

9. **Blob versioning and immutability** protect against ransomware

10. **HTTPS-only should always be enabled** - Encrypt data in transit

---

## ⚠️ 5 Common Exam Traps

1. **TRAP:** Thinking you can disable storage encryption
   - **REALITY:** Always enabled, can't be turned off

2. **TRAP:** Believing service endpoints give private IP
   - **REALITY:** Private endpoints do, service endpoints don't

3. **TRAP:** Assuming SAS tokens are encrypted
   - **REALITY:** They're signed but should be transmitted over HTTPS

4. **TRAP:** Thinking one access key is enough
   - **REALITY:** Two keys enable zero-downtime rotation

5. **TRAP:** Confusing soft delete with blob versioning
   - **REALITY:** Different features - both should be enabled

---

## ✅ Quick Checklist

- [ ] Enable CMK encryption for compliance
- [ ] Configure storage firewall (default deny)
- [ ] Create private endpoints for sensitive data
- [ ] Enable soft delete (blobs and containers)
- [ ] Enable blob versioning
- [ ] Use user delegation SAS
- [ ] Rotate access keys quarterly
- [ ] Enforce HTTPS-only
- [ ] Set minimum TLS 1.2
- [ ] Enable storage analytics logging

---

*Chapter 10 Complete - Secure your Azure Storage!*
