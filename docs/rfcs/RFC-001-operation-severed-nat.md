# RFC-001: Operation Severed NAT (WAN Cutover & AmpliFi Bridge Migration)

* **RFC ID:** RFC-001
* **Status:** Approved / Ready for Execution
* **Maintenance Window:** Wednesday, November 25, 2026 | 18:00 – 22:00 EST (96-Hour Thanksgiving Burn-In Buffer)
* **Change Owner:** Doyle (Lead Infrastructure Architect)
* **Target Systems:** `HASEGAWA` (Netgate SG-3100), `MAGI-SYSTEM` (UniFi US-8-150W), `CT 101` (`pi-hole.nerv.geofront`), Legacy AmpliFi HD Router

---

## 1. Executive Summary & Architectural Objective
Currently, `nerv.geofront` operates behind an upstream consumer AmpliFi HD router in a double-NAT topology (`ISP Modem -> AmpliFi HD [192.168.114.0/24] -> HASEGAWA WAN [192.168.114.141]`). This double-NAT boundary interferes with inbound port forwarding, UPnP/STUN NAT traversal, and direct WAN edge telemetry, while exposing wireless endpoints directly to the upstream transit subnet.

**Operation: Severed NAT** eliminates double-NAT by:
1. Promoting `HASEGAWA` (`mvneta0`) directly to the ISP modem WAN handoff.
2. Demoting the AmpliFi HD router into pure Layer-2 **Bridge / Access Point Mode** with its internal DHCP server and NAT engine disabled.
3. Patching the bridged AmpliFi into a dedicated access port on `MAGI-SYSTEM` pinned exclusively to **VLAN 40 (`GUEST` — `10.0.40.0/24`)**, isolating wireless traffic from wired compute, management, and storage enclaves.
4. Cutting over DHCP Option 6 DNS distribution across `TRUSTED` and `GUEST` to `CT 101` (`10.0.50.10`), while exempting the Chief Stakeholder's workstation from adlists via Pi-hole Group Management.

---

## 2. Pre-Flight Prerequisites & State Snapshots
*All items below MUST be verified before unplugging any physical Ethernet cables.*

- [ ] **HASEGAWA Configuration Backup:** Export encrypted `config.xml` via `Diagnostics -> Backup & Restore` and save to `homelab-infrastructure/backups/`.
- [ ] **UniFi Controller Snapshot:** Export `.unf` backup archive from `CT 100` (`unifi.nerv.geofront` / `10.0.10.24:8443`) via `Settings -> System -> Backups`.
- [ ] **Out-of-Band & Local Console Readiness:** Confirm Bluetooth is active on mobile device with the AmpliFi mobile app paired; verify `Hulle-Granz-Cathedral` (`10.0.20.10`) has wired access to `10.0.10.1` and `unifi.nerv.geofront`.
- [ ] **ISP Modem Baseline Check:** Note current WAN link state and locate the power cable on the ISP modem in case a power cycle is required to clear MAC-address DHCP lease binding.
- [ ] **Chief Stakeholder DNS Exemption (Zero-Downtime Prep):**
  1. Pin Chief Stakeholder's workstation/laptop to a static DHCP reservation in `HASEGAWA` (`Services -> DHCP Server -> TRUSTED`, e.g., `10.0.20.20`).
  2. In Pi-hole (`pi-hole.nerv.geofront/admin/`), create Group `Unfiltered_Marketing` (`Group Management -> Groups`).
  3. Assign her static IP to `Unfiltered_Marketing` (`Group Management -> Clients`) and uncheck `Default`.
  4. Verify all blocklists (`Group Management -> Adlists`) apply exclusively to `Default`.
  - **Verification Gate 0:** From her device, `doubleclick.net` resolves to a public IP; from `10.0.20.10`, `doubleclick.net` resolves to `0.0.0.0`.

---

## 3. Staged Execution Plan & Verification Gates

### Phase 1: Switch Access Port Provisioning (`MAGI-SYSTEM`)
1. Log into the UniFi Network Application (`unifi.nerv.geofront`).
2. Navigate to `UniFi Devices -> MAGI-SYSTEM -> Ports -> Port Manager` and select **Port 8** (designated wireless bridge downlink).
3. Configure Port 8 as a strict Layer-2 Access Port:
   - **Native Network:** `GUEST (40)`
   - **Tagged VLAN Management:** `Block All`
   - **Link Role / STP:** `Edge`
   - **PoE:** `Off`
4. Click **Apply Changes**.
   - **Verification Gate 1:** Port 8 displays `GUEST (40)` native with tagged traffic blocked in Port Manager.

### Phase 2: WAN Uplink Cutover (`ISP Modem -> HASEGAWA`)
1. Disconnect the Ethernet cable running from the ISP modem into the AmpliFi HD's WAN port.
2. Disconnect `HASEGAWA`'s WAN cable (`mvneta0`) from the AmpliFi HD's LAN port.
3. Plug the ISP modem Ethernet cable directly into **`HASEGAWA` WAN (`mvneta0`)**.
4. Wait 60 seconds for `mvneta0` to negotiate DHCP with the ISP. *(If `WAN` remains `0.0.0.0` or pending, power-cycle the ISP modem for 60 seconds to clear its cached AmpliFi MAC binding).*
   - **Verification Gate 2:** `HASEGAWA` Dashboard `WAN` widget displays a valid public IPv4 address (no longer `192.168.114.141`), and `ping 1.1.1.1` from `HGC` (`10.0.20.10`) succeeds with `0%` packet loss.

