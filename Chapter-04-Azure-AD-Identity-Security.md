# Chapter 04: Azure AD Identity Security

## 📋 Overview

Identity is the new security perimeter. This chapter covers advanced identity protection mechanisms including Multi-Factor Authentication (MFA), Conditional Access, Identity Protection, and password security best practices.

---

## 🎯 Learning Objectives

- Configure and manage Multi-Factor Authentication (MFA)
- Implement Conditional Access policies
- Configure Azure AD Identity Protection
- Implement Azure AD Password Protection
- Configure sign-in risk and user risk policies
- Investigate and remediate identity-based risks

---

## 🔐 Multi-Factor Authentication (MFA)

### What is MFA?

Authentication using **two or more** of the following factors:
1. **Something you know** - Password, PIN
2. **Something you have** - Phone, hardware token, app
3. **Something you are** - Biometrics (fingerprint, face)

### MFA Methods in Azure AD

| Method | Type | Reliability | User Experience |
|--------|------|-------------|-----------------|
| **Microsoft Authenticator (Notification)** | Push | ⭐⭐⭐⭐⭐ | Best |
| **Microsoft Authenticator (Code)** | TOTP | ⭐⭐⭐⭐⭐ | Good |
| **OATH Hardware Token** | TOTP | ⭐⭐⭐⭐ | Good |
| **SMS** | OTP | ⭐⭐⭐ | Fair (phishing risk) |
| **Voice Call** | Callback | ⭐⭐⭐ | Fair |
| **FIDO2 Security Key** | Hardware | ⭐⭐⭐⭐⭐ | Excellent |
| **Windows Hello** | Biometric | ⭐⭐⭐⭐⭐ | Excellent |

### MFA Configuration Methods

**1. Per-User MFA (Legacy)**
```
Azure AD → Users → Multi-Factor Authentication
├── Enable MFA for specific users
├── Enforce MFA
└── Configure trusted IPs
```

**2. Conditional Access (Modern - Recommended)**
```
Azure AD → Security → Conditional Access
├── Create policy
├── Assign users/groups
├── Define conditions
└── Require MFA as access control
```

### Configuring MFA via Conditional Access

**PowerShell:**
```powershell
# Install required module
Install-Module -Name Microsoft.Graph

# Connect
Connect-MgGraph -Scopes "Policy.ReadWrite.ConditionalAccess"

# Create CA policy requiring MFA
$conditions = @{
    Applications = @{
        IncludeApplications = @("All")
    }
    Users = @{
        IncludeGroups = @("<group-id>")
    }
}

$grantControls = @{
    Operator = "OR"
    BuiltInControls = @("mfa")
}

New-MgIdentityConditionalAccessPolicy `
    -DisplayName "Require MFA for All Users" `
    -State "enabled" `
    -Conditions $conditions `
    -GrantControls $grantControls
```

### MFA Registration

**Methods:**
- **Combined registration** - Register MFA + SSPR together
- **Forced registration** - Users register on first sign-in
- **Pre-registration** - Admin enrolls users

**User Registration Process:**
```
1. User signs in → Prompted "More information required"
2. Choose method (Authenticator app, phone, etc.)
3. Set up chosen method
4. Verify method works
5. Complete registration
```

---

## 🚦 Conditional Access (CA)

### Overview

Conditional Access is the **if-then** enforcement engine for access policies.

```
IF (user/device meets conditions)
THEN (enforce access controls)
```

### CA Policy Components

```
┌─────────────────────────────────────────────┐
│           CONDITIONAL ACCESS POLICY          │
├─────────────────────────────────────────────┤
│  ASSIGNMENTS (Who/What)                     │
│  ├── Users and Groups                       │
│  ├── Cloud Apps or Actions                  │
│  └── Conditions                             │
│      ├── User Risk                          │
│      ├── Sign-in Risk                       │
│      ├── Device Platforms                   │
│      ├── Locations                          │
│      ├── Client Apps                        │
│      └── Device State                       │
├─────────────────────────────────────────────┤
│  ACCESS CONTROLS (What happens)             │
│  ├── Grant                                  │
│  │   ├── Block access                       │
│  │   ├── Grant access                       │
│  │   ├── Require MFA                        │
│  │   ├── Require compliant device           │
│  │   ├── Require hybrid Azure AD join       │
│  │   └── Require approved app               │
│  └── Session                                │
│      ├── Sign-in frequency                  │
│      ├── Persistent browser session         │
│      └── App enforced restrictions          │
└─────────────────────────────────────────────┘
```

