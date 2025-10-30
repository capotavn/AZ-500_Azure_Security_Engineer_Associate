# Chapter 13: Azure Security Operations & Governance

## 📋 Overview

This chapter covers security operations in Azure, including Microsoft Defender for Cloud, Microsoft Sentinel, Azure Policy, compliance management, and security best practices for maintaining a secure cloud environment.

---

## 🎯 Learning Objectives

- Implement Microsoft Defender for Cloud
- Configure and use Microsoft Sentinel (SIEM/SOAR)
- Implement Azure Policy for governance
- Configure security baselines and compliance
- Manage Update Management
- Implement Azure Arc for hybrid security
- Configure just-in-time (JIT) VM access
- Use Kusto Query Language (KQL) for security analysis

---

## 🛡️ Microsoft Defender for Cloud

### Overview

**Formerly:** Azure Security Center + Azure Defender  
**Purpose:** Cloud Security Posture Management (CSPM) + Cloud Workload Protection Platform (CWPP)

### Core Capabilities

```
Microsoft Defender for Cloud
├── Security Posture Management (CSPM)
│   ├── Secure Score
│   ├── Security Recommendations
│   ├── Compliance Dashboard
│   └── Asset Inventory
└── Workload Protection (CWPP)
    ├── Defender for Servers
    ├── Defender for Storage
    ├── Defender for SQL
    ├── Defender for Containers
    ├── Defender for App Service
    ├── Defender for Key Vault
    ├── Defender for DNS
    └── Defender for Resource Manager
```

### Pricing Tiers

| Plan | Cost | Features |
|------|------|----------|
| **Free (Foundational CSPM)** | $0 | Secure Score, Recommendations, Basic compliance |
| **Defender Plans** | Per resource | Threat protection, JIT, File integrity, Advanced features |

### Defender Plans Pricing (Approximate)

| Plan | Monthly Cost | Protection |
|------|-------------|------------|
| **Servers** | $15/server | VM threat protection, JIT, FIM |
| **App Service** | $15/App Service plan | Web app threat protection |
| **Storage** | $10/10K transactions | Malware detection, anomaly detection |
| **SQL** | $15/server | Database threat protection |
| **Containers** | $7/vCore | Container security, image scanning |
| **Key Vault** | $0.02/10K transactions | Anomaly detection |
| **DNS** | $0.30/1M queries | DNS threat detection |
| **Resource Manager** | $3/subscription | Control plane protection |

---

## 📊 Secure Score

### What is Secure Score?

A **percentage representation** of your security posture:
- Current Score / Maximum Score × 100
- Higher score = better security
- Actionable recommendations to improve

### Score Components

```
Secure Score = Σ (Completed Security Controls) / Σ (All Security Controls)

Example:
- Total possible points: 200
- Current points: 140
- Secure Score: 70%
```

### Security Controls

| Control | Max Points | Example Recommendation |
|---------|-----------|------------------------|
| **Enable MFA** | 10 | Require MFA for privileged accounts |
| **Remediate vulnerabilities** | 6 | Install system updates |
| **Encrypt data** | 4 | Enable encryption for storage accounts |
| **Protect resources** | 6 | Apply NSG to subnets |
| **Secure management ports** | 8 | Enable JIT VM access |

### Improve Secure Score

**Portal:**
```
Defender for Cloud → Secure Score
├── View recommendations
├── Filter by severity (High/Medium/Low)
├── Implement fixes
└── Track score improvement
```

**PowerShell:**
```powershell
# Get secure score
Get-AzSecuritySecureScore

# Get recommendations
Get-AzSecurityRecommendation | Where-Object {$_.State -eq "Active"}

# Get specific recommendation details
Get-AzSecurityRecommendation -Name "<recommendation-name>"
```

---

## 🔐 Just-in-Time (JIT) VM Access

### Overview

Reduces exposure to brute-force attacks by:
- Closing management ports by default
- Opening ports only when needed
- Limiting access duration (hours)
- Restricting source IPs

### How JIT Works

```
Normal (Without JIT):
VM → RDP/SSH ports always open → 🔓 Vulnerable

With JIT:
VM → Ports closed → 🔒 Protected
     ↓
User requests access → Azure AD authentication → Approval
     ↓
Ports open temporarily (3 hours) → ⏰ Time-limited
     ↓
Access expires → Ports close automatically → 🔒 Protected again
```

