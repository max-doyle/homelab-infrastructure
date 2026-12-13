# Runbook: CT 110 (`nerv-vpn-ingest`) — Encrypted VPN Ingestion Stack

- **Container / Host**: `CT 110` (`nerv-vpn-ingest`) on `unit-01` (`10.0.10.10`, VLAN 10)
- **Workload Network**: `10.0.50.20/24` (`VLAN 50 - SERVICES`, Gateway: `10.0.50.1` on `HASEGAWA`)
- **Storage Substrate**: `containertruck` (`8G` rootfs on `GOGUL` RAID-1 SSD iSCSI LUN) + shared NFSv4 bind mount `/mnt/gogul-media` $\to$ `/data` (`10.0.30.2:/volume1/Media`)
- **Service Stack**: Docker Compose (`qmcgaw/gluetun` WireGuard gateway + `lscr.io/linuxserver/qbittorrent` bound via `network_mode: "service:gluetun"`)
- **Ingress Endpoint**: `https://qbit.nerv.geofront` (via `CT 101` Split-Horizon DNS $\to$ `CT 102` Nginx Proxy Manager wildcard TLS + `Admin_Only` ACL)
- **Backup Target**: `unit-02-pbs` (`10.0.10.12:8007`, datastore `backup-pool`)

---

## 1. Architectural Rationale & Security Controls

1. **Network Namespace Isolation (`network_mode: "service:gluetun"`)**: `qbittorrent` has no independent virtual NIC. All egress traffic routes strictly through Gluetun's kernelspace WireGuard tunnel (`tun0`), while fail-closed `iptables` rules (`FIREWALL_OUTBOUND_SUBNETS`) prevent cleartext WAN IP leaks if the tunnel drops.
2. **Unprivileged TUN Passthrough**: `CT 110` runs unprivileged (`--unprivileged 1`, `nesting=1`) with `/dev/net/tun` passed through via Proxmox `--dev0 /dev/net/tun`.
3. **Zero-Copy Hardlink Storage Plumbing**: `/mnt/gogul-media` (`UID 1026` / `GID 100`) is bind-mounted to `/data` so active staging (`/data/downloads`) and media libraries (`/data/anime`, `/data/movies`) share the same NFSv4 filesystem for atomic hardlinks with downstream `*arr` automation (`CT 109`).
4. **Automated NAT-PMP Port Forwarding**: Gluetun negotiates an inbound ephemeral port over ProtonVPN's internal tunnel gateway (`10.2.0.1:5351`). `FIREWALL_OUTBOUND_SUBNETS` is scoped strictly to `10.0.10.0/24,10.0.20.0/24,10.0.30.0/24,10.0.50.0/24` so `10.2.0.1` does not collide with RFC 1918 LAN routing.

---

## 2. Service & Runtime Layout (`/opt/ingest`)

- **Compose Project Directory**: `/opt/ingest/` (`docker-compose.yml`, `.env` with `chmod 600`)
- **Gluetun State & Forwarded Port**: `/opt/ingest/gluetun/` (active port written inside container at `/tmp/gluetun/forwarded_port`)
- **qBittorrent Config & Session State**: `/opt/ingest/qbittorrent/` (`PUID=1026`, `PGID=100`)
- **Shared Media & Staging Mount**: `/data` (`/data/downloads` for active transfers)

### Sanitized `docker-compose.yml` Reference

    services:
      gluetun:
        image: qmcgaw/gluetun:latest
        container_name: gluetun
        restart: unless-stopped
        cap_add:
          - NET_ADMIN
        devices:
          - /dev/net/tun:/dev/net/tun
        ports:
          - "8080:8080" # qBittorrent WebUI
        volumes:
          - /opt/ingest/gluetun:/gluetun
        environment:
          - VPN_SERVICE_PROVIDER=protonvpn
          - VPN_TYPE=wireguard
          - WIREGUARD_PRIVATE_KEY=${WIREGUARD_PRIVATE_KEY}
          - WIREGUARD_MTU=1320
          - SERVER_COUNTRIES=${SERVER_COUNTRIES}
          - VPN_PORT_FORWARDING=on
          - VPN_PORT_FORWARDING_PROVIDER=protonvpn
          - FIREWALL_OUTBOUND_SUBNETS=10.0.10.0/24,10.0.20.0/24,10.0.30.0/24,10.0.50.0/24
          - TZ=America/Detroit
        healthcheck:
          test: ping -c 1 www.google.com || exit 1
          interval: 30s
          timeout: 10s
          retries: 3

      qbittorrent:
        image: lscr.io/linuxserver/qbittorrent:latest
        container_name: qbittorrent
        restart: unless-stopped
        network_mode: "service:gluetun"
        depends_on:
          gluetun:
            condition: service_healthy
        environment:
          - PUID=1026
          - PGID=100
          - TZ=America/Detroit
          - WEBUI_PORT=8080
        volumes:
          - /opt/ingest/qbittorrent:/config
          - /data:/data

---

## 3. Routine Operations & Verification Procedures

### A. Verify Tunnel Exit IP & NAT-PMP Forwarded Port

Run from `unit-01` (`10.0.10.10`) to confirm the WireGuard tunnel is active, WAN IP is masked, and NAT-PMP port forwarding is bound:

    # 1. Confirm masked public exit IP inside Gluetun
    pct exec 110 -- docker exec gluetun wget -qO- https://ipinfo.io/ip && echo ""

    # 2. Check current NAT-PMP forwarded port
    pct exec 110 -- docker exec gluetun cat /tmp/gluetun/forwarded_port && echo ""

    # 3. Inspect recent Gluetun tunnel & port-forwarding logs
    pct exec 110 -- docker logs gluetun --tail 20

*Verification:* `ipinfo.io/ip` returns the VPN exit IP (never the ISP WAN IP), and `forwarded_port` outputs the active TCP/UDP port configured in qBittorrent (**Tools $\to$ Options $\to$ Connection**).

### B. Updating Container Images

Pull updated `gluetun` and `qbittorrent` images and recreate the stack cleanly from `unit-01`:

    pct exec 110 -- bash -c "
      cd /opt/ingest &&
      docker compose pull &&
      docker compose up -d
    "

*Post-Update Check:* Verify `forwarded_port` in Gluetun still matches qBittorrent's listening port (or update qBittorrent's incoming port if ProtonVPN rotated the NAT-PMP lease on reconnect) and confirm `https://qbit.nerv.geofront` loads cleanly.

---

## 4. Storage, Network & Backup Dependencies

- **Ingress Chokepoint (`CT 101` & `CT 102`)**: `qbit.nerv.geofront` resolves to `10.0.50.11` (Nginx Proxy Manager) and proxies over HTTP to `10.0.50.20:8080` behind wildcard TLS and the `Admin_Only` access list (`10.0.20.0/24`). No direct `TRUSTED -> 10.0.50.20:8080` firewall rule is required on `HASEGAWA`.
- **Storage Quiescing (`GOGUL` / `MAGI-SYSTEM`)**: Because `CT 110`'s rootfs resides on `containertruck` (iSCSI) and `/data` mounts `/mnt/gogul-media` (NFSv4), always execute `Runbook-containertruck-maintenance-lifecycle-control.md` before rebooting `GOGUL` (`10.0.30.2`) or `MAGI-SYSTEM`.
- **Backups (`unit-02-pbs`)**: Enrolled in scheduled `vzdump` backups on `unit-01` targeting `unit-02-pbs` (`10.0.10.12:8007`). Note that `/data` (NFS bind mount) is excluded from container snapshots by design; only `/opt/ingest` configurations and state files are backed up.