### Common CA Policy Examples

#### Policy 1: Require MFA for All Users
```
Assignments:
- Users: All users
- Cloud apps: All cloud apps
- Conditions: None

Access Controls:
- Grant: Require MFA

State: Enabled
```

#### Policy 2: Block Legacy Authentication
```
Assignments:
- Users: All users
- Cloud apps: All cloud apps
- Conditions: 
  - Client apps: Exchange ActiveSync, Other clients

Access Controls:
- Block access

State: Report-only (then Enabled)
```

#### Policy 3: Require Compliant Device for Admins
```
Assignments:
- Users: Directory role = Global Administrator
- Cloud apps: Microsoft Azure Management
- Conditions: Any location

Access Controls:
- Grant: Require device to be marked as compliant

State: Enabled
```

#### Policy 4: Block Access from Specific Countries
```
Assignments:
- Users: All users
- Cloud apps: All cloud apps
- Conditions:
  - Locations: Selected (High-risk countries)

Access Controls:
- Block access

State: Enabled
Exclusions: VPN IP ranges (Named Location)
```

#### Policy 5: Require MFA for Azure Management
```
Assignments:
- Users: All users
- Cloud apps: Microsoft Azure Management
- Conditions: None

Access Controls:
- Grant: Require MFA

State: Enabled
```

### CA Policy Best Practices

✅ **DO:**
- Start with "Report-only" mode
- Use named locations for IP ranges
- Exclude emergency access accounts
- Create baseline policies first
- Document policy intent
- Test with pilot group

❌ **DON'T:**
- Enable all policies immediately
- Block yourself out (always have exclusions)
- Forget about service accounts
- Use overly complex conditions
- Skip testing

### Named Locations

**Types:**
1. **IP-based** - IPv4/IPv6 ranges
2. **Country-based** - Geolocation

**PowerShell:**
```powershell
# Create named location
$ipRanges = @("203.0.113.0/24", "198.51.100.0/24")

New-MgIdentityConditionalAccessNamedLocation `
    -DisplayName "Corporate Network" `
    -IpRanges $ipRanges `
    -IsTrusted $true
```

---

## 🛡️ Azure AD Identity Protection

### Overview

Identity Protection uses **machine learning** to detect and remediate identity risks.

**Requirements:**
- Azure AD Premium P2
- Global Administrator or Security Administrator role

### Risk Types

**1. User Risk**
- Risk that user identity is compromised
- Examples:
  - Leaked credentials
  - Atypical travel patterns
  - Password spray attacks
  - Unusual behavior

**2. Sign-in Risk**
- Risk that sign-in is not by legitimate user
- Examples:
  - Anonymous IP
  - Impossible travel
  - Malware-linked IP
  - Unfamiliar sign-in properties

### Risk Levels

| Level | Description | Action |
|-------|-------------|--------|
| **High** | Strong indication of compromise | Immediate action required |
| **Medium** | Potentially compromised | Investigation recommended |
| **Low** | Low probability of compromise | Monitor |

### Risk Detection Types

| Detection | Type | Description |
|-----------|------|-------------|
| **Leaked credentials** | Offline | Found in dark web/public sources |
| **Azure AD threat intelligence** | Offline/Online | Microsoft's threat intelligence |
| **Impossible travel** | Offline | Sign-ins from distant locations |
| **Anonymous IP** | Real-time | Tor, VPN, proxy |
| **Malware-linked IP** | Offline | Known botnet IPs |
| **Unfamiliar properties** | Real-time | New device/location/browser |
| **Atypical travel** | Offline | Unusual location patterns |
| **Password spray** | Offline | Common passwords tested |

### Risk-Based Policies

#### User Risk Policy
```
Configuration:
├── Assignments: All users
├── User risk level: High
├── Access: Allow with password change required
└── Exclusions: Emergency accounts