### Configure JIT

**Portal:**
```
Defender for Cloud → Workload protections
→ Just-in-time VM access
├── Select VM
├── Enable JIT
├── Configure ports:
│   ├── Port: 22 (SSH) or 3389 (RDP)
│   ├── Protocol: TCP
│   ├── Maximum request time: 3 hours
│   └── Allowed source IPs: Any / Specific
└── Save
```

**PowerShell:**
```powershell
# Enable JIT access
$jitConfig = New-AzJitNetworkAccessPolicy `
    -Kind "Basic" `
    -Location "East US" `
    -Name "JIT-Policy" `
    -ResourceGroupName "MyRG" `
    -VirtualMachine @{
        Id = "/subscriptions/<sub>/resourceGroups/MyRG/providers/Microsoft.Compute/virtualMachines/MyVM"
        Ports = @{
            Number = 3389
            Protocol = "TCP"
            MaxRequestAccessDuration = "PT3H"
        }
    }

# Request JIT access
Start-AzJitNetworkAccessPolicy `
    -ResourceGroupName "MyRG" `
    -Name "JIT-Policy" `
    -VirtualMachine @{
        Id = "<vm-resource-id>"
        Ports = @{
            Number = 3389
            EndTimeUtc = (Get-Date).AddHours(3)
        }
    }
```

**Request Access (Portal):**
```
VM → Connect → Request access
├── Select port
├── Specify source IP
├── Set duration (1-3 hours)
└── Request
```

---

## 📂 File Integrity Monitoring (FIM)

### Overview

Tracks changes to:
- Operating system files
- Registry keys
- Application files
- Security policies

**Use Cases:**
- Detect unauthorized changes
- Compliance auditing
- Malware detection
- Configuration drift

### Enable FIM

**Requirements:**
- Log Analytics workspace
- Microsoft Defender for Servers (Plan 2)

**Portal:**
```
Defender for Cloud → Workload protections
→ File Integrity Monitoring
├── Select workspace
├── Enable FIM
├── Configure:
│   ├── Windows files
│   ├── Linux files
│   ├── Registry keys
│   └── File content tracking
└── Save
```

**Default Monitored Items:**

**Windows:**
- `C:\Windows\System32\drivers\`
- Registry: `HKLM\Software\Microsoft\Windows\CurrentVersion\Run`
- `C:\Program Files\`

**Linux:**
- `/etc/`
- `/usr/bin/`
- `/bin/`
- `/sbin/`

### View FIM Changes

```kusto
// KQL Query in Log Analytics
ConfigurationChange
| where TimeGenerated > ago(24h)
| where ConfigChangeType == "Files"
| project TimeGenerated, Computer, FieldsChanged, FileSystemPath
| order by TimeGenerated desc
```

---

## 🚨 Microsoft Sentinel

### Overview

Microsoft Sentinel is a **cloud-native SIEM (Security Information and Event Management)** and **SOAR (Security Orchestration, Automation, and Response)** solution.

### Architecture

```
Data Sources → Data Connectors → Sentinel Workspace
                                        ↓
                            ┌───────────┴───────────┐
                            │                       │
                    Analytics Rules           Workbooks
                            ↓                       ↓
                        Incidents            Dashboards
                            ↓
                    Automation (Playbooks)
```

### Key Components

**1. Data Connectors**
- Azure services (Activity logs, Defender alerts)
- Microsoft solutions (M365, Defender XDR)
- Third-party (Palo Alto, Check Point, AWS)
- Custom logs (via API)

**2. Analytics Rules**
- Scheduled queries (KQL)
- Microsoft security alerts
- Fusion (ML-based)
- Anomaly detection

**3. Incidents**
- Grouped alerts
- Investigation tools
- Assignment and status tracking

**4. Workbooks**
- Interactive dashboards
- Visualizations
- Templates available

**5. Playbooks**
- Azure Logic Apps
- Automated responses
- Integration with third-party tools

---

## 🔧 Setting Up Microsoft Sentinel

### Prerequisites

- Azure subscription
- Log Analytics workspace
- Appropriate permissions (Sentinel Contributor)

### Create Sentinel Workspace

**Portal:**
```
1. Search "Microsoft Sentinel"
2. Click "+ Create"
3. Select or create Log Analytics workspace
4. Add Microsoft Sentinel
5. Configure data retention (default: 90 days)
```

**PowerShell:**
```powershell
# Create Log Analytics workspace
New-AzOperationalInsightsWorkspace `
    -ResourceGroupName "Sentinel-RG" `
    -Name "Sentinel-Workspace" `
    -Location "East US"

# Enable Sentinel
$workspace = Get-AzOperationalInsightsWorkspace `
    -ResourceGroupName "Sentinel-RG" `
    -Name "Sentinel-Workspace"

# Sentinel is enabled by connecting it to workspace in portal
# No direct PowerShell command; use ARM template or portal
```

