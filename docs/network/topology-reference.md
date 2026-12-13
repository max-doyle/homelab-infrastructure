# Network Topology Reference (`nerv.geofront`)

*Canonical Layer-1 Physical and Layer-2/Layer-3 Logical Architecture — Reconciled post-RFC-001 (Single-NAT Cutover) and Storage Fabric Expansion.*

---

## 1. Physical Layer Topology (Layer-1 Fabric)

```text
                     +---------------------------------------+
                     |           ISP Modem / ONT             |
                     |       (Direct Public WAN Handoff)     |
                     +-------------------+-------------------+
                                         |
                                         | Cat6 Patch (Public DHCP)
                                         v
                     +---------------------------------------+
                     |  Netgate SG-3100 Gateway [HASEGAWA]   |
                     |  WAN: Port 0 (mvneta0)                |
                     |  LAN 1: Port 1 (Marvell Switch Port 1)|
                     |  CPU Bus: Port 5 (mvneta1 2.5Gbps KX) |
                     +-------------------+-------------------+
                                         |
                                         | RJ-45 Trunk Uplink
                                         | (802.1Q Multiplexed: 10,20,30,40,50,66)
                                         v
+---------------------------------------------------------------------------------+
|                UniFi US-8-150W Switch [MAGI-SYSTEM] (8/8 Ports Active)          |
+----+--------+--------+--------+--------+--------+--------+----------------------+
| P1 |   P2   |   P3   |   P4   |   P5   |   P6   |   P7   |          P8          |
+----+--------+--------+--------+--------+--------+--------+----------------------+
  |      |        |        |        |        |        |               |
  |      |        |        |        |        |        |               +-- QNAP TS-231P [TentacleShop]
  |      |        |        |        |        |        |                   LAN 1 (Auxiliary NAS)
  |      |        |        |        |        |        |
  |      |        |        |        |        |        +-- Synology DS1815+ [GOGUL]
  |      |        |        |        |        |            LAN 1 (Primary Array / iSCSI)
  |      |        |        |        |        |
  |      |        |        |        |        +-- Daily Driver Workstation
  |      |        |        |        |            [Hulle-Granz-Cathedral / HGC]
  |      |        |        |        |
  |      |        |        |        +-- HP MicroServer Gen8 [unit-02]
  |      |        |        |            LAN 1 (Proxmox Backup Server OS)
  |      |        |        |
  |      |        |        +-- HP MicroServer Gen8 [unit-02-ilo]
  |      |        |            Dedicated iLO 4 Port (OOB BMC)
  |      |        |
  |      |        +-- Ubiquiti AmpliFi HD [L2 Bridge / AP Mode]
  |      |            WAN Port -> Wireless SSID + 4x Rear GUEST Switch Ports
  |      |
  |      +-- Proxmox VE Compute Host [unit-01]
  |          ASRock Z97 Extreme6 -> Physical NIC 1 (nic1 / vmbr0)
  |
  +-- Uplink Trunk from HASEGAWA (LAN 1 / Marvell Port 1)
```
### Physical Switchport Allocation Matrix (`MAGI-SYSTEM`)

| Switch Port | Connected Device | Cable / Media | Link Speed | PoE State | STP Link Role | VLAN Profile (Native / Tagged) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Port 1** | **HASEGAWA** (Netgate SG-3100 LAN 1) | Cat6 RJ-45 | 1000 Mbps Full | **Off** | **Infrastructure** | Native: `Default (1)` / Tagged: `Allow All` (`10, 20, 30, 40, 50, 66`) |
| **Port 2** | **unit-01** (Proxmox VE `nic1` -> `vmbr0`) | Cat6 RJ-45 | 1000 Mbps Full | **Off** | **Edge** | Native: `MGMT (10)` / Tagged: `Allow All` (`50, 66` etc.) |
| **Port 3** | **AmpliFi HD** (WAN Port — L2 Bridge/AP) | Cat6 RJ-45 | 1000 Mbps Full | **Off** | **Edge** | Native: `GUEST (40)` / Tagged: `Block All` |
| **Port 4** | **unit-02-ilo** (HP Gen8 Dedicated iLO 4) | Cat5e/6 RJ-45 | 100 Mbps Full | **Off** | **Edge** | Native: `MGMT (10)` / Tagged: `Block All` |
| **Port 5** | **unit-02** (HP Gen8 LAN 1 — PBS OS) | Cat6 RJ-45 | 1000 Mbps Full | **Off** | **Edge** | Native: `MGMT (10)` / Tagged: `Block All` |
| **Port 6** | **Hulle-Granz-Cathedral** (HGC) | Cat6 RJ-45 | 1000 Mbps Full | **Off** | **Edge** | Native: `TRUSTED (20)` / Tagged: `Block All` |
| **Port 7** | **GOGUL** (Synology DS1815+ LAN 1) | Cat6 RJ-45 | 1000 Mbps Full | **Off** | **Edge** | Native: `MEDIA_STORAGE (30)` / Tagged: `Block All` |
| **Port 8** | **TentacleShop** (QNAP TS-231P LAN 1) | Cat6 RJ-45 | 1000 Mbps Full | **Off** | **Edge** | Native: `MEDIA_STORAGE (30)` / Tagged: `Block All` |

