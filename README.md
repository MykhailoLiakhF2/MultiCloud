# 🌐 Zero-Trust Multi-Cloud Control Plane

> **Building a secure, isolated, multi-cloud infrastructure controlled from a single thin client**

![Status](https://img.shields.io/badge/status-building-orange)
![Architecture](https://img.shields.io/badge/architecture-zero--trust-blue)
![Clouds](https://img.shields.io/badge/clouds-multi--cloud-green)

---

## 🎯 The Vision

What if you could manage **Azure, AWS, GCP, and your homelab** from one control node, where each cloud is completely isolated from others, yet you can deploy the same monitoring stack anywhere with a single command?

**This is that system.**

---

## 🏗️ Architecture Overview

### Network Topology

```
                    ┌────────────────────────────────────────┐
                    │         Edge (Central Hub)             │
                    │                                        │
                    │                                        │
                    │    WireGuard Multi-Network Router      │
                    │    Zero-Trust Network Isolation        │
                    └────────────┬───────────────────────────┘
                                 │
            ┏━━━━━━━━━━━━━━━━━━━━┻━━━━━━━━━━━━━━━━━━━━━━━━┓
            ┃                    │                        ┃
    ┌───────▼────────┐  ┌────────▼───────┐      ┌─────────▼────────┐
    │ wg0: Admin Net │  │ wg1: Local K3s │      │ wg3: Azure Cloud │
    │ 10.0.0.0/24    │  │ 10.0.1.0/24    │      │ 10.0.3.0/24      │
    │                │  │                │      │                  │
    │  Full Access   │  │  Homelab       │      │  Production      │
    │  Can reach     │  │  Isolated      │      │  Isolated        │
    │  ALL networks  │  │  No cross-net  │      │  No cross-cloud  │
    └───────┬────────┘  └────────┬───────┘      └─────────┬────────┘
            │                    │                        │
    ┌───────▼────────┐  ┌────────▼───────────┐  ┌─────────▼────────┐
    │ automation-node│  │  │ k3s_master_01   │  │ Azure VMs        │
    │ Control        │  │ k3s_worker_01      │  │ AKS Cluster      │
    │    10.0.0.3    │  │                    │  │                  │
    │ • Terraform    │  │ Local K3s Cluster  │  │ Cloud Workloads  │
    │ • Ansible      │  │ Development        │  │                  │
    │ • kubectl      │  │ Testing            │  │                  │
    └────────────────┘  └────────────────────┘  └──────────────────┘

    Future Networks:
    ┌────────────────┐  ┌────────────────┐  ┌────────────────┐
    │ wg4: AWS       │  │ wg5: GCP       │  │ wg6: ...       │
    │ 10.0.4.0/24    │  │ 10.0.5.0/24    │  │ 10.0.6.0/24    │
    └────────────────┘  └────────────────┘  └────────────────┘
```

### The Magic: Network Isolation Matrix

|         | Admin (wg0) | Local K3s (wg1) | Azure (wg3) | AWS (wg4) | GCP (wg5) |

| **Admin (wg0)**     | ✅ | ✅ | ✅ | ✅ | ✅ |

| **Local K3s (wg1)** | ❌ | ✅ | ❌ | ❌ | ❌ |

| **Azure (wg3)**     | ❌ | ❌ | ✅ | ❌ | ❌ |

| **AWS (wg4)**       | ❌ | ❌ | ❌ | ✅ | ❌ |

| **GCP (wg5)**       | ❌ | ❌ | ❌ | ❌ | ✅ |

**Key Principle:** Only the admin network can reach other networks. Cloud networks are completely isolated from each other.

---

## 🔒 Zero-Trust Design

### Principles

1. **Network Segmentation**
   - Each cloud provider gets its own isolated VPN network
   - No direct communication between clouds
   - No cloud can reach the admin network

2. **Single Point of Control**
   - Only automation-node (10.0.0.3) can manage all networks
   - All management traffic encrypted via WireGuard
   - No public exposure of infrastructure

3. **Least Privilege**
   - Cloud VMs only have outbound internet access
   - No inbound connections except from admin network
   - Explicit allow-lists only

4. **Defense in Depth**
   - VPN encryption layer
   - Firewall rules per network
   - SSH key-based authentication only
   - No passwords anywhere

---

## 🎮 Control Plane: automation-node Automation Node

### Hardware
```
Device:   automation-node D-Class (10 years old!)
CPU:      AMD G-T48E (2c @ 1.4GHz) ⚡ Low power
RAM:      3.4 GB
Storage:  238 GB SSD
Network:  Gigabit Ethernet + WireGuard
OS:       Ubuntu 24.04 LTS
```

### Why a Thin Client?

- ✅ **Always-on** - Low power consumption (~10W)
- ✅ **Secure** - Dedicated control node, not a workstation
- ✅ **Simple** - Just enough power for orchestration
- ✅ **Proven** - Terraform + Ansible don't need heavy CPU

### What automation-node Does

```
┌─────────────────────────────────────────────────────┐
│                  automation-node (10.0.0.3)                    │
│                                                     │
│  Terraform  ──→  Create infrastructure in clouds   │
│  Ansible    ──→  Configure all servers             │
│  kubectl    ──→  Manage K8s clusters (via VPN)     │
│  Git        ──→  Infrastructure as Code            │
│                                                     │
│  One Command = Multi-Cloud Deployment              │
└─────────────────────────────────────────────────────┘
```

---

## 📦 Portable Monitoring Stack

### The Problem
Traditional monitoring is cloud-specific. Prometheus in Azure can't easily monitor AWS. You need different setups for each cloud.

### The Solution
**A single, cloud-agnostic Ansible role** that deploys the complete monitoring stack anywhere:

```bash
# Deploy to local server
ansible-playbook -e "target=local-k3s" deploy-monitoring.yml

# Deploy to Azure VM  
ansible-playbook -e "target=azure-vm-1" deploy-monitoring.yml

# Deploy to AWS EC2
ansible-playbook -e "target=aws-ec2-1" deploy-monitoring.yml

# Same stack, different cloud! 🎯
```

### Stack Components

- **Prometheus** - Metrics collection
- **Grafana** - Dashboards & visualization  
- **Loki** - Log aggregation
- **Promtail** - Log shipping
- **Alertmanager** - Alert routing
- **Node Exporter** - System metrics

**Result:** One monitoring stack, visible from anywhere, monitoring everything.

---

## 🌍 Multi-Cloud Strategy

### Current State

| Cloud | Network | Status | Purpose |
|-------|---------|:------:|---------|
| **Local**  | wg1 (10.0.1.0/24) | ✅ **Production**  | K3s cluster (k3s_master_01 + k3s_worker_01)<br/>Development & testing |
| **Azure**  | wg3 (10.0.3.0/24) | 🚧 **Building**    | Production workloads<br/>Azure DevOps CI/CD<br/>AKS cluster |
| **AWS**    | wg4 (10.0.4.0/24) | 📋 **Building**    | Cost-optimized compute<br/>Specific AWS services |
| **GCP**    | wg5 (10.0.5.0/24) | 📋 **Building**    | ML/AI workloads<br/>BigQuery & data analytics |

### The Power Move

```
Local Development → Azure Staging → AWS Production → GCP Analytics
         ↓               ↓                ↓                ↓
    Same kubectl    Same Ansible    Same Terraform   Same Monitoring
    Same workflow   Same security   Same control     Same visibility
```

**One control plane. Multiple clouds. Zero cross-contamination.**

---

## 🔧 Technology Stack

### Infrastructure

| Layer | Technology | Purpose |
|-------|------------|---------|
| **VPN**     | WireGuard              | Multi-network mesh, isolation |
| **DNS**     | AdGuard Home + Unbound | Filtering + recursive DNS |
| **Routing** | Edge                   | Central hub, policy enforcement |

### Orchestration

| Layer | Technology | Purpose |
|-------|------------|---------|
| **IaC**     | Terraform             | Multi-cloud infrastructure |
| **Config**  | Ansible               | Server configuration |
| **K8s**     | K3s / AKS / EKS / GKE | Container orchestration |
| **Control** | kubectl               | Multi-cluster management |

### Observability

| Layer | Technology | Purpose |
|-------|------------|---------|
| **Metrics** | Prometheus              | Time-series data |
| **Viz**     | Grafana                 | Dashboards |
| **Logs**    | Loki                    | Log aggregation |
| **Agents**  | Promtail, Node Exporter | Data collection |

---

## 🎯 Real-World Use Cases

### Use Case 1: Azure DevOps Pipeline

```
Developer pushes code
    ↓
Azure DevOps triggers pipeline
    ↓
Pipeline runs on Self - hosted agent
    ↓
Terraform creates Azure VM (via wg3)
    ↓
Ansible configures VM (from automation-node)
    ↓
Monitoring auto-deploys
    ↓
kubectl deploys app to AKS
    ↓
Grafana shows metrics immediately
```

**All controlled from automation-node. All isolated via WireGuard.**

### Use Case : Multi-Region Deployment

```
Same Terraform module → Different regions:
  • Azure East US (wg3)
  • AWS eu-west-1 (wg4)  
  • GCP asia-east1 (wg5)

Same Ansible role → Different clouds:
  • All get same monitoring
  • All get same security config
  • All get same app deployment

kubectl → Manages all K8s clusters from automation-node
```

---

## 💡 Why This Architecture?

### Traditional Approach (❌)

```
Azure Portal → Manage Azure
AWS Console → Manage AWS  
GCP Console → Manage GCP
Separate monitoring for each
Different tools, different workflows
Bastion hosts, jump boxes, complexity
```

### This Approach (✅)

```
automation-node → Manage Everything
One set of tools (Terraform, Ansible, kubectl)
One monitoring stack (deployed everywhere)
Complete cloud isolation (zero-trust)
Simple, encrypted VPN access
No public exposure
Low-cost control node (10W power!)
```

### Benefits

| Aspect | Traditional | This System |
|--------|-------------|-------------|
| **Security** | Bastion per cloud | Zero-trust VPN mesh |
| **Monitoring** | Cloud-specific | Portable stack |
| **Cost** | High (multiple mgmt VMs) | Low (one thin client) |
| **Complexity** | High (per-cloud tools) | Low (unified tooling) |
| **Control** | Distributed | Centralized |
| **Learning** | Cloud-specific | Transferable skills |

---

## 🚀 Current Status

### ✅ Completed

- [x] Edge central hub (WireGuard)
- [x] Admin network (wg0) with automation-node control node
- [x] Local K3s cluster (wg1) - k3s_master_01 + k3s_worker_01
- [x] Portable monitoring stack (Prometheus + Grafana + Loki)
- [x] AdGuard Home + Unbound DNS
- [x] automation-node automation node setup (Docker, Ansible)

### 🚧 In Progress

- [ ] Terraform modules for Azure
- [ ] Azure network (wg3) setup
- [ ] Azure DevOps pipeline integration
- [ ] Azure VM deployment with monitoring
- [ ] AKS cluster with kubectl access

### 📋 Roadmap

- [ ] AWS network (wg4) + EC2 deployment
- [ ] GCP network (wg5) + GKE cluster
- [ ] Multi-cluster service mesh
- [ ] Centralized GitOps
- [ ] Cost analysis dashboard
- [ ] Disaster recovery automation

---

## 📊 Infrastructure Inventory

### Physical Hardware

| Device | Role | Network | Status |
|--------|------|---------|:------:|
| **Edge** | VPN Hub + DNS | All networks | ✅ |
| **automation-node D-Class** | Control Node | wg0 (10.0.0.3) | ✅ |
| **k3s_master_01** | K3s Master | wg1 (10.0.1.3) | ✅ |
| **k3s_worker_01** | K3s Worker | wg1 (10.0.1.5) | ✅ |
| **Slim3** | Admin Terminal | wg0 (10.0.0.7) | ✅ |

### Cloud Resources (Planned)

| Cloud | Resource | Network | Purpose |
|-------|----------|---------|---------|
| **Azure** | VMs    | wg3 (10.0.3.x) | CI/CD, production |
| **Azure** | AKS    | wg3            | Container orchestration |
| **AWS**   | EC2    | wg4 (10.0.4.x) | Cost-optimized compute |
| **AWS**   | EKS    | wg4            | AWS-native K8s |
| **GCP**   | Compute| wg5 (10.0.5.x) | ML workloads |
| **GCP**   | GKE    | wg5            | GCP-native K8s |

---

## 🎓 What Makes This Special

### 1. True Zero-Trust
Not just a buzzword. Clouds literally cannot communicate with each other or the admin network.

### 2. Cost-Effective
A  thin client manages enterprise-grade multi-cloud infrastructure. Power consumption: ~10W.

### 3. Portable Everything
Same monitoring stack, same Ansible roles, same Terraform modules - work across all clouds.

### 4. Learning Platform
Real multi-cloud experience without enterprise budget. Perfect for learning:
- Multi-cloud architecture
- Zero-trust networking  
- Infrastructure as Code
- Kubernetes multi-cluster
- Cost optimization

### 5. Production-Ready
Despite using old hardware for control, this is a legitimate production-grade architecture used by enterprises.

---

## 🌟 The Vision

> "What if you could manage Azure, AWS, and GCP the same way you manage your homelab - with the same tools, same security model, and same monitoring stack - all from a single, low-power control node?"

**This project answers that question.**

---

## 🤝 Status

This is an **active learning project** - building in public, documenting everything.

**Follow along** to see:
- How to build zero-trust multi-cloud
- How to manage it from a single node
- How to deploy anywhere with one command
- How to do it on a budget

---

## 📜 License

MIT License - Learn from it, use it, improve it.

---

**Built with ❤️ and lots of VPN tunnels**

*Turning old thin client into a multi-cloud control plane* 🚀