### Connect Data Sources

**Azure Activity Logs:**
```
Sentinel → Data connectors
→ Azure Activity
├── Open connector page
├── Select subscriptions
└── Connect
```

**Microsoft Defender for Cloud:**
```
Sentinel → Data connectors
→ Microsoft Defender for Cloud
├── Open connector page
├── Select subscriptions
├── Choose: Incidents, Alerts, or both
└── Connect
```

**Office 365:**
```
Sentinel → Data connectors
→ Office 365
├── Open connector page
├── Select data types:
│   ├── Exchange
│   ├── SharePoint
│   └── Teams
└── Connect
```

---

## 📜 Analytics Rules in Sentinel

### Rule Types

| Type | Description | Use Case |
|------|-------------|----------|
| **Scheduled** | KQL query run on schedule | Custom detection logic |
| **Microsoft incident creation** | From other Microsoft services | Defender for Cloud alerts |
| **Fusion** | ML-based multi-stage attacks | Advanced threats |
| **Anomaly** | Statistical anomalies | Behavioral analysis |

### Create Scheduled Analytics Rule

**Portal:**
```
Sentinel → Analytics → + Create
→ Scheduled query rule
├── General:
│   ├── Name: "Failed Sign-in Attempts"
│   ├── Description
│   ├── Tactics: Credential Access
│   └── Severity: Medium
├── Rule logic:
│   ├── KQL query
│   ├── Query scheduling (every 5 minutes)
│   └── Alert threshold
├── Incident settings:
│   ├── Create incidents: Yes
│   ├── Alert grouping
│   └── Suppression
└── Automated response
```

**Example KQL Query:**
```kusto
// Detect 5+ failed sign-ins from same IP in 10 minutes
SigninLogs
| where TimeGenerated > ago(10m)
| where ResultType != 0  // Failed sign-in
| summarize FailedCount = count() by IPAddress, UserPrincipalName
| where FailedCount >= 5
```

### Built-in Analytics Rules

**Enable Template Rules:**
```
Sentinel → Analytics → Rule templates
├── Filter by data source
├── Select rule template
├── Create rule from template
└── Configure and enable
```

**Popular Templates:**
- Brute force attacks
- Malware detected
- Anomalous sign-ins
- Privilege escalation
- Data exfiltration

---

## 🔍 Investigating Incidents

### Incident Properties

```
Incident
├── Title & Description
├── Severity (Low/Medium/High/Critical)
├── Status (New/Active/Closed)
├── Owner (Assigned user)
├── Alerts (Associated alerts)
├── Entities (Users, IPs, Hosts)
├── Timeline
└── Comments
```

### Investigation Process

**1. Review Incident:**
```
Sentinel → Incidents
├── Select incident
├── View details
├── Check entities involved
└── Review alerts
```

**2. Investigate:**
```
Incident → Investigate
├── Entity graph (visual)
├── Related events
├── User activity
├── IP reputation
└── Host information
```

**3. Take Action:**
```
Options:
├── Assign to analyst
├── Change severity
├── Add comments
├── Run playbook
├── Create hunting query
└── Close incident
```

**4. Remediate:**
```
Actions:
├── Block IP (NSG rule)
├── Disable user account
├── Reset password
├── Isolate machine
└── Document resolution
```

---

## 🤖 Automation with Playbooks

### What are Playbooks?

Playbooks are **Azure Logic Apps** that automate responses:
- Enrichment (get user info, IP reputation)
- Notification (email, Teams, Slack)
- Remediation (block IP, disable user)
- Ticketing (create ServiceNow ticket)

