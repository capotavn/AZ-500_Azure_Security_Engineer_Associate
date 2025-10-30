# AZ-500 Study Notes: Domain 3

## Secure Data and Applications

---

## 📋 Domain Overview

This domain covers the essential concepts and implementations related to secure data and applications in Microsoft Azure. Focus on understanding core services, best practices, and implementation scenarios.

**Exam Weight:** 20-30% of total exam score

## 📚 Key Topics Covered

1. **Storage Security**
2. **Database Security**
3. **Azure Key Vault**
4. **Encryption at Rest**
5. **Encryption in Transit**
6. **Managed Identities**
7. **Container Security**
8. **Host Security**
9. **Azure SQL Security**

---

## 🔑 Key Concepts and Definitions

### Concept 1
Preface     xvii
To get the most out of this book
Foundational-level knowledge of the Azure cloud platform, as well as a general knowledge 
of technical concepts such as AD, networking, and encryption, is required

### Concept 2
Code in text: Indicates code words in text, database table names, folder 
names, filenames, file extensions, pathnames, dummy URLs, user input, and 
Twitter handles

### Concept 3
On-premises AD has  
a hierarchical structure with OUs and containers

### Concept 4
Federation
For those organizations that may not be able to implement PHS due to the compliance 
requirements of password hash storage, an option that they can implement is federation

### Concept 5
Pass-Through Authentication (PTA)
PTA is another option that can be implemented by organizations that have a compliance 
requirement to keep password hash storage in-house

### Concept 6
•	 We can choose to use the built-in SQL Express database or a licensed SQL server for 
the synchronization database implementation

### Concept 7
True or false: Passwords stored in Azure AD are stored with a reversible  
encryption algorithm

### Concept 8
Complex passwords could provide 
some mitigation against threats such as password spray and brute-force attacks, but they 
offer no mitigation against other prominent identity threats such as credential stuffing, 
breach replay, phishing, database extraction, and malware sniffing

### Concept 9
The Azure cloud platform offers multiple options to organizations for hosting their 
workloads, including virtual machines and containers in both private and public 
networks

### Concept 10
We will walk through many 
hands-on scenarios, including the implementation of DDoS protection, Web Application 
Firewall, Disk Encryption, just-in-time virtual machine access, Kubernetes RBAC with 
Azure Active Directory, and more

### Concept 11
They are also increasingly targeted by malicious attacks that exploit commonly known 
vulnerabilities, such as SQL injection and cross-site scripting

### Concept 12
And finally, we covered how WAF (in Application Gateway or Azure Front Door) can be 
implemented to secure web applications against common exploits, such as SQL injection 
and cross-site scripting

### Concept 13
Many platform services, such as Azure Storage and Azure Key 
Vault, cannot be deployed in an Azure virtual network, so how do we secure them from 
the network perspective

### Concept 14
232     Implementing Network Security
For example, if we have our VM disks in a storage account and we want to use the Azure 
backup service to protect those disks, without explicitly allowing the IP addresses of the 
Azure backup service, the backup process will fail

### Concept 15
Service endpoints
There are situations where services hosted in our virtual networks need to access platform 
services such as Azure Storage

### Concept 16
This could be for a variety of reasons, for example, to store 
data in a storage account

### Concept 17
Hands-on exercise: Configuring a firewall and service 
endpoints on a storage account
Here are the exercises that we will complete in this exercise:
•	 Task 1: Obtain file share mounting information and store in a notepad

### Concept 18
•	 Task 3: Test the storage connection from the private subnet that is connected to the 
Linux VM to confirm that access is allowed

### Concept 19
•	 Task 4: Test the storage connection from the public subnet to confirm that access  
is denied

### Concept 20
If the mounting process is successful, this means that the private 
subnet has access to the storage account

---

## 💻 Essential Commands and Scripts

### Azure CLI / PowerShell Examples

**1.** `az ad sp create-for-rbac --name app-kv-test --skip-`

**2.** `az acr list`

**3.** `az feature register --namespace Microsoft.Storage --name`

