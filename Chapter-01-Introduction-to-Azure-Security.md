# Chapter 01: Introduction to Azure Security

## 📋 Overview

This chapter introduces fundamental Azure security concepts, the shared responsibility model, and how to set up a practice environment for hands-on learning.

---

## 🎯 Learning Objectives

- Understand the Azure security landscape
- Learn the shared responsibility model
- Understand security in the cloud vs. security of the cloud
- Set up a practice Azure environment
- Navigate Azure security services

---

## 🔐 Azure Security Fundamentals

### What is Azure Security?

Azure security is a **comprehensive set of tools, services, and practices** designed to:
- Protect data and applications
- Prevent, detect, and respond to threats
- Ensure compliance with regulations
- Maintain business continuity

### Security Pillars in Azure

1. **Confidentiality** - Data protection and access control
2. **Integrity** - Data accuracy and trustworthiness
3. **Availability** - Service uptime and resilience
4. **Authentication** - Identity verification
5. **Authorization** - Access rights management
6. **Non-repudiation** - Accountability and audit trails

---

## 🤝 Shared Responsibility Model

### Core Concept

Security responsibilities are **shared between Microsoft and the customer** based on the service model.

```
┌─────────────────────────────────────────────────────┐
│                   Customer Always                    │
│  - Data & Content                                   │
│  - Account & Access Management                      │
│  - Identity & Directory Infrastructure              │
├─────────────────────────────────────────────────────┤
│              Shared Responsibilities                 │
│  SaaS: Identity, Applications, Network Controls     │
│  PaaS: Network Controls, Applications               │
│  IaaS: Operating System, Network, Applications      │
├─────────────────────────────────────────────────────┤
│                 Microsoft Always                     │
│  - Physical Datacenter Security                     │
│  - Physical Network                                 │
│  - Physical Hosts                                   │
└─────────────────────────────────────────────────────┘
```

### Responsibility Matrix

| Component | SaaS (M365) | PaaS (App Service) | IaaS (VMs) | On-Premises |
|-----------|-------------|-------------------|------------|-------------|
| Data & Information | **Customer** | **Customer** | **Customer** | **Customer** |
| Devices | **Customer** | **Customer** | **Customer** | **Customer** |
| Accounts & Identities | **Customer** | **Customer** | **Customer** | **Customer** |
| Identity Infrastructure | Shared | **Customer** | **Customer** | **Customer** |
| Applications | Microsoft | Shared | **Customer** | **Customer** |
| Network Controls | Microsoft | Shared | **Customer** | **Customer** |
| Operating System | Microsoft | Microsoft | **Customer** | **Customer** |
| Physical Hosts | Microsoft | Microsoft | Microsoft | **Customer** |
| Physical Network | Microsoft | Microsoft | Microsoft | **Customer** |
| Physical Datacenter | Microsoft | Microsoft | Microsoft | **Customer** |

### Key Takeaways

- **On-Premises:** Customer responsible for everything
- **IaaS:** Customer manages OS and above; Microsoft manages hardware
- **PaaS:** Shared responsibility for apps and network; Microsoft manages OS and below
- **SaaS:** Microsoft manages almost everything; customer manages data and access

---

## 🏗️ Azure Security Services Overview

### Identity & Access Management
- **Azure Active Directory (AAD)** - Cloud identity service
- **Privileged Identity Management (PIM)** - Just-in-time privileged access
- **Identity Protection** - Risk-based conditional access
- **Azure AD B2B/B2C** - External user management

### Network Security
- **Azure Firewall** - Managed firewall service
- **Network Security Groups (NSG)** - Virtual network filtering
- **Application Gateway with WAF** - Web application firewall
- **DDoS Protection** - Volumetric attack mitigation
- **Azure Bastion** - Secure RDP/SSH access

### Platform Protection
- **Microsoft Defender for Cloud** - Cloud security posture management
- **Azure Policy** - Compliance and governance
- **Azure Blueprints** - Repeatable resource deployment
- **Resource Locks** - Prevent accidental deletion

### Data Protection
- **Azure Key Vault** - Secrets, keys, and certificate management
- **Storage Service Encryption** - Encryption at rest
- **Azure Disk Encryption** - VM disk encryption
- **Azure Information Protection** - Data classification and protection

### Threat Protection & Monitoring
- **Microsoft Sentinel** - Cloud-native SIEM/SOAR
- **Microsoft Defender for Endpoint** - Endpoint detection and response
- **Azure Monitor** - Logging and analytics
- **Log Analytics** - Centralized log storage