### Example Playbook: Block IP

**Workflow:**
```
1. Trigger: When Sentinel alert is created
2. Get IP address from alert
3. Check if IP is already blocked
4. If not blocked:
   a. Add NSG rule to block IP
   b. Send Teams notification
   c. Add comment to incident
5. End
```

**Create Playbook:**
```
Sentinel → Automation → + Create
→ Playbook with incident trigger
├── Select subscription
├── Resource group
├── Playbook name
├── Region
└── Associate with Sentinel workspace
```

**Logic App Designer:**
```
Trigger: Microsoft Sentinel Incident
    ↓
Get IP entities from incident
    ↓
For each IP:
    ↓
Check if exists in NSG deny rule
    ↓
If not exists:
    ↓
Add NSG rule to deny IP
    ↓
Post message to Teams channel
    ↓
Add comment to incident
```

---

## 📈 Workbooks & Dashboards

### Built-in Workbooks

**Available Templates:**
- Azure Activity
- Azure AD Sign-in logs
- Office 365
- Identity & Access
- Threat Intelligence
- Insecure Protocols

**Enable Workbook:**
```
Sentinel → Workbooks → Templates
├── Select template
├── Save
└── View workbook
```

### Create Custom Workbook

**Example: Failed Sign-ins Dashboard**

**KQL Queries:**
```kusto
// Failed sign-ins by location
SigninLogs
| where TimeGenerated > ago(24h)
| where ResultType != 0
| summarize Count = count() by Location
| render piechart

// Failed sign-ins trend
SigninLogs
| where TimeGenerated > ago(7d)
| where ResultType != 0
| summarize Count = count() by bin(TimeGenerated, 1h)
| render timechart

// Top users with failed sign-ins
SigninLogs
| where TimeGenerated > ago(24h)
| where ResultType != 0
| summarize Count = count() by UserPrincipalName
| top 10 by Count desc
| render barchart
```

---

## 📏 Azure Policy

### Overview

Azure Policy helps enforce organizational standards and assess compliance at scale.

### Policy Definition Structure

```json
{
  "properties": {
    "displayName": "Require tag on resources",
    "description": "Enforces a required tag and its value",
    "mode": "Indexed",
    "policyRule": {
      "if": {
        "field": "[concat('tags[', parameters('tagName'), ']')]",
        "exists": "false"
      },
      "then": {
        "effect": "deny"
      }
    }
  }
}
```

### Policy Effects

| Effect | Behavior |
|--------|----------|
| **Deny** | Prevent resource creation/update |
| **Audit** | Log non-compliant resources |
| **AuditIfNotExists** | Audit if related resource doesn't exist |
| **DeployIfNotExists** | Auto-deploy resource if missing |
| **Modify** | Add/update/remove tags |
| **Append** | Add properties to resource |
| **Disabled** | Don't evaluate policy |

### Common Policy Examples

**Require Tag:**
```
Policy: Require tag and its value on resources
Effect: Deny
Parameters:
  - tagName: "Environment"
  - tagValue: "Production"
```

**Allowed Locations:**
```
Policy: Allowed locations for resources
Effect: Deny
Parameters:
  - allowedLocations: ["eastus", "westus"]
```

**Require SQL TDE:**
```
Policy: Transparent Data Encryption on SQL databases should be enabled
Effect: AuditIfNotExists
```

**Deploy Diagnostic Settings:**
```
Policy: Deploy Diagnostic Settings for Key Vault to Log Analytics
Effect: DeployIfNotExists
```

### Assign Policy

**PowerShell:**
```powershell
# Get policy definition
$policy = Get-AzPolicyDefinition | Where-Object {$_.Properties.DisplayName -eq "Require tag and its value on resources"}

# Assign policy to resource group
New-AzPolicyAssignment `
    -Name "RequireEnvironmentTag" `
    -DisplayName "Require Environment Tag" `
    -Scope "/subscriptions/<sub-id>/resourceGroups/MyRG" `
    -PolicyDefinition $policy `
    -PolicyParameter @{
        tagName = "Environment"
        tagValue = "Production"
    }
