# Chapter 02: Understanding Azure AD (Microsoft Entra ID)

## 📋 Overview

Azure Active Directory (Azure AD), now known as **Microsoft Entra ID**, is Microsoft's cloud-based identity and access management service. This chapter covers the fundamentals of Azure AD, its architecture, components, and how it differs from on-premises Active Directory.

---

## 🎯 Learning Objectives

- Understand what Azure AD is and what it is NOT
- Differentiate between Azure AD and on-premises Active Directory
- Learn Azure AD editions and features
- Master Azure AD objects (users, groups, roles, service principals)
- Configure custom domains in Azure AD
- Implement Azure AD user and group management
- Understand Azure AD role assignments

---

## 🆚 Azure AD vs. On-Premises Active Directory

### Key Differences

| Feature | On-Premises AD | Azure AD (Entra ID) |
|---------|----------------|---------------------|
| **Primary Purpose** | Domain Services | Identity as a Service (IDaaS) |
| **Protocol** | LDAP, Kerberos, NTLM | OAuth 2.0, OpenID Connect, SAML |
| **Structure** | Forest, Trees, Domains, OUs | Flat structure (Tenants) |
| **Query Method** | LDAP | REST API (Microsoft Graph) |
| **Authentication** | Kerberos tickets | Token-based (JWT) |
| **Management** | Group Policy (GPO) | Conditional Access, Intune |
| **Devices** | Domain Join | Azure AD Join, Hybrid Join |
| **Replication** | Multi-master | Global, automatic |

### What Azure AD IS

✅ **Identity provider** for:
- Microsoft 365 (Office 365, Teams, OneDrive)
- Azure services and resources
- Third-party SaaS applications (Salesforce, Dropbox, etc.)
- Custom applications using modern authentication

✅ **Authentication service** supporting:
- OAuth 2.0
- OpenID Connect
- SAML 2.0
- WS-Federation

✅ **Access management platform** providing:
- Single Sign-On (SSO)
- Multi-Factor Authentication (MFA)
- Conditional Access
- Identity Protection

### What Azure AD is NOT

❌ **NOT a replacement** for on-premises AD (unless fully cloud-native)
❌ **NOT managed** via Group Policy Objects (GPOs)
❌ **NOT queryable** via LDAP (use Microsoft Graph API instead)
❌ **DOES NOT use** Kerberos or NTLM for authentication
❌ **DOES NOT have** Organizational Units (OUs) structure

---

## 🏗️ Azure AD Architecture

### Azure AD Tenant

A **tenant** is an instance of Azure AD representing an organization.

```
Organization (Contoso)
         ↓
Azure AD Tenant (contoso.onmicrosoft.com)
         ↓
    ┌────┴────┐
    │         │
 Users     Groups     Apps     Devices
    │         │         │         │
    └─────────┴─────────┴─────────┘
              ↓
        Subscriptions
        (Azure Resources)
```

**Key Points:**
- Every tenant gets a `*.onmicrosoft.com` domain
- Can add custom domains (contoso.com)
- One tenant can have multiple subscriptions
- Tenant is globally unique
- Free tier included with Azure subscription

### Azure AD Directory Structure

```
Tenant: contoso.onmicrosoft.com
├── Users
│   ├── Cloud-only users
│   ├── Synced users (from on-prem)
│   └── Guest users (B2B)
├── Groups
│   ├── Security groups
│   ├── Microsoft 365 groups
│   └── Distribution groups
├── Applications
│   ├── Enterprise applications
│   ├── App registrations
│   └── Application proxy
├── Devices
│   ├── Azure AD joined
│   ├── Hybrid Azure AD joined
│   └── Azure AD registered
└── Roles
    ├── Azure AD roles (manage AAD)
    └── Azure RBAC roles (manage resources)
```

---

## 📦 Azure AD Editions

### Feature Comparison