---

## 🧪 Setting Up Practice Environment

### Step 1: Create Azure Free Account

**What You Get:**
- **$200 credit** for 30 days
- **12 months** of popular free services
- **25+ services** always free

**Requirements:**
- Microsoft account (personal or work)
- Credit card (for verification only)
- Phone number

**Process:**
```bash
1. Go to: https://azure.microsoft.com/free/
2. Click "Start free"
3. Sign in with Microsoft account
4. Complete profile information
5. Verify identity (SMS/Call)
6. Add credit card details
7. Accept agreement
```

### Step 2: Enable Azure AD Premium P2 Trial

**Why You Need It:**
- Conditional Access
- Identity Protection
- Privileged Identity Management
- Access Reviews

**Steps:**
```
1. Navigate to Azure AD → Overview
2. Click "Free trial" under Premium features
3. Select "Free trial" for Premium P2
4. Click "Activate"
5. Trial valid for 30 days
```

### Step 3: Create Test Resources

**Basic Lab Setup:**
```powershell
# Create Resource Group
New-AzResourceGroup -Name "AZ500-Lab-RG" -Location "East US"

# Create Virtual Network
$vnet = New-AzVirtualNetwork `
  -ResourceGroupName "AZ500-Lab-RG" `
  -Name "AZ500-VNet" `
  -AddressPrefix "10.0.0.0/16" `
  -Location "East US"

# Create Subnet
$subnetConfig = Add-AzVirtualNetworkSubnetConfig `
  -Name "Default" `
  -AddressPrefix "10.0.1.0/24" `
  -VirtualNetwork $vnet

$vnet | Set-AzVirtualNetwork

# Create Network Security Group
New-AzNetworkSecurityGroup `
  -ResourceGroupName "AZ500-Lab-RG" `
  -Name "AZ500-NSG" `
  -Location "East US"
```

### Step 4: Install Required Tools

**Azure CLI:**
```bash
# Windows (PowerShell)
Invoke-WebRequest -Uri https://aka.ms/installazurecliwindows -OutFile .\AzureCLI.msi
Start-Process msiexec.exe -Wait -ArgumentList '/I AzureCLI.msi /quiet'

# macOS
brew update && brew install azure-cli

# Linux
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash
```

**Azure PowerShell:**
```powershell
Install-Module -Name Az -Scope CurrentUser -Repository PSGallery -Force
Connect-AzAccount
```

**Visual Studio Code Extensions:**
- Azure Account
- Azure CLI Tools
- Azure Resource Manager Tools
- Bicep

---

## 🔍 Azure Security Architecture

### Defense in Depth Strategy

```
┌─────────────────────────────────────┐
│        Data (Encryption)            │  ← Innermost layer
├─────────────────────────────────────┤
│    Application (App Security)       │
├─────────────────────────────────────┤
│    Compute (VM Security, Patching)  │
├─────────────────────────────────────┤
│    Network (NSG, Firewall, DDoS)    │
├─────────────────────────────────────┤
│    Perimeter (WAF, DDoS)            │
├─────────────────────────────────────┤
│    Identity (AAD, MFA, CA)          │
├─────────────────────────────────────┤
│    Physical (Datacenter Security)   │  ← Outermost layer
└─────────────────────────────────────┘
```

### Zero Trust Model

**Core Principles:**
1. **Verify explicitly** - Always authenticate and authorize
2. **Use least privilege** - Just-enough-access (JEA), just-in-time (JIT)
3. **Assume breach** - Minimize blast radius, verify end-to-end

**Implementation in Azure:**
- Strong identity verification (Azure AD + MFA)
- Conditional Access policies
- Micro-segmentation (NSGs, ASGs)
- Encryption everywhere (in-transit and at-rest)
- Analytics and visibility (Sentinel, Defender)
- Automated threat response

---

## 🌐 Azure Security Compliance

### Compliance Frameworks Supported

| Framework | Description | Key Industries |
|-----------|-------------|----------------|
| **ISO 27001** | Information security management | All |
| **SOC 1/2/3** | Service Organization Controls | Financial, Healthcare |
| **HIPAA** | Health Insurance Portability | Healthcare |
| **GDPR** | General Data Protection Regulation | EU operations |
| **PCI DSS** | Payment Card Industry | E-commerce, Retail |
| **FedRAMP** | Federal Risk Authorization | US Government |
| **NIST** | National Institute of Standards | Government, Critical Infrastructure |