```

**Azure CLI:**
```bash
# Assign policy
az policy assignment create \
    --name "RequireEnvironmentTag" \
    --display-name "Require Environment Tag" \
    --scope "/subscriptions/<sub-id>/resourceGroups/MyRG" \
    --policy "<policy-definition-id>" \
    --params '{
        "tagName": {"value": "Environment"},
        "tagValue": {"value": "Production"}
    }'
```

### Policy Initiatives (Blueprints)

**Initiative** = Collection of policies

**Example: CIS Microsoft Azure Foundations Benchmark**
- 100+ policies for CIS compliance
- Covers identity, networking, logging, etc.

**Assign Initiative:**
```
Portal: Policy → Definitions → Initiatives
→ Select initiative (e.g., "Azure Security Benchmark")
→ Assign
├── Scope
├── Exclusions
├── Parameters
└── Remediation
```

---

## 🔍 Kusto Query Language (KQL) Essentials

### Basic Syntax

```kusto
// Structure
TableName
| where Condition
| summarize Aggregation by GroupBy
| project Columns
| order by Column desc
| take Count
```

### Common Operators

**Filter:**
```kusto
// where
SecurityEvent
| where TimeGenerated > ago(24h)
| where EventID == 4625  // Failed logon

// search (across all columns)
SecurityEvent
| search "failed"
```

**Aggregate:**
```kusto
// summarize
SecurityEvent
| summarize Count = count() by Account
| top 10 by Count desc

// Multiple aggregations
SecurityEvent
| summarize Count = count(), UniqueAccounts = dcount(Account) by Computer
```

**Project:**
```kusto
// Select specific columns
SecurityEvent
| project TimeGenerated, Computer, Account, EventID
```

**Join:**
```kusto
// Inner join
SecurityEvent
| where EventID == 4625
| join kind=inner (
    Heartbeat
    | where TimeGenerated > ago(1h)
) on Computer
```

### Security-Specific Queries

**Failed Sign-ins:**
```kusto
SigninLogs
| where TimeGenerated > ago(24h)
| where ResultType != 0
| summarize FailedAttempts = count() by UserPrincipalName, IPAddress
| where FailedAttempts > 5
| order by FailedAttempts desc
```

**Privileged Role Assignments:**
```kusto
AuditLogs
| where TimeGenerated > ago(7d)
| where OperationName == "Add member to role"
| where Result == "success"
| extend RoleName = tostring(TargetResources[0].displayName)
| where RoleName in ("Global Administrator", "Security Administrator")
| project TimeGenerated, Identity, RoleName, InitiatedBy = tostring(InitiatedBy.user.userPrincipalName)
```

**Security Alerts:**
```kusto
SecurityAlert
| where TimeGenerated > ago(24h)
| summarize Count = count() by AlertSeverity, ProviderName
| order by Count desc
```

**NSG Flow Logs:**
```kusto
AzureNetworkAnalytics_CL
| where FlowDirection_s == "I"  // Inbound
| where FlowStatus_s == "D"     // Denied
| summarize Count = count() by SrcIP_s, DestPort_d
| top 10 by Count desc
```

---

## 💡 Exam Tips

### High-Probability Topics

1. ✅ **Defender for Cloud Plans** - Which plan protects what
2. ✅ **Secure Score** - How to improve it
3. ✅ **JIT VM Access** - Configuration and benefits
4. ✅ **Sentinel Components** - Data connectors, analytics rules, playbooks
5. ✅ **KQL Queries** - Basic syntax for security scenarios
6. ✅ **Azure Policy Effects** - Deny vs. Audit vs. DeployIfNotExists
7. ✅ **FIM** - File Integrity Monitoring configuration
8. ✅ **Incident Response** - Sentinel investigation workflow

### Common Exam Scenarios

**Scenario 1:** "Automatically deploy diagnostic settings to all Key Vaults"
- **Answer:** Azure Policy with DeployIfNotExists effect

**Scenario 2:** "Block management port access unless approved"
- **Answer:** Just-in-Time VM Access

**Scenario 3:** "Detect and respond to failed sign-in attempts automatically"
- **Answer:** Sentinel analytics rule + playbook

**Scenario 4:** "Monitor file changes on critical servers"
- **Answer:** File Integrity Monitoring (Defender for Servers)

**Scenario 5:** "Improve security posture with actionable recommendations"
- **Answer:** Microsoft Defender for Cloud Secure Score

**Scenario 6:** "Prevent resources from being created in specific regions"
- **Answer:** Azure Policy with Deny effect (Allowed locations policy)

**Scenario 7:** "Collect and analyze logs from all Azure resources"
- **Answer:** Microsoft Sentinel with data connectors

**Scenario 8:** "Automatically block malicious IPs detected in alerts"
- **Answer:** Sentinel playbook with NSG automation

### Question Traps to Avoid

❌ **Trap:** Thinking JIT opens ports permanently  
✅ **Reality:** Time-limited (1-3 hours) then auto-closes

❌ **Trap:** Confusing Defender for Cloud with Sentinel  
✅ **Reality:** Defender = CSPM/CWPP; Sentinel = SIEM/SOAR

❌ **Trap:** Using Audit effect when you want to prevent  
✅ **Reality:** Use Deny to prevent; Audit only logs

❌ **Trap:** Thinking FIM works without Defender for Servers  
✅ **Reality:** Requires Defender for Servers (Plan 2)

❌ **Trap:** Forgetting to enable Defender plans  
✅ **Reality:** Free tier has limited features; enable plans for protection

❌ **Trap:** Not understanding KQL for exam  
✅ **Reality:** Know basic syntax, common queries, and operators

### Memory Aids

**Defender Plans - "SSSCKADR"**
- **S**ervers
- **S**torage
- **S**QL
- **C**ontainers
- **K**ey Vault
- **A**pp Service
- **D**NS
- **R**esource Manager

**Sentinel Components - "DCAWI"**
- **D**ata connectors
- **C**onditional rules (analytics)
- **A**utomation (playbooks)
- **W**orkbooks
- **I**ncidents

**Policy Effects - "DADMAA"**
- **D**eny
- **A**udit
- **D**eployIfNotExists
- **M**odify
- **A**uditIfNotExists
- **A**ppend

**JIT Benefits - "RTL"**
- **R**educe attack surface
- **T**ime-limited access
- **L**east privilege

---

## 🧪 Hands-On Labs

### Lab 1: Configure Defender for Cloud
```
Objective: Enable and configure Defender
Duration: 45 minutes

