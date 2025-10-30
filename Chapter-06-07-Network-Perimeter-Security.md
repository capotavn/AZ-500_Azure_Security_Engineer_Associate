# Chapter 06-07: Network & Perimeter Security

## 📋 Overview

These combined chapters cover Azure network security and perimeter protection, including NSGs, Azure Firewall, Application Gateway with WAF, DDoS Protection, Azure Bastion, and network connectivity options.

---

## 🎯 Learning Objectives

- Configure Network Security Groups (NSGs) and Application Security Groups (ASGs)
- Implement Azure Firewall and firewall policies
- Configure Application Gateway with Web Application Firewall (WAF)
- Implement DDoS Protection
- Configure Azure Bastion for secure VM access
- Implement Service Endpoints and Private Endpoints
- Configure VNet peering and network connectivity
- Implement Azure Front Door

---

## 🛡️ Network Security Groups (NSGs)

### Overview

NSGs filter network traffic using **Layer 4 rules** (IP, port, protocol).

**Key Facts:**
- Stateful firewall
- Applied to subnet or NIC
- Default rules + custom rules
- Priority 100-4096 (lower = higher priority)
- Free

### NSG Rule Structure

```
Rule Components:
├── Priority (100-4096)
├── Name
├── Source (IP, CIDR, Service Tag, ASG)
├── Source port range (* or specific)
├── Destination (IP, CIDR, Service Tag, ASG)
├── Destination port range
├── Protocol (TCP, UDP, ICMP, Any)
└── Action (Allow or Deny)
```

### Default NSG Rules

**Inbound Default Rules (Priority 65000+):**
```
AllowVNetInBound       - Allow VNet to VNet traffic
AllowAzureLoadBalancerInBound - Allow Azure LB probes
DenyAllInBound         - Deny everything else
```

**Outbound Default Rules:**
```
AllowVNetOutBound      - Allow VNet to VNet traffic
AllowInternetOutBound  - Allow Internet access
DenyAllOutBound        - Deny everything else (never reached)
```

### Service Tags

Common service tags:
- **VirtualNetwork** - All VNet address spaces
- **AzureLoadBalancer** - Azure Load Balancer
- **Internet** - Public internet
- **Storage** - Azure Storage IPs
- **Sql** - Azure SQL Database IPs
- **AzureActiveDirectory** - Azure AD IPs

### Create NSG - PowerShell

```powershell
# Create NSG
$nsg = New-AzNetworkSecurityGroup `
    -ResourceGroupName "MyRG" `
    -Name "MyNSG" `
    -Location "East US"

# Add inbound rule - Allow RDP from specific IP
$nsg | Add-AzNetworkSecurityRuleConfig `
    -Name "Allow-RDP" `
    -Priority 100 `
    -Access Allow `
    -Direction Inbound `
    -Protocol Tcp `
    -SourceAddressPrefix "203.0.113.0/24" `
    -SourcePortRange "*" `
    -DestinationAddressPrefix "*" `
    -DestinationPortRange 3389 | Set-AzNetworkSecurityGroup

# Associate with subnet
$vnet = Get-AzVirtualNetwork -Name "MyVNet" -ResourceGroupName "MyRG"
Set-AzVirtualNetworkSubnetConfig `
    -VirtualNetwork $vnet `
    -Name "default" `
    -AddressPrefix "10.0.1.0/24" `
    -NetworkSecurityGroup $nsg | Set-AzVirtualNetwork
```

### Application Security Groups (ASGs)

**Purpose:** Group VMs logically for easier NSG rules

**Example:**
```
ASG: WebServers (Web VMs)
ASG: DatabaseServers (DB VMs)

NSG Rule:
Source: Internet
Destination: WebServers (ASG)
Port: 443
Action: Allow

NSG Rule:
Source: WebServers (ASG)
Destination: DatabaseServers (ASG)
Port: 1433
Action: Allow
```

**Create ASG:**
```powershell
New-AzApplicationSecurityGroup `
    -ResourceGroupName "MyRG" `
    -Name "WebServers" `
    -Location "East US"