Effect: Forces password change for high-risk users
```

**Portal Steps:**
```
Azure AD → Security → Identity Protection
→ User risk policy
├── Assignments: Users to include
├── Conditions: User risk level
├── Controls: Require password change
└── Enforce policy: On
```

#### Sign-in Risk Policy
```
Configuration:
├── Assignments: All users
├── Sign-in risk level: Medium and above
├── Access: Allow with MFA required
└── Exclusions: Emergency accounts

Effect: Requires MFA for risky sign-ins
```

**Portal Steps:**
```
Azure AD → Security → Identity Protection
→ Sign-in risk policy
├── Assignments: Users to include
├── Conditions: Sign-in risk level
├── Controls: Require MFA
└── Enforce policy: On
```

### Identity Protection Workflow

```
1. Risk Detection
   ↓
2. Risk Assessment (Low/Medium/High)
   ↓
3. Policy Evaluation
   ↓
4. ┌─ Risk Policy Triggers
   │  ├─ Require MFA (Sign-in risk)
   │  └─ Require Password Change (User risk)
   │
   └─ Manual Investigation
      ├─ Confirm user compromised
      ├─ Confirm safe
      └─ Dismiss
   ↓
5. Remediation
   ↓
6. Risk Closure
```

### Investigating Risky Users

**Portal:**
```
Azure AD → Security → Identity Protection
→ Risky users
├── View user details
├── Check risk detections
├── Review sign-in activity
└── Take action:
    ├── Confirm user compromised
    ├── Dismiss user risk
    ├── Reset password
    └── Block sign-in
```

**PowerShell:**
```powershell
# Get risky users
Get-AzureADRiskyUser | Where-Object {$_.RiskLevel -eq "high"}

# Get risk detections
Get-AzureADRiskDetection `
    -Filter "userPrincipalName eq 'john@contoso.com'"

# Confirm user compromised
Confirm-AzureADRiskyUser -UserId <user-id>

# Dismiss risk
Dismiss-AzureADRiskyUser -UserId <user-id>
```

---

## 🔒 Azure AD Password Protection

### Overview

Protects against weak passwords using **global banned password list** and **custom banned password list**.

**Requirements:**
- Azure AD Premium P1 or P2 (for custom list)
- Global Administrator role

### Components

**1. Global Banned Password List**
- Maintained by Microsoft
- 500+ common weak passwords
- Automatically applied
- Cannot be disabled
- Variations detected (P@ssw0rd = Password)

**2. Custom Banned Password List**
- Organization-specific terms
- Company name, products, locations
- Up to 1,000 terms
- Requires Premium P1/P2
- Applied in addition to global list

### Password Protection Features

**Smart Lockout:**
- Locks account after failed attempts
- Distinguishes legitimate user from attacker
- Uses machine learning
- Default: 10 failed attempts = 1 minute lockout

**Fuzzy Matching:**
- Detects variations: P@ssw0rd, Passw0rd, Password1
- Case-insensitive
- Common substitutions (0 for o, @ for a)

### Configuration

**Custom Banned Password List:**
```
Azure AD → Security → Authentication methods
→ Password protection
├── Custom banned passwords
│   ├── Enforce custom list: Yes
│   └── Add terms (one per line):
│       - Contoso
│       - Azure500
│       - CompanyName2025
└── Mode: Enforced
```

**PowerShell:**
```powershell
# Enable custom banned passwords (not directly supported via PowerShell)
# Use Portal or Graph API

# Configure lockout settings
Set-MsolPasswordPolicy `
    -ValidityPeriod 90 `
    -NotificationDays 14 `
    -LockoutThreshold 10 `
    -LockoutDurationInSeconds 60
```

### On-Premises Password Protection

**Components:**
- **DC Agent** - Installed on domain controllers
- **Proxy Service** - Intermediary to Azure AD

**Architecture:**
```
Azure AD Password Protection
    ↓ (HTTPS)
On-Premises Proxy Service
    ↓ (RPC)
DC Agent (on Domain Controllers)
    ↓
On-Premises Active Directory
```

**Deployment:**
```powershell
# Install DC Agent on each DC
.\AzureADPasswordProtectionDCAgentSetup.msi

# Install Proxy on member server
.\AzureADPasswordProtectionProxySetup.exe

# Register proxy
Register-AzureADPasswordProtectionProxy `
    -AccountUpn "admin@contoso.com"