| Feature | Free | Premium P1 | Premium P2 |
|---------|------|-----------|-----------|
| **User & Group Management** | ✅ | ✅ | ✅ |
| **SSO (10 apps)** | ✅ | ✅ | ✅ |
| **Azure AD Connect Sync** | ✅ | ✅ | ✅ |
| **Security Reports** | Basic | Basic | Advanced |
| **Self-Service Password Reset** | Cloud-only | ✅ Hybrid | ✅ Hybrid |
| **MFA** | Basic | ✅ | ✅ |
| **Conditional Access** | ❌ | ✅ | ✅ |
| **Identity Protection** | ❌ | ❌ | ✅ |
| **Privileged Identity Management** | ❌ | ❌ | ✅ |
| **Access Reviews** | ❌ | ❌ | ✅ |
| **SSO (Unlimited apps)** | ❌ | ✅ | ✅ |
| **Advanced Security Reports** | ❌ | ❌ | ✅ |
| **Risk-Based Conditional Access** | ❌ | ❌ | ✅ |

### Edition Details

**Azure AD Free** (Included with Azure subscription)
- Basic user and group management
- On-premises directory synchronization
- Basic reports
- SSO for up to 10 apps per user

**Azure AD Premium P1** (~$6/user/month)
- Conditional Access
- Self-service password reset for hybrid
- Dynamic groups
- Advanced group management
- Unlimited SSO
- Cloud app discovery

**Azure AD Premium P2** (~$9/user/month)
- All P1 features
- Identity Protection
- Privileged Identity Management (PIM)
- Access Reviews
- Risk-based Conditional Access
- Just-in-time access

**Azure AD B2B** (Free)
- Guest user access
- External collaboration

**Azure AD B2C** (Pay per authentication)
- Customer identity management
- Social identity providers
- Custom policies

---

## 👤 Azure AD Objects

### 1. Users

**User Types:**

| Type | Description | Source |
|------|-------------|--------|
| **Member User** | Native to the Azure AD tenant | Created in Azure AD |
| **Guest User** | External user invited to tenant | B2B invitation |
| **Synced User** | From on-premises AD | Azure AD Connect |

**User Properties:**
```json
{
  "userPrincipalName": "john.doe@contoso.com",
  "displayName": "John Doe",
  "mailNickname": "john.doe",
  "accountEnabled": true,
  "usageLocation": "US",
  "jobTitle": "Security Engineer",
  "department": "IT",
  "manager": "manager@contoso.com"
}
```

**PowerShell - Create User:**
```powershell
# Connect to Azure AD
Connect-AzureAD

# Create password profile
$PasswordProfile = New-Object -TypeName Microsoft.Open.AzureAD.Model.PasswordProfile
$PasswordProfile.Password = "P@ssw0rd123!"
$PasswordProfile.ForceChangePasswordNextLogin = $true

# Create user
New-AzureADUser `
  -DisplayName "John Doe" `
  -UserPrincipalName "john.doe@contoso.onmicrosoft.com" `
  -MailNickName "john.doe" `
  -AccountEnabled $true `
  -PasswordProfile $PasswordProfile `
  -UsageLocation "US" `
  -JobTitle "Security Engineer" `
  -Department "IT"
```

**Azure CLI - Create User:**
```bash
# Create user
az ad user create \
  --display-name "John Doe" \
  --user-principal-name john.doe@contoso.onmicrosoft.com \
  --mail-nickname john.doe \
  --password "P@ssw0rd123!" \
  --force-change-password-next-sign-in true

# List all users
az ad user list --output table
```

### 2. Groups

**Group Types:**

| Type | Purpose | Membership |
|------|---------|------------|
| **Security** | Access control, permissions | Users, devices, groups, service principals |
| **Microsoft 365** | Collaboration (mailbox, SharePoint, Teams) | Users only |
| **Distribution** | Email distribution lists | Users only |

**Membership Types:**

```
┌─────────────────────────────────────┐
│      Assigned Membership            │
│  - Manually add members             │
│  - Admin controlled                 │
│  - Static membership                │
└─────────────────────────────────────┘
            vs
┌─────────────────────────────────────┐
│      Dynamic Membership             │
│  - Rules-based                      │
│  - Automatic based on attributes    │
│  - Requires Azure AD Premium P1+    │
└─────────────────────────────────────┘
```

**Dynamic Group Rule Examples:**
```
// All users in IT department
user.department -eq "IT"

// All users in US with job title containing "Engineer"
(user.country -eq "United States") -and 
(user.jobTitle -contains "Engineer")

// All Windows 10 devices
device.deviceOSType -eq "Windows" -and 
device.deviceOSVersion -startsWith "10.0"

// All users with assigned P2 license
user.assignedPlans -any (assignedPlan.servicePlanId -eq 
"eec0eb4f-6444-4f95-aba0-50c24d67f998")
```

