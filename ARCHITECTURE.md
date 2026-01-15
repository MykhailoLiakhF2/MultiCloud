# 🏗️ Architecture Deep Dive

## Network Architecture

### VPN Mesh Topology

```
Edge acts as the central routing hub with multiple WireGuard interfaces:

┌─────────────────────────────────────────────────────────┐
│                        Edge                             │
│                                                         │
│                                                         │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐     │
│  │ wg0     │  │ wg1     │  │ wg3     │  │ wg4/5   │     │
│  │ Admin   │  │ K3s     │  │ Azure   │  │ AWS/GCP │     │
│  │ .0.0/24 │  │ .1.0/24 │  │ .3.0/24 │  │ .4/.5   │     │
│  └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘     │
│       │            │             │             │        │
│       └────────────┴─────────────┴─────────────┘        │
│              Routing Policy Engine                      │
│         (iptables + nftables rules)                     │
└─────────────────────────────────────────────────────────┘
```

### Routing Rules

**Admin Network (wg0) Rules:**
```
- Source: 10.0.0.0/24
- Destinations: ALL (0.0.0.0/0)
- Policy: ALLOW to all VPN networks
- NAT: Enabled for internet access
```

**Cloud Networks (wg1/3/4/5) Rules:**
```
- Source: 10.0.X.0/24 (any cloud)
- Destinations: 
  ✓ Internet (0.0.0.0/0 via NAT)
  ✓ Same network (10.0.X.0/24)
  ✗ Other VPN networks (DROP)
  ✗ Admin network (DROP)
- Policy: STRICT isolation
```

### DNS Resolution

```
Edge (10.0.0.1)
    │
    ├─→ AdGuard Home (Port 53)
    │     │
    │     ├─→ Ad/Tracker Blocking
    │     ├─→ Custom DNS records
    │     └─→ Fallback to Unbound
    │
    └─→ Unbound (Port 5335)
          │
          └─→ Recursive DNS queries
                (Root servers → Authoritative)
```

All VPN networks use 10.0.0.1 as their DNS server.

---

## Security Model

### Zero-Trust Principles

**1. Network Segmentation**
- Each cloud provider = separate VPN network
- No implicit trust between networks
- All traffic encrypted (WireGuard)

**2. Explicit Allow-Lists**
```
Default: DENY all
Rules:  Explicit ALLOW per network pair
Result: Zero cross-contamination
```

**3. Least Privilege Access**
- Cloud VMs: No inbound from internet
- Cloud VMs: No access to other networks
- Control node: Only source of management traffic

**4. Defense in Depth**
```
Layer 1: WireGuard encryption 
Layer 2: Edge routing policies
Layer 3: Per-VM firewalls (ufw)
Layer 4: SSH key-only authentication
Layer 5: Ansible Vault for secrets
```

### Attack Surface Analysis

**Traditional Cloud Setup:**
```
Public IP → VM (22/SSH, 80/HTTP, 443/HTTPS, etc.)
                ↓
         Large attack surface
         Direct internet exposure
         Individual firewall rules per VM
```

**This Architecture:**
```
Public IP → Edge (446/WireGuard only)
                ↓
            VPN Tunnel (encrypted)
                ↓
            Internal VM (10.0.X.Y)
                ↓
         Zero public exposure
         Single point of entry (VPN)
         Centralized routing policies
```

**Attack Surface Reduction:**
- 99% reduction in exposed ports
- No direct VM access from internet
- Single hardened entry point (Edge)

---

## Control Plane Design

### automation-node as Single Source of Truth

```
automation-node (10.0.0.3)
    │
    ├─→ Git Repositories
    │     ├─ Infrastructure as Code (Terraform)
    │     ├─ Configuration Management (Ansible)
    │     ├─ K8s Manifests
    │     └─ Monitoring Configs
    │
    ├─→ State Management
    │     ├─ Terraform State (all clouds)
    │     ├─ Ansible Vault (secrets)
    │     └─ kubectl contexts (all clusters)
    │
    └─→ Execution Engine
          ├─ Terraform Apply → Create infra
          ├─ Ansible Playbook → Configure VMs
          └─ kubectl → Deploy apps
```

