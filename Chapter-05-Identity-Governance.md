# Chapter 5: Azure AD Identity Governance

## 📋 Chapter Overview

This chapter covers Azure AD Identity Governance, focusing on managing access rights, access reviews, entitlement management, and Privileged Identity Management (PIM). Critical for AZ-500 exam!

**Exam Weight:** High - Essential for Domain 1 (25-30%)

---

## 🔑 Key Topics Covered

1. Identity Governance Overview
2. Access Reviews
3. Entitlement Management
4. Privileged Identity Management (PIM)
5. Access Packages
6. Terms of Use
7. Lifecycle Workflows
8. Identity Governance Best Practices

---

## 📚 Identity Governance Overview

### What is Identity Governance?

**Identity Governance** ensures the right people have the right access to the right resources at the right time. It manages the complete identity lifecycle and access rights.

### Four Pillars of Identity Governance

1. **Access Reviews** - Periodic verification of access rights
2. **Entitlement Management** - Automated access request and approval
3. **Privileged Identity Management** - Just-in-time privileged access
4. **Lifecycle Management** - Automated provisioning and deprovisioning

### Key Benefits
- Reduced security risk
- Improved compliance
- Automated access management
- Audit trail for compliance
- Reduced administrative overhead

### License Requirements
- **Azure AD Premium P2** required for most features
- Some basic features available in P1
- Microsoft 365 E5 includes P2

---

## 🔍 Access Reviews

### What are Access Reviews?

Periodic reviews of user access rights to ensure users only have necessary access. Reviews can be done by managers, resource owners, or the users themselves.

### Key Features
- Automated review scheduling
- Multi-stage approval workflows
- Self-attestation options
- Automatic access removal
- Compliance reporting

### Review Types

**1. Group Membership Reviews**
- Review who belongs to security groups
- Review Azure AD and Microsoft 365 groups
- Identify stale group memberships

**2. Application Access Reviews**
- Review who has access to applications
- Review both assigned and direct access
- Identify unused applications

**3. Azure Role Reviews**
- Review Azure RBAC role assignments
- Review at subscription, resource group, or resource level
- Identify over-privileged access

**4. Azure AD Role Reviews**
- Review Azure AD directory role assignments
- Review custom and built-in roles
- Critical for admin accounts

### Configuration Steps

**1. Create Access Review:**
```
Azure Portal → Azure Active Directory 
→ Identity Governance → Access Reviews 
→ New Access Review
```

**2. Configure Review Settings:**
- **Review Name**: Descriptive name
- **Start Date**: When review begins
- **Frequency**: One-time, Weekly, Monthly, Quarterly, Annually
- **Duration**: How long review stays open
- **Scope**: Users, Groups, Applications, Roles

**3. Select Reviewers:**
- Group owners
- Selected users or groups
- Members review their own access
- Managers of users

**4. Configure Upon Completion:**
- Auto-apply results
- Remove access if reviewers don't respond
- Send notifications
- Generate reports

### Best Practices

✅ Schedule regular reviews (quarterly recommended)
✅ Use group owners as reviewers when possible
✅ Enable auto-apply for low-risk reviews
✅ Set up notifications and reminders
✅ Document justifications for audit trail
✅ Start with pilot groups
✅ Review critical access monthly
✅ Review standard access quarterly

### PowerShell Management

```powershell
# Install Microsoft Graph PowerShell
Install-Module Microsoft.Graph

# Connect to Microsoft Graph
Connect-MgGraph -Scopes "AccessReview.ReadWrite.All"

# Create Access Review
$params = @{
    DisplayName = "Quarterly Group Review"
    DescriptionForAdmins = "Review group memberships"
    StartDateTime = (Get-Date)
    EndDateTime = (Get-Date).AddDays(14)
}
New-MgIdentityGovernanceAccessReviewDefinition -BodyParameter $params

# Get all access reviews
Get-MgIdentityGovernanceAccessReviewDefinition

# Get review decisions
Get-MgIdentityGovernanceAccessReviewDefinitionInstance
```

---

## 🎫 Entitlement Management

### What is Entitlement Management?

Self-service access request system for resources. Users can request access packages containing multiple resources, reducing admin burden.

### Key Concepts

**1. Access Packages**
- Collection of resources (groups, apps, SharePoint sites)
- Predefined access bundle
- Time-limited or permanent access

**2. Catalogs**
- Container for access packages
- Logical grouping of resources
- Delegation of package management

