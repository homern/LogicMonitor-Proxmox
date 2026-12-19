# Proxmox VE Monitoring for LogicMonitor

Open-source LogicMonitor modules (Groovy, JSON v3 export format) for comprehensive monitoring of **Proxmox VE** (single nodes & clusters).

## Features

- **Auto-Discovery & Properties (`Proxmox_VE_Properties`)**: Automatically detects Proxmox VE version, cluster mode (`cluster` / `standalone`), node name, and Ceph availability.
- **Cluster & HA (`Proxmox_VE_Cluster_Status`)**: Quorum state, online/offline nodes, HA manager status, HA resource errors.
- **Node Health (`Proxmox_VE_Node_Status`)**: CPU usage, IOwait, Load Average, RAM, Swap, RootFS, KSM, Uptime, Subscription status.
- **QEMU/KVM VMs (`Proxmox_VE_QEMU_VMs`)**: Multi-instance per VM with status, CPU, RAM, Disk I/O, Network I/O, Uptime, **Snapshot count & oldest snapshot age (days)**, and QEMU Guest Agent status.
- **LXC Containers (`Proxmox_VE_LXC_Containers`)**: Multi-instance per container with status, CPU, RAM, Swap, Disk usage, Disk I/O, Network I/O, Uptime, and **Snapshot count & oldest snapshot age (days)**.
- **Storage Pools (`Proxmox_VE_Storage`)**: Multi-instance per storage pool with active/enabled status and capacity/utilization %.
- **ZFS Pools (`Proxmox_VE_ZFS_Pools`)**: Multi-instance per ZFS pool with health state (`ONLINE`/`DEGRADED`/`FAULTED`), capacity %, fragmentation %, and dedup ratio.
- **Certificates & API Tokens (`Proxmox_VE_Certificates_And_Tokens`)**: Monitors SSL certificate expiration (`notafter`) and Proxmox API Token expiration (`expire`) with days-remaining alerts.
- **Tasks & Backups (`Proxmox_VE_Tasks_And_Backups`)**: Tracks failed tasks and `vzdump` backup jobs in the last 24h, plus hours since the last successful backup.

---

## Quick Start

### 1. Create a Read-Only API Token in Proxmox VE

In the Proxmox VE Web UI (or CLI):
1. Go to **Datacenter → Permissions → Users** and create a user (e.g., `logicmonitor@pve`).
2. Go to **Datacenter → Permissions → Add → User Permission**:
   - Path: `/`
   - User: `logicmonitor@pve`
   - Role: `PVEAuditor` (read-only)
   - Propagate: `Yes`
3. Go to **Datacenter → Permissions → API Tokens → Add**:
   - User: `logicmonitor@pve`
   - Token ID: `monitoring`
   - **Privilege Separation**: Uncheck (or assign `PVEAuditor` to the token as well).
   - Save the **Token ID** (`logicmonitor@pve!monitoring`) and **Secret** (UUID).

> **Note on API Token Expiration Monitoring:**  
> Standard `PVEAuditor` can read node certificates (`/nodes/{node}/certificates/info`), but reading `/access/users` to inspect all API token expiration dates may require `Sys.Audit` / `User.Modify` or `Administrator` depending on your PVE version. If the token lacks permission for `/access/users`, the module gracefully skips token expiry and still monitors all SSL certificates.

### 2. Import Modules into LogicMonitor

1. Download all `.json` files from the [`modules/`](modules/) directory.
2. In LogicMonitor, go to **Modules → My Module Toolbox → Add → Import**.
3. Import `Proxmox_VE_Properties.json` first, then the DataSource `.json` files you need.

### 3. Configure Device Properties in LogicMonitor

Add your Proxmox node (or Cluster VIP/hostname) as a device in LogicMonitor and set the following **Properties** (at the device or group level):

| Property Name | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `proxmox.api.token.id` | **Yes** | — | Full token ID, e.g. `logicmonitor@pve!monitoring` |
| `proxmox.api.token.pass` | **Yes** | — | Token secret UUID (masked in LM because of `.pass` suffix). `proxmox.api.token.secret` is also supported. |
| `proxmox.port` | No | `8006` | Proxmox API/Web UI port |
| `proxmox.ssl.ignore` | No | `true` | Set to `false` to enforce strict TLS certificate verification against the Collector truststore |
| `proxmox.node` | No | *auto* | Override the PVE node name if auto-matching via hostname/IP does not match |
| `proxmox.api.timeout` | No | `15000` | HTTP connect & read timeout in milliseconds |

---

## Default Alert Thresholds (Best Practices)

| Module | Datapoint | Warning | Critical |
| :--- | :--- | :--- | :--- |
| **Cluster** | `quorate` | — | `!= 1` |
| **Cluster** | `nodesOffline` | `>= 1` | `>= 2` |
| **Cluster** | `haResourcesError` | — | `>= 1` |
| **Node** | `cpuUsagePercent` | `>= 85` | `>= 95` |
| **Node** | `cpuWaitPercent` | `>= 20` | `>= 40` |
| **Node** | `memUsagePercent` | `>= 85` | `>= 95` |
| **Node** | `swapUsagePercent` | `>= 50` | `>= 80` |
| **Node** | `rootfsUsagePercent` | `>= 80` | `>= 90` |
| **QEMU / LXC** | `cpuUsagePercent` | `>= 85` | `>= 95` |
| **QEMU / LXC** | `memUsagePercent` | `>= 90` | `>= 97` |
| **QEMU / LXC** | `snapshotCount` | `>= 5` | `>= 10` |
| **QEMU / LXC** | `oldestSnapshotAgeDays` | `>= 7` | `>= 30` |
| **Storage** | `active` | — | `!= 1` |
| **Storage** | `usagePercent` | `>= 80` | `>= 90` |
| **ZFS** | `healthCode` | `== 2` (DEGRADED) | `>= 3` (FAULTED/OFFLINE) |
| **ZFS** | `usagePercent` | `>= 80` | `>= 90` |
| **ZFS** | `fragPercent` | `>= 50` | `>= 75` |
| **Certs & Tokens** | `daysUntilExpiry` | `<= 30` | `<= 14` |
| **Certs & Tokens** | `isExpired` | — | `== 1` |
| **Tasks & Backups** | `tasksFailedLast24h` | `>= 1` | `>= 3` |
| **Tasks & Backups** | `backupTasksFailedLast24h` | — | `>= 1` |
| **Tasks & Backups** | `lastBackupAgeHours` | `>= 26` | `>= 50` |

---

## Development / Rebuilding Modules

All Groovy source scripts live in [`src/`](src/). To regenerate the LogicMonitor JSON files in [`modules/`](modules/):

```bash
python build_modules.py
```