**4.** `--aad-tenant-id $tenantId`

**5.** `audited. We can customize audited events by using the Set-AzSqlDatabaseAudit`

**6.** `"Authorization: Bearer $token" | jq`

**7.** `az storage account create --name <storage-account-name>`

**8.** `14.	 Next, we will authenticate to the container registry with az acr login. This`

**9.** `token=$(az account get-access-token --resource https://`

**10.** `command uses the token that we created earlier when we ran the az login`

---

## 📖 Important Acronyms

| Acronym | Full Form |
|---------|----------|
| **ID** | which you can think of as the application username |
| **WAF** | in Application Gateway or Azure Front Door |
| **VM** | classic VMs are not supported |
| **SQL** | T-SQL |
| **MFA** | we are selecting 
this option because MFA is enabled for Brenda's credentials |
| **API** | Figure 12.2 |

---

## 🔄 Key Service Comparisons

### Encryption Options

| Type | Azure Service | Use Case |
|------|---------------|----------|
| **At Rest** | Azure Storage Service Encryption | Data stored in Azure |
| **In Transit** | TLS/SSL | Data moving over networks |
| **Client-Side** | Azure Key Vault | Encrypted before upload |
| **Database** | Transparent Data Encryption (TDE) | SQL databases |

---

## 🎯 Common Implementation Scenarios

1. Configuring Azure Key Vault with RBAC and access policies for secret management
2. Implementing managed identities for Azure services to access Key Vault without credentials
3. Enabling transparent data encryption (TDE) with customer-managed keys for Azure SQL
4. Configuring storage account encryption with customer-managed keys in Key Vault
5. Implementing container security with Azure Container Registry and Defender for Containers

---

## 💡 Critical Exam Tips

1. **Always use Managed Identities instead of service principals** when possible - no credential management needed

2. **Customer-managed keys in Key Vault require additional RBAC** - service needs both access policy AND RBAC permissions

3. **TDE with customer-managed keys needs Key Vault in same region** as the SQL database

4. **Soft delete is now enabled by default** on all new Key Vaults and cannot be disabled

5. **Purge protection prevents deletion of keys** for 7-90 days even after soft delete

6. **Storage account encryption is always enabled** - you can't turn it off, only choose Microsoft-managed or customer-managed keys

7. **Know the hierarchy**: Key Vault → Keys/Secrets/Certificates → Versions

8. **Azure Disk Encryption requires Key Vault** in the same region and subscription as the VMs

9. **Container images should be scanned for vulnerabilities** - Azure Container Registry has built-in scanning with Defender

10. **Remember: Encryption at rest (stored data), in transit (moving data), and in use (actively being processed)**

---

## ⚠️ Common Exam Traps and Gotchas

1. **Trap**: Thinking you can disable encryption on storage accounts (you can't)

2. **Trap**: Not knowing that managed identities only work with Azure services (can't be used for external apps)

3. **Trap**: Confusing transparent data encryption (TDE) with Always Encrypted (different use cases)

4. **Trap**: Forgetting that Key Vault has two permission models: access policies AND RBAC

5. **Trap**: Not knowing that soft delete is mandatory and can't be disabled on new Key Vaults

---

## 📝 Quick Reference Checklist

Before the exam, ensure you can:

☐ Create and configure Azure Key Vault with access policies and RBAC
☐ Implement managed identities for Azure resources
☐ Configure customer-managed keys for storage and database encryption
☐ Enable and configure Azure Disk Encryption
☐ Implement Transparent Data Encryption (TDE) with CMK
☐ Configure soft delete and purge protection in Key Vault
☐ Secure Azure Storage accounts with SAS tokens and access keys
☐ Implement container security with ACR and Defender for Containers
☐ Configure Always Encrypted for SQL column-level encryption
☐ Understand the complete Azure encryption landscape

---

**Study Guide Generated for AZ-500 Certification**
*Focus on hands-on practice in Azure Portal and CLI*
*Last Updated: 1 pages analyzed*