**PowerShell - Create Security Group:**
```powershell
# Create security group
New-AzureADGroup `
  -DisplayName "AZ-500 Security Engineers" `
  -Description "Security engineers working on Azure" `
  -MailEnabled $false `
  -SecurityEnabled $true `
  -MailNickName "az500-engineers"

# Add member to group
Add-AzureADGroupMember `
  -ObjectId "<group-object-id>" `
  -RefObjectId "<user-object-id>"
```

**Azure CLI - Create Group:**
```bash
# Create security group
az ad group create \
  --display-name "AZ-500 Security Engineers" \
  --mail-nickname "az500-engineers"

# Add member to group
az ad group member add \
  --group "AZ-500 Security Engineers" \
  --member-id <user-object-id>
```

### 3. Service Principals

A **service principal** is an identity for an application.

**Types:**

| Type | Description | Use Case |
|------|-------------|----------|
| **Application** | Local representation of app | Multi-tenant apps |
| **Managed Identity** | Auto-managed by Azure | Azure resource authentication |
| **Legacy** | Pre-app registration | Legacy scenarios |

**Managed Identity Types:**

```
System-Assigned Managed Identity
├── Tied to Azure resource lifecycle
├── Deleted when resource is deleted
├── Can only be used by that resource
└── Example: VM accessing Key Vault

User-Assigned Managed Identity
├── Independent lifecycle
├── Shared across resources
├── Persists after resource deletion
└── Example: Multiple VMs using same identity
```

**PowerShell - Create Service Principal:**
```powershell
# Create app registration
$app = New-AzADApplication -DisplayName "MySecureApp"

# Create service principal
New-AzADServicePrincipal -ApplicationId $app.ApplicationId

# Assign role
New-AzRoleAssignment `
  -ObjectId $sp.Id `
  -RoleDefinitionName "Contributor" `
  -Scope "/subscriptions/<subscription-id>"
```

**Enable Managed Identity for VM:**
```powershell
# System-assigned
Update-AzVM `
  -ResourceGroupName "MyRG" `
  -VM (Get-AzVM -ResourceGroupName "MyRG" -Name "MyVM") `
  -IdentityType SystemAssigned

# User-assigned
$identity = New-AzUserAssignedIdentity `
  -ResourceGroupName "MyRG" `
  -Name "MyUserIdentity"

Update-AzVM `
  -ResourceGroupName "MyRG" `
  -VM (Get-AzVM -ResourceGroupName "MyRG" -Name "MyVM") `
  -IdentityType UserAssigned `
  -IdentityID $identity.Id
```

---

## 🎭 Azure AD Roles vs. Azure RBAC Roles

### Critical Distinction

```
Azure AD Roles                    Azure RBAC Roles
     ↓                                  ↓
Manage Azure AD                   Manage Azure Resources
     ↓                                  ↓
- Users                           - Virtual Machines
- Groups                          - Storage Accounts
- Applications                    - Networks
- Licenses                        - Databases
- Domains                         - Subscriptions
     ↓                                  ↓
Scope: Azure AD Tenant            Scope: Subscription/RG/Resource
```

### Azure AD Built-in Roles (Selected)

| Role | Permissions | Scope |
|------|-------------|-------|
| **Global Administrator** | Full access to all Azure AD features | Tenant |
| **User Administrator** | Manage users and groups | Tenant |
| **Security Administrator** | Manage security features, policies | Tenant |
| **Security Reader** | Read security information | Tenant |
| **Privileged Role Administrator** | Manage role assignments | Tenant |
| **Application Administrator** | Manage all aspects of app registrations | Tenant |
| **Conditional Access Administrator** | Manage Conditional Access policies | Tenant |

### Azure RBAC Built-in Roles (Selected)

| Role | Permissions | Scope |
|------|-------------|-------|
| **Owner** | Full access including role assignments | Subscription/RG/Resource |
| **Contributor** | Manage resources (cannot assign roles) | Subscription/RG/Resource |
| **Reader** | View resources only | Subscription/RG/Resource |
| **Security Admin** | View and update security policies | Subscription |
| **Key Vault Administrator** | Full Key Vault management | Key Vault |
| **Virtual Machine Contributor** | Manage VMs (not access) | VMs |

**Assignment Example:**
```powershell
# Azure AD role (manage AAD)
New-AzureADDirectoryRoleMember `
  -ObjectId <role-object-id> `
  -RefObjectId <user-object-id>

