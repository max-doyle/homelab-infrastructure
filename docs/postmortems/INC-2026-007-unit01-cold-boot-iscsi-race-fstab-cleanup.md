# Incident Post-Mortem: Unscheduled Hypervisor Power-Cycle, Cold-Boot iSCSI Race & Stale Storage Portal Lockout

| Metadata Field | Value |
| :--- | :--- |
| **Incident ID** | `INC-2026-007` |
| **Target / Impacted System** | Proxmox VE (`unit-01`), Synology NAS (`GOGUL`), `CT 101` (`nerv-dns-core`), `CT 103` (`nerv-ingest-core`), Admin Workstation (`HGC`) |
| **Severity Level** | P2 (Degraded / External Name Resolution Outage & Container Startup Failure) |
| **Date & Time (UTC/Local)** | 2026-12-12 09:00 EST / 14:00 UTC |
| **Resolution Status** | Resolved / Boot Sequencing & Storage Hygiene Hardened |
| **Author / Lead Operator** | Doyle / Lead Infrastructure Operator |

---

## 1. Executive Summary
An accidental hardware power-button shutdown and cold reboot of hypervisor `unit-01` triggered a storage-boot race condition in which Proxmox attempted to auto-start LXC guests before `open-iscsi` negotiated its TCP session (`10.0.30.2:3260`) with `GOGUL` and activated `containertruck-vg`. Consequently, only local-storage and early-racing containers (`CT 100`, `104`, `108`, `109`, `110`) started cleanly, while `CT 101` (`nerv-dns-core`) suffered an `unbound.service` failure caused by duplicate root trust anchors in `/var/lib/unbound/root.key`, severing external DNS resolution for both wired (`TRUSTED`) and wireless (`GUEST`) clients. Additionally, `CT 103` (`nerv-ingest-core`) failed pre-start hooks due to a cached, unroutable IPv6 link-local iSCSI portal (`fe80::...`) and stale duplicate NFS entries in `/etc/fstab`. Operators resolved all storage/DNS faults and implemented a Proxmox start-at-boot delay alongside tiered `onboot` dependency ordering.

---

## 2. Telemetry & Observable Symptoms
* **Data Plane / Workloads**:
  * Workstation `HGC` (`10.0.20.10`) initially lost reachability to gateway `HASEGAWA` (`10.0.10.1`) due to a VPN client auto-starting on boot with full tunnel DNS/route capture.
  * Once VPN tunnel routing was cleared, external web resolution and Wi-Fi internet connectivity remained offline because `CT 101` (`10.0.50.10`) failed recursive DNS queries (`unbound.service` exited with status code 1).
* **Control / Management Plane**:
  * `pct list` on `unit-01` showed only `CT 100`, `104`, `108`, `109`, and `110` running post-reboot; `CT 101`, `CT 102`, and `CT 103` remained stopped until manually started.
  * `pct start 103` aborted with `TASK ERROR: startup for container '103' failed` (`lxc.hook.pre-start` exit status 2).
* **Storage & Block Telemetry (`unit-01`)**:
  * `iscsiadm` hook output during `CT 103` startup:
    ```text
    iscsiadm: default: 1 session requested, but 1 already present.
    iscsiadm: Could not login to [iface: default, target: iqn.2000-01.com.synology:GOGUL.default-target.32753ed0cc1, portal: fe80::211:32ff:fe57:406d,3260].
    iscsiadm: initiator reported error (8 - connection timed out)
    command '/usr/bin/iscsiadm --mode node --targetname ... --login' failed: exit code 15
    ```
  * `mount -a` output three `mount.nfs4: ... No such file or directory` errors caused by legacy lowercase `/volume1/downloads` and `/volume1/media` duplicate entries in `/etc/fstab`.

---

## 3. Incident Timeline
| Timestamp (EST) | Event / Action Taken | Observed Response / State |
| :--- | :--- | :--- |
| **T0** | Operator inadvertently pressed physical power button on `unit-01` instead of workstation `HGC`, triggering an ACPI shutdown and cold reboot. | `unit-01` rebooted; Proxmox launched `onboot` guests before `containertruck-vg` finished attaching. |
| **T+10m** | Triage began from `HGC` and local crash-cart console on `unit-01`. | Confirmed `vmbr0.10` (`10.0.10.10/24`) and ARP to `10.0.10.1` were healthy; identified auto-started VPN client on `HGC` blocking LAN access. |
| **T+20m** | Disabled workstation VPN auto-start; audited LXC fleet on `unit-01` (`pct list`). | Only `CT 100`, `104`, `108`, `109`, `110` were running; `CT 101` (`unbound`) was failed; external DNS and Wi-Fi internet were down. |
| **T+30m** | Executed `root.key` purge and `unbound-anchor` re-seed inside `CT 101` (`nerv-dns-core`). | `unbound.service` restarted cleanly; external DNS resolution restored for `HGC` and Wi-Fi clients. |
| **T+45m** | Attempted to start `CT 103` (`nerv-ingest-core`); inspected `iscsiadm` error and `/etc/fstab`. | Identified stale IPv6 link-local iSCSI portal (`exit code 15`) and triplicate/invalid NFS entries in `/etc/fstab`. |
| **T+55m** | Purged cached IPv6 portal from `open-iscsi`, deduplicated `/etc/fstab`, and started `CT 103`. | `CT 103` booted cleanly in read-write mode; `mount -a` exited with zero errors. |
| **T+65m** | Configured Proxmox start-at-boot delay and tiered `onboot` startup ordering (`order=1` through `order=5`). | Cold-boot dependency sequencing hardened across the entire container fleet. |