**3. Policies**
- Rules for requesting access
- Approval workflows
- Access duration and expiration
- Recurring access reviews

### Components of Access Package

**Resources Included:**
- Azure AD groups
- Microsoft 365 groups
- Applications (Enterprise apps)
- SharePoint Online sites

**Policy Elements:**
- Who can request access (internal users, external users, specific users)
- Approval requirements (single/multi-stage)
- Access duration (days, months, or indefinite)
- Recurring reviews
- Expiration settings

### Creating Access Packages

**Step 1: Create Catalog**
```
Azure Portal → Identity Governance 
→ Entitlement Management → Catalogs 
→ New Catalog
```

**Step 2: Add Resources to Catalog**
- Add groups (security, Microsoft 365)
- Add applications
- Add SharePoint sites

**Step 3: Create Access Package**
```
Catalogs → Select Catalog 
→ Access Packages → New Access Package
```

**Step 4: Configure Resource Roles**
- Select resources from catalog
- Choose role for each resource
  - Group: Member
  - Application: User, Manager
  - SharePoint: Member, Owner

**Step 5: Define Policies**
- Who can request
- Approval requirements
- Lifecycle settings
- Request information required

**Step 6: Enable Package**
- Review configuration
- Enable for users to request
- Configure My Access portal

### My Access Portal

**URL:** https://myaccess.microsoft.com

**User Actions:**
- Browse available access packages
- Request access
- View pending requests
- Review assigned access
- Self-service access removal

### Approval Workflows

**Single-Stage Approval:**
```
User Requests → Manager Approves → Access Granted
```

**Multi-Stage Approval:**
```
User Requests → Manager Approves → Resource Owner Approves → Access Granted
```

**Auto-Approval:**
```
User Requests → Access Granted (if conditions met)
```

### PowerShell Commands

```powershell
# Connect to Microsoft Graph
Connect-MgGraph -Scopes "EntitlementManagement.ReadWrite.All"

# Get all catalogs
Get-MgEntitlementManagementAccessPackageCatalog

# Get access packages
Get-MgEntitlementManagementAccessPackage

# Create new access package
$params = @{
    CatalogId = "catalog-id"
    DisplayName = "Marketing Resources"
    Description = "Access to marketing tools"
}
New-MgEntitlementManagementAccessPackage -BodyParameter $params
```

---

## 👑 Privileged Identity Management (PIM)

### What is PIM?

**Privileged Identity Management** provides just-in-time (JIT) privileged access to Azure AD and Azure resources. Users activate eligible roles when needed rather than having permanent access.

### Key Features
- **Just-in-time access** - Activate when needed
- **Time-bound access** - Access expires automatically
- **Approval workflows** - Require approval for activation
- **MFA enforcement** - Require MFA for activation
- **Justification required** - Document why access needed
- **Notifications** - Alert on role activation
- **Access reviews** - Periodic review of assignments
- **Audit logs** - Complete history of activations

### PIM for Azure AD Roles

**Eligible vs Active Assignments:**

**Eligible Assignment:**
- User can activate role when needed
- Must go through activation process
- Time-limited activation
- Recommended approach ✓

**Active (Permanent) Assignment:**
- User has role continuously
- No activation required
- Should be minimized
- Use only when necessary

### Activation Process

**User Perspective:**
1. Sign in to Azure Portal
2. Navigate to PIM (search "Privileged Identity Management")
3. Select "My roles" → "Azure AD roles"
4. Find eligible role
5. Click "Activate"
6. Provide justification
7. Complete MFA if required
8. Wait for approval (if configured)
9. Access granted for specified duration

**Default Activation Settings:**
- **Maximum duration**: 8 hours
- **Require MFA**: Yes (recommended)
- **Require justification**: Yes
- **Require approval**: Optional
- **Notification**: Yes

### PIM for Azure Resources

Manages just-in-time access to Azure subscriptions, resource groups, and resources.

**Supported Resources:**
- Subscriptions
- Resource Groups
- Virtual Machines
- Storage Accounts
- Key Vaults
- SQL Databases
- And all other Azure resources

**Activation Same as Azure AD Roles:**
```
Navigate to PIM → My roles → Azure resources 
→ Select eligible role → Activate
```

### Configuration Steps

**1. Enable PIM (Automatic with P2 License)**

**2. Discover Resources:**
```
PIM → Azure resources → Discover resources
→ Select subscriptions to manage
```

**3. Configure Role Settings:**
```
PIM → Azure AD roles → Settings 
→ Select role → Edit
```

