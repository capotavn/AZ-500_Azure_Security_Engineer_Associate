# Chapter 11: Implementing Database Security

## 📋 Chapter Overview

Database security covers Azure SQL Database, SQL Managed Instance, and Cosmos DB security features. Critical for AZ-500 Domain 3.

**Exam Weight:** High (Essential for Secure Data and Applications)

---

## 🔑 Key Topics

1. Azure SQL Database Security
2. Transparent Data Encryption (TDE)
3. Always Encrypted
4. Dynamic Data Masking
5. SQL Threat Detection
6. Azure SQL Firewall Rules
7. Private Endpoints for Databases
8. Azure SQL Auditing
9. SQL Managed Instance Security
10. Cosmos DB Security

---

## 🗄️ Azure SQL Database Security Overview

### Defense-in-Depth Layers
1. **Network Security** - Firewalls, Private Endpoints
2. **Access Management** - Azure AD authentication, RBAC
3. **Threat Protection** - Advanced Threat Protection
4. **Information Protection** - Encryption, masking, classification
5. **Security Management** - Auditing, vulnerability assessment

---

## 🔐 Transparent Data Encryption (TDE)

### What is TDE?
Encrypts database, backups, and transaction logs at rest using AES-256.

### Key Features
✅ **Enabled by default** on new databases
✅ **Transparent to applications** - No code changes
✅ **Real-time encryption/decryption** - I/O level
✅ **Encrypts entire database** - All data files
✅ **Performance impact** - Minimal (~3-5%)

### TDE with Service-Managed Keys (Default)
```bash
# TDE is enabled by default on new databases
# Verify TDE status
az sql db tde show \
  --resource-group myRG \
  --server myserver \
  --database mydb
```

### TDE with Customer-Managed Keys (CMK)
```bash
# Add Key Vault key to server
az sql server key create \
  --resource-group myRG \
  --server myserver \
  --kid "https://mykeyvault.vault.azure.net/keys/mykey/version"

# Set as TDE protector
az sql server tde-key set \
  --resource-group myRG \
  --server myserver \
  --server-key-type AzureKeyVault \
  --kid "https://mykeyvault.vault.azure.net/keys/mykey/version"

# Enable TDE with CMK
az sql db tde set \
  --resource-group myRG \
  --server myserver \
  --database mydb \
  --status Enabled
```

### TDE Requirements for CMK
- Key Vault in same region
- Server managed identity enabled
- Key Vault access granted to server
- Soft delete and purge protection enabled

---

## 🔒 Always Encrypted

### What is Always Encrypted?
Column-level encryption that encrypts data on the client side. Data remains encrypted in transit and at rest.

### Key Concepts
- **Column Encryption Keys (CEK)** - Encrypts data
- **Column Master Keys (CMK)** - Protects CEKs
- **Deterministic Encryption** - Same plaintext = same ciphertext (allows equality searches)
- **Randomized Encryption** - More secure, no pattern matching

### Encryption Types

**1. Deterministic** - Enables equality searches
```sql
-- Can query with WHERE clause
SELECT * FROM Customers WHERE SSN = @encryptedValue
```

**2. Randomized** - Maximum security
```sql
-- Cannot use in WHERE, ORDER BY, or JOIN
SELECT * FROM Customers WHERE CustomerID = 1
```

### Configure Always Encrypted
```sql
-- Create Column Master Key in Key Vault
CREATE COLUMN MASTER KEY MyCMK
WITH (
    KEY_STORE_PROVIDER_NAME = 'AZURE_KEY_VAULT',
    KEY_PATH = 'https://mykeyvault.vault.azure.net/keys/AlwaysEncryptedKey/version'
);

-- Create Column Encryption Key
CREATE COLUMN ENCRYPTION KEY MyCEK
WITH VALUES (
    COLUMN_MASTER_KEY = MyCMK,
    ALGORITHM = 'RSA_OAEP',
    ENCRYPTED_VALUE = 0x...
);

-- Encrypt column
ALTER TABLE Customers
ALTER COLUMN SSN VARCHAR(11)
ENCRYPTED WITH (
    COLUMN_ENCRYPTION_KEY = MyCEK,
    ENCRYPTION_TYPE = Randomized,
    ALGORITHM = 'AEAD_AES_256_CBC_HMAC_SHA_256'
);
```

### Always Encrypted with Secure Enclaves
- Server-side secure enclaves
- Enables more query types
- Requires VBS-enabled hardware
- Pattern matching and range queries

---

## 🎭 Dynamic Data Masking (DDM)

### What is DDM?
Hides sensitive data from non-privileged users without changing the database.

### Masking Functions

**1. Default** - Full masking based on data type
```sql
-- Credit card: XXXX-XXXX-XXXX-1234
-- Email: aXXX@XXXX.com
-- Number: 0
```

**2. Email** - Masks email addresses
```sql
-- john.doe@contoso.com → jXXX@XXXX.com
```

