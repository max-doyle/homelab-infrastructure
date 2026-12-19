# Runbook: CT 103 (`nerv-ingest-core`) — Headless Ingestion Engine

**Document ID:** `RUNBOOK-CT103-001`  
**Owner:** Max Doyle  
**Target Host:** `unit-01` (`10.0.10.10`) $\to$ `CT 103` (`10.0.50.13/24`, VLAN 50 `SERVICES`)  
**Compute & Storage:** `2 vCPU`, `1024 MB RAM`, `512 MB Swap`, `containertruck` (`8 GB` rootfs) + `/mnt/gogul-downloads/jdownloader` $\to$ `/downloads` (NFSv4 bind mount)  
**Control Plane:** Outbound TLS relay via MyJDownloader (`https://my.jdownloader.org`, zero inbound WAN/LAN ports required)

---

## 1. Purpose & Architectural Design

`CT 103` offloads sustained, multi-threaded bulk downloads and automated archive extraction from client workstations (`HGC`) onto dedicated container compute backed directly by mechanical NAS storage (`GOGUL` `10.0.30.2`):

* **Compute vs. Storage Decoupling:** The Debian 12 OS, OpenJDK 17 runtime, and JDownloader 2 application binaries live on `containertruck` SSD storage (`8 GB`) for responsive state tracking, while all downloaded payloads stream directly over NFSv4 into `GOGUL`'s `/volume1/staging/jdownloader` pool—eliminating SSD write-wear on `unit-01` and `containertruck`.
* **Unprivileged Host-Mediated NFSv4 Bind Mount:** Because `CT 103` runs unprivileged (`--unprivileged 1`), Proxmox prevents in-container kernel NFS mounts. Instead, `unit-01` mounts `10.0.30.2:/volume1/staging` over NFSv4 (`TCP/UDP 2049`) and passes `/mnt/gogul-downloads/jdownloader` into `CT 103` via an `mp0` bind mount.
* **Zero-Inbound Attack Surface:** Control and link ingestion operate over an outbound authenticated TLS session to MyJDownloader, requiring zero inbound firewall pinholes on `HASEGAWA` (`10.0.10.1`) or reverse-proxy exposure.

---

## 2. Host Storage & Firewall Prerequisites

### A. Synology NAS Export (`GOGUL` — `10.0.30.2`)
1. Enable **NFSv4 / NFSv4.1** under **Control Panel $\to$ File Services $\to$ NFS**.
2. Export `/volume1/staging` with an NFS permission rule scoped strictly to `10.0.10.10` (`unit-01`), **Privilege:** `Read/Write`, **Security:** `sys`.

### B. Inter-VLAN Firewall Rule (`HASEGAWA` — `10.0.10.1`)
* On the **`MGMT`** interface tab, permit `10.0.10.10` (`unit-01`) $\to$ `10.0.30.2` (`GOGUL`) on **`TCP/UDP 2049`** (NFSv4).

### C. Hypervisor Mount & Staging Subdirectory (`unit-01`)

    apt update && apt install -y nfs-common
    mkdir -p /mnt/gogul-downloads
    mount -t nfs4 10.0.30.2:/volume1/staging /mnt/gogul-downloads
    echo "10.0.30.2:/volume1/staging /mnt/gogul-downloads nfs4 defaults,_netdev 0 0" >> /etc/fstab
    systemctl daemon-reload

    # Create isolated ingestion subdirectory writable by unprivileged container UIDs and Windows SMB
    mkdir -p /mnt/gogul-downloads/jdownloader
    chmod 777 /mnt/gogul-downloads/jdownloader

---

## 3. Container Provisioning & Service Installation

### A. Create & Start `CT 103` (`unit-01`)

    pct create 103 local:vztmpl/debian-12-standard_12.12-1_amd64.tar.zst \
      --hostname nerv-ingest-core \
      --cores 2 \
      --memory 1024 \
      --swap 512 \
      --rootfs containertruck:8 \
      --mp0 /mnt/gogul-downloads/jdownloader,mp=/downloads \
      --net0 name=eth0,bridge=vmbr0,tag=50,ip=10.0.50.13/24,gw=10.0.50.1 \
      --nameserver 10.0.50.10 \
      --unprivileged 1 \
      --features nesting=1 \
      --onboot 1

    pct start 103

### B. Install Headless OpenJDK 17, `ffmpeg` & JDownloader 2 (`CT 103`)

    pct exec 103 -- bash -c "apt update && apt install -y openjdk-17-jre-headless wget curl ca-certificates ffmpeg"
    pct exec 103 -- mkdir -p /opt/jdownloader
    pct exec 103 -- wget -O /opt/jdownloader/JDownloader.jar http://installer.jdownloader.org/JDownloader.jar

*Interactive Credential Bootstrap (run twice if first pass applies core updates and exits):*

    pct enter 103
    java -Djava.awt.headless=true -jar /opt/jdownloader/JDownloader.jar -norestart
    # Enter MyJDownloader email/password when prompted, wait for plugin update pass, then Ctrl+C

### C. Register `systemd` Daemon (`CT 103`)

    cat << 'EOF' > /etc/systemd/system/jdownloader.service
    [Unit]
    Description=JDownloader 2 Headless Ingestion Daemon
    After=network-online.target
    Wants=network-online.target

    [Service]
    Type=simple
    WorkingDirectory=/opt/jdownloader
    ExecStart=/usr/bin/java -Djava.awt.headless=true -jar /opt/jdownloader/JDownloader.jar
    Restart=always
    RestartSec=10

    [Install]
    WantedBy=multi-user.target
    EOF

    systemctl daemon-reload
    systemctl enable --now jdownloader

---

## 4. Operational Configuration & Maintenance

* **Default Storage Target:** In MyJDownloader (**Settings $\to$ General $\to$ Default Download Folder**), lock the path to **`/downloads`** (`\\10.0.30.2\staging\jdownloader` via SMB).
* **Mechanical Array I/O Tuning:** Keep **Max. Simultaneous Downloads** set to `3–5` and **Max. Chunks per Download** to `4–8` to maintain sequential Btrfs write patterns on `GOGUL`'s HDD array.
* **Application Updates:** JDownloader 2 self-updates its hoster/decrypter plugins automatically; OS security packages are handled via `unattended-upgrades` (`bookworm-security`).
* **Backup & Storage Quiesce:**
  * Enrolled in nightly `vzdump` backups on `unit-01` targeting `unit-02-pbs` (`10.0.10.12:8007`).
  * Before rebooting `GOGUL` (`10.0.30.2`), stop `CT 103` (`pct stop 103`) and unmount `/mnt/gogul-downloads` on `unit-01` alongside the `containertruck` iSCSI teardown (`Runbook-containertruck-maintenance-lifecycle-control.md`).

### Quick Health Verification (`unit-01`)

    pct status 103
    pct exec 103 -- systemctl status jdownloader --no-pager
    pct exec 103 -- df -h /downloads