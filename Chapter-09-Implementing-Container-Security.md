# Chapter 9: Implementing Container Security

## 📋 Chapter Overview

Container security covers Docker, Kubernetes (AKS), and Azure Container Registry (ACR) security. Important for modern cloud-native applications.

**Exam Weight:** Medium (Part of Secure Data and Applications domain)

---

## 🔑 Key Topics

1. Azure Container Registry (ACR)
2. Azure Kubernetes Service (AKS) Security
3. Container Image Scanning
4. Microsoft Defender for Containers
5. Pod Security
6. Network Policies
7. Secrets Management in Containers
8. Container Isolation

---

## 📦 Azure Container Registry (ACR)

### Overview
Private Docker registry service in Azure. Stores and manages container images securely.

### Service Tiers
| Tier | Storage | Throughput | Geo-replication |
|------|---------|------------|-----------------|
| **Basic** | 10 GB | Low | No |
| **Standard** | 100 GB | Medium | No |
| **Premium** | 500 GB | High | Yes ⭐ |

### Security Features
- **Private endpoints** - VNet integration
- **Firewall rules** - IP-based access control
- **Managed identity** - Azure AD authentication
- **Content trust** - Image signing
- **Vulnerability scanning** - Built-in with Defender
- **Customer-managed keys** - Encryption at rest

### Create ACR
```bash
# Create container registry
az acr create \
  --resource-group myRG \
  --name myACR \
  --sku Premium \
  --location eastus

# Enable admin account (not recommended for production)
az acr update --name myACR --admin-enabled true

# Login to ACR
az acr login --name myACR
```

### Image Management
```bash
# Build and push image
az acr build --registry myACR --image myapp:v1 .

# List images
az acr repository list --name myACR

# Show image tags
az acr repository show-tags --name myACR --repository myapp

# Delete image
az acr repository delete --name myACR --image myapp:v1
```

### ACR Authentication Methods
1. **Azure AD identity** ⭐ Recommended
2. **Service principal** - Automation
3. **Admin account** - Testing only
4. **Managed identity** - From Azure services

---

## ☸️ Azure Kubernetes Service (AKS) Security

### AKS Security Layers

**1. Cluster Security**
- RBAC integration with Azure AD
- Network policies
- Private clusters
- Authorized IP ranges

**2. Node Security**
- Automatic OS updates
- Security patches
- Node pool isolation

**3. Pod Security**
- Pod security policies
- Security contexts
- Resource limits

**4. Network Security**
- Network policies (Calico/Azure)
- Service mesh (Istio)
- Ingress controllers with WAF

### Create Secure AKS Cluster
```bash
# Create AKS with Azure AD integration
az aks create \
  --resource-group myRG \
  --name myAKS \
  --enable-aad \
  --enable-azure-rbac \
  --network-plugin azure \
  --network-policy azure \
  --enable-managed-identity \
  --attach-acr myACR

# Enable private cluster
az aks create \
  --resource-group myRG \
  --name myAKS \
  --enable-private-cluster \
  --private-dns-zone none
```

### Azure AD Integration
```bash
# Enable Azure AD RBAC
az aks update \
  --resource-group myRG \
  --name myAKS \
  --enable-azure-rbac

# Assign role to user
az role assignment create \
  --assignee user@contoso.com \
  --role "Azure Kubernetes Service Cluster User Role" \
  --scope /subscriptions/.../myAKS
```

### Network Policies
```yaml
# Deny all ingress traffic by default
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all
spec:
  podSelector: {}
  policyTypes:
  - Ingress

# Allow specific traffic
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-backend
spec:
  podSelector:
    matchLabels:
      app: backend
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: frontend
    ports:
    - protocol: TCP
      port: 8080
```

---

## 🛡️ Microsoft Defender for Containers

### Features
- **Vulnerability assessment** - Scan container images
- **Runtime threat detection** - Anomaly detection
- **Kubernetes security** - AKS protection
- **Registry scanning** - ACR integration
- **Compliance** - CIS benchmarks

### Enable Defender for Containers
```bash
# Enable at subscription level
az security pricing create \
  --name Containers \
  --tier Standard

# Enable for specific ACR
az security auto-provisioning-setting update \
  --auto-provision on \
  --name default
```

### Vulnerability Scanning
```bash
# Scan image in ACR (automatic with Defender)
# View results in Defender for Cloud

# Get scan results via CLI
az security assessment list \
  --scope /subscriptions/.../resourceGroups/myRG

# Remediate vulnerabilities
# 1. Update base images
# 2. Patch application dependencies
# 3. Rebuild and push images
```

### Security Recommendations
- Remove vulnerable images
- Use minimal base images
- Run containers as non-root
- Limit container capabilities
- Use read-only root filesystems
- Implement network segmentation

---

## 🔐 Container Secrets Management

### Azure Key Vault Integration