# Azure RBAC role (manage resources)
New-AzRoleAssignment `
  -ObjectId <user-object-id> `
  -RoleDefinitionName "Contributor" `
  -Scope "/subscriptions/<sub-id>/resourceGroups/MyRG"
```

---

## 🌐 Custom Domains in Azure AD

### Default Domain

Every Azure AD tenant gets: `<tenant-name>.onmicrosoft.com`

**Limitations:**
- Not branded
- Long and complex
- Not customer-facing

### Adding Custom Domain

**Prerequisites:**
- Own a public domain (contoso.com)
- Access to DNS records

**Process:**

**Step 1: Add Domain in Azure AD**
```powershell
# Add custom domain
New-AzureADDomain -Name "contoso.com"

# Get verification record
Get-AzureADDomainVerificationDnsRecord -Name "contoso.com"
```

**Step 2: Add DNS Record**
```
Type: TXT
Host: @
Value: MS=ms12345678
TTL: 3600
```

**Step 3: Verify Domain**
```powershell
# Verify domain
Confirm-AzureADDomain -Name "contoso.com"

# Set as default
Set-AzureADDomain -Name "contoso.com" -IsDefault $true
```

**Portal Steps:**
```
1. Azure AD → Custom domain names
2. + Add custom domain
3. Enter domain name → Add domain
4. Copy TXT record
5. Add to DNS provider
6. Click Verify
7. Set as primary (optional)
```

---

## 📚 Modern Authentication Protocols

### OAuth 2.0

**Purpose:** Authorization framework  
**Use Case:** Delegated access to resources

**Flow:**
```
1. User → Client App: "I want to access resource"
2. Client → Azure AD: "User wants resource access"
3. Azure AD → User: "Please authenticate"
4. User → Azure AD: Credentials
5. Azure AD → Client: Access Token
6. Client → Resource API: Access Token
7. Resource API: Validates token → Grants access
```

### OpenID Connect (OIDC)

**Purpose:** Authentication layer on top of OAuth 2.0  
**Use Case:** User authentication and SSO

**What it adds:**
- ID Token (contains user info)
- UserInfo endpoint
- Standard scopes (openid, profile, email)

### SAML 2.0

**Purpose:** XML-based authentication standard  
**Use Case:** Legacy enterprise SSO

**Flow:**
```
User → Service Provider → Azure AD (IdP) → 
SAML Response → Service Provider → User Access
```

### Comparison

| Protocol | Type | Format | Azure AD Support |
|----------|------|--------|------------------|
| **OAuth 2.0** | Authorization | JSON | ✅ |
| **OpenID Connect** | Authentication | JSON | ✅ |
| **SAML 2.0** | Authentication | XML | ✅ |
| **WS-Federation** | Authentication | XML | ✅ |

---

## 🔧 Azure AD Management Tools

### 1. Azure Portal
- **URL:** https://portal.azure.com
- **Best for:** Visual management, beginners
- **Access:** Azure AD blade

### 2. Azure AD Admin Center
- **URL:** https://aad.portal.azure.com
- **Best for:** Dedicated Azure AD management
- **Features:** All Azure AD settings in one place

### 3. Microsoft 365 Admin Center
- **URL:** https://admin.microsoft.com
- **Best for:** Microsoft 365 user management
- **Features:** Licenses, users, groups

### 4. PowerShell Modules

**AzureAD Module:**
```powershell
# Install
Install-Module AzureAD

# Connect
Connect-AzureAD

# Commands
Get-AzureADUser
Get-AzureADGroup
New-AzureADUser
New-AzureADGroup
```

**Azure CLI:**
```bash
# Install
# See: https://docs.microsoft.com/cli/azure/install-azure-cli

# Connect
az login

# Commands
az ad user list
az ad group list
az ad user create
az ad group create
```

### 5. Microsoft Graph API

**Endpoint:** https://graph.microsoft.com

**Example - Get Users:**
```http
GET https://graph.microsoft.com/v1.0/users
Authorization: Bearer <access-token>
```

