# AZ-500 Quick Reference Cheat Sheet

## 🎯 Last-Minute Exam Day Reference

---

## Identity & Access (25-30%)

### Authentication Methods
| Method | Password Location | Use Case | Complexity |
|--------|------------------|----------|------------|
| **PHS** | Hash in cloud | Simple, DR ✓ | Low |
| **PTA** | Never leaves on-prem | Compliance | Medium |
| **Federation** | On-prem ADFS | Complex, 3rd party MFA | High |

### License Requirements
- **P1:** Conditional Access, Self-Service PW Reset, Azure AD Connect Health
- **P2:** Identity Protection, PIM, Access Reviews

### Key Concepts
```
MFA Methods (Strongest to Weakest):
1. FIDO2 Security Keys
2. Windows Hello for Business
3. Microsoft Authenticator (passwordless)
4. Microsoft Authenticator (push)
5. Software OATH tokens
6. SMS/Voice (least secure)

Conditional Access Order:
Include → Exclude → Controls

PIM States:
- Eligible (must activate)
- Active (currently assigned)
- Expired (no longer valid)
```

---

## Platform Protection (20-25%)

### NSG vs Firewall
```
NSG:
✓ FREE
✓ Layer 3/4 (IP/Port)
✓ Stateful
✓ Priority 100-4096
✗ No FQDN filtering
✗ No threat intel

Azure Firewall:
✓ Layer 3-7
✓ FQDN filtering
✓ Threat intelligence
✓ Centralized management
✗ ~$900/month
✗ Requires /26 subnet
```

### Key Ports to Remember
- **SSH:** 22
- **RDP:** 3389
- **HTTP:** 80
- **HTTPS:** 443
- **SQL:** 1433
- **MySQL:** 3306
- **PostgreSQL:** 5432

### Network Decision Flow
```
Basic filtering? → NSG (FREE)
FQDN needed? → Azure Firewall
Web apps? → WAF (Front Door/App Gateway)
Secure RDP/SSH? → Bastion (no public IPs)
DDoS protection? → Standard (~$3k/mo)
```

---

## Data & Applications (20-25%)

### Key Vault Essentials
```
Access Models:
1. Access Policies (legacy)
2. RBAC (recommended)

Key Operations:
- Get, List, Create, Delete, Update
- Backup, Restore, Recover, Purge

Mandatory Features:
✓ Soft delete (7-90 days)
✓ Always in same region as resource
✓ Unique globally (DNS name)
```

### Encryption Types
```
At Rest:
- Storage: Always enabled (Microsoft-managed or CMK)
- SQL: TDE (enabled by default)
- Disks: Azure Disk Encryption (ADE)

In Transit:
- TLS 1.2 minimum
- HTTPS enforced on storage

In Use:
- Always Encrypted (SQL column-level)
- Confidential Computing
```

### Managed Identity Rules
```
System-Assigned:
✓ Lifecycle tied to resource
✓ Automatic cleanup
✓ One per resource

User-Assigned:
✓ Shared across resources
✓ Independent lifecycle
✓ Reusable
```

---

## Security Operations (25-30%)

### Defender for Cloud
```
Free Tier (CSPM):
✓ Secure Score
✓ Regulatory compliance
✓ Basic recommendations
✗ No threat protection

Paid Tier (CWPP):
✓ JIT VM access
✓ Adaptive application controls
✓ File integrity monitoring
✓ Threat detection
Cost: ~$15/server/month
```

### Sentinel vs Defender
| Feature | Defender for Cloud | Sentinel |
|---------|-------------------|----------|
| Type | CSPM + CWPP | SIEM + SOAR |
| Focus | Prevention | Detection & Response |
| Data | Azure resources | All sources |
| Cost | Per resource | Per GB ($2.30/GB) |

### KQL Essentials
```kql
// Basic structure
TableName
| where condition
| project column1, column2
| summarize count() by column
| order by column desc
| take 10

// Time filters
| where TimeGenerated > ago(24h)
| where TimeGenerated between (start..end)

// Common operators
==, !=, >, <, contains, startswith, endswith
and, or, not
```

---

## Commands Quick Reference

### Azure CLI
```bash
# Identity
az ad user create --display-name "User" --user-principal-name user@domain.com
az role assignment create --assignee <id> --role "Contributor"
az ad sp create-for-rbac --name myApp

# Network
az network nsg create --name myNSG --resource-group myRG
az network nsg rule create --nsg-name myNSG --name AllowHTTPS --priority 100
az network firewall create --name myFW --resource-group myRG

# Security
az keyvault create --name myKV --resource-group myRG
az vm identity assign --name myVM --resource-group myRG
az vm encryption enable --name myVM --resource-group myRG

# Monitoring
az monitor log-analytics workspace create --name myWorkspace
az security assessment list
```