**3. Random** - Random value within range
```sql
-- Random number between specified range
```

**4. Custom String** - Custom masking pattern
```sql
-- Custom pattern: XXX-XX-1234
```

### Configure DDM
```sql
-- Add mask to existing column
ALTER TABLE Customers
ALTER COLUMN CreditCard ADD MASKED WITH (FUNCTION = 'partial(0,"XXXX-XXXX-XXXX-",4)');

-- Email masking
ALTER TABLE Customers
ALTER COLUMN Email ADD MASKED WITH (FUNCTION = 'email()');

-- Grant unmask permission to user
GRANT UNMASK TO ApplicationUser;

-- Revoke unmask permission
REVOKE UNMASK TO ApplicationUser;
```

### DDM via Azure Portal
```
SQL Database → Dynamic Data Masking 
→ Add masking rule → Select table/column 
→ Choose masking function
```

---

## 🚨 Advanced Threat Protection (ATP)

### What is ATP?
Detects anomalous activities indicating potential security threats.

### Detected Threats
- **SQL Injection** - Malicious SQL code injection
- **Anomalous database access** - Unusual location/principal
- **Potential data exfiltration** - Large data extraction
- **Brute force attacks** - Multiple failed logins
- **Vulnerable to SQL injection** - Code patterns

### Enable ATP
```bash
# Enable Advanced Threat Protection
az sql server threat-policy update \
  --resource-group myRG \
  --server myserver \
  --state Enabled \
  --storage-account mystorageaccount \
  --email-addresses security@contoso.com
```

### Alert Configuration
```
SQL Server → Security → Microsoft Defender for Cloud
→ Enable Microsoft Defender for SQL
→ Configure email notifications
```

---

## 🔥 SQL Firewall Rules

### Rule Types

**1. Server-Level Firewall Rules**
- Apply to all databases on server
- Stored in master database
- Up to 128 rules

```bash
# Add server-level firewall rule
az sql server firewall-rule create \
  --resource-group myRG \
  --server myserver \
  --name AllowClientIP \
  --start-ip-address 203.0.113.5 \
  --end-ip-address 203.0.113.5
```

**2. Database-Level Firewall Rules**
- Specific to one database
- Stored in user database
- Better for multi-tenant scenarios

```sql
-- Create database-level firewall rule
EXECUTE sp_set_database_firewall_rule
    @name = N'AllowThisIP',
    @start_ip_address = '203.0.113.5',
    @end_ip_address = '203.0.113.5';
```

**3. Virtual Network Rules**
- Allow access from specific subnet
- Requires service endpoint

```bash
# Create VNet rule
az sql server vnet-rule create \
  --resource-group myRG \
  --server myserver \
  --name MyVNetRule \
  --vnet-name myVNet \
  --subnet mySubnet
```

### Allow Azure Services
```bash
# Enable/disable Azure services access
az sql server firewall-rule create \
  --resource-group myRG \
  --server myserver \
  --name AllowAllWindowsAzureIps \
  --start-ip-address 0.0.0.0 \
  --end-ip-address 0.0.0.0
```

---

## 🔗 Private Endpoints for SQL

### Benefits of Private Endpoints
✅ Private IP in your VNet
✅ No public internet exposure
✅ Access via private link
✅ Integration with on-premises via VPN/ExpressRoute

### Create Private Endpoint
```bash
# Create private endpoint
az network private-endpoint create \
  --name sqlPrivateEndpoint \
  --resource-group myRG \
  --vnet-name myVNet \
  --subnet mySubnet \
  --private-connection-resource-id /subscriptions/.../servers/myserver \
  --group-id sqlServer \
  --connection-name myConnection

# Create private DNS zone
az network private-dns zone create \
  --resource-group myRG \
  --name privatelink.database.windows.net

# Link DNS zone to VNet
az network private-dns link vnet create \
  --resource-group myRG \
  --zone-name privatelink.database.windows.net \
  --name MyDNSLink \
  --virtual-network myVNet \
  --registration-enabled false
```

---

## 📝 SQL Auditing

### Audit Destinations
1. **Storage Account** - Long-term retention
2. **Log Analytics** - Query and analysis
3. **Event Hub** - Real-time streaming

### Enable Auditing
```bash
# Enable server-level auditing
az sql server audit-policy update \
  --resource-group myRG \
  --name myserver \
  --state Enabled \
  --storage-account mystorageaccount \
  --storage-key "storagekey"

# Enable database-level auditing
az sql db audit-policy update \
  --resource-group myRG \
  --server myserver \
  --name mydb \
  --state Enabled \
  --storage-account mystorageaccount
```

### Audit Actions
- Schema changes (DDL)
- Data changes (DML)
- Failed login attempts
- Permission changes
- Backup/restore operations

---

## 🔐 Azure AD Authentication