**PowerShell Example:**
```powershell
# Get access token
$token = Get-AzAccessToken -ResourceUrl "https://graph.microsoft.com"

# Call Graph API
$headers = @{
    Authorization = "Bearer $($token.Token)"
}

$users = Invoke-RestMethod `
  -Uri "https://graph.microsoft.com/v1.0/users" `
  -Headers $headers

$users.value
```

---

## 🔐 Self-Service Password Reset (SSPR)

### Features

**Available in:**
- Azure AD Premium P1/P2
- Microsoft 365 Business Premium

**Authentication Methods (choose 2):**
- Mobile app notification
- Mobile app code
- Email
- Mobile phone (SMS)
- Office phone
- Security questions

### Configuration

**Portal Steps:**
```
Azure AD → Password reset
├── Properties
│   └── Self-service password reset enabled
│       ├── None
│       ├── Selected (specific group)
│       └── All
├── Authentication methods
│   └── Number of methods required: 1 or 2
├── Registration
│   └── Require users to register
└── Notifications
    └── Notify users and admins
```

**PowerShell:**
```powershell
# Enable SSPR for all users
Set-MsolCompanySettings -SelfServePasswordResetEnabled $true

# Set authentication methods
Set-MsolPasswordPolicy `
  -NotificationDays 14 `
  -ValidityPeriod 90
```

---

## 💡 Exam Tips

### High-Probability Topics

1. ✅ **Azure AD vs. On-Prem AD** - Know the differences cold
2. ✅ **Azure AD Editions** - What features in which edition
3. ✅ **Azure AD Roles vs. RBAC** - When to use each
4. ✅ **Service Principals & Managed Identities** - Use cases
5. ✅ **Dynamic Groups** - Rule syntax and requirements
6. ✅ **Custom Domains** - Verification process
7. ✅ **Authentication Protocols** - OAuth vs. OIDC vs. SAML
8. ✅ **SSPR** - Configuration and requirements

### Common Exam Scenarios

**Scenario 1:** "Application needs to access Azure Key Vault without storing credentials"
- **Answer:** Managed Identity (System or User-assigned)

**Scenario 2:** "Automatically add users to groups based on department"
- **Answer:** Dynamic Group with Azure AD Premium P1+

**Scenario 3:** "Users need to reset their own passwords for hybrid environment"
- **Answer:** SSPR with password writeback (requires Premium P1+)

**Scenario 4:** "Need to give an admin full control over Azure resources but NOT Azure AD"
- **Answer:** Azure RBAC Owner role (not Azure AD Global Admin)

**Scenario 5:** "External partner needs access to specific resources"
- **Answer:** Azure AD B2B guest user

**Scenario 6:** "Legacy app requires LDAP or Kerberos"
- **Answer:** Azure AD Domain Services (not regular Azure AD)

**Scenario 7:** "Want to use company domain (@contoso.com) instead of @contoso.onmicrosoft.com"
- **Answer:** Add and verify custom domain in Azure AD

**Scenario 8:** "100 VMs need to access different Key Vaults using same identity"
- **Answer:** User-assigned managed identity (shared)

### Question Traps to Avoid

❌ **Trap:** Thinking Azure AD uses LDAP queries  
✅ **Reality:** Use Microsoft Graph API (REST)

❌ **Trap:** Confusing Azure AD roles with Azure RBAC roles  
✅ **Reality:** AD roles = manage AAD; RBAC = manage resources

❌ **Trap:** Assuming all Azure AD features are free  
✅ **Reality:** MFA, Conditional Access, PIM require Premium

❌ **Trap:** Thinking system-assigned MI can be shared  
✅ **Reality:** System-assigned is 1:1 with resource; use user-assigned for sharing

❌ **Trap:** Dynamic groups work with Free edition  
✅ **Reality:** Requires Azure AD Premium P1 or P2

❌ **Trap:** Guest users have same permissions as members  
✅ **Reality:** Guest users have restricted permissions by default

❌ **Trap:** Custom domain works immediately after adding  
✅ **Reality:** Must verify via DNS TXT record first

### Memory Aids

**Azure AD Object Types - "UGASD"**
- **U**sers
- **G**roups
- **A**pplications (Service Principals)
- **S**ubscriptions
- **D**evices