# Register forest
Register-AzureADPasswordProtectionForest `
    -AccountUpn "admin@contoso.com"
```

---

## 🔍 Monitoring and Reporting

### Sign-in Logs

**Access:**
```
Azure AD → Monitoring → Sign-in logs
```

**Filter by:**
- User
- Application
- Date/time
- Status (Success/Failure)
- Conditional Access policy
- Device platform

**Key Information:**
- Sign-in time
- User and application
- IP address and location
- Device information
- Conditional Access policy results
- MFA details

**PowerShell:**
```powershell
# Get sign-in logs
Get-AzureADAuditSignInLogs `
    -Filter "userPrincipalName eq 'john@contoso.com'" `
    | Select-Object UserPrincipalName, CreatedDateTime, Status
```

### Audit Logs

**What's Logged:**
- User and group changes
- Directory role assignments
- Password resets
- License assignments
- Application configuration changes
- Conditional Access policy changes

**PowerShell:**
```powershell
# Get audit logs
Get-AzureADAuditDirectoryLogs `
    -Filter "activityDisplayName eq 'Add user'" `
    | Select-Object ActivityDisplayName, ActivityDateTime
```

---

## 💡 Exam Tips

### High-Probability Topics

1. ✅ **MFA Methods** - Know which is most secure (Authenticator > SMS)
2. ✅ **Conditional Access** - Policy components and scenarios
3. ✅ **Identity Protection** - User risk vs. Sign-in risk
4. ✅ **Risk Policies** - When they trigger and what they require
5. ✅ **Password Protection** - Global vs. custom banned lists
6. ✅ **Named Locations** - Trusted vs. untrusted
7. ✅ **Report-only Mode** - Always test CA policies first
8. ✅ **Emergency Access** - Always exclude breakglass accounts

### Common Exam Scenarios

**Scenario 1:** "Block access from specific countries except for admins"
- **Answer:** CA policy with location condition + admin exclusion

**Scenario 2:** "Require MFA for risky sign-ins"
- **Answer:** Sign-in risk policy (Identity Protection P2)

**Scenario 3:** "Force password change when user compromised"
- **Answer:** User risk policy (Identity Protection P2)

**Scenario 4:** "Prevent users from using company name in passwords"
- **Answer:** Custom banned password list (Premium P1+)

**Scenario 5:** "Test CA policy impact without affecting users"
- **Answer:** Report-only mode

**Scenario 6:** "Admin locked out after CA policy enabled"
- **Answer:** Use emergency access account (excluded from policies)

**Scenario 7:** "Allow access from office but require MFA from anywhere else"
- **Answer:** CA policy with named location condition

**Scenario 8:** "User signs in from impossible travel locations"
- **Answer:** Sign-in risk detection → investigate and remediate

### Question Traps to Avoid

❌ **Trap:** Thinking SMS is the most secure MFA method  
✅ **Reality:** Microsoft Authenticator app or FIDO2 key is most secure

❌ **Trap:** Applying CA policies without testing  
✅ **Reality:** Always use Report-only mode first

❌ **Trap:** Forgetting to exclude emergency accounts  
✅ **Reality:** Always exclude breakglass accounts from blocking policies

❌ **Trap:** Confusing user risk with sign-in risk  
✅ **Reality:** User risk = identity compromised; Sign-in risk = session suspicious

❌ **Trap:** Thinking Password Protection works without Premium  
✅ **Reality:** Custom list requires Premium P1 or P2

❌ **Trap:** Enabling all risk detections immediately  
✅ **Reality:** Start with sign-in risk policy, monitor, then add user risk

❌ **Trap:** Blocking legacy auth without checking impact  
✅ **Reality:** Identify apps using legacy auth first (Sign-in logs)

### Memory Aids

**MFA Methods (Best to Worst) - "FIDO MATHS"**
- **F**IDO2 Security Key
- **I**n-app (Authenticator notification)
- **D**ynamic code (Authenticator TOTP)
- **O**ATH hardware token
- **M**obile phone (SMS)
- **A**udio (Voice call)
- **T**imed password (third-party TOTP)
- **H**ardware token
- **S**oftware token

