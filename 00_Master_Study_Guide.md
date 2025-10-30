# AZ-500 Microsoft Azure Security Technologies - Master Study Guide

## 📘 Complete Certification Overview

---

## Table of Contents

1. [Exam Overview](#exam-overview)
2. [Study Materials](#study-materials)
3. [Domain Breakdown](#domain-breakdown)
4. [Quick Command Reference](#quick-command-reference)
5. [Essential Acronyms](#essential-acronyms)
6. [Service Decision Trees](#service-decision-trees)
7. [Pricing Quick Reference](#pricing-quick-reference)
8. [Final Exam Strategy](#final-exam-strategy)

---

## Exam Overview

### Exam Details
- **Exam Code:** AZ-500
- **Exam Title:** Microsoft Azure Security Technologies
- **Duration:** 150 minutes
- **Number of Questions:** 40-60
- **Passing Score:** 700/1000
- **Question Types:** Multiple choice, drag-and-drop, case studies
- **Cost:** $165 USD
- **Renewal:** Annual recertification required

### Skills Measured

| Domain | Weight | Study File |
|--------|--------|------------|
| **Manage identity and access** | 25-30% | `01_Manage_Identity_and_Access.md` |
| **Implement platform protection** | 20-25% | `02_Implement_Platform_Protection.md` |
| **Secure data and applications** | 20-25% | `03_Secure_Data_and_Applications.md` |
| **Manage security operations** | 25-30% | `04_Manage_Security_Operations.md` |

---

## Study Materials

### Recommended Study Order

1. **Week 1-2:** Domain 1 - Identity and Access Management
   - Azure AD fundamentals
   - Hybrid identity implementation
   - PIM and Conditional Access

2. **Week 3:** Domain 2 - Platform Protection
   - Network security
   - Azure Firewall and NSGs
   - DDoS and perimeter security

3. **Week 4:** Domain 3 - Data and Application Security
   - Key Vault
   - Encryption strategies
   - Container and host security

4. **Week 5:** Domain 4 - Security Operations
   - Microsoft Defender for Cloud
   - Azure Sentinel
   - Compliance and monitoring

5. **Week 6:** Practice exams and weak area review

---

## Domain Breakdown

### Domain 1: Manage Identity and Access (25-30%)

#### Core Services
- **Azure Active Directory (Azure AD)**
  - User and group management
  - B2B and B2C scenarios
  - Device management
  
- **Hybrid Identity**
  - Azure AD Connect (Password Hash Sync, Pass-through Auth, Federation)
  - Seamless SSO
  - AD Connect Health
  
- **Identity Protection**
  - Risk policies (sign-in risk, user risk)
  - Risk events and remediation
  - Requires Azure AD Premium P2
  
- **Privileged Identity Management (PIM)**
  - Just-in-time access
  - Eligible vs Active assignments
  - Access reviews
  - Requires Azure AD Premium P2
  
- **Conditional Access**
  - Policy conditions (user, location, device, app, risk)
  - Access controls (MFA, compliant device, approved app)
  - Session controls
  - Requires Azure AD Premium P1

#### Key Implementation Patterns
```
Identity Security Layers:
1. Strong authentication (MFA, passwordless)
2. Conditional Access policies
3. Identity Protection automated responses
4. PIM for privileged accounts
5. Access reviews and recertification
```

#### Critical Commands

**Azure AD User Management:**
```powershell
# Create new user
New-AzureADUser -DisplayName "John Doe" -UserPrincipalName john@contoso.com -MailNickName john -PasswordProfile $password

# Get user sign-in logs
Get-AzureADAuditSignInLogs -Filter "userPrincipalName eq 'john@contoso.com'"

# Assign user to group
Add-AzureADGroupMember -ObjectId <GroupId> -RefObjectId <UserId>
```

**Azure CLI:**
```bash
# Create user
az ad user create --display-name "John Doe" --user-principal-name john@contoso.com --password <password>

# List users
az ad user list --query "[].{Name:displayName, UPN:userPrincipalName}"

# Enable MFA
az ad user update --id john@contoso.com --force-change-password-next-sign-in true
```

---

### Domain 2: Implement Platform Protection (20-25%)

#### Core Services
- **Network Security Groups (NSGs)**
  - Subnet and NIC level filtering
  - 5-tuple rules (source, destination, port, protocol, action)
  - Default rules (cannot be deleted)
  - Priority: 100-4096

- **Application Security Groups (ASGs)**
  - Logical grouping of VMs
  - Simplifies NSG rule management
  - No IP address management needed

- **Azure Firewall**
  - Managed, cloud-based firewall
  - Layer 3-7 filtering
  - FQDN filtering and threat intelligence
  - Requires dedicated /26 subnet

- **Azure DDoS Protection**
  - Basic: Free, automatic
  - Standard: ~$3000/month, advanced protection

- **Azure Bastion**
  - PaaS RDP/SSH service
  - No public IPs needed on VMs
  - Requires dedicated /27 subnet

#### Critical Commands

**NSG Management:**
```bash
# Create NSG
az network nsg create --resource-group myRG --name myNSG --location eastus

# Create NSG rule
az network nsg rule create \
  --resource-group myRG \
  --nsg-name myNSG \
  --name AllowHTTPS \
  --priority 100 \
  --destination-port-ranges 443 \
  --protocol Tcp \
  --access Allow

# Associate NSG with subnet
az network vnet subnet update \
  --resource-group myRG \
  --vnet-name myVNet \
  --name mySubnet \
  --network-security-group myNSG
```

**Azure Firewall:**
```bash
# Create Azure Firewall
az network firewall create \
  --resource-group myRG \
  --name myFirewall \
  --location eastus

# Create firewall policy
az network firewall policy create \
  --resource-group myRG \
  --name myFirewallPolicy
```

---

### Domain 3: Secure Data and Applications (20-25%)

#### Core Services
- **Azure Key Vault**
  - Secrets, keys, and certificates management
  - HSM-backed keys option
  - Access policies and RBAC
  - Soft delete (mandatory) and purge protection

- **Managed Identities**
  - System-assigned: Tied to resource lifecycle
  - User-assigned: Shared across resources
  - No credential management needed

- **Storage Security**
  - Always encrypted at rest (cannot disable)
  - Microsoft-managed or customer-managed keys
  - Shared Access Signatures (SAS)
  - Storage firewalls and virtual networks

- **Database Security**
  - Transparent Data Encryption (TDE)
  - Always Encrypted (column-level)
  - Dynamic Data Masking
  - Azure SQL Advanced Threat Protection

#### Critical Commands

**Key Vault Operations:**
```bash
# Create Key Vault
az keyvault create \
  --name myKeyVault \
  --resource-group myRG \
  --location eastus \
  --enable-soft-delete true \
  --enable-purge-protection true

# Add secret
az keyvault secret set \
  --vault-name myKeyVault \
  --name mySecret \
  --value "SuperSecretValue"

# Grant access to managed identity
az keyvault set-policy \
  --name myKeyVault \
  --object-id <managed-identity-id> \
  --secret-permissions get list
```

**Managed Identity:**
```bash
# Enable system-assigned identity on VM
az vm identity assign \
  --name myVM \
  --resource-group myRG

# Create user-assigned identity
az identity create \
  --resource-group myRG \
  --name myUserIdentity
```

**Storage Encryption:**
```bash
# Create storage account with CMK
az storage account create \
  --name mystorageaccount \
  --resource-group myRG \
  --encryption-key-source Microsoft.Keyvault \
  --encryption-key-vault <vault-uri> \
  --encryption-key-name <key-name>
```

---

### Domain 4: Manage Security Operations (25-30%)

#### Core Services
- **Microsoft Defender for Cloud**
  - Cloud Security Posture Management (CSPM) - Free tier
  - Cloud Workload Protection - Paid tier
  - Secure Score
  - Regulatory compliance dashboard
  - Integrated vulnerability assessment

- **Azure Sentinel**
  - Cloud-native SIEM and SOAR
  - Data connectors (Azure, Microsoft 365, 3rd party)
  - KQL-based analytics rules
  - Workbooks (visualization) and Playbooks (automation)
  - Pricing: Per GB ingested

- **Log Analytics**
  - Centralized log collection
  - 30-day default retention (up to 730 days)
  - KQL queries
  - Integration with monitoring solutions

#### Critical KQL Queries

**Security Events:**
```kql
// Failed login attempts
SecurityEvent
| where EventID == 4625
| where TimeGenerated > ago(24h)
| summarize count() by Account, Computer
| order by count_ desc

// Privileged operations
AzureActivity
| where OperationNameValue contains "Write" or OperationNameValue contains "Delete"
| where Caller != "System"
| project TimeGenerated, Caller, OperationNameValue, ResourceGroup

// Anomalous sign-ins
SigninLogs
| where ResultType != 0
| where TimeGenerated > ago(7d)
| summarize FailedAttempts=count() by UserPrincipalName, IPAddress
| where FailedAttempts > 5
```

**Azure Sentinel:**
```bash
# Enable Sentinel on workspace
az sentinel workspace create \
  --resource-group myRG \
  --workspace-name myWorkspace

# Create analytics rule
az sentinel alert-rule create \
  --resource-group myRG \
  --workspace-name myWorkspace \
  --rule-name "Suspicious Activity" \
  --query "SecurityEvent | where EventID == 4625"
```

---

## Quick Command Reference

### Most Common Azure CLI Commands for AZ-500

| Category | Command | Description |
|----------|---------|-------------|
| **Identity** | `az ad user list` | List all Azure AD users |
| | `az role assignment create` | Assign RBAC role |
| | `az ad sp create-for-rbac` | Create service principal |
| **Network** | `az network nsg create` | Create network security group |
| | `az network firewall create` | Create Azure Firewall |
| | `az network vnet create` | Create virtual network |
| **Security** | `az keyvault create` | Create Key Vault |
| | `az security assessment list` | List security assessments |
| | `az vm encryption enable` | Enable disk encryption |
| **Monitoring** | `az monitor log-analytics workspace create` | Create Log Analytics workspace |
| | `az security alert list` | List security alerts |

---

## Essential Acronyms

### Identity & Access
| Acronym | Full Form | Description |
|---------|-----------|-------------|
| **AAD** | Azure Active Directory | Microsoft's cloud-based identity service |
| **ADFS** | Active Directory Federation Services | Identity federation for hybrid scenarios |
| **B2B** | Business-to-Business | External collaboration in Azure AD |
| **B2C** | Business-to-Consumer | Customer identity management |
| **CA** | Conditional Access | Policy-based access control |
| **MFA** | Multi-Factor Authentication | Additional authentication method |
| **PHS** | Password Hash Synchronization | Hybrid auth method |
| **PIM** | Privileged Identity Management | Just-in-time admin access |
| **PTA** | Pass-through Authentication | Hybrid auth method |
| **RBAC** | Role-Based Access Control | Azure resource permissions |
| **SSO** | Single Sign-On | One login for multiple apps |

### Networking
| Acronym | Full Form | Description |
|---------|-----------|-------------|
| **ASG** | Application Security Group | Logical VM grouping for NSGs |
| **DDoS** | Distributed Denial of Service | Network attack mitigation |
| **FQDN** | Fully Qualified Domain Name | Complete domain name |
| **NSG** | Network Security Group | Virtual firewall rules |
| **UDR** | User-Defined Route | Custom routing rules |
| **VNet** | Virtual Network | Isolated network in Azure |
| **WAF** | Web Application Firewall | Layer 7 protection |

### Data & Applications
| Acronym | Full Form | Description |
|---------|-----------|-------------|
| **ACR** | Azure Container Registry | Container image storage |
| **ADE** | Azure Disk Encryption | VM disk encryption |
| **CMK** | Customer-Managed Key | User-controlled encryption keys |
| **HSM** | Hardware Security Module | Dedicated crypto hardware |
| **MSI** | Managed Service Identity | Now called Managed Identity |
| **SAS** | Shared Access Signature | Limited access token |
| **SSE** | Storage Service Encryption | Storage encryption at rest |
| **TDE** | Transparent Data Encryption | Database encryption |

### Security Operations
| Acronym | Full Form | Description |
|---------|-----------|-------------|
| **CSPM** | Cloud Security Posture Management | Security config assessment |
| **CWPP** | Cloud Workload Protection Platform | Runtime protection |
| **JIT** | Just-In-Time | Temporary VM access |
| **KQL** | Kusto Query Language | Log Analytics query language |
| **MDC** | Microsoft Defender for Cloud | Formerly Azure Security Center |
| **SIEM** | Security Information Event Management | Security log aggregation |
| **SOAR** | Security Orchestration Automated Response | Automated incident response |

---

## Service Decision Trees

### When to Use Which Authentication Method?

```
Hybrid Identity Authentication Decision:
├─ Need simplest setup?
│  └─ Password Hash Sync (PHS) ✓ RECOMMENDED
│
├─ Regulatory requirement: passwords never in cloud?
│  └─ Pass-through Authentication (PTA)
│
├─ Complex requirements (3rd party MFA, on-prem policies)?
│  └─ Federated (ADFS)
│
└─ Cloud-only organization?
   └─ Cloud-only Azure AD (no sync needed)
```

### Network Security Layer Selection

```
Network Security Decision:
├─ Basic port/IP filtering at subnet/NIC level?
│  └─ Network Security Group (NSG) - FREE
│
├─ Need FQDN filtering or threat intelligence?
│  └─ Azure Firewall - ~$1.25/hr + data
│
├─ Need Layer 7 protection for web apps?
│  └─ Web Application Firewall (WAF)
│     ├─ With Application Gateway
│     └─ With Azure Front Door
│
├─ Need DDoS protection for critical workloads?
│  └─ DDoS Protection Standard - ~$3000/month
│
└─ Secure remote access to VMs?
   └─ Azure Bastion - ~$0.19/hr
```

### Data Encryption Strategy

```
Encryption Decision:
├─ Azure Storage?
│  ├─ Default: Microsoft-managed keys ✓
│  └─ Regulatory need: Customer-managed keys (CMK) in Key Vault
│
├─ Azure SQL Database?
│  ├─ Database level: TDE (enabled by default)
│  └─ Column level: Always Encrypted
│
├─ Virtual Machine Disks?
│  ├─ Managed Disks: Encrypted by default
│  └─ Additional: Azure Disk Encryption (BitLocker/dm-crypt)
│
└─ Application Secrets/Keys?
   └─ Azure Key Vault + Managed Identities
```

### Monitoring and Security Tools

```
Security Monitoring Decision:
├─ Need security posture management?
│  └─ Microsoft Defender for Cloud (free CSPM)
│
├─ Need workload protection (VM, SQL, Storage)?
│  └─ Defender for Cloud (paid plans)
│     ├─ Defender for Servers
│     ├─ Defender for SQL
│     └─ Defender for Storage
│
├─ Need SIEM capabilities?
│  └─ Azure Sentinel
│     └─ Ingest logs from: Azure, M365, on-prem, 3rd party
│
├─ Need log aggregation and analysis?
│  └─ Log Analytics Workspace
│
└─ Need compliance reporting?
   └─ Defender for Cloud Regulatory Compliance Dashboard
```

---

## Pricing Quick Reference

### Key Services Cost Estimates (US East)

| Service | Pricing Model | Typical Monthly Cost |
|---------|---------------|---------------------|
| **Azure AD Premium P1** | Per user | $6/user/month |
| **Azure AD Premium P2** | Per user | $9/user/month |
| **Azure Firewall** | Per deployment + data | ~$900 + data processed |
| **DDoS Protection Standard** | Per plan | ~$2,944/month |
| **Azure Bastion** | Per hour | ~$140/month (continuous) |
| **Key Vault** | Per operation | $0.03 per 10,000 operations |
| **Defender for Cloud** | Per resource | $15/server/month |
| **Azure Sentinel** | Per GB ingested | $2.30/GB (first 100GB/day) |
| **Log Analytics** | Per GB ingested | $2.30/GB (pay-as-you-go) |

### Cost Optimization Tips
1. **Use Azure AD B2B for external users** - Only license internal users
2. **Start with DDoS Basic** (free) - Upgrade to Standard only if needed
3. **Use NSGs first** - Add Azure Firewall only when FQDN filtering needed
4. **Managed Identities are free** - No extra cost vs service principals
5. **Defender for Cloud free tier** - Start with CSPM before enabling paid protections
6. **Sentinel data retention** - Default 90 days free, then $0.10/GB/month

---

## Final Exam Strategy

### Week Before Exam

#### **Monday - Wednesday: Focused Review**
- ✅ Review all 4 domain study files
- ✅ Practice KQL queries in Log Analytics
- ✅ Memorize all service comparisons
- ✅ Review all "Exam Tips" sections

#### **Thursday: Practice Exam #1**
- Take full practice exam (timed)
- Score and identify weak areas
- Deep dive into missed topics

#### **Friday: Practice Exam #2**
- Take second practice exam
- Focus on improved areas
- Review all explanations

#### **Saturday: Final Review**
- Review all "Common Exam Traps"
- Practice Azure Portal navigation
- Run through command reference
- Light review only - avoid cramming

#### **Sunday: Rest**
- No studying
- Good sleep
- Stay hydrated

### Day of Exam

**Before the Exam:**
- ✅ Arrive 30 minutes early (online: test equipment)
- ✅ Have valid ID ready
- ✅ Clear desk (online exams)
- ✅ Have water available
- ✅ Use restroom before starting

**During the Exam:**
1. **Read each question twice** - Watch for words like "NOT", "EXCEPT", "LEAST"
2. **Flag uncertain questions** - Come back to them
3. **Manage time** - ~2-3 minutes per question
4. **Case studies first** - Appear at start, reference throughout
5. **Eliminate wrong answers** - Narrow down options
6. **Trust your preparation** - First instinct often correct

### Question Type Strategies

#### **Multiple Choice:**
- Read all options before answering
- Eliminate obviously wrong answers
- Watch for "all of the above" and "none of the above"
- Look for keywords that match scenarios

#### **Drag and Drop:**
- Usually ordered sequences or grouping
- Think about dependencies and order
- Common patterns: authentication flow, deployment steps

#### **Case Studies:**
- Read the entire scenario first
- Note key requirements and constraints
- Reference back to scenario for each question
- Watch for conflicting requirements

### Keywords to Watch For

**High Priority Keywords:**
- "MOST cost-effective" → Usually simpler/free option
- "LEAST administrative effort" → Managed services, automation
- "MOST secure" → Usually more complex/additional layers
- "Regulatory compliance" → Specific tools (Defender, compliance dashboard)
- "Real-time" → Sentinel, streaming analytics
- "Just-in-time" → PIM, JIT VM access

**Action Keywords:**
- "Implement" → Actual configuration steps
- "Configure" → Settings and parameters
- "Monitor" → Logs, alerts, analytics
- "Troubleshoot" → Diagnostic and fix scenarios

### Common Question Patterns

1. **"Which service should you use?"**
   - Match requirements to service capabilities
   - Consider overlapping services (NSG vs Firewall)

2. **"What is the minimum [license/tier/configuration]?"**
   - Know feature requirements (P1 vs P2)
   - Understand service tiers

3. **"Which two actions should you perform?"**
   - Look for complementary actions
   - Often involves both configuration and validation

4. **"You need to ensure..."**
   - Implementation questions
   - Usually specific technical steps

---

## Red Flags and Instant Eliminators

### Things Azure AD CANNOT Do:
- ❌ Use Group Policy (that's AD DS)
- ❌ Support Kerberos/NTLM natively (that's AD DS)
- ❌ Have OUs, forests, or trees (flat structure)
- ❌ Use LDAP queries (uses Graph API instead)

### Things NSGs CANNOT Do:
- ❌ Filter by FQDN (need Azure Firewall)
- ❌ Inspect packet payloads (Layer 3/4 only)
- ❌ Apply threat intelligence (need Firewall)

### Things Key Vault CANNOT Do:
- ❌ Be disabled on storage (always encrypted)
- ❌ Store large files (use storage instead)
- ❌ Have soft delete disabled (mandatory now)

### Things That Are Always Free:
- ✅ Azure AD Basic features
- ✅ NSGs
- ✅ DDoS Basic
- ✅ Defender for Cloud CSPM
- ✅ Managed Identities
- ✅ Storage encryption at rest

---

## Final Checklist

### The Night Before:
- [ ] Know your exam time and location
- [ ] Test equipment (for online exams)
- [ ] Have valid ID ready
- [ ] Get good sleep (minimum 7 hours)
- [ ] Light review only - no cramming

### Must Know By Heart:
- [ ] All authentication methods and when to use them
- [ ] NSG vs Azure Firewall differences
- [ ] Service endpoints vs Private endpoints
- [ ] Customer-managed vs Microsoft-managed keys
- [ ] PIM and Conditional Access capabilities
- [ ] Defender for Cloud vs Sentinel use cases
- [ ] All acronyms in "Essential Acronyms" section
- [ ] KQL query basics

### Confidence Builders:
- [ ] You've reviewed all 4 domain files
- [ ] You've taken at least 2 practice exams
- [ ] You've practiced in Azure Portal
- [ ] You understand service comparisons
- [ ] You know the common traps

---

## Remember:

### ⭐ You need 700/1000 to pass - that's 70%
### ⭐ It's okay to not know everything
### ⭐ Elimination technique works
### ⭐ The exam is designed to test practical knowledge
### ⭐ Hands-on experience > Pure memorization
### ⭐ Stay calm and manage your time

---

## Additional Resources

### Microsoft Official:
- Microsoft Learn: https://learn.microsoft.com/certifications/exams/az-500
- Azure Documentation: https://docs.microsoft.com/azure/security
- Microsoft Security Blog: https://www.microsoft.com/security/blog

### Practice:
- Microsoft Learn Sandbox (free Azure access)
- Azure Free Trial (12 months free services)
- Practice Exams (MeasureUp, Whizlabs, Udemy)

### Communities:
- Reddit: r/AzureCertification
- Microsoft Tech Community
- LinkedIn Azure Security Groups

---

**Good Luck with Your AZ-500 Certification!** 🎉

**Remember:** This certification validates your expertise in implementing, managing, and monitoring security for Azure. Use it to advance your career in cloud security!

---

*Study guide generated from: AZ-500 Microsoft Azure Security Technologies Certification materials*  
*Last updated: October 2025*