### Compliance Tools in Azure

- **Microsoft Compliance Manager** - Compliance score and recommendations
- **Azure Policy** - Enforce organizational standards
- **Azure Blueprints** - Deploy compliant environments
- **Service Trust Portal** - Access compliance documentation

---

## 🔧 Essential Azure Security Tools

### Azure Portal Security Features

**Security Center (now Defender for Cloud):**
- Secure Score
- Recommendations
- Alerts and incidents
- Regulatory compliance
- Workload protections

**Azure AD Portal:**
- User and group management
- Conditional Access
- Identity Protection
- Privileged Identity Management
- Access reviews

### Command-Line Tools

**Azure CLI - Security Commands:**
```bash
# List security assessments
az security assessment list

# Get secure score
az security secure-score-controls list

# List security alerts
az security alert list

# Enable Defender for Cloud
az security pricing create --name VirtualMachines --tier Standard
```

**PowerShell - Security Commands:**
```powershell
# Get Azure AD users
Get-AzADUser

# Get role assignments
Get-AzRoleAssignment

# Get security recommendations
Get-AzSecurityRecommendation

# Enable diagnostic settings
Set-AzDiagnosticSetting
```

---

## 📊 Key Concepts & Terminology

### Security Terminology

| Term | Definition | Example |
|------|------------|---------|
| **Principal** | Entity requesting access | User, service principal, managed identity |
| **Role** | Collection of permissions | Owner, Contributor, Reader |
| **Scope** | Resources the access applies to | Subscription, Resource Group, Resource |
| **Assignment** | Linking principal to role at scope | Assign "User A" "Contributor" role on "RG-1" |
| **Threat** | Potential cause of incident | Malware, phishing, DDoS |
| **Vulnerability** | Weakness that can be exploited | Unpatched software, weak passwords |
| **Risk** | Likelihood × Impact | High risk: SQL injection on public database |

### Authentication vs. Authorization

```
Authentication (AuthN):          Authorization (AuthZ):
"Who are you?"                  "What can you do?"

Methods:                         Methods:
- Password                      - RBAC (Role-Based)
- MFA                          - ABAC (Attribute-Based)
- Certificate                   - ACL (Access Control List)
- Biometric                    - Conditional Access

Azure Services:                  Azure Services:
- Azure AD                      - Azure RBAC
- Azure AD B2C                  - Azure Policy
- ADFS                         - Resource Locks
```

---

## ⚠️ Common Security Threats in Azure

### Top Attack Vectors

1. **Identity Compromise**
   - Weak passwords
   - No MFA
   - Phishing attacks
   - Credential stuffing

2. **Misconfiguration**
   - Public storage containers
   - Open management ports
   - Weak NSG rules
   - No encryption

3. **Insider Threats**
   - Excessive permissions
   - No monitoring
   - Shared accounts
   - No PIM

4. **Data Exfiltration**
   - No data classification
   - No DLP policies
   - Unencrypted data
   - No network monitoring

### Mitigation Strategies

| Threat | Mitigation |
|--------|------------|
| Identity Compromise | MFA, Conditional Access, Identity Protection |
| Misconfiguration | Azure Policy, Defender for Cloud, Secure Score |
| Insider Threats | PIM, RBAC, Audit logs, Access Reviews |
| Data Exfiltration | Encryption, Private Endpoints, DLP, Sentinel |

---

## 💡 Exam Tips

### High-Probability Topics

1. ✅ **Shared Responsibility Model** - Know what customer vs. Microsoft manages
2. ✅ **Defense in Depth** - Understand layered security approach
3. ✅ **Zero Trust Principles** - Verify explicitly, least privilege, assume breach
4. ✅ **Security Services** - Know when to use each service
5. ✅ **Compliance** - Understand compliance offerings and tools

### Common Exam Scenarios

**Scenario 1:** "Company needs to prevent accidental deletion of critical resources"
- **Answer:** Resource Locks (CanNotDelete or ReadOnly)

**Scenario 2:** "Ensure all VMs have antimalware extension installed"
- **Answer:** Azure Policy with DeployIfNotExists effect

**Scenario 3:** "Need centralized security monitoring across all subscriptions"
- **Answer:** Microsoft Defender for Cloud with Azure Arc for hybrid

**Scenario 4:** "Comply with GDPR and need compliance documentation"
- **Answer:** Service Trust Portal + Compliance Manager