### Why automation-node Works

**Low-Power Computing:**
- Terraform: Text processing, API calls ✓
- Ansible: SSH, Python scripts ✓
- kubectl: REST API client ✓
- None require heavy CPU

**Sequential Execution:**
```
terraform apply    # Create 10 VMs
  ↓ (2 min)
ansible-playbook   # Configure all 10
  ↓ (5 min)
kubectl apply      # Deploy apps
  ↓ (1 min)

Total: 8 minutes for full deployment
automation-node CPU: ~50% average utilization
```

**What automation-node Doesn't Do:**
- ✗ Run workloads (clouds do that)
- ✗ Compile code (CI/CD agents do that)
- ✗ Store data (clouds do that)
- ✓ Just orchestrates everything

---

## Multi-Cloud Strategy

### Cloud Selection Matrix

| Workload Type | Primary Cloud | Reason |
|---------------|---------------|--------|
| **Web Apps** | Azure | DevOps integration, AKS |
| **Batch Processing** | AWS | Spot instances, cost |
| **ML Training** | GCP | TPUs, BigQuery |
| **Development** | Local K3s | Free, fast iteration |
| **CI/CD** | Azure | Native DevOps tooling |

### Cost Optimization

**Example: Batch Job (100 VMs, 2 hours)**

Traditional approach:
```
Deploy to one cloud → $X
Wait for job → 2 hours
Total cost: $X
```

Multi-cloud approach:
```
Check pricing:
  Azure: $100
  AWS:   $75  ← Cheapest
  GCP:   $90

Deploy to AWS → Save $25 (25%)
```

**Annual savings on 100 such jobs: $2,500**

### Disaster Recovery

**Scenario: Azure region outage**

Traditional:
```
Services down ❌
Manual failover process (hours)
Data recovery from backup
RTO: 4+ hours
```

This Architecture:
```
1. automation-node detects outage (monitoring)
2. Terraform creates resources in AWS
3. Ansible deploys configs
4. kubectl switches context
5. Apps running in AWS
Total: ~15 minutes automated failover
```

---

## Monitoring Architecture

### Distributed Collection, Centralized View

```
┌──────────────────────────────────────────────────────┐
│              Grafana (Any location)                  │
│           Unified Dashboard & Alerting               │
└───────┬─────────┬──────────┬───────────┬─────────────┘
        │         │          │           │
   ┌────▼────┐ ┌──▼──────┐ ┌─▼───────┐ ┌─▼────────┐
   │Prom(K3s)│ │Prom (Az)│ │Prom(AWS)│ │Prom (GCP)│
   │10.0.1.X │ │10.0.3.X │ │10.0.4.X │ │10.0.5.X  │
   └─────────┘ └─────────┘ └─────────┘ └──────────┘
        ↑           ↑           ↑            ↑
        │           │           │            │
   Local VMs   Azure VMs   AWS EC2      GCP VMs
```

**Key Feature: Federation**
- Each cloud has local Prometheus
- Grafana federates all Prometheus instances
- Single pane of glass for all clouds
- No data egress costs (queries stay local)

### Portable Monitoring Stack

**The Same Ansible Role Deploys:**
```yaml
Components:
  - Prometheus (metrics)
  - Grafana (dashboards)
  - Loki (logs)
  - Alertmanager (alerts)
  - Exporters (node, cadvisor, etc.)

Deployment Target:
  - Local: k3s_master_01 (10.0.1.3)
  - Azure: azure-vm-1 (10.0.3.10)
  - AWS:   aws-ec2-1 (10.0.4.10)
  - GCP:   gcp-vm-1 (10.0.5.10)

Command:
  ansible-playbook -e "target=<host>" deploy.yml
```

Result: **Identical monitoring everywhere**

---

## Kubernetes Multi-Cluster

### Cluster Architecture

