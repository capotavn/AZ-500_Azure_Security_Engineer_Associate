# Chapter 8: Implementing Host Security

## 📋 Chapter Overview

Host security focuses on protecting virtual machines, physical servers, and compute resources in Azure. Critical for AZ-500 Domain 2 & 3.

**Exam Weight:** Medium-High (Part of Platform Protection & Data Security)

---

## 🔑 Key Topics

1. Azure Disk Encryption (ADE)
2. Azure Security Center for Servers
3. Microsoft Defender for Servers
4. Update Management
5. Change Tracking and Inventory
6. File Integrity Monitoring (FIM)
7. Just-in-Time (JIT) VM Access
8. Adaptive Application Controls
9. Endpoint Protection
10. VM Extensions for Security

---

## 💾 Azure Disk Encryption (ADE)

### Overview
Encrypts OS and data disks of Azure VMs using **BitLocker** (Windows) or **dm-crypt** (Linux).

### Key Features
- **OS disk encryption** - Boot volume encryption
- **Data disk encryption** - Additional disk encryption
- **Key Vault integration** - Keys stored in Key Vault
- **Managed disk support** - Works with managed disks
- **CMK support** - Customer-managed keys

### Requirements
- Key Vault in same region as VM
- Key Vault access policy configured
- VM must support encryption (most do)
- Azure AD application (for classic VMs only)

### Enable ADE - Azure CLI
```bash
# Create Key Vault
az keyvault create --name myKeyVault --resource-group myRG --location eastus

# Enable disk encryption on Key Vault
az keyvault update --name myKeyVault --enabled-for-disk-encryption true

# Encrypt VM
az vm encryption enable \
  --resource-group myRG \
  --name myVM \
  --disk-encryption-keyvault myKeyVault \
  --volume-type ALL

# Check encryption status
az vm encryption show --resource-group myRG --name myVM
```

### Enable ADE - PowerShell
```powershell
# Set variables
$rgName = "myRG"
$vmName = "myVM"
$kvName = "myKeyVault"

# Enable encryption
Set-AzVMDiskEncryptionExtension `
  -ResourceGroupName $rgName `
  -VMName $vmName `
  -DiskEncryptionKeyVaultUrl $kvURL `
  -DiskEncryptionKeyVaultId $kvId `
  -VolumeType All

# Verify encryption
Get-AzVMDiskEncryptionStatus -ResourceGroupName $rgName -VMName $vmName
```

### Important Notes
✅ Encryption is done in-place (no downtime for data disks)
✅ OS disk encryption requires VM reboot
✅ Cannot be reversed without data loss
✅ Backup before enabling encryption
✅ Requires Premium or Standard storage

---

## 🛡️ Microsoft Defender for Servers

### Two Plans Available

**Plan 1 - Basic Protection**
- Endpoint Detection and Response (EDR)
- Vulnerability assessment
- Basic security alerts

**Plan 2 - Advanced Protection** ⭐
- Everything in Plan 1
- File Integrity Monitoring
- Just-in-Time VM Access
- Adaptive Application Controls
- Adaptive Network Hardening
- Docker host hardening

### Enable Defender for Servers
```bash
# Enable Defender for Cloud
az security pricing create \
  --name VirtualMachines \
  --tier Standard