**Azure AD Premium P2 Exclusive - "PIRA"**
- **P**rivileged Identity Management
- **I**dentity Protection
- **R**isk-based Conditional Access
- **A**ccess Reviews

**Authentication Methods (SSPR) - "MEMOS"**
- **M**obile app notification
- **E**mail
- **M**obile phone (SMS)
- **O**ffice phone
- **S**ecurity questions

**Managed Identity Decision - "SOLS"**
- **S**ingle resource? → System-assigned
- **O**rchestration needed? → User-assigned
- **L**ifecycle tied to resource? → System-assigned
- **S**hared across resources? → User-assigned

---

## 🧪 Hands-On Labs

### Lab 1: Create and Manage Users
```
Objective: Master Azure AD user operations
Duration: 30 minutes

Tasks:
1. Create 5 cloud-only users
2. Create 2 guest users
3. Assign licenses
4. Update user properties
5. Bulk create users via CSV
6. Delete and restore users
```

### Lab 2: Group Management
```
Objective: Implement groups and memberships
Duration: 45 minutes

Tasks:
1. Create security group (assigned)
2. Create Microsoft 365 group
3. Add members manually
4. Create dynamic security group
5. Test dynamic membership rules
6. Assign roles to groups
```

### Lab 3: Service Principals & Managed Identities
```
Objective: Configure application identities
Duration: 40 minutes

Tasks:
1. Create app registration
2. Generate service principal
3. Assign API permissions
4. Create user-assigned managed identity
5. Enable system-assigned MI on VM
6. Assign roles to identities
7. Test Key Vault access
```

### Lab 4: Custom Domain Configuration
```
Objective: Add and verify custom domain
Duration: 25 minutes

Tasks:
1. Add custom domain to Azure AD
2. Copy verification TXT record
3. Add to DNS provider
4. Verify domain
5. Set as primary domain
6. Create user with custom domain
```

---

## 📚 Additional Resources

### Microsoft Documentation
- [Azure AD Documentation](https://learn.microsoft.com/azure/active-directory/)
- [Microsoft Graph API](https://learn.microsoft.com/graph/)
- [Azure AD PowerShell](https://learn.microsoft.com/powershell/azure/active-directory/)

### Microsoft Learn Modules
- [Manage identities and governance in Azure](https://learn.microsoft.com/training/paths/az-104-manage-identities-governance/)
- [Implement and manage identity and access](https://learn.microsoft.com/training/paths/implement-manage-identity-access/)

### Tools & References
- [Azure AD Admin Center](https://aad.portal.azure.com)
- [Microsoft Graph Explorer](https://developer.microsoft.com/graph/graph-explorer)
- [Azure AD PowerShell Reference](https://learn.microsoft.com/powershell/module/azuread/)

---

## 📝 Chapter Summary

### Key Takeaways

1. **Azure AD is NOT on-premises AD** - different protocols, structure, and management
2. **Token-based authentication** - OAuth 2.0, OIDC, SAML 2.0
3. **Flat structure** - no OUs, use groups for organization
4. **Editions matter** - Premium features require P1 or P2
5. **Two role systems** - Azure AD roles (AAD) vs. Azure RBAC (resources)
6. **Service principals** - application identities for automation
7. **Managed identities** - eliminate credential management
8. **Dynamic groups** - automated membership based on attributes
9. **Custom domains** - professional branding with DNS verification
10. **SSPR** - reduce helpdesk load with self-service

### Must-Know Commands

```powershell
# User management
Get-AzureADUser
New-AzureADUser
Remove-AzureADUser

# Group management
Get-AzureADGroup
New-AzureADGroup
Add-AzureADGroupMember

# Role assignment
Add-AzureADDirectoryRoleMember
Get-AzureADDirectoryRole

# Domain management
New-AzureADDomain
Confirm-AzureADDomain
```

### Next Chapter Preview
Chapter 3 will cover **Azure AD Hybrid Identity**, including:
- Azure AD Connect installation and configuration
- Authentication methods (Password Hash Sync, Pass-Through Auth, Federation)
- Password writeback
- Seamless SSO
- Health monitoring

---

**End of Chapter 02** | [← Previous: Chapter 01](./Chapter-01-Introduction-to-Azure-Security.md) | [Next: Chapter 03 - Azure AD Hybrid Identity →](./Chapter-03-Azure-AD-Hybrid-Identity.md)