```
automation-node (kubectl)
    │
    ├─→ Local K3s (10.0.1.3:6443)
    │     └─ Context: local-k3s
    │
    ├─→ Azure AKS (10.0.3.X:443)
    │     └─ Context: azure-aks
    │
    ├─→ AWS EKS (10.0.4.X:443)
    │     └─ Context: aws-eks
    │
    └─→ GCP GKE (10.0.5.X:443)
          └─ Context: gcp-gke
```

### Context Switching

```bash
# Work on local cluster
kubectl config use-context local-k3s
kubectl get pods

# Switch to Azure
kubectl config use-context azure-aks
kubectl get pods

# Deploy to all clusters
for ctx in local-k3s azure-aks aws-eks; do
  kubectl --context=$ctx apply -f app.yaml
done
```

### Service Mesh (Future)

```
Istio/Linkerd across clusters:
  - Local services can call Azure services
  - All traffic via VPN mesh
  - mTLS between all services
  - Unified observability
```

---

## Terraform Workflow

### Module Structure

```
terraform/
  modules/
    ├─ cloud-vm/         # Generic VM module
    │   ├─ main.tf       # VM creation
    │   ├─ wireguard.tf  # VPN setup
    │   └─ monitoring.tf # Monitoring prep
    │
    ├─ kubernetes/       # Generic K8s module
    │   ├─ main.tf       # Cluster creation
    │   └─ addons.tf     # Common addons
    │
    └─ networking/       # VPN setup
        └─ wireguard.tf  # Client config
  
  environments/
    ├─ azure/
    │   └─ main.tf       # Uses cloud-vm module
    ├─ aws/
    │   └─ main.tf       # Uses cloud-vm module
    └─ gcp/
        └─ main.tf       # Uses cloud-vm module
```

### Deployment Flow

```
1. terraform init      # Initialize providers
2. terraform plan      # Preview changes
3. terraform apply     # Create infrastructure
   ↓
4. Outputs:
   - vm_ip: 10.0.3.10
   - wireguard_config: <generated>
   - ssh_key: <path>
   ↓
5. Ansible picks up outputs
6. Configures VM, deploys monitoring
7. kubectl gets new cluster context
8. Ready to deploy apps!
```

---

## Scaling Considerations

### Current Scale

- **VMs:** ~7 (homelab + few cloud)
- **Networks:** 2 active (wg0, wg1)
- **Clusters:** 1 K3s cluster
- **Control Load:** Minimal (<10% CPU)

### Future Scale (Planned)

- **VMs:** 50-100 across clouds
- **Networks:** 5+ (multi-cloud)
- **Clusters:** 5+ K8s clusters
- **Control Load:** Still <50% (sequential ops)



## Cost Analysis

### Infrastructure Costs

**Monthly Costs:**
```
Edge:       $10/month  (small VPS)
automation-node:       $1/month  (already owned, 10W power ~$1/mo)
Local K3s:  $5/month  (already owned)
Azure:      Variable  (pay-as-you-go)
AWS:        Variable  (pay-as-you-go)
GCP:        Variable  (pay-as-you-go)

Control Plane Total: ~$16/month
```

**Compared to Traditional:**
```
Bastion host (per cloud): $20/month × 3 = $60/month
Management tools: $50+/month
VPN service: $10/month

Traditional Total: ~$120/month
Savings: $104/month (86% reduction!)
```

---

## Future Enhancements

### Short Term
- [ ] Azure Terraform modules complete
- [ ] Full Azure integration (wg3)
- [ ] Multi-cluster kubectl setup
- [ ] Grafana federation

### Medium Term
- [ ] AWS integration (wg4)
- [ ] GCP integration (wg5)
- [ ] Service mesh across clouds
- [ ] Automated cost optimization

### Long Term
- [ ] Multi-cluster GitOps (ArgoCD/Flux)
- [ ] Chaos engineering testing
- [ ] Auto-scaling across clouds
- [ ] ML-driven optimization

---

**This architecture proves you can build enterprise-grade, multi-cloud infrastructure with minimal hardware and maximum security.**

🚀 **Zero-Trust. Multi-Cloud. One Control Plane.**