**Scenario 5:** "Want to know current security posture and recommendations"
- **Answer:** Defender for Cloud Secure Score

### Question Traps to Avoid

❌ **Trap:** Assuming Microsoft manages everything in the cloud  
✅ **Reality:** Customer ALWAYS manages data, identities, and accounts

❌ **Trap:** Thinking Azure Security Center and Microsoft Defender are different  
✅ **Reality:** Azure Security Center was rebranded to Microsoft Defender for Cloud

❌ **Trap:** Confusing Azure Firewall with NSG  
✅ **Reality:** Azure Firewall is centralized (hub), NSG is distributed (spoke)

❌ **Trap:** Using Azure AD Domain Services for regular cloud apps  
✅ **Reality:** Azure AD Domain Services is for legacy apps needing LDAP/Kerberos

❌ **Trap:** Thinking you can delete locked resources  
✅ **Reality:** Resource lock prevents deletion even for Owners

### Memory Aids

**Shared Responsibility - "DANI CA OPNP"**
- **D**ata - Customer
- **A**ccounts - Customer
- **N**etwork - Shared
- **I**dentity - Customer
- **C**ompute - Shared
- **A**pplications - Shared
- **O**S - Depends
- **P**hysical - Microsoft
- **N**etwork Hardware - Microsoft
- **P**hysical Datacenter - Microsoft

**Defense in Depth Layers - "DPCNPIA"**
- **D**ata
- **P**rocess (Application)
- **C**ompute
- **N**etwork
- **P**erimeter
- **I**dentity & Access
- **P**hysical Security

---

## 🎓 Hands-On Practice Labs

### Lab 1: Navigate Azure Security Services
```
Objective: Familiarize with Azure security tools
Duration: 30 minutes

Tasks:
1. Access Microsoft Defender for Cloud
2. Review Secure Score
3. Explore recommendations
4. Check compliance dashboard
5. Review security alerts (if any)
```

### Lab 2: Enable Defender Plans
```
Objective: Enable enhanced security features
Duration: 20 minutes

Tasks:
1. Navigate to Defender for Cloud
2. Go to Environment Settings
3. Select subscription
4. Enable Defender plans:
   - Servers
   - App Service
   - Storage
   - SQL databases
   - Key Vault
5. Review pricing
```

### Lab 3: Create Test Environment
```
Objective: Build practice infrastructure
Duration: 45 minutes

Resources to Create:
- 1 Resource Group
- 1 Virtual Network (3 subnets)
- 2 Network Security Groups
- 1 Windows VM
- 1 Linux VM
- 1 Storage Account
- 1 Key Vault
```

---

## 📚 Additional Resources

### Microsoft Documentation
- [Azure Security Documentation](https://docs.microsoft.com/azure/security/)
- [Shared Responsibility Model](https://docs.microsoft.com/azure/security/fundamentals/shared-responsibility)
- [Azure Security Benchmarks](https://docs.microsoft.com/security/benchmark/azure/)

### Microsoft Learn Modules
- [Describe security concepts and methodologies](https://learn.microsoft.com/training/modules/describe-security-concepts-methodologies/)
- [Introduction to Azure Security](https://learn.microsoft.com/training/modules/intro-to-azure-security/)

### Best Practices
- [Azure Security Best Practices](https://docs.microsoft.com/azure/security/fundamentals/best-practices-and-patterns)
- [Cloud Adoption Framework - Security](https://docs.microsoft.com/azure/cloud-adoption-framework/secure/)

---

## 📝 Chapter Summary

### Key Points to Remember

1. **Security is shared** between Microsoft and customer based on service model
2. **Defense in depth** uses multiple layers of security controls
3. **Zero Trust** assumes breach and verifies everything
4. **Identity is the perimeter** in modern cloud security
5. **Compliance** is built into Azure with multiple frameworks supported
6. **Practice environment** is essential for hands-on learning
7. **Defender for Cloud** is the central security management tool
8. **Azure AD** is the foundation for identity security

### Prerequisites Completed ✅
- Azure free account created
- Azure AD Premium P2 trial activated
- Azure CLI and PowerShell installed
- Basic test environment deployed

### Next Chapter Preview
Chapter 2 will dive deep into **Azure Active Directory**, covering:
- Azure AD architecture and components
- User and group management
- Azure AD roles
- Service principals and managed identities
- Hybrid identity concepts

---

**End of Chapter 01** | [Next: Chapter 02 - Understanding Azure AD →](./Chapter-02-Understanding-Azure-AD.md)
