# BSNL FTTH Bridge Mode with OpenWrt

A practical, tested guide to putting a **BSNL FTTH ONT** into **Bridge Mode** and letting an **OpenWrt** router handle PPPoE authentication, routing, NAT, and IPv6.

> **Tested Hardware:**
>
> - **ONT:** UBIQCOM `UB-5021-GVW` (Dual-stack IPv4/IPv6, EPON/GPON)
> - **Router:** JioRouter AX6000 (`JIDU6J01`) running OpenWrt `25.12.x`

> *The concepts and OpenWrt steps apply to almost any BSNL ONT (Syrotech, Netlink, Optilink, etc.) and any OpenWrt router.*

---

## Contents

- [Topology](#topology)
- [Why This Order Matters](#why-this-order-matters)
- [Prerequisites: Gather Info From Your BSNL ONT](#prerequisites-gather-info-from-your-bsnl-ont)
- [Phase 1: Power Off the ONT & Configure OpenWrt First](#phase-1-power-off-the-ont--configure-openwrt-first)
- [Phase 2: Configure the BSNL ONT (Bridge Mode)](#phase-2-configure-the-bsnl-ont-bridge-mode)
- [Phase 3: Connect & Verify](#phase-3-connect--verify)
- [Bonus 1: Access the ONT Web UI From Your LAN](#bonus-1-access-the-ont-web-ui-from-your-lan)
- [Bonus 2: Event-Driven Status LED (Green = Up, Red = Down)](#bonus-2-event-driven-status-led-green--up-red--down)
- [Bonus 3: Disable TR-069 (Optional)](#bonus-3-disable-tr-069-optional)
- [Troubleshooting](#troubleshooting)
- [Next Steps](#next-steps)

---

## Topology

```mermaid
flowchart LR
    ISP["BSNL FTTH Fiber"] --> ONT["BSNL ONT (Bridge Mode, VLAN 145)"]
    ONT -- "Port 2 (1 Gbps)" --> WAN["OpenWrt WAN (pppoe-wan)"]
    WAN --> LAN["LAN 192.168.1.0/24"]
    WAN -. "ont_mgmt 192.168.2.2/24" .-> ONTUI["ONT UI 192.168.2.200"]
```

---

## Why This Order Matters

Most guides tell you to bridge the ONT first and then configure your router. **This guide reverses that order** for two reasons:

1. **Zero Downtime Panic:** You configure and double-check every OpenWrt setting offline before touching the ONT.
2. **Clean PPPoE Session Reset:** Turning the ONT off for ~30 minutes while you configure OpenWrt forces BSNL's upstream server (BRAS) to cleanly drop and log out your old PPPoE session, preventing stale-session or MAC-lock authentication failures.

---

## Prerequisites: Gather Info From Your BSNL ONT

Before powering off the ONT, log in to its web UI (typically `192.168.1.1` or `192.168.1.200`) and take screenshots of your **Status** and **WAN** settings pages for reference. Record these values from **Status → WAN Connection Info** and **Network → Internet**:

| Setting | Example / Placeholder | Notes |
| --- | --- | --- |
| **Internet VLAN ID** | `145` | Look for `1_INTERNET_R_VID_<ID>` |
| **802.1p (VLAN Priority)** | `(null)`, `0`, or `1` | Copy the exact value from your original `INTERNET` profile |
| **PPPoE Username** | `<number>_eid@ftth.bsnl.in` | Copy the full string |
| **PPPoE Password** | `password` | Often literally `password` on BSNL FTTH; verify in your config backup or web UI |
| **WAN MAC Address** | `XX:XX:XX:XX:XX:XX` | Needed if BSNL binds your session to the ONT's MAC |
| **Voice / TR-069 VLAN** | `1831` | **Do not delete or modify this profile** |

*Tip: Save a configuration backup from **Management** on the ONT before making any changes. Note your exact model and firmware from **Status → Device Information**:*

![UBIQCOM UB-5021-GVW device information page (Device ID and Serial No redacted)](screenshots/ont-device-info.png)

Also save a screenshot of **Status → WAN Connection Info** before making changes. Pay close attention to the last bytes of the **MAC Address** on your original `INTERNET` PPPoE profile (here ending in `:78`)—you will clone this MAC onto OpenWrt and later confirm your new Bridge profile gets a **different** MAC:

![UBIQCOM ONT WAN Connection Info before bridging (original PPPoE MAC ends in :78, TR069/Voice ends in :79)](screenshots/ont-status-before-bridge.png)

---

## Phase 1: Power Off the ONT & Configure OpenWrt First

**Turn off your BSNL ONT now** and leave it powered off while you complete this phase (~30 minutes). Connect your PC directly to a LAN port on your OpenWrt router.

### 1. Set LAN IP, Timezone & Root Password

- Go to **System → Administration** and set a strong `root` password (if you haven't already).
- Go to **System → System → General Settings** and set your **Timezone** (`Asia/Kolkata`).
- Go to **Network → Interfaces → `lan` → Edit** and confirm your router's IP is `192.168.1.1` (netmask `255.255.255.0`).

![OpenWrt LAN interface settings showing 192.168.1.1/24](screenshots/openwrt-lan-settings.png)

### 2. Configure WAN for BSNL PPPoE

1. Go to **Network → Interfaces** and click **Edit** on `wan`.
2. Change **Protocol** to `PPPoE` and click **Switch protocol**.
3. Enter your **PAP/CHAP username** and **PAP/CHAP password** noted from the ONT.
4. Leave **Service Name** blank (if it fails to connect later, try `BSNL`).

![OpenWrt WAN PPPoE General Settings](screenshots/openwrt-wan-settings.png)

5. Open the **Advanced Settings** tab:
   - Set **Obtain IPv6 address** to `Automatic`.
   - Set **Override MTU** to `1492` *(copy this value from the default internet profile on your ONT; lower to `1460` later if specific websites or apps hang)*.

![OpenWrt WAN Advanced Settings showing Override MTU 1492 and Automatic IPv6](screenshots/openwrt-mtu-settings.png)

6. Click **Save**, then **Save & Apply**.
7. Go to **Network → Firewall** and verify **MSS clamping** is enabled on the `wan` zone.

### 3. Clone the ONT's WAN MAC Address (Recommended)

BSNL often locks PPPoE authentication to the ONT's MAC address. Pre-cloning it avoids login errors:

1. Go to **Network → Interfaces → Devices** tab.
2. Click **Configure** on your `wan` device.
3. Paste your ONT's **WAN MAC address** (from the original `INTERNET` PPPoE profile) into the **MAC address** field.
4. Click **Save**, then **Save & Apply**.

---

## Phase 2: Configure the BSNL ONT (Bridge Mode)

**Disconnect the optical fiber cable** from the ONT, power the ONT back on, and connect your PC directly to **Port 1** via Ethernet.

### 1. Change ONT LAN IP & Disable DHCP/Wi-Fi

1. Go to **Network → LAN IP Address**.
2. Change **IP Address** to `192.168.2.200` (avoids any clash with OpenWrt on `192.168.1.1`).
3. Select **Disable DHCP Server for IPv4 only** and click **Save/Apply**.

![UBIQCOM ONT LAN IP Address set to 192.168.2.200 with DHCP Server disabled](screenshots/ont-lan-dhcp-settings.png)

4. Set a temporary static IP on your PC (`192.168.2.10`, mask `255.255.255.0`) and log back into the ONT at `http://192.168.2.200`.
5. Go to **Network → WLAN** and disable Wi-Fi on the ONT.

### 2. Create the Bridge Profile & Bind Port 2 (Gigabit)

> **Important Hardware Note:** On many BSNL ONTs (including the UBIQCOM `UB-5021-GVW`), **Port 1 is limited to 100 Mbps**, while **Port 2 is Gigabit (1000 Mbps)**. Always bind **Port 2** for your OpenWrt uplink so you aren't bottlenecked on plans ≥ 100 Mbps.

1. Go to **Network → Internet**.
2. Select **New** from the **Connection Name** dropdown and configure:
   - **Mode:** `Bridge`
   - **IP Protocol Mode:** `Ipv4/Ipv6`
   - **Enable VLAN:** Checked
   - **VLAN ID:** `<your-vlan-id>` (e.g., `145`)
   - **802.1p:** Match your original `INTERNET` profile *(e.g., `(null)`, `0`, or `1`—use whatever value your BSNL circle/OLT already uses)*
   - **MTU:** `1500` (or `1492` if rejected)
   - **Service Mode:** `INTERNET`
   - **Turn off LAN DHCP:** Checked
   - **Port Binding:** Check **only** `Port_2` *(leave `Port_1` unchecked so you can still use it for direct local access if needed)*.

![UBIQCOM ONT WAN Configuration showing Bridge mode on VLAN 145 bound to Port_2](screenshots/ont-bridge-mode.png)

3. Click **Save/Apply**.
4. Select your old `1_INTERNET_R_VID_<ID>` PPPoE profile and click **Del**. *(Do not delete it before saving the new Bridge profile. If your ONT refuses duplicate VLAN IDs, delete the existing Internet profile first, then create a new Bridge profile.)*

> [!CAUTION]
> **Never edit the existing Internet profile to Bridge mode.**
> Always delete the old PPPoE profile and create a **new** Bridge profile so the ONT assigns it a fresh MAC address. Editing it in place can keep the old MAC address, which causes PPPoE on OpenWrt to fail.

5. Leave any **VOICE / TR-069** profile untouched.
6. Check **Status → WAN Connection Info**—your new `br1483` bridge profile should appear as `up` alongside the untouched `TR069_VOICE` profile.
7. Turn off the ONT after making sure your settings are saved.

![UBIQCOM ONT WAN Connection Info after enabling Bridge mode (TR069/Voice ends in :79, new Bridge profile ends in :7a)](screenshots/ont-status-after-bridge.png)

> [!CAUTION]
> **Make sure the MAC address of this Bridge profile is different from the previous deleted PPPoE profile.**
> Compare with your earlier screenshot: the old PPPoE profile ended in `:78` (cloned onto OpenWrt), `TR069_VOICE` stays at `:79`, and the new `br1483` Bridge profile ends in **`:7a`**. If the Bridge profile shows the same MAC as the old PPPoE profile, PPPoE authentication in OpenWrt will fail.

---

## Phase 3: Connect & Verify

1. Switch your PC's Ethernet adapter back to **Automatic (DHCP)**.
2. Plug an Ethernet cable from **Port 2 (Gigabit)** on the BSNL ONT into the **WAN** port on your OpenWrt router.
3. Connect your PC to an OpenWrt LAN port.
4. **Reconnect the optical fiber cable** to the BSNL ONT.
5. Turn on both devices (OpenWrt router and ONT).
6. Open `http://192.168.1.1` → **Network → Interfaces**. Within 30–60 seconds, `wan` (`pppoe-wan`) should show an active uptime and your public BSNL IPv4 address, and a dynamic `wan_6` interface should receive your IPv6 address and prefix (`IPv6-PD`):

![OpenWrt Interfaces page showing active PPPoE wan and wan_6 IPv6-PD connection](screenshots/openwrt-pppoe-success.png)

> *Note:* OpenWrt automatically creates the virtual `wan_6` interface on `pppoe-wan` for IPv6. If a default `wan6` interface exists on raw `wan`, it stays unused over PPPoE (you can leave it as-is or remove it). The `ont_mgmt` interface shown above is optional—see Bonus 1 below.

Once everything works, save a backup of your OpenWrt config via **System → Backup / Flash Firmware → Generate archive**.

---

## Bonus 1: Access the ONT Web UI From Your LAN

Because the ONT is on `192.168.2.200`, you can optionally reach its web UI from your `192.168.1.x` network without unplugging cables:

1. Go to **Network → Interfaces → Add new interface**.
2. **Name:** `ont_mgmt` | **Protocol:** `Static address` | **Device:** `Switch port: "wan"` *(not `pppoe-wan`)*.
3. **IPv4 address:** `192.168.2.2` | **Netmask:** `255.255.255.0` | **IPv4 gateway:** *(leave blank)*.
4. Under **Firewall Settings**, assign it to the `wan` zone (enables NAT/masquerading so the ONT knows how to reply).
5. Click **Save**, then **Save & Apply**.
6. Test `http://192.168.2.200` from your browser.

> *Caveat:* Some ONT firmwares isolate HTTP management from bridged ports. If `http://192.168.2.200` times out, plug your PC directly into the unbound **Port 1** on the ONT with a static IP (`192.168.2.10` / `255.255.255.0`).

---

## Bonus 2: Event-Driven Status LED (Green = Up, Red = Down)

OpenWrt's built-in `netdev` LED trigger often fails to attach to `pppoe-wan` on boot because the tunnel doesn't exist yet. This hotplug script uses **0% CPU** and automatically switches the router's RGB LED to **green** on `ifup` and **red** on `ifdown`.

> **Hardware Note:** The LED paths below (`/sys/class/leds/{red,green,blue}:status/`) are specific to the **JioRouter AX6000 (`JIDU6J01`)**. On other OpenWrt routers, run `ls /sys/class/leds/` via SSH and update the LED names before pasting.

1. Remove any conflicting LED rules under **System → LED Configuration**.
2. SSH into your router (`ssh root@192.168.1.1`), paste the entire block below, and press **Enter** (it creates the script, makes it executable, and preserves it across firmware upgrades):

```sh
cat << 'EOF' > /etc/hotplug.d/iface/99-wan-led
#!/bin/sh

[ "$INTERFACE" = "wan" ] || exit 0

case "$ACTION" in
    ifup)
        echo none > /sys/class/leds/red:status/trigger
        echo none > /sys/class/leds/blue:status/trigger
        echo none > /sys/class/leds/green:status/trigger
        echo 0 > /sys/class/leds/red:status/brightness
        echo 0 > /sys/class/leds/blue:status/brightness
        echo 1 > /sys/class/leds/green:status/brightness
        ;;
    ifdown)
        echo none > /sys/class/leds/red:status/trigger
        echo none > /sys/class/leds/blue:status/trigger
        echo none > /sys/class/leds/green:status/trigger
        echo 0 > /sys/class/leds/green:status/brightness
        echo 0 > /sys/class/leds/blue:status/brightness
        echo 1 > /sys/class/leds/red:status/brightness
        ;;
esac
EOF
chmod +x /etc/hotplug.d/iface/99-wan-led
grep -qxF '/etc/hotplug.d/iface/99-wan-led' /etc/sysupgrade.conf || echo '/etc/hotplug.d/iface/99-wan-led' >> /etc/sysupgrade.conf
```

3. Verify the file and test both states:

```sh
ls -l /etc/hotplug.d/iface/99-wan-led
ACTION=ifdown INTERFACE=wan sh /etc/hotplug.d/iface/99-wan-led
ACTION=ifup INTERFACE=wan sh /etc/hotplug.d/iface/99-wan-led
```

---

## Bonus 3: Disable TR-069 (Optional)

**TR-069** is BSNL's remote management channel (lets them push config changes, firmware updates, or run remote diagnostics).

Wait to disable it until **after your Bridge Mode + OpenWrt setup is working**, or disable it immediately if **BSNL keeps reverting your settings after a reboot**:

1. Log in to the ONT (`http://192.168.2.200`) and go to **Network → Remote → ITMS Server**.
2. Set **Enable TR-069** to **Disable** and click **Save/Apply**.

![UBIQCOM ONT TR-069 Client-Configuration set to Disable](screenshots/ont-tr069-disable.png)

3. *(Optional)* Verify under **Status → Remote Management Status** that no TR-069 connection request is active:

![UBIQCOM ONT TR-069 Connection Status showing not uploaded and no connection request](screenshots/ont-tr069-status.png)

> *Note:* On some ONTs, the WAN profile name may still contain `TR069` (e.g., `1_TR069_VOICE_R_VID_1831`) because the name is auto-generated from the profile's **Service Mode**—disabling TR-069 here still turns off the client. Keep in mind BSNL support won't be able to remotely inspect or auto-provision the ONT while it's disabled.

---

## Troubleshooting

- **PPPoE fails to connect:**
  - Confirm on the ONT's **Status → WAN Connection Info** page that the new Bridge profile has a **different MAC address** from the deleted PPPoE profile (and that you created a *new* Bridge profile rather than editing the old one).
  - Check **Status → System Log** for `CHAP authentication` errors. Double-check your username/password, verify you cloned the old PPPoE profile's WAN MAC onto OpenWrt, try setting **Service Name** to `BSNL`, and confirm the ONT was powered off long enough for the old session to drop.
- **Websites partially load or hang:** Lower OpenWrt's `wan` MTU from `1492` to `1460` and confirm **MSS clamping** is enabled on the `wan` firewall zone.
- **Speeds capped at ~95 Mbps on a 150+ Mbps plan:** Confirm the Ethernet cable is plugged into **Port 2** (Gigabit) on the BSNL ONT, not Port 1 (100 Mbps).
- **Bridge Mode settings revert after a reboot:** Disable **TR-069** on the ONT under **Network → Remote → ITMS Server** (see [Bonus 3](#bonus-3-disable-tr-069-optional)).
- **Can't reach the ONT web UI after bridging:** Make sure your PC is on **Port 1** with a static `192.168.2.x` IP (since DHCP is disabled on the ONT), or verify your `ont_mgmt` interface uses the raw `wan` device rather than `pppoe-wan`.

---

## Next Steps

Once your bridge connection is stable on OpenWrt, check out the follow-up guide for network-wide ad blocking and encrypted DNS:

- **[AdGuard Home on OpenWrt (Bridged ONT Networks)](https://github.com/Salbarnus/adguardhome-openwrt-bridged-ont)** — Run AdGuard Home directly on OpenWrt (`dnsmasq` moved to port `54`, explicit DHCP Option `6,192.168.1.1`, DoH, local `.lan` hostnames/rDNS, IPv6, and a startup fix for PPPoE).