# Enable for specific subscription
az account set --subscription <subscription-id>
az security pricing create --name VirtualMachines --tier Standard
```

### Key Features

**1. Vulnerability Assessment**
- Integrated Qualys scanner
- No additional cost
- Automatic recommendations
- Severity-based prioritization

**2. Threat Detection**
- Behavioral analytics
- Machine learning algorithms
- Known attack patterns
- Suspicious process detection

**3. Security Recommendations**
- Missing system updates
- Insecure configurations
- Missing endpoint protection
- Disk encryption not enabled

---

## ⏰ Just-in-Time (JIT) VM Access

### What is JIT?
Reduces attack surface by blocking inbound traffic to management ports until needed.

### How it Works
1. Management ports blocked by default (3389, 22, 5985, 5986)
2. User requests access through Azure Portal
3. Request approved (manual or automatic based on RBAC)
4. NSG rule created for limited time
5. Access expires automatically

### Enable JIT
```
Defender for Cloud → Workload protections 
→ Just-in-time VM access 
→ Select VM → Enable JIT
```

### Configure JIT Policy
- **Ports to protect**: 22 (SSH), 3389 (RDP), 5985/5986 (WinRM)
- **Maximum request time**: 1-24 hours
- **Allowed source IPs**: Any, specific IPs, or IP ranges
- **Protocol**: TCP or UDP

### Request JIT Access
```bash
# Request JIT access via Azure CLI
az security jit-policy create \
  --resource-group myRG \
  --location eastus \
  --name myJitPolicy \
  --virtual-machines "/subscriptions/.../myVM"
```

### PowerShell
```powershell
# Request access
$JitPolicyVm = (@{
    id="/subscriptions/.../myVM";
    ports=(@{
        number=3389;
        endTimeUtc="2024-12-31T23:59:59Z";
        allowedSourceAddressPrefix=@("*")})})

Start-AzJitNetworkAccessPolicy `
  -ResourceGroupName "myRG" `
  -Location "eastus" `
  -Name "myJitPolicy" `
  -VirtualMachine $JitPolicyVm
```

---

## 📝 File Integrity Monitoring (FIM)

### What is FIM?
Monitors changes to important files and registry settings. Detects unauthorized modifications.

### Monitored Items
- **Windows:**
  - Registry keys
  - System files
  - Application files
  - Critical directories

- **Linux:**
  - Configuration files (/etc/)
  - Binaries (/bin/, /sbin/)
  - System libraries
  - Log files

### Enable FIM
```
Defender for Cloud → Workload protections 
→ File Integrity Monitoring 
→ Enable on workspace
```

### Configure FIM
1. Select workspace
2. Add files/folders to monitor
3. Configure change types to track
4. Set up alerts

### View Changes
```
Log Analytics → Logs → Query:
ConfigurationChange
| where TimeGenerated > ago(24h)
| where ConfigChangeType == "Files"
| project TimeGenerated, Computer, ChangeCategory, FileSystemPath
```

---

## 🎮 Adaptive Application Controls

### What is it?
Machine learning-based application whitelisting. Prevents unauthorized applications from running.

### How it Works
1. Defender analyzes running applications
2. Creates recommended allow/deny rules
3. Admin reviews and applies rules
4. Blocks non-approved applications

### Enable Adaptive Application Controls
```
Defender for Cloud → Workload protections 
→ Adaptive application controls 
→ Select VM group → Configure
```

### Rule Types
- **Allow**: Application can run
- **Deny**: Application blocked
- **Audit**: Logs execution but doesn't block

### Best Practices
✅ Start with audit mode
✅ Review alerts before blocking
✅ Add legitimate apps to whitelist
✅ Update rules regularly
✅ Group similar VMs together

---

## 🔄 Update Management

### What is Update Management?
Centralized update deployment and compliance monitoring for Windows and Linux VMs.

### Key Features
- View missing updates
- Schedule update deployments
- Compliance reporting
- Pre/post scripts support
- Maintenance windows

### Enable Update Management
```bash
# Enable Update Management solution
az vm extension set \
  --resource-group myRG \
  --vm-name myVM \
  --name MicrosoftMonitoringAgent \
  --publisher Microsoft.EnterpriseCloud.Monitoring