---

## 4. Root Cause Analysis (RCA)
* **Trigger**: Unplanned ACPI power-button shutdown and cold reboot of `unit-01`, compounded by workstation VPN auto-launch on `HGC`.
* **Failure Mechanism**:
  1. **iSCSI Cold-Boot Race Condition**: Without a Proxmox node start-at-boot delay, `pve-guests.service` attempted to start containers immediately upon boot before `open-iscsi` completed TCP session establishment (`10.0.30.2:3260`) and LVM volume group activation (`containertruck-vg`).
  2. **Unbound Duplicate Trust Anchor**: When `CT 101` restarted following the storage race, duplicate trust anchor entries in `/var/lib/unbound/root.key` caused `unbound-checkconf` / DNSSEC validation to fail on startup.
  3. **Cached Link-Local IPv6 Portal**: `open-iscsi` retained a previously discovered IPv6 link-local portal (`fe80::.../3260`) for `GOGUL`. Because `fe80::/10` is non-routable across the `VLAN 10` $\to$ `VLAN 30` boundary, Proxmox storage pre-start login hooks timed out with exit code 15.
  4. **Stale `/etc/fstab` Entries**: Iterative NFS setup edits had left redundant and obsolete mount lines (`:/volume1/downloads`, lowercase `:/volume1/media`) alongside the active `/volume1/staging` and `/volume1/Media` mounts.
* **Detection Gap**: All `onboot=1` containers shared default `order=any` startup priority with zero boot delay, and `open-iscsi` node records had not been audited for link-local IPv6 portals after initial target discovery.

---

## 5. Remediation & Recovery Steps
1. **DNS Recursor Recovery (`CT 101`)**:
   ```bash
   rm -f /var/lib/unbound/root.key /var/lib/unbound/var/lib/unbound/root.key
   unbound-anchor -a "/var/lib/unbound/root.key" -v
   chown -R unbound:unbound /var/lib/unbound/ && chmod 644 /var/lib/unbound/root.key
   unbound-checkconf && systemctl daemon-reload && systemctl reset-failed unbound.service && systemctl restart unbound
2. ** `/etc/fstab` Deduplication & Dead IPv6 Portal Removal (`unit-01`):**
   ```bash
   cp /etc/fstab /etc/fstab.bak.$(date +%F)
   sed -i '/^10\.0\.30\.2:/d' /etc/fstab
   cat << 'EOF' >> /etc/fstab
   10.0.30.2:/volume1/staging /mnt/gogul-downloads nfs4 defaults,_netdev 0 0
   10.0.30.2:/volume1/Media /mnt/gogul-media nfs4 defaults,_netdev 0 0
   EOF
   systemctl daemon-reload && mount -a

   iscsiadm -m node -p '[fe80::211:32ff:fe57:406d]:3260' -o delete
   pct start 103
   ```
3. ** Tiered `onboot` Startup Ordering (`unit-01`)
   ```bash
   pct set 100 -onboot 1 -startup order=1,up=10
   pct set 101 -onboot 1 -startup order=2,up=15
   pct set 102 -onboot 1 -startup order=3,up=15
   pct set 104 -onboot 1 -startup order=4,up=10
   pct set 107 -onboot 1 -startup order=4,up=10
   pct set 110 -onboot 1 -startup order=4,up=15
   pct set 109 -onboot 1 -startup order=5,up=10
   pct set 108 -onboot 1 -startup order=5,up=10
   pct set 103 -onboot 1 -startup order=5,up=10
   ```

---

## 6. Preventative & Architectural Action Items
 - [x] Short-Term (Boot Sequencing): Configured a Proxmox start-at-boot delay (Datacenter -> Options) and enforced 5-tier onboot dependency ordering (UniFi -> DNS -> Proxy -> Media/HUD/VPN -> *arr/Game/Ingest).

 - [x] Short-Term (Storage & Mount Hygiene): Purged the unroutable IPv6 link-local portal from open-iscsi and deduplicated /etc/fstab on unit-01.

 - [x] Short-Term (Workstation Access): Disabled Proton VPN auto-start on boot and enabled LAN connection passthrough on HGC.

 - [x] Medium-Term (Documentation / Git): Commit INC-2026-007 to homelab-infrastructure/docs/postmortems/ and push to origin/main.

 = [ ] Long-Term (Hardware Safeguard): Configure physical power-button behavior (HandlePowerKey=ignore in /etc/systemd/logind.conf) or add a physical switch guard on unit-01 so an accidental tap cannot trigger an unscheduled host shutdown.