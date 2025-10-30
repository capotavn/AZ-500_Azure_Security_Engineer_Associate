# AZ-500 Study Notes: Domain 1

## Manage Identity and Access

---

## 📋 Domain Overview

This domain covers the essential concepts and implementations related to manage identity and access in Microsoft Azure. Focus on understanding core services, best practices, and implementation scenarios.

**Exam Weight:** 20-30% of total exam score

## 📚 Key Topics Covered

1. **Azure Active Directory (Azure AD)**
2. **Hybrid Identity**
3. **Identity Protection**
4. **Identity Governance**
5. **Privileged Identity Management (PIM)**
6. **Azure AD Connect**
7. **Multi-Factor Authentication (MFA)**
8. **Conditional Access**
9. **Azure AD Application Proxy**

---

## 🔑 Key Concepts and Definitions

### Concept 1
A common attack entry point for Azure environments is identity compromise

### Concept 2
This is 
why mitigating identity security risks and configuring secure access is a key component 
of a comprehensive Azure security strategy

### Concept 3
•	 A credit card: This will be needed during the sign-up process to validate your 
identity

### Concept 4
•	 A valid phone number: This will also be needed to validate your identity

### Concept 5
com/en-us/azure/security/fundamentals/shared-responsibility 

2
Understanding 
Azure AD
Many cloud-related security breaches start with a compromised user identity

### Concept 6
This is why securing 
identity is important in any discussion on cloud security

### Concept 7
Understanding what Azure AD is not will help you avoid some of the 
common confusion out there about this service, so let's start out with this statement: 
Azure AD is NOT on-premises Active Directory in Azure

### Concept 8
As a matter of fact, it has a 
different use case and structure from on-premises Active Directory (AD)

### Concept 9
I personally 
would have called it Azure Identity Service or some other name to avoid confusion with 
on-premises Active Directory, but it seems that Microsoft wanted to keep the Active 
Directory brand name going

### Concept 10
So, if Azure AD is not on-premises AD in Azure, what is it then

### Concept 11
Here is the first one: Azure AD is the 
identity provider for Microsoft cloud services

### Concept 12
Azure AD versus on-premises AD
Let's have a quick look at the differences between Azure AD and on-premises AD

### Concept 13
Azure AD is queried using the REST API over HTTP (80) and HTTPS (443) instead 
of LDAP, which is used to query on-premises AD over TCP ports 389 (LDAP) or 686 
(LDAPS)

### Concept 14
Azure AD uses modern authentication protocols that use web transport such as SAML, 
WS-Federation, and OpenID Connect for authentication (and OAuth for authorization) 
instead of Kerberos, which is used by on-premises AD

### Concept 15
Azure AD users and groups are created in a flat structure, and there are no 
Organizational Units (OUs) or Group Policy Objects (GPOs)

### Concept 16
Azure AD includes native federation services (for example, it has native federation built in 
with other Azure AD tenants)

### Concept 17
Only when authentication is successfully completed in Azure AD can 
access be granted

### Concept 18
So, does this mean that for every Microsoft cloud service that you sign up for, you always 
have to have a brand new separate Azure AD tenant

### Concept 19
Multiple cloud service instances can be 
linked with the same Azure AD tenant

### Concept 20
For example, it is common for organizations to 
implement separate Azure AD subscriptions for development and production workloads

---

## 💻 Essential Commands and Scripts

### Azure CLI / PowerShell Examples

**1.** `You can try using variations of the banned password, such as $upercl0ud$ and`

**2.** `az login --identity`

**3.** `"Authorization: Bearer $token" | jq`

**4.** `az aks get-credentials --resource-group azuresec-c9-rg`

**5.** `$upercl0uds123. You should receive the same message:`

**6.** `token=$(az account get-access-token --resource https://`

**7.** `directory-new-domain.`

---

## 📖 Important Acronyms

| Acronym | Full Form |
|---------|----------|
| **AD** | optional |
| **ID** | which you can think of as the application username |
| **XXXXX** | enter a random number to replace the  
XXXXX placeholder |
| **MFA** | for sign-in risk |
| **API** | Figure 12.2 |