```

### Create Update Deployment
```
Automation Account → Update Management 
→ Schedule update deployment
→ Select VMs → Configure schedule
```

### Update Classifications
- **Critical**: Security vulnerabilities
- **Security**: Security-related updates
- **Definition**: Virus definitions
- **Feature Pack**: New product features
- **Service Pack**: Cumulative updates
- **Updates**: Bug fixes

---

## 📊 Monitoring and Alerts

### Security Alerts
Defender for Servers generates alerts for:
- Suspicious process execution
- Malware detected
- Brute force attacks
- Privilege escalation attempts
- Unusual login patterns

### Alert Severity Levels
- **High**: Immediate action required
- **Medium**: Investigate soon
- **Low**: Informational
- **Informational**: No action needed

### Configure Alert Notifications
```
Defender for Cloud → Email notifications
→ Add recipients → Configure severity threshold
```

---

## 💻 VM Extensions for Security

### Common Security Extensions

**1. Microsoft Antimalware Extension**
```bash
az vm extension set \
  --resource-group myRG \
  --vm-name myVM \
  --name IaaSAntimalware \
  --publisher Microsoft.Azure.Security
```

**2. Log Analytics Agent**
```bash
az vm extension set \
  --resource-group myRG \
  --vm-name myVM \
  --name MicrosoftMonitoringAgent \
  --publisher Microsoft.EnterpriseCloud.Monitoring
```

**3. Dependency Agent (for VM Insights)**
```bash
az vm extension set \
  --resource-group myRG \
  --vm-name myVM \
  --name DependencyAgentWindows \
  --publisher Microsoft.Azure.Monitoring.DependencyAgent
```

**4. Azure Disk Encryption Extension**
```bash
az vm extension set \
  --resource-group myRG \
  --vm-name myVM \
  --name AzureDiskEncryption \
  --publisher Microsoft.Azure.Security
```

---

## 📖 Important Acronyms

| Acronym | Full Form |
|---------|-----------|
| **ADE** | Azure Disk Encryption |
| **JIT** | Just-in-Time |
| **FIM** | File Integrity Monitoring |
| **EDR** | Endpoint Detection and Response |
| **AAC** | Adaptive Application Controls |

---

## 💡 10 Critical Exam Tips

1. **Azure Disk Encryption requires Key Vault** in the same region as the VM

2. **JIT VM Access requires Defender for Servers Plan 2** (not free tier)

3. **Defender for Servers has two plans**: Plan 1 (basic) and Plan 2 (full features)

4. **File Integrity Monitoring requires Log Analytics workspace** connected to Defender

5. **Adaptive Application Controls use machine learning** to recommend whitelist rules

6. **Update Management can schedule updates** but doesn't install them automatically without configuration

7. **Azure Disk Encryption uses BitLocker for Windows** and dm-crypt for Linux

8. **JIT access blocks ports 22, 3389, 5985, 5986** by default

9. **VM extensions run inside the VM** and require VM agent to be installed

10. **Defender for Servers integrates with Microsoft Defender for Endpoint** (MDE)

---

## ⚠️ 5 Common Exam Traps

1. **TRAP:** Thinking JIT is free
   - **REALITY:** Requires Defender for Servers Plan 2

2. **TRAP:** Believing encryption can be disabled
   - **REALITY:** Once enabled, disabling causes data loss

3. **TRAP:** Assuming Update Management auto-installs updates
   - **REALITY:** Must create deployment schedule

4. **TRAP:** Thinking FIM works without Log Analytics
   - **REALITY:** Requires workspace connection

5. **TRAP:** Confusing Defender for Servers with Azure Security Center
   - **REALITY:** Defender for Servers is part of Defender for Cloud (formerly ASC)

---

## ✅ Quick Checklist

- [ ] Enable Azure Disk Encryption on VMs
- [ ] Configure JIT VM Access
- [ ] Enable Defender for Servers Plan 2
- [ ] Set up File Integrity Monitoring
- [ ] Configure Adaptive Application Controls
- [ ] Enable Update Management
- [ ] Install security VM extensions
- [ ] Configure security alerts
- [ ] Set up Log Analytics workspace
- [ ] Review security recommendations

---

*Chapter 8 Complete - Secure your Azure VMs!*