**Method 1: Secrets Store CSI Driver** ⭐ Recommended
```bash
# Enable CSI driver on AKS
az aks enable-addons \
  --resource-group myRG \
  --name myAKS \
  --addons azure-keyvault-secrets-provider

# Create SecretProviderClass
kubectl apply -f - <<EOF
apiVersion: secrets-store.csi.x-k8s.io/v1
kind: SecretProviderClass
metadata:
  name: azure-kvname
spec:
  provider: azure
  parameters:
    usePodIdentity: "true"
    keyvaultName: "myKeyVault"
    objects: |
      array:
        - |
          objectName: dbPassword
          objectType: secret
    tenantId: "tenant-id"
EOF
```

**Method 2: Kubernetes Secrets** (Less secure)
```bash
# Create secret from literal
kubectl create secret generic db-credentials \
  --from-literal=username=admin \
  --from-literal=password=secretpass

# Use in pod
apiVersion: v1
kind: Pod
metadata:
  name: myapp
spec:
  containers:
  - name: myapp
    image: myapp:v1
    env:
    - name: DB_USERNAME
      valueFrom:
        secretKeyRef:
          name: db-credentials
          key: username
```

---

## 🔒 Pod Security Best Practices

### Security Context
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure-pod
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    fsGroup: 2000
    seccompProfile:
      type: RuntimeDefault
  containers:
  - name: myapp
    image: myapp:v1
    securityContext:
      allowPrivilegeEscalation: false
      capabilities:
        drop:
        - ALL
      readOnlyRootFilesystem: true
```

### Resource Limits
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: resource-limited
spec:
  containers:
  - name: myapp
    image: myapp:v1
    resources:
      requests:
        memory: "64Mi"
        cpu: "250m"
      limits:
        memory: "128Mi"
        cpu: "500m"
```

---

## 📊 Container Security Checklist

### Image Security
- [ ] Use official base images
- [ ] Scan images for vulnerabilities
- [ ] Sign images with Docker Content Trust
- [ ] Use specific image tags (not :latest)
- [ ] Minimize layers and dependencies
- [ ] Run as non-root user

### Registry Security
- [ ] Use private ACR
- [ ] Enable vulnerability scanning
- [ ] Implement access controls (RBAC)
- [ ] Enable audit logging
- [ ] Use managed identities
- [ ] Enable firewall rules

### Cluster Security
- [ ] Enable Azure AD integration
- [ ] Implement RBAC
- [ ] Use network policies
- [ ] Enable private cluster
- [ ] Restrict API server access
- [ ] Enable audit logging

### Runtime Security
- [ ] Enable Defender for Containers
- [ ] Monitor for anomalies
- [ ] Implement pod security policies
- [ ] Use security contexts
- [ ] Limit container capabilities
- [ ] Encrypt secrets

---

## 💻 Essential Commands

### ACR Commands
```bash
# Build image
az acr build --registry myACR --image app:v1 .

# Import image
az acr import --name myACR --source docker.io/library/nginx:latest

# Show vulnerabilities
az acr manifest list-metadata --registry myACR --name app

# Delete image
az acr repository delete --name myACR --image app:v1 --yes
```

### AKS Commands
```bash
# Get credentials
az aks get-credentials --resource-group myRG --name myAKS

# Enable monitoring
az aks enable-addons --resource-group myRG --name myAKS --addons monitoring

# Upgrade cluster
az aks upgrade --resource-group myRG --name myAKS --kubernetes-version 1.25.0

# Scale nodes
az aks scale --resource-group myRG --name myAKS --node-count 3
```

---

## 📖 Important Acronyms

| Acronym | Full Form |
|---------|-----------|
| **ACR** | Azure Container Registry |
| **AKS** | Azure Kubernetes Service |
| **CSI** | Container Storage Interface |
| **CIS** | Center for Internet Security |
| **OCI** | Open Container Initiative |

---

## 💡 10 Critical Exam Tips

1. **ACR Premium tier required** for geo-replication and CMK encryption

2. **Defender for Containers includes** image scanning and runtime protection

3. **Azure AD integration recommended** for AKS authentication and authorization

4. **Network policies must be enabled** during AKS cluster creation (can't add later)

5. **Managed identities preferred** over service principals for AKS

6. **Secrets Store CSI driver is recommended** over Kubernetes secrets

7. **Private AKS clusters hide API server** from public internet

8. **Image scanning happens automatically** when Defender for Containers enabled

9. **Pod security contexts define** user, group, and capabilities

10. **ACR integrates with AKS** using attach-acr parameter

---

## ⚠️ 5 Common Exam Traps

1. **TRAP:** Thinking Basic ACR supports geo-replication
   - **REALITY:** Need Premium tier

2. **TRAP:** Believing network policies can be added anytime
   - **REALITY:** Must enable during cluster creation

3. **TRAP:** Assuming Kubernetes secrets are encrypted
   - **REALITY:** Base64 encoded, not encrypted (use Key Vault)

4. **TRAP:** Thinking admin account is secure for ACR
   - **REALITY:** Use managed identities instead

5. **TRAP:** Believing images are automatically scanned
   - **REALITY:** Need Defender for Containers enabled

---

*Chapter 9 Complete - Secure your containers!*
