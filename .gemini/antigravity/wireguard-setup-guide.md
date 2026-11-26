# WireGuard & Netmaker Multi-Tier Gateway Architecture & Ext-Client Setup Guide

This document describes the unified WireGuard mesh, gateway routing, and external client setup for accessing CloudStack private tiers (DevOps, DEV, QA, UAT) through **simw06** as the entry point and **simai-blr-101 / simai-blr-102** as multi-NIC internal gateways.

---

## 1. High-Level Architecture Diagram

```
                 Laptop / External User (10.50.2.254)
                                 │
                     WireGuard Tunnel (UDP 8443)
                                 │
                                 ▼
                    Entry Point / Netmaker Server
                    simw06 (vpn-dev.alpha.simadvisory.com)
                            [10.50.2.1]
                                 │
            ┌────────────────────┴────────────────────┐
            ▼                                         ▼
  Multi-NIC Primary Gateway               Multi-NIC Secondary Gateway
        simai-blr-101                           simai-blr-102
       (10.50.2.2 / 100)                       (10.50.2.3 / 200)
            │                                         │
            ├───────────────┬───────────────┬─────────┴─────┐
            ▼               ▼               ▼               ▼
      DevOps Tier        DEV Tier        QA Tier         UAT Tier
     10.10.2.0/24     10.10.10.0/24   10.10.20.0/24   10.10.30.0/24
      cloudserver       K8s Cluster      Workload        Workload
     (10.10.2.180)     (10.10.10.126)   (Private)       (Private)
```

---

## 2. Gateways & Ingress Promotion

Both `simai-blr-101` and `simai-blr-102` are active nodes on all 5 Netmaker networks and are promoted to **Gateways**:

| Network | Subnet CIDR | simai-blr-101 IP & Role | simai-blr-102 IP & Role |
| :--- | :--- | :--- | :--- |
| **`sim-devops-vpn`** | `10.50.2.0/24` | `10.50.2.2` (Gateway) | `10.50.2.3` (Gateway) |
| **`sim-dev-vpn`** | `10.50.10.0/24`| `10.50.10.2` (Gateway) | `10.50.10.3` (Gateway) |
| **`sim-qa-vpn`** | `10.50.20.0/24`| `10.50.20.2` (Gateway) | `10.50.20.3` (Gateway) |
| **`sim-uat-vpn`** | `10.50.30.0/24`| `10.50.30.3` (Gateway) | `10.50.30.2` (Gateway) |
| **`sim-dnv-vpn`** | `10.50.40.0/24`| `10.50.40.2` (Gateway) | `10.50.40.3` (Gateway) |

Both gateways have automated `iptables` NAT masquerade enabled across all 4 CloudStack tier NICs (`ens3`, `ens8`, `ens9`, `ens10`).

---

## 3. External Client Configuration (Laptops)

External users connect through the central entry point on **simw06** (`106.51.91.59:8443`).

### Client Profile: `ravitheja-devops.conf`

Save this file as `wg0.conf` or import into the WireGuard desktop app:

```ini
[Interface]
Address = 10.50.2.254/32
PrivateKey = <CLIENT_PRIVATE_KEY>
DNS = 10.50.2.1
MTU = 1420

[Peer]
PublicKey = URZbycU0EmbB9w5orzuI3LVBo43HPmpvyroJ+dDIYAs=
Endpoint = 106.51.91.59:8443
AllowedIPs = 10.50.2.0/24, 10.10.2.0/24, 10.10.10.0/24, 10.10.20.0/24, 10.10.30.0/24
PersistentKeepalive = 20
```

> **AllowedIPs Routing:**
> - `10.50.2.0/24`: Reaches Netmaker mesh & gateways.
> - `10.10.2.0/24`: Reaches CloudStack DevOps tier (e.g. `cloudserver` `10.10.2.180`).
> - `10.10.10.0/24`: Reaches CloudStack DEV tier (e.g. Kubernetes API `10.10.10.126:6443`).
> - `10.10.20.0/24`: Reaches CloudStack QA tier.
> - `10.10.30.0/24`: Reaches CloudStack UAT tier.

---

## 4. Verification & Testing

Once connected to WireGuard, test from your laptop terminal:

### A. DevOps Tier Access
```bash
# Ping cloudserver
ping -c 2 10.10.2.180

# SSH to cloudserver
ssh simai@10.10.2.180
```

### B. DEV Tier & Kubernetes Access
```bash
# Ping Kubernetes Control Plane
ping -c 2 10.10.10.126

# Query Kubernetes Version API without port forwarding
curl -k https://10.10.10.126:6443/version

# Direct kubectl execution
kubectl --server=https://10.10.10.126:6443 get nodes
```

### C. Gateways Ping
```bash
ping -c 2 10.50.2.2   # simai-blr-101
ping -c 2 10.50.2.3   # simai-blr-102
```