---

## 🔄 Key Service Comparisons

### Azure AD vs Active Directory Domain Services (AD DS)

| Feature | Azure AD | AD DS |
|---------|----------|-------|
| **Protocol** | HTTP/HTTPS | Kerberos/LDAP |
| **Structure** | Flat namespace | Hierarchical (OUs, trees, forests) |
| **Authentication** | OAuth 2.0, SAML, OpenID Connect | Kerberos, NTLM |
| **Use Case** | Cloud applications & services | On-premises applications |
| **Device Management** | MDM (Intune) | Group Policy |

### Authentication Methods Comparison

| Method | Use Case | Security Level |
|--------|----------|----------------|
| **Password Hash Sync** | Most common, simplest | Medium |
| **Pass-through Auth** | Passwords never in cloud | Medium-High |
| **Federated (ADFS)** | Complex requirements | High |

---

## 🎯 Common Implementation Scenarios

1. Implementing hybrid identity with Azure AD Connect for syncing on-premises AD to Azure AD
2. Configuring MFA for all administrators and external users
3. Setting up Conditional Access policies based on location, device compliance, and risk levels
4. Implementing Privileged Identity Management (PIM) for just-in-time admin access
5. Configuring Azure AD Identity Protection to detect and remediate identity risks

---

## 💡 Critical Exam Tips

1. **Password Hash Sync is the default and recommended method** for hybrid identity - it's simpler and provides better disaster recovery than Pass-through Authentication or Federation

2. **Conditional Access requires Azure AD Premium P1** - know which features require P1 vs P2 (Identity Protection needs P2)

3. **PIM requires Azure AD Premium P2** and provides just-in-time access - understand the difference between eligible and active assignments

4. **Azure AD Connect Health requires Premium P1** for monitoring hybrid identity infrastructure

5. **Remember the 3 authentication methods**: Password Hash Sync (most common), Pass-through Auth (password never leaves on-prem), Federation (most complex)

6. **MFA can be enforced in 3 ways**: Per-user settings, Conditional Access policies (recommended), or Security Defaults

7. **Service principals vs Managed identities**: Service principals require manual credential management, managed identities are automatically managed by Azure

8. **Know the difference between Azure AD roles and Azure RBAC roles** - they serve different purposes and have different scopes

9. **Self-service password reset requires Premium P1** but can also be enabled with Microsoft 365 licenses

10. **Guest users can be invited with different redemption options** - understand B2B collaboration vs B2C scenarios

---

## ⚠️ Common Exam Traps and Gotchas

1. **Trap**: Thinking you can use Group Policy with Azure AD (you can't - it's for AD DS only)

2. **Trap**: Confusing Azure AD roles with Azure RBAC roles - they're completely different

3. **Trap**: Not knowing that Password Hash Sync is BIDIRECTIONAL sync, not just one way

4. **Trap**: Thinking Pass-through Authentication is more secure than Password Hash Sync (it's preference-based, not security-based)

5. **Trap**: Forgetting that guest users count towards license limits and have different access levels

---

## 📝 Quick Reference Checklist

Before the exam, ensure you can:

☐ Explain the three hybrid identity authentication methods and when to use each
☐ Configure Conditional Access policies with multiple conditions and controls
☐ Implement PIM for Azure AD roles and Azure resources
☐ Set up Azure AD Identity Protection with risk policies
☐ Describe the difference between Azure AD, Azure AD DS, and AD DS
☐ Configure MFA using Conditional Access (not per-user settings)
☐ Implement self-service password reset with proper authentication methods
☐ Create and manage service principals and managed identities
☐ Configure Azure AD Connect with custom sync rules
☐ Implement Azure AD Application Proxy for on-premises apps

---

**Study Guide Generated for AZ-500 Certification**
*Focus on hands-on practice in Azure Portal and CLI*
*Last Updated: 1 pages analyzed*