# Assign VM NIC to ASG
$nic = Get-AzNetworkInterface -Name "web-vm-nic"
$nic.IpConfigurations[0].ApplicationSecurityGroups = $asg
Set-AzNetworkInterface -NetworkInterface $nic
```

---

## 🔥 Azure Firewall

### Overview

**Managed, stateful firewall** with:
- FQDN filtering
- Network rules (Layer 4)
- Application rules (Layer 7)
- Threat intelligence
- DNAT rules
- Centralized management

### Azure Firewall vs. NSG

| Feature | NSG | Azure Firewall |
|---------|-----|----------------|
| **Layer** | Layer 4 only | Layer 4 + Layer 7 |
| **Filtering** | IP, port, protocol | + FQDN, URL |
| **Location** | Distributed (subnet/NIC) | Centralized (hub) |
| **FQDN filtering** | ❌ | ✅ |
| **Threat intelligence** | ❌ | ✅ |
| **IDPS** | ❌ | ✅ (Premium) |
| **TLS inspection** | ❌ | ✅ (Premium) |
| **Cost** | Free | ~$1.25/hour + data |

### Firewall SKUs

**Standard:**
- FQDN filtering
- Network/application rules
- Threat intelligence
- ~$1.25/hour

**Premium:**
- All Standard features
- TLS inspection
- IDPS (Intrusion Detection/Prevention)
- URL filtering
- Web categories
- ~$0.875/hour (base) + $0.014/GB

**Basic:**
- Small deployments (<250 Mbps)
- Limited features
- Lower cost

### Deploy Azure Firewall

```powershell
# Create firewall subnet (must be named "AzureFirewallSubnet")
$vnet = Get-AzVirtualNetwork -Name "Hub-VNet" -ResourceGroupName "MyRG"
Add-AzVirtualNetworkSubnetConfig `
    -Name "AzureFirewallSubnet" `
    -VirtualNetwork $vnet `
    -AddressPrefix "10.0.1.0/26" | Set-AzVirtualNetwork

# Create public IP
$pip = New-AzPublicIpAddress `
    -Name "Firewall-PIP" `
    -ResourceGroupName "MyRG" `
    -Location "East US" `
    -Sku Standard `
    -AllocationMethod Static

# Create firewall
New-AzFirewall `
    -Name "MyFirewall" `
    -ResourceGroupName "MyRG" `
    -Location "East US" `
    -VirtualNetwork $vnet `
    -PublicIpAddress $pip
```

### Firewall Rules

**Network Rule:**
```
Source: 10.0.2.0/24
Destination: 8.8.8.8
Protocol: UDP
Port: 53
Action: Allow
```

**Application Rule (FQDN):**
```
Source: 10.0.2.0/24
Target FQDN: *.microsoft.com, *.azure.com
Protocol: https:443
Action: Allow
```

**NAT Rule (DNAT):**
```
Translate external IP:port to internal IP:port
External: 20.30.40.50:3389
Internal: 10.0.2.4:3389
```

---

## 🌐 Application Gateway with WAF

### Overview

**Layer 7 load balancer** with Web Application Firewall.

**Features:**
- SSL/TLS termination
- Cookie-based session affinity
- URL-based routing
- Multi-site hosting
- WAF protection

### WAF Protection

**OWASP Top 10:**
- SQL injection
- Cross-site scripting (XSS)
- Local file inclusion
- Remote file inclusion
- Session fixation
- Command injection
- CSRF
- etc.

**WAF Modes:**
- **Detection:** Log only
- **Prevention:** Block malicious requests

**Rule Sets:**
- OWASP 3.2 (latest)
- OWASP 3.1
- OWASP 3.0
- Bot protection

### Deploy Application Gateway

```powershell
# Create Application Gateway with WAF
$appgw = New-AzApplicationGateway `
    -Name "MyAppGW" `
    -ResourceGroupName "MyRG" `
    -Location "East US" `
    -Sku WAF_v2 `
    -Tier WAF_v2 `
    -Capacity 2 `
    -BackendAddressPools $pool `
    -BackendHttpSettingsCollection $settings `
    -FrontendIpConfigurations $fipconfig `
    -GatewayIpConfigurations $gipconfig `
    -FrontendPorts $frontendPort `
    -HttpListeners $listener `
    -RequestRoutingRules $rule

# Configure WAF
$wafConfig = Set-AzApplicationGatewayWebApplicationFirewallConfiguration `
    -ApplicationGateway $appgw `
    -Enabled $true `
    -FirewallMode Prevention `
    -RuleSetType OWASP `
    -RuleSetVersion 3.2

Set-AzApplicationGateway -ApplicationGateway $appgw
```

---

## 🛡️ DDoS Protection

### Plans

**Basic (Free):**
- Automatic protection
- Always-on traffic monitoring
- Volume-based attacks
- Included with Azure

**Standard ($2,944/month):**
- All Basic features
- Application layer protection
- Real-time metrics
- Adaptive tuning
- Cost protection guarantee
- DDoS rapid response support

### Enable DDoS Standard

```powershell
# Create DDoS protection plan
New-AzDdosProtectionPlan `
    -ResourceGroupName "MyRG" `
    -Name "MyDDoSPlan" `
    -Location "East US"

# Associate with VNet
$vnet = Get-AzVirtualNetwork -Name "MyVNet" -ResourceGroupName "MyRG"
$vnet.DdosProtectionPlan = New-Object Microsoft.Azure.Commands.Network.Models.PSResourceId
$vnet.DdosProtectionPlan.Id = $ddosPlan.Id
$vnet.EnableDdosProtection = $true
Set-AzVirtualNetwork -VirtualNetwork $vnet
```

---

## 🔒 Azure Bastion

### Overview

**Managed PaaS** for secure RDP/SSH without public IPs.

**Benefits:**
- No public IP on VMs
- No NSG changes needed
- No need to manage jump boxes
- Protection against port scanning
- SSL-based (443)
- Integrated with Azure Portal

### Architecture

```
User → Azure Portal (HTTPS) → Azure Bastion → RDP/SSH → VM (Private IP)
```

### Deploy Bastion

```powershell
# Create Bastion subnet (must be "AzureBastionSubnet")
$vnet = Get-AzVirtualNetwork -Name "MyVNet" -ResourceGroupName "MyRG"
Add-AzVirtualNetworkSubnetConfig `
    -Name "AzureBastionSubnet" `
    -VirtualNetwork $vnet `
    -AddressPrefix "10.0.3.0/27" | Set-AzVirtualNetwork

# Create public IP for Bastion
$pip = New-AzPublicIpAddress `
    -Name "Bastion-PIP" `
    -ResourceGroupName "MyRG" `
    -Location "East US" `
    -Sku Standard `
    -AllocationMethod Static