**Settings to Configure:**
- Activation maximum duration (1-24 hours)
- Require MFA on activation
- Require justification
- Require ticket information
- Require approval
- Select approvers
- Notification settings

**4. Assign Eligible Roles:**
```
PIM → Azure AD roles → Roles 
→ Select role → Add assignments
→ Select member → Assignment type: Eligible
→ Set duration (start and end date)
```

**5. Configure Alerts:**
- Too many global administrators
- Roles being activated too frequently
- Duplicate role assignments
- Roles assigned outside PIM

### PIM Best Practices

✅ Make all privileged access eligible (not permanent)
✅ Require MFA for all role activations
✅ Set activation duration to minimum needed (2-4 hours typical)
✅ Require approval for highly sensitive roles
✅ Enable notifications for all activations
✅ Conduct regular access reviews (monthly for critical roles)
✅ Use custom Azure AD roles for least privilege
✅ Document justification requirements
✅ Limit permanent assignments to break-glass accounts only
✅ Monitor PIM audit logs regularly

### PowerShell Commands

```powershell
# Connect with PIM permissions
Connect-MgGraph -Scopes "RoleManagement.ReadWrite.Directory"

# Get PIM role assignments
Get-MgRoleManagementDirectoryRoleEligibilitySchedule

# Create eligible assignment
$params = @{
    PrincipalId = "user-id"
    RoleDefinitionId = "role-id"
    DirectoryScopeId = "/"
    Action = "AdminAssign"
    ScheduleInfo = @{
        StartDateTime = Get-Date
        Expiration = @{
            Type = "AfterDuration"
            Duration = "PT8H"
        }
    }
}
New-MgRoleManagementDirectoryRoleEligibilityScheduleRequest -BodyParameter $params

# Activate eligible role
$params = @{
    PrincipalId = "user-id"
    RoleDefinitionId = "role-id"
    DirectoryScopeId = "/"
    Action = "SelfActivate"
    Justification = "Need access for incident response"
}
New-MgRoleManagementDirectoryRoleAssignmentScheduleRequest -BodyParameter $params
```

---

## 📄 Terms of Use

### What is Terms of Use?

Presents terms and conditions that users must accept before accessing resources. Useful for compliance and legal requirements.

### Key Features
- Present PDF documents to users
- Require acceptance before access
- Track acceptance in audit logs
- Conditional Access integration
- Re-acceptance on schedule

### Configuration

**1. Create Terms of Use:**
```
Azure AD → Identity Governance 
→ Terms of Use → New Terms
```

**2. Upload PDF:**
- Create PDF with terms and conditions
- Upload to Azure AD
- Set display name and language

**3. Configure Settings:**
- Require users to expand terms
- Expire user consents (require re-acceptance)
- Frequency of re-acceptance
- Duration before expiration

**4. Apply with Conditional Access:**
```
Conditional Access → New Policy 
→ Grant → Require terms of use
```

### Use Cases
- Acceptable use policies
- Data privacy policies
- Third-party access agreements
- Regulatory compliance requirements
- Guest user access terms

---

## 🔄 Lifecycle Workflows

### What are Lifecycle Workflows?

Automated workflows that execute tasks at key points in the employee lifecycle: joiner, mover, leaver.

### Workflow Types

**1. Joiner Workflows (Onboarding)**
- Send welcome email
- Add to groups
- Assign licenses
- Create Teams site
- Schedule training

**2. Mover Workflows (Job Change)**
- Update group memberships
- Change access packages
- Notify managers
- Update profile information

**3. Leaver Workflows (Offboarding)**
- Remove access
- Disable account
- Delete data
- Forward email
- Notify IT

### Configuring Workflows

```
Azure AD → Identity Governance 
→ Lifecycle workflows → Create workflow
```

**Workflow Components:**
1. **Trigger**: What starts the workflow
   - Days before hire date
   - Days after hire date
   - Days before termination
   - Days after termination
   - Attribute changes

2. **Tasks**: Actions to execute
   - Email notifications
   - Group/license assignments
   - Account operations
   - Custom logic apps

3. **Execution**: When and how
   - Immediate or scheduled
   - Sequential or parallel
   - Success/failure handling

---

## 📖 Important Acronyms

| Acronym | Full Form |
|---------|-----------|
| **PIM** | Privileged Identity Management |
| **JIT** | Just-in-Time |
| **RBAC** | Role-Based Access Control |
| **ToU** | Terms of Use |
| **ELM** | Entitlement Lifecycle Management |
| **PAM** | Privileged Access Management |

