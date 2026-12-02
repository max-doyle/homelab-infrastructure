# Runbook: CT 108 (`cooperative-necesse`) — Necesse Dedicated Server

- **Container / Host**: `CT 108` (`cooperative-necesse`) on `unit-01` (`10.0.10.10`, VLAN 10)
- **Workload Network**: `10.0.50.18/24` (`VLAN 50 - SERVICES`, Gateway: `10.0.50.1` on `HASEGAWA`)
- **Storage Substrate**: `containertruck` (LVM over iSCSI on `GOGUL` RAID-1 SSD pool), `16G` rootfs
- **Game / Endpoint**: *Necesse* Dedicated Server (`Geofront` world), UDP `14159`, external FQDN `geofront-necesse.duckdns.org`
- **Backup Target**: `unit-02-pbs` (`10.0.10.12:8007`, datastore `backup-pool`)

---

## 1. Service & Runtime Layout

- **Service User**: `necesse` (`/home/necesse`)
- **Server Binaries**: `/home/necesse/necesse-server` (`StartServer-nogui.sh`)
- **SteamCMD**: `/home/necesse/steamcmd/steamcmd.sh` (App ID `1169370`)
- **World Saves & Configs**: `/home/necesse/.config/Necesse/` (`saves/worlds/Geofront.zip`, `cfg/server.cfg`, `cfg/admin.cfg`)
- **Systemd Unit**: `/etc/systemd/system/necesse.service`

---

## 2. Applying *Necesse* Server Updates (Patch Procedure)

Always stop `necesse.service` before running SteamCMD so active world saves and file locks aren't clobbered during an update:

1. **Stop the `systemd` daemon on `CT 108`** (from `unit-01` or inside `CT 108` as `root`):
   ```bash
   pct exec 108 -- systemctl stop necesse
   pct exec 108 -- systemctl is-active necesse
   ```
    Verification: is-active prints inactive.
2. **Pull and validate the latest Necesse Dedicated Server (`1169370`) as `necesse`:**
   ```bash
   pct exec 108 -- su - necesse -c "/home/necesse/steamcmd/steamcmd.sh +force_install_dir /home/necesse/necesse-server +login anonymous +app_update 1169370 validate +quit"
   ```
   Verification: SteamCMD exits cleanly with Success! App '1169370' fully installed.
3. **Restart `necesse.service` and confirm socket/console health:**
   ```bash
   pct exec 108 -- systemctl start necesse
   pct exec 108 -- systemctl status necesse --no-pager
   pct exec 108 -- ss -lunp | grep 14159
   ```
   Verification: `necesse.service` shows `active (running)` and `ss` lists `java` bound to UDP `14159`.

---

## 3. Routine Operations & Admin Tasks

- **Stream Live Server Logs:**
  ```bash
  pct exec 108 -- journalctl -u necesse -f
  ```
- **Restart Server Cleanly:**
  ```bash 
  pct exec 180 -- systemctl restart necesse
  ```
- **Edit `server.cfg` Safely:**
  Edit `server.cfg` Safely:
   Stop `necesse` first (`systemctl stop necesse`), edit `/home/necesse/.config/Necesse/cfg/server.cfg`, and `run systemctl start necesse` so the server doesn't overwrite live edits on shutdown.
- **Grant Admin Rights:**
   With the target player logged into the server, run `/permissions set <CharacterName> admin` in the server console (or launch `./StartServer-nogui.sh -world Geofront` interactively as `necesse` while `necesse.service` is stopped, then `/stop` and `systemctl start necesse`).

---

## 4. Network, DDNS & Backup Dependencies

- Internal & External Reachability (`HASEGAWA` — `10.0.10.1`):

   - `TRUSTED` rule permitting `10.0.20.10` (`HGC`) to `10.0.50.18` on UDP `14159` (and any additional client VLAN rules as needed).

   - `WAN` NAT port forward + filter rule redirecting `WAN` UDP `14159` to `10.0.50.18:14159`.

- Dynamic DNS:

   - `HASEGAWA` Custom Dynamic DNS client monitors `WAN` and updates `geofront-necesse.duckdns.org` with result match `OK`.

- Backups (`unit-02-pbs`):

  - Enrolled in scheduled and manual `vzdump` backups on `unit-01` targeting `unit-02-pbs` (`10.0.10.12:8007`).

  - Before rebooting `GOGUL` (`10.0.30.2`) or `MAGI-SYSTEM`, follow `Runbook-containertruck-maintenance-lifecycle-control.md` so `containertruck` is quiesced cleanly.