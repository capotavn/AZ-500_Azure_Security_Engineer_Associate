# AZ-500 Study Notes: Domain 2

## Implement Platform Protection

---

## 📋 Domain Overview

This domain covers the essential concepts and implementations related to implement platform protection in Microsoft Azure. Focus on understanding core services, best practices, and implementation scenarios.

**Exam Weight:** 20-30% of total exam score

## 📚 Key Topics Covered

1. **Network Security**
2. **Perimeter Security**
3. **Azure Firewall**
4. **Network Security Groups (NSGs)**
5. **Application Security Groups (ASGs)**
6. **Azure DDoS Protection**
7. **Azure Front Door**
8. **Azure Bastion**
9. **Virtual Network Service Endpoints**

---

## 🔑 Key Concepts and Definitions

### Concept 1
This was a time when the users, the servers running the business 
applications, and the domain controllers lived happily within the same network perimeter

### Concept 2
We will walk through many 
hands-on scenarios, including the implementation of DDoS protection, Web Application 
Firewall, Disk Encryption, just-in-time virtual machine access, Kubernetes RBAC with 
Azure Active Directory, and more

### Concept 3
Securing these private networks from attacks and unauthorized access starts at the 
perimeter (the outer boundary between the untrusted public internet and your Azure 
virtual network resources)

### Concept 4
There are two main objectives 
of network perimeter security:
•	 To filter Distributed Denial of Service (DDoS) attacks before they can cause a 
denial of service for legitimate users of services hosted in our networks

### Concept 5
The Azure 
platform has a service that we can use to achieve this objective – the Azure DDoS 
Protection service

### Concept 6
Implementing Azure Distributed Denial of 
Service (DDoS) Protection
A DDoS attack is a collection of attack types aimed at disrupting the availability of a target 
by overwhelming it with malicious traffic

### Concept 7
It uses the scale and elasticity of Microsoft's 
global network to mitigate DDoS attacks at the Azure network edge

### Concept 8
Before we get into more details on this service, let's review the different categories of 
DDoS attacks so that we are clear on what this service protects against and what it does 
not

### Concept 9
There are three main categories of common DDoS attacks:
•	 Volumetric DDoS attacks: These attacks create congestion by overwhelming 
the network bandwidth capabilities of a target to make it inaccessible

### Concept 10
Examples of volumetric DDoS attacks 
are amplification floods and UDP floods

### Concept 11
Mitigating this category of DDoS attack 
usually involves having a large enough bandwidth to absorb the traffic and scrub 
them with a network that scales on demand

### Concept 12
The Azure DDoS protection service can 
protect against this category of DDoS attack

### Concept 13
•	 Protocol DDoS attacks: These attacks abuse weaknesses in layers 3 and 4 of the 
network protocol stack (OSI model) to render a target inaccessible

### Concept 14
The Azure DDoS protection service can protect against this category of DDoS attack

### Concept 15
170     Implementing Perimeter Security
•	 Application DDoS attacks: These attacks are designed to exploit application-
level weaknesses and vulnerabilities with the intent of making them unavailable

### Concept 16
They are also referred to as Layer 7 DDoS attacks because they target application-
layer processes (Layer 7 refers to the Open Systems Interconnect (OSI) model)

### Concept 17
The Azure DDoS protection service DOES NOT protect against this category 
of DDoS attack

### Concept 18
A Web Application Firewall (WAF) in Azure can be used to protect 
against these

### Concept 19
Now that you have an understanding of what the Azure DDoS protection service can do 
and what it cannot do, let's review the service tiers that it offers

### Concept 20
It continually looks for indicators of DDoS attacks and automatically mitigates the attack 
once it is detected

---

## 📖 Important Acronyms

| Acronym | Full Form |
|---------|----------|
| **WAF** | in Application Gateway or Azure Front Door |
| **SSH** | using PuTTY |
| **VM** | classic VMs are not supported |
| **SQL** | T-SQL |

---

## 🔄 Key Service Comparisons

### NSG vs Azure Firewall

| Feature | NSG | Azure Firewall |
|---------|-----|----------------|
| **Level** | Subnet/NIC | Centralized |
| **Filtering** | Layer 3/4 (IP/Port) | Layer 3-7 (Application) |
| **Threat Intelligence** | No | Yes |
| **Cost** | Free | Pay per deployment + data processed |
| **FQDN Filtering** | No | Yes |

### DDoS Protection Tiers

| Feature | Basic | Standard |
|---------|-------|----------|
| **Cost** | Free | ~$2,944/month |
| **Protection** | Network layer | Network + application layer |
| **Monitoring** | Basic | Advanced with metrics |
| **Cost Protection** | No | Yes (SLA credits) |

---

## 🎯 Common Implementation Scenarios

1. Deploying Azure Firewall with forced tunneling for all outbound traffic inspection
2. Implementing network segmentation using NSGs with application security groups
3. Configuring Azure DDoS Protection Standard for mission-critical workloads
4. Setting up Azure Bastion for secure RDP/SSH access without public IPs
5. Implementing service endpoints and private endpoints for Azure PaaS services

---

## 💡 Critical Exam Tips

1. **NSGs are stateful** - return traffic is automatically allowed. Know the default rules and that you cannot delete them

2. **Application Security Groups (ASGs) simplify NSG rules** by grouping VMs logically instead of by IP addresses

3. **Azure Firewall supports FQDN filtering** while NSGs only support IP-based filtering - critical difference for the exam

4. **DDoS Standard costs ~$3,000/month** but includes cost protection guarantee - know when to recommend Basic vs Standard

5. **Service endpoints vs Private endpoints**: Service endpoints keep traffic on Azure backbone but services still have public IPs; Private endpoints give private IPs in your VNet

6. **Azure Bastion requires a dedicated subnet named 'AzureBastionSubnet'** with minimum /27 prefix

7. **Know NSG evaluation order**: Subnet NSG is evaluated first (inbound), then NIC NSG; reverse for outbound

8. **Azure Firewall requires /26 subnet minimum** named 'AzureFirewallSubnet'

9. **Forced tunneling redirects traffic through on-premises** - requires UDRs and is commonly used with Azure Firewall

10. **Remember: NSG = Layer 4 (IP/Port), Azure Firewall = Layer 7 (Application/FQDN)**

---

## ⚠️ Common Exam Traps and Gotchas

1. **Trap**: Thinking NSG rules are evaluated top-to-bottom (they're evaluated by priority number, lowest first)

2. **Trap**: Not knowing that service endpoints don't provide private IPs (private endpoints do)

3. **Trap**: Confusing Azure Firewall (managed PaaS) with NVAs (network virtual appliances - 3rd party)

4. **Trap**: Thinking DDoS Basic is insufficient (it's actually very robust for most scenarios)

5. **Trap**: Not knowing that Azure Bastion eliminates need for public IPs on VMs

---

## 📝 Quick Reference Checklist

Before the exam, ensure you can:

☐ Create and configure NSGs with appropriate priority and rules
☐ Implement Application Security Groups for simplified network security
☐ Deploy and configure Azure Firewall with application and network rules
☐ Differentiate between service endpoints and private endpoints
☐ Configure Azure DDoS Protection Standard
☐ Implement Azure Bastion for secure VM access
☐ Set up forced tunneling with User-Defined Routes (UDRs)
☐ Configure Azure Front Door with WAF rules
☐ Implement network segmentation and micro-segmentation
☐ Understand the Azure networking security stack (NSG, Firewall, DDoS, etc.)

---

**Study Guide Generated for AZ-500 Certification**
*Focus on hands-on practice in Azure Portal and CLI*
*Last Updated: 1 pages analyzed*