### PowerShell
```powershell
# Identity
New-AzureADUser -DisplayName "User" -UserPrincipalName user@domain.com
New-AzRoleAssignment -ObjectId <id> -RoleDefinitionName "Contributor"
New-AzADServicePrincipal -DisplayName "myApp"

# Key Vault
New-AzKeyVault -Name myKV -ResourceGroupName myRG
Set-AzKeyVaultSecret -VaultName myKV -Name mySecret -SecretValue $secret
Get-AzKeyVaultSecret -VaultName myKV -Name mySecret

# VM Security
Set-AzVMDiskEncryptionExtension -ResourceGroupName myRG -VMName myVM
```

---

## Instant Answers

### Which authentication method?
- **Simplest?** PHS
- **Password never in cloud?** PTA
- **Complex requirements?** Federation

### Which license?
- **Conditional Access?** P1
- **PIM?** P2
- **Identity Protection?** P2

### Network security?
- **Port filtering?** NSG
- **FQDN filtering?** Azure Firewall
- **Web app protection?** WAF
- **Secure VM access?** Bastion

### Data encryption?
- **Storage?** Always on (choose CMK if compliance)
- **Database?** TDE (default) or Always Encrypted
- **Secrets?** Key Vault + Managed Identity

### Monitoring?
- **Posture management?** Defender for Cloud (free)
- **Threat protection?** Defender for Cloud (paid)
- **SIEM?** Sentinel
- **Logs?** Log Analytics

---

## Common Traps - DON'T GET FOOLED! ⚠️

### Identity
- ❌ Azure AD ≠ Active Directory (different protocols)
- ❌ PHS is NOT less secure than PTA (it's preference)
- ❌ Conditional Access ≠ Azure AD roles
- ✓ PIM requires P2, Conditional Access needs P1

### Network
- ❌ NSGs are NOT evaluated top-to-bottom (by priority)
- ❌ Service endpoints ≠ Private endpoints
- ❌ Azure Firewall ≠ NSG (different layers)
- ✓ Bastion requires dedicated /27 subnet

### Data
- ❌ Cannot disable storage encryption (always on)
- ❌ Managed Identities ≠ Service Principals
- ❌ TDE ≠ Always Encrypted (database vs column)
- ✓ Soft delete is mandatory, can't be disabled

### Operations
- ❌ Defender ≠ Sentinel (posture vs SIEM)
- ❌ Secure Score is NOT automatic (requires action)
- ❌ Not all Defender features are free
- ✓ Sentinel requires Log Analytics workspace

---

## Exam Day Strategy

### Time Management
- **150 minutes** for 40-60 questions
- **~2-3 minutes per question**
- **Flag and skip** if uncertain
- **Review flagged** at the end

### Read Carefully
- Watch for: **NOT, EXCEPT, LEAST, MINIMUM**
- Identify: **Most cost-effective, least effort, most secure**
- Note: **All of the above, None of the above**

### Elimination
1. Remove obviously wrong answers
2. Narrow to 2 options
3. Choose based on keywords
4. Trust your first instinct

### Priority Keywords
- **Cost-effective** → Simpler/free option
- **Administrative effort** → Managed services
- **Most secure** → Multiple layers
- **Regulatory compliance** → Specific tools
- **Real-time** → Sentinel, streaming

---

## Score Breakdown

```
Passing Score: 700/1000 (70%)

Domain Weights:
Identity & Access:     25-30% → 10-18 questions
Platform Protection:   20-25% → 8-15 questions
Data & Applications:   20-25% → 8-15 questions
Security Operations:   25-30% → 10-18 questions

Strategy:
- No penalty for wrong answers → ALWAYS GUESS
- Focus on high-weight domains
- Master service comparisons
- Understand implementation scenarios
```

---

## Final 5-Minute Review

### Must Remember:
1. **Authentication:** PHS (simple), PTA (secure), Fed (complex)
2. **Licenses:** P1 (CA), P2 (PIM + Identity Protection)
3. **Network:** NSG (free, L3/4), Firewall (paid, L3-7, FQDN)
4. **Encryption:** Always on (storage), TDE (SQL), CMK (compliance)
5. **Monitoring:** Defender (posture), Sentinel (SIEM)

### Red Flags:
- Azure AD ≠ Group Policy ❌
- NSG ≠ FQDN filtering ❌
- Storage ≠ Disable encryption ❌
- Soft delete ≠ Can disable ❌

### Confidence:
- ✅ 70% to pass
- ✅ Elimination works
- ✅ No penalty for guessing
- ✅ You're prepared!

---

## 🎯 YOU'VE GOT THIS!

**Key to Success:**
- Read questions TWICE
- Eliminate wrong answers
- Match keywords to scenarios
- Trust your preparation
- Stay calm and focused

**Remember:**
- This tests practical knowledge
- Hands-on experience matters most
- Service comparisons are critical
- Implementation scenarios are key

---

**GOOD LUCK ON YOUR AZ-500 EXAM! 🚀**

---

*Print this sheet and review the morning of your exam*  
*Focus on: Authentication methods, Network security layers, Encryption types, Monitoring tools*