**CA Policy Components - "WACDS"**
- **W**ho - Users and groups
- **A**pps - Cloud apps or actions
- **C**onditions - Risk, location, device, etc.
- **D**o - Access controls (grant/block)
- **S**ession - Session controls

**Identity Protection Risks - "USS"**
- **U**ser Risk - Identity compromised (require password change)
- **S**ign-in Risk - Session suspicious (require MFA)
- **S**mart remediation - Automated + manual investigation

**Password Protection Features - "GLFS"**
- **G**lobal banned list
- **L**ockout (smart lockout)
- **F**uzzy matching
- **S**ubstitution detection

---

## 🧪 Hands-On Labs

### Lab 1: Configure MFA
```
Objective: Enable and test MFA
Duration: 30 minutes

Tasks:
1. Enable Azure AD Premium P2 trial
2. Create CA policy requiring MFA for all users
3. Exclude test admin account
4. Enable policy in Report-only mode
5. Test sign-in experience
6. Review What If results
7. Enable policy
8. Configure MFA methods in Authentication methods policy
```

### Lab 2: Conditional Access Policies
```
Objective: Create multiple CA policies
Duration: 60 minutes

Create policies for:
1. Require MFA for all users
2. Block legacy authentication
3. Require compliant device for Azure portal
4. Block access from high-risk countries
5. Require password change for high user risk
6. Test each policy with What If tool
```

### Lab 3: Identity Protection
```
Objective: Configure risk-based policies
Duration: 45 minutes

Tasks:
1. Navigate to Identity Protection
2. Review risk detections
3. Configure sign-in risk policy (Medium+)
4. Configure user risk policy (High)
5. Create risky user (test account)
6. Investigate and remediate
7. Confirm/dismiss risks
```

### Lab 4: Password Protection
```
Objective: Configure password security
Duration: 25 minutes

Tasks:
1. Review global banned password list
2. Add custom banned passwords
3. Configure smart lockout
4. Test weak password rejection
5. Test lockout mechanism
6. Review password protection events
```

---

## 📚 Additional Resources

### Microsoft Documentation
- [Azure AD MFA Documentation](https://learn.microsoft.com/azure/active-directory/authentication/concept-mfa-howitworks)
- [Conditional Access Documentation](https://learn.microsoft.com/azure/active-directory/conditional-access/)
- [Identity Protection](https://learn.microsoft.com/azure/active-directory/identity-protection/)

### Microsoft Learn Modules
- [Secure Azure AD users with MFA](https://learn.microsoft.com/training/modules/secure-aad-users-with-mfa/)
- [Manage user access with Conditional Access](https://learn.microsoft.com/training/modules/manage-user-access-with-conditional-access/)

### Tools
- [Conditional Access What If Tool](https://learn.microsoft.com/azure/active-directory/conditional-access/what-if-tool)
- [Sign-in Diagnostic Tool](https://learn.microsoft.com/azure/active-directory/reports-monitoring/concept-sign-ins)

---

## 📝 Chapter Summary

### Key Takeaways

1. **MFA is mandatory** - Use Conditional Access to enforce
2. **Authenticator app best** - More secure than SMS
3. **CA policies are if-then** - Conditions → Controls
4. **Report-only first** - Test before enforcing
5. **Identity Protection uses ML** - Detects anomalies automatically
6. **Two risk types** - User risk (identity) vs. Sign-in risk (session)
7. **Password protection layered** - Global + custom lists
8. **Smart lockout intelligent** - Distinguishes legitimate from attack
9. **Always exclude emergency accounts** - Prevent lockout
10. **Monitor sign-in logs** - Detect and investigate anomalies

### Next Chapter Preview
Chapter 5 will cover **Azure AD Identity Governance & Privileged Identity Management**, including:
- Privileged Identity Management (PIM)
- Just-in-Time (JIT) access
- Access Reviews
- Entitlement Management
- Privileged Access Workstations (PAW)

---

**End of Chapter 04** | [← Previous: Chapter 03](./Chapter-03-Azure-AD-Hybrid-Identity.md) | [Next: Chapter 05 - Identity Governance →](./Chapter-05-Azure-AD-Identity-Governance.md)