### Phase 3: AmpliFi Demotion to Bridge Mode (`VLAN 40 GUEST`)
1. Open the **AmpliFi Mobile App** (paired via Bluetooth / local discovery).
2. Navigate to **Router Icon -> Internet -> Bridge Mode**, toggle **ON**, and tap the checkmark to commit.
3. While the AmpliFi reboots into transparent Layer-2 bridge mode, connect a patch cable from **`MAGI-SYSTEM` Port 8 (`GUEST 40`)** into the **WAN port (blue globe icon)** of the AmpliFi HD.
4. Wait ~90 seconds for the AmpliFi front display to stabilize.
   - **Verification Gate 3:** Connect a mobile device to the existing Wi-Fi SSID. Confirm it receives a `10.0.40.x` IP address, default gateway `10.0.40.1`, public internet access works, and `ping 10.0.10.1` / `ping 10.0.20.10` is **dropped** by `HASEGAWA`'s `GUEST` RFC 1918 block rule.

### Phase 4: Sovereign DNS DHCP Cutover (`CT 101`)
1. In `HASEGAWA`, navigate to `Services -> DHCP Server -> TRUSTED` and set **DNS Servers** to `10.0.50.10`. Save and Apply.
2. Navigate to `Services -> DHCP Server -> GUEST` and set **DNS Servers** to `10.0.50.10`. Save and Apply.
   *(Note: Confirm firewall rules on `GUEST` allow UDP/TCP port 53 to `10.0.50.10` before or immediately after saving so wireless clients can resolve DNS).*
3. Toggle Wi-Fi off/on on wireless clients to force fresh DHCP lease renewal.
   - **Verification Gate 4:** Pi-hole Query Log (`pi-hole.nerv.geofront/admin/`) logs active DNS queries from `10.0.40.x` wireless clients; Chief Stakeholder's workstation passes ad-platform traffic unfiltered; household streaming (Netflix) plays without interruption.

---

## 4. Rollback Plan (Abort Threshold: 15 Minutes per Phase)
*Wired infrastructure (`HGC`, `unit-01`, `GOGUL`, `unit-02`) operates independently of the AmpliFi once Phase 2 completes. Use the appropriate tier below if a Verification Gate fails.*

### Tier 1 Rollback: AmpliFi Bridge Mode Lockup / Failure to Pull IP
*Use if Phase 2 succeeded (wired internet works), but the AmpliFi refuses to pass traffic or respond in Bridge Mode.*
1. Power-cycle the AmpliFi HD and wait 90 seconds while checking the AmpliFi app over Bluetooth.
2. If still unresponsive, insert a pin into the physical **Reset** hole on the bottom of the AmpliFi HD for **10 seconds** until the screen indicates factory reset.
3. Re-initialize the AmpliFi via the mobile app, toggle Bridge Mode back ON, and re-verify Port 8 (`GUEST 40`) link light on `MAGI-SYSTEM`.

### Tier 2 Rollback: ISP Modem DHCP Lease Cling (WAN Failure in Phase 2)
*Use if `HASEGAWA` fails to obtain a public IP after power-cycling the ISP modem.*
1. **Fast Fix (MAC Clone):** In `HASEGAWA`, go to `Interfaces -> WAN`, enter the AmpliFi HD's WAN MAC address into the **MAC Address** field, save, and apply.
2. **Full Topology Revert (3 Minutes):**
   - Unplug the ISP modem cable from `HASEGAWA` (`mvneta0`) and plug it back into the **AmpliFi WAN port**.
   - Plug `HASEGAWA` (`mvneta0`) back into an **AmpliFi LAN port**.
   - If the AmpliFi was switched to Bridge Mode, disable Bridge Mode in the mobile app (or hold the hardware reset button for 10 seconds) so it resumes NAT/DHCP on `192.168.114.0/24`.
   - Restore `HASEGAWA`'s pre-change `config.xml` via `Diagnostics -> Backup & Restore` if DHCP DNS settings were modified.

---

## 5. Post-Change Burn-In & Sign-Off Criteria (Thursday – Sunday)
- [ ] **WAN Stability:** Zero unplanned WAN drops on `HASEGAWA` over 96-hour window.
- [ ] **Wireless Isolation:** Confirmed `10.0.40.0/24` clients cannot reach `10.0.10.0/24`, `10.0.20.0/24`, `10.0.30.0/24`, or `10.0.50.0/24` (except port 53 to `10.0.50.10`).
- [ ] **Stakeholder Acceptance:** Chief Stakeholder verifies Google Ads Console, conversion tag previews, and analytics load normally before Monday morning.
- [ ] **Documentation Sync:** Commit `docs/rfcs/RFC-001-operation-severed-nat.md` and update `README.md` / `docs/network-segmentation.md` to reflect single-NAT WAN topology.