### Benefits
✅ Centralized identity management
✅ Multi-factor authentication support
✅ Eliminate password storage
✅ Managed identities support
✅ Conditional Access integration

### Configure Azure AD Admin
```bash
# Set Azure AD admin for SQL server
az sql server ad-admin create \
  --resource-group myRG \
  --server-name myserver \
  --display-name "DBA Team" \
  --object-id "azure-ad-group-object-id"
```

### Connect with Azure AD
```sql
-- Connection string with Azure AD
Server=myserver.database.windows.net;
Database=mydb;
Authentication=Active Directory Integrated;
```

---

## 🛡️ SQL Managed Instance Security

### Additional Security Features
- **VNet integration** - Always in your VNet
- **Service endpoints** - On by default
- **Point-in-time restore** - Up to 35 days
- **Long-term retention** - Up to 10 years
- **TDE with CMK** - Bring your own key

### Managed Instance Firewall
```bash
# Managed Instance is private by default
# Access via private endpoint or VNet peering
# No public endpoint (unless explicitly enabled)
```

---

## 🌐 Cosmos DB Security

### Key Security Features
- **Encryption at rest** - Always on (256-bit AES)
- **Encryption in transit** - TLS 1.2
- **Firewall rules** - IP-based access control
- **VNet integration** - Service endpoints
- **Private endpoints** - Private IP access
- **Role-based access** - Built-in and custom roles

### Cosmos DB Authentication

**1. Master Keys** - Full access
```bash
# Primary and secondary master keys
# Should be rotated regularly
```

**2. Resource Tokens** - Fine-grained access
```bash
# Scoped to specific resources
# Time-limited
```

**3. Azure AD** - Recommended for control plane
```bash
# Data plane: Master keys or resource tokens
# Control plane: Azure AD + RBAC
```

### Enable Cosmos DB Firewall
```bash
# Add IP firewall rule
az cosmosdb update \
  --resource-group myRG \
  --name mycosmosdb \
  --ip-range-filter "203.0.113.5,10.0.0.0/24"
```

---

## 📖 Important Acronyms

| Acronym | Full Form |
|---------|-----------|
| **TDE** | Transparent Data Encryption |
| **DDM** | Dynamic Data Masking |
| **ATP** | Advanced Threat Protection |
| **CEK** | Column Encryption Key |
| **CMK** | Column Master Key |
| **RBAC** | Role-Based Access Control |

---

## 💻 Essential Commands

### SQL Database
```bash
# Create SQL Database with TDE
az sql db create \
  --resource-group myRG \
  --server myserver \
  --name mydb \
  --service-objective S1

# Enable auditing
az sql db audit-policy update \
  --resource-group myRG \
  --server myserver \
  --name mydb \
  --state Enabled \
  --storage-account mystorageaccount

# Configure threat detection
az sql db threat-policy update \
  --resource-group myRG \
  --server myserver \
  --name mydb \
  --state Enabled
```

---

## 💡 10 Critical Exam Tips

1. **TDE is enabled by default** on new Azure SQL databases

2. **Always Encrypted requires client-side changes** - Application must handle encryption

3. **Dynamic Data Masking doesn't encrypt data** - Just masks it in query results

4. **Azure AD authentication is recommended** over SQL authentication

5. **Private endpoints eliminate public IP** - Most secure SQL connectivity

6. **Advanced Threat Protection detects anomalies** - Requires storage account for logs

7. **TDE with CMK requires Key Vault** in same region as database

8. **Auditing can go to Storage, Log Analytics, or Event Hub** - Choose based on use case

9. **Firewall rules are additive** - Most permissive rule wins

10. **Managed Instance is always in your VNet** - More secure by design

---

## ⚠️ 5 Common Exam Traps

1. **TRAP:** Thinking Always Encrypted and TDE are the same
   - **REALITY:** TDE = at rest, Always Encrypted = column-level (client-side)

2. **TRAP:** Believing DDM encrypts data
   - **REALITY:** DDM only masks query results, doesn't encrypt

3. **TRAP:** Assuming TDE must be manually enabled
   - **REALITY:** Enabled by default on new databases

4. **TRAP:** Thinking firewall rules work like NSGs
   - **REALITY:** Different syntax and behavior

5. **TRAP:** Confusing server-level and database-level rules
   - **REALITY:** Server-level = all DBs, Database-level = specific DB

---

## ✅ Quick Checklist

- [ ] Enable TDE with CMK for compliance
- [ ] Configure Azure AD authentication
- [ ] Enable Advanced Threat Protection
- [ ] Implement Dynamic Data Masking for sensitive columns
- [ ] Configure auditing (Storage + Log Analytics)
- [ ] Create private endpoints for production
- [ ] Set up firewall rules (default deny)
- [ ] Enable vulnerability assessment
- [ ] Implement Always Encrypted for ultra-sensitive data
- [ ] Configure alert email notifications

---

*Chapter 11 Complete - Secure your Azure Databases!*