Tasks:
1. Enable Defender for Servers
2. Enable Defender for Storage
3. Configure Secure Score
4. Implement recommendations
5. Enable JIT VM access
6. Test JIT access request
```

### Lab 2: Set Up Microsoft Sentinel
```
Objective: Deploy and configure Sentinel
Duration: 60 minutes

Tasks:
1. Create Log Analytics workspace
2. Enable Microsoft Sentinel
3. Connect Azure Activity Logs
4. Connect Defender for Cloud
5. Create analytics rule (failed sign-ins)
6. Create custom workbook
```

### Lab 3: Azure Policy Implementation
```
Objective: Enforce compliance with policies
Duration: 40 minutes

Tasks:
1. Assign "Allowed locations" policy
2. Test by creating resource in denied location
3. Assign "Require tag" policy
4. Create policy initiative
5. Review compliance dashboard
6. Remediate non-compliant resources
```

### Lab 4: KQL Practice
```
Objective: Master KQL for security analysis
Duration: 50 minutes

Write queries for:
1. Failed sign-ins in last 24 hours
2. Top 10 computers by security events
3. Privileged role changes
4. Denied NSG flows by source IP
5. Defender alerts by severity
```

---

## 📝 Chapter Summary

### Key Takeaways

1. **Defender for Cloud = CSPM + CWPP** - Posture + Protection
2. **Secure Score guides** - Prioritized recommendations
3. **JIT reduces attack surface** - Time-limited management access
4. **Sentinel = SIEM + SOAR** - Detection + Response
5. **KQL is essential** - Query language for log analysis
6. **Analytics rules detect** - Scheduled queries create incidents
7. **Playbooks automate** - Logic Apps for response
8. **Azure Policy enforces** - Organizational standards
9. **Policy effects matter** - Deny vs. Audit vs. Deploy
10. **FIM monitors changes** - Compliance and threat detection

---

**End of Chapter 13** | [← Previous: Chapter 12](./Chapter-12-Key-Vault-Management.md) | [Exam Tips & Practice →](./Exam-Tips-Practice-Questions.md)