---

## 💻 Essential Commands Reference

### Access Reviews
```powershell
# Create access review
New-MgIdentityGovernanceAccessReviewDefinition

# Get review status
Get-MgIdentityGovernanceAccessReviewDefinitionInstanceDecision

# Apply review decisions
Invoke-MgBatchIdentityGovernanceAccessReviewDefinitionInstance
```

### Entitlement Management
```powershell
# List access packages
Get-MgEntitlementManagementAccessPackage

# Assign access package
New-MgEntitlementManagementAccessPackageAssignmentRequest

# Remove access package
Remove-MgEntitlementManagementAccessPackageAssignment
```

### PIM
```powershell
# List eligible roles
Get-MgRoleManagementDirectoryRoleEligibilitySchedule

# Activate role
New-MgRoleManagementDirectoryRoleAssignmentScheduleRequest

# List active assignments
Get-MgRoleManagementDirectoryRoleAssignmentSchedule
```

---

## 🎯 Common Exam Scenarios

**Scenario 1: Regular Access Review**
**Q:** Users in HR group need quarterly access verification. What should you configure?
**A:** Create Access Review with quarterly frequency and HR group as scope

**Scenario 2: Temporary Admin Access**
**Q:** Developer needs Global Admin for 2 hours to troubleshoot. What's the best approach?
**A:** Use PIM to assign eligible Global Admin role, developer activates for 2 hours

**Scenario 3: External User Access**
**Q:** Partners need access to specific resources with approval. What should you configure?
**A:** Create Access Package with external users policy and approval workflow

**Scenario 4: Compliance Documentation**
**Q:** Regulatory requirement to have users accept terms before accessing sensitive data. How to implement?
**A:** Create Terms of Use PDF and enforce with Conditional Access policy

**Scenario 5: Automated Onboarding**
**Q:** New employees should automatically receive access on start date. How to implement?
**A:** Configure Lifecycle Workflow triggered on hire date with group/license assignments

---

## 💡 10 Critical Exam Tips

1. **PIM requires Azure AD Premium P2** - Both PIM for Azure AD roles and Azure resources need P2

2. **Eligible assignments are preferred over permanent** - Follow least privilege principle with JIT access

3. **Access Reviews support groups, apps, and roles** - Can review any type of access assignment

4. **Entitlement Management requires P2** - Access packages and My Access portal need Premium P2

5. **Maximum PIM activation duration is 24 hours** - Default is 8 hours, configurable per role

6. **Terms of Use integrate with Conditional Access** - Enforce acceptance as access control

7. **Access Review results can auto-apply** - Automatically remove access if not approved

8. **PIM activation can require approval** - Configure multi-stage approval for sensitive roles

9. **Lifecycle Workflows automate identity tasks** - Joiner/Mover/Leaver scenarios

10. **PIM logs all activation attempts** - Complete audit trail in Azure AD audit logs

---

## ⚠️ 5 Common Exam Traps

1. **TRAP:** Thinking Access Reviews are automatic
   - **REALITY:** Reviews present recommendations; reviewers must approve/deny

2. **TRAP:** Believing PIM gives permanent access
   - **REALITY:** PIM provides time-limited, just-in-time access that expires

3. **TRAP:** Confusing eligible and active assignments
   - **REALITY:** Eligible requires activation; Active is permanent (avoid this)

4. **TRAP:** Assuming Terms of Use blocks access automatically
   - **REALITY:** Must be enforced via Conditional Access policy

5. **TRAP:** Thinking Entitlement Management works without P2
   - **REALITY:** Access packages require Azure AD Premium P2 license

---

## ✅ Quick Reference Checklist

Before the exam, ensure you can:

- [ ] Explain the four pillars of Identity Governance
- [ ] Configure Access Reviews for groups and applications
- [ ] Create Access Packages with approval workflows
- [ ] Assign eligible roles in PIM
- [ ] Activate a role using PIM
- [ ] Configure PIM role settings (duration, MFA, approval)
- [ ] Create and enforce Terms of Use
- [ ] Understand Lifecycle Workflow triggers and tasks
- [ ] Differentiate between eligible and active role assignments
- [ ] Know which features require Premium P2

---

**Study Focus:** PIM is heavily tested! Understand the difference between eligible and active assignments, know the activation process, and remember that P2 is required.

---

*Chapter 5 Complete - Master Identity Governance for AZ-500!*