## 2. Logical Topology Layer-2 & Layer-3 Architecture)
```text
  [WAN: Direct ISP Public IPv4 (Single-NAT)]
                                                 |
                                                 v
                              +-------------------------------------+
                              |         Netgate SG-3100             |
                              |           [HASEGAWA]                |
                              |    Stateful Zero-Trust Firewall     |
                              +------------------+------------------+
                                                 |
                                                 | mvneta1 (802.1Q Trunk: 10, 20, 30, 40, 50, 66)
                                                 | Marvell Switch Table: 1t, 5t
                                                 v
                              +-------------------------------------+
                              |        UniFi US-8-150W Switch       |
                              |            [MAGI-SYSTEM]            |
                              |      Layer-2 802.1Q Switching       |
                              +--+-------+--------+--------+-----+--+
                                 |       |        |        |     |
           +---------------------+       |        |        |     +--------------------+
           |                             |        |        |                          |
           v                             v        v        v                          v
+-------------------------+         +---------+ +----+ +---------+         +-----------------------+
|  VLAN 10: MGMT          |         | VLAN 20 | |VLAN| | VLAN 40 |         |  VLAN 30: STORAGE     |
|  10.0.10.0/24           |         | TRUSTED | | 66 | |  GUEST  |         |  10.0.30.0/24         |
+-------------------------+         |10.0.20.0| |LAB | |10.0.40.0|         +-----------------------+
| • HASEGAWA  : 10.0.10.1 |         |   /24   | | /24| |   /24   |         | • HASEGAWA : 10.0.30.1|
| • MAGI-SYS  : 10.0.10.2 |         +----+----+ +--+-+ +----+----+         | • GOGUL    : 10.0.30.2|
| • unit-01   : 10.0.10.10|              |         |        |              | • Tentacle : 10.0.30.3|
| • iLO 4     : 10.0.10.11|              |         |        v              +-----------------------+
| • unit-02   : 10.0.10.12|              |         |   +-----------------------+      ^
| • CT 100    : 10.0.10.24|              |         |   | AmpliFi HD (L2 Bridge)|      |
+-------------------------+              |         |   | • Mgmt IP: 10.0.40.100|      | iSCSI
           ^                             |         |   | • Wi-Fi + 4x LAN Ports|      | (TCP 3260)
           |                             v         |   | • Stakeholder Exempt  |      |
           |                      +-------------+  |   +-----------------------+      |
           |                      | Workstation |  |                                  |
           |                      |    [HGC]    |  |                                  |
           |                      | 10.0.20.10  |  |                                  |
           |                      +------+------+  |                                  |
           |                             |         |                                  |
           |                             | HTTPS   |                                  |
           |                             | (:443)  |                                  |
           |                             v         v                                  |
           |            +----------------------------------------------------+        |
           |            |              unit-01 Hypervisor Compute            |        |
           |            |      Linux VLAN-Aware Bridge (vmbr0: VIDs 2-4094)  +--------+
           |            |                                                    |
           +------------+  • vmbr0.10 -> Hypervisor Host OS (10.0.10.10)     |
             TLS Proxy  |  • CT 100   -> UniFi Controller   (10.0.10.24 / V10)|
             Backend    |  • CT 101   -> Pi-hole + Unbound  (10.0.50.10 / V50)|
             Hairpin    |  • CT 102   -> Nginx Proxy Mgr    (10.0.50.11 / V50)|
                        |  • CT 103   -> JDownloader 2      (VLAN 50)         |
                        |  • [Future] -> Kali Sandbox Node  (VLAN 66)         |
                        +----------------------------------------------------+
```
### Logical Zoning & Access Control Matrix