# Create Bastion
New-AzBastion `
    -ResourceGroupName "MyRG" `
    -Name "MyBastion" `
    -PublicIpAddress $pip `
    -VirtualNetwork $vnet
```

**Connect via Bastion:**
```
Azure Portal → Virtual Machine → Connect → Bastion
→ Enter username/password → Connect
```

---

## 🔗 Service Endpoints vs. Private Endpoints

### Service Endpoints

**How it works:**
- Extends VNet to Azure service
- Traffic uses Azure backbone
- Service keeps public IP
- Free

**Configuration:**
```powershell
# Enable service endpoint on subnet
$vnet = Get-AzVirtualNetwork -Name "MyVNet" -ResourceGroupName "MyRG"
Set-AzVirtualNetworkSubnetConfig `
    -VirtualNetwork $vnet `
    -Name "default" `
    -AddressPrefix "10.0.1.0/24" `
    -ServiceEndpoint "Microsoft.Storage"
Set-AzVirtualNetwork -VirtualNetwork $vnet

# Configure storage firewall
Update-AzStorageAccountNetworkRuleSet `
    -ResourceGroupName "MyRG" `
    -Name "mystorageaccount" `
    -DefaultAction Deny `
    -Bypass AzureServices `
    -VirtualNetworkRule @{
        VirtualNetworkResourceId="/subscriptions/.../subnets/default"
        Action="Allow"
    }
```

### Private Endpoints

**How it works:**
- Creates private IP in VNet for Azure service
- No public internet exposure
- Uses Private Link
- $0.01/hour per endpoint

**Configuration:**
```powershell
# Create private endpoint
$vnet = Get-AzVirtualNetwork -Name "MyVNet" -ResourceGroupName "MyRG"
$subnet = Get-AzVirtualNetworkSubnetConfig -VirtualNetwork $vnet -Name "default"

$privateLinkConn = New-AzPrivateLinkServiceConnection `
    -Name "StorageConnection" `
    -PrivateLinkServiceId "/subscriptions/.../providers/Microsoft.Storage/storageAccounts/mystorageaccount" `
    -GroupId "blob"

New-AzPrivateEndpoint `
    -ResourceGroupName "MyRG" `
    -Name "Storage-PE" `
    -Location "East US" `
    -Subnet $subnet `
    -PrivateLinkServiceConnection $privateLinkConn
```

### Comparison

| Feature | Service Endpoint | Private Endpoint |
|---------|------------------|------------------|
| **IP Type** | Public (service) | Private (VNet) |
| **Routing** | Azure backbone | VNet routing |
| **DNS** | Public DNS | Private DNS |
| **Cost** | Free | $0.01/hour + data |
| **Security** | Good | Better |
| **Use Case** | Cost-effective | Highest security |

---

## 💡 Exam Tips

### High-Priority Topics

1. ✅ **NSG vs. Azure Firewall** - When to use each
2. ✅ **Service Tags** - Common tags and usage
3. ✅ **ASG** - Grouping for simpler rules
4. ✅ **Service Endpoints vs. Private Endpoints** - Key differences
5. ✅ **Azure Bastion** - Secure VM access
6. ✅ **WAF** - OWASP protection
7. ✅ **DDoS** - Basic vs. Standard
8. ✅ **NSG rule priority** - Lower number = higher priority

### Common Scenarios

**Scenario 1:** "Filter traffic by FQDN"
→ Azure Firewall (NSG can't do FQDN)

**Scenario 2:** "Secure RDP access without public IP"
→ Azure Bastion

**Scenario 3:** "Restrict storage to specific VNet"
→ Service Endpoint or Private Endpoint

**Scenario 4:** "Protect web app from OWASP attacks"
→ Application Gateway with WAF

**Scenario 5:** "Free DDoS protection"
→ DDoS Basic (included)

---

## 📝 Summary

**Key Takeaways:**

1. **NSG = Layer 4, free, distributed** - Basic filtering
2. **Azure Firewall = Layer 7, centralized** - Advanced filtering
3. **Bastion = Secure RDP/SSH** - No public IPs needed
4. **Service Endpoint = Azure backbone** - Free, public IP remains
5. **Private Endpoint = Private IP** - Most secure, costs $0.01/hour
6. **WAF = OWASP protection** - Blocks web attacks
7. **DDoS Standard = Advanced** - $2,944/month
8. **ASG = Logical grouping** - Simplifies NSG rules

---

**End of Chapter 06-07** | [Next: Chapter 08 - Host Security →](./Chapter-08-Host-Storage-Security.md)