| VLAN ID | Subnet CIDR | Zone Name | Gateway IP | Default Ingress Policy | Egress Rules & Policy Enforcement |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **10** | `10.0.10.0/24` | **MGMT** | `10.0.10.1` | **Deny All** | Isolated control plane. Accessible via `CT 102` reverse proxy (`10.0.50.11` -> `NPM_Backend_Hosts`) and emergency `Admin_Ports` pinhole from `10.0.20.10`. |
| **20** | `10.0.20.0/24` | **TRUSTED** | `10.0.20.1` | **Stateful Inspection** | Unrestricted WAN egress (`! RFC1918_Nets`). DNS (`UDP/TCP 53`) to `10.0.50.10`; unified TLS admin ingress (`TCP 443`) to `10.0.50.11`. |
| **30** | `10.0.30.0/24` | **MEDIA_STORAGE** | `10.0.30.1` | **Deny All** | Isolated storage fabric (`GOGUL` `.2`, `TentacleShop` `.3`). Intra-VLAN L2 switching at line rate; cross-VLAN access restricted to `unit-01` iSCSI (`TCP 3260`) and `CT 102` proxy (`443`/`5001`). |
| **40** | `10.0.40.0/24` | **GUEST** | `10.0.40.1` | **Quarantined** | Hosts bridged `AmpliFi HD` Wi-Fi + 4 rear LAN ports. DNS (`53`) permitted to `10.0.50.10` (Chief Stakeholder static IP `10.0.40.20` exempted via `Unfiltered_Marketing` group); strict `! RFC1918_Nets` block on all internal subnets. |
| **50** | `10.0.50.0/24` | **SERVICES** | `10.0.50.1` | **Controlled** | Hosts `CT 101` DNS (`.10`), `CT 102` NPM Reverse Proxy (`.11`), `CT 103` ingestion (`.13`), `CT 104` Jellyfin media server (`.14`), and `CT 108` *Necesse* server (`.18`). Direct WAN ingress blocked except explicit NAT port forward (`UDP 14159` $\to$ `10.0.50.18`); outbound stateful pinholes only. |
| **66** | `10.0.66.0/24` | **DMZ_LAB** | `10.0.66.1` | **Hostile Sandbox** | Isolated lab/pentest zone. Zero lateral traversal permitted into internal RFC 1918 networks. |

### Active LXC Workload Allocation (`unit-01`)

| CT ID | Hostname | VLAN / IPv4 | Storage Tier | Role & Ingress / Storage Plumbing |
| :--- | :--- | :--- | :--- | :--- |
| **CT 100** | `magi-system` | `VLAN 10` (`10.0.10.24`) | `local-lvm` (8 GB) | UniFi Network Application (`8443` via `CT 102` proxy + device inform `8080`) |
| **CT 101** | `nerv-dns-core` | `VLAN 50` (`10.0.50.10`) | `containertruck` (4 GB) | Pi-hole v6 + Unbound DNSSEC recursive resolver (`UDP/TCP 53`) |
| **CT 102** | `nerv-proxy-core` | `VLAN 50` (`10.0.50.11`) | `containertruck` (6 GB) | Nginx Proxy Manager + Internal Root CA wildcard TLS ingress (`TCP 443`) |
| **CT 103** | `nerv-ingest-core` | `VLAN 50` (`10.0.50.13`) | `containertruck` (8 GB) | Headless JDownloader 2; `/downloads` bind-mounted from `GOGUL` NFSv4 |
| **CT 104** | `tokyo3-jellyfin` | `VLAN 50` (`10.0.50.14`) | `containertruck` (20 GB) | Jellyfin Media Server (`8096` via `CT 102`); `/media` read-only NFSv4 + `/dev/dri/renderD128` VAAPI |
| **CT 108** | `cooperative-necesse` | `VLAN 50` (`10.0.50.18`) | `containertruck` (16 GB) | *Necesse* Dedicated Server (`UDP 14159` NAT + DuckDNS dynamic DNS